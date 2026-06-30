# 5. Scheduling

## Resumo executivo

Schedulagem (scheduling) = decidir **em qual node** cada Pod novo vai rodar. O `kube-scheduler` faz isso em 2 fases:

1. **Filtering** → quais nodes *podem* receber o Pod? (resources, taints, nodeSelector, etc.)
2. **Scoring** → entre os elegíveis, qual é o *melhor*? (espalhar carga, afinidade, etc.)

Você tem 5 ferramentas principais para influenciar isso, em ordem de uso crescente:

| Ferramenta | O que controla |
|------------|----------------|
| `nodeName`               | atribui o Pod direto a um node (manual scheduling) |
| `nodeSelector`           | exige labels específicas no node |
| **Node affinity**        | mais expressivo que nodeSelector (`In`, `NotIn`, `Exists`, soft vs hard) |
| **Pod (anti-)affinity**  | colocar Pod perto/longe de outro Pod |
| **Taints + tolerations** | repele Pods de um node, a menos que o Pod tolere |

## 1. Manual scheduling (`nodeName`)

```yaml
spec:
  nodeName: worker-2
```

Pula o scheduler. Não use em produção; é útil para debug / static pods.

## 2. Labels e Selectors (base de tudo)

```bash
kubectl label node worker-1 disk=ssd
kubectl get nodes --selector=disk=ssd
```

Selectors são usados em todo lugar: scheduling, Services (apontar para Pods), NetworkPolicies, etc.

```yaml
# nodeSelector — versão simples
spec:
  nodeSelector:
    disk: ssd
```

## 3. Taints e Tolerations

**Tainted node** = "rejeito Pods que não me toleram".

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
```

Sintaxe: `key=value:effect`.

| Effect            | Comportamento |
|-------------------|---------------|
| `NoSchedule`      | scheduler não coloca Pods novos sem toleration |
| `PreferNoSchedule` | tenta evitar, mas pode ignorar |
| `NoExecute`       | bloqueia novos **E despeja** os Pods já lá que não tolerem |

Toleration no Pod:

```yaml
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
```

> ⚠️ Toleration **não força** o Pod ao node. Só remove a rejeição. Para forçar, combine com **nodeAffinity** ou `nodeSelector`.

### Caso clássico: control-plane nodes

Nodes do control plane vêm com taint `node-role.kubernetes.io/control-plane:NoSchedule` justamente para que workloads normais não rodem nele. Pods de sistema (CoreDNS, etc.) toleram esse taint.

## 4. Node Affinity

Versão mais expressiva do `nodeSelector`. Suporta operadores e modos hard/soft.

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:   # HARD
        nodeSelectorTerms:
          - matchExpressions:
              - key: disk
                operator: In
                values: [ssd, nvme]
      preferredDuringSchedulingIgnoredDuringExecution:  # SOFT
        - weight: 1
          preference:
            matchExpressions:
              - key: zone
                operator: In
                values: [us-east-1a]
```

| Nome longo | Resumido |
|------------|----------|
| `requiredDuringSchedulingIgnoredDuringExecution`  | **Hard**: tem que bater para schedular. Mudou depois? Tudo bem. |
| `preferredDuringSchedulingIgnoredDuringExecution` | **Soft**: prefere, mas não obriga |

Operadores: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.

### Taints/Tolerations vs Node Affinity — quando usar qual?

| Pergunta | Taints+Tolerations | Node Affinity |
|----------|--------------------|---------------|
| Quem decide? | **node** (repele) | **pod** (atrai) |
| Posso isolar um node para certos workloads? | ✅ sim (taint) | ⚠️ não — sem taint, qualquer Pod ainda cai lá |
| Posso garantir que um pod específico vá para um node específico? | ⚠️ não sozinho | ✅ via nodeAffinity |
| Combo recomendado para dedicar nodes a uma carga | **taint** no node **+** **toleration + nodeAffinity** no Pod | ambos |

## 5. Pod Affinity / Anti-Affinity

Colocar Pods perto/longe de outros Pods.

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values: [web]
        topologyKey: kubernetes.io/hostname
```

Exemplo acima: nunca coloque 2 Pods `app=web` no mesmo node (HA). `topologyKey` define o "domínio" — pode ser zone, region, etc.

## Resource Requests e Limits

Não é literalmente "scheduling", mas o scheduler **lê** os `requests` para decidir se cabe.

```yaml
resources:
  requests:
    cpu: "250m"        # 250 milicores = 0.25 vCPU
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

| Conceito | Significado |
|----------|-------------|
| `requests` | quanto **garantidamente** o Pod precisa. Scheduler usa isso para escolher node. |
| `limits`   | teto. CPU acima do limit → **throttle**. Memória acima → **OOMKilled**. |

### QoS Classes (derivadas de requests/limits)

| Classe       | Como conseguir | Quem morre primeiro sob pressão |
|--------------|----------------|----------------------------------|
| `Guaranteed` | requests **=** limits para todos containers | último |
| `Burstable`  | tem algum request, mas requests ≠ limits | meio |
| `BestEffort` | nenhum request nem limit | **primeiro** |

> 📝 **KCNA Exam:** ordem de eviction = BestEffort → Burstable → Guaranteed.

## DaemonSet

(Visto em [04](04-pods-replicasets-deployments.md), mas vale repetir como ferramenta de scheduling.)

- **1 Pod por node** automaticamente
- O **DaemonSet controller** (não o scheduler!) decide os nodes — mas hoje, na prática, ele também usa o scheduler para respeitar taints/affinity
- Tolera por padrão muitos taints (incluindo `not-ready`) para que agentes funcionem em nodes problemáticos

## Static Pods

Pods cuja **definição YAML vive no disco do node**, na pasta `--pod-manifest-path` do kubelet (default `/etc/kubernetes/manifests/`).

- Criados pelo **kubelet diretamente**, sem passar pelo api-server
- O api-server **vê** um espelho ("mirror Pod"), mas não controla
- Usados para subir o próprio control plane (kube-apiserver, etcd, scheduler, controller-manager) em clusters criados via `kubeadm`
- Nome do Pod sempre termina com o nome do node (ex.: `kube-apiserver-master`)

> 📝 **KCNA Exam:** se ver "Pod cujo nome termina com nome do node e ninguém criou explicitamente" → **static pod**.

## Multiple Schedulers

Você pode rodar **mais de um scheduler** no cluster. No spec do Pod, define qual usar:

```yaml
spec:
  schedulerName: meu-scheduler-custom
```

O scheduler default chama-se `default-scheduler`.

## Scheduler Profiles (a partir do K8s 1.19+)

Em vez de rodar binários separados, dá pra ter **vários "profiles" no mesmo scheduler**, cada um com plugins/configurações diferentes:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: default-scheduler
  - schedulerName: bin-packing-scheduler
    plugins:
      score:
        disabled:
          - name: NodeResourcesBalancedAllocation
        enabled:
          - name: NodeResourcesFit
```

Cada estágio do scheduler (Sort, Filter, Score, Reserve, Permit, PreBind, Bind, PostBind…) tem plugins customizáveis.

## Pegadinhas comuns

- **"Toleration força Pod para o node"** → ❌ ela só permite. Use nodeAffinity ou nodeSelector para forçar.
- **"DaemonSet usa o scheduler"** → ⚠️ hoje sim (após v1.17+), originalmente não.
- **"Pod sem requests é leve para o cluster"** → ❌ é BestEffort, primeiro a morrer em OOM.
- **"Static pod é gerenciado pelo Deployment"** → ❌ é gerenciado pelo kubelet, diretamente.

## Próximo passo

→ [06-namespaces.md](06-namespaces.md)
