# Lab 05 — Horizontal Pod Autoscaler na prática

## Objetivos

- Instalar o Metrics Server no kind
- Criar um HPA e gerar carga para vê-lo escalar
- Observar o scale down

**Tempo:** 25 min.

## Passo 1 — Metrics Server (kind precisa de flag insecure-tls)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# kind usa certs self-signed; precisamos permitir
kubectl -n kube-system patch deployment metrics-server --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl -n kube-system rollout status deployment metrics-server
kubectl top nodes        # se retornar números, está funcionando
```

## Passo 2 — App com requests definidos (essencial para HPA)

```bash
cat > php.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: { name: php-apache }
spec:
  replicas: 1
  selector: { matchLabels: { app: php-apache } }
  template:
    metadata: { labels: { app: php-apache } }
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports: [{ containerPort: 80 }]
          resources:
            requests: { cpu: 200m }      # SEM isto, HPA por % não funciona
            limits:   { cpu: 500m }
---
apiVersion: v1
kind: Service
metadata: { name: php-apache }
spec:
  selector: { app: php-apache }
  ports: [{ port: 80 }]
EOF
kubectl apply -f php.yaml
```

## Passo 3 — Criar o HPA

```bash
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
kubectl get hpa php-apache --watch
```

No começo, TARGETS mostra algo como `0%/50%` e REPLICAS `1`.

## Passo 4 — Gerar carga (em outro terminal)

```bash
kubectl run -it --rm load --image=busybox -- /bin/sh -c \
  "while true; do wget -q -O- http://php-apache; done"
```

Volte ao terminal do `--watch`. Em ~1-2 min você vê TARGETS subir (ex.: `250%/50%`) e o HPA aumentar REPLICAS (3, 5, 7…).

```bash
kubectl get deployment php-apache       # replicas subiram
kubectl describe hpa php-apache          # eventos de scale
```

## Passo 5 — Parar a carga e ver o scale down

Interrompa o gerador de carga (Ctrl+C). O HPA tem uma **janela de estabilização** (default 5 min) antes de reduzir — seja paciente. As réplicas voltam para 1.

## Limpar

```bash
kubectl delete -f php.yaml
kubectl delete hpa php-apache
```

## ✅ Critério de sucesso

1. Explicar por que `requests.cpu` é obrigatório para HPA por utilização
2. Ver a fórmula em ação (CPU% alto → mais réplicas)
3. Entender a janela de estabilização no scale down

## Pergunta de prova

- O HPA chegou ao `maxReplicas` mas os Pods novos ficam `Pending`. O que está faltando e qual autoscaler resolveria? (Resp.: faltam recursos no cluster; o **Cluster Autoscaler** adicionaria nodes — não disponível em kind.)
