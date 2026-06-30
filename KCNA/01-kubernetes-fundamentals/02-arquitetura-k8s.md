# 2. Arquitetura do Kubernetes

## Resumo executivo

Cluster K8s = **control plane** + **N worker nodes**.

- **Control plane** decide *o que deve rodar*.
- **Worker nodes** *fazem rodar* (executam os containers).

Tudo é coordenado por um banco chave-valor (`etcd`) e por um único ponto de entrada (`kube-apiserver`).

```
                          ┌─────────────────────────┐
                          │      CONTROL PLANE      │
                          │                         │
   kubectl ─────► api-server ◄──────┐               │
                          │   ▲        │            │
                          │   │        │            │
                          │  etcd  scheduler        │
                          │           │             │
                          │     controller-manager  │
                          │           │             │
                          │   cloud-controller-mgr  │
                          └───────────┼─────────────┘
                                      ▼
                  ┌──────────────────────────────────┐
                  │            WORKER NODE           │
                  │                                  │
                  │  kubelet ◄──► container runtime  │
                  │                                  │
                  │  kube-proxy   (iptables/IPVS)    │
                  │                                  │
                  │  [Pod] [Pod] [Pod] ...           │
                  └──────────────────────────────────┘
```

> 📝 **KCNA Exam:** esse diagrama é a base. Saiba responder "quem faz X" para cada componente.

## Componentes do Control Plane

### `kube-apiserver`
- **Único componente que fala com o etcd.**
- Expõe a API REST do Kubernetes (`/api`, `/apis/...`).
- Todos os outros componentes (scheduler, controllers, kubelet, kubectl) falam **só com ele**.
- Stateless e horizontalmente escalável.

### `etcd`
- Banco distribuído **chave-valor**, consistente (algoritmo Raft).
- Armazena todo o estado do cluster (specs, status, ConfigMaps, Secrets…).
- Se o etcd morrer e não houver backup → cluster perdido. **Backup do etcd é tema clássico de CKA.**
- Porta padrão: **2379** (cliente) / **2380** (peer).

### `kube-scheduler`
- Decide **em qual node cada Pod novo vai rodar**.
- Olha requests de CPU/memória, taints/tolerations, affinity, etc.
- **Não executa o Pod** — só escreve no etcd `spec.nodeName=<node>`.

### `kube-controller-manager`
- Roda múltiplos controllers em loops contínuos: ReplicaSet controller, Node controller, Endpoints, ServiceAccount, etc.
- Padrão: **observar estado atual → comparar com desejado → agir até convergir**.

### `cloud-controller-manager` (CCM)
- Especializado em integrações com a **nuvem** (AWS, GCP, Azure…).
- Cuida de coisas como criar **Load Balancers** quando se cria um `Service` tipo `LoadBalancer`, atualizar rotas, marcar nodes como deletados se a VM sumiu.
- Em cluster on-prem, geralmente não existe.

## Componentes do Worker Node

### `kubelet`
- Agente que roda em **todo node**.
- Recebe o spec do Pod via api-server e fala com o **container runtime** para colocá-lo no ar.
- Faz health-checks (liveness/readiness/startup probes) e reporta status do node ao api-server.

### Container Runtime
- O que efetivamente **executa o container** (containerd, CRI-O…).
- Fala com o kubelet via **CRI (Container Runtime Interface)**. Detalhe em [03-cri-runtimes.md](03-cri-runtimes.md).

### `kube-proxy`
- Implementa a abstração de **Service** no node.
- Programa regras de iptables (ou IPVS) para balancear tráfego e fazer DNAT do ClusterIP → IP do Pod.
- **Não é um proxy real** no caminho dos pacotes (em modo iptables). É só um programador de regras.

## Addons que parecem core mas são addons

| Addon       | Função |
|-------------|--------|
| **CoreDNS** | servidor DNS interno do cluster (Pods resolvem `Service.namespace.svc.cluster.local`) |
| **CNI plugin** (Calico, Cilium, Flannel, Weave) | implementa a rede entre Pods |
| **Metrics Server** | coleta métricas básicas para `kubectl top` e HPA |
| **Ingress controller** (NGINX, Traefik) | implementa o recurso Ingress |
| **Dashboard** | UI web (opcional) |

> 📝 **KCNA Exam:** CoreDNS, CNI e kube-proxy são frequentemente confundidos. Saiba o papel de cada um.

## Fluxo: o que acontece quando você roda `kubectl run nginx --image=nginx`

1. **kubectl** monta a request e envia para o `kube-apiserver` via HTTPS, autenticando com o kubeconfig.
2. `kube-apiserver` valida (authn → authz → admission controllers) e grava no **etcd** o objeto `Pod` com `spec.nodeName=""`.
3. `kube-scheduler` vê o Pod sem node atribuído, escolhe um, e atualiza no etcd `spec.nodeName=node-X`.
4. `kubelet` do `node-X` vê via api-server que tem um Pod pra ele, chama o **container runtime** via CRI.
5. Runtime baixa a imagem, cria o sandbox (pause container) + containers do Pod.
6. `kubelet` reporta status `Running` ao api-server, que grava no etcd.
7. `kube-proxy` (se houver Service) e CNI já configuraram a rede para que o tráfego flua.

## Cluster pequeno → grande: alta disponibilidade

- **Single control-plane node** → ok para estudo/dev, ponto único de falha.
- **Multi master HA** → 3 (ou 5) nodes de control plane, etcd em quorum, api-server atrás de um LB.
- **Worker nodes** escalam horizontalmente; usar **Cluster Autoscaler** para automatizar.

## Pegadinhas comuns

- **"O scheduler executa o Pod"** → ❌ ele só decide o node; quem executa é o kubelet + runtime.
- **"kube-proxy é um proxy de aplicação"** → ❌ é um programador de regras de rede.
- **"CoreDNS é parte do control plane"** → ⚠️ tecnicamente é um addon que roda como Deployment dentro do cluster.
- **"Posso pular o api-server e ler o etcd direto"** → 🚨 nunca em produção; só o api-server enxerga o etcd.

## Próximo passo

→ [03-cri-runtimes.md](03-cri-runtimes.md) — entender como o kubelet conversa com o runtime.
