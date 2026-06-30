# 1. Autoscaling — visão geral

## Resumo executivo

Autoscaling = ajustar capacidade automaticamente conforme a demanda. No Kubernetes há **três dimensões independentes**:

| Autoscaler | O que ajusta | Unidade |
|------------|--------------|---------|
| **HPA** (Horizontal Pod Autoscaler) | **número de réplicas** de um workload | Pods |
| **VPA** (Vertical Pod Autoscaler) | **requests/limits** de CPU/memória | recursos por Pod |
| **Cluster Autoscaler** (CA) | **número de nodes** | nodes |

```
Mais carga?
 ├── HPA  →  +Pods      (escala horizontal da aplicação)
 ├── VPA  →  +CPU/Mem por Pod  (escala vertical da aplicação)
 └── CA   →  +Nodes     (escala da infraestrutura)
```

> 📝 **KCNA Exam:** distinguir HPA × VPA × CA é praticamente garantido. HPA = mais Pods; VPA = Pods maiores; CA = mais nodes.

## Horizontal vs Vertical

| | Horizontal | Vertical |
|--|-----------|----------|
| Estratégia | adicionar **mais instâncias** | tornar a instância **maior** |
| No K8s | HPA / Cluster Autoscaler | VPA |
| Limite | escala "infinita" (mais máquinas) | limitado ao tamanho de 1 node |
| Downtime | sem downtime | VPA normalmente **recria** o Pod |

## Como o autoscaling depende de métricas

- HPA e VPA precisam de uma **fonte de métricas**.
- O **Metrics Server** fornece CPU/memória básicas (usado por HPA padrão e `kubectl top`).
- Para métricas custom (req/s, fila), usa-se **adapters** (Prometheus Adapter, KEDA).

```
Pods ──► Metrics Server ──► HPA decide réplicas
```

> ❗ Sem **Metrics Server** instalado, o HPA não funciona (fica `<unknown>` na coluna de targets).

## KEDA (Kubernetes Event-Driven Autoscaling)

Extensão (projeto CNCF) que permite escalar com base em **eventos/filas** (Kafka, RabbitMQ, SQS, cron, etc.), inclusive **scale-to-zero**. Complementa o HPA quando CPU/memória não bastam.

## Quando usar cada um (regra prática)

| Situação | Ferramenta |
|----------|-----------|
| App stateless com tráfego variável | **HPA** |
| App cujo consumo de CPU/mem é difícil de estimar | **VPA** |
| Cluster ficando sem espaço para agendar Pods | **Cluster Autoscaler** |
| Escalar por tamanho de fila / eventos | **KEDA** |

## Cuidado: HPA + VPA juntos

HPA e VPA **na mesma métrica (CPU/mem) brigam** entre si (um quer mais Pods, outro quer Pods maiores, ambos olhando CPU). Combinar só é seguro se o HPA usar **métricas custom** e o VPA cuidar de CPU/mem — ou usar VPA em modo recomendação.

## Pegadinhas comuns

- **"VPA adiciona réplicas"** → ❌ isso é HPA. VPA muda CPU/mem por Pod.
- **"Cluster Autoscaler escala Pods"** → ❌ ele escala **nodes**.
- **"HPA funciona sem Metrics Server"** → ❌ precisa de fonte de métricas.
- **"Posso usar HPA e VPA na CPU ao mesmo tempo sem problema"** → ⚠️ conflitam.

## Próximo

→ [02-horizontal-pod-autoscaler.md](02-horizontal-pod-autoscaler.md)
