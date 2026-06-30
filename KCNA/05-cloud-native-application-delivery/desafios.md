# Desafios — Domínio 5

Responda sem consultar. Gabarito no final.

## A. Perguntas estilo prova

**1.** Qual a diferença entre Continuous **Delivery** e Continuous **Deployment**?

- a) Não há diferença
- b) Delivery tem aprovação manual antes da produção; Deployment é totalmente automático
- c) Deployment tem aprovação manual; Delivery é automático
- d) Delivery é só para apps stateless

---

**2.** No GitOps, a **fonte da verdade** do estado desejado é:

- a) o etcd
- b) o pipeline de CI
- c) o repositório Git
- d) o registry de imagens

---

**3.** Quantos e quais são os princípios do **OpenGitOps**?

- a) 3: Build, Test, Deploy
- b) 4: Declarative; Versioned & Immutable; Pulled Automatically; Continuously Reconciled
- c) 5: os mesmos da CNCF
- d) 2: Push e Pull

---

**4.** A principal vantagem de **segurança** do modelo pull-based sobre o push-based é:

- a) é mais rápido
- b) as credenciais do cluster não precisam ser expostas a um CI externo
- c) não precisa de Git
- d) dispensa testes

---

**5.** O agente de GitOps detecta que alguém alterou o cluster manualmente (drift). O que acontece em um setup com self-heal?

- a) o agente envia um email e ignora
- b) o agente reverte para o estado do Git
- c) o cluster trava
- d) o Git é atualizado com a mudança manual

---

**6.** Qual ferramenta usa o CRD **Application** e tem UI web rica?

- a) Flux
- b) Argo CD
- c) Helm
- d) Kustomize

---

**7.** No Argo CD, a opção `prune: true` faz:

- a) criar recursos novos
- b) remover do cluster recursos que foram apagados do Git
- c) pausar a sincronização
- d) limpar logs

---

**8.** Em Helm, a **instância instalada** de um chart no cluster chama-se:

- a) chart
- b) values
- c) release
- d) repository

---

**9.** O que o Helm 3 **removeu** em relação ao Helm 2 (por questões de segurança)?

- a) os charts
- b) o Tiller
- c) o values.yaml
- d) os repositórios

---

**10.** Kustomize se baseia em:

- a) templates Go com values
- b) base + overlays (patches), sem templates
- c) Tiller
- d) CRDs do Argo

---

**11.** Qual ferramenta de customização já vem **embutida no kubectl**?

- a) Helm
- b) Kustomize
- c) Argo CD
- d) Flux

---

**12.** Em um fluxo CI/CD + GitOps, quem normalmente faz o **deploy** no cluster?

- a) o pipeline de CI via kubectl
- b) o agente GitOps (Argo CD/Flux) puxando do Git
- c) o desenvolvedor manualmente
- d) o registry de imagens

---

## B. Tarefas livres

**T1.** Instale o Argo CD, crie uma Application com `selfHeal: true` e prove que um `kubectl scale` manual é revertido. (Veja `labs/lab-07`.)

**T2.** Desenhe (em texto) um pipeline completo: do push do dev até o Pod novo rodando, separando claramente CI, ponte e CD (pull).

**T3.** Crie um chart Helm mínimo (`helm create`), mude `replicaCount` via `--set`, instale, faça `upgrade` e `rollback`.

**T4.** Monte um Kustomize com `base/` e overlays `dev/` (1 réplica) e `prod/` (4 réplicas + image tag fixa). Renderize ambos com `kubectl kustomize`.

**T5.** Explique em 2 frases por que `kubectl edit` em produção é um anti-padrão sob GitOps.

## C. Cite de cabeça

- CI × CD (Delivery × Deployment):
- 4 princípios do OpenGitOps:
- Push × Pull (quem inicia, onde ficam credenciais):
- Argo CD × Flux (uma diferença):
- Helm: chart × release × values:
- Helm × Kustomize (mecanismo de cada um):

---

## ✅ Gabarito A

| # | Resp. | Porquê |
|---|-------|--------|
| 1 | **b** | Delivery = gate manual; Deployment = automático até prod |
| 2 | **c** | Git é a fonte da verdade |
| 3 | **b** | 4 princípios do OpenGitOps |
| 4 | **b** | credenciais do cluster não saem dele (pull) |
| 5 | **b** | self-heal reverte para o Git |
| 6 | **b** | Argo CD: CRD Application + UI |
| 7 | **b** | prune remove o que sumiu do Git |
| 8 | **c** | release = instância do chart |
| 9 | **b** | Helm 3 removeu o Tiller |
| 10| **b** | base + overlays, sem templates |
| 11| **b** | Kustomize (`kubectl apply -k`) |
| 12| **b** | o agente GitOps (pull) faz o deploy |
