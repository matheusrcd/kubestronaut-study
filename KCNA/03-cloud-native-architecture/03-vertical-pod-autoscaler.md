# 3. Vertical Pod Autoscaler (VPA)

## Resumo executivo

O **VPA** ajusta automaticamente os **requests e limits de CPU/memória** dos Pods — em vez de adicionar réplicas, ele torna cada Pod "do tamanho certo".

```
Pod pedindo de menos (e sofrendo)?  ──► VPA sobe os requests
Pod pedindo demais (desperdício)?   ──► VPA baixa os requests
```

> 📝 **KCNA Exam:** VPA = **scale vertical** (recursos por Pod). Geralmente **recria o Pod** para aplicar mudanças.

## Componentes do VPA

| Componente | Função |
|------------|--------|
| **Recommender** | observa uso histórico e calcula requests/limits ideais |
| **Updater** | despeja Pods cujos recursos estão fora do recomendado |
| **Admission Controller** | injeta os recursos recomendados em Pods novos na criação |

> ❗ O VPA **não vem instalado** por padrão (diferente do HPA). É um add-on separado.

## Modos de atualização (`updateMode`)

| Modo | Comportamento |
|------|---------------|
| `Off` | só **recomenda** (não altera nada) — ótimo para descobrir o tamanho certo |
| `Initial` | aplica recomendações **só na criação** do Pod |
| `Recreate` | despeja e recria Pods para aplicar novos valores |
| `Auto` | hoje = como `Recreate` (futuramente, in-place sem recriar) |

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: { name: web-vpa }
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Auto"
```

## Por que recriar o Pod?

Mudar requests/limits de um container **em execução** historicamente exigia recriá-lo (o "in-place resize" só virou recurso recente/alpha). Por isso `Auto`/`Recreate` causam disrupção — algo a considerar para apps sensíveis.

## VPA vs HPA (a confusão clássica)

| | HPA | VPA |
|--|-----|-----|
| Ajusta | nº de réplicas | CPU/mem por Pod |
| Direção | horizontal | vertical |
| Disrupção | nenhuma (adiciona/remove Pods) | recria Pods |
| Vem por padrão | sim (com Metrics Server) | não (add-on) |
| Bom para | tráfego variável | dimensionar recursos corretos |

> ⚠️ HPA + VPA na **mesma métrica de CPU/mem conflitam**. Use VPA em modo `Off`/recomendação, ou HPA com métrica custom.

## Quando usar

- App cujo consumo é difícil de estimar e você quer "right-sizing" automático.
- Batch jobs com perfil de recurso variável.
- Modo `Off` é ótimo só para **descobrir** os requests ideais e aplicar manualmente.

## Pegadinhas comuns

- **"VPA adiciona réplicas"** → ❌ isso é HPA.
- **"VPA aplica mudanças sem recriar o Pod"** → ⚠️ hoje normalmente recria (Recreate/Auto).
- **"VPA já vem no cluster"** → ❌ é add-on separado.
- **"Uso HPA e VPA juntos na CPU sem cuidado"** → ⚠️ conflitam.

## Próximo

→ [04-cluster-autoscaler.md](04-cluster-autoscaler.md)
