# 1. Fundamentos de Application Delivery

## Resumo executivo

**Application delivery** é o caminho do **código** até estar **rodando em produção** de forma confiável e repetível. Em cloud native, isso é automatizado por **pipelines (CI/CD)** e, cada vez mais, por **GitOps**.

```
Código ──► Build ──► Test ──► Empacotar (imagem) ──► Deploy ──► Operar
└────────── CI ──────────┘   └──────────── CD ──────────────┘
```

> 📝 **KCNA Exam:** saiba distinguir **CI** (integração/build/test) de **CD** (delivery/deployment). Cai com frequência.

## CI — Continuous Integration

Integrar mudanças de código **frequentemente**, com **build e testes automáticos** a cada commit/PR.

- Objetivo: detectar problemas cedo.
- Saída típica: um **artefato** (imagem de container) versionado e testado.
- Ferramentas: GitHub Actions, GitLab CI, Jenkins, CircleCI, Tekton, Argo Workflows.

## CD — duas leituras

A sigla CD tem **dois significados** (cuidado na prova):

| Sigla | Nome | Significa |
|-------|------|-----------|
| **CD** | Continuous **Delivery** | toda mudança é **deployável** automaticamente, mas o deploy em prod tem **aprovação manual** |
| **CD** | Continuous **Deployment** | todo commit aprovado vai para produção **automaticamente**, sem aprovação manual |

> ❗ A diferença é o **gate manual**: Delivery tem; Deployment não.

## O pipeline típico

```
1. Dev faz push / abre PR
2. CI: build da imagem + testes + lint + scan de segurança
3. Imagem publicada no registry (com tag/versão)
4. CD: deploy em staging → testes → deploy em produção
5. Observabilidade confirma saúde (e dispara rollback se preciso)
```

## Empacotamento para Kubernetes

Antes de "deployar", os manifests precisam ser gerados/parametrizados. Opções:

| Abordagem | O que é |
|-----------|---------|
| **YAML puro** | manifests estáticos (`kubectl apply`) |
| **Kustomize** | base + overlays por ambiente (sem templates) |
| **Helm** | charts com templates e values (package manager) |

Detalhes em [07-helm.md](07-helm.md) e [08-kustomize.md](08-kustomize.md).

## Estratégias de deploy

| Estratégia | Como | Risco |
|------------|------|-------|
| **Rolling** (padrão Deployment) | troca Pods aos poucos | baixo |
| **Recreate** | derruba tudo, sobe novo | downtime |
| **Blue/Green** | sobe ambiente novo (green) paralelo, troca o tráfego de uma vez | precisa do dobro de recursos |
| **Canary** | manda % do tráfego para a versão nova, aumenta gradual | controle fino, mais complexo |

> 💡 Blue/Green e Canary não são nativos do Deployment — usa-se Service/Ingress manipulados, ou **Argo Rollouts** / **Flagger**.

## Maturidade da entrega

```
Manual (kubectl apply na mão)
   ↓
Scripts / CI chamando kubectl
   ↓
GitOps (git como fonte da verdade, agente reconcilia)
```

GitOps é o estado da arte em cloud native — o resto do domínio aprofunda isso.

## Pegadinhas comuns

- **"CI faz o deploy em produção"** → ❌ CI builda/testa; o **CD** faz o deploy.
- **"Continuous Delivery = Continuous Deployment"** → ❌ Delivery tem gate manual; Deployment é automático até prod.
- **"Blue/Green é estratégia nativa do Deployment"** → ❌ requer orquestração extra (Service/Argo Rollouts).

## Próximo

→ [02-gitops-principios.md](02-gitops-principios.md)
