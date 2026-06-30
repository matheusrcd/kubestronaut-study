# Ambiente local de estudo

Para fazer os labs hands-on você precisa de um cluster K8s rodando localmente.

- **Opção recomendada**: [setup-kind.md](setup-kind.md) — leve, rápido, multi-node fácil
- **Alternativas**:
  - `minikube` — clássico, roda em VM ou driver Docker
  - `k3d` — k3s dentro do Docker, ainda mais leve
  - `Docker Desktop` — toggle `Enable Kubernetes` em Preferences

Qualquer um serve. A diferença prática é que `kind` é o que a maioria dos cursos da KodeKloud, da própria CNCF e dos labs da KillerCoda usam.
