# 4. Networking: Cluster, Pod, CNI e DNS

## Resumo executivo

O modelo de rede do Kubernetes tem **3 regras fundamentais**:

1. Todo **Pod** recebe seu **próprio IP** único no cluster.
2. **Pods se comunicam entre si sem NAT** — IP direto, em qualquer node.
3. **Nodes se comunicam com Pods** (e vice-versa) sem NAT.

Quem implementa isso é o **plugin CNI**. O Kubernetes define a *interface*, não a *implementação*.

> 📝 **KCNA Exam:** "cada Pod tem seu próprio IP" e "Pods se comunicam sem NAT" são afirmações clássicas de prova.

## As 4 redes de um cluster

| Rede | O que endereça | Exemplo de CIDR |
|------|----------------|-----------------|
| **Node network** | os nodes (VMs/máquinas) | `192.168.0.0/24` |
| **Pod network** | os Pods | `10.244.0.0/16` |
| **Service network** | IPs virtuais de Services (ClusterIP) | `10.96.0.0/12` |
| (externa) | LoadBalancers, Ingress | público |

> ❗ O **ClusterIP de um Service não é roteável de fora** e não pertence a nenhum Pod — é virtual, materializado pelo kube-proxy via iptables/IPVS.

## Cluster Networking — portas dos componentes

Boas de reconhecer (não precisa decorar tudo):

| Componente | Porta |
|------------|-------|
| kube-apiserver | 6443 |
| etcd (cliente) | 2379 |
| etcd (peer) | 2380 |
| kubelet | 10250 |
| kube-scheduler | 10259 |
| kube-controller-manager | 10257 |
| NodePort (faixa) | 30000–32767 |

## Pod Networking

Dentro de um Pod, **todos os containers compartilham o mesmo network namespace** — ou seja, mesmo IP, mesma interface `eth0`, mesmas portas (`localhost`).

```
Pod (IP 10.244.1.5)
 ├── container A  ── escuta :8080
 └── container B  ── chama localhost:8080  ✅
```

Por isso 2 containers no mesmo Pod **não podem usar a mesma porta**.

### O "pause container" (infra container)

Cada Pod tem um container invisível chamado **pause**, que:

- segura o network namespace do Pod
- mantém o IP estável mesmo que os containers de app reiniciem

## CNI — Container Network Interface

Especificação (padrão CNCF) que define como plugins configuram rede para containers. O kubelet chama o plugin CNI quando cria um Pod.

```
kubelet ──► CNI plugin ──► configura veth, IP, rotas para o Pod
```

### Implementações populares

| CNI | Destaques |
|-----|-----------|
| **Calico** | L3, performático, **suporta NetworkPolicy**, BGP |
| **Cilium** | baseado em **eBPF**, NetworkPolicy avançada (L7), observabilidade |
| **Flannel** | simples, overlay VXLAN, **NÃO suporta NetworkPolicy** sozinho |
| **Weave Net** | overlay, suporta NetworkPolicy |
| **AWS VPC CNI / Azure CNI** | dão IP real da VPC ao Pod (cloud-native) |

> 📝 **KCNA Exam:** associe **Cilium ↔ eBPF**, **Calico ↔ NetworkPolicy/BGP**, **Flannel ↔ simples sem NetworkPolicy**.

Config dos plugins fica em `/etc/cni/net.d/` e binários em `/opt/cni/bin/` nos nodes.

## DNS no Kubernetes — CoreDNS

O **CoreDNS** roda como Deployment em `kube-system` e dá nome aos Services e Pods.

### Padrão de nome de Service

```
<service>.<namespace>.svc.cluster.local
```

| De onde você chama | Como escrever |
|--------------------|---------------|
| mesmo namespace | `db` |
| outro namespace | `db.prod` |
| FQDN completo | `db.prod.svc.cluster.local` |

### Nome de Pod (menos usado)

```
<ip-com-tracos>.<namespace>.pod.cluster.local
# ex.: 10-244-1-5.default.pod.cluster.local
```

### Como o Pod sabe usar o CoreDNS

O kubelet injeta `/etc/resolv.conf` em cada container apontando para o **ClusterIP do Service `kube-dns`** e adiciona os domínios de busca (`search`), o que permite usar nomes curtos.

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
```

### Teste de DNS

```bash
kubectl run test --image=busybox --rm -it -- nslookup db.prod
kubectl run test --image=busybox --rm -it -- nslookup kubernetes.default
```

> 📝 **KCNA Exam:** o padrão `<svc>.<ns>.svc.cluster.local` e "qual addon faz DNS?" → **CoreDNS**. Cai bastante.

## kube-proxy — como o Service vira realidade

- Roda em cada node.
- Observa Services e Endpoints no api-server.
- Programa **iptables** (ou **IPVS**) para fazer DNAT: tráfego para o ClusterIP → escolhe um Pod backend.
- **Não está no caminho dos pacotes** (modo iptables); é só o "programador" das regras.

```
Pod ──► ClusterIP:80 ──(iptables DNAT)──► PodBackend:8080
```

## Pegadinhas comuns

- **"Pods usam NAT para se falar"** → ❌ o modelo K8s exige comunicação sem NAT entre Pods.
- **"O CNI é parte do Kubernetes core"** → ❌ é plugin externo; o K8s só define a interface.
- **"Flannel faz NetworkPolicy"** → ❌ não sozinho.
- **"ClusterIP é o IP de um Pod"** → ❌ é virtual, do Service, materializado pelo kube-proxy.
- **"kube-proxy é um proxy de aplicação"** → ❌ programa regras de rede.

## Próximo

→ [05-services.md](05-services.md)
