We deployed successfully artemis on a microk8s instance in Ubuntu 18 LTS. To install it yourself you can follow this steps:

### 1. Download and install microk8s and kompose
```
snap install microk8s --classic
curl -L https://github.com/kubernetes/kompose/releases/download/v1.18.0/kompose-linux-amd64 -o kompose
chmod +x kompose
sudo mv ./kompose /usr/local/bin/kompose
```

### 2. Start microk8s
```
microk8s.start
```

### 3. Enable the kubernetes dashboard
```
microk8s.enable dashboard
```

### 4. Generate the .yaml file for kubernetes
```
cd path/to/artemis/directory
./k8s.sh
```
### 5. Deploy artemis on kubernetes (you can use kubectl on other kubernetes deployments the same way like minikube, etc)
```
microk8s.kubectl create -f k8s.yaml
```
### 6. Login to kubernets dashboard at 
```
http://127.0.0.1:8080/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy
```
with token from
```
microk8s.kubectl -n kube-system describe secret $(microk8s.kubectl -n kube-system get secret | awk '/^kubernetes-dashboard-token-/{print $1}') | awk '$1=="token:"{print $2}'
```
### 7. Find nginx cluster IP from 
```
http://127.0.0.1:8080/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/service?namespace=default
```
### 8. Visit artemis at the cluster IP with https