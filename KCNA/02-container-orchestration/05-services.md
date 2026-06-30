# 5. Services

## Resumo executivo

Pods são **efêmeros** — morrem, mudam de IP. Um **Service** dá um **endereço estável** (IP + DNS) para um conjunto de Pods, e faz **load balancing** entre eles.

O Service descobre seus Pods por **label selector** e mantém uma lista de **Endpoints** (IPs:portas dos Pods prontos).

```
Service (ClusterIP estável + DNS)
   │  selector: app=web
   ▼
[Pod web] [Pod web] [Pod web]   ← podem ir e vir; o Service abstrai
```

> 📝 **KCNA Exam:** distinguir os **tipos de Service** é quase garantido. Memorize a tabela abaixo.

## Os tipos de Service

| Tipo | Acesso | Uso típico |
|------|--------|-----------|
| **ClusterIP** (default) | só **dentro** do cluster | comunicação interna entre serviços |
| **NodePort** | abre porta em **todo node** (30000–32767) | expor para fora em dev/on-prem |
| **LoadBalancer** | provisiona **LB externo** via cloud | produção em nuvem |
| **ExternalName** | alias DNS (CNAME) para host externo | apontar para serviço fora do cluster |

Hierarquia: **LoadBalancer contém NodePort, que contém ClusterIP.** Cada um adiciona uma camada de exposição.

### ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata: { name: backend }
spec:
  type: ClusterIP
  selector: { app: backend }
  ports:
    - port: 80            # porta do Service
      targetPort: 8080    # porta no container
```

- Recebe um IP virtual interno (da Service network).
- Acessível por DNS `backend.<ns>.svc.cluster.local`.
- **Não acessível de fora do cluster.**

### NodePort

```yaml
spec:
  type: NodePort
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080     # opcional; senão sorteia em 30000-32767
```

- Abre a porta `30080` em **todos os nodes**.
- Acesso: `http://<IP-de-qualquer-node>:30080`.
- Tráfego: NodePort → ClusterIP → Pod.

> 📝 **KCNA Exam:** faixa do NodePort é **30000–32767**.

### LoadBalancer

```yaml
spec:
  type: LoadBalancer
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8080
```

- O **cloud-controller-manager** provisiona um LB do provedor (ELB, GCP LB…).
- Recebe um IP/hostname externo público.
- Em cluster sem cloud (on-prem/kind), fica `Pending` a menos que você use algo como **MetalLB**.

### ExternalName

```yaml
spec:
  type: ExternalName
  externalName: db.external.example.com
```

- **Não tem selector nem Endpoints.**
- Só cria um registro **CNAME** no DNS interno → o nome `<svc>` resolve para o host externo.
- Útil para abstrair dependências externas.

## Endpoints e EndpointSlices

- Quando você cria um Service com selector, o **Endpoints controller** cria/atualiza o objeto `Endpoints` com os IPs dos Pods **prontos** (readiness OK).
- **EndpointSlice** é a versão escalável e moderna (divide endpoints em fatias).

```bash
kubectl get endpoints backend
kubectl get endpointslices
```

> ❗ Pod **NotReady** (readiness falhando) é **removido dos Endpoints** → não recebe tráfego. Esse é o mecanismo que liga readinessProbe e Service.

## Headless Service

Service **sem ClusterIP** (`clusterIP: None`). Em vez de um IP virtual com load balancing, o DNS retorna **os IPs de todos os Pods** diretamente.

```yaml
spec:
  clusterIP: None
  selector: { app: db }
  ports: [{ port: 5432 }]
```

Uso clássico: **StatefulSets** (cada réplica precisa de identidade DNS estável, ex.: `db-0.db.prod.svc.cluster.local`).

> 📝 **KCNA Exam:** "Service sem load balancing que retorna IPs dos Pods" = **Headless**, usado com StatefulSet.

## Service vs Ingress (resumo, detalhe em [06](06-ingress.md))

| | Service (LoadBalancer/NodePort) | Ingress |
|--|--------------------------------|---------|
| Camada | L4 (TCP/UDP) | L7 (HTTP/HTTPS) |
| Roteia por host/path? | não | **sim** |
| TLS termination | não nativamente | sim |
| 1 IP para vários serviços | não (1 LB cada) | **sim** (consolida) |

## sessionAffinity

Por padrão o Service balanceia aleatoriamente. Para "grudar" um cliente no mesmo Pod:

```yaml
spec:
  sessionAffinity: ClientIP
```

## Pegadinhas comuns

- **"ClusterIP é acessível de fora"** → ❌ só interno.
- **"NodePort substitui LoadBalancer em produção na nuvem"** → ⚠️ funciona, mas LB é o idiomático; NodePort expõe portas altas em todos os nodes.
- **"ExternalName tem Endpoints"** → ❌ é só CNAME, sem selector.
- **"Headless faz load balancing"** → ❌ ele entrega todos os IPs; o cliente escolhe.
- **"Pod NotReady ainda recebe tráfego do Service"** → ❌ sai dos Endpoints.

## Próximo

→ [06-ingress.md](06-ingress.md)
