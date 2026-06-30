# Lab 02 — Deployment, Rolling Update e Rollback

## Objetivos

- Criar um Deployment de 3 réplicas
- Acompanhar a criação de ReplicaSet pelos bastidores
- Fazer rolling update controlado
- Fazer rollback
- Quebrar de propósito um update e ver o que acontece

**Tempo estimado:** 25 min.

## Passo 1 — Criar Deployment

```bash
cat > deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
EOF

kubectl apply -f deploy.yaml
```

## Passo 2 — Observar a hierarquia

```bash
kubectl get deploy,rs,pod -l app=web
```

Note 3 níveis: Deployment → ReplicaSet → 3 Pods. O nome do RS termina com um hash da template.

```bash
kubectl rollout status deployment/web
```

## Passo 3 — Rolling update

```bash
kubectl set image deployment/web nginx=nginx:1.27 --record=false
# (em terminais separados rode para ver o ballet)
kubectl get pods -l app=web -w
kubectl rollout status deployment/web
```

Observe:

- Um Pod novo aparece **antes** de um velho sumir (maxSurge=1)
- Nunca mais de 1 Pod fica unavailable (maxUnavailable=1)
- Total de Pods oscila entre 3 e 4 durante o update

Confirme:

```bash
kubectl get rs -l app=web
```

Agora você tem 2 ReplicaSets: o antigo com `replicas=0`, o novo com `replicas=3`.

## Passo 4 — Histórico

```bash
kubectl rollout history deployment/web
kubectl rollout history deployment/web --revision=2
```

## Passo 5 — Forçar uma falha

Mude para uma imagem que **não existe**:

```bash
kubectl set image deployment/web nginx=nginx:1.99-nao-existe
kubectl rollout status deployment/web --timeout=30s
```

Vai estourar timeout. Veja o estado:

```bash
kubectl get pods -l app=web
kubectl describe pod -l app=web | grep -A 3 Events:
```

Os Pods antigos continuam servindo tráfego (graças ao `maxUnavailable=1`) — o cluster **se protegeu**.

## Passo 6 — Rollback

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl get pods -l app=web
```

Você voltou para a revisão anterior automaticamente.

## Passo 7 — Pausar e revisar

```bash
kubectl rollout pause deployment/web
kubectl set image deployment/web nginx=nginx:1.27
kubectl set resources deployment/web -c nginx --limits=cpu=200m,memory=128Mi
# nada acontece ainda — está pausado
kubectl rollout resume deployment/web
kubectl rollout status deployment/web
```

Útil para "batch" várias mudanças e aplicar tudo de uma vez.

## Passo 8 — Escalar

```bash
kubectl scale deployment/web --replicas=5
kubectl get pods -l app=web
kubectl scale deployment/web --replicas=2
```

## Passo 9 — Bônus: matar um Pod e ver acontecer mágica

```bash
kubectl delete pod -l app=web --field-selector=status.phase=Running | head -1
kubectl get pods -l app=web -w
```

O ReplicaSet detecta que tem menos Pods que o desejado e cria um novo. **Auto-healing em ação.**

## Passo 10 — Limpar

```bash
kubectl delete -f deploy.yaml
```

## ✅ Critério de sucesso

Você consegue, sem olhar:

1. Criar um Deployment com `replicas`, `maxSurge`, `maxUnavailable`
2. Acompanhar um rollout
3. Voltar pra revisão anterior
4. Explicar **por que** uma imagem ruim em rolling update não derruba a app

## Reflexão / pergunta de prova

- Qual a diferença entre `kubectl rollout undo` e dar `apply` de um YAML antigo?
- Por que o Deployment manter o ReplicaSet antigo com `replicas=0` (em vez de deletar)?
- Quantos Pods rodam no pico de um update com `replicas=10, maxSurge=25%, maxUnavailable=25%`? (Resp.: até 13.)
