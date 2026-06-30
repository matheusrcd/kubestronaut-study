# 2. SLI, SLO e SLA

## Resumo executivo

Três siglas que medem **confiabilidade de serviço**, em camadas:

```
SLI (indicador)  ──►  SLO (objetivo interno)  ──►  SLA (contrato externo)
"o que medimos"      "a meta que buscamos"        "a promessa ao cliente (com multa)"
```

| Sigla | É… | Exemplo | Público |
|-------|----|---------|---------|
| **SLI** | Service Level **Indicator** — a métrica | % de requests com status 200 e < 300ms | técnico |
| **SLO** | Service Level **Objective** — a meta | 99,9% das requests OK por mês | interno (time) |
| **SLA** | Service Level **Agreement** — o contrato | "99,5% ou reembolso de X%" | externo (cliente) |

> 📝 **KCNA Exam:** ordem e relação SLI → SLO → SLA caem com frequência. **SLI mede, SLO almeja, SLA contrata.**

## SLI — Service Level Indicator

A **medição** concreta da qualidade. Sempre uma razão "eventos bons / eventos totais".

Exemplos de SLI:
- **Disponibilidade**: requests bem-sucedidas / total
- **Latência**: % de requests abaixo de um limiar (ex.: < 200ms)
- **Taxa de erro**: 1 − (erros / total)
- **Throughput / durabilidade** (storage)

## SLO — Service Level Objective

A **meta interna** sobre um SLI, num período.

```
SLO: 99,9% das requests devem completar com sucesso em 30 dias
```

- Deve ser **realista** (100% é impossível e caro).
- Guia decisões de engenharia (vale a pena lançar feature ou estabilizar?).

## SLA — Service Level Agreement

O **contrato** com o cliente, geralmente com **penalidades** (créditos, reembolso) se violado.

- O SLA é normalmente **menos rígido** que o SLO interno (margem de segurança).
- Ex.: SLO interno 99,9%, SLA externo 99,5% → o time tem folga antes de violar o contrato.

> ❗ Relação típica: **SLA ≤ SLO**. Você se compromete externamente com menos do que persegue internamente.

## Error Budget (orçamento de erro)

Conceito-chave de SRE derivado do SLO:

```
Error Budget = 100% − SLO
```

- SLO de 99,9% → error budget de **0,1%** de falha permitida.
- Em 30 dias, 0,1% ≈ **~43 minutos** de "downtime" permitido.

| Budget restante | Decisão |
|-----------------|---------|
| sobrando | pode arriscar mais (lançar features, experimentar) |
| esgotado | **congela** lançamentos, foca em estabilidade |

> 📝 **KCNA Exam:** error budget = 1 − SLO. É o que equilibra velocidade de entrega × confiabilidade.

## Tabela de "noves" (disponibilidade)

| SLO | Downtime/ano (aprox.) | Downtime/mês |
|-----|------------------------|--------------|
| 99% (two nines) | ~3,65 dias | ~7,2 h |
| 99,9% (three nines) | ~8,76 h | ~43 min |
| 99,99% (four nines) | ~52 min | ~4,3 min |
| 99,999% (five nines) | ~5 min | ~26 s |

Não precisa decorar os números exatos, mas saiba que **mais "noves" = exponencialmente menos downtime e mais caro**.

## Quem usa o quê

| Papel | Foca em |
|-------|---------|
| **SRE / DevOps** | SLIs e SLOs, error budget |
| **Comercial / jurídico** | SLA (contrato, penalidades) |
| **Produto** | trade-off feature × confiabilidade via budget |

## Pegadinhas comuns

- **"SLA é a métrica que você mede"** → ❌ isso é o **SLI**. SLA é o contrato.
- **"SLO é um contrato com o cliente"** → ❌ SLO é meta **interna**; o contrato é o SLA.
- **"Quanto mais alto o SLO, melhor sempre"** → ⚠️ cada "nove" extra custa muito; 100% é inviável.
- **"Error budget = SLO"** → ❌ é **1 − SLO**.

## Próximo

→ [03-prometheus-uso-arquitetura.md](03-prometheus-uso-arquitetura.md)
