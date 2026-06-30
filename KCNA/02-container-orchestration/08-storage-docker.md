# 8. Storage no Docker (base para entender o K8s)

## Resumo executivo

Antes de Volumes do Kubernetes, vale entender como o **Docker** lida com armazenamento — porque os conceitos (camadas, copy-on-write, volumes) reaparecem no K8s.

Ideia central: **o filesystem de um container é efêmero**. Se você grava dentro do container e ele morre, **os dados somem**. Para persistir, use **volumes**.

> 📝 **KCNA Exam:** "dados gravados no container são perdidos quando ele é removido" é afirmação-chave. Volumes resolvem isso.

## Camadas de imagem e copy-on-write

Uma imagem Docker é uma pilha de **camadas read-only**. Ao iniciar um container, o Docker adiciona uma **camada de escrita** fina por cima:

```
┌─────────────────────────────┐
│ Container layer (R/W)       │  ← gravações vão aqui, some com o container
├─────────────────────────────┤
│ Image layer N (R/O)         │  ┐
│ Image layer 2 (R/O)         │  ├─ compartilhadas entre containers
│ Image layer 1 (base) (R/O)  │  ┘
└─────────────────────────────┘
```

- **Copy-on-write**: ao modificar um arquivo de camada read-only, ele é **copiado** para a camada de escrita antes da alteração.
- Várias instâncias da mesma imagem **compartilham** as camadas read-only → economia de disco.

## Storage drivers do Docker

O componente que gerencia essas camadas. Exemplos: **overlay2** (padrão moderno no Linux), aufs, btrfs, zfs, devicemapper.

> Não precisa decorar drivers para o KCNA — só saber que existe uma camada que gerencia as layers.

## Persistência: as 3 formas no Docker

| Tipo | Onde fica | Gerenciado por |
|------|-----------|----------------|
| **Volume** | área dedicada do Docker (`/var/lib/docker/volumes/`) | Docker (recomendado) |
| **Bind mount** | caminho qualquer do host | você |
| **tmpfs** | memória RAM (some no restart) | host |

```bash
docker volume create dados
docker run -v dados:/var/lib/mysql mysql        # volume nomeado
docker run -v /opt/app:/app nginx               # bind mount
docker run --tmpfs /tmp nginx                   # tmpfs
```

- **Volume** é a forma idiomática: independente do ciclo de vida do container, fácil de backup, portável.
- **Bind mount** acopla ao layout do host (bom para dev).

## Volume Driver Plugins

O Docker permite **plugins** que mandam o volume para storage externo (não só disco local):

| Plugin | Backend |
|--------|---------|
| `local` | disco do host (padrão) |
| `rexray`, `portworx` | block storage de nuvem |
| NFS, GlusterFS, etc. | storage de rede |

Isso prenuncia o que no Kubernetes vira o **CSI** (Container Storage Interface) — uma forma padronizada de plugar qualquer storage.

> 📝 **KCNA Exam:** a ideia "plugin de storage padronizado" no Docker (volume drivers) corresponde ao **CSI** no K8s.

## Ponte para o Kubernetes

| Conceito Docker | Equivalente Kubernetes |
|-----------------|------------------------|
| volume driver | **CSI driver** |
| `-v dados:/path` | **Volume** no Pod |
| volume nomeado persistente | **PersistentVolume (PV)** |
| "quero um volume de 5Gi" | **PersistentVolumeClaim (PVC)** |
| provisionamento automático | **StorageClass** |

## Pegadinhas comuns

- **"Dados no container persistem após remoção"** → ❌ a camada de escrita morre com o container.
- **"Bind mount e volume são a mesma coisa"** → ⚠️ volume é gerenciado pelo Docker; bind mount aponta para caminho arbitrário do host.
- **"Camada de escrita é compartilhada entre containers"** → ❌ cada container tem a sua; o read-only é que é compartilhado.

## Próximo

→ [09-storage-k8s.md](09-storage-k8s.md)
