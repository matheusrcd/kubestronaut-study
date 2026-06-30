# Lab 03 — Services e DNS interno

## Objetivos

- Criar Deployment + ClusterIP e acessar por DNS
- Expor via NodePort
- Provar que readiness tira o Pod dos Endpoints
- Resolver Service de outro namespace

**Tempo:** 20 min. Use o cluster `kind` do Domínio 1.

## Passo 1 — Backend + ClusterIP

```bash
kubectl create deployment backend --image=nginx:1.27 --replicas=3
kubectl expose deployment backend --port=80 --target-port=80
kubectl get svc backend -o wide
kubectl get endpoints backend       # deve listar 3 IPs de Pod
```

## Passo 2 — Acessar por DNS de dentro do cluster

```bash
kubectl run client --image=busybox --rm -it -- sh
# dentro:
nslookup backend
wget -qO- backend
exit
```

Repare: dentro do mesmo namespace, basta `backend`. O FQDN é `backend.default.svc.cluster.local`.

## Passo 3 — NodePort

```bash
kubectl patch svc backend -p '{"spec":{"type":"NodePort"}}'
kubectl get svc backend
```

Anote o `nodePort` (algo como 3xxxx). Em kind, faça port-forward para testar:

```bash
kubectl port-forward svc/backend 8080:80 &
curl -s localhost:8080 | head -3
kill %1
```

## Passo 4 — Readiness tira do Endpoint

Crie um Pod com readiness que falha:

```bash
cat > bad.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: { name: bad, labels: { app: backend } }
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      readinessProbe:
        httpGet: { path: /naoexiste, port: 80 }
        periodSeconds: 3
EOF
kubectl apply -f bad.yaml
sleep 10
kubectl get pod bad                 # READY 0/1
kubectl get endpoints backend       # o IP do 'bad' NÃO aparece
```

Conclusão: Pod NotReady não recebe tráfego. Limpe: `kubectl delete pod bad`.

## Passo 5 — DNS cross-namespace

```bash
kubectl create namespace outro
kubectl run client -n outro --image=busybox --rm -it -- nslookup backend.default
```

Repare que de outro namespace você precisa de `backend.default`.

## Passo 6 — Headless

```bash
kubectl create service clusterip headless --clusterip=None --tcp=80:80
# (ou edite um svc para clusterIP: None)
kubectl get svc headless
```

## Limpar

```bash
kubectl delete deployment backend
kubectl delete svc backend headless
kubectl delete namespace outro
```

## ✅ Critério de sucesso

1. Explicar diferença ClusterIP × NodePort × Headless
2. Resolver Service no mesmo e em outro namespace
3. Demonstrar que readiness controla Endpoints

## Pergunta de prova

- Por que um Service `LoadBalancer` fica `Pending` num cluster kind? (Resp.: não há cloud-controller-manager para provisionar o LB; precisaria de MetalLB.)
