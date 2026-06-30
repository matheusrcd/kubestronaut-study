# Lab 04 — RBAC e NetworkPolicy

## Parte A — RBAC com ServiceAccount

**Objetivo:** criar uma SA que só pode listar Pods em um namespace e provar isso com `auth can-i`.

```bash
kubectl create namespace rbac-test
kubectl create serviceaccount viewer -n rbac-test

cat > role.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-viewer, namespace: rbac-test }
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: viewer-binding, namespace: rbac-test }
subjects:
  - kind: ServiceAccount
    name: viewer
    namespace: rbac-test
roleRef:
  kind: Role
  name: pod-viewer
  apiGroup: rbac.authorization.k8s.io
EOF
kubectl apply -f role.yaml
```

Testar como a SA:

```bash
kubectl auth can-i list pods   -n rbac-test --as=system:serviceaccount:rbac-test:viewer   # yes
kubectl auth can-i create pods -n rbac-test --as=system:serviceaccount:rbac-test:viewer   # no
kubectl auth can-i list pods   -n default   --as=system:serviceaccount:rbac-test:viewer   # no (Role é namespaced!)
kubectl auth can-i list nodes              --as=system:serviceaccount:rbac-test:viewer   # no (Node é cluster-scoped)
```

> 💡 Repare: a Role só vale no namespace `rbac-test`. Para `default` ou para Nodes daria `no`.

## Parte B — NetworkPolicy

> ⚠️ kind por padrão usa **kindnet**, que **não aplica NetworkPolicy**. Para este lab funcionar de verdade, crie o cluster com Calico OU use o killercoda/Calico. Mesmo sem aplicar, vale escrever e entender o YAML.

Cenário: 3 Pods — `front`, `back`, `attacker`. Queremos que só `front` fale com `back`.

```bash
kubectl create namespace netpol
kubectl run back     -n netpol --image=nginx:1.27 --labels=app=back  --port=80
kubectl run front    -n netpol --image=busybox    --labels=app=front --command -- sleep 3600
kubectl run attacker -n netpol --image=busybox    --labels=app=evil  --command -- sleep 3600
kubectl expose pod back -n netpol --port=80
```

Sem policy, todos alcançam o back:

```bash
kubectl exec -n netpol front    -- wget -qO- --timeout=3 back   # funciona
kubectl exec -n netpol attacker -- wget -qO- --timeout=3 back   # também funciona (ruim!)
```

Aplicar a policy:

```bash
cat > netpol.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: back-allow-front, namespace: netpol }
spec:
  podSelector:
    matchLabels: { app: back }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: front }
      ports:
        - { protocol: TCP, port: 80 }
EOF
kubectl apply -f netpol.yaml
```

Com CNI compatível, agora:

```bash
kubectl exec -n netpol front    -- wget -qO- --timeout=3 back   # funciona
kubectl exec -n netpol attacker -- wget -qO- --timeout=3 back   # TIMEOUT (bloqueado) ✅
```

## Limpar

```bash
kubectl delete namespace rbac-test netpol
```

## ✅ Critério de sucesso

1. Mostrar que a Role só funciona no namespace dela
2. Explicar por que `attacker` deixa de acessar `back` após a policy
3. Saber por que kindnet não aplica a policy

## Pergunta de prova

- Você quer dar a um usuário permissão de leitura em **todos** os namespaces. Role ou ClusterRole? (Resp.: ClusterRole + ClusterRoleBinding — ou ClusterRole + RoleBinding se quiser limitar a um namespace.)
