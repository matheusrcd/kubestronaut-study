# Domínio 1 — Kubernetes Fundamentals (46% da prova)

O domínio mais pesado, e o mais "tudo se conecta com tudo". Estude na ordem.

## 📑 Conteúdo

1. [Containers](01-containers.md) — base histórica + namespaces/cgroups + Docker
2. [Arquitetura do Kubernetes](02-arquitetura-k8s.md) — control plane vs nodes, componentes
3. [Container Runtime Interface (CRI)](03-cri-runtimes.md) — Docker, containerd, CRI-O, runc
4. [Pods, ReplicaSets, Deployments](04-pods-replicasets-deployments.md) — o coração dos workloads
5. [Scheduling](05-scheduling.md) — taints, tolerations, node affinity, DaemonSet, static pods
6. [Namespaces](06-namespaces.md) — isolamento lógico e quotas
7. [Imperativo vs Declarativo](07-imperativo-vs-declarativo.md) — `kubectl create` vs `kubectl apply`

## 🧪 Prática

- [`labs/lab-01-primeiro-pod.md`](labs/lab-01-primeiro-pod.md) — do zero até `kubectl exec` em um Pod nginx
- [`labs/lab-02-deployment-rolling-update.md`](labs/lab-02-deployment-rolling-update.md) — Deployment, rolling update e rollback

## 🎯 Desafios

[`desafios.md`](desafios.md) — perguntas estilo prova + tarefas livres.

## 📝 O que cai mais

Com base nos conteúdos oficiais e relatos de candidatos:

- **Componentes do control plane** e responsabilidade de cada um
- **Lifecycle de um Pod** (Pending → Running → Succeeded/Failed) + restart policies
- **Diferença Pod vs ReplicaSet vs Deployment** e quando cada um basta
- **Rolling update** — `maxSurge`, `maxUnavailable`, `rollout history`, `rollout undo`
- **Scheduling**: como `nodeSelector`, `affinity`, `taints/tolerations` se combinam
- **Static pods**: quem cria, onde ficam, papel do kubelet
- **Namespaces**: o que é namespaced vs cluster-scoped (`kubectl api-resources --namespaced=true`)
- **CRI**: por que o Docker foi removido como runtime e o que isso significou na prática
