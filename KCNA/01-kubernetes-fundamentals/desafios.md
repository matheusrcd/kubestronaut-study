# Desafios — Domínio 1

Responda **sem consultar** o material primeiro. Confira só depois. As respostas estão no final.

## A. Perguntas estilo prova (múltipla escolha)

**1.** Qual componente é o **único** que escreve no etcd?

- a) kube-scheduler
- b) kube-controller-manager
- c) kube-apiserver
- d) kubelet

---

**2.** Você apaga um Pod criado diretamente (não por Deployment). O que acontece?

- a) Ele volta automaticamente
- b) O kubelet recria
- c) Some — Pod sem controller não tem auto-healing
- d) O scheduler agenda em outro node

---

**3.** Em um cluster com kubelet 1.27 usando `containerd`, qual interface o kubelet usa para criar containers?

- a) Docker API
- b) OCI Image Spec
- c) CRI
- d) gRPC ad-hoc

---

**4.** Um Pod tem `requests=100m/128Mi` e `limits=500m/256Mi`. Sua classe QoS é:

- a) Guaranteed
- b) Burstable
- c) BestEffort
- d) Critical

---

**5.** Você quer que um node receba **apenas** Pods de GPU. Estratégia mais correta:

- a) `nodeSelector` no Pod
- b) Taint `gpu=true:NoSchedule` no node + toleration + nodeAffinity nos Pods de GPU
- c) Apenas nodeAffinity
- d) Apagar o node do cluster e reincluir

---

**6.** Onde ficam, por padrão, os manifests de static pods em um cluster kubeadm?

- a) `/var/lib/kubernetes/manifests/`
- b) `/etc/kubernetes/manifests/`
- c) `/etc/cni/net.d/`
- d) `/var/lib/etcd/`

---

**7.** Qual recurso é **cluster-scoped** (não namespaced)?

- a) Pod
- b) PersistentVolumeClaim
- c) Role
- d) PersistentVolume

---

**8.** Qual estratégia de update de Deployment **causa downtime** intencionalmente?

- a) RollingUpdate
- b) Recreate
- c) Canary
- d) Blue/Green

---

**9.** O FQDN DNS de um Service `db` no namespace `prod` é:

- a) `db.prod`
- b) `db.prod.cluster.local`
- c) `db.prod.svc.cluster.local`
- d) `prod.db.svc.cluster.local`

---

**10.** Você roda `kubectl apply -f deploy.yaml` duas vezes seguidas, sem mudar o arquivo. O que acontece?

- a) Erro na segunda vez (objeto já existe)
- b) Aplica como se fosse novo, recriando Pods
- c) Nada — é idempotente
- d) Faz rollback

---

## B. Tarefas livres (faça num cluster local)

**T1.** Crie um namespace `kcna-test`, suba 2 Deployments diferentes (`web` com nginx, `api` com httpd), 2 réplicas cada. Use `kubectl` com `-n` em todos os comandos.

**T2.** Um Pod precisa rodar **só** em nodes com label `tier=critical`. Sem usar `nodeName`, mostre duas formas de garantir isso. Qual é "mais forte"?

**T3.** Aplique um ResourceQuota no namespace `kcna-test` limitando o total a 5 Pods. Tente subir um Deployment com `replicas=8`. O que acontece e como você descobre?

**T4.** Faça um Deployment de 4 réplicas, force um rolling update com imagem ruim, mostre que a app continua disponível, e desfaça com `rollout undo`.

**T5.** Sem rodar o comando, explique em 2 frases o que faz: `kubectl get pods -A -o jsonpath='{range .items[?(@.status.phase!="Running")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'`

---

## C. Cite de cabeça

- 4 componentes do control plane (excluindo etcd):
- 3 componentes que rodam em todo worker node:
- 3 fases do ciclo de vida de um Pod:
- 3 classes QoS, em ordem de "morre primeiro":
- 3 efeitos possíveis de um taint:
- 2 tipos de probe e o que cada uma faz se falhar:

---

## ✅ Gabarito A

| # | Resposta | Justificativa rápida |
|---|----------|----------------------|
| 1 | **c**    | só o api-server enxerga o etcd; tudo passa por ele |
| 2 | **c**    | Pod direto não tem controller; sem ReplicaSet/Deployment, não volta |
| 3 | **c**    | kubelet ↔ runtime = CRI (gRPC). OCI define imagem/runtime spec. |
| 4 | **b**    | requests ≠ limits + ambos existem = Burstable. Guaranteed exige requests=limits. |
| 5 | **b**    | taint isola o node, toleration permite, affinity força os Pods certos para ele |
| 6 | **b**    | `/etc/kubernetes/manifests/` é o `--pod-manifest-path` padrão do kubelet em kubeadm |
| 7 | **d**    | PV é cluster-scoped; PVC sim é namespaced |
| 8 | **b**    | Recreate mata tudo e sobe tudo de novo — gera downtime |
| 9 | **c**    | padrão: `<svc>.<ns>.svc.cluster.local` |
| 10| **c**    | `apply` é idempotente via three-way merge |
