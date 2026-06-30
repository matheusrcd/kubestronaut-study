# 5. Prometheus — tipos de métrica e PromQL

## Resumo executivo

Toda métrica do Prometheus é uma **série temporal** identificada por **nome + labels**, com valores numéricos no tempo:

```
http_requests_total{method="GET", status="200", instance="api:8080"}  →  5234
└──────┬──────────┘ └──────────────┬────────────────────────────┘     └─┬─┘
    nome da métrica            labels (dimensões)                       valor
```

Existem **4 tipos de métrica**: **counter, gauge, histogram, summary**.

> 📝 **KCNA Exam:** os **4 tipos de métrica** caem com frequência. Saiba diferenciar counter (só sobe) de gauge (sobe e desce).

## Os 4 tipos

| Tipo | Comportamento | Exemplo | Pergunta que responde |
|------|---------------|---------|------------------------|
| **Counter** | só **aumenta** (ou zera ao reiniciar) | `http_requests_total` | "quantas vezes ao todo?" |
| **Gauge** | sobe e **desce** | `node_memory_MemAvailable_bytes`, temperatura | "qual o valor agora?" |
| **Histogram** | distribui observações em **buckets** | `http_request_duration_seconds` | "quantas requests < 0,3s?" |
| **Summary** | quantis calculados no cliente | latência p50/p90/p99 | "qual a latência no percentil X?" |

### Counter
- Nunca diminui. Para reiniciar, vai a zero (reset).
- Você quase nunca olha o valor cru — usa `rate()` para ver "por segundo".

### Gauge
- Valor instantâneo que varia nos dois sentidos.
- Ex.: uso de memória, número de Pods, conexões ativas.

### Histogram
- Conta observações em **faixas (buckets)** cumulativas + `_sum` e `_count`.
- Permite calcular **quantis no servidor** com `histogram_quantile()`.
- Ideal para latência e tamanhos.

### Summary
- Calcula quantis **no cliente** (na aplicação).
- Mais barato de consultar, mas não agrega bem entre instâncias.
- Histogram é geralmente preferido em ambientes distribuídos.

## PromQL — o básico

| Consulta | O que faz |
|----------|-----------|
| `http_requests_total` | série crua |
| `http_requests_total{status="500"}` | filtra por label |
| `rate(http_requests_total[5m])` | taxa por segundo nos últimos 5 min (counters!) |
| `sum(rate(http_requests_total[5m])) by (status)` | soma agregando por status |
| `node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes` | razão (gauges) |
| `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))` | p95 de latência |

### Funções comuns
- `rate()` / `irate()` — taxa de counters por segundo.
- `sum()`, `avg()`, `max()`, `min()`, `count()` — agregações.
- `by (label)` / `without (label)` — agrupamento.
- `increase()` — incremento total no intervalo.

> 💡 Regra de ouro: **counter → quase sempre com `rate()`**. Olhar o valor absoluto de um counter raramente é útil.

## Convenções de nomes

- Counters terminam em `_total` (ex.: `http_requests_total`).
- Unidades no nome: `_seconds`, `_bytes` (sempre base SI, não ms/KB).
- Histogram gera 3 séries: `_bucket`, `_sum`, `_count`.

## OpenMetrics

Formato padrão (evoluído do formato Prometheus) para expor métricas em `/metrics`. É o "open standard" por trás do que os exporters expõem.

## Pegadinhas comuns

- **"Counter pode diminuir"** → ❌ só sobe (ou zera no restart).
- **"Gauge serve para contar total acumulado"** → ❌ isso é counter; gauge é valor instantâneo.
- **"Histogram calcula quantis no cliente"** → ❌ isso é summary; histogram usa buckets e calcula no servidor.
- **"Posso usar `rate()` em gauge"** → ⚠️ `rate()` é para counters; em gauge use `deriv()`/diferenças.

## Próximo

→ [06-prometheus-em-k8s.md](06-prometheus-em-k8s.md)
