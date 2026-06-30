# Glossário — KCNA

Lista alfabética rápida. Não substitui o estudo profundo, mas vale para revisão na semana da prova.

| Termo | Definição em uma linha |
|-------|------------------------|
| **API Group** | conjunto de recursos da API K8s (`apps`, `batch`, `networking.k8s.io`, etc.) |
| **API Server (kube-apiserver)** | porta de entrada de toda mudança de estado; única coisa que escreve no etcd |
| **ArgoCD** | controller GitOps pull-based, com UI rica |
| **Authentication (AuthN)** | "quem é você?" — certificados, tokens, OIDC |
| **Authorization (AuthZ)** | "o que você pode fazer?" — RBAC, ABAC, Node, Webhook |
| **CCM (Cloud Controller Manager)** | integra K8s com APIs de nuvem (LB, rotas, nodes) |
| **CIDR** | bloco de IPs (ex.: `10.244.0.0/16`) |
| **CNCF** | Cloud Native Computing Foundation, mantém Kubernetes & cia |
| **CNI** | Container Network Interface — plugin que dá IP/rede aos Pods |
| **ConfigMap** | dados de configuração não sensíveis em key-value |
| **CoreDNS** | servidor DNS interno do cluster |
| **CRD** | Custom Resource Definition — estende a API K8s |
| **CRI** | Container Runtime Interface — kubelet ↔ runtime via gRPC |
| **CRI-O** | runtime CRI minimalista, default no OpenShift |
| **CSI** | Container Storage Interface — plugin de storage |
| **DaemonSet** | 1 Pod por node (agentes) |
| **Deployment** | gerencia ReplicaSets, faz rolling update |
| **Endpoint / EndpointSlice** | lista de IPs:portas que um Service aponta |
| **Envoy** | proxy L4/L7; data plane do Istio |
| **etcd** | banco distribuído chave-valor que guarda o estado do cluster |
| **Eviction** | despejar Pod (por pressão de recurso, taint NoExecute, etc.) |
| **FaaS** | Function as a Service (Knative, OpenFaaS) |
| **FinOps** | disciplina de gestão financeira da nuvem |
| **Flux** | controller GitOps pull-based, kubernetes-native via CRDs |
| **GitOps** | git é fonte da verdade; agente reconcilia |
| **Helm** | gerenciador de pacotes para K8s (charts) |
| **HPA** | Horizontal Pod Autoscaler — escala réplicas |
| **Ingress** | regras L7 para expor Services HTTP/S |
| **Istio** | service mesh com data plane Envoy e control plane (istiod) |
| **Job** | roda Pods até completar com sucesso |
| **kubeadm** | ferramenta para bootstrap de clusters K8s |
| **kubectl** | CLI cliente do api-server |
| **kubelet** | agente em cada node; fala com runtime via CRI |
| **kube-proxy** | programa iptables/IPVS para implementar Services |
| **kube-scheduler** | decide em qual node cada Pod novo vai rodar |
| **KEP** | Kubernetes Enhancement Proposal — RFC para mudanças no K8s |
| **Knative** | runtime serverless sobre K8s (Serving + Eventing) |
| **kustomize** | composição declarativa via base + overlays |
| **Label / Selector** | metadados key=value e filtros |
| **LimitRange** | defaults e min/max **por objeto** no namespace |
| **NetworkPolicy** | regras de ingress/egress por Pod |
| **Node** | máquina (VM/física) que roda Pods |
| **Node Affinity** | atrai Pod para nodes com labels |
| **Namespace** | agrupamento lógico de recursos |
| **OCI** | Open Container Initiative — padrões de imagem e runtime |
| **OpenTelemetry (OTel)** | padrão CNCF para logs/métricas/traces |
| **PV** | PersistentVolume — recurso de storage cluster-scoped |
| **PVC** | PersistentVolumeClaim — pedido de storage feito pelo usuário |
| **Pod** | menor unidade computacional (1+ containers compartilhando rede/volumes) |
| **Probe (Liveness/Readiness/Startup)** | health checks executados pelo kubelet |
| **Prometheus** | banco time-series; modelo pull |
| **QoS (Guaranteed/Burstable/BestEffort)** | classe de qualidade derivada de requests/limits |
| **RBAC** | controle de acesso baseado em roles |
| **ReplicaSet** | mantém N réplicas; controlado por Deployment |
| **ResourceQuota** | limite total de recursos no namespace |
| **runc** | low-level runtime de referência da OCI |
| **Secret** | dados sensíveis (base64); separado de ConfigMap por convenção e RBAC |
| **Service** | abstração estável de rede para um conjunto de Pods |
| **Service Mesh** | rede de proxies entre serviços (Istio, Linkerd) |
| **ServiceAccount** | identidade de Pods para chamar a API |
| **Sidecar** | container auxiliar no mesmo Pod do app principal |
| **SIG** | Special Interest Group da comunidade K8s |
| **SLA / SLO / SLI** | acordo / objetivo / indicador de qualidade de serviço |
| **StatefulSet** | workload com identidade estável e PVC por réplica |
| **StorageClass** | template para provisionamento dinâmico de PV |
| **Taint** | repele Pods do node, salvo Pods com toleration |
| **Toleration** | "eu aguento esse taint" no Pod |
| **VPA** | Vertical Pod Autoscaler — ajusta requests/limits |
| **Volume** | abstração de armazenamento dentro do Pod |
| **YAML** | formato declarativo dos manifests |
