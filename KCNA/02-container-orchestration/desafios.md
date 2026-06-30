# Desafios — Domínio 2

Responda sem consultar. Gabarito no final.

## A. Perguntas estilo prova

**1.** Ordem correta dos estágios no api-server para uma requisição:

- a) Authorization → Authentication → Admission
- b) Authentication → Authorization → Admission Control
- c) Admission → Authentication → Authorization
- d) Authentication → Admission → Authorization

---

**2.** Você precisa dar permissão de leitura de **Nodes** a um usuário. Qual recurso?

- a) Role + RoleBinding
- b) ClusterRole + ClusterRoleBinding
- c) ServiceAccount
- d) NetworkPolicy

---

**3.** Em um cluster recém-criado **sem nenhuma** NetworkPolicy, a comunicação entre dois Pods quaisquer é:

- a) Bloqueada por padrão
- b) Permitida por padrão
- c) Só permitida no mesmo namespace
- d) Só permitida se ambos tiverem a mesma SA

---

**4.** Qual tipo de Service expõe a aplicação em uma porta de **todos os nodes** na faixa 30000–32767?

- a) ClusterIP
- b) NodePort
- c) LoadBalancer
- d) ExternalName

---

**5.** O nome DNS `payments.checkout.svc.cluster.local` indica um Service:

- a) chamado `checkout` no namespace `payments`
- b) chamado `payments` no namespace `checkout`
- c) Pod `payments` no node `checkout`
- d) headless sem namespace

---

**6.** Qual CNI é conhecido por usar **eBPF**?

- a) Flannel
- b) Calico (modo IPIP)
- c) Cilium
- d) Weave

---

**7.** No Istio, o **Envoy** atua como:

- a) control plane
- b) data plane (sidecar proxy)
- c) servidor DNS
- d) CSI driver

---

**8.** Um PVC pede `ReadWriteOnce`. Isso significa que o volume pode ser montado para escrita por:

- a) um único Pod no cluster
- b) um único **node** por vez
- c) vários nodes simultaneamente
- d) somente leitura

---

**9.** O recurso responsável por **provisionamento dinâmico** de PersistentVolumes é:

- a) PersistentVolumeClaim
- b) StorageClass
- c) CSI Node Plugin
- d) Volume

---

**10.** Qual recurso é **cluster-scoped**?

- a) PersistentVolumeClaim
- b) Role
- c) PersistentVolume
- d) NetworkPolicy

---

**11.** Você criou um recurso `Ingress` mas nada acontece — tráfego não roteia. Causa mais provável?

- a) Falta um Service do tipo ClusterIP
- b) Não há **Ingress Controller** instalado
- c) O Pod está sem readinessProbe
- d) Falta uma StorageClass

---

**12.** Para puxar imagem de um registry privado, o Pod referencia:

- a) `imagePullSecrets` apontando para um Secret `docker-registry`
- b) um ConfigMap com a senha
- c) uma Role com verbo `pull`
- d) um PVC montado em `/root/.docker`

---

## B. Tarefas livres

**T1.** Crie uma SA `deployer` que pode criar e listar Deployments (grupo `apps`) só no namespace `staging`. Prove com `kubectl auth can-i ... --as=...`.

**T2.** Escreva (e aplique, se tiver CNI compatível) uma NetworkPolicy "default-deny" para o namespace `prod` e depois uma que libere só `app=web → app=db` na porta 5432.

**T3.** Crie um PVC de 1Gi com a StorageClass default do seu cluster (`kubectl get storageclass`), monte em um Pod, escreva um arquivo, delete o Pod, recrie e prove que o dado persistiu.

**T4.** Suba 2 Deployments (`v1` e `v2`) e um Service. Sem Ingress, faça o Service apontar para ambos usando um label comum, e depois separe via selector.

**T5.** Explique, em 2 frases, a diferença entre o **Ingress** de uma NetworkPolicy e o **recurso Ingress**.

## C. Cite de cabeça

- 3 modos de autorização do K8s:
- Diferença Role × ClusterRole em uma frase:
- 4 tipos de Service:
- Padrão DNS de um Service:
- 3 access modes de PV (siglas):
- As 3 interfaces padrão (runtime, rede, storage):
- Data plane vs control plane no Istio:

---

## ✅ Gabarito A

| # | Resp. | Porquê |
|---|-------|--------|
| 1 | **b** | AuthN → AuthZ → Admission |
| 2 | **b** | Node é cluster-scoped → exige ClusterRole |
| 3 | **b** | rede flat: tudo liberado sem policy |
| 4 | **b** | NodePort, faixa 30000–32767 |
| 5 | **b** | padrão `<svc>.<ns>.svc.cluster.local` → svc=payments, ns=checkout |
| 6 | **c** | Cilium = eBPF |
| 7 | **b** | Envoy = data plane; istiod = control plane |
| 8 | **b** | RWO é por **node** (RWOP seria por Pod) |
| 9 | **b** | StorageClass = provisionamento dinâmico |
| 10| **c** | PV é cluster-scoped; PVC/Role/NetworkPolicy são namespaced |
| 11| **b** | Ingress sem controller é inerte |
| 12| **a** | Secret `docker-registry` via `imagePullSecrets` |
