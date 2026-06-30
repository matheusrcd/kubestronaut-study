# 4. Cluster Autoscaler (CA)

## Resumo executivo

Enquanto HPA/VPA mexem nos **Pods**, o **Cluster Autoscaler** mexe na **infraestrutura**: adiciona ou remove **nodes** conforme a necessidade de agendamento.

```
Pods em estado Pending por falta de espaço?  ──► CA adiciona node
Nodes subutilizados por um tempo?             ──► CA remove node (drena antes)
```

> 📝 **KCNA Exam:** CA = escala de **nodes**. Gatilho de scale-up = **Pods Pending** que não cabem em nenhum node atual.

## Como decide

### Scale up
- Dispara quando há Pods **Pending** porque nenhum node tem recursos suficientes (CPU/mem) ou afinidade compatível.
- Pede ao provedor de nuvem (via node group / autoscaling group) para criar mais um node.

### Scale down
- Quando um node está **subutilizado** por um período (default ~10 min) e seus Pods cabem em outros nodes.
- O CA **cordon + drain** o node (despeja Pods respeitando PodDisruptionBudgets) e então o remove.

## Depende do provedor

O CA é integrado a **node groups** do cloud provider:

| Provider | Mecanismo |
|----------|-----------|
| AWS | Auto Scaling Groups / Karpenter |
| GCP | Managed Instance Groups / GKE node pools |
| Azure | VM Scale Sets |
| on-prem | depende da infra (cluster-api, etc.) |

> ❗ Em cluster local (kind/minikube) **não há Cluster Autoscaler** — não há provedor para criar VMs.

## Karpenter (alternativa moderna — bom citar)

Projeto (originado na AWS, agora CNCF) que substitui o Cluster Autoscaler clássico:

- Provisiona nodes **just-in-time** com o tipo/tamanho ideal para os Pods pendentes (não preso a node groups fixos).
- Mais rápido e eficiente em custo.

## O trio em ação (mental model)

```
1. Tráfego sobe → HPA cria mais Pods
2. Novos Pods não cabem → ficam Pending
3. Cluster Autoscaler vê Pending → adiciona node
4. Pods são agendados no node novo
5. Tráfego cai → HPA reduz Pods → CA remove node ocioso
```

> 📝 **KCNA Exam:** essa cadeia HPA→Pending→CA é um cenário de prova clássico.

## O que impede um node de ser removido

- Pods sem controller (Pod "pelado") sem permissão de despejo
- Pods com `PodDisruptionBudget` restritivo
- Pods usando `local storage` / hostPath
- Anotação `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`

## Pegadinhas comuns

- **"Cluster Autoscaler escala Pods"** → ❌ escala **nodes**.
- **"CA funciona em kind/minikube"** → ❌ precisa de cloud provider/node group.
- **"CA remove node imediatamente quando ocioso"** → ⚠️ espera um período e drena antes.
- **"CA decide pelo uso de CPU do node"** → ❌ scale-up é por **Pods Pending**, não por uso atual.

## Próximo

→ [05-serverless.md](05-serverless.md)
