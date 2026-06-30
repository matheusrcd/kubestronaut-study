# 4. Prometheus — configuração

## Resumo executivo

O Prometheus é configurado por um arquivo **`prometheus.yml`**, que define **com que frequência** raspar (`scrape_interval`), **quem** raspar (`scrape_configs` / jobs) e **regras** de alerta/recording.

> 📝 **KCNA Exam:** o KCNA não pede decorar YAML do Prometheus, mas entender o conceito de **job**, **target** e **scrape_interval** ajuda.

## Estrutura do `prometheus.yml`

```yaml
global:
  scrape_interval: 15s          # de quanto em quanto tempo raspar
  evaluation_interval: 15s      # de quanto em quanto avaliar regras

rule_files:                     # regras de alerta / recording
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: "prometheus"      # raspa a si mesmo
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node"
    static_configs:
      - targets: ["node1:9100", "node2:9100"]
```

### Conceitos

| Termo | Significado |
|-------|-------------|
| **job** | um conjunto lógico de alvos (ex.: "node", "api") |
| **target** | um endpoint `host:porta` que expõe `/metrics` |
| **instance** | label que identifica cada target individual |
| **scrape_interval** | frequência de coleta |

Cada série recebe automaticamente os labels `job` e `instance`.

## Service Discovery (essencial em K8s)

Em vez de listar alvos estáticos, o Prometheus **descobre** alvos dinamicamente. No K8s usa `kubernetes_sd_configs`:

```yaml
scrape_configs:
  - job_name: "kubernetes-pods"
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
```

Roles comuns: `node`, `pod`, `service`, `endpoints`, `ingress`. Isso permite raspar Pods que sobem/descem sem editar config.

> 💡 É por isso que o Prometheus brilha em K8s: ambiente dinâmico + service discovery.

## Relabeling (conceito)

`relabel_configs` reescreve/filtra labels **antes** do scrape (ex.: manter só Pods anotados com `prometheus.io/scrape: "true"`). `metric_relabel_configs` faz o mesmo **depois** do scrape. Bom saber que existe; detalhe é CKA-level.

## Reload da config

```bash
# recarrega sem reiniciar (se --web.enable-lifecycle estiver ligado)
curl -X POST http://localhost:9090/-/reload
```

## Recording rules vs Alerting rules

| Tipo | Função |
|------|--------|
| **Recording rule** | pré-calcula uma expressão PromQL cara e salva como nova série (performance) |
| **Alerting rule** | dispara alerta quando uma expressão é verdadeira por um tempo (`for:`) |

```yaml
groups:
  - name: example
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status="500"}[5m]) > 0.05
        for: 10m
        labels: { severity: critical }
        annotations:
          summary: "Taxa de erro alta em {{ $labels.instance }}"
```

## Operator e config-as-code (em K8s)

No Kubernetes, em vez de editar `prometheus.yml` à mão, usa-se o **Prometheus Operator** com CRDs:

- `ServiceMonitor` / `PodMonitor` — declaram o que raspar.
- `PrometheusRule` — declaram regras de alerta.

Isso vem no **kube-prometheus-stack** (Helm). Detalhe em [06-prometheus-em-k8s.md](06-prometheus-em-k8s.md).

## Pegadinhas comuns

- **"Targets precisam ser sempre estáticos"** → ❌ service discovery descobre dinamicamente.
- **"Alerting rule fica no Alertmanager"** → ❌ as regras ficam no **server**; o Alertmanager só roteia o alerta gerado.
- **"scrape_interval é por target obrigatoriamente"** → ⚠️ há um global; pode sobrescrever por job.

## Próximo

→ [05-prometheus-metricas.md](05-prometheus-metricas.md)
