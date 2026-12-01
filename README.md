# SAAR PRF — Sistema de Análise de Acidentes Rodoviários

[![CI](https://github.com/c4io-rosa-dev/SAAR_PRF-P2/actions/workflows/ci.yml/badge.svg)](https://github.com/c4io-rosa-dev/SAAR_PRF-P2/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

Aplicação web que importa, trata e analisa **~120 mil acidentes reais em rodovias federais**, a partir dos dados abertos da Polícia Rodoviária Federal, para responder onde, quando e por que os acidentes acontecem.

**[🚀 Acesse a demo online](https://saar-prf-p2.onrender.com/)** · [painel analítico](https://saar-prf-p2.onrender.com/painel.html)

> Hospedada no plano gratuito do Render: se a página demorar, o servidor está acordando (cerca de 1 minuto). A demo usa uma cópia isolada do banco, então fique à vontade para cadastrar, editar, excluir e importar.

![Painel analítico do SAAR PRF](docs/relatorio/img/02b-painel-topo.png)

## Destaques

- **Dados reais, não fictícios:** 119.965 ocorrências de 2025 e 2026 (datatran da PRF), num PostgreSQL serverless no Neon.
- **Importação de CSV robusta:** valida a estrutura do arquivo, normaliza cada linha, rejeita registros inválidos informando o motivo e **não duplica na reimportação**.
- **Desempenho:** 71.924 linhas importadas em 13,2 s, usando inserção em lote do Hibernate e `reWriteBatchedInserts`.
- **Painel analítico:** indicadores, evolução mensal, top 10 causas e filtros combináveis por UF, classificação e período.
- **API REST completa** com status HTTP corretos (200/201/204/400/404) e erros de validação legíveis.
- **62 testes automatizados** (controller, service, validação e conversão do CSV) rodando no GitHub Actions.

## Telas

| Página inicial | Importação com relatório de rejeições |
|---|---|
| ![Página inicial](docs/relatorio/img/01-pagina-inicial.png) | ![Importação de CSV](docs/relatorio/img/12-importacao-valida.png) |

## Stack

| Camada | Tecnologias |
|---|---|
| Back-end | Java 21, Spring Boot 4 (Web MVC, Data JPA, Bean Validation), Apache Commons CSV |
| Banco | PostgreSQL 18 no Neon (sa-east-1) |
| Front-end | HTML, CSS puro e TypeScript (sem framework), Chart.js |
| Testes | JUnit 5, Mockito, MockMvc |
| Design | Protótipo no Google Stitch, tema escuro com fontes locais |

## Arquitetura

| Camada | Pacote / pasta | Responsabilidade |
|---|---|---|
| Model | `model` | entidade `Acidente` (JPA + Bean Validation) |
| Repository | `repository` | `AcidenteRepository` (JpaRepository, filtro paginado e agregações para os gráficos) |
| Service | `service` | `AcidenteService` (CRUD, filtro, estatísticas), `ImportacaoService` e `ConversorLinhaCsv` (importação e tratamento) |
| Controller | `controller` | `AcidenteController` (endpoints REST com `ResponseEntity`) |
| Erros | `exception` | `TratadorErros` converte erros de validação e importação em HTTP 400 legível |
| View | `static/` | `index.html` (página inicial), `painel.html` (painel com CRUD, filtros, importação e gráficos), `css/`, `js/` (compilado de `src/main/frontend/ts`) |

## Regras de importação

- **Erro estrutural bloqueia a importação inteira** (HTTP 400): arquivo vazio, extensão diferente de `.csv`, separador diferente de `;`, cabeçalho ausente ou incompleto, UTF-8 com BOM, CSV malformado.
- **Linha inválida é rejeitada e contabilizada com o motivo**, sem interromper as demais: id PRF inválido (ex.: `8e+05`), classificação ausente (`NA`), rodovia não identificada (`br = 0`), formatos ou valores fora do domínio.
- **Normalização:** espaços extras, maiúsculas em UF e município, vírgula decimal, datas em `aaaa-mm-dd` ou `dd/mm/aaaa`.
- **Reimportação idempotente:** o `id` original da PRF é gravado em `idPrf` (único), e registros repetidos são contados como "duplicados".

Medições com o Neon (sa-east-1): carga de 2025 (71.924 linhas) em 13,2 s, carga de 2026 (48.303 linhas) em 8,5 s e amostra (1.014 linhas) em 0,9 s.

## Como executar

**Requisitos:** Java 21 (o Maven vem embutido via `mvnw`) e um banco PostgreSQL (usamos o [Neon](https://neon.tech), que tem plano gratuito). Node.js só é necessário para editar o TypeScript, porque o JS compilado já está versionado.

1. Copie `.env.example` para `.env` e preencha com os dados do Neon (Dashboard › Connect › Java):
   - `DB_URL` — `jdbc:postgresql://<host>/neondb?sslmode=require&reWriteBatchedInserts=true` (use o host **direto**, sem `-pooler`: o Spring já tem pool próprio)
   - `DB_USERNAME` e `DB_PASSWORD`
2. Rode a aplicação:

   ```bash
   ./mvnw spring-boot:run
   ```

3. Acesse http://localhost:8080 (página inicial) ou http://localhost:8080/painel.html (painel). A tabela `acidente` é criada automaticamente.

- Testes: `./mvnw test`
- Front-end: `npm install` e `npm run build` (ou `npm run watch`)

### Dados

Os arquivos oficiais não são versionados. Baixe os ZIPs no portal da PRF, extraia os CSVs em `dados/brutos/` e gere a amostra e a carga com:

```bash
python scripts/gerar_amostra.py
```

| Arquivo gerado | Conteúdo |
|---|---|
| `dados/amostra/amostra_demo_prf.csv` | 1.014 linhas reais (amostra estratificada por ano e UF + linhas com problemas reais), para demonstrar a importação ao vivo |
| `dados/carga/datatran2025_carga.csv` / `datatran2026_carga.csv` | arquivos oficiais menos as linhas da amostra (carga prévia) |
| `dados/testes/invalido_*.csv` | arquivos com erro estrutural, para demonstrar a importação inválida |

## API

| Método | Endpoint | Finalidade | Status |
|---|---|---|---|
| GET | `/api/acidentes?page=0&size=50` | Listar (paginado) | 200 |
| GET | `/api/acidentes/{id}` | Buscar por ID | 200 / 404 |
| POST | `/api/acidentes` | Cadastrar | 201 / 400 |
| PUT | `/api/acidentes/{id}` | Atualizar | 200 / 400 / 404 |
| DELETE | `/api/acidentes/{id}` | Excluir | 204 / 404 |
| POST | `/api/acidentes/importar` | Importar CSV (multipart, campo `arquivo`) | 200 / 400 |
| GET | `/api/acidentes/filtro?uf=&classificacao=&dataInicio=&dataFim=` | Filtrar (critérios combináveis) | 200 |
| GET | `/api/acidentes/estatisticas/causas?(filtros)` | Top 10 causas | 200 |
| GET | `/api/acidentes/estatisticas/mensal?(filtros)` | Total por ano e mês | 200 |
| GET | `/api/acidentes/estatisticas/resumo?(filtros)` | Indicadores: total, óbitos, feridos, período e rodovia mais crítica | 200 |

A coleção [`docs/insomnia/saar-prf-insomnia.json`](docs/insomnia/saar-prf-insomnia.json) tem 17 requisições cobrindo todos os endpoints e status. Depois do cadastro, copie o `id` retornado para a variável `id_teste` do ambiente.

<details>
<summary>Exemplos de requisição e resposta</summary>

Cadastro (`POST /api/acidentes`):

```json
{
  "dataOcorrencia": "2025-01-01", "horario": "06:20", "uf": "SP", "municipio": "GUARULHOS",
  "rodovia": "BR-116", "quilometro": 225.0, "causaAcidente": "Reação tardia ou ineficiente do condutor",
  "tipoAcidente": "Tombamento", "classificacao": "Com Vítimas Feridas", "mortos": 0, "feridos": 1,
  "latitude": -23.48586772, "longitude": -46.54075317
}
```

Erro de validação (400):

```json
{ "mensagem": "Dados inválidos", "erros": { "uf": "UF inválida" } }
```

Resultado de importação (200):

```json
{
  "arquivo": "amostra_demo_prf.csv", "linhasLidas": 1014, "importadas": 1006, "rejeitadas": 8, "duplicadas": 0,
  "motivosRejeicao": { "classificação ausente": 2, "rodovia não identificada": 5, "id PRF inválido": 1 },
  "exemplosRejeicao": [ { "linha": 2, "motivo": "classificação ausente" } ],
  "tempoMs": 876, "mensagem": "Importação concluída: 1006 registros importados."
}
```

</details>

## Fonte dos dados

- Portal de Dados Abertos da PRF: https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf
- Conjuntos: "Acidentes — Agrupados por ocorrência" 2025 e 2026 (`datatran2025.zip`, `datatran2026.zip`)
- Dicionário: https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes
- Licença dos dados: CC BY-ND 3.0 · Acesso em 25/10/2026

## Contexto acadêmico

Projeto da disciplina Programação Avançada Orientada a Objetos · FATEC Ipiranga · Grupo 02, 2026.

O relatório técnico é gerado a partir de `docs/relatorio/relatorio.html`, com as capturas em `docs/relatorio/img/`. O comando `python docs/relatorio/gerar_pdf.py` cita o commit atual (HEAD) e gera `docs/relatorio/Relatorio_Tecnico_SAAR_PRF_Grupo02.pdf` com o Edge ou o Chrome.

## Autores

- Caio Rosa
- Guilherme Dino
- Samuel Goes

## Licença

Código sob a licença [MIT](LICENSE). Os dados são da PRF, sob CC BY-ND 3.0.
