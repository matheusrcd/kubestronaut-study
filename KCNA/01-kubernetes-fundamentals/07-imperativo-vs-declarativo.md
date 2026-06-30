# 7. Imperativo vs Declarativo

## Resumo executivo

- **Imperativo** = você diz **como** fazer (passo a passo). `kubectl create`, `kubectl run`, `kubectl edit`, `kubectl scale`.
- **Declarativo** = você diz **o que** quer (estado desejado em YAML), e o K8s converge. `kubectl apply -f`.

> 📝 **KCNA Exam:** Kubernetes é fundamentalmente **declarativo**. GitOps depende disso. Memorize.

## Comparativo

| Critério       | Imperativo                       | Declarativo |
|----------------|----------------------------------|-------------|
| Sintaxe        | `kubectl create deploy nginx ...`| `kubectl apply -f deploy.yaml` |
| Estado em git  | difícil de versionar             | YAML é fonte da verdade |
| Mudanças       | mudam diretamente o cluster      | escreve no YAML → apply |
| Reentrante     | rodar 2x dá erro                 | rodar 2x = mesmo resultado (idempotente) |
| GitOps friendly| ❌                              | ✅ |

## Comandos imperativos comuns

```bash
# Criar
kubectl create deployment nginx --image=nginx
kubectl run debug --image=busybox --rm -it -- sh
kubectl create namespace dev
kubectl create configmap app-config --from-literal=key=value

# Editar
kubectl edit deployment nginx          # abre $EDITOR
kubectl scale deployment nginx --replicas=5
kubectl set image deployment/nginx nginx=nginx:1.28

# Deletar
kubectl delete pod nginx
```

Truque útil: usar comando imperativo com `--dry-run=client -o yaml` para **gerar o YAML inicial**:

```bash
kubectl create deployment nginx --image=nginx \
  --dry-run=client -o yaml > nginx-deploy.yaml
```

Depois edita o YAML e aplica com `kubectl apply -f`.

## Comandos declarativos

```bash
kubectl apply -f deploy.yaml
kubectl apply -f ./manifests/        # pasta inteira
kubectl apply -k ./overlays/dev      # Kustomize
kubectl diff   -f deploy.yaml        # ver mudanças antes
kubectl delete -f deploy.yaml
```

### Como o `apply` decide o que mudar

`kubectl apply` usa a anotação `kubectl.kubernetes.io/last-applied-configuration` para fazer **three-way merge**:

```
estado anterior (last-applied)   ─┐
estado atual (cluster)            ├─►  patch
estado novo (YAML que você passou)─┘
```

Por isso `apply` é melhor que `create`: ele sabe atualizar sem destruir.

## `create` vs `apply` vs `replace`

| Comando | Comportamento |
|---------|---------------|
| `create -f` | falha se o objeto já existe |
| `apply  -f` | cria se não existe, faz patch se existe |
| `replace -f` | substitui inteiro (delete + create internamente) |

## `kubectl explain`

Ferramenta de ouro para entender campos do YAML sem abrir doc:

```bash
kubectl explain pod.spec
kubectl explain deployment.spec.strategy.rollingUpdate
kubectl explain --recursive deployment.spec   # tudo expandido
```

> 📝 **KCNA Exam:** saber que `kubectl explain` existe pode aparecer.

## `kubectl get` com `-o yaml` / `-o json` / `-o jsonpath`

```bash
kubectl get pod nginx -o yaml
kubectl get pod nginx -o json
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o wide                 # mais colunas (IP, node)
kubectl get pods --watch                 # observa em tempo real
```

## Anatomia de qualquer manifest YAML

```yaml
apiVersion: <group>/<version>   # ex.: apps/v1, v1, networking.k8s.io/v1
kind: <Kind>                    # ex.: Deployment, Service
metadata:
  name: <name>
  namespace: <ns>               # opcional, default 'default'
  labels: {...}
  annotations: {...}
spec:                           # estado desejado
  ...
status:                         # populado pelo controller (não escrever)
  ...
```

Regras:

- Sempre tem `apiVersion`, `kind`, `metadata`.
- `spec` é o que **você define**.
- `status` é o que o cluster **te conta**.

## Boas práticas declarativas

- YAMLs em **git**, sempre.
- Um arquivo por recurso, ou um arquivo por "stack" lógico (com `---` separando).
- Use **labels** comuns para todos recursos relacionados (`app.kubernetes.io/name`, `app.kubernetes.io/version`).
- Para variabilidade (dev/staging/prod), use **Kustomize** ou **Helm**.
- Para fluxo de produção, use **GitOps** (ArgoCD / Flux) que faz `apply` automaticamente baseado no que está no git.

## Pegadinhas comuns

- **"`kubectl create` é declarativo"** → ❌ é imperativo. `apply` que é declarativo.
- **"`apply` requer ter `create` antes"** → ❌ `apply` cria se não existir.
- **"K8s é totalmente imperativo"** → ❌ ele é declarativo: você descreve o estado, controllers convergem.
- **"Editar `status` no YAML"** → ❌ `status` é populado pelo cluster; ignorado quando você aplica.

## Fim do Domínio 1 — confira

Antes de seguir, certifique-se de:

- [x] Entender containers vs VMs
- [x] Saber desenhar o control plane
- [x] Diferenciar CRI / OCI / runtime
- [x] Distinguir Pod / ReplicaSet / Deployment
- [x] Conhecer taints, tolerations, affinity, requests, QoS
- [x] Diferenciar recursos namespaced vs cluster-scoped
- [x] Saber a diferença entre imperativo e declarativo

Próximo: [Domínio 2 — Container Orchestration](../02-container-orchestration/README.md).
