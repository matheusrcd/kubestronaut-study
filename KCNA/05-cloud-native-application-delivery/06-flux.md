# 6. Flux

## Resumo executivo

**Flux** (Flux CD) é a outra grande ferramenta de **GitOps** para Kubernetes — também **pull-based** e projeto **graduated** da CNCF. Diferente do Argo CD (que tem UI central e o CRD `Application`), o Flux é **kubernetes-native**: tudo é configurado por **CRDs** e ele é composto por **controllers especializados** (o "GitOps Toolkit").

> 📝 **KCNA Exam:** Flux e Argo CD são as duas ferramentas GitOps mais citadas. Flux = baseado em CRDs/controllers, sem UI própria forte.

## GitOps Toolkit — os controllers

Flux é modular; cada controller cuida de uma parte:

| Controller | Função |
|------------|--------|
| **Source Controller** | busca fontes: Git repos, Helm repos, buckets (OCI) |
| **Kustomize Controller** | aplica manifests via Kustomize e reconcilia |
| **Helm Controller** | gerencia releases Helm declarativamente |
| **Notification Controller** | envia/recebe eventos (Slack, webhooks) |
| **Image Reflector / Automation** | detecta novas imagens e atualiza o Git (image updater nativo) |

## CRDs principais

```yaml
# 1) Onde está o estado desejado
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata: { name: app, namespace: flux-system }
spec:
  interval: 1m
  url: https://github.com/org/config-repo
  ref: { branch: main }
---
# 2) O que aplicar daquela fonte
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata: { name: app, namespace: flux-system }
spec:
  interval: 5m
  sourceRef: { kind: GitRepository, name: app }
  path: "./apps/production"
  prune: true
```

| CRD | Papel |
|-----|-------|
| `GitRepository` / `HelmRepository` / `OCIRepository` | a **fonte** |
| `Kustomization` | aplica + reconcilia manifests/overlays |
| `HelmRelease` | instala/atualiza um chart Helm |
| `ImagePolicy` / `ImageUpdateAutomation` | atualização automática de imagem no Git |

## Argo CD vs Flux (comparação de prova)

| | Argo CD | Flux |
|--|---------|------|
| Modelo | GitOps pull | GitOps pull |
| Configuração | CRD `Application` + UI web rica | múltiplos CRDs / controllers |
| UI | dashboard próprio forte | sem UI oficial robusta (usa Grafana/Weave GitOps) |
| Multi-tenancy | Projects, ApplicationSet | namespaces + RBAC + CRDs |
| Image update | Image Updater (add-on) | nativo (image controllers) |
| Filosofia | "plataforma" com UI | "toolkit" de componentes K8s-native |
| CNCF | graduated | graduated |

> 💡 Ambos cumprem os 4 princípios do OpenGitOps. A escolha é estilo: **Argo CD** se você quer UI e modelo de App centralizado; **Flux** se você quer composição via CRDs e integração GitOps mais "kubernetes-native".

## Bootstrap do Flux

```bash
flux bootstrap github \
  --owner=minha-org \
  --repository=config-repo \
  --branch=main \
  --path=clusters/prod
```

Esse comando instala o Flux **e** cria/commita a própria config dele no Git — coerente com GitOps (o próprio Flux é gerenciado por Git).

## Pegadinhas comuns

- **"Flux é push-based"** → ❌ é pull (GitOps), como o Argo CD.
- **"Flux tem o CRD Application"** → ❌ isso é do **Argo CD**; o Flux usa `GitRepository` + `Kustomization`/`HelmRelease`.
- **"Flux precisa de UI para funcionar"** → ❌ é todo CRD-driven; UI é opcional.
- **"Argo CD e Flux são incompatíveis com OpenGitOps"** → ❌ ambos seguem os 4 princípios.

## Próximo

→ [07-helm.md](07-helm.md)
