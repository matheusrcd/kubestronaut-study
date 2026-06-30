# 7. Helm

## Resumo executivo

**Helm** é o **gerenciador de pacotes** do Kubernetes (o "apt/yum do K8s"). Empacota um conjunto de manifests parametrizáveis em um **chart**, que você instala como uma **release**. Projeto **graduated** da CNCF.

```
Chart (template + values)  ──helm install──►  Release (instância no cluster)
```

> 📝 **KCNA Exam:** Helm = package manager; **Chart** = pacote/template; **Release** = instância instalada; **values** = parâmetros.

## Vocabulário essencial

| Termo | Significado |
|-------|-------------|
| **Chart** | o pacote: templates + valores padrão + metadados |
| **Release** | uma instalação do chart no cluster (com um nome) |
| **Values** | parâmetros que customizam o chart (`values.yaml` ou `--set`) |
| **Repository** | coleção de charts publicados (ex.: Artifact Hub, Bitnami) |
| **Template** | manifests com placeholders `{{ .Values.x }}` |

## Estrutura de um chart

```
mychart/
├── Chart.yaml          # nome, versão do chart, versão do app
├── values.yaml         # valores padrão
├── templates/          # manifests com templating Go
│   ├── deployment.yaml
│   ├── service.yaml
│   └── _helpers.tpl    # funções/labels reutilizáveis
└── charts/             # subcharts (dependências)
```

### Template com valores

```yaml
# templates/deployment.yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

```yaml
# values.yaml
replicaCount: 3
image:
  repository: nginx
  tag: "1.27"
```

## Comandos principais

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx

helm install web bitnami/nginx                      # cria release "web"
helm install web bitnami/nginx --set replicaCount=5
helm install web bitnami/nginx -f meus-values.yaml

helm list                                           # releases instaladas
helm upgrade web bitnami/nginx --set image.tag=1.28 # atualiza
helm rollback web 1                                 # volta à revisão 1
helm uninstall web                                  # remove a release
helm template web bitnami/nginx                     # renderiza sem instalar
```

> 💡 `helm template` renderiza o YAML final localmente — ótimo para inspecionar/usar em GitOps (Argo/Flux podem renderizar charts).

## Releases e revisões

- Cada `install`/`upgrade` cria uma **revisão** numerada.
- `helm rollback <release> <rev>` volta a uma revisão anterior.
- O histórico fica em **Secrets** no namespace (no Helm 3).

## Helm 2 vs Helm 3 (contexto histórico)

| | Helm 2 | Helm 3 |
|--|--------|--------|
| Componente server | **Tiller** (com permissões amplas) | **sem Tiller** (cliente fala direto com a API) |
| Segurança | problemática (Tiller god-mode) | melhor (usa RBAC do usuário) |
| Estado da release | ConfigMaps | Secrets |

> 📝 **KCNA Exam:** Helm 3 **removeu o Tiller** (era um risco de segurança). Bom saber.

## Helm vs Kustomize

| | Helm | Kustomize |
|--|------|-----------|
| Abordagem | **templates** (Go templating) + values | **overlays** (patches sobre uma base), sem templates |
| Curva | mais poderoso, mais complexo | mais simples, declarativo |
| Reuso/distribuição | charts publicáveis em repos | menos focado em distribuição |
| Embutido no kubectl | não | **sim** (`kubectl apply -k`) |

Detalhe do Kustomize em [08-kustomize.md](08-kustomize.md).

## Pegadinhas comuns

- **"Release e Chart são a mesma coisa"** → ❌ chart é o pacote; release é a instância instalada.
- **"Helm 3 usa Tiller"** → ❌ Tiller foi removido no Helm 3.
- **"Helm não serve para GitOps"** → ⚠️ serve; Argo CD/Flux renderizam charts.
- **"values.yaml é obrigatório editar"** → ❌ tem defaults; você sobrescreve só o que quer (`--set`/`-f`).

## Próximo

→ [08-kustomize.md](08-kustomize.md)
