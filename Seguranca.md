# Segurança

O sistema parte de um princípio: **o modelo de IA nunca é confiável para dinheiro nem para acesso a dados**. Por isso há camadas independentes, em ordem:

1. **Webhook e bot:** segredo no cabeçalho (`hmac.compare_digest`), lista de IDs permitidos e somente chat privado.
2. **Plano validado:** métrica e medida compatíveis, `start < end` e **evidência literal** do período na fala do gestor. Sem isso, o assistente pergunta de volta.
3. **SQL por AST:** o SQL é lido como árvore e só passa um `SELECT` nas 5 tabelas de negócio, com funções, nós, tipos e operadores permitidos. `DELETE`, `DROP`, `SELECT INTO`, `FOR UPDATE`, `pg_sleep`, catálogo do sistema, CTE recursiva e `COPY` são recusados.
4. **Role somente leitura:** `readonly_agent` só tem `SELECT` nas 5 tabelas, sem associação a outras roles. O sistema **recusa conectar** se a role tiver permissão de escrita.
5. **Transação protegida:** `READ ONLY`, `statement_timeout` e `lock_timeout`.
6. **Limites:** no máximo 100 linhas e tamanho de resultado limitado.
7. **Resposta montada pelo código**, com as células exatas; o modelo não escreve números.
8. **Logs sem conteúdo** das perguntas.
9. **Minimização:** as linhas do banco não vão ao provedor de IA (veja [Privacidade e LGPD](Privacidade-e-LGPD)).

**Duas barreiras independentes para SQL perigoso:** a análise por AST e a role somente leitura. Se uma falhar, a outra ainda segura.

## Segredos

`.env`, `.local/` e logs ficam fora do Git. O repositório só traz `.env.example`. Os arquivos privados da hospedagem são gerados por `deploy/oracle/configure.py` com modo `0600` em diretório `0700`. O histórico do repositório foi varrido em busca de credenciais antes da publicação, sem nenhuma ocorrência.

## Análise estática

O **CodeQL** (`security-extended`) roda no GitHub Actions a cada push, pull request e semanalmente; o `ruff` roda no CI. Veja [Qualidade, CI e deploy](Qualidade-CI-e-deploy).

## Um defeito real encontrado

Uma revisão automatizada achou que, num `WITH` não recursivo, todos os nomes de CTE ficavam visíveis antes de analisar os corpos: `WITH pg_roles AS (SELECT * FROM pg_roles) SELECT * FROM pg_roles` lia a **tabela real do catálogo** e passava na lista de permitidos. Foi corrigido em `app/sql_policy.py` (`validate_relations`) e coberto por testes de regressão em `tests/test_sql_policy.py`.
