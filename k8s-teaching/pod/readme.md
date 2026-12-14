## NOTE for kubernetes pods 

- imperative : fast and quick 
```bash
# this will create nginx pod 
kubectl run my-nginx --image=nginx:latest 
kubectl get pod -o wide 
curl pod-ip:80


# create service to point to pod 
kubectl expose pod my-nginx \
    --port=80 \
    --target-port=80 \
    --type=NodePort 

kubectl get svc 

kubectl delete pod/my-nginx
kubectl delete svc/my-nginx

# For working with declarative 
kubectl apply -f filename.yaml 
kubectl apply -f . # apply all yaml file in current directory 

kubectl delete -f filename.yaml 
kubectl delete -f . 



# basic deployment demo 
kubectl get ingress 
kubectl describe ingress ingress-name


# scale imperative
kubectl scale deployment/react-deploy --replicas=3
kubectl get rs 
kubectl get pod 

kubectl describe ingress ingress-name 
kubectl logs -f pod-name 
```