# 6. Ingress

## Resumo executivo

**Ingress** é roteamento **HTTP/HTTPS (L7)** que consolida vários serviços atrás de **um único ponto de entrada**, roteando por **host** e **path**, com **TLS**.

```
Internet ──► [Ingress Controller] ──► roteia por host/path ──► Service ──► Pods
              (NGINX, Traefik...)
```

Dois conceitos que **precisam coexistir**:

1. **Ingress (recurso)** → as regras (YAML que você escreve).
2. **Ingress Controller (software)** → quem **lê** as regras e efetivamente roteia (NGINX, Traefik, HAProxy, Contour…).

> ❗ Criar um Ingress **sem um controller instalado não faz nada**. O recurso fica lá, inerte.

> 📝 **KCNA Exam:** essa separação recurso × controller é pegadinha clássica.

## Por que existe (problema que resolve)

Sem Ingress, expor 5 apps HTTP exigiria 5 Services LoadBalancer → 5 IPs públicos → 5 custos de LB. Com Ingress:

- **1 LoadBalancer** na frente do controller
- roteia para os 5 serviços por host/path
- TLS centralizado

## Anatomia de um Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port: { number: 80 }
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port: { number: 8080 }
  tls:
    - hosts: [shop.example.com]
      secretName: shop-tls
```

Lê-se: "tráfego para `shop.example.com/` vai ao Service `frontend`; `/api` vai ao Service `api`; TLS usando o Secret `shop-tls`."

## Tipos de roteamento

| Roteamento | Como |
|------------|------|
| **Host-based** | `host: app1.example.com` vs `host: app2.example.com` |
| **Path-based** | `path: /` vs `path: /api` no mesmo host |

### pathType (importante)

| pathType | Significado |
|----------|-------------|
| `Prefix` | casa por prefixo de caminho (`/api` casa `/api/x`) |
| `Exact` | casa o caminho exato |
| `ImplementationSpecific` | depende do controller |

## IngressClass

Identifica **qual controller** deve atender o Ingress (você pode ter mais de um controller no cluster).

```yaml
spec:
  ingressClassName: nginx
```

Há também o conceito de IngressClass default (anotação `ingressclass.kubernetes.io/is-default-class: "true"`).

## TLS no Ingress

- O certificado fica em um **Secret do tipo `tls`** (`tls.crt` + `tls.key`).
- O controller faz **TLS termination** (descriptografa na borda).

```bash
kubectl create secret tls shop-tls --cert=tls.crt --key=tls.key
```

Para automação de certificados, usa-se o **cert-manager** (emite/renova via Let's Encrypt).

## Controllers populares

| Controller | Notas |
|------------|-------|
| **ingress-nginx** | mais comum, mantido pela comunidade K8s |
| **Traefik** | dinâmico, dashboard, bom com Docker/K8s |
| **HAProxy** | alta performance |
| **Contour** | usa Envoy por baixo |
| **cloud (ALB/GCE)** | controllers nativos de cloud |

## Ingress vs Gateway API (tendência — pode aparecer)

A **Gateway API** é a evolução do Ingress, mais expressiva e extensível:

- Separa papéis: `GatewayClass` (infra), `Gateway` (instância), `HTTPRoute`/`TCPRoute` (regras)
- Suporta L4 e L7, tráfego por peso (canary), multi-tenant
- É um projeto guiado pelo SIG-Network, destinado a suceder o Ingress a longo prazo

> 📝 **KCNA Exam:** saiba que **Gateway API** é o sucessor moderno do Ingress (role-oriented). Não precisa de detalhes profundos.

## Fluxo completo (mental model)

```
1. Você instala um Ingress Controller (ex.: ingress-nginx) → ele cria 1 Service LoadBalancer
2. DNS aponta shop.example.com → IP do LB
3. Você cria o recurso Ingress com as regras
4. O controller lê o Ingress e configura o roteamento interno
5. Request chega no LB → controller → Service correto → Pod
```

## Pegadinhas comuns

- **"Ingress sozinho roteia tráfego"** → ❌ precisa de um Ingress Controller instalado.
- **"Ingress faz balanceamento L4"** → ❌ é L7 (HTTP/HTTPS). Para L4 use Service.
- **"Ingress substitui Service"** → ❌ ele roteia **para** Services; ambos coexistem.
- **"Cada Ingress precisa de um LoadBalancer próprio"** → ❌ o ganho é consolidar vários serviços num só ponto de entrada.

## Próximo

→ [07-service-mesh.md](07-service-mesh.md)
