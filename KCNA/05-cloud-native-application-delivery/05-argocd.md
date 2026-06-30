# 5. Argo CD

## Resumo executivo

**Argo CD** é uma ferramenta de **GitOps (pull-based)** para Kubernetes: roda **dentro do cluster**, observa um repositório Git e mantém o cluster sincronizado com o estado desejado. Tem uma **UI web** rica e é projeto **graduated** da CNCF.

```
Git repo (manifests/Helm/Kustomize) ──► Argo CD ──► sincroniza ──► cluster
                                          │
                                  detecta drift → mostra OutOfSync → sync
```

> 📝 **KCNA Exam:** Argo CD = GitOps, pull-based, dentro do cluster, com o CRD **Application**. Reconcilia o cluster com o Git.

## Conceito central: o `Application`

Um CRD que diz ao Argo CD **o que** sincronizar e **para onde**:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/config-repo
    targetRevision: main
    path: apps/guestbook            # pasta com os manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true                   # remove o que sumiu do Git
      selfHeal: true                # corrige drift automaticamente
```

| Campo | Significado |
|-------|-------------|
| `source` | de onde vem o estado desejado (repo, branch, path) |
| `destination` | em qual cluster/namespace aplicar |
| `syncPolicy.automated` | sincroniza sem clique manual |
| `prune` | apaga recursos removidos do Git |
| `selfHeal` | desfaz drift manual no cluster |

## Estados de sincronização

| Estado | Significado |
|--------|-------------|
| **Synced** | cluster == Git |
| **OutOfSync** | há diferença (alguém mudou Git ou cluster) |
| **Healthy / Degraded / Progressing** | saúde dos recursos (ex.: Deployment pronto?) |

Sync pode ser **manual** (você clica/CLI) ou **automated** (Argo aplica sozinho).

## Suporta vários formatos de manifests

Argo CD renderiza a `source` que pode ser:

- **YAML puro / diretório**
- **Helm** (renderiza o chart com values)
- **Kustomize** (aplica overlays)
- **Jsonnet**

## Recursos avançados

| Recurso | Função |
|---------|--------|
| **App of Apps** | uma Application que aponta para outras (gerencia muitas apps) |
| **ApplicationSet** | gera Applications dinamicamente (multi-cluster, multi-ambiente) |
| **Sync waves / hooks** | ordena a aplicação de recursos (ex.: migração antes do deploy) |
| **Projects** | agrupam apps com restrições (RBAC, repos/destinos permitidos) |
| **Image Updater** | atualiza a tag da imagem no Git automaticamente |

## Fluxo de uso (mental model)

```
1. Instala Argo CD no cluster (namespace argocd)
2. Cria uma Application apontando para o config repo
3. Argo CD compara Git × cluster
4. Aplica (sync) → cluster fica Synced/Healthy
5. Você muda algo no Git → Argo detecta OutOfSync → sincroniza
6. Alguém mexe no cluster à mão → selfHeal desfaz
```

## Argo CD vs Argo Workflows vs Argo Rollouts

Tudo é "Argo", mas são projetos diferentes:

| Projeto | Função |
|---------|--------|
| **Argo CD** | GitOps / continuous delivery (deploy) |
| **Argo Workflows** | motor de workflows/jobs (CI, pipelines, batch) |
| **Argo Rollouts** | progressive delivery (canary, blue/green) |
| **Argo Events** | dispara workflows por eventos |

> 📝 **KCNA Exam:** não confunda Argo **CD** (deploy/GitOps) com Argo **Workflows** (pipelines) e Argo **Rollouts** (canary).

## Pegadinhas comuns

- **"Argo CD roda fora do cluster e empurra"** → ❌ roda **dentro** e **puxa** (pull/GitOps).
- **"`prune` cria recursos"** → ❌ `prune` **remove** o que saiu do Git.
- **"Argo CD só funciona com Helm"** → ❌ suporta YAML, Helm, Kustomize, Jsonnet.
- **"Argo CD é o mesmo que Argo Workflows"** → ❌ CD = deploy; Workflows = pipelines.

## Próximo

→ [06-flux.md](06-flux.md)
