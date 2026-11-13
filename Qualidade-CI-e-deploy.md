# Qualidade, CI e deploy

## Testes

359 testes (`python -m pytest -q --strict-markers`): política SQL, agente com cliente Gemini simulado, renderização, estado durável no Postgres real, integração com a role somente leitura e fluxo completo local (webhook → agente → PostgreSQL → resposta). Testes de mutação feitos à mão mostram que trocar uma regra de negócio (por exemplo o filtro de status de pedidos) derruba um teste.

Os testes **não provam a interpretação do Gemini**; para isso há a [avaliação](Avaliacao) com o modelo real.

## Pipeline (GitHub Actions)

| Workflow | Quando | O que faz |
|---|---|---|
| `PAC checks` | push na `main`, pull request e manual | instala o lock de dependências, roda `ruff`, cria e carrega um Postgres descartável, executa os 359 testes e valida o corpus do classificador |
| `CodeQL` | push na `main`, pull request, semanal e manual | análise estática de segurança do Python (`security-extended`) |
| `Release` | depois que `PAC checks` passa na `main`, e manual | constrói a imagem, publica no GHCR (`sha-<commit>`), faz um teste de fumaça e promove para `:production` atrás do ambiente `production` |

O banco do CI é descartável e usa credenciais próprias do CI, sem relação com produção.

## Entrega contínua (sem SSH)

O pipeline não acessa a VM. Um timer na VM (`pac-update.timer`, a cada 2 minutos) baixa a imagem `:production`; se ela mudou, recria o backend e o polling, confere o `/health` e **volta à imagem anterior se falhar**, sem repetir uma imagem que já falhou. O script (`deploy/oracle/pac-update.sh`) tem testes com `docker` e `curl` simulados.

| Ambiente | Onde | Como é atualizado |
|---|---|---|
| Desenvolvimento | máquina local e Postgres descartável do CI | a cada commit |
| Produção | VM Oracle, Docker Compose | pela promoção `:production`, com aprovação opcional |

Detalhes, configuração única e reversão: [docs/cd.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/cd.md).

## Hospedagem

VM da Oracle com Docker Compose: `db` (PostgreSQL 16), `backend` (FastAPI) e `polling`. Os contêineres usam `cap_drop: ALL`, `no-new-privileges` e sistema de arquivos `read_only`. O registro das rodadas de implantação está em [docs/deploy.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/deploy.md).

> **Estado do deploy:** o fluxo normal é o pipeline `Release` com atualização da VM por pull (seção acima). O deploy manual por `scp` ficou como recuperação de emergência. Validado na VM real em 12/11/2026: a primeira atualização levou cerca de 1 minuto e um commit chegou à VM sozinho em 1 min 11 s depois da promoção (registro em `docs/cd.md`). A VM também foi reiniciada: os três contêineres e o timer voltaram sozinhos em cerca de 1 minuto. A reversão só foi exercitada nos testes simulados.

## Observabilidade

Saúde (`/health`), logs sem conteúdo e métricas Prometheus em `/metrics`, com alertas opcionais. Veja [Observabilidade](Observabilidade).
