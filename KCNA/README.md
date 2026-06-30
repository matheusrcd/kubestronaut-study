# KCNA — Kubernetes and Cloud-Native Associate

> Guia mestre de estudo. Comece por aqui sempre que sentar para estudar.

## 🎯 O exame em uma página

| Item | Detalhe |
|------|---------|
| **Sigla**        | KCNA |
| **Nome**         | Kubernetes and Cloud Native Associate |
| **Mantenedor**   | CNCF / Linux Foundation |
| **Formato**      | 60 perguntas de múltipla escolha, online, com proctor |
| **Duração**      | 90 minutos |
| **Nota mínima**  | 75% |
| **Validade**     | 2 anos |
| **Pré-requisito**| Nenhum (é o entry point da trilha Kubestronaut) |
| **Preço**        | USD 250 (frequentemente em promo por USD 175 ou menos) |
| **Idioma**       | Inglês |

> ⚠️ KCNA **não** é prova prática. É **múltipla escolha**. O foco é em entender conceitos, distinguir recursos parecidos e conhecer o ecossistema CNCF.

## 📊 Domínios oficiais (e peso na prova)

| # | Domínio | Peso | Pasta |
|---|---------|-----:|-------|
| 1 | **Kubernetes Fundamentals**         | **46%** | [01-kubernetes-fundamentals/](01-kubernetes-fundamentals/) |
| 2 | **Container Orchestration**         | **22%** | [02-container-orchestration/](02-container-orchestration/) |
| 3 | **Cloud Native Architecture**       | **16%** | [03-cloud-native-architecture/](03-cloud-native-architecture/) |
| 4 | **Cloud Native Observability**      | **8%**  | [04-cloud-native-observability/](04-cloud-native-observability/) |
| 5 | **Cloud Native Application Delivery** | **8%**  | [05-cloud-native-application-delivery/](05-cloud-native-application-delivery/) |

> 📝 **Estratégia:** dominar 1 e 2 já garante praticamente 68% dos pontos — é onde a maior parte do tempo de estudo deve ir.

## 🗂 Mapa do repositório

```
KCNA/
├── README.md                       ← este arquivo
├── 00-plano-de-estudo.md           ← cronograma e checklist
├── 01-kubernetes-fundamentals/     ← 46% da prova
│   ├── README.md
│   ├── 01-containers.md
│   ├── 02-arquitetura-k8s.md
│   ├── 03-cri-runtimes.md
│   ├── 04-pods-replicasets-deployments.md
│   ├── 05-scheduling.md
│   ├── 06-namespaces.md
│   ├── 07-imperativo-vs-declarativo.md
│   ├── labs/                       ← prática hands-on
│   └── desafios.md                 ← perguntas estilo prova
├── 02-container-orchestration/     ← 22%
├── 03-cloud-native-architecture/   ← 16%
├── 04-cloud-native-observability/  ← 8%
├── 05-cloud-native-application-delivery/ ← 8%
├── cheatsheets/                    ← kubectl, YAML, glossário
├── ambiente/                       ← setup kind + ferramentas
├── recursos/                       ← links, blueprint, leituras
└── simulados/                      ← anotações de mocks
```

## 📚 Como esse material está organizado

**Camada estática (markdown numerado):** notas conceituais por tópico, sempre com:
- Resumo executivo no topo
- Diagrama mental (texto) quando ajudar
- Bloco `> 📝 KCNA Exam` destacando o que costuma cair
- "Pegadinhas" comuns na prova

**Camada dinâmica (labs/ e desafios.md):**
- **Labs:** roteiros passo a passo para executar num cluster local (kind/minikube)
- **Desafios:** perguntas estilo prova + tarefas livres ("faça X sem olhar a doc")

## 🚀 Fluxo de estudo recomendado

1. Leia [00-plano-de-estudo.md](00-plano-de-estudo.md) para escolher seu ritmo
2. Configure o ambiente local seguindo [ambiente/setup-kind.md](ambiente/setup-kind.md)
3. Para cada domínio, na ordem:
   1. Ler todas as notas teóricas (pasta numerada)
   2. Executar os labs da pasta `labs/`
   3. Responder o `desafios.md` sem consultar
   4. Conferir, revisar erros, anotar dúvidas
4. Quando os 5 domínios estiverem cobertos, ir para [simulados/](simulados/)
5. Última semana: revisar [cheatsheets/](cheatsheets/) todo dia

## 🔗 Recursos oficiais

- [Página oficial do exame (CNCF)](https://www.cncf.io/training/certification/kcna/)
- [Curriculum oficial (PDF)](https://github.com/cncf/curriculum)
- [Candidate Handbook](https://docs.linuxfoundation.org/tc-docs/certification/lf-handbook2)
- [CNCF Landscape](https://landscape.cncf.io/)

Mais links em [recursos/links-uteis.md](recursos/links-uteis.md).
