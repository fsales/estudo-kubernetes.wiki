# Estudo Kubernetes

* [Instalação](Instalação-Kubectl-Minikube)

## Implantação 

* Iniciar minikube
 ```sh
minikube start
```

* Verificar status minikube

```sh
minikube status
```

* Criação 

```sh
kubectl create -f {nome_pasta} ou {nome_arquivo.yaml}
```

* Remover 

```sh
kubectl delete -f {nome_pasta} ou {nome_arquivo.yaml}
```

* Listar secret 

```sh
kubectl get secret  
```

* Listar deployment 

```sh
kubectl get deployment  
```

* Listar volumes 

```sh
kubectl get pvc  
```

* Listar pods 

```sh
kubectl get pods  
```

* Listar services

```sh
kubectl get services
```

* Logs

```sh
kubectl logs {nome_pod}  
```

* Aplicar modificações

```sh
kubectl apply {diretorio}/{nome_arquivo.yaml}
```
* Lista URL pod minikube

```sh
minikube service {nome_service} --url
```

* Lista addons
```sh
minikube addons list
```

* Habilitar addons
```sh
minikube addons enable {nome_addons}
```

* Dashboard
```sh
minikube dashboard
```

* Criar namespace
```sh
kubectl create namespace {nome-namespace}
```

* Listar namespace
```sh
kubectl get namespace
```