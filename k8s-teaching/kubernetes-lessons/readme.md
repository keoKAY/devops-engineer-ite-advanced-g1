## NOTE 
> Kubenretes lesson for ITE 

```bash
kubectl logs pod-name 
kubectl describe deploy/postgres-dpl
kubectl get svc 
kubectl get cm # to find the configmap 
kubectl describe cm/cm-name # to view configmap 
```


### Secrets 
default -> base64 encoder 



- Instead of you using declarative , imperative is faster. 
```bash
kubectl create secret generic \
    postgres-secret-2 \
    --from-literal=POSTGRES_PASSWORD='pass12345' \
    --from-literal=POSTGRES_USER='admin-postgres' 

# update the existing secrets 
kubectl create secret generic postgres-secret-2 \
  --from-literal=POSTGRES_USERNAME=admin \
  --from-literal=POSTGRES_PASSWORD=newpassword \
  --dry-run=client -o yaml | kubectl apply -f -

# Viewing the encoding secret as original value 
kubectl get secret postgres-secret-2 \
    -n default \
    -o json | jq '.data | map_values(@base64d)'
```

- Pulling private images , or images from private repo. 
```bash

kubectl create secret docker-registry dockerhub-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=dockerhub-username \
  --docker-password="dockerhub-token" \
  --docker-email=dockerhub-email


# using github container registry 
docker pull ghcr.io/zoeistad/nginx-demo:v1.0.0

kubectl create secret docker-registry ghcr-secret \
--docker-server=ghcr.io \
--docker-username=username \
--docker-password="your-github-token"


# cluster-wide events 
kubectl get events 
# kubectl describe deploy/name 
```
- helm related
```bash
helm create demo-chart 
```