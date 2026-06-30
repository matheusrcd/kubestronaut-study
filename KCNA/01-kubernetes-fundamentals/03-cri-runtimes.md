# 3. CRI e Container Runtimes

## Resumo executivo

- **CRI** = *Container Runtime Interface*: contrato gRPC que o **kubelet** usa para falar com qualquer runtime.
- **Runtime** = quem efetivamente cria os containers (containerd, CRI-O, Docker no passado).
- **Low-level runtime** = quem mexe nos namespaces/cgroups do Linux (`runc`, `crun`, `gVisor`, `kata`).

## Camadas

```
┌────────────────────────────────────────┐
│ kubelet                                │
└────────────┬───────────────────────────┘
             │ gRPC, definido pela CRI
             ▼
┌────────────────────────────────────────┐
│ High-level runtime (containerd, CRI-O) │
└────────────┬───────────────────────────┘
             │ OCI Runtime Spec
             ▼
┌────────────────────────────────────────┐
│ Low-level runtime (runc, crun, gVisor) │
└────────────┬───────────────────────────┘
             │ syscalls
             ▼
┌────────────────────────────────────────┐
│ Kernel Linux (namespaces + cgroups)    │
└────────────────────────────────────────┘
```

> 📝 **KCNA Exam:** "qual interface o kubelet usa para falar com o runtime?" → **CRI**.

## Por que CRI existe

Antes da CRI, kubelet falava direto com Docker. Resultado:

- Acoplamento forte com Docker
- Difícil suportar outros runtimes
- Para usar containerd ou rkt, kubelet precisava de código específico

Em 2016, a CRI foi introduzida. Qualquer runtime que implemente o gRPC da CRI funciona com o kubelet.

## A "Docker shim deprecation" (versão 1.20 → remoção em 1.24)

História que cai em prova como contexto:

1. Docker **não implementava CRI nativamente**.
2. Kubernetes mantinha um adaptador chamado **dockershim** dentro do kubelet para traduzir CRI → API do Docker.
3. Manter código de outro projeto é caro → na **v1.20** (dez/2020) anunciou-se a deprecação.
4. Na **v1.24** (mai/2022) o dockershim foi **removido**.

**O que NÃO mudou:**

- Imagens construídas com `docker build` continuam funcionando (são imagens OCI).
- Docker continua sendo ótima ferramenta de **desenvolvimento local**.
- Se ainda quiser Docker como runtime, existe o projeto **cri-dockerd** mantido pela Mirantis.

**O que mudou:**

- Por padrão, clusters novos usam **containerd** ou **CRI-O**.
- Em workers, não dá mais `docker ps` para ver os containers do K8s — usa `crictl ps`.

## Runtimes mais comuns

### containerd
- Originalmente extraído do próprio Docker.
- Hoje é o runtime **padrão** na maioria das distros K8s gerenciadas (EKS, GKE, AKS, kubeadm).
- CLI de debug: `ctr` (low-level) e `crictl` (CRI).
- Projeto **graduated** na CNCF.

### CRI-O
- Criado especificamente para K8s, pela comunidade OpenShift/Red Hat.
- Leve, sem features de "container engine completo".
- Default no OpenShift.
- Projeto **incubating** na CNCF.

### Docker (legado)
- Não é mais runtime padrão.
- Para usar com K8s ≥ 1.24, precisa do **cri-dockerd**.
- Continua excelente como ferramenta dev.

### Low-level runtimes
- **runc** → implementação de referência da OCI, padrão de fato.
- **crun** → equivalente em C (mais leve, sem Go).
- **gVisor** → "userspace kernel" do Google, isola syscalls — melhor segurança, pior performance.
- **Kata Containers** → cada container roda em uma microVM. Isolamento de VM com semântica de container.

> 📝 **KCNA Exam:** decora o nome **runc** como o low-level runtime de referência.

## `crictl` — substituto do `docker ps` em nodes K8s

Comandos básicos (servem como referência mental, não precisa decorar para a prova):

```bash
crictl ps                  # lista containers
crictl images              # lista imagens
crictl logs <containerID>  # logs
crictl inspect <id>        # detalhes
crictl pull nginx:1.27     # baixa imagem
```

## Pegadinhas comuns

- **"Docker foi banido do Kubernetes"** → ❌ só o shim. Imagens Docker (OCI) continuam funcionando.
- **"CRI é só para Linux"** → ❌ existe CRI no Windows também (`containerd` no Windows Server).
- **"runc é um substituto do containerd"** → ❌ eles operam em camadas diferentes; containerd usa runc por baixo.
- **"OCI = CRI"** → ❌ OCI é padrão de imagem + runtime spec; CRI é a interface kubelet ↔ runtime.

## Próximo passo

→ [04-pods-replicasets-deployments.md](04-pods-replicasets-deployments.md) — agora os recursos que você efetivamente cria no dia a dia.
