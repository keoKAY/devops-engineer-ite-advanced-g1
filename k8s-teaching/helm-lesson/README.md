## HELM NOTE 
```bash 
helm create nginx-chart 
tree nginx-chart # explore its files , directory 


# helm , use values.yaml to render the kubernetes manifest 
helm template nginx-chart 

helm install nginx-release nginx-chart 
# after you edit the value file 
helm upgrade nginx-release nginx-chart --install # reactjs 
# rollback -> move to version 1 
helm history nginx-release 
helm rollback nginx-release 1 
helm uninstall nginx-release # to uninstall your release 
```