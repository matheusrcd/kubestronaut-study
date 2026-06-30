# 6. Monitorando Containers e Kubernetes com Prometheus

## Resumo executivo

Para observar um cluster K8s, o Prometheus combina **3 fontes de métricas**, cada uma com um papel:

| Fonte | Expõe | Onde roda |
|-------|-------|-----------|
| **cAdvisor** | métricas de **containers** (CPU/mem/rede por container) | embutido no **kubelet** |
| **node_exporter** | métricas do **host/node** (hardware/OS) | DaemonSet em cada node |
| **kube-state-metrics** | **estado de objetos K8s** (Deployments, Pods, replicas) | Deployment |

> 📝 **KCNA Exam:** essa divisão de 3 fontes é a pegadinha mais comum do domínio. Saiba qual faz o quê.

## cAdvisor — métricas de containers

- **Container Advisor**, integrado ao **kubelet** (porta do kubelet, endpoint `/metrics/cadvisor`).
- Expõe uso por container: `container_cpu_usage_seconds_total`, `container_memory_usage_bytes`…
- Não precisa instalar — já vem com o kubelet.

## node_exporter — métricas do node

- Roda como **DaemonSet** (1 por node).
- Expõe: CPU, memória, disco, rede, filesystem do host.
- Porta **9100**.

## kube-state-metrics (KSM) — estado de objetos

- Escuta a API do K8s e expõe o **estado declarativo** dos objetos como métricas:
  - `kube_deployment_status_replicas`, `kube_pod_status_phase`, `kube_node_status_condition`…
- Responde perguntas como "quantos Pods estão em CrashLoopBackOff?", "quantas réplicas desejadas vs disponíveis?".

### kube-state-metrics ≠ metrics-server (pegadinha clássica)

| | metrics-server | kube-state-metrics |
|--|----------------|--------------------|
| Expõe | uso **atual** de CPU/mem por Pod/Node | **estado** de objetos (replicas, fase, condições) |
| Usado por | `kubectl top`, **HPA** | Prometheus/dashboards |
| Formato | Metrics API (não Prometheus) | métricas formato Prometheus |
| Persiste histórico | não | não (o Prometheus que persiste) |

> 📝 **KCNA Exam:** **metrics-server = uso de recursos (HPA/top)**; **kube-state-metrics = estado de objetos (Prometheus)**. Não confunda.

## kube-prometheus-stack (a forma prática)

A maneira idiomática de montar tudo isso num cluster é o **Helm chart `kube-prometheus-stack`**, que instala de uma vez:

- **Prometheus Operator** (gerencia Prometheus via CRDs)
- **Prometheus** + **Alertmanager**
- **node_exporter** + **kube-state-metrics**
- **Grafana** com dashboards prontos

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

### Prometheus Operator e CRDs

| CRD | Função |
|-----|--------|
| `Prometheus` | declara uma instância do Prometheus |
| `ServiceMonitor` | "raspe os endpoints deste Service" |
| `PodMonitor` | "raspe estes Pods" |
| `Alertmanager` | declara o Alertmanager |
| `PrometheusRule` | regras de alerta/recording |

Isso é **config-as-code**: você cria um `ServiceMonitor` e o Operator atualiza a config do Prometheus automaticamente — sem editar `prometheus.yml`.

## Fluxo completo (mental model)

```
[kubelet/cAdvisor] ─┐
[node_exporter]    ─┼─► Prometheus (scrape) ─► TSDB ─► Grafana (dashboards)
[kube-state-metrics]┘                       └─► Alertmanager ─► Slack/email
[app /metrics]     ─┘
```

## Pegadinhas comuns

- **"kube-state-metrics mostra uso de CPU dos Pods"** → ❌ isso é cAdvisor/metrics-server; KSM mostra **estado** de objetos.
- **"Preciso instalar o cAdvisor"** → ❌ já vem no kubelet.
- **"metrics-server e kube-state-metrics são a mesma coisa"** → ❌ um é uso (HPA/top), outro é estado (Prometheus).
- **"node_exporter mostra métricas de Pods"** → ❌ é do **host/node**.

## Próximo

→ [07-opentelemetry.md](07-opentelemetry.md)
