## Installation Steps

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

### 4. Install artemis helm-chart by running (**IMPORTANT**: add your values like other/example-values.yaml)
Initialize:
```
helm init
```
Add the artemis helm repo:
```
helm repo add artemis https://forth-ics-inspire.github.io/artemis
```
Check that the repo is present:
```
helm search -r 'artemis/*'
```
Check that the response is sth like this (the chart name is important):
```
artemis/artemis-chart   x.y.z       latest      ARTEMIS helm chart for deploying on kubernetes.
```
Finally install the artemis helm chart:
```
helm install -f other/example-values.yaml artemis/artemis-chart
```
*Note that you can also point helm to your local artemis-chart folder (e.g., if you are testing an in-branch release)*
```
helm install -f other/example-values.yaml <path_to_artemis-chart>
```
Note that you can delete releases on demand, just:
```
# find the release you want
helm list
helm delete <release_name>
``` 
### 5. Login to kubernetes dashboard at 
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

## Customization of Kubernetes Deployment

When you install ARTEMIS's helm chart you need to provide some values in a .yalm file (for example see `other/example-values.yaml`):

```
hasuraSecret   # Alphanumeric string that is used as the super-secret of hasura
jwtSecret      # Secret used for the JWT authentication
flaskSecret    # Secret used for the session id's generation
passwordSalt   # Password salt for the frontend database
privKey        # Private key for the HTTPS certificate
certificate    # HTTPS certificate
```
In the docker-compose approach we have a `.env` file that you can change the default behavior of the application. Other than the secrets above you can define other values as well. The structure of the file needs to be similar as the one located in `artemis-chart/values.yaml`. The values have different naming method but the functionality is similar as the ones defined in the environment variables guide.

Then you can install ARTEMIS's helm chart with your custom values with:
```
helm install -f example-values.yaml artemis
```