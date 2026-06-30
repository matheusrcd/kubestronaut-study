# 5. Serverless

## Resumo executivo

**Serverless** não significa "sem servidores" — significa que **você não gerencia os servidores**. Você entrega código/funções; a plataforma cuida de provisionar, escalar (inclusive **scale-to-zero**) e cobrar **só pelo uso**.

```
Request chega ──► plataforma sobe instância ──► processa ──► sem tráfego ──► escala a ZERO
```

> 📝 **KCNA Exam:** as marcas do serverless são **scale-to-zero**, **event-driven** e **pay-per-use**.

## Características

| Traço | Significado |
|-------|-------------|
| **Sem gestão de infra** | você não provisiona/patcha servidores |
| **Scale-to-zero** | sem requests = zero instâncias = zero custo de compute |
| **Event-driven** | dispara por HTTP, mensagem, evento de storage, cron… |
| **Pay-per-use** | cobra por execução/tempo, não por máquina ligada |
| **Efêmero/stateless** | funções não guardam estado entre execuções |

## FaaS vs Serverless

- **FaaS (Function as a Service)** = subconjunto do serverless focado em **funções** curtas (AWS Lambda, Azure Functions, Google Cloud Functions).
- **Serverless** é mais amplo (inclui bancos serverless, filas, etc.).

## Serverless no Kubernetes

O K8s sozinho não é serverless (você gerencia Deployments). Projetos adicionam a camada serverless:

| Projeto | O que faz |
|---------|-----------|
| **Knative** | runtime serverless sobre K8s (o mais relevante para a prova) |
| **OpenFaaS** | FaaS simples sobre K8s |
| **Kubeless** | (descontinuado) FaaS nativo |
| **Fission** | FaaS focado em baixa latência |
| **KEDA** | autoscaling event-driven, incl. scale-to-zero |

### Knative — 2 componentes

| Componente | Função |
|------------|--------|
| **Knative Serving** | roda serviços HTTP request-driven, com **scale-to-zero** e autoscaling rápido |
| **Knative Eventing** | infraestrutura de **eventos** (sources, brokers, triggers) para arquiteturas event-driven |

> 📝 **KCNA Exam:** associe **Knative = serverless no K8s**, com Serving (HTTP/scale-to-zero) e Eventing (eventos).

## CloudEvents

Especificação CNCF para **descrever eventos** de forma padronizada (independente de fornecedor). É a "língua franca" de eventos em serverless/event-driven. Usada pelo Knative Eventing.

## Prós e contras

| Prós | Contras |
|------|---------|
| custo sob demanda | **cold start** (latência ao subir do zero) |
| escala automática | menos controle sobre o runtime |
| foco no código | difícil para cargas long-running/stateful |
| ótimo para picos esporádicos | vendor lock-in (em FaaS de nuvem) |

## Pegadinhas comuns

- **"Serverless = não há servidores"** → ❌ há; você só não os gerencia.
- **"Knative é um provedor de nuvem"** → ❌ é um projeto open source que roda sobre K8s.
- **"HPA nativo faz scale-to-zero"** → ❌ mínimo é 1; scale-to-zero vem de Knative/KEDA.
- **"Serverless serve para qualquer carga"** → ⚠️ ruim para processos stateful/long-running.

## Próximo

→ [06-cncf-graduated-incubating.md](06-cncf-graduated-incubating.md)
