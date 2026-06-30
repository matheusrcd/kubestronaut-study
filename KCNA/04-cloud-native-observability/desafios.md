# Desafios — Domínio 4

Responda sem consultar. Gabarito no final.

## A. Perguntas estilo prova

**1.** Os três pilares da observabilidade são:

- a) CPU, memória, disco
- b) logs, métricas, traces
- c) alertas, dashboards, relatórios
- d) SLI, SLO, SLA

---

**2.** Um **SLI** é:

- a) o contrato com o cliente
- b) a meta interna de confiabilidade
- c) a métrica/indicador que você mede
- d) o orçamento de erro

---

**3.** Se o SLO é 99,9%, o **error budget** é:

- a) 99,9%
- b) 0,1%
- c) 1%
- d) 0,01%

---

**4.** O Prometheus coleta métricas usando o modelo:

- a) push (alvos enviam)
- b) pull (Prometheus raspa os alvos)
- c) streaming
- d) polling via webhook

---

**5.** Para um **job batch curto** que termina antes do scrape, o Prometheus usa:

- a) node_exporter
- b) Pushgateway
- c) Alertmanager
- d) cAdvisor

---

**6.** Qual tipo de métrica **só aumenta**?

- a) Gauge
- b) Counter
- c) Histogram
- d) Summary

---

**7.** Qual fonte expõe o **estado de objetos do Kubernetes** (réplicas, fase do Pod)?

- a) node_exporter
- b) cAdvisor
- c) kube-state-metrics
- d) metrics-server

---

**8.** O **metrics-server** é usado principalmente por:

- a) Grafana para dashboards históricos
- b) `kubectl top` e o HPA
- c) Loki para logs
- d) Alertmanager

---

**9.** OpenTelemetry resultou da fusão de:

- a) Prometheus + Grafana
- b) OpenTracing + OpenCensus
- c) Jaeger + Zipkin
- d) Fluentd + Fluent Bit

---

**10.** Em Kubernetes, a forma recomendada de uma aplicação emitir logs é:

- a) escrever em um arquivo dentro do container
- b) escrever em stdout/stderr
- c) enviar direto ao etcd
- d) gravar em um ConfigMap

---

**11.** Qual ferramenta open source mede **custo** por namespace/Pod em K8s?

- a) OpenCost
- b) Prometheus
- c) Jaeger
- d) Fluentd

---

**12.** O componente que **roteia e agrupa alertas** (dedup, silence) é:

- a) Prometheus Server
- b) Alertmanager
- c) Grafana
- d) Pushgateway

---

## B. Tarefas livres

**T1.** Instale o `kube-prometheus-stack` e rode 4 queries, uma de cada fonte: cAdvisor, node_exporter, kube-state-metrics e `up`. (Veja `labs/lab-06`.)

**T2.** Defina, para um serviço fictício, um **SLI**, um **SLO** e um **SLA** coerentes entre si, e calcule o error budget mensal em minutos.

**T3.** Explique a diferença entre **metrics-server** e **kube-state-metrics** em duas frases.

**T4.** Escreva uma query PromQL que dê a **taxa de requests por segundo** agrupada por status code (assuma `http_requests_total{status=...}`).

**T5.** Desenhe (em texto) o pipeline de logging de um cluster: do stdout do container até a UI.

## C. Cite de cabeça

- 3 pilares da observabilidade:
- SLI × SLO × SLA em uma linha cada:
- Fórmula do error budget:
- 4 tipos de métrica do Prometheus:
- cAdvisor × node_exporter × kube-state-metrics:
- 3 sinais do OpenTelemetry:

---

## ✅ Gabarito A

| # | Resp. | Porquê |
|---|-------|--------|
| 1 | **b** | logs, métricas, traces |
| 2 | **c** | SLI = indicador/métrica medida |
| 3 | **b** | error budget = 100% − 99,9% = 0,1% |
| 4 | **b** | Prometheus é pull (scrape) |
| 5 | **b** | Pushgateway para jobs batch efêmeros |
| 6 | **b** | Counter só sobe |
| 7 | **c** | kube-state-metrics = estado de objetos |
| 8 | **b** | metrics-server alimenta `kubectl top` e HPA |
| 9 | **b** | OpenTracing + OpenCensus |
| 10| **b** | stdout/stderr (o K8s/agente coleta) |
| 11| **a** | OpenCost |
| 12| **b** | Alertmanager roteia/agrupa |
