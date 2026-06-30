# 2. Authorization, RBAC, ClusterRoles e Service Accounts

## Resumo executivo

Depois de saber **quem** você é (AuthN), o cluster decide **o que** você pode fazer (AuthZ). O modo dominante é **RBAC — Role-Based Access Control**.

RBAC tem 2 pares de objetos:

| Escopo | "O que pode fazer" | "Quem pode fazer" |
|--------|--------------------|-------------------|
| **Namespace** | `Role` | `RoleBinding` |
| **Cluster** | `ClusterRole` | `ClusterRoleBinding` |

> 📝 **KCNA Exam:** Role/RoleBinding = namespaced. ClusterRole/ClusterRoleBinding = cluster-wide. Cai com frequência.

## Modos de autorização

O api-server pode usar vários authorizers (avaliados em cadeia; o primeiro que permite, libera):

| Modo | Descrição |
|------|-----------|
| **RBAC** | baseado em roles (padrão e mais usado) |
| **ABAC** | baseado em atributos via arquivo de política (legado) |
| **Node** | autoriza kubelets a acessar só o que seus Pods precisam |
| **Webhook** | delega decisão a serviço externo (ex.: OPA) |
| **AlwaysAllow / AlwaysDeny** | só para teste |

## Role e RoleBinding (namespaced)

**Role** = conjunto de permissões em **um namespace**.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
  - apiGroups: [""]              # "" = core group
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

**RoleBinding** = liga uma Role a **subjects** (usuários, grupos ou ServiceAccounts).

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: dev
  name: read-pods
subjects:
  - kind: User
    name: jane                  # vem do CN do certificado
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Resultado: `jane` pode `get/list/watch` Pods **somente no namespace `dev`**.

### Anatomia de uma rule

```yaml
rules:
  - apiGroups: ["apps"]         # qual grupo de API
    resources: ["deployments"]  # qual recurso
    verbs: ["get","list","create","update","delete"]
    resourceNames: ["web"]      # opcional: restringe a objetos nomeados
```

## ClusterRole e ClusterRoleBinding (cluster-wide)

`ClusterRole` é necessário para:

- recursos **cluster-scoped** (Nodes, PersistentVolumes, Namespaces…)
- permissões válidas em **todos os namespaces** de uma vez
- endpoints non-resource (`/healthz`, `/metrics`)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-nodes
subjects:
  - kind: User
    name: ops
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

### Truque importante: ClusterRole + RoleBinding

Você pode reutilizar um `ClusterRole` mas limitá-lo a **um namespace** usando um `RoleBinding` (em vez de ClusterRoleBinding). Útil para reaproveitar roles padrão como `view`, `edit`, `admin`.

| Combinação | Efeito |
|------------|--------|
| Role + RoleBinding | permissões no namespace do binding |
| ClusterRole + ClusterRoleBinding | permissões no cluster inteiro |
| **ClusterRole + RoleBinding** | permissões do ClusterRole, **restritas ao namespace** do RoleBinding |

> 📝 **KCNA Exam:** essa terceira combinação é uma das pegadinhas favoritas.

## ClusterRoles padrão úteis

| ClusterRole | Concede |
|-------------|---------|
| `cluster-admin` | tudo (superusuário) |
| `admin` | quase tudo no namespace (via RoleBinding) |
| `edit` | criar/editar a maioria dos recursos, sem mexer em RBAC |
| `view` | somente leitura |

## RBAC é aditivo (deny-by-default)

- **Por padrão, ninguém pode nada.**
- Você só **concede**; **não existe regra de "deny"** em RBAC nativo.
- Permissões se acumulam: se 2 bindings dão acessos diferentes, o usuário tem a **união**.

> ❗ Para negar algo, você remove o grant — não existe "deny rule".

## Service Accounts

Identidade usada por **Pods** (processos) para falar com o api-server. Diferente de User (humano).

```bash
kubectl create serviceaccount build-bot -n ci
kubectl get serviceaccount -n ci
```

- Todo namespace tem uma SA `default`.
- Se o Pod não especificar, usa a `default` do namespace.
- A SA é montada no Pod como um **token JWT** em `/var/run/secrets/kubernetes.io/serviceaccount/`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  serviceAccountName: build-bot       # usa SA específica
  containers:
    - name: app
      image: myapp
```

### Tokens — mudança importante (K8s 1.24+)

| Antes (≤1.23) | Agora (≥1.24) |
|---------------|----------------|
| cada SA gerava automaticamente um Secret com token de longa duração | tokens são **de curta duração** e obtidos via **TokenRequest API**, montados como **projected volume** |
| token nunca expirava | token expira e é renovado automaticamente |

Para criar um token manualmente:

```bash
kubectl create token build-bot -n ci
```

> 📝 **KCNA Exam:** SA = identidade de Pod. Token montado automaticamente. A partir do 1.24, tokens são de curta duração e não há mais Secret automático por SA.

## `kubectl auth can-i` — autoteste de RBAC

```bash
kubectl auth can-i create deployments
kubectl auth can-i delete pods -n dev
kubectl auth can-i list secrets --as=system:serviceaccount:ci:build-bot
```

Excelente para validar se um binding funcionou.

## Pegadinhas comuns

- **"RBAC tem regra de deny"** → ❌ é aditivo, só concede. Para negar, remova o grant.
- **"Role funciona em qualquer namespace"** → ❌ Role vale só onde foi criada; para vários namespaces use ClusterRole.
- **"Para ler Nodes uso uma Role"** → ❌ Node é cluster-scoped, precisa de ClusterRole.
- **"SA é para humanos"** → ❌ SA é para Pods/processos; humanos usam User (cert/OIDC).
- **"Toda SA tem um Secret com token permanente"** → ⚠️ não mais a partir do 1.24.

## Próximo

→ [03-security-contexts-network-policies.md](03-security-contexts-network-policies.md)
