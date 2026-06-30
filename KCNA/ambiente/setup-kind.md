# Ambiente local com `kind`

`kind` (Kubernetes IN Docker) sobe um cluster K8s rodando dentro de containers Docker. É o mais leve e prático para fazer os labs.

## Por que `kind` e não `minikube`?

- **Mais leve** (não precisa de VM extra)
- **Mais rápido** para subir/derrubar
- Suporta **multi-node** facilmente
- Default é containerd

Se preferir minikube (com VM), as instruções são parecidas — só trocar comandos.

## Instalação no macOS

```bash
# Pré-requisitos
brew install docker kubectl

# Sobe o Docker Desktop manualmente uma vez
open -a Docker

# Kind
brew install kind

# Confirma
kind version
kubectl version --client --short
```

> Se preferir não usar Docker Desktop, alternativas: **OrbStack** (`brew install orbstack`) ou **Colima** (`brew install colima && colima start`).

## Cluster single-node (para a maior parte dos labs)

```bash
kind create cluster --name kcna
kubectl cluster-info --context kind-kcna
kubectl get nodes
```

Para deletar:

```bash
kind delete cluster --name kcna
```

## Cluster multi-node (para labs de scheduling, DaemonSet, NetworkPolicy)

`kind-multi.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
```

```bash
kind create cluster --name kcna --config kind-multi.yaml
kubectl get nodes
```

## Cluster com porta exposta no host (para Ingress)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - { containerPort: 80,  hostPort: 80,  protocol: TCP }
      - { containerPort: 443, hostPort: 443, protocol: TCP }
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
  - role: worker
```

Depois de criar, instala o Ingress NGINX:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

Agora qualquer Ingress com host customizado funciona em `localhost`.

## Ferramentas extras recomendadas

```bash
# k9s — TUI excelente para navegar no cluster
brew install k9s

# stern — agrega logs de múltiplos Pods
brew install stern

# kubectx + kubens — trocar contexto/namespace rápido
brew install kubectx

# helm — package manager
brew install helm

# yq — manipular YAML
brew install yq
```

## Aliases sugeridos no shell

```bash
# ~/.zshrc
alias k=kubectl
alias kg='kubectl get'
alias kd='kubectl describe'
alias kdel='kubectl delete'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgd='kubectl get deploy'
alias kctx='kubectx'
alias kns='kubens'

source <(kubectl completion zsh)
complete -F __start_kubectl k
```

## Sanity check final

```bash
k cluster-info
k get nodes -o wide
k get pods -A
```

Saída saudável tem nodes em `Ready` e Pods de `kube-system` em `Running`.
