# Lab 06 — Prometheus + Grafana com kube-prometheus-stack

## Objetivos

- Instalar o stack de monitoramento completo via Helm
- Explorar métricas de container, node e estado de objetos
- Rodar uma query PromQL
- Ver um dashboard no Grafana

**Tempo:** 25 min. Precisa de Helm (`brew install helm`).

## Passo 1 — Instalar o stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

kubectl -n monitoring get pods    # espere todos Running (~2 min)
```

Você verá: prometheus, alertmanager, grafana, node-exporter (DaemonSet) e kube-state-metrics.

```bash
kubectl -n monitoring get daemonset    # node-exporter = 1 por node
kubectl -n monitoring get deploy        # grafana, kube-state-metrics, operator
```

## Passo 2 — Abrir o Prometheus

```bash
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090 &
```

Abra http://localhost:9090 → aba **Graph**. Teste queries:

| Query | O que mostra |
|-------|--------------|
| `up` | quais alvos estão sendo raspados (1=up) |
| `rate(container_cpu_usage_seconds_total[5m])` | CPU por container (cAdvisor) |
| `node_memory_MemAvailable_bytes` | memória livre do node (node_exporter) |
| `kube_deployment_status_replicas` | réplicas por Deployment (kube-state-metrics) |
| `kube_pod_status_phase` | fase dos Pods |

> 💡 Repare como cada query vem de uma **fonte diferente**: container_* (cAdvisor), node_* (node_exporter), kube_* (kube-state-metrics).

## Passo 3 — Identificar as 3 fontes

Em **Status → Targets** no Prometheus, veja os jobs: `kubelet/cadvisor`, `node-exporter`, `kube-state-metrics`. Confirme visualmente os 3 papéis.

## Passo 4 — Grafana

```bash
# senha do admin
kubectl -n monitoring get secret monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo

kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80 &
```

Abra http://localhost:3000 (user `admin`, senha do comando acima). Explore os dashboards prontos: **Kubernetes / Compute Resources / Cluster**, **Node Exporter / Nodes**.

## Passo 5 — Gerar atividade e observar

Suba uma carga qualquer (ex.: o `php-apache` do Lab 05) e veja o gráfico de CPU se mover no Grafana.

## Limpar

```bash
# encerre os port-forwards (jobs %1 %2 %3) e:
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
```

## ✅ Critério de sucesso

1. Diferenciar, olhando uma query, qual fonte a originou (cAdvisor/node/KSM)
2. Rodar uma query PromQL com `rate()`
3. Explicar por que node-exporter é DaemonSet e kube-state-metrics é Deployment

## Pergunta de prova

- Você quer saber "quantos Pods estão em CrashLoopBackOff". Qual fonte e por quê? (Resp.: **kube-state-metrics** — expõe estado de objetos, ex.: `kube_pod_container_status_waiting_reason`.)
