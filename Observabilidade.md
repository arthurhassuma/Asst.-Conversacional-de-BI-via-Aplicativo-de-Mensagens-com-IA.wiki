# Observabilidade

Três camadas, da mais simples à mais completa. **Nenhuma registra o texto das perguntas dos gestores.**

| Camada | O que mostra | Onde |
|---|---|---|
| Saúde | o processo está de pé e configurado | `GET /health` |
| Logs | eventos sem conteúdo (duração e número de linhas de cada consulta, rótulo da intenção), rotação de 10 MB × 3 | `docker compose logs` |
| Métricas | volume, desfecho, latência, erros do provedor e do banco | `GET /metrics` (formato Prometheus) |

## Métricas principais

| Métrica | O que responde |
|---|---|
| `bi_updates_total{result}` | O webhook recebe e aceita? Há tentativas indevidas ou fila cheia? |
| `bi_questions_total{status}` | Como terminam as perguntas (resposta, esclarecimento, não suportado, falha)? |
| `bi_question_duration_seconds` | Quanto demora uma resposta (p50, p95)? |
| `bi_gemini_requests_total` e `bi_provider_errors_total{code}` | Custo e cota do Gemini; limites (429) e indisponibilidade |
| `bi_queries_total{path}` | Quanto do tráfego usa SQL livre em vez de modelo fixo |
| `bi_sql_executions_total{outcome}` e `bi_sql_duration_seconds` | Saúde e latência do banco; recusas da política SQL |
| `bi_build_info{revision}` | Qual commit está rodando (liga a métrica ao deploy) |

Os rótulos têm poucos valores possíveis e as séries **não contêm pergunta, resposta, cliente nem identificador de usuário**. O endpoint pode exigir um token (`METRICS_TOKEN`).

## Alertas

Regras em `deploy/observability/alerts.yml`, avaliadas por um Prometheus opcional (projeto separado, limite de 192 MB para a VM de 1 GB):

| Alerta | Condição |
|---|---|
| `BackendForaDoAr` | sem resposta ao `/metrics` por 2 minutos |
| `TaxaDeFalhaAlta` | mais de 20% das perguntas em 15 minutos terminam em falha |
| `CotaOuLimiteDoGemini` | algum 429 em 15 minutos |
| `RespostasLentas` | p95 acima de 20 s por 10 minutos |
| `FilaCheia` | update recusado por fila cheia |
| `ConsultasSQLComTimeout` | mais de 3 timeouts de SQL em 15 minutos |

## Limites

- Não há notificação: os alertas aparecem na interface do Prometheus.
- Os contadores zeram quando o backend reinicia (inclusive a cada deploy); as regras usam `increase()` e `rate()`.
- Só o processo do backend é instrumentado.
- O Prometheus e as regras foram validados como YAML, mas ainda não foram executados na VM real.

Documentação completa: [docs/observabilidade.md](https://github.com/arthurhassuma/Asst.-Conversacional-de-BI-via-Aplicativo-de-Mensagens-com-IA/blob/main/docs/observabilidade.md).
