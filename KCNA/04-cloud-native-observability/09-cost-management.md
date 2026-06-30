# 9. Cost Management (FinOps)

## Resumo executivo

Em cloud native você paga pelo que usa — mas é fácil **desperdiçar** (Pods superdimensionados, nodes ociosos, storage esquecido). **Cost management / FinOps** é a prática de **observar e otimizar** o custo da infraestrutura, tratando custo como mais uma métrica de observabilidade.

> 📝 **KCNA Exam:** entender que requests mal dimensionados geram desperdício e que FinOps/observabilidade de custo existem. É leve, mas pode aparecer.

## FinOps — o conceito

**FinOps** (Financial Operations) une **engenharia, finanças e negócio** para gerir custo de nuvem de forma colaborativa. Princípios:

- **Visibilidade**: todos veem quanto cada time/serviço gasta.
- **Otimização**: ajustar recursos ao uso real (right-sizing).
- **Responsabilização**: times donos do seu custo.
- Ciclo contínuo: **Inform → Optimize → Operate**.

Há uma **FinOps Foundation** sob a Linux Foundation (irmã da CNCF).

## Onde o dinheiro vaza em Kubernetes

| Fonte de desperdício | Causa | Correção |
|----------------------|-------|----------|
| **Requests superdimensionados** | pedir muito mais CPU/mem do que usa | right-sizing (VPA em modo recomendação) |
| **Requests subdimensionados** | causa throttle/OOM → instabilidade | ajustar para o uso real |
| **Nodes ociosos** | baixa densidade de Pods | bin packing, Cluster Autoscaler, Karpenter |
| **Storage órfão** | PVs/discos sem uso após deletar app | reclaim policy, limpeza |
| **LoadBalancers esquecidos** | cada LB custa | consolidar via Ingress |
| **Over-provisioning "por garantia"** | medo de faltar recurso | usar métricas reais + autoscaling |

> 💡 **Requests** são o principal driver de custo de scheduling: o scheduler reserva com base neles. Pedir demais "reserva" capacidade que ninguém usa → você paga por nodes a mais.

## Right-sizing

Ajustar `requests`/`limits` ao consumo real, observado via métricas (Prometheus/metrics-server) ou recomendações do **VPA (modo Off)**.

```
requests realistas ──► mais Pods por node ──► menos nodes ──► menos custo
```

## Ferramentas de custo

| Ferramenta | O que faz |
|------------|-----------|
| **OpenCost** | padrão CNCF (sandbox) para medir custo por namespace/Pod/label em K8s |
| **Kubecost** | produto baseado em OpenCost, dashboards de custo |
| **Cloud cost tools** | AWS Cost Explorer, GCP Billing, etc. |
| **Goldilocks** | recomenda requests/limits (usa VPA) |

> 📝 **KCNA Exam:** se aparecer "ferramenta open source para medir custo no K8s", pense em **OpenCost**.

## Estratégias de redução de custo

- **Autoscaling** (HPA + Cluster Autoscaler/Karpenter) → paga pelo que precisa.
- **Spot/preemptible instances** para cargas tolerantes a falha.
- **Bin packing** eficiente (densidade de Pods).
- **Scale-to-zero** (Knative/KEDA) para serviços intermitentes.
- **Reserved/committed use** para baseload previsível.
- **Quotas** por namespace para conter times.

## Custo como sinal de observabilidade

A ideia moderna é tratar **custo como métrica**: dashboards de "custo por serviço", alertas de anomalia de gasto, atribuição por label/time. Conecta diretamente com o ferramental de observabilidade (Prometheus/Grafana + OpenCost).

## Pegadinhas comuns

- **"Limits altos reduzem custo"** → ❌ o que o scheduler reserva é o **request**; limits altos não economizam.
- **"Pedir muito recurso é seguro e barato"** → ❌ super-requests reservam capacidade ociosa = desperdício.
- **"FinOps é só tarefa do financeiro"** → ❌ envolve engenharia, finanças e negócio juntos.

## Fim do Domínio 4 — confira

- [x] 3 pilares: logs, métricas, traces
- [x] SLI (mede) → SLO (meta interna) → SLA (contrato); error budget = 1 − SLO
- [x] Prometheus é pull-based, TSDB, PromQL; Alertmanager roteia
- [x] 4 tipos de métrica: counter, gauge, histogram, summary
- [x] cAdvisor (containers) × node_exporter (host) × kube-state-metrics (objetos) × metrics-server (HPA/top)
- [x] OpenTelemetry unifica os 3 sinais e desacopla do backend
- [x] Logging: stdout/stderr → DaemonSet (Fluentd/Fluent Bit) → Loki/ELK
- [x] FinOps/OpenCost: right-sizing e custo como métrica

Próximo: [Domínio 5 — Cloud Native Application Delivery](../05-cloud-native-application-delivery/README.md).
