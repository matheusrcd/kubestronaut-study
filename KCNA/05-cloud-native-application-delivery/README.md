# Domínio 5 — Cloud Native Application Delivery (8% da prova)

GitOps, CI/CD, padrões de deploy. Pouco peso mas conceitos são bem definidos.

## 📑 Conteúdo

1. [Fundamentos de Application Delivery](01-fundamentos-application-delivery.md)
2. [GitOps e seus princípios](02-gitops-principios.md)
3. [Push vs Pull-based Deployments](03-push-vs-pull-deploy.md)
4. [CI/CD com GitOps](04-cicd-com-gitops.md)
5. [Argo CD](05-argocd.md)
6. [Flux](06-flux.md)
7. [Helm](07-helm.md)
8. [Kustomize](08-kustomize.md)

## 🧪 Labs

- [`labs/lab-07-gitops-argocd.md`](labs/lab-07-gitops-argocd.md) — instala Argo CD, cria Application e demonstra self-heal

## 🎯 Desafios

[`desafios.md`](desafios.md) — 12 questões estilo prova + tarefas livres.

## 📝 O que cai mais

- **4 princípios GitOps** (OpenGitOps):
  1. **Declarative** — sistema descrito declarativamente
  2. **Versioned & Immutable** — desejado armazenado em git, com versão
  3. **Pulled automatically** — agente sincroniza automaticamente
  4. **Continuously reconciled** — agente observa divergências e corrige
- **Push vs Pull**:
  - **Push**: CI (Jenkins/GitHub Actions) chama `kubectl apply` ou `helm upgrade` no cluster. Mais simples; cluster precisa expor credenciais ao CI.
  - **Pull**: agente dentro do cluster (ArgoCD, Flux) puxa do git. Mais seguro; credenciais ficam no cluster.
- **CI ≠ CD** — CI cria artefato (imagem), CD coloca em ambientes
- **ArgoCD vs Flux**: ambos GitOps controllers; ArgoCD tem UI rica, Flux é mais "kubernetes-native" via CRDs
- **Helm**: package manager. Chart é o template; release é uma instância instalada
- **Kustomize** já vem dentro do `kubectl` (`kubectl apply -k`)

## 🎯 Aprofundar

Conteúdo cobre o currículo da KodeKloud + extras de prova (Flux, Kustomize, progressive delivery). Peça no chat para detalhar Argo Rollouts/Flagger ou ApplicationSets.
