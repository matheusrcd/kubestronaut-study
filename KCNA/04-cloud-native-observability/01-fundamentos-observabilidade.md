# 1. Fundamentos de Observabilidade

## Resumo executivo

**Observabilidade** é a capacidade de entender o **estado interno** de um sistema a partir de seus **outputs externos**. Em sistemas distribuídos (microserviços), isso é essencial — você não consegue "olhar dentro" de tudo.

Apoia-se nos **3 pilares**:

```
┌────────────┬─────────────────────────────┬──────────────────────┐
│  LOGS      │  MÉTRICAS                   │  TRACES              │
│  eventos   │  números agregados no tempo │  jornada da request  │
│  "o quê"   │  "quanto"                   │  "onde/por quê"      │
└────────────┴─────────────────────────────┴──────────────────────┘
```

> 📝 **KCNA Exam:** decore os **3 pilares: logs, métricas e traces**. Cai quase sempre.

## Os 3 pilares em detalhe

| Pilar | O que é | Exemplo | Ferramenta típica |
|-------|---------|---------|-------------------|
| **Logs** | registros de eventos discretos, com timestamp | `ERROR: connection refused` | Fluentd, Loki, ELK |
| **Métricas** | medições numéricas agregadas ao longo do tempo | `http_requests_total = 5234` | **Prometheus**, Grafana |
| **Traces** | caminho de uma request através de vários serviços | request → frontend → api → db (15ms) | **Jaeger**, Tempo, Zipkin |

### Logs
- Texto ou estruturado (JSON).
- Bons para **debug pontual** ("o que aconteceu às 14h32").
- Em K8s: `kubectl logs`; em produção, agregados por um coletor (Fluentd/Fluent Bit) para um backend (Loki/Elasticsearch).

### Métricas
- Séries temporais (valor + labels + timestamp).
- Baratas de armazenar, ótimas para **dashboards e alertas**.
- Base de SLOs e autoscaling.

### Traces
- Mostram **latência por etapa** e dependências entre serviços.
- Cada trace tem **spans** (uma operação); spans se aninham.
- Essenciais para achar gargalos em microserviços.

## Observability vs Monitoring

| | Monitoring | Observability |
|--|-----------|---------------|
| Pergunta | "está tudo bem?" (known unknowns) | "por que está ruim?" (unknown unknowns) |
| Abordagem | dashboards/alertas pré-definidos | exploração ad-hoc dos dados |
| Foco | sintomas conhecidos | investigar problemas novos |

> 💡 Monitoring é um **subconjunto** da observabilidade. Você monitora o que já sabe; observabilidade ajuda a investigar o que não previu.

## Telemetria e OpenTelemetry

- **Telemetria** = a coleta e transmissão desses dados (logs/métricas/traces).
- **OpenTelemetry (OTel)** é o padrão CNCF que unifica a **instrumentação** dos 3 pilares — um SDK/coletor neutro que envia para qualquer backend (Prometheus, Jaeger, etc.). Detalhe em [07-opentelemetry.md](07-opentelemetry.md).

## Eventos no Kubernetes

O K8s gera **Events** (objetos da API) que ajudam a observar o que acontece:

```bash
kubectl get events --sort-by=.lastTimestamp
kubectl describe pod <nome>     # seção Events
```

São efêmeros (TTL ~1h por padrão) — para histórico, exporte para um backend.

## Por que importa em cloud native

- Microserviços = muitas partes móveis → falhas difíceis de rastrear.
- Infra dinâmica (Pods nascem/morrem) → não dá para depender de hosts fixos.
- Observabilidade é o que permite operar com confiança e cumprir **SLOs**.

## Pegadinhas comuns

- **"Os 3 pilares são CPU, memória e disco"** → ❌ são **logs, métricas e traces**.
- **"Monitoring = observability"** → ⚠️ monitoring é um subconjunto.
- **"Traces medem uso de CPU"** → ❌ traces seguem a **jornada de uma request** entre serviços.
- **"Logs servem para alertas de tendência"** → ⚠️ métricas são melhores para isso; logs para investigação pontual.

## Próximo

→ [02-slo-sla-sli.md](02-slo-sla-sli.md)
