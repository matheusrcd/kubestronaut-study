# Domínio 2 — Container Orchestration (22% da prova)

Cobre tudo que está "ao redor" dos workloads: rede, segurança, storage, service mesh. É o segundo mais pesado.

## 📑 Conteúdo

1. [Primitivas de Segurança, AuthN, TLS, KubeConfig, API Groups](01-security-primitivas.md)
2. [Authorization, RBAC, ClusterRoles, Service Accounts](02-rbac-service-accounts.md)
3. [Image Security, Security Contexts, Network Policies](03-security-contexts-network-policies.md)
4. [Networking: Cluster, Pod, CNI, DNS](04-networking-cluster-pod.md)
5. [Services](05-services.md)
6. [Ingress](06-ingress.md)
7. [Service Mesh (sidecars, Envoy, Istio)](07-service-mesh.md)
8. [Storage no Docker](08-storage-docker.md)
9. [Storage no Kubernetes (Volume, PV, PVC, StorageClass, CSI)](09-storage-k8s.md)

## 🧪 Labs

- [`labs/lab-03-services-dns.md`](labs/lab-03-services-dns.md) — ClusterIP/NodePort/Headless, DNS interno e readiness→endpoints
- [`labs/lab-04-rbac-networkpolicy.md`](labs/lab-04-rbac-networkpolicy.md) — RBAC com ServiceAccount + NetworkPolicy front/back

## 🎯 Desafios

[`desafios.md`](desafios.md) — 12 questões estilo prova + tarefas livres.

## 📝 O que cai mais

- **Tipos de Service** + quando usar cada um
- Diferença **Service vs Ingress**
- **CNI**: o que é, exemplos (Calico, Cilium, Flannel)
- **CoreDNS**: padrão de nome DNS, como resolver Service em outro namespace
- **NetworkPolicy** é **deny-by-default a partir do momento que um Pod é selecionado** por alguma policy
- **RBAC**: Role × ClusterRole, RoleBinding × ClusterRoleBinding
- **CSI** + ciclo de vida do PV: `Available → Bound → Released → Retained/Deleted`
- **AccessModes**: RWO, ROX, RWX, RWOP
- **Service Mesh**: o que é um sidecar, o que Envoy faz, o que Istio adiciona em cima

## 🎯 Aprofundar

Os arquivos cobrem o currículo da KodeKloud + extras de prova. Se quiser aprofundar algum ponto (ex.: detalhes de mTLS no Istio, EndpointSlices, Gateway API), peça no chat.
