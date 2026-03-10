# k8sdemo
Work in Progress

# Overview
This demo showcases Kubernetes for local demonstration and test use cases.

# Requirements
- Kubernetes 
- brew install argocd

# OargoCD setup
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl port-forward svc/argocd-server -n argocd 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd account update-password


argocd app create restaurant-app2 \
  --repo https://github.com/freemanpdwork/restaurant-edge-demo.git \
  --path apps \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace restaurant2 

# argoCD demo 
argocd app create restaurant-app3 \                  
  --repo https://github.com/freemanpdwork/restaurant-edge-demo.git \
  --path apps \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace restaurant3

argocd app sync restaurant-app3

# kubernetes dashboard
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard
kubectl apply -f dashboard-adminuser.yaml
kubectl apply -f dashboard-clusterrolebinding.yaml
kubectl -n kubernetes-dashboard create token admin-user

# kubernetes Demo
kubectl proxy
kubectl -n kubernetes-dashboard create token admin-user

# App demo 
kubectl port-forward -n restaurant svc/restaurant-web 8181:80

# kyverno setup 
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
kubectl create namespace kyverno
helm install kyverno kyverno/kyverno -n kyverno
kubectl apply -f policies/require-resources.yaml
kubectl apply -f policies/disallow-latest.yaml

kubectl get pods -n kyverno
kubectl get clusterpolicies

# kyverno Demo
kubectl create deployment hello-world --image=k8s.gcr.io/echoserver:1.4



