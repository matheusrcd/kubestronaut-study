# 7. KEPs — Kubernetes Enhancement Proposals

## Resumo executivo

Toda mudança significativa no Kubernetes (feature nova, mudança de API, deprecação) passa por um **KEP** — um documento estruturado, versionado em git, que descreve **motivação, design, riscos e plano**.

```
Ideia ──► KEP (proposta) ──► revisão do(s) SIG(s) ──► aprovação ──► implementação em estágios (Alpha→Beta→GA)
```

> 📝 **KCNA Exam:** KEP = processo formal de propor mudanças no K8s. Features evoluem por estágios **Alpha → Beta → GA (Stable)**.

## Por que existem

- Padronizar como features grandes são propostas e discutidas.
- Garantir rastreabilidade ("por que essa decisão foi tomada?").
- Coordenar entre múltiplos SIGs.
- Evitar mudanças ad-hoc sem consenso.

Os KEPs vivem no repositório `kubernetes/enhancements` no GitHub.

## Estrutura de um KEP

Um KEP inclui campos como:

| Seção | Conteúdo |
|-------|----------|
| **Summary / Motivation** | o problema e por que resolver |
| **Goals / Non-Goals** | escopo explícito |
| **Proposal / Design Details** | como será implementado |
| **Risks and Mitigations** | o que pode dar errado |
| **Test Plan** | como validar |
| **Graduation Criteria** | o que é preciso para Alpha→Beta→GA |
| **Status** | provisional, implementable, implemented, deferred, rejected, withdrawn, replaced |

## Estágios de maturidade de uma feature

| Estágio | Significado | Habilitado por padrão? |
|---------|-------------|------------------------|
| **Alpha** | experimental, pode mudar/quebrar, sem garantias | ❌ (atrás de feature gate, off) |
| **Beta** | mais testado, API mais estável (mas pode mudar) | ⚠️ historicamente on; hoje **off por padrão** para novas features |
| **GA / Stable** | pronto para produção, com compatibilidade garantida | ✅ |

> 📝 **KCNA Exam:** ordem **Alpha → Beta → GA**. Alpha vem desabilitado por trás de **feature gate**.

## Feature Gates

Flags booleanas que ligam/desligam features em desenvolvimento:

```
--feature-gates=MyFeature=true
```

- Cada feature Alpha/Beta tem um feature gate.
- Permite testar features novas sem afetar quem não quer.

## Release e versionamento do Kubernetes

- Kubernetes lança ~**3 versões minor por ano** (ex.: 1.30, 1.31, 1.32).
- Versão = `major.minor.patch` (ex.: `1.30.2`).
- Cada minor tem suporte por ~1 ano + período de patch.
- Deprecações seguem uma **política formal** (APIs estáveis têm garantia de prazo antes de remover).

> 💡 A remoção do dockershim (v1.24) é um exemplo de deprecação anunciada e executada via processo (KEP).

## SIGs e KEPs

Cada KEP é "dono" por um ou mais **SIGs** (Special Interest Groups) — veja [08-sigs.md](08-sigs.md). O SIG relevante revisa e aprova.

## Pegadinhas comuns

- **"Feature Beta é sempre habilitada por padrão"** → ⚠️ não mais para features novas (mudança de política recente).
- **"Alpha é estável"** → ❌ Alpha pode quebrar e vem desabilitado.
- **"KEP é só para código"** → ❌ é para qualquer mudança significativa (API, processo, deprecação).
- **"GA pode ser removido a qualquer momento"** → ❌ APIs estáveis seguem política de deprecação com prazos.

## Próximo

→ [08-sigs.md](08-sigs.md)
