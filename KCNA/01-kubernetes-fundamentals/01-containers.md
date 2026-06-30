# 1. Containers

## Resumo executivo

Container é um processo isolado pelo **kernel do Linux** usando duas tecnologias principais:

- **Namespaces** → isolam o que o processo **vê** (PID, rede, mount, user, etc.)
- **cgroups** (control groups) → limitam o que o processo **consome** (CPU, RAM, IO)

Diferente de VM, container **não tem kernel próprio** — todos compartilham o kernel do host. Por isso é leve (MB ao invés de GB) e sobe em segundos.

## VM vs Container

```
┌─────────────────────────────┐    ┌────────────────────────────┐
│ App A │ App B │ App C       │    │ App A │ App B │ App C      │
├───────┴───────┴─────────────┤    ├───────┼───────┼────────────┤
│ Bin/Libs A│B│C              │    │ Bin/A │ Bin/B │ Bin/C      │
├───────────────────────────-─┤    ├───────┴───────┴────────────┤
│ Guest OS A│B│C (com kernel) │    │ Container Engine            │
├─────────────────────────────┤    ├────────────────────────────┤
│ Hypervisor                  │    │ Kernel do Host             │
├─────────────────────────────┤    ├────────────────────────────┤
│ Hardware                    │    │ Hardware                   │
└─────────────────────────────┘    └────────────────────────────┘
        VMs                              Containers
```

Trade-off importante: VM dá **isolamento mais forte** (kernel separado), container dá **densidade e velocidade**.

## Namespaces do Linux (não confundir com namespaces do K8s)

| Namespace | O que isola |
|-----------|-------------|
| `pid`     | árvore de processos (o init do container é PID 1) |
| `net`     | interfaces de rede, rotas, firewall |
| `mnt`     | pontos de montagem (filesystem visto pelo processo) |
| `uts`     | hostname e domain name |
| `ipc`     | filas de mensagens, semáforos |
| `user`    | mapping de UIDs/GIDs (root no container ≠ root no host) |
| `cgroup`  | visão dos cgroups |
| `time` (mais recente) | clock |

> 📝 **KCNA Exam:** namespaces do Linux são pré-requisito para entender containers. O exame não pede você a listar todos, mas pode aparecer "qual feature do kernel Linux isola X?".

## Imagem vs Container

- **Imagem** → template imutável, em camadas (layers). Identificada por nome + tag (ex.: `nginx:1.27`) ou digest SHA256.
- **Container** → instância em execução da imagem, com uma camada de escrita por cima (copy-on-write).

```
docker pull nginx:1.27     # baixa a imagem
docker run -d nginx:1.27   # cria um container a partir dela
```

Imagens seguem o padrão **OCI Image Spec**, definido pela Open Container Initiative — por isso são portáveis entre Docker, containerd, CRI-O, podman, etc.

## OCI — Open Container Initiative

Padrão aberto que define **três especificações**:

1. **Image Spec** — formato da imagem (layers, manifest, config)
2. **Runtime Spec** — como o runtime executa o container (config.json, lifecycle)
3. **Distribution Spec** — protocolo para push/pull em registries

A existência da OCI é o motivo pelo qual o Kubernetes pode trocar Docker por containerd ou CRI-O sem quebrar suas imagens.

## Docker — terminologia rápida

| Termo | Definição curta |
|-------|-----------------|
| `Dockerfile`       | receita de como construir uma imagem |
| `docker build`     | cria imagem a partir do Dockerfile |
| `docker image`     | gerencia imagens locais |
| `docker container` | gerencia containers |
| `docker run`       | cria + inicia container |
| `docker exec`      | executa comando dentro de container já rodando |
| `docker logs`      | imprime stdout/stderr |
| `docker network`   | gerencia redes virtuais |
| `docker volume`    | gerencia volumes |
| Registry (ex.: Docker Hub, ECR) | repositório de imagens |

## Multi-stage build (boa prática, cai como contexto)

```dockerfile
# stage 1: builder
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go build -o /out/app

# stage 2: imagem final, minúscula
FROM gcr.io/distroless/base-debian12
COPY --from=builder /out/app /app
ENTRYPOINT ["/app"]
```

Resultado: imagem final só com o binário, sem toolchain. Menos superfície de ataque, deploy mais rápido.

## Pegadinhas comuns

- **"Container roda um SO completo"** → ❌ ele roda processos sobre o kernel do host
- **"Imagem = container"** → ❌ imagem é template; container é instância
- **"Container precisa de Docker"** → ❌ Docker é uma das implementações; o K8s nem usa mais Docker como runtime por padrão
- **"Containers são seguros porque isolados"** → ⚠️ isolamento é **menor** que VM; por isso temos KCSA, gVisor, Kata Containers, etc.

## Próximo passo

→ [02-arquitetura-k8s.md](02-arquitetura-k8s.md) — agora que sabemos o que é container, vamos ver como o K8s orquestra um monte deles.
