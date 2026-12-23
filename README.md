# kind lab: Kubernetes local

Laboratório para experimentar Kubernetes na própria máquina com o [kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker). O cluster tem 1 control-plane e 2 workers, e serve uma página estática em nginx exposta na porta **8080**.

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Estrutura

| Arquivo | Para que serve |
|---|---|
| `config.yaml` | Configuração do cluster kind: nós e mapeamento de porta 8080 → 30080 |
| `Dockerfile` | Imagem nginx com a página do lab |
| `index.html` | Página servida pelo nginx |
| `manifests/deployment.yaml` | Deployment `hello-kind-lab` com 2 réplicas e readiness probe |
| `manifests/service.yaml` | Service NodePort na porta 30080 |

## Do zero ao Pod

Rode os comandos na pasta do lab:

```bash
# 1. Criar o cluster com 1 control-plane, 2 workers e a porta 8080
kind create cluster --config config.yaml

# 2. Gerar a imagem com a página
docker build -t kind-lab:local .

# 3. Carregar a imagem nos nós do cluster
kind load docker-image kind-lab:local --name kind-lab

# 4. Aplicar o Deployment e o Service
kubectl apply -f manifests/

# 5. Ver os Pods
kubectl get pods

# 6. Testar a página
curl http://localhost:8080
```

Pelo navegador, abra `http://localhost:8080` na própria máquina ou `http://<IP da máquina>:8080` de outro computador da rede.

> A imagem não vem de um registry: o passo 3 copia a imagem local para dentro dos nós, e o Deployment usa `imagePullPolicy: IfNotPresent` para aproveitá-la. Sem esse passo, os Pods ficam em `ErrImagePull`.

## O caminho até o Pod

```
Navegador ──► :8080 da máquina ──► :30080 do nó kind ──► Service (NodePort) ──► Pod nginx
```

1. **Navegador**: pede a página na porta 8080 da máquina.
2. **Nó do kind**: o Docker leva a 8080 até a porta 30080 do nó, como define o `config.yaml`.
3. **Service**: escuta na NodePort 30080 e escolhe um Pod pronto.
4. **Pod**: roda o nginx que responde com a página.

Esse é o caminho de quem está fora do cluster. Um Pod lá dentro pula as duas primeiras etapas e chama o Service direto pelo nome (`http://hello-kind-lab`).

## Atualizar a página

Depois de editar o `index.html`, gere e carregue a imagem de novo e reinicie o Deployment:

```bash
docker build -t kind-lab:local .
kind load docker-image kind-lab:local --name kind-lab
kubectl rollout restart deployment/hello-kind-lab
```

## Acesso pela rede

O `config.yaml` usa `listenAddress: "0.0.0.0"`, então a porta 8080 aceita conexões de qualquer máquina da rede. Para limitar à própria máquina, troque por `"127.0.0.1"`. Essa mudança exige recriar o cluster.

## Comandos úteis

```bash
kubectl get pods -o wide                 # em qual nó cada Pod está
kubectl get svc hello-kind-lab           # ver o Service
kubectl describe pod <nome-do-pod>       # investigar um Pod com problema
kubectl logs deployment/hello-kind-lab   # logs do nginx
kubectl scale deployment/hello-kind-lab --replicas=4
```

## Remover o lab

```bash
kind delete cluster --name kind-lab
```
