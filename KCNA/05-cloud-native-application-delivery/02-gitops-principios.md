# 2. GitOps e seus princípios

## Resumo executivo

**GitOps** é um modelo operacional onde o **Git é a única fonte da verdade** do estado desejado da infraestrutura e das aplicações. Um **agente** dentro do cluster compara continuamente o estado real com o que está no Git e **reconcilia** as diferenças.

```
Git (estado desejado) ──► agente no cluster compara ──► aplica diferenças ──► cluster converge
        ▲                                                                          │
        └──────────────── desvio detectado? reconcilia de volta ──────────────────┘
```

> 📝 **KCNA Exam:** GitOps = **Git como fonte da verdade** + **reconciliação contínua**. Os 4 princípios do OpenGitOps caem.

## Por que GitOps

- **Auditável**: todo mudança é um commit (quem, quando, o quê) → histórico e rollback fáceis (`git revert`).
- **Declarativo**: você descreve o **estado desejado**, não passos.
- **Consistente**: o cluster sempre converge para o Git; "config drift" é corrigido automaticamente.
- **Seguro**: ninguém precisa de credenciais do cluster — o agente puxa do Git (veja [03-push-vs-pull-deploy.md](03-push-vs-pull-deploy.md)).

## Os 4 princípios do OpenGitOps

A **OpenGitOps** (working group da CNCF) define 4 princípios:

| # | Princípio | Significado |
|---|-----------|-------------|
| 1 | **Declarative** | o sistema é descrito **declarativamente** (estado desejado, não comandos) |
| 2 | **Versioned and Immutable** | o estado desejado é **versionado** e **imutável** (Git, com histórico) |
| 3 | **Pulled Automatically** | agentes de software **puxam** o estado desejado automaticamente |
| 4 | **Continuously Reconciled** | agentes **observam e reconciliam** continuamente o estado real com o desejado |

> 📝 **KCNA Exam:** memorize os 4: **Declarative, Versioned/Immutable, Pulled Automatically, Continuously Reconciled.**

## Reconciliação contínua (o coração do GitOps)

```
loop:
  estado_desejado = ler do Git
  estado_atual    = ler do cluster
  if diferença:
      aplicar(estado_desejado)   # corrige drift
```

- Se alguém faz `kubectl edit` à mão (drift), o agente **desfaz** e volta ao que está no Git.
- A única forma "legítima" de mudar o cluster é via **commit no Git**.

## Estrutura típica de repositórios

| Repo | Conteúdo |
|------|----------|
| **App repo** | código-fonte da aplicação + Dockerfile |
| **Config/GitOps repo** | manifests K8s / Helm / Kustomize (estado desejado) |

Fluxo: CI builda a imagem e **atualiza o config repo** (nova tag) → o agente GitOps detecta e faz o deploy.

## O que GitOps NÃO é

- **Não é** apenas "usar Git para guardar YAML" — o diferencial é a **reconciliação automática por um agente**.
- **Não é** o mesmo que CI/CD tradicional com `kubectl apply` num pipeline (isso é push; veja o próximo arquivo).

## Ferramentas

| Ferramenta | Notas |
|------------|-------|
| **Argo CD** | GitOps com UI rica, modelo de App (CNCF graduated) |
| **Flux** | GitOps kubernetes-native via CRDs (CNCF graduated) |
| **Jenkins X**, **Rancher Fleet** | outras opções |

## Benefícios resumidos

| Benefício | Como o GitOps entrega |
|-----------|------------------------|
| Rollback fácil | `git revert` → agente reverte o cluster |
| Auditoria | histórico de commits |
| Sem drift | reconciliação contínua |
| Menos credenciais expostas | modelo pull (agente puxa) |
| Onboarding | o Git descreve todo o estado |

## Pegadinhas comuns

- **"GitOps = guardar YAML no Git"** → ⚠️ falta a parte essencial: **agente reconciliando continuamente**.
- **"No GitOps você roda kubectl apply do pipeline"** → ❌ isso é push tradicional; GitOps idiomático é **pull** pelo agente.
- **"Drift manual permanece"** → ❌ a reconciliação contínua desfaz mudanças fora do Git.

## Próximo

→ [03-push-vs-pull-deploy.md](03-push-vs-pull-deploy.md)
