There are multiple ways to encrypt traffic with SSL and Helm/Kubernetes. The method described here uses nginx-ingress and Lets Encrypt to automatically provision and deploy a cert.

1. Install nginx ingress

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install nginx-ingress ingress-nginx/ingress-nginx --set controller.publishService.enabled=true
```
2. Next install the cert-manager

```
kubectl create namespace cert-manager
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager --namespace cert-manager --version v1.2.0 --set installCRDs=true
```
