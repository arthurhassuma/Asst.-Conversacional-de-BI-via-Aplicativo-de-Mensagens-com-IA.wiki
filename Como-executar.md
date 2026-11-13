# Como executar

Requisitos: Python 3.11+ (lock verificado com 3.13) e Docker com Compose.

## Instalação

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-lock.txt
python -m pip install -e . --no-deps
Copy-Item .env.example .env
```

Edite o `.env`: troque `POSTGRES_PASSWORD` e `READONLY_PASSWORD` por senhas próprias e mantenha as duas URLs consistentes com elas. `DATABASE_URL` deve usar o usuário `readonly_agent`.

## Banco de dados

```powershell
docker compose up -d --wait
bi-db init
bi-db seed --profile autopecas --clients 100 --seed 42 --start-month 2025-01 --end-month 2026-10
bi-db validate
```

`init` recusa schema ou role existentes e `seed` recusa banco preenchido: não há reset destrutivo.

## Gemini e Telegram

- **Gemini:** crie uma chave no Google AI Studio e salve em `GEMINI_API_KEY`. No plano gratuito o Google pode usar o conteúdo para melhorar seus produtos; use só dados sintéticos.
- **Telegram:** crie o bot no @BotFather, salve o token em `TELEGRAM_BOT_TOKEN` e liste os IDs permitidos em `TELEGRAM_ALLOWED_USER_IDS` (vazio bloqueia todos).

## Executar

- **CLI local:** `bi-cli`
- **Telegram:** modo polling ou webhook HTTPS (instruções no [README](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/README.md)).

## Testes

```powershell
python -m pytest -q --strict-markers
```

Sem banco de teste, 297 testes passam e 52 de integração são pulados. Com `TEST_DATABASE_URL` e `TEST_STATE_ADMIN_URL` apontando para um banco **descartável**, os 349 passam. A receita completa, incluindo a avaliação real com o Gemini, está no [guia de reprodução](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/reproducao.md).
