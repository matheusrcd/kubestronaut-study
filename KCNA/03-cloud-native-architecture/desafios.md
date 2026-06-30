# Desafios — Domínio 3

Responda sem consultar. Gabarito no final.

## A. Perguntas estilo prova

**1.** O Horizontal Pod Autoscaler ajusta:

- a) CPU/memória de cada Pod
- b) o número de réplicas do workload
- c) o número de nodes
- d) o tamanho do disco

---

**2.** O Cluster Autoscaler dispara um **scale up** quando:

- a) a CPU média dos nodes passa de 80%
- b) há Pods em estado **Pending** que não cabem em nenhum node
- c) o HPA atinge maxReplicas
- d) um node fica ocioso

---

**3.** Qual autoscaler normalmente **recria o Pod** para aplicar mudanças?

- a) HPA
- b) VPA
- c) Cluster Autoscaler
- d) KEDA

---

**4.** A marca registrada do serverless que reduz custo a zero quando não há tráfego é:

- a) cold start
- b) scale-to-zero
- c) horizontal scaling
- d) bin packing

---

**5.** Qual projeto traz capacidades **serverless** ao Kubernetes, com Serving e Eventing?

- a) Helm
- b) Knative
- c) Istio
- d) Argo

---

**6.** Os níveis de maturidade de projetos CNCF, do mais novo ao mais maduro, são:

- a) Incubating → Sandbox → Graduated
- b) Sandbox → Graduated → Incubating
- c) Sandbox → Incubating → Graduated
- d) Alpha → Beta → GA

---

**7.** Quem decide tecnicamente a promoção de um projeto na CNCF?

- a) Governing Board
- b) TOC (Technical Oversight Committee)
- c) Steering Committee do Kubernetes
- d) Linux Foundation Board

---

**8.** A ordem de maturidade de uma **feature** do Kubernetes é:

- a) Beta → Alpha → GA
- b) Alpha → Beta → GA (Stable)
- c) Sandbox → Incubating → Graduated
- d) Draft → Final

---

**9.** O grupo da comunidade Kubernetes responsável por uma **área específica** (ex.: rede) de forma permanente é:

- a) Working Group
- b) SIG (Special Interest Group)
- c) TAG
- d) Committee

---

**10.** A interface aberta que abstrai **storage** no Kubernetes é:

- a) CRI
- b) CNI
- c) CSI
- d) OCI

---

**11.** Qual padrão aberto unifica **traces, métricas e logs** de forma vendor-neutral?

- a) OpenMetrics
- b) OpenTelemetry
- c) CloudEvents
- d) SPIFFE

---

**12.** Você usa HPA e VPA **na mesma métrica de CPU**. O resultado provável:

- a) funcionam perfeitamente juntos
- b) conflitam (um quer mais Pods, outro Pods maiores)
- c) o VPA desativa o HPA automaticamente
- d) o cluster recusa criar ambos

---

## B. Tarefas livres

**T1.** Instale o Metrics Server, crie um Deployment com `requests.cpu`, configure um HPA `min=1 max=8 cpu=50%` e gere carga até escalar. (Veja `labs/lab-05-hpa.md`.)

**T2.** Explique, em uma cadeia de eventos, como HPA, Pods Pending e Cluster Autoscaler interagem sob aumento de tráfego.

**T3.** Liste 8 projetos CNCF **graduated** de cabeça e diga a categoria de cada um.

**T4.** Qual SIG você procuraria para discutir uma mudança em: (a) Ingress, (b) PVC/CSI, (c) kube-scheduler, (d) RBAC?

**T5.** Descreva em 3 frases o que é um KEP e por que ele existe.

## C. Cite de cabeça

- HPA × VPA × CA (o que cada um ajusta):
- 2 componentes do Knative:
- 3 níveis de maturidade CNCF:
- 3 estágios de feature do K8s:
- As 3 interfaces "C*I" (runtime/rede/storage):
- Diferença SIG × Working Group:

---

## ✅ Gabarito A

| # | Resp. | Porquê |
|---|-------|--------|
| 1 | **b** | HPA = réplicas |
| 2 | **b** | scale up = Pods Pending sem espaço |
| 3 | **b** | VPA recria o Pod para mudar requests/limits |
| 4 | **b** | scale-to-zero |
| 5 | **b** | Knative (Serving + Eventing) |
| 6 | **c** | Sandbox → Incubating → Graduated |
| 7 | **b** | TOC promove projetos na CNCF |
| 8 | **b** | Alpha → Beta → GA |
| 9 | **b** | SIG é permanente e dono de área |
| 10| **c** | CSI = storage |
| 11| **b** | OpenTelemetry |
| 12| **b** | HPA e VPA brigam na mesma métrica de CPU/mem |
