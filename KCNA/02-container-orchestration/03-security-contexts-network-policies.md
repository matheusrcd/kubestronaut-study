# 3. Image Security, Security Contexts e Network Policies

## Resumo executivo

Três temas defensivos que fecham o bloco de segurança:

- **Image Security** → de onde vêm as imagens e como autenticar em registries privados
- **Security Context** → quem o processo é dentro do container (UID, capabilities, privilégios)
- **NetworkPolicy** → firewall L3/L4 entre Pods

---

## Image Security

### Nome completo de uma imagem

```
docker.io/library/nginx:1.27
└──┬───┘ └──┬──┘ └─┬─┘ └─┬─┘
registry   user  image  tag
```

- Se você escreve só `nginx`, o K8s assume `docker.io/library/nginx:latest`.
- `library` é o usuário/conta padrão de imagens oficiais no Docker Hub.

> ❗ Evite `:latest` — não é reproduzível. Use tags fixas ou digests.

### Registries privados — imagePullSecrets

Para puxar imagem de um registry privado, o Pod precisa de credenciais via Secret do tipo `docker-registry`:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.io \
  --docker-username=user \
  --docker-password=pass \
  --docker-email=me@example.com
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: app
      image: myregistry.io/app:1.0
```

> 📝 **KCNA Exam:** o Secret para registry privado é do tipo **`docker-registry`** e é referenciado via **`imagePullSecrets`**.

### Boas práticas (cai como contexto)

- Usar **imagens mínimas** (distroless, alpine) → menor superfície de ataque
- **Escanear** imagens (Trivy, Clair, Harbor scanning)
- **Assinar** imagens (Cosign / Sigstore) e verificar na admissão
- Preferir **digests** (`nginx@sha256:...`) para imutabilidade
- Usar um registry com RBAC e scanning, como **Harbor** (projeto graduated CNCF)

---

## Security Context

Define configurações de segurança a nível de **Pod** ou de **container**. Container sobrescreve Pod.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure
spec:
  securityContext:              # nível do POD
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000               # dono dos volumes montados
  containers:
    - name: app
      image: busybox
      command: ["sleep", "3600"]
      securityContext:          # nível do CONTAINER (sobrescreve o Pod)
        runAsNonRoot: true
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        privileged: false
        capabilities:
          drop: ["ALL"]
          add: ["NET_BIND_SERVICE"]
```

| Campo | Efeito |
|-------|--------|
| `runAsUser` / `runAsGroup` | UID/GID do processo |
| `runAsNonRoot: true` | recusa iniciar se a imagem rodaria como root |
| `fsGroup` | GID dono dos volumes montados |
| `privileged: true` | 🚨 acesso quase total ao host — evitar |
| `allowPrivilegeEscalation: false` | impede ganhar mais privilégios (setuid) |
| `readOnlyRootFilesystem: true` | filesystem raiz só leitura |
| `capabilities` | adiciona/remove capabilities do Linux |

> 📝 **KCNA Exam:** saber que `securityContext` existe nos dois níveis e que **container sobrescreve Pod**. `privileged: true` é o oposto de seguro.

### Linux capabilities

Quebram o "root tudo ou nada" em pedaços. Ex.: `NET_BIND_SERVICE` (bind em portas <1024), `SYS_TIME` (mudar relógio). Boa prática: `drop: ["ALL"]` e adicionar só o necessário.

### Pod Security Standards (PSS) + Pod Security Admission (PSA)

Substituem o antigo **PodSecurityPolicy** (removido na 1.25). Três níveis:

| Nível | Significado |
|-------|-------------|
| `privileged` | sem restrição |
| `baseline` | bloqueia o mais perigoso (privileged, hostNetwork…) |
| `restricted` | endurecido (runAsNonRoot, drop ALL caps, seccomp…) |

Aplicado por **label no namespace**:

```yaml
metadata:
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

---

## Network Policies

Por padrão, **toda comunicação Pod-a-Pod é permitida** (modelo "flat network"). NetworkPolicy é o firewall que restringe isso.

```
Sem policy:  qualquer Pod  ──►  qualquer Pod   (allow all)
Com policy:  só o que a policy permitir
```

### Pontos-chave

1. NetworkPolicy é **deny-by-default a partir do momento que um Pod é selecionado** por *alguma* policy — para aquele tipo de tráfego (Ingress/Egress).
2. Se nenhum policy seleciona o Pod → tudo liberado.
3. Policies são **aditivas** (união do que cada uma permite). Não há "deny rule".
4. Precisa de um **CNI que suporte NetworkPolicy** (Calico, Cilium, Weave). **Flannel sozinho não suporta.**

> 📝 **KCNA Exam:** "por que minha NetworkPolicy não funciona com Flannel?" → o CNI não implementa NetworkPolicy.

### Estrutura

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-from-api
  namespace: prod
spec:
  podSelector:                  # a QUEM esta policy se aplica
    matchLabels:
      app: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:          # quem PODE entrar
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
```

Tradução: "Pods `app=db` em `prod` só aceitam entrada na porta 5432 vindo de Pods `app=api`."

### Seletores de origem/destino

| Seletor | Significado |
|---------|-------------|
| `podSelector` | Pods (no mesmo namespace por padrão) |
| `namespaceSelector` | namespaces inteiros |
| `ipBlock` | faixas de IP (CIDR) — útil para tráfego externo |

### Padrão "deny all" (muito usado)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: prod }
spec:
  podSelector: {}               # todos os Pods
  policyTypes: [Ingress, Egress]
  # sem regras = bloqueia tudo
```

Depois você adiciona policies específicas para liberar o necessário (allowlist).

### Ingress vs Egress

- **Ingress** = tráfego **entrando** no Pod selecionado
- **Egress** = tráfego **saindo** do Pod selecionado
- Se `policyTypes` lista um tipo mas não há regra daquele tipo → tudo daquele tipo é bloqueado.

> ⚠️ Não confundir o **Ingress** de NetworkPolicy (direção do tráfego) com o **recurso Ingress** (roteamento HTTP L7). São coisas diferentes — veja [06-ingress.md](06-ingress.md).

## Pegadinhas comuns

- **"Sem NetworkPolicy os Pods já são isolados"** → ❌ por padrão tudo se comunica.
- **"NetworkPolicy funciona com qualquer CNI"** → ❌ precisa de CNI compatível (Calico/Cilium); Flannel puro não.
- **"NetworkPolicy tem regra de deny"** → ❌ você seleciona Pods e define allowlist; o "deny" vem de selecionar sem permitir.
- **"`privileged: true` é mais seguro"** → 🚨 é o oposto.
- **"Ingress de NetworkPolicy = recurso Ingress"** → ❌ um é direção de tráfego, outro é roteamento HTTP.

## Próximo

→ [04-networking-cluster-pod.md](04-networking-cluster-pod.md)
