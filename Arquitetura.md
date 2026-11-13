# Arquitetura

## Quatro camadas

| Camada | Responsabilidade | Tecnologia |
|---|---|---|
| Interface | Recebe a mensagem do gestor e devolve a resposta | Telegram (polling ou webhook HTTPS) e CLI local (`bi-cli`) |
| Backend | Valida, enfileira e orquestra; expõe `POST /telegram/webhook` e `GET /health` | Python + FastAPI |
| Agente | Interpreta a pergunta e, em filtros livres, escreve SQL, com `get_schema` e `execute_sql` | Gemini (`gemini-3.5-flash-lite`) com *function calling* |
| Dados | Consultas somente leitura sobre dados sintéticos | PostgreSQL 16 + `psycopg` |

## O caminho de uma pergunta

Exemplo: *"Qual o faturamento em janeiro de 2025?"*

1. **Polling/Webhook:** a mensagem chega ao backend com o cabeçalho de segredo do Telegram, comparado em tempo constante.
2. **Fila:** o update é registrado (e deduplicado por `update_id`) e o backend responde 200 sem esperar o processamento.
3. **Quem pode falar:** só chat privado, usuário na lista `TELEGRAM_ALLOWED_USER_IDS` e que não seja bot.
4. **Sessão:** histórico por `(chat_id, user_id)`, com um *lock* por conversa.
5. **Classificador local de intenções:** sugere até 2 exemplos ao prompt. Não decide datas, SQL ou números.
6. **Planejamento:** o Gemini devolve JSON com métrica, medida, período e a **evidência literal** do período na fala do gestor.
7. **Normalizações determinísticas:** datas relativas ("ontem", "ano passado"), comparações mensais e rankings resolvidos em Python.
8. **Esclarecimento:** se falta métrica, medida ou período comprovado, o assistente pergunta de volta **antes de qualquer SQL**.
9. **Consulta**, por um de três caminhos: consulta gerencial pronta, total padrão (SQL fixo com datas validadas) ou SQL livre (loop de até 6 rodadas, com até 3 correções).
10. **Execução segura:** o SQL é validado por AST, executado pela role `readonly_agent` em transação `READ ONLY`, com limite de tempo e de linhas.
11. **Renderização:** o texto final é montado pelo **código**, com as células exatas. O modelo devolve só `{"kind":"answer","result_id":"q1"}`.
12. **Envio:** a resposta é dividida em blocos sob o limite do Telegram, com reenvio em caso de falha de rede.

## Estado durável (opcional)

Por padrão a fila e as sessões ficam em memória. Com `STATE_DATABASE_URL`, ficam no próprio PostgreSQL (schema `estado`, role `app_estado`): o update é gravado antes do 200, reservado com `FOR UPDATE SKIP LOCKED` e processado em até 3 tentativas. A garantia é **pelo menos uma vez**, não exatamente uma.

## Onde está cada coisa

| Pasta | Conteúdo |
|---|---|
| `app/` | Backend, agente, política SQL, renderização, mensageria |
| `db/` | Schema, roles, estado e migrações |
| `scripts/` | `manage_db` (init, seed, validate), avaliação, treino |
| `evaluation/` | Conjuntos de casos e pontuação |
| `training/` | Corpus e treino do classificador de intenções |
| `tests/` | 341 testes |
| `deploy/oracle/` | Compose e configuração da hospedagem |
| `docs/` | Relatório, avaliação, experimentos, reprodução |

Detalhes e referências de código: [README](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/README.md) e [docs/projeto.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/projeto.md).
