# 4. CI/CD com GitOps

## Resumo executivo

A combinação moderna separa claramente responsabilidades:

- **CI** (continuous integration) → builda e testa o código, gera a **imagem**.
- **CD via GitOps** → um agente puxa do Git e **reconcilia** o cluster com o estado desejado.

```
┌─────────── CI ───────────┐     ┌──────────── CD (GitOps) ────────────┐
push → build → test → image  →  commit no config repo  →  agente puxa → deploy
       (GitHub Actions/Jenkins)        (atualiza tag)        (Argo CD/Flux)
```

> 📝 **KCNA Exam:** a fronteira CI↔CD: CI termina ao publicar a imagem + atualizar o repo de config; o CD (GitOps) assume daí.

## Onde termina o CI e começa o CD

| Fase | Faz | Ferramenta |
|------|-----|-----------|
| **CI** | clone, build, test, lint, **scan**, push da imagem | GitHub Actions, GitLab CI, Jenkins, Tekton |
| **ponte** | atualizar a **tag da imagem** no config repo | bot/automação do CI |
| **CD** | detectar commit, aplicar, reconciliar | Argo CD, Flux |

## Dois repositórios (padrão GitOps)

```
app-repo/                 config-repo/ (GitOps)
├── src/                  ├── deployment.yaml   (image: app:v1.4.2)
├── Dockerfile            ├── service.yaml
└── .github/workflows/    └── kustomization.yaml
   (CI: build+push)
```

- O **CI** vive no app-repo (ou separado) e produz a imagem.
- O **config-repo** é a fonte da verdade do deploy; o agente GitOps observa **ele**.
- Promoção entre ambientes = **commit/PR** mudando overlays (dev → staging → prod).

## Image updater / automação de tag

Como a tag da imagem muda a cada build, há automações que **commitam a nova tag** no config repo:

- **Argo CD Image Updater**
- **Flux image automation controllers**

Assim o ciclo fica totalmente automático: nova imagem → novo commit → reconciliação → deploy.

## Pipeline exemplo (GitHub Actions, conceitual)

```yaml
name: ci
on: { push: { branches: [main] } }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build & push image
        run: |
          docker build -t myrepo/app:${{ github.sha }} .
          docker push myrepo/app:${{ github.sha }}
      - name: Bump tag no config repo
        run: |
          # clona config-repo, edita a tag, commita
          ...
```

O deploy em si **não** está aqui — fica a cargo do agente GitOps (pull).

## Progressive delivery

Camada acima do CD básico, controla **como** a nova versão recebe tráfego:

| Técnica | Ferramenta |
|---------|-----------|
| Canary / Blue-Green automatizados | **Argo Rollouts**, **Flagger** |
| Análise de métricas para promover/abortar | Flagger + Prometheus |

> 💡 "Progressive delivery" = entregar gradualmente com checagem automática de saúde (rollback se métricas piorarem).

## Benefícios do conjunto

- **Velocidade** com segurança (testes + reconciliação).
- **Rollback** trivial (`git revert` no config repo).
- **Rastreabilidade** total (cada deploy é um commit).
- **Separação de responsabilidades** (dev no app, ops no config).

## Pegadinhas comuns

- **"O CI faz o deploy no GitOps"** → ❌ o CI só publica a imagem/atualiza o config repo; o deploy é do agente (pull).
- **"Um único repo basta sempre"** → ⚠️ funciona, mas o padrão GitOps separa **app** e **config**.
- **"GitOps inclui canary nativamente"** → ⚠️ canary avançado vem de Argo Rollouts/Flagger, não do GitOps básico.

## Próximo

→ [05-argocd.md](05-argocd.md)
