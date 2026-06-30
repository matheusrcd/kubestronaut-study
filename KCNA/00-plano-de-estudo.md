# Plano de Estudo — KCNA

## Cronograma sugerido (3 semanas, ~1h/dia)

Adapte ao seu ritmo. O que importa é **fechar cada domínio com lab + desafio antes de seguir**.

### Semana 1 — Fundamentos pesados (Domínios 1 + 2)

| Dia | Foco | Entregável |
|-----|------|------------|
| 1   | Containers + Arquitetura K8s             | Notas 01-02 lidas; rascunho mental do control plane |
| 2   | CRI + Pods/ReplicaSets/Deployments       | Notas 03-04; `lab-01-primeiro-pod` |
| 3   | Scheduling (taints, tolerations, affinity) | Nota 05; `lab-02-deployment-rolling-update` |
| 4   | Namespaces + imperativo vs declarativo   | Notas 06-07; `desafios.md` Domínio 1 |
| 5   | Networking: cluster, pod, CNI, DNS, Ingress | Notas correspondentes do Domínio 2 |
| 6   | Services + Service Mesh (Istio, Envoy)   | Lab service + sidecar |
| 7   | Storage: volumes, PV, PVC, StorageClass, CSI | `desafios.md` Domínio 2 |

### Semana 2 — Operação e produto (Domínios 3 + 4 + 5)

| Dia | Foco | Entregável |
|-----|------|------------|
| 8   | Autoscaling (HPA, VPA, Cluster Autoscaler) | Notas do Domínio 3 |
| 9   | Serverless + KEPs + SIGs + Open Standards | Fechar Domínio 3 |
| 10  | Observability: pilares, SLO/SLA/SLI       | Notas Domínio 4 |
| 11  | Prometheus + OpenTelemetry + FinOps       | Lab Prometheus |
| 12  | Application Delivery + GitOps             | Notas Domínio 5 |
| 13  | CI/CD + ArgoCD/Flux + push vs pull        | Lab GitOps |
| 14  | **Revisão geral** — reler cheatsheets     | Mapa de fraquezas |

### Semana 3 — Reta final

| Dia | Foco |
|-----|------|
| 15  | Mock Exam 1 — corrigir e estudar erros |
| 16  | Mock Exam 2 — idem |
| 17  | Mock Exam 3 — idem |
| 18  | Refazer questões erradas; revisar glossário |
| 19  | Killer Shell / mocks extras |
| 20  | Descanso ativo (releitura leve) |
| 21  | **Prova** ✅ |

## Como mapeei o curso KodeKloud → domínios CNCF

| Módulo KodeKloud | Vai para… |
|------------------|-----------|
| Kubernetes Fundamentals       | Domínio 1 |
| Kubernetes Resources          | Domínio 1 |
| Scheduling                    | Domínio 1 |
| Container Orchestration — Security | Domínio 2 (com revisão para KCSA depois) |
| Container Orchestration — Networking | Domínio 2 |
| Container Orchestration — Service Mesh | Domínio 2 |
| Container Orchestration — Storage | Domínio 2 |
| Cloud Native Architecture     | Domínio 3 |
| Cloud Native Observability    | Domínio 4 |
| Cloud Native Application Delivery | Domínio 5 |
| Mock Exams                    | `simulados/` |

## Checklist de prontidão para a prova

Antes de agendar:

- [ ] Consigo desenhar o **control plane** de memória (api-server, etcd, scheduler, controller-manager, cloud-controller-manager)
- [ ] Sei a diferença entre **kubelet**, **kube-proxy** e **container runtime**
- [ ] Explico **Pod → ReplicaSet → Deployment** e quando uso cada um
- [ ] Sei diferenciar **ClusterIP, NodePort, LoadBalancer, ExternalName, Headless**
- [ ] Conheço a tripla **Volume / PV / PVC** e o papel da **StorageClass**
- [ ] Sei o que é **CRI, CNI, CSI** e dou exemplos de implementação
- [ ] Entendo **HPA vs VPA vs Cluster Autoscaler**
- [ ] Diferencio **SLI, SLO, SLA**
- [ ] Conheço os 3 pilares da observabilidade (**logs, métricas, traces**)
- [ ] Sei os 4 princípios do **GitOps**
- [ ] Diferencio **push vs pull-based deployment**
- [ ] Conheço papéis do **CNCF Landscape** (graduated / incubating / sandbox)
- [ ] Sei o que são **KEPs** e como funcionam os **SIGs**

Quando 100% disso estiver checado, agendar a prova.

## Dicas de prova (do que se sabe dos relatos)

- Perguntas são **conceituais**, não exigem comandos exatos
- Espere muita pergunta sobre **distinguir recursos parecidos** (ex.: DaemonSet vs Deployment, taint vs node affinity)
- Há perguntas sobre **CNCF** em si — projetos graduated/incubating, papel dos SIGs, processo dos KEPs
- Português? **Não.** A prova é apenas em inglês — leia a documentação oficial em inglês
- Marque para revisar e **não trave** em pergunta difícil — tem só 90 minutos para 60 questões (~1m30 cada)
