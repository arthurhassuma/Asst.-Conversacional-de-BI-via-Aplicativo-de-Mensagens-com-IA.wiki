# Avaliação

## Método

Casos em português com **SQL de referência calculado ao vivo no banco**; a resposta do assistente é comparada **célula a célula** com a referência. Os conjuntos misturam pedidos executáveis, pedidos ambíguos (a resposta correta é perguntar de volta) e pedidos não suportados (a resposta correta é recusar).

**Protocolo:** uma partição de desenvolvimento para ajustar; uma partição **reservada**, executada só depois de congelar o código, nunca para ajustar prompts. Quando um conjunto reservado é usado para corrigir falhas, ele deixa de ser independente e a medida passa para um conjunto novo.

| Conjunto | Casos | Referências SQL |
|---|---|---|
| A (`cases-autopecas.json`, 3.1.0) | 40 | 34 |
| B (`managerial-cases-v1.json`) | 35 | 28 |
| C (`cases-autopecas-reservado-2.json`, 1.0.0) | 20 | 17 |

## Resultados de novembro/2026 (perfil autopeças, Gemini real)

| Medida | Resultado | Critério |
|---|---|---|
| Conjunto C, T41–T60 (09/11 e regressão de 12/11) | **13/16** (81%), esclarecimentos 3/3, não suportado 1/1 | ao menos 12/16 |
| Conjunto A, reservado, antes das correções | 12/16 | ao menos 12/16 |
| Gerencial (B), reservado, antes das correções | 6/8 | ao menos 6/8 |

As falhas do conjunto C são sempre as mesmas: **T48** (o valor está certo, mas o formato do ranking difere do gabarito) e **T52/T53** (o assistente pediu esclarecimento para "total/soma de pedidos", que admite valor ou quantidade).

## O que **não** se compara

Os resultados de **outubro** (base de software, 20/20 em cada partição) e de **novembro** (autopeças) não são comparáveis: base, casos, classificador e código mudaram.

## Classificador de intenções

TF-IDF + regressão logística, 7 classes, treinado com 1.112 perguntas sintéticas e testado em 224 nunca vistas: acurácia 87,9%, cobertura 80,8% e precisão 95,0% nas sugestões aceitas. **Não teve efeito mensurável** nas respostas do conjunto C.

## Limites honestos

Amostras pequenas; as taxas valem só para elas. Esperam-se variações de um ou dois casos entre execuções iguais. O aceite do gestor é declaratório, sem coleta qualitativa estruturada.

Detalhes: [docs/avaliacao.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/avaliacao.md), [docs/experimentos.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/experimentos.md) e [docs/reproducao.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/reproducao.md).
