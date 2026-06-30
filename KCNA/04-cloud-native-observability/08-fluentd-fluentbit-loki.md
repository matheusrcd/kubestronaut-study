# 8. Logging em Kubernetes (Fluentd, Fluent Bit, Loki, ELK)

## Resumo executivo

Logs em K8s são **efêmeros** — somem quando o Pod morre. Para retê-los e pesquisá-los, usa-se um **pipeline de logging**: um **agente** em cada node coleta os logs dos containers e envia para um **backend** central.

```
Container (stdout/stderr) ──► node: /var/log/containers/*.log
                                       │
                          [agente: Fluentd / Fluent Bit]   ← DaemonSet (1 por node)
                                       │
                          [backend: Loki / Elasticsearch] ──► UI (Grafana / Kibana)
```

> 📝 **KCNA Exam:** logs de containers vêm do **stdout/stderr**; um **DaemonSet** coleta em cada node. Cai como conceito.

## Como o K8s lida com logs por padrão

- A app deve escrever em **stdout/stderr** (não em arquivos internos).
- O kubelet/runtime grava em `/var/log/containers/` no node.
- `kubectl logs <pod>` lê esses arquivos.
- **Limitação:** se o Pod é deletado ou o node morre, os logs somem. Daí a necessidade de agregação.

```bash
kubectl logs meu-pod
kubectl logs meu-pod -c sidecar --previous   # do container que crashou
```

## Padrões de coleta

| Padrão | Como |
|--------|------|
| **Node-level agent** (mais comum) | DaemonSet lê `/var/log/containers/` de todos os Pods do node |
| **Sidecar** | container ao lado da app reenvia logs (quando a app não usa stdout) |
| **App envia direto** | a aplicação manda logs para o backend (menos comum) |

## Ferramentas

| Ferramenta | Papel |
|------------|-------|
| **Fluentd** | coletor/agregador de logs (projeto **graduated** CNCF), rico em plugins |
| **Fluent Bit** | versão **leve** do Fluentd (C, baixo consumo) — ideal como agente em node |
| **Logstash** | coletor do stack ELK |
| **Loki** | backend de logs da Grafana, "como Prometheus, mas para logs" (indexa labels, não o conteúdo) |
| **Elasticsearch** | backend de busca full-text do stack ELK/EFK |
| **Kibana / Grafana** | UI de visualização |

### Stacks clássicos

- **EFK** = Elasticsearch + Fluentd + Kibana
- **ELK** = Elasticsearch + Logstash + Kibana
- **PLG** = Promtail/Fluent Bit + **Loki** + **Grafana**

> 💡 **Fluentd vs Fluent Bit:** mesma família (CNCF). Fluentd é mais completo/pesado; Fluent Bit é leve, ótimo como agente por node. Muitas vezes usam-se juntos (Fluent Bit coleta → Fluentd agrega).

## Loki — destaque

- Inspirado no Prometheus: **indexa apenas labels** (não o texto completo) → barato e rápido.
- Integra nativamente com **Grafana** (mesma UI de métricas e logs).
- Bom para quem já usa Prometheus/Grafana.

## Boas práticas de logging

- App loga em **stdout/stderr** (deixa o K8s/agente cuidar do resto).
- **Logs estruturados** (JSON) facilitam parsing e busca.
- Não logar segredos/PII.
- Definir **retenção** (custo cresce rápido).
- Correlacionar logs com traces (trace_id) — onde OTel ajuda.

## Pegadinhas comuns

- **"`kubectl logs` mantém histórico após o Pod morrer"** → ❌ some; precisa de agregação.
- **"Loki indexa o conteúdo completo como o Elasticsearch"** → ❌ Loki indexa **labels**, não o texto inteiro.
- **"A app deve escrever logs em arquivo dentro do container"** → ⚠️ prefira stdout/stderr.
- **"Fluentd e Fluent Bit são concorrentes de fornecedores diferentes"** → ❌ mesma família CNCF.

## Próximo

→ [09-cost-management.md](09-cost-management.md)
