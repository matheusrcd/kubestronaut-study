# Lab 07 — GitOps com Argo CD

## Objetivos

- Instalar o Argo CD no cluster
- Criar uma Application apontando para um repo Git
- Ver a sincronização e provar a **reconciliação** (self-heal) na prática

**Tempo:** 30 min.

## Passo 1 — Instalar Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
```

## Passo 2 — Acessar a UI

```bash
# senha inicial do admin
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

kubectl -n argocd port-forward svc/argocd-server 8080:443 &
```

Abra https://localhost:8080 (aceite o cert self-signed), user `admin`.

## Passo 3 — Criar uma Application (repo público de exemplo)

Use o repo oficial de exemplos do Argo:

```bash
cat > app.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF
kubectl apply -f app.yaml
```

## Passo 4 — Observar a sincronização

```bash
kubectl -n argocd get applications
kubectl get all -n guestbook
```

Na UI, a app aparece **Synced / Healthy**. O Argo criou o Deployment e o Service a partir do Git.

## Passo 5 — Provar o self-heal (o coração do GitOps)

Tente "burlar" o estado escalando manualmente:

```bash
kubectl -n guestbook scale deployment guestbook-ui --replicas=5
kubectl -n guestbook get deploy guestbook-ui -w
```

Observe: o Argo CD detecta **OutOfSync** e **reverte** para o valor do Git (1 réplica). Você não consegue manter o drift — exatamente o princípio "continuously reconciled".

## Passo 6 — Atualizar via "Git" (simulado)

Como você não controla o repo de exemplo, simule mudando o destino e re-sincronizando, ou faça fork do repo, altere `replicas` no manifesto, commit, e veja o Argo aplicar. Esse é o fluxo real: **mudança só por commit**.

## Limpar

```bash
kubectl delete -f app.yaml
kubectl delete namespace guestbook argocd
```

## ✅ Critério de sucesso

1. Explicar o que é uma `Application` e seus campos `source`/`destination`
2. Demonstrar self-heal (drift desfeito)
3. Explicar por que isso é pull-based e por que é mais seguro

## Pergunta de prova

- No GitOps, qual a forma correta de aumentar as réplicas em produção? (Resp.: **commit** no repo de config; o agente reconcilia. `kubectl scale` seria desfeito pelo self-heal.)
