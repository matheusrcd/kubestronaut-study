# 8. Kustomize

## Resumo executivo

**Kustomize** customiza manifests Kubernetes **sem templates** — você parte de uma **base** comum e aplica **overlays** (patches) por ambiente. Já vem **embutido no `kubectl`** (`kubectl apply -k`).

```
base/  (manifests comuns)
  └── overlays/
        ├── dev/      (patch: 1 réplica, image dev)
        ├── staging/  (patch: 2 réplicas)
        └── prod/     (patch: 5 réplicas, recursos maiores)
```

> 📝 **KCNA Exam:** Kustomize = **base + overlays**, sem templating, nativo no kubectl (`-k`). Contraste com Helm (templates).

## Estrutura típica

```
myapp/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── replicas-patch.yaml
```

### base/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

### overlays/prod/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
namePrefix: prod-
commonLabels:
  env: prod
replicas:
  - name: web
    count: 5
patches:
  - path: replicas-patch.yaml
    target: { kind: Deployment, name: web }
images:
  - name: nginx
    newTag: "1.27"
```

## Aplicar

```bash
kubectl apply -k overlays/prod          # aplica o overlay de prod
kubectl kustomize overlays/prod         # só renderiza (mostra o YAML final)
```

## Recursos do Kustomize

| Recurso | Função |
|---------|--------|
| `resources` | lista de manifests/bases a incluir |
| `namePrefix` / `nameSuffix` | prefixa/sufixa nomes (ex.: `prod-web`) |
| `commonLabels` / `commonAnnotations` | injeta labels/annotations em tudo |
| `images` | troca image/tag sem editar o manifest |
| `replicas` | ajusta réplicas |
| `patches` (strategic/JSON6902) | modifica campos específicos |
| `configMapGenerator` / `secretGenerator` | gera ConfigMaps/Secrets (com hash no nome) |

> 💡 `configMapGenerator` adiciona um **hash** ao nome do ConfigMap; quando o conteúdo muda, o nome muda e força o rollout dos Pods que o usam. Truque elegante para "reload em mudança de config".

## Kustomize vs Helm (resumo)

| | Kustomize | Helm |
|--|-----------|------|
| Mecanismo | overlays/patches | templates + values |
| Templating | **não** (YAML puro) | sim (Go templates) |
| Lógica condicional | limitada | rica (if/range/funcs) |
| Distribuição de pacotes | fraca | forte (charts/repos) |
| No kubectl | **sim** (`-k`) | não (binário separado) |
| Curva de aprendizado | menor | maior |

Quando usar:
- **Kustomize**: variações simples entre ambientes, sem querer templates.
- **Helm**: empacotar/distribuir apps complexas, lógica condicional, dependências.
- Dá para **combinar** (Helm gera a base, Kustomize faz o patch final — Argo CD/Flux suportam ambos).

## Pegadinhas comuns

- **"Kustomize usa templates como o Helm"** → ❌ é YAML puro com patches, **sem templating**.
- **"Preciso instalar o Kustomize à parte"** → ⚠️ ele já vem no `kubectl` (`-k`); o binário standalone é opcional.
- **"Kustomize gera releases versionadas"** → ❌ isso é Helm; Kustomize só monta o YAML final.

## Fim do Domínio 5 — confira

- [x] CI (build/test) × CD (Delivery com gate / Deployment automático)
- [x] GitOps: Git como fonte da verdade + reconciliação contínua
- [x] 4 princípios OpenGitOps: Declarative, Versioned/Immutable, Pulled Automatically, Continuously Reconciled
- [x] Push (CI externo) × Pull (agente interno, mais seguro)
- [x] Argo CD (CRD Application, UI) × Flux (CRDs/toolkit)
- [x] Helm (chart/release/values, sem Tiller no v3) × Kustomize (base/overlays, nativo no kubectl)

🎉 **Você cobriu os 5 domínios da KCNA!** Vá para [simulados/](../simulados/README.md).
