# Domínio 3 — Cloud Native Architecture (16% da prova)

Como aplicações cloud native são projetadas: elásticas, observáveis, baseadas em padrões abertos.

## 📑 Conteúdo

1. [Autoscaling — visão geral](01-autoscaling.md)
2. [Horizontal Pod Autoscaler (HPA)](02-horizontal-pod-autoscaler.md)
3. [Vertical Pod Autoscaler (VPA)](03-vertical-pod-autoscaler.md)
4. [Cluster Autoscaler (CA)](04-cluster-autoscaler.md)
5. [Serverless (Knative, FaaS, scale-to-zero)](05-serverless.md)
6. [CNCF, Landscape e maturidade de projetos](06-cncf-graduated-incubating.md)
7. [KEPs — Kubernetes Enhancement Proposals](07-keps-kubernetes-enhancement-proposals.md)
8. [SIGs — Special Interest Groups](08-sigs.md)
9. [Open Standards (OCI, CRI, CNI, CSI, OTel…)](09-open-standards.md)

## 🧪 Labs

- [`labs/lab-05-hpa.md`](labs/lab-05-hpa.md) — Metrics Server + HPA com geração de carga e scale down

## 🎯 Desafios

[`desafios.md`](desafios.md) — 12 questões estilo prova + tarefas livres.

## 📝 O que cai mais

- **HPA vs VPA vs Cluster Autoscaler** — não confundir nunca:
  - **HPA** = +/- réplicas (Pods)
  - **VPA** = +/- recursos (CPU/Mem) por Pod
  - **CA**  = +/- nodes
- **HPA precisa de Metrics Server** (ou adapter de métricas custom)
- **Knative tem 2 produtos**: *Serving* (HTTP request-driven) e *Eventing* (event-driven)
- **CNCF maturity levels**: Sandbox → Incubating → **Graduated**
- **KEP** = Kubernetes Enhancement Proposal; passa por estágios (provisional, implementable, implemented, deferred, rejected, withdrawn)
- **Open standards** definidos pela CNCF/OCI são o que permite portabilidade entre fornecedores
- Saber **exemplos de projetos graduated**: Kubernetes, Prometheus, Envoy, etcd, CoreDNS, Helm, Harbor, Rook, Fluentd, OpenTelemetry, Argo, Cilium, Jaeger, KubeEdge, etc.

## 🎯 Aprofundar

Conteúdo cobre o currículo da KodeKloud + extras de prova (KEDA, Karpenter, CloudEvents, SPIFFE). Peça no chat se quiser detalhar algum.
