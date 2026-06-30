# 4. Pods, ReplicaSets e Deployments

## Resumo executivo

A hierarquia mais importante do K8s para workloads stateless:

```
Deployment  ──gerencia──►  ReplicaSet  ──gerencia──►  Pods  ──contém──►  Containers
```

- Você cria **Deployments** quase sempre. Eles cuidam de criar ReplicaSets, que cuidam de criar Pods, que cuidam de rodar containers.
- ReplicaSet pode existir sozinho, mas raramente faz sentido.
- Pod sozinho existe, mas se o node morrer, ninguém recria → use Deployment.

> 📝 **KCNA Exam:** distinguir os três é praticamente certo cair. Saiba qual cria qual e por que escolher um nível mais alto.

---

## Pod

**Menor unidade computacional do Kubernetes.** Encapsula 1+ containers que:

- Compartilham **rede** (mesmo IP, mesma porta)
- Compartilham **volumes** se configurados
- Compartilham **ciclo de vida** (sobem juntos, morrem juntos no mesmo node)

### Anatomia

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

### Multi-container patterns

Quando faz sentido ter mais de 1 container num Pod:

| Padrão       | Exemplo |
|--------------|---------|
| **Sidecar**  | container de logs/proxy ao lado do app principal |
| **Ambassador** | proxy local que abstrai conexão externa |
| **Adapter**  | normaliza a saída do container principal (formato de log) |
| **Init containers** | rodam **antes** dos containers principais, sequencialmente |

> ❗ Se 2 containers precisam escalar **independentemente** → eles devem estar em Pods diferentes, não no mesmo Pod.

### Lifecycle / fases

| Fase        | Significado |
|-------------|-------------|
| `Pending`   | aceito pelo cluster, mas algum container ainda não iniciou (imagem baixando, scheduling, etc.) |
| `Running`   | atrelado a um node, pelo menos um container rodando |
| `Succeeded` | todos os containers terminaram com sucesso e **não vão reiniciar** |
| `Failed`    | todos terminaram e pelo menos um falhou |
| `Unknown`   | kubelet sumiu, status indeterminado |

### Restart policy (campo `spec.restartPolicy`)

- `Always` (default) → reinicia container que falhou
- `OnFailure` → só reinicia se exit code ≠ 0
- `Never` → nunca reinicia

> ⚠️ Restart policy aplica-se **aos containers do Pod**, não ao Pod inteiro. Se o Pod for deletado, ele não volta sozinho — quem volta é o controller (ReplicaSet/Deployment).

### Probes

- **livenessProbe** → "está vivo?" Se falhar, **kubelet reinicia o container**.
- **readinessProbe** → "está pronto para receber tráfego?" Se falhar, Pod é **removido dos endpoints do Service**, mas não reinicia.
- **startupProbe** → "subiu o suficiente para começar a checar liveness?" Útil para apps com boot lento.

Tipos: `httpGet`, `tcpSocket`, `exec`.

---

## ReplicaSet

Garante que **N réplicas** do Pod estejam rodando o tempo todo.

- Usa um **selector** (label) para descobrir quais Pods controla
- Se desejado=3 e atual=2 → cria 1
- Se atual=4 → mata 1
- **Não faz rolling update.** Para isso, use Deployment.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:                     # ◄── template do Pod
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

> 📝 **KCNA Exam:** quase ninguém cria ReplicaSet à mão; mas você precisa entender que **o Deployment cria/atualiza ReplicaSets nos bastidores**.

### ReplicationController vs ReplicaSet

- `ReplicationController` é o predecessor antigo, suporta só selectors `equality-based` (`app=nginx`).
- `ReplicaSet` é o sucessor, suporta também `set-based` (`app in (nginx, apache)`).
- Use **ReplicaSet**, não ReplicationController.

---

## Deployment

Abstração que **gerencia ReplicaSets** e oferece:

