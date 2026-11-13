# Limitações e próximos passos

## Limitações conhecidas

- Dados **100% sintéticos**; o assistente não foi avaliado com dados reais.
- A origem numérica das células não prova a correção semântica do SQL: um filtro ou *join* errado continua possível. A taxa de acerto vale só para as amostras avaliadas.
- A interpretação das perguntas depende do Gemini e da cota do projeto.
- Sem o estado durável, a fila e o histórico ficam em memória e um reinício pode perder updates já aceitos.
- A entrega é "pelo menos uma vez": uma queda entre enviar a resposta e marcar como concluído pode repetir a resposta.
- O aceite do gestor está registrado por declaração do responsável; não houve coleta qualitativa estruturada nem medição de latência ponta a ponta no Telegram.
- Os conjuntos A e B não foram reexecutados depois da minimização de dados (só o C, em 12/11/2026).
- O uso com dados reais exigiria contrato com o provedor, base legal e RIPD (veja [Privacidade e LGPD](Privacidade-e-LGPD)).

## Próximos passos

1. Exercitar a reversão automática na VM real e reiniciar a VM com o timer ligado.
2. Notificação dos alertas (hoje só aparecem na interface do Prometheus) e subir o Prometheus na VM real.
3. Ambiente de homologação (hoje há desenvolvimento e produção).
4. Coleta estruturada do feedback do gestor e termo de aceite assinado.
5. Reexecutar os conjuntos A e B com a versão atual.

Veja também o [relatório final](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/relatorio-final-pac-viii.md).
