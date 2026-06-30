# 1. Primitivas de Segurança, AuthN, TLS, KubeConfig e API Groups

## Resumo executivo

Toda requisição ao cluster passa por **3 estágios** no api-server, nesta ordem:

```
Requisição ──► [1. Authentication] ──► [2. Authorization] ──► [3. Admission Control] ──► etcd
                  "quem é você?"          "pode fazer isso?"      "valida/muta o objeto"
```

- **AuthN** identifica o cliente (usuário ou ServiceAccount).
- **AuthZ** decide se a ação é permitida (geralmente **RBAC**).
- **Admission Controllers** validam/modificam o objeto antes de gravar.

> 📝 **KCNA Exam:** decore a ordem AuthN → AuthZ → Admission. Cai muito.

## Visão geral das primitivas de segurança

| Camada | Mecanismos |
|--------|-----------|
| **Quem acessa a API** | certificados, tokens, ServiceAccounts |
| **O que pode fazer** | RBAC, ABAC, Node Authorizer, Webhook |
| **Segurança de rede** | NetworkPolicies |
| **Segurança do Pod** | SecurityContext, Pod Security Admission |
| **Imagens** | registries privados, imagePullSecrets, scanning |

> ❗ Kubernetes **não tem objeto "User"**. Usuários (humanos) são externos — gerenciados por certificados ou um identity provider. Só **ServiceAccounts** existem como objeto no cluster.

## Authentication (AuthN)

Quem pode acessar o api-server? Métodos suportados:

| Método | Uso típico |
|--------|-----------|
| **Client certificates (X.509)** | admins e componentes do cluster |
| **Bearer tokens (ServiceAccount)** | Pods chamando a API |
| **Static token file / static password file** | legado, não recomendado |
| **OpenID Connect (OIDC)** | integração com Google, Azure AD, Okta… (SSO empresarial) |
| **Authentication webhook** | sistema externo valida o token |

> 📝 **KCNA Exam:** humanos normalmente usam **certificados** ou **OIDC**; Pods usam **ServiceAccount tokens**.

## TLS no Kubernetes — por que tudo é criptografado

Todo componente fala via TLS. Existem **três tipos de certificado**:

| Tipo | Para quê | Exemplos |
|------|----------|----------|
| **Server certs** | identificam servidores | api-server, etcd, kubelet |
| **Client certs** | identificam quem chama | admin (kubectl), scheduler, controller-manager, kube-proxy |
| **Root CA** | autoridade que assina todos | a CA do cluster |

### Como funciona (conceito)

1. O cluster tem uma **CA (Certificate Authority)** própria — o par `ca.crt` / `ca.key`.
2. Cada componente recebe um **par chave/certificado** assinado por essa CA.
3. Quando o admin chama o api-server, apresenta seu **certificado de cliente**; o api-server confia porque foi assinado pela CA.
4. O **CN (Common Name)** do certificado vira o "usuário", e o campo **O (Organization)** vira o "grupo" — usados depois pelo RBAC.

```
Admin cert:
  CN = kubernetes-admin     → vira o username
  O  = system:masters       → vira o group (que tem acesso total)
```

> 📝 **KCNA Exam:** o KCNA não pede gerar certificados (isso é CKA/CKS), mas pode perguntar "o que identifica o usuário em um certificado?" → **CN**; "e o grupo?" → **O**.

## KubeConfig

Arquivo (`~/.kube/config`) que diz ao `kubectl` **como** e **a quem** se conectar. Três seções:

```yaml
apiVersion: v1
kind: Config
clusters:                       # PARA ONDE conectar
  - name: kcna
    cluster:
      server: https://127.0.0.1:6443
      certificate-authority-data: <base64 da CA>
users:                          # COM QUE CREDENCIAL
  - name: admin
    user:
      client-certificate-data: <base64 cert>
      client-key-data: <base64 key>
contexts:                       # COMBINA cluster + user (+ namespace)
  - name: admin@kcna
    context:
      cluster: kcna
      user: admin
      namespace: default
current-context: admin@kcna
```

Mental model:

```
context = cluster + user + namespace
```

Comandos:

```bash
kubectl config view
kubectl config get-contexts
kubectl config use-context admin@kcna
kubectl config set-context --current --namespace=dev
```

> 📝 **KCNA Exam:** entenda que **context = cluster + user + namespace**. Não precisa decorar campos.

## API Groups

A API do Kubernetes é dividida em grupos para organização e versionamento.

```
/api          → core group (legado), recursos antigos
/apis         → named groups
```

| Caminho | Grupo | Recursos |
|---------|-------|----------|
| `/api/v1`               | **core** ("") | Pod, Service, Node, Namespace, ConfigMap, Secret, PV, PVC, ServiceAccount |
| `/apis/apps/v1`         | apps | Deployment, ReplicaSet, DaemonSet, StatefulSet |
| `/apis/batch/v1`        | batch | Job, CronJob |
| `/apis/networking.k8s.io/v1` | networking | Ingress, NetworkPolicy |
| `/apis/rbac.authorization.k8s.io/v1` | rbac | Role, RoleBinding, ClusterRole |
| `/apis/storage.k8s.io/v1` | storage | StorageClass, CSIDriver |

No YAML isso aparece em `apiVersion`:

- `apiVersion: v1` → core group
- `apiVersion: apps/v1` → grupo apps
- `apiVersion: networking.k8s.io/v1` → grupo networking

Cada recurso tem **verbos** associados: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`. RBAC concede verbos sobre recursos de um grupo.

```bash
kubectl api-resources              # mostra recurso, grupo, namespaced, kind
kubectl api-versions               # lista grupos/versões disponíveis
```

> 📝 **KCNA Exam:** saber que **Deployment está em `apps`** e **Pod no core (`v1`)** já evita pegadinhas de `apiVersion`.

## Admission Controllers (visão rápida)

Depois do AuthZ, plugins podem **validar** ou **mutar** o objeto:

| Tipo | Exemplo | O que faz |
|------|---------|-----------|
| **Mutating** | `DefaultStorageClass` | injeta storageClass default em PVC |
| **Validating** | `NamespaceExists` | rejeita objeto em namespace inexistente |
| Ambos (webhooks) | `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook` | chamam serviço externo |

`Pod Security Admission` (sucessor do PodSecurityPolicy) é um admission controller que aplica os **Pod Security Standards** (privileged / baseline / restricted).

## Pegadinhas comuns

- **"Existe objeto User no K8s"** → ❌ não. Só ServiceAccount. Usuários são externos.
- **"AuthZ vem antes de AuthN"** → ❌ AuthN primeiro (quem é), AuthZ depois (pode?).
- **"Deployment é apiVersion: v1"** → ❌ é `apps/v1`. Só recursos core são `v1`.
- **"KubeConfig guarda o estado do cluster"** → ❌ guarda como **acessar** o cluster, não o estado.

## Próximo

→ [02-rbac-service-accounts.md](02-rbac-service-accounts.md)
