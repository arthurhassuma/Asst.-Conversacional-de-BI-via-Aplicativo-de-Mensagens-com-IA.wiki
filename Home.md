# Assistente Conversacional de BI

Assistente em português do Brasil que permite a gestores consultar indicadores de negócio por mensagens no **Telegram**, sem escrever SQL. Projeto do **PAC Extensionista VIII** (Engenharia de Software, Católica SC), com base **100% sintética** de uma revenda de autopeças.

> Pergunte ao banco em português e receba a resposta em segundos: `Qual o faturamento em janeiro de 2025?`

## Páginas da Wiki

| Página | O que você encontra |
|---|---|
| [Arquitetura](Arquitetura) | As quatro camadas e o caminho de uma pergunta, passo a passo |
| [Como executar](Como-executar) | Instalação, banco, variáveis, Telegram e testes |
| [Segurança](Seguranca) | As camadas que impedem SQL perigoso e acesso indevido |
| [Privacidade e LGPD](Privacidade-e-LGPD) | O que vai e o que não vai ao provedor de IA |
| [Avaliação](Avaliacao) | Casos, critérios, resultados e o que não é comparável |
| [Qualidade, CI e deploy](Qualidade-CI-e-deploy) | Testes, pipeline, CodeQL e hospedagem |
| [Observabilidade](Observabilidade) | Logs, métricas Prometheus, alertas e limites |
| [Decisões de projeto](Decisoes-de-projeto) | Por que Gemini, SQL por modelo fixo, base sintética etc. |
| [Limitações e próximos passos](Limitacoes-e-proximos-passos) | O que o projeto ainda não faz |

## Em uma frase

O modelo de IA **não inventa números**: ele só interpreta a pergunta (métrica, medida, período) e, em filtros livres, escreve um `SELECT`; o código valida esse SQL como árvore, executa com um usuário **somente leitura** e **monta a resposta a partir das células devolvidas pelo PostgreSQL**.

## Links

- Repositório: [arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA)
- [README](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/README.md) · [Guia de reprodução](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/reproducao.md) · [Relatório final](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/relatorio-final-pac-viii.md)

> **Transparência.** O projeto foi desenvolvido por Arthur Hassuma com o apoio de assistentes de IA (Codex e Claude Code) na escrita e revisão de código e documentação. O problema, as decisões, a base sintética, as perguntas de avaliação e a verificação dos resultados são de responsabilidade do autor.
