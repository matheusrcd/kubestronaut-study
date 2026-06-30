# 3. Prometheus — uso e arquitetura

## Resumo executivo

**Prometheus** é o sistema de **métricas e alertas** padrão do mundo cloud native (2º projeto a se graduar na CNCF, depois do Kubernetes). Características marcantes:

- Modelo **pull** (scrape): o Prometheus **vai buscar** as métricas nos alvos.
- Banco de **séries temporais (TSDB)** próprio, no disco local.
- Linguagem de consulta **PromQL**.
- Descoberta dinâmica de alvos (service discovery), ideal para K8s.

> 📝 **KCNA Exam:** Prometheus é **pull-based** e armazena **séries temporais**. Memorize.

## Use case — para que serve

- Monitorar infra (nodes: CPU, memória, disco) e aplicações (latência, req/s, erros).
- Disparar **alertas** (via Alertmanager) quando métricas cruzam limiares.
- Alimentar **dashboards** (geralmente Grafana).
- Base para SLIs/SLOs e para HPA (via adapter).

## Arquitetura

```
        ┌──────────────┐   scrape (pull, HTTP /metrics)
        │  Prometheus  │ ───────────────► [ targets ]
        │   Server     │                   ├─ node-exporter (:9100)
        │  ┌────────┐  │                   ├─ app /metrics
        │  │  TSDB  │  │                   └─ cAdvisor, kube-state-metrics...
        │  └────────┘  │
        │  PromQL      │ ◄── Grafana / API
        └──────┬───────┘
               │ alertas
        ┌──────▼───────┐      ┌──────────────┐
        │ Alertmanager │ ───► │ email/Slack/  │
        └──────────────┘      │ PagerDuty...  │
                              └──────────────┘

  Jobs batch ──push──► [ Pushgateway ] ◄──scrape── Prometheus
```

### Componentes

| Componente | Função |
|------------|--------|
| **Prometheus Server** | faz o scrape, armazena no TSDB, avalia regras |
| **TSDB** | banco de séries temporais (no disco local) |
| **Exporters** | expõem métricas de sistemas que não falam Prometheus nativamente |
| **Pushgateway** | recebe métricas **push** de jobs curtos/batch (que terminam antes do scrape) |
| **Alertmanager** | recebe alertas do server e roteia (dedup, silence, agrupamento) |
| **Service discovery** | descobre alvos dinamicamente (K8s, Consul, EC2…) |
| **PromQL / API** | consulta dos dados (usada por Grafana) |

> 📝 **KCNA Exam:** **Alertmanager** roteia/agrupa alertas (não é o que os gera — as regras no server geram). **Pushgateway** é a exceção "push" para jobs batch.

## Pull vs Push

| | Pull (padrão Prometheus) | Push (exceção: Pushgateway) |
|--|--------------------------|------------------------------|
| Quem inicia | Prometheus busca | o alvo envia |
| Bom para | serviços de longa duração | jobs batch curtos |
| Vantagem | sabe se o alvo está up (scrape falhou = down) | captura jobs efêmeros |

## Exporters

Tradutores: pegam métricas de um sistema e expõem em `/metrics` no formato Prometheus.

| Exporter | Expõe |
|----------|-------|
| **node_exporter** | métricas do host (CPU, RAM, disco, rede) — porta **9100** |
| **cAdvisor** | métricas de **containers** (já embutido no kubelet) |
| **kube-state-metrics** | estado de objetos K8s (réplicas, status de Deployments) |
| **blackbox_exporter** | sonda endpoints externos (HTTP, ICMP) |
| exporters de DB | mysqld_exporter, postgres_exporter, redis_exporter… |

### node_exporter

- Roda em **cada node** (tipicamente como DaemonSet no K8s).
- Expõe hardware/OS: `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_filesystem_avail_bytes`…
- Porta padrão **9100**.

> 📝 **KCNA Exam:** **node_exporter = métricas do host**; **cAdvisor = métricas de containers**; **kube-state-metrics = estado de objetos K8s**. Não confundir.

## Grafana (complemento)

- Não faz parte do Prometheus, mas é o par clássico.
- Lê o Prometheus via PromQL e monta **dashboards** visuais.
- Suporta alertas e múltiplas fontes de dados.

## Pegadinhas comuns

- **"Prometheus é push por padrão"** → ❌ é **pull** (scrape). Push só via Pushgateway.
- **"Alertmanager gera os alertas"** → ⚠️ as **regras no server** geram; o Alertmanager **roteia**.
- **"node_exporter mostra métricas de containers"** → ❌ isso é cAdvisor; node_exporter é do host.
- **"Prometheus guarda logs"** → ❌ guarda **métricas** (séries temporais). Logs = Loki/ELK.

## Próximo

→ [04-prometheus-config.md](04-prometheus-config.md)
