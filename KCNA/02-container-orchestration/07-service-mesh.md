# 7. Service Mesh (Sidecars, Envoy, Istio)

## Resumo executivo

Conforme apps viram **microserviços**, surge a dor: como fazer **mTLS, retry, timeout, observabilidade e roteamento** entre dezenas de serviços sem reescrever cada app?

**Service mesh** resolve isso movendo essa lógica de rede para **proxies sidecar** que ficam ao lado de cada serviço. A app fala "normal"; o proxy cuida do resto.

```
            ┌─────────────── Pod A ───────────────┐
            │  [app A]  ←→  [sidecar proxy Envoy]  │
            └──────────────────────┬──────────────┘
                                   │ mTLS, retry, métricas
            ┌──────────────────────┴──────────────┐
            │  [sidecar proxy Envoy]  ←→  [app B]  │
            └─────────────── Pod B ────────────────┘
```

> 📝 **KCNA Exam:** entenda **data plane (proxies/Envoy)** vs **control plane (istiod)**. Cai como conceito.

## Caminho até o service mesh

### Monólito vs Microserviços

| | Monólito | Microserviços |
|--|----------|---------------|
| Deploy | uma unidade grande | muitos serviços pequenos |
| Escala | tudo junto | por serviço |
| Falha | afeta tudo | isolada (idealmente) |
| Rede interna | chamadas em memória | **chamadas de rede** (muitas!) |
| Complexidade operacional | menor | **maior** (rede, observabilidade, segurança) |

A explosão de chamadas de rede entre microserviços é o que cria a necessidade do mesh.

### Sidecar pattern

Um container auxiliar **no mesmo Pod** do app que adiciona uma capacidade sem alterar o app. No mesh, o sidecar é um **proxy** que intercepta todo o tráfego de entrada/saída do Pod.

### Envoy

- Proxy L4/L7 de alto desempenho (projeto **graduated** da CNCF).
- É o **data plane** mais usado em meshes (Istio, Contour, etc.).
- Faz: load balancing, mTLS, retry, circuit breaking, coleta de métricas/traces.

## O que um service mesh entrega

| Capacidade | Exemplo |
|------------|---------|
| **mTLS automático** | criptografia + identidade entre serviços sem mudar código |
| **Traffic management** | canary, blue/green, traffic splitting por % |
| **Resiliência** | retries, timeouts, circuit breaking |
| **Observabilidade** | métricas, traces e logs uniformes de todo o tráfego |
| **Policy/segurança** | autorização serviço-a-serviço |

## Arquitetura: Data Plane vs Control Plane

| Plane | Quem | Função |
|-------|------|--------|
| **Data plane** | os proxies sidecar (Envoy) | movem o tráfego real, aplicam regras |
| **Control plane** | ex.: **istiod** no Istio | configura os proxies, distribui certificados, descobre serviços |

## Istio

O service mesh mais conhecido. Componentes:

- **istiod** — control plane (config, descoberta, CA para mTLS).
- **Envoy sidecars** — data plane, injetados nos Pods.
- **Istio Gateway** — entrada/saída de tráfego do mesh (ingress/egress gateway).

### Injeção do sidecar

```bash
# habilita injeção automática no namespace
kubectl label namespace default istio-injection=enabled
```

Depois disso, todo Pod novo no namespace ganha um sidecar Envoy automaticamente.

### Recursos principais do Istio (CRDs)

| CRD | Função |
|-----|--------|
| `VirtualService` | regras de roteamento (canary, split, match por header) |
| `DestinationRule` | políticas pós-roteamento (subsets, load balancing, TLS) |
| `Gateway` | entrada/saída do mesh |
| `PeerAuthentication` | mTLS entre serviços |
| `AuthorizationPolicy` | quem pode chamar quem |

## Sidecar-less / ambient mesh (tendência)

Modelos mais novos (ex.: **Istio Ambient Mesh**, **Cilium service mesh com eBPF**) removem o sidecar por Pod, usando proxies por node / eBPF — menos overhead. Bom saber que existe.

## Alternativas a Istio

| Mesh | Notas |
|------|-------|
| **Linkerd** | leve, simples, foco em performance (projeto graduated CNCF) |
| **Consul Connect** | da HashiCorp |
| **Cilium Service Mesh** | usa eBPF, pode dispensar sidecars |
| **Kuma** | da Kong |

> 📝 **KCNA Exam:** Istio e Linkerd são os nomes mais cobrados. Envoy = proxy/data plane.

## SMI — Service Mesh Interface

Tentativa de padronizar uma API comum entre meshes (como CRI/CNI/CSI fizeram para runtime/rede/storage). Bom citar como "open standard" de mesh.

## Pegadinhas comuns

- **"Service mesh está no control plane do K8s"** → ❌ é uma camada adicional, com seu próprio control/data plane.
- **"Envoy é o control plane do Istio"** → ❌ Envoy é o **data plane**; **istiod** é o control plane.
- **"O app precisa de código novo para ter mTLS no mesh"** → ❌ o sidecar faz transparente.
- **"Sidecar é obrigatório em todo mesh"** → ⚠️ modelos ambient/eBPF dispensam.

## Próximo

→ [08-storage-docker.md](08-storage-docker.md)
