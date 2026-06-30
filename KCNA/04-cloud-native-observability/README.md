# Domínio 4 — Cloud Native Observability (8% da prova)

Pouco peso, mas perguntas costumam ser bem específicas (SLO/SLI/SLA, pilares, Prometheus).

## 📑 Conteúdo

1. [Fundamentos de Observabilidade](01-fundamentos-observabilidade.md)
2. [SLI, SLO e SLA](02-slo-sla-sli.md)
3. [Prometheus — uso e arquitetura](03-prometheus-uso-arquitetura.md)
4. [Prometheus — configuração](04-prometheus-config.md)
5. [Prometheus — tipos de métrica e PromQL](05-prometheus-metricas.md)
6. [Monitorando Containers e Kubernetes](06-prometheus-em-k8s.md)
7. [OpenTelemetry](07-opentelemetry.md)
8. [Logging (Fluentd, Fluent Bit, Loki, ELK)](08-fluentd-fluentbit-loki.md)
9. [Cost Management (FinOps)](09-cost-management.md)

## 🧪 Labs

- [`labs/lab-06-prometheus-grafana.md`](labs/lab-06-prometheus-grafana.md) — kube-prometheus-stack, PromQL e as 3 fontes de métricas

## 🎯 Desafios

[`desafios.md`](desafios.md) — 12 questões estilo prova + tarefas livres.

## 📝 O que cai mais

- **3 pilares da observabilidade**: logs, métricas, traces
- **SLI** = indicador (ex.: % de requests sub-200ms); **SLO** = objetivo (ex.: 99.9%); **SLA** = contrato externo
- **Error budget** = 1 − SLO (ex.: SLO 99.9% → error budget de 0.1% de "downtime permitido")
- **Prometheus é pull-based**: scrape de endpoints `/metrics`
- **PushGateway** existe para jobs batch que terminam antes do scrape
- **4 tipos de métrica do Prometheus**: counter, gauge, histogram, summary
- **OpenTelemetry** é o padrão CNCF que unifica APIs/SDKs de telemetria (substitui OpenTracing e OpenCensus)
- **kube-state-metrics ≠ metrics-server**:
  - `metrics-server` = CPU/mem por Pod/Node (usado por HPA, `kubectl top`)
  - `kube-state-metrics` = estado de objetos K8s (replicas desejadas, status do Deployment) — exporta como métricas Prometheus

## 🎯 Aprofundar

Conteúdo cobre o currículo da KodeKloud + extras de prova (OpenTelemetry, Loki, OpenCost). Peça no chat para detalhar PromQL avançado ou tracing.
