# 6. Namespaces

## Resumo executivo

**Namespace do Kubernetes ≠ namespace do Linux.** No K8s, namespace é um **mecanismo de agrupamento lógico** de recursos dentro do mesmo cluster. Não isola via kernel — isola via API e convenções.

Servem para:

- Separar ambientes (dev, staging, prod) ou times
- Aplicar **ResourceQuotas** e **LimitRanges**
- Reduzir conflitos de nomes (mesmo nome ok em namespaces diferentes)
- Definir escopo de **RBAC** (roles) e de **NetworkPolicies**

> 📝 **KCNA Exam:** lembrar que recursos podem ser **namespaced** ou **cluster-scoped**.

## Namespaces que já existem no cluster

| Namespace | Para quê |
|-----------|----------|
| `default`         | onde caem recursos quando você não especifica namespace |
| `kube-system`     | componentes do K8s (CoreDNS, kube-proxy, scheduler em alguns setups) |
| `kube-public`     | leitura pública (até sem auth). Pouco usado na prática. |
| `kube-node-lease` | objetos `Lease` que kubelets renovam para indicar "estou vivo" |

> ❗ **Nunca use `default` em produção.** Crie namespaces nomeados.

## Recursos namespaced vs cluster-scoped

| Namespaced (existem dentro de um namespace) | Cluster-scoped (globais) |
|---|---|
| Pod, Deployment, Service, ConfigMap, Secret, PVC, Role, RoleBinding, ServiceAccount, Job, CronJob, Ingress, HPA | Node, PersistentVolume, ClusterRole, ClusterRoleBinding, Namespace, StorageClass, CSIDriver, CRD, IngressClass |

Descobrir no cluster:

```bash
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
```

## Operações básicas

```bash
# Criar
kubectl create namespace dev

# Listar
kubectl get namespaces           # ns para abreviar

# Listar pods de outro namespace
kubectl get pods -n kube-system

# Pods de todos namespaces
kubectl get pods -A              # ou --all-namespaces

# Mudar namespace default do seu contexto
kubectl config set-context --current --namespace=dev
```

YAML:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

E em qualquer recurso:

```yaml
metadata:
  namespace: dev
```

## DNS dentro do cluster (entra forte na prova)

Cada Service tem um nome DNS no formato:

```
<service>.<namespace>.svc.cluster.local
```

- **Dentro do mesmo namespace** → basta usar `<service>` (ex.: `db`)
- **Em outro namespace** → `<service>.<namespace>` (ex.: `db.dev`)
- **FQDN completo** → `db.dev.svc.cluster.local`

> 📝 **KCNA Exam:** essa estrutura DNS é tema clássico em "como o frontend chama o backend que está em outro namespace".

## ResourceQuota

Limita o **total** de recursos que objetos em um namespace podem consumir.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    persistentvolumeclaims: "10"
```

Útil para evitar que time A coma todos os recursos do cluster.

## LimitRange

Define **defaults e min/max** *por objeto* dentro do namespace.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:                   # se não declarar limit
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:            # se não declarar request
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "2"
        memory: "1Gi"
      min:
        cpu: "10m"
        memory: "16Mi"
```

> 📝 **KCNA Exam:** diferença ResourceQuota (total do namespace) × LimitRange (por objeto).

## Boundary de RBAC

- `Role` + `RoleBinding` → válidos **apenas no namespace** onde foram criados.
- `ClusterRole` + `ClusterRoleBinding` → válidos no cluster inteiro.
- Você pode usar um `ClusterRole` com um `RoleBinding` para conceder permissões cluster-scope, mas restritas a um namespace específico (truque comum).

## Pegadinhas comuns

- **"Namespace dá isolamento de rede"** → ❌ por padrão, Pods de qualquer namespace falam com qualquer outro. Use **NetworkPolicy** para isolar.
- **"Não consigo ver um Pod"** → comum é estar no namespace errado. Use `-n` ou `-A`.
- **"PV é namespaced"** → ❌ PersistentVolume é cluster-scoped. PVC é namespaced.
- **"Posso deletar `kube-system`"** → 🚨 não — derruba o cluster.

## Próximo passo

→ [07-imperativo-vs-declarativo.md](07-imperativo-vs-declarativo.md)
