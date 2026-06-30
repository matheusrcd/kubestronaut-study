# 2. Horizontal Pod Autoscaler (HPA)

## Resumo executivo

O **HPA** ajusta automaticamente o **número de réplicas** de um Deployment/ReplicaSet/StatefulSet com base em métricas (CPU por padrão).

```
CPU média subiu acima do alvo? ──► HPA aumenta réplicas (até maxReplicas)
CPU caiu? ──► HPA reduz réplicas (até minReplicas)
```

> 📝 **KCNA Exam:** HPA = **scale horizontal** (réplicas). Precisa de **Metrics Server**. Não escala o Pod em CPU/mem — isso é VPA.

## Como funciona (o loop)

1. A cada ~15s, o **HPA controller** lê as métricas (via Metrics Server / metrics API).
2. Calcula réplicas desejadas com a fórmula:

```
desiredReplicas = ceil( currentReplicas × (currentMetric / targetMetric) )
```

Ex.: 3 réplicas, CPU atual 90%, alvo 50% → `ceil(3 × 90/50)` = `ceil(5.4)` = **6 réplicas**.

3. Atualiza o `spec.replicas` do workload, respeitando `min`/`max`.

## Exemplo declarativo

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web }
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60      # alvo: 60% da CPU requested
```

Imperativo (rápido):

```bash
kubectl autoscale deployment web --cpu-percent=60 --min=2 --max=10
kubectl get hpa
```

> ❗ O alvo de CPU é **percentual do `requests.cpu`** do container. Se o Pod não declara `requests.cpu`, o HPA por utilização **não consegue calcular**.

## Tipos de métrica (autoscaling/v2)

| type | Fonte |
|------|-------|
| `Resource` | CPU/memória do Metrics Server |
| `Pods` | métrica custom por Pod (ex.: req/s) |
| `Object` | métrica de outro objeto (ex.: tamanho de fila num Service) |
| `External` | métrica externa ao cluster (ex.: profundidade de fila SQS) |

Custom/external precisam de **Prometheus Adapter** ou **KEDA**.

## Behavior — controlar a velocidade (v2)

Evita "flapping" (subir/descer demais):

```yaml
spec:
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - { type: Percent, value: 100, periodSeconds: 15 }
    scaleDown:
      stabilizationWindowSeconds: 300     # espera 5 min antes de reduzir
      policies:
        - { type: Pods, value: 1, periodSeconds: 60 }
```

## HPA vs réplicas fixas

- Não defina `spec.replicas` à mão num Deployment gerenciado por HPA — o HPA assume o controle.
- O HPA respeita `minReplicas`/`maxReplicas` sempre.

## Pegadinhas comuns

- **"HPA aumenta CPU/mem do Pod"** → ❌ isso é VPA. HPA muda **quantidade** de Pods.
- **"HPA funciona sem requests.cpu"** → ❌ utilização é % do request; sem request, não calcula.
- **"HPA escala nodes"** → ❌ isso é Cluster Autoscaler (que pode ser disparado *após* o HPA criar Pods que não cabem).
- **"HPA reduz para zero"** → ❌ HPA nativo tem mínimo ≥ 1; scale-to-zero é KEDA/Knative.

## Próximo

→ [03-vertical-pod-autoscaler.md](03-vertical-pod-autoscaler.md)
