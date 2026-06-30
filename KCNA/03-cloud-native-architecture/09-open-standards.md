# 9. Open Standards

## Resumo executivo

O ecossistema cloud native é construído sobre **padrões abertos** — interfaces e especificações neutras que permitem **trocar implementações sem reescrever tudo**. É o que evita o vendor lock-in e permite o "plug-and-play".

```
Kubernetes define a INTERFACE  →  vários fornecedores implementam  →  você escolhe/troca
```

> 📝 **KCNA Exam:** reconhecer as siglas e o que cada padrão abstrai é tema recorrente.

## As interfaces "C*I" do Kubernetes

| Padrão | Abstrai | Implementações |
|--------|---------|----------------|
| **CRI** — Container Runtime Interface | como o kubelet fala com o **runtime** | containerd, CRI-O |
| **CNI** — Container Network Interface | como Pods recebem **rede** | Calico, Cilium, Flannel, Weave |
| **CSI** — Container Storage Interface | como o cluster usa **storage** | EBS, Ceph, GCE PD, Portworx |

Mnemônico: **R**untime, **N**etwork, **S**torage.

## OCI — Open Container Initiative

Padrões de **container** em si (sob a Linux Foundation):

| Spec | Define |
|------|--------|
| **Image Spec** | formato da imagem (layers, manifest) |
| **Runtime Spec** | como executar o container (config, lifecycle) |
| **Distribution Spec** | protocolo de push/pull em registries |

É por causa da OCI que uma imagem feita com `docker build` roda em containerd, CRI-O, podman, etc.

## SMI — Service Mesh Interface

API padrão para **service meshes** (traffic policy, telemetry, traffic management), para você não ficar preso a um mesh específico. (Análogo a CRI/CNI/CSI, mas para mesh.)

## OpenTelemetry (OTel)

Padrão CNCF para **telemetria** — unifica **traces, métricas e logs** com APIs/SDKs/coletor vendor-neutral. Resultou da fusão de **OpenTracing + OpenCensus**.

> 📝 **KCNA Exam:** OpenTelemetry = padrão aberto de observabilidade (traces/métricas/logs). Veja Domínio 4.

## OpenMetrics

Padroniza o **formato de exposição de métricas** (evoluído do formato do Prometheus). Define como um endpoint `/metrics` deve ser estruturado.

## CloudEvents

Especificação para descrever **eventos** de forma padronizada (usada em serverless/event-driven, ex.: Knative Eventing).

## SPIFFE / SPIRE

Padrão de **identidade de workload** (Secure Production Identity Framework For Everyone). Dá identidade criptográfica (SVID) a serviços — base de zero trust e mTLS forte.

## Open Policy Agent (OPA) / Rego

Padrão para **policy as code** — avalia políticas (quem pode fazer o quê, quais recursos são permitidos) de forma desacoplada. Usado via Gatekeeper como admission controller.

## TUF / in-toto / Sigstore

Padrões de **supply chain security**:

- **TUF** (The Update Framework) — distribuição segura de updates.
- **in-toto** — integridade da cadeia de build.
- **Sigstore / Cosign** — assinatura e verificação de artefatos/imagens.

## Por que padrões abertos importam (mensagem central)

| Benefício | Exemplo |
|-----------|---------|
| **Portabilidade** | trocar containerd por CRI-O sem mudar suas imagens |
| **Sem lock-in** | trocar Calico por Cilium sem reescrever apps |
| **Interoperabilidade** | OTel funciona com Jaeger, Prometheus, etc. |
| **Inovação** | fornecedores competem na implementação, não na interface |

## Tabela-resumo (decorar as siglas)

| Sigla | Área |
|-------|------|
| OCI | imagem/runtime de container |
| CRI | runtime ↔ kubelet |
| CNI | rede de Pods |
| CSI | storage |
| SMI | service mesh |
| OTel | observabilidade (traces/métricas/logs) |
| OpenMetrics | formato de métricas |
| CloudEvents | eventos |
| SPIFFE/SPIRE | identidade de workload |
| OPA/Rego | policy as code |

## Pegadinhas comuns

- **"OCI = CRI"** → ❌ OCI é sobre imagem/runtime do container; CRI é a interface kubelet↔runtime.
- **"OpenTelemetry é um banco de métricas"** → ❌ é o padrão/coletor; o backend é Prometheus/Jaeger/etc.
- **"CNI cuida de storage"** → ❌ CNI = rede; storage é CSI.

## Fim do Domínio 3 — confira

- [x] HPA (réplicas) × VPA (recursos) × CA (nodes)
- [x] Serverless: scale-to-zero, event-driven, Knative (Serving/Eventing)
- [x] CNCF: Sandbox → Incubating → Graduated; TOC promove
- [x] KEPs e estágios Alpha → Beta → GA
- [x] SIGs organizam o desenvolvimento por área (≠ Working Groups)
- [x] Open standards: OCI, CRI, CNI, CSI, OTel, SMI, CloudEvents…

Próximo: [Domínio 4 — Cloud Native Observability](../04-cloud-native-observability/README.md).
