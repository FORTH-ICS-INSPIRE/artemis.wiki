We deployed successfully artemis on a microk8s instance in Ubuntu 18 LTS. To install it yourself you can follow this steps:

### 1. Download and install microk8s and helm
```
snap install microk8s --classic
snap install helm --classic
```

### 2. Start microk8s
```
microk8s.start
```

### 3. Enable the kubernetes dashboard, storage, dns
```
microk8s.enable dashboard storage dns
```

### 4. Install artemis helm-chart by running (*IMPORTANT*: add your vailues in other/example-values.yaml)
```
helm repo add artemis https://forth-ics-inspire.github.io/artemis
helm install -f other/example-values.yaml artemis
```
### 5. Login to kubernets dashboard at 
```
http://127.0.0.1:8080/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy
```
with token from
```
microk8s.kubectl -n kube-system describe secret $(microk8s.kubectl -n kube-system get secret | awk '/^kubernetes-dashboard-token-/{print $1}') | awk '$1=="token:"{print $2}'
```
### 6. Find nginx cluster IP from 
```
http://127.0.0.1:8080/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/service?namespace=default
```
### 7. Visit artemis at the cluster IP with https