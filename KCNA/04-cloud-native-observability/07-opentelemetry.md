# 7. OpenTelemetry (OTel)

## Resumo executivo

**OpenTelemetry** é o padrão **CNCF** (projeto incubating, um dos mais ativos) para **instrumentação de telemetria** — unifica **traces, métricas e logs** com APIs, SDKs e um coletor **neutros de fornecedor**.

```
App instrumentada com OTel ──► OTel Collector ──► qualquer backend
                                                   (Prometheus, Jaeger, Tempo, Loki, vendors...)
```

Ideia central: **instrumente uma vez, exporte para qualquer lugar.** Sem lock-in.

> 📝 **KCNA Exam:** OTel = padrão aberto que unifica os 3 sinais (traces/métricas/logs) e desacopla a app do backend.

## Origem

OpenTelemetry nasceu da **fusão de dois projetos**:

- **OpenTracing** (API de tracing)
- **OpenCensus** (métricas + tracing do Google)

→ OpenTelemetry = OpenTracing + OpenCensus, unificados.

## Os 3 sinais (signals)

| Sinal | OTel cobre | Backend típico |
|-------|-----------|----------------|
| **Traces** | maduro (foco original) | Jaeger, Tempo, Zipkin |
| **Metrics** | estável | Prometheus |
| **Logs** | mais recente | Loki, Elasticsearch |

## Componentes

| Componente | Função |
|------------|--------|
| **API** | interface de instrumentação (independente de implementação) |
| **SDK** | implementação da API por linguagem (Go, Java, Python, JS…) |
| **Collector** | recebe, processa e exporta telemetria |
| **Instrumentation** | automática (libs conhecidas) ou manual (código) |
| **OTLP** | OpenTelemetry Protocol — protocolo padrão de transporte |

### OTel Collector — o coração operacional

Pipeline com 3 estágios:

```
receivers ──► processors ──► exporters
(de onde vem) (transforma)  (para onde vai)
```

- **Receivers**: OTLP, Prometheus, Jaeger, etc.
- **Processors**: batch, filtragem, sampling, enriquecimento.
- **Exporters**: Prometheus, Jaeger, Tempo, Loki, vendors (Datadog, etc.).

Pode rodar como **agent** (DaemonSet, perto da app) ou **gateway** (Deployment central).

## Conceitos de tracing

| Termo | Significado |
|-------|-------------|
| **Trace** | a jornada completa de uma request |
| **Span** | uma operação dentro do trace (com início/fim/duração) |
| **Context propagation** | passar o trace ID entre serviços (headers) |
| **Sampling** | coletar só uma fração dos traces (custo) |

## Por que importa

- Antes do OTel, cada vendor/backend exigia instrumentação própria → reescrever para trocar de ferramenta.
- Com OTel, a instrumentação é **única e portável**; você troca o backend mudando o exporter.

## OTel vs Prometheus (não competem)

- **Prometheus** = backend de **métricas** (armazena, consulta, alerta).
- **OpenTelemetry** = **instrumentação/coleta** dos 3 sinais; pode **exportar métricas para o Prometheus**.
- São complementares, não substitutos.

## Pegadinhas comuns

- **"OTel é um backend de armazenamento"** → ❌ é instrumentação/coleta; o armazenamento é Prometheus/Jaeger/etc.
- **"OTel só faz tracing"** → ⚠️ começou assim, mas hoje cobre traces, métricas e logs.
- **"OTel substitui o Prometheus"** → ❌ complementa; OTel pode exportar para o Prometheus.

## Próximo

→ [08-fluentd-fluentbit-loki.md](08-fluentd-fluentbit-loki.md)
