# 8. SIGs — Special Interest Groups

## Resumo executivo

O desenvolvimento do Kubernetes é organizado em **SIGs (Special Interest Groups)** — grupos da comunidade, cada um responsável por uma **área** do projeto (rede, storage, scheduling, etc.). Eles são a estrutura que faz um projeto gigante e distribuído funcionar.

```
Comunidade Kubernetes
 ├── SIG Network        (rede, Services, Ingress, Gateway API)
 ├── SIG Storage        (PV, PVC, CSI)
 ├── SIG Node           (kubelet, runtime, CRI)
 ├── SIG Scheduling     (kube-scheduler)
 ├── SIG Auth           (RBAC, autenticação, segurança de acesso)
 ├── SIG API Machinery  (api-server, etcd, CRDs)
 └── ... (muitos outros)
```

> 📝 **KCNA Exam:** saber que **SIGs organizam o desenvolvimento por área** e reconhecer alguns nomes (Network, Storage, Node, Scheduling, Auth, API Machinery).

## O que um SIG faz

- É **dono** de uma parte do código e das decisões daquela área.
- Revisa e aprova **KEPs** relacionados.
- Tem reuniões públicas regulares, mailing list e canal no Slack.
- Tem **chairs** (líderes) e **tech leads**.

## Tipos de grupo na comunidade

| Grupo | Papel |
|-------|-------|
| **SIG** (Special Interest Group) | dono permanente de uma área (Network, Storage…) |
| **Working Group (WG)** | temporário, foca um problema transversal a vários SIGs |
| **Subproject** | parte específica dentro de um SIG |
| **Committee** | grupos com responsabilidades específicas (ex.: Steering, Code of Conduct, Security Response) |

> ❗ **SIG ≠ WG.** SIG é permanente e dono de área; Working Group é temporário e transversal.

## SIGs que vale reconhecer

| SIG | Cuida de… |
|-----|-----------|
| **SIG API Machinery** | api-server, registro de API, CRDs, etcd |
| **SIG Node** | kubelet, CRI, runtimes, gestão de Pods no node |
| **SIG Network** | Services, DNS, Ingress, Gateway API, NetworkPolicy |
| **SIG Storage** | Volumes, PV/PVC, CSI |
| **SIG Scheduling** | kube-scheduler, prioridades, preempção |
| **SIG Auth** | RBAC, autenticação, autorização, políticas de segurança |
| **SIG Cluster Lifecycle** | kubeadm, criação/upgrade de clusters |
| **SIG CLI** | kubectl, kustomize |
| **SIG Apps** | Deployments, StatefulSets, workloads |
| **SIG Release** | processo de release do K8s |
| **SIG Docs** | documentação |
| **SIG Architecture** | consistência e princípios de design |

## Estrutura de liderança maior

| Órgão | Papel |
|-------|-------|
| **Steering Committee** | governança geral do projeto Kubernetes (não técnica de feature) |
| **SIGs** | desenvolvimento técnico por área |
| **Code of Conduct Committee** | conduta da comunidade |
| **Security Response Committee** | trata vulnerabilidades (CVEs) |

> 💡 Não confundir com a **CNCF TOC** (que governa todos os projetos da CNCF). O **Steering Committee** é específico do Kubernetes; a **TOC** é da CNCF como um todo.

## Como participar (comunidade)

- Reuniões e notas públicas no GitHub (`kubernetes/community`).
- Slack (`kubernetes.slack.com`), cada SIG tem canal.
- Mailing lists e calendário público.
- Bom caminho para virar contribuidor / Kubestronaut ativo.

## Pegadinhas comuns

- **"SIG e Working Group são a mesma coisa"** → ❌ SIG é permanente/dono de área; WG é temporário/transversal.
- **"A TOC desenvolve features do Kubernetes"** → ❌ isso são os SIGs; a TOC governa projetos da CNCF.
- **"SIGs são órgãos da CNCF"** → ⚠️ são da comunidade Kubernetes; a CNCF hospeda o projeto.

## Próximo

→ [09-open-standards.md](09-open-standards.md)
