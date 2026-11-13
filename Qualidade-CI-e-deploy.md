# Qualidade, CI e deploy

## Testes

341 testes (`python -m pytest -q --strict-markers`): política SQL, agente com cliente Gemini simulado, renderização, estado durável no Postgres real, integração com a role somente leitura e fluxo completo local (webhook → agente → PostgreSQL → resposta). Testes de mutação feitos à mão mostram que trocar uma regra de negócio (por exemplo o filtro de status de pedidos) derruba um teste.

Os testes **não provam a interpretação do Gemini**; para isso há a [avaliação](Avaliacao) com o modelo real.

## Pipeline (GitHub Actions)

| Workflow | Quando | O que faz |
|---|---|---|
| `PAC checks` | push na `main`, pull request e manual | instala o lock de dependências, roda `ruff`, cria e carrega um Postgres descartável, executa os 341 testes e valida o corpus do classificador |
| `CodeQL` | push na `main`, pull request, semanal e manual | análise estática de segurança do Python (`security-extended`) |

O banco do CI é descartável e usa credenciais próprias do CI, sem relação com produção.

## Hospedagem

VM da Oracle com Docker Compose: `db` (PostgreSQL 16), `backend` (FastAPI) e `polling`. Os contêineres usam `cap_drop: ALL`, `no-new-privileges` e sistema de arquivos `read_only`. O registro das rodadas de implantação está em [docs/deploy.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/deploy.md).

> **Estado atual do deploy:** é **manual** (`scp`, `docker build`, `docker compose up`, verificação de `/health` e teste real no Telegram). A automação do deploy por pipeline ainda não existe; é um dos próximos passos.

## Observabilidade

Hoje há o endpoint `/health` (inclui `estado_duravel`) e logs sem conteúdo das perguntas, com rotação. Métricas e alertas ainda não existem.
