# 9. Storage no Kubernetes (Volumes, PV, PVC, StorageClass, CSI)

## Resumo executivo

A persistência no K8s tem uma separação de responsabilidades elegante:

```
StorageClass ── define COMO provisionar storage (o "tipo")
     │  (provisionamento dinâmico)
     ▼
PersistentVolume (PV) ── o pedaço REAL de storage (cluster-scoped)
     ▲
     │  binding
PersistentVolumeClaim (PVC) ── o PEDIDO do usuário ("quero 5Gi RWO")  (namespaced)
     ▲
     │  montado
   Pod ── usa o PVC como um Volume
```

- **PV** = oferta (admin/infra). **PVC** = demanda (dev). O cluster faz o **binding** entre eles.
- **CSI** é a interface padrão que conecta o K8s a qualquer sistema de storage.

> 📝 **KCNA Exam:** a tríade **Volume / PV / PVC** + papel da **StorageClass** + sigla **CSI** são quase certas de cair.

## Volume (efêmero, dentro do Pod)

Um `Volume` resolve dois problemas: **compartilhar arquivos entre containers do Pod** e **sobreviver a restart de container** (mas não à morte do Pod, dependendo do tipo).

Tipos comuns:

| Tipo | Vida | Uso |
|------|------|-----|
| `emptyDir` | dura enquanto o **Pod** existe | cache, scratch entre containers |
| `hostPath` | caminho do node | ⚠️ acopla ao node; evitar em prod |
| `configMap` / `secret` | injeta dados como arquivos | configuração |
| `persistentVolumeClaim` | persistente de verdade | dados de aplicação |

```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - { name: cache, mountPath: /cache }
  volumes:
    - name: cache
      emptyDir: {}
```

> ❗ `emptyDir` **morre com o Pod**. Para persistir de verdade, use PVC.

## PersistentVolume (PV)

Recurso **cluster-scoped** que representa storage real (disco EBS, NFS, etc.).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata: { name: pv-1 }
spec:
  capacity: { storage: 5Gi }
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath: { path: /mnt/data }     # exemplo simples; em prod seria CSI/NFS/EBS
```

### Access Modes

| Modo | Sigla | Significado |
|------|-------|-------------|
| `ReadWriteOnce` | **RWO** | leitura/escrita por **um node** |
| `ReadOnlyMany` | **ROX** | leitura por **vários nodes** |
| `ReadWriteMany` | **RWX** | leitura/escrita por **vários nodes** (precisa de storage tipo NFS) |
| `ReadWriteOncePod` | **RWOP** | leitura/escrita por **um único Pod** (1.22+) |

> 📝 **KCNA Exam:** decore RWO, ROX, RWX. RWO é por **node**, não por Pod (exceto RWOP).

### Reclaim Policy (o que acontece com o PV quando o PVC é deletado)

| Política | Efeito |
|----------|--------|
| `Retain` | mantém o PV e os dados (limpeza manual) |
| `Delete` | apaga o PV e o storage subjacente (padrão em provisionamento dinâmico) |
| `Recycle` | **deprecado** (limpava com `rm -rf`) |

### Fases do PV

```
Available ──► Bound ──► Released ──► (Retain: manual) / (Delete: removido)
```

| Fase | Significado |
|------|-------------|
| `Available` | livre, sem PVC |
| `Bound` | ligado a um PVC |
| `Released` | PVC foi deletado, mas PV ainda não reciclado |
| `Failed` | falhou na reciclagem |

## PersistentVolumeClaim (PVC)

O **pedido** do usuário. Namespaced. O K8s acha um PV compatível (ou provisiona via StorageClass).

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data, namespace: prod }
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: { storage: 5Gi }
  storageClassName: standard
```

Binding acontece por compatibilidade de: **capacity ≥ pedido**, **accessModes**, **storageClassName**, e selectors opcionais.

Uso no Pod:

```yaml
volumes:
  - name: vol
    persistentVolumeClaim: { claimName: data }
```

## StorageClass — provisionamento dinâmico

Sem StorageClass, um admin teria que criar PVs à mão (provisionamento **estático**). Com StorageClass, o PV é **criado automaticamente** quando um PVC aparece (**dinâmico**).

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: fast }
provisioner: kubernetes.io/aws-ebs    # ou ebs.csi.aws.com (CSI)
parameters:
  type: gp3
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

| Campo | Função |
|-------|--------|
| `provisioner` | qual driver cria o storage (geralmente um CSI driver) |
| `parameters` | opções específicas (tipo de disco, IOPS…) |
| `volumeBindingMode` | `Immediate` ou `WaitForFirstConsumer` (espera o Pod ser agendado para escolher a zona certa) |
| `allowVolumeExpansion` | permite aumentar o PVC depois |

- Há uma StorageClass **default** (anotação `storageclass.kubernetes.io/is-default-class: "true"`) usada quando o PVC não especifica nenhuma.

> 📝 **KCNA Exam:** StorageClass = **provisionamento dinâmico**. `WaitForFirstConsumer` evita criar disco na zona errada.

## CSI — Container Storage Interface

Padrão (como CRI e CNI) que define como o K8s fala com sistemas de storage **sem código específico no core**.

```
Kubernetes ──(CSI gRPC)──► CSI Driver (AWS EBS, Ceph, GCE PD, Portworx...) ──► storage real
```

- Antes do CSI, drivers de storage viviam "in-tree" (dentro do código do K8s). Agora são **out-of-tree** (plugins independentes).
- Cada provedor mantém seu CSI driver.

> 📝 **KCNA Exam:** **CRI** (runtime), **CNI** (rede), **CSI** (storage) — saber a tríade de interfaces e o que cada uma pluga.

## StatefulSet + storage (conexão importante)

`StatefulSet` usa `volumeClaimTemplates` para dar **um PVC por réplica**, com identidade estável:

```yaml
volumeClaimTemplates:
  - metadata: { name: data }
    spec:
      accessModes: [ReadWriteOnce]
      resources: { requests: { storage: 1Gi } }
```

Resultado: `data-web-0`, `data-web-1`, … cada Pod com seu volume próprio que **persiste mesmo se o Pod for recriado**.

## Pegadinhas comuns

- **"emptyDir persiste após o Pod morrer"** → ❌ morre com o Pod.
- **"PVC é cluster-scoped"** → ❌ PVC é namespaced; **PV** é cluster-scoped.
- **"RWO permite vários Pods escrevendo de nodes diferentes"** → ❌ RWO é por node; para multi-node use RWX (ex.: NFS).
- **"StorageClass armazena dados"** → ❌ ela só descreve **como** provisionar; o dado fica no PV/storage.
- **"CSI é o mesmo que CNI"** → ❌ CSI = storage, CNI = rede.

## Fim do Domínio 2 — confira

- [x] Ordem AuthN → AuthZ → Admission
- [x] RBAC: Role/RoleBinding (ns) vs ClusterRole/ClusterRoleBinding (cluster)
- [x] ServiceAccount = identidade de Pod
- [x] SecurityContext + NetworkPolicy (deny-by-default ao ser selecionado)
- [x] Modelo de rede (IP por Pod, sem NAT) + CNI + CoreDNS
- [x] 4 tipos de Service + Headless + Endpoints
- [x] Ingress (recurso) vs Ingress Controller
- [x] Service mesh: data plane (Envoy) vs control plane (istiod)
- [x] Volume / PV / PVC / StorageClass + CSI + access modes

Próximo: [Domínio 3 — Cloud Native Architecture](../03-cloud-native-architecture/README.md).
