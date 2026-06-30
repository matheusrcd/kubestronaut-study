# Lab 01 — Do zero até `kubectl exec`

## Objetivos

- Subir um cluster local com `kind`
- Criar um Pod nginx de forma imperativa e declarativa
- Inspecionar, conectar e diagnosticar
- Entender o ciclo de vida (`Pending` → `Running`)

**Tempo estimado:** 15 min.

## Pré-requisitos

Tenha `kind`, `kubectl` e Docker rodando. Veja [../../ambiente/setup-kind.md](../../ambiente/setup-kind.md) se ainda não fez.

## Passo 1 — Cluster

```bash
kind create cluster --name kcna
kubectl cluster-info
kubectl get nodes
```

Esperado:

```
NAME                 STATUS   ROLES           AGE   VERSION
kcna-control-plane   Ready    control-plane   1m    v1.30.x
```

## Passo 2 — Pod imperativo (rápido)

```bash
kubectl run nginx --image=nginx:1.27
kubectl get pod nginx -o wide
```

Acompanhe o ciclo:

```bash
kubectl get pod nginx -w
```

Você verá `Pending` → `ContainerCreating` → `Running`. Cancele com Ctrl+C.

## Passo 3 — Inspecionar

```bash
kubectl describe pod nginx       # eventos, fases, image pulling
kubectl logs nginx               # stdout do container
kubectl get pod nginx -o yaml | less
```

> 💡 Repare nas seções `Events:` (cronológico) e no `status.conditions` (Ready, ContainersReady, Initialized, PodScheduled).

## Passo 4 — Conectar

```bash
kubectl exec -it nginx -- bash
# dentro do container:
curl -s localhost
exit
```

Port-forward para acessar do host:

```bash
kubectl port-forward pod/nginx 8080:80 &
curl -s localhost:8080 | head -5
kill %1
```

## Passo 5 — Mesma coisa, de forma declarativa

```bash
kubectl delete pod nginx
```

Gere o YAML a partir do imperativo:

```bash
kubectl run nginx --image=nginx:1.27 \
  --dry-run=client -o yaml > nginx-pod.yaml
cat nginx-pod.yaml
```

Edite o arquivo: adicione um label (`tier: web`) e aumente o `terminationGracePeriodSeconds`.

```bash
kubectl apply -f nginx-pod.yaml
kubectl get pod nginx --show-labels
```

Rode `apply` de novo — note que **não dá erro**, ele é idempotente:

```bash
kubectl apply -f nginx-pod.yaml
```

## Passo 6 — Quebrar e diagnosticar

Edite o YAML, troque a imagem para algo que não existe: `image: nginx:nao-existe`.

```bash
kubectl delete -f nginx-pod.yaml
kubectl apply -f nginx-pod.yaml
kubectl get pod nginx
```

Status vai ficar em `ErrImagePull` / `ImagePullBackOff`. Confirme com:

```bash
kubectl describe pod nginx | tail -20
```

Aprenda a ler os Events — é o que mais ajuda em diagnóstico.

Volte a imagem para `nginx:1.27` e reaplique.

## Passo 7 — Limpar

```bash
kubectl delete -f nginx-pod.yaml
# (mantém o cluster kind para os próximos labs)
```

## ✅ Critério de sucesso

Sem olhar o lab, você consegue:

1. Subir um Pod nginx
2. Achar o IP do Pod e logs
3. Entrar nele com `kubectl exec`
4. Reproduzir `ImagePullBackOff` e diagnosticar com `describe`
5. Explicar a diferença entre `kubectl run` e `kubectl apply`

## Reflexão / pergunta de prova

- Por que apagar o Pod e recriar via `apply` é mais "correto" que `kubectl edit`?
- O que aconteceria se você desligasse o único worker node enquanto o Pod estivesse rodando? (Resposta: o Pod **não volta**. Pod sozinho não tem controller para recriar — veja o próximo lab.)
