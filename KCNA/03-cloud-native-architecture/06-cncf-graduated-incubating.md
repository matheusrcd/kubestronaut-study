# 6. CNCF, Landscape e maturidade de projetos

## Resumo executivo

A **CNCF (Cloud Native Computing Foundation)** é uma fundação sob a **Linux Foundation** que hospeda projetos cloud native (Kubernetes incluso) de forma **neutra de fornecedor**. Ela classifica projetos por **maturidade**.

```
Sandbox  ──►  Incubating  ──►  Graduated
 (cedo)        (em adoção)      (maduro/comprovado)
```

> 📝 **KCNA Exam:** os 3 níveis de maturidade e exemplos de projetos **graduated** caem com frequência.

## Definição cloud native (CNCF)

> Tecnologias cloud native permitem construir e rodar aplicações **escaláveis** em ambientes **dinâmicos** (nuvens públicas/privadas/híbridas). **Containers, service meshes, microservices, infraestrutura imutável e APIs declarativas** exemplificam essa abordagem. Permitem sistemas **resilientes, gerenciáveis e observáveis**, com automação que reduz toil.

Palavras-chave de prova: **escalável, resiliente, observável, gerenciável, declarativo, automação**.

## Os 3 níveis de maturidade

| Nível | Significado | Critério (resumo) |
|-------|-------------|-------------------|
| **Sandbox** | experimental, início de jornada | aceito pela TOC; potencial promissor |
| **Incubating** | adoção em produção crescente | usuários em produção, contribuidores diversos, governança documentada |
| **Graduated** | maduro, comprovado | adoção ampla, **CII Best Practices badge**, segurança auditada, mantenedores de várias empresas |

A promoção é decidida pela **TOC (Technical Oversight Committee)**.

## Exemplos de projetos GRADUATED (bom memorizar alguns)

- **Kubernetes** (orquestração)
- **Prometheus** (monitoramento/métricas)
- **Envoy** (proxy)
- **etcd** (key-value store)
- **CoreDNS** (DNS)
- **containerd** (runtime)
- **Helm** (package manager)
- **Harbor** (registry)
- **Rook** (storage)
- **Fluentd** (logging)
- **Jaeger** (tracing)
- **Linkerd** (service mesh)
- **Open Policy Agent / OPA** (policy)
- **TUF / Notary** (segurança de supply chain)
- **Argo** (GitOps/workflows)
- **Cilium** (rede eBPF)
- **CloudEvents** (eventos)
- **gRPC** (RPC)
- **TiKV**, **Vitess**, **CRI-O*** (*incubating, confira)

> 💡 Não precisa decorar a lista inteira, mas saiba que **Kubernetes, Prometheus, Envoy, etcd, containerd, CoreDNS, Helm** são graduated.

## CNCF Landscape

O **CNCF Landscape** (landscape.cncf.io) é um "mapa" de todos os projetos e produtos cloud native, organizados por categoria (orquestração, observabilidade, runtime, storage, etc.).

- Inclui projetos CNCF **e** produtos de terceiros (membros).
- Útil para entender o ecossistema e escolher ferramentas.

## Estrutura de governança da CNCF

| Órgão | Papel |
|-------|-------|
| **Governing Board** | decisões de negócio/orçamento |
| **TOC (Technical Oversight Committee)** | decisões técnicas, aceitar/promover projetos |
| **TAGs (Technical Advisory Groups)** | grupos por domínio (segurança, rede, observability, storage…) que assessoram a TOC |
| **End User Community** | empresas que usam (não vendem) cloud native; dão feedback |

> 📝 **KCNA Exam:** **TOC** decide tecnicamente e promove projetos; **TAGs** assessoram a TOC.

## CNCF e a comunidade

- Mantém certificações (KCNA, KCSA, CKA, CKAD, CKS) via Linux Foundation.
- Organiza a **KubeCon + CloudNativeCon**.
- Programas: **CNCF Ambassadors**, **Kubestronaut**, mentorias (LFX).

## Pegadinhas comuns

- **"Sandbox é o nível mais maduro"** → ❌ é o mais inicial. Graduated é o topo.
- **"O Governing Board aprova projetos tecnicamente"** → ❌ isso é a **TOC**.
- **"Landscape só tem projetos da CNCF"** → ⚠️ inclui também produtos de membros/terceiros.
- **"Kubernetes é incubating"** → ❌ é graduated (foi o primeiro projeto da CNCF).

## Próximo

→ [07-keps-kubernetes-enhancement-proposals.md](07-keps-kubernetes-enhancement-proposals.md)
