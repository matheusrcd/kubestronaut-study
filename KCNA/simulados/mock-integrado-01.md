# Mock Integrado 01 — todos os domínios

Simulado curto (30 questões) cobrindo os 5 domínios, na proporção da prova real. Cronometre **45 min**. Gabarito no final.

> Distribuição: ~14 de Fundamentals, ~7 de Orchestration, ~5 de Architecture, ~2 de Observability, ~2 de Delivery.

## Questões

**1.** Qual componente é o único que se comunica diretamente com o etcd?
a) scheduler  b) kubelet  c) kube-apiserver  d) controller-manager

**2.** A menor unidade computacional no Kubernetes é:
a) Container  b) Pod  c) Node  d) Deployment

**3.** Um Deployment gerencia Pods através de:
a) DaemonSets  b) ReplicaSets  c) StatefulSets  d) Jobs

**4.** Qual interface o kubelet usa para falar com o container runtime?
a) OCI  b) CNI  c) CRI  d) CSI

**5.** Um Pod com `requests=limits` para todos os containers tem QoS:
a) BestEffort  b) Burstable  c) Guaranteed  d) Critical

**6.** Um taint com efeito `NoExecute` faz o quê com Pods sem toleration já rodando no node?
a) nada  b) os despeja  c) reinicia  d) marca como Pending

**7.** Static pods são gerenciados por:
a) scheduler  b) controller-manager  c) kubelet  d) api-server

**8.** Qual recurso é cluster-scoped?
a) Pod  b) Role  c) PersistentVolume  d) ConfigMap

**9.** `kubectl apply` é um comando:
a) imperativo  b) declarativo  c) destrutivo  d) interativo

**10.** Um DaemonSet garante:
a) N réplicas fixas  b) 1 Pod por node  c) ordem de criação  d) scale-to-zero

**11.** A faixa de portas do NodePort é:
a) 80–443  b) 1024–2048  c) 30000–32767  d) 6443–8443

**12.** O nome DNS `svc.ns.svc.cluster.local` segue o padrão:
a) `<ns>.<svc>...`  b) `<svc>.<ns>.svc.cluster.local`  c) `<pod>.<svc>...`  d) `<node>.<svc>...`

**13.** Qual restart policy faz o container reiniciar sempre?
a) Never  b) OnFailure  c) Always  d) IfNeeded

**14.** Rolling update com `maxSurge=1, maxUnavailable=0` e 3 réplicas: quantos Pods no pico?
a) 3  b) 4  c) 6  d) 2

**15.** A ordem dos estágios no api-server é:
a) AuthZ → AuthN → Admission  b) AuthN → AuthZ → Admission  c) Admission → AuthN → AuthZ  d) AuthN → Admission → AuthZ

**16.** Para dar permissão de leitura de Nodes a um usuário, usa-se:
a) Role  b) ClusterRole  c) ServiceAccount  d) NetworkPolicy

**17.** Sem nenhuma NetworkPolicy, a comunicação entre Pods é:
a) bloqueada  b) permitida  c) só no mesmo node  d) só com mTLS

**18.** No Istio, o Envoy é o:
a) control plane  b) data plane  c) DNS  d) ingress controller

**19.** Provisionamento dinâmico de PV é feito por:
a) PVC  b) StorageClass  c) Volume  d) CSI node plugin

**20.** O access mode RWO permite escrita por:
a) um Pod  b) um node  c) vários nodes  d) ninguém

**21.** O HPA ajusta:
a) CPU/mem por Pod  b) número de réplicas  c) número de nodes  d) disco

**22.** Scale-to-zero em serverless no K8s é provido por:
a) HPA nativo  b) Knative/KEDA  c) VPA  d) Cluster Autoscaler

**23.** Os níveis de maturidade CNCF são:
a) Alpha/Beta/GA  b) Sandbox/Incubating/Graduated  c) Bronze/Silver/Gold  d) Dev/Staging/Prod

**24.** Um KEP serve para:
a) escalar Pods  b) propor mudanças no Kubernetes  c) medir custo  d) rotear tráfego

**25.** A interface aberta para storage é:
a) CRI  b) CNI  c) CSI  d) OCI

**26.** Os 3 pilares da observabilidade são:
a) CPU/mem/disco  b) logs/métricas/traces  c) SLI/SLO/SLA  d) push/pull/sync

**27.** Se o SLO é 99,9%, o error budget é:
a) 0,1%  b) 1%  c) 99,9%  d) 0,01%

**28.** Prometheus coleta métricas via:
a) push  b) pull (scrape)  c) streaming  d) webhook

**29.** A fonte da verdade no GitOps é:
a) etcd  b) Git  c) registry  d) CI

**30.** Argo CD e Flux são ferramentas de:
a) observabilidade  b) GitOps  c) service mesh  d) storage

---

## ✅ Gabarito

| Q | R | Q | R | Q | R |
|---|---|---|---|---|---|
| 1 | c | 11| c | 21| b |
| 2 | b | 12| b | 22| b |
| 3 | b | 13| c | 23| b |
| 4 | c | 14| b | 24| b |
| 5 | c | 15| b | 25| c |
| 6 | b | 16| b | 26| b |
| 7 | c | 17| b | 27| a |
| 8 | c | 18| b | 28| b |
| 9 | b | 19| b | 29| b |
| 10| b | 20| b | 30| b |

**Pontuação:** ____ / 30 → equivale a ____% (multiplique por 3,33). Meta KCNA: **75%** (23/30).

## O que revisar conforme o erro

| Errou questões… | Revise |
|-----------------|--------|
| 1–14 | Domínio 1 (Fundamentals) |
| 15–20 | Domínio 2 (Orchestration) |
| 21–25 | Domínio 3 (Architecture) |
| 26–28 | Domínio 4 (Observability) |
| 29–30 | Domínio 5 (Delivery) |
