# Decisões de projeto

| Decisão | Motivo |
|---|---|
| **Gemini em vez de Claude ou GPT-4o** (previstos na proposta) | Usar a cota gratuita do Google AI Studio. Decisão do autor, registrada no relatório; as quatro camadas e as regras de segurança não mudaram |
| **SQL por modelo fixo para totais e análises comuns; IA só para filtros livres** | Previsibilidade, custo e segurança: a IA escreve SQL apenas quando não há modelo pronto |
| **A resposta é montada pelo código, não pelo modelo** | Garante que números e datas venham das células do banco; o modelo só referencia um `result_id` |
| **Esclarecer antes de consultar** | Evita responder a pergunta errada quando o período, a métrica ou a medida são ambíguos |
| **Base sintética (revenda de autopeças)** | Sem dado pessoal, reproduzível e testável; permite referência SQL calculada ao vivo |
| **Duas barreiras para SQL perigoso (AST + role somente leitura)** | Independentes: se uma falhar, a outra segura |
| **Minimização: linhas do banco não vão ao modelo** | Pensar em produção e LGPD desde o início, sem queda mensurável no acerto do conjunto C |
| **Classificador de intenções local, só sugestão** | Cumpriu o critério declarado antes do teste; não decide datas, SQL ou números. Efeito nas respostas não foi mensurável |
| **Estado durável opcional no próprio PostgreSQL** | Permite vários workers e sobreviver a reinícios sem nova infraestrutura; garantia pelo menos uma vez |
| **CD por pull via GHCR, sem SSH** | O Playbook marca o deploy por acesso ssh/ftp como 🚫. O pipeline publica a imagem e a VM a busca, sem chave de acesso no GitHub e sem porta aberta; volta à versão anterior se o `/health` falhar |

A comparação da proposta original com a implementação está em [docs/avaliacao.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/avaliacao.md), e o texto original da proposta em [docs/proposta.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/proposta.md).
