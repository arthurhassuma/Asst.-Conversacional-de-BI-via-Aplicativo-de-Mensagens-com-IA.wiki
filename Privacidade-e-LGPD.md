# Privacidade e LGPD

A base é **sintética**, então hoje não há dado pessoal. Mesmo assim, o sistema foi desenhado com **minimização de dados**, como se fosse para produção.

## O que vai ao Gemini

- a pergunta do gestor;
- o histórico recente da conversa (inclui as respostas anteriores do bot);
- o glossário do schema.

## O que não vai

- **As linhas devolvidas pelo banco.** No caminho de SQL livre, o modelo recebe apenas `columns`, `row_count` e `truncated`; o backend lê as células e monta a resposta. Totais e análises com modelo fixo nunca enviam linhas. Controle: `SEND_ROWS_TO_MODEL` (padrão `false`).
- **Detalhes de erro de dados.** Erros do banco só levam detalhe ao modelo quando são de esquema (SQLSTATE `42xxx`); erros de dado (classe `22`) podem citar valores e são omitidos.

Isso funciona porque o modelo nunca escreve números: ele só devolve `{"kind":"answer","result_id":"qN"}`.

## Efeito medido

Reexecutado em 12/11/2026 no conjunto C (T41–T60): **13/16**, as mesmas três falhas de antes. Veja [Avaliação](Avaliacao).

## O que continua exposto

- O que o gestor digitar e o histórico da conversa chegam ao provedor.
- Com dados reais seriam necessários: contrato com o provedor e plano **sem treinamento** com o conteúdo, base legal, RIPD e definição de retenção. São decisões organizacionais, não de código.
- No plano gratuito, o Google pode usar o conteúdo para melhorar seus produtos.

Documentação técnica: [README, seção Privacidade e LGPD](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/README.md).
