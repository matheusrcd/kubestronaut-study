# 3. Push vs Pull-based Deployments

## Resumo executivo

Há duas formas de levar mudanças ao cluster:

| Modelo | Quem inicia o deploy | Onde ficam as credenciais |
|--------|----------------------|----------------------------|
| **Push** | um sistema **externo** (CI) chama o cluster | o CI precisa de credenciais do cluster |
| **Pull** | um **agente dentro do cluster** puxa do Git | as credenciais ficam **no cluster** |

GitOps idiomático é **pull-based**.

> 📝 **KCNA Exam:** pull = agente interno puxa do Git (mais seguro); push = CI externo empurra. Saber a diferença e o porquê de segurança.

## Push-based

```
CI (Jenkins/GitHub Actions) ──(kubectl apply / helm upgrade)──► Cluster
       │
       └── precisa de KUBECONFIG / credenciais do cluster
```

- O pipeline de CI tem acesso ao cluster e executa o deploy.
- Simples e direto; modelo "tradicional".
- **Desvantagem de segurança**: credenciais do cluster ficam expostas no CI (que é externo). Se o CI for comprometido, o cluster também.
- O cluster fica "passivo"; drift manual não é corrigido automaticamente.

## Pull-based (GitOps)

```
Git (config repo) ◄──(o agente PUXA)── Agente no cluster (Argo CD / Flux)
                                            │
                                            └── aplica no próprio cluster
```

- Um **agente dentro do cluster** observa o Git e aplica as mudanças **de dentro para fora**.
- O Git (nem o CI) precisa de credenciais do cluster.
- **Vantagens**:
  - credenciais do cluster **não saem** do cluster
  - reconciliação contínua (corrige drift)
  - o cluster pode estar atrás de firewall (só faz saída para o Git)
- É o modelo recomendado em GitOps.

## Comparação direta

| Critério | Push | Pull (GitOps) |
|----------|------|---------------|
| Quem aplica | CI externo | agente interno |
| Credenciais do cluster | no CI (fora) | dentro do cluster |
| Corrige drift sozinho | ❌ | ✅ |
| Cluster atrás de firewall | difícil | ✅ (só egress) |
| Complexidade inicial | menor | um pouco maior (instalar agente) |
| Exemplos | Jenkins, GitHub Actions com kubectl | Argo CD, Flux |

> 💡 Pull não significa "sem CI". Normalmente o **CI** ainda builda/testa a imagem e atualiza o **config repo**; o **CD** (deploy) é que vira pull, pelo agente.

## Fluxo combinado (o mais comum hoje)

```
1. Dev push no app repo
2. CI: build + test + push da imagem no registry
3. CI atualiza a tag da imagem no config repo (commit)
4. Agente GitOps (pull) detecta o commit
5. Agente aplica no cluster e reconcilia
```

## Pegadinhas comuns

- **"Pull-based é menos seguro porque expõe o Git"** → ❌ é **mais** seguro: as credenciais do cluster não saem dele.
- **"Push-based corrige config drift"** → ❌ não automaticamente; o pull (reconciliação contínua) sim.
- **"GitOps elimina o CI"** → ⚠️ não; o CI continua buildando/testando — só o **deploy** vira pull.

## Próximo

→ [04-cicd-com-gitops.md](04-cicd-com-gitops.md)