- **Rolling update** controlado
- **Rollback** para versão anterior
- **Pausa/resume** de rollouts
- Histórico de revisões

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

### Como o rolling update funciona

1. Você muda algo no template do Pod (ex.: `image: nginx:1.28`).
2. Deployment cria um **novo ReplicaSet** com a nova spec, `replicas=0`.
3. Vai escalando o novo (`+1`) e diminuindo o antigo (`-1`), respeitando `maxSurge` e `maxUnavailable`.
4. No fim, novo RS tem todas as réplicas e o antigo fica em `replicas=0` (preservado para rollback).

### Comandos clássicos

```bash
kubectl rollout status   deployment/nginx-deploy
kubectl rollout history  deployment/nginx-deploy
kubectl rollout undo     deployment/nginx-deploy        # volta uma revisão
kubectl rollout undo     deployment/nginx-deploy --to-revision=2
kubectl rollout pause    deployment/nginx-deploy
kubectl rollout resume   deployment/nginx-deploy
```

### Estratégias de update

| Estratégia       | Comportamento |
|------------------|---------------|
| `RollingUpdate` (default) | atualiza Pods aos poucos, com `maxSurge` e `maxUnavailable` |
| `Recreate`       | mata todos, sobe todos — gera downtime, útil quando 2 versões não podem coexistir |

> ❗ **Blue/Green e Canary** não são estratégias nativas de Deployment — você implementa via 2 Deployments + manipulação de Service, ou usa Argo Rollouts / Flagger.

---

## DaemonSet (anteceda o que vem em [05-scheduling.md](05-scheduling.md))

Outro workload importante: garante **1 Pod por node** (ou por subset de nodes). Usado para:

- agentes de logs (Fluentd, Fluent Bit)
- agentes de métricas (node-exporter)
- componentes de rede (Calico, kube-proxy quando rodado como DS)

Não tem o conceito de `replicas` — ele responde à quantidade de nodes.

---

## StatefulSet (mais sobre KCSA/CKA, mas pode aparecer)

Para apps stateful com identidade estável:

- Nomes ordinais (`web-0`, `web-1`, `web-2`)
- PVC dedicado por réplica
- Criação/deleção em **ordem**

Exemplos: bancos de dados, ElasticSearch.

---

## Job e CronJob

- **Job** → roda Pod(s) até completarem com sucesso. Bom para tarefas batch.
- **CronJob** → cria Jobs em intervalos (sintaxe cron). Bom para backups, ETLs.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"   # 02h todo dia
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: backup:1.0
```

---

## Comparativo rápido

| Recurso     | Para quê                                | Replica? | Update sem downtime? | Stateful? |
|-------------|----------------------------------------|----------|----------------------|-----------|
| Pod         | unidade base                            | manual   | não                  | -         |
| ReplicaSet  | manter N réplicas                       | sim      | não (sem strategy)   | não       |
| Deployment  | apps stateless                          | sim      | **sim**              | não       |
| DaemonSet   | 1 Pod por node (agentes)                | n/a      | sim                  | não       |
| StatefulSet | apps com identidade/storage estáveis    | sim      | sim (ordenado)       | **sim**   |
| Job         | tarefa que termina                      | n/a      | n/a                  | -         |
| CronJob     | Job agendado                            | n/a      | n/a                  | -         |

## Pegadinhas comuns

- **"Deployment cria Pods diretamente"** → ❌ ele cria ReplicaSets, e os ReplicaSets criam Pods.
- **"Restart policy reinicia o Pod"** → ❌ reinicia o **container** dentro do Pod.
- **"DaemonSet tem replicas"** → ❌ ele responde à contagem de nodes, não a `spec.replicas`.
- **"Job é igual a Deployment"** → ❌ Job termina, Deployment mantém sempre rodando.

## Próximo passo

→ [05-scheduling.md](05-scheduling.md) — como o K8s decide onde colocar cada Pod.
