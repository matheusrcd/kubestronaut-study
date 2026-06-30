# Cheatsheet — kubectl

Referência rápida para revisão pré-prova. Comandos mais frequentes agrupados por intenção.

## Configurar contexto / cluster

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <ctx>
kubectl config set-context --current --namespace=<ns>
kubectl cluster-info
kubectl version --short
```

## Descobrir API

```bash
kubectl api-resources                       # tudo
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
kubectl api-versions
kubectl explain pod.spec.containers
kubectl explain deploy.spec.strategy --recursive
```

## Criar — imperativo

```bash
kubectl run nginx --image=nginx               # cria Pod
kubectl run nginx --image=nginx --dry-run=client -o yaml    # gera YAML

kubectl create deploy web --image=nginx --replicas=3
kubectl create namespace dev
kubectl create configmap app --from-literal=KEY=VAL
kubectl create secret generic db --from-literal=password=s3cr3t
kubectl create serviceaccount ci
kubectl create role pod-reader --verb=get,list --resource=pods
kubectl create rolebinding ci-pods --role=pod-reader --serviceaccount=default:ci
```

## Criar / atualizar — declarativo

```bash
kubectl apply -f file.yaml
kubectl apply -f ./dir/
kubectl apply -k ./overlays/dev
kubectl diff  -f file.yaml
kubectl replace -f file.yaml --force
```

## Listar / inspecionar

```bash
kubectl get pods
kubectl get pods -A                         # todos namespaces
kubectl get pods -n kube-system
kubectl get pods -o wide                    # IP, node
kubectl get pods -l app=web,tier=front
kubectl get pods --show-labels
kubectl get pod nginx -o yaml
kubectl get pod nginx -o jsonpath='{.status.podIP}'
kubectl get events --sort-by=.lastTimestamp -A
kubectl describe pod nginx
kubectl top pod
kubectl top node
```

## Editar / escalar / atualizar imagem

```bash
kubectl edit deploy web                     # abre $EDITOR
kubectl scale deploy web --replicas=5
kubectl set image deploy/web nginx=nginx:1.27
kubectl set env  deploy/web FOO=bar
kubectl set resources deploy/web -c nginx --limits=cpu=200m,memory=128Mi
kubectl annotate pod nginx note=teste
kubectl label   pod nginx env=prod --overwrite
```

## Rollout

```bash
kubectl rollout status   deploy/web
kubectl rollout history  deploy/web
kubectl rollout undo     deploy/web
kubectl rollout undo     deploy/web --to-revision=2
kubectl rollout pause    deploy/web
kubectl rollout resume   deploy/web
kubectl rollout restart  deploy/web         # recria Pods sem mudar spec
```

## Logs / exec / port-forward / cp

```bash
kubectl logs pod-name
kubectl logs deploy/web -f --tail=100
kubectl logs pod-name -c sidecar            # container específico
kubectl logs pod-name --previous            # do crash anterior

kubectl exec -it pod-name -- bash
kubectl exec pod-name -- env

kubectl port-forward pod/web 8080:80
kubectl port-forward svc/web 8080:80

kubectl cp pod-name:/etc/nginx.conf ./nginx.conf
kubectl cp ./script.sh pod-name:/tmp/
```

## Delete

```bash
kubectl delete pod nginx
kubectl delete -f file.yaml
kubectl delete pods -l app=web
kubectl delete ns dev                       # remove tudo dentro
kubectl delete pod nginx --grace-period=0 --force
```

## Debug

```bash
kubectl get pods --field-selector=status.phase=Failed
kubectl get events --field-selector=involvedObject.name=nginx
kubectl debug pod/nginx -it --image=busybox --copy-to=nginx-debug --share-processes
kubectl run tmp --image=busybox --rm -it -- sh
```

## Auth / RBAC self-check

```bash
kubectl auth can-i create deployments
kubectl auth can-i delete pods --namespace=dev
kubectl auth can-i '*' '*'
```

## Útil mas pouco lembrado

```bash
kubectl wait --for=condition=Ready pod/nginx --timeout=60s
kubectl get pod nginx -o jsonpath='{.spec.containers[*].image}'
kubectl get all -n default                  # equivale a deploy+rs+po+svc
kubectl proxy --port=8001                   # API local em http://localhost:8001
```

## Aliases que economizam muito tempo

```bash
alias k=kubectl
complete -o default -F __start_kubectl k    # autocomplete

export KUBE_EDITOR='code -w'                # ou nvim, vim
```
