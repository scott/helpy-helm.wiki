Microk8s is a "Low-ops, minimal production Kubernetes, for devs, cloud, clusters, workstations, Edge and IoT."  It is perfect for standing up a quick cluster for either testing or production purposes.

```
sudo snap install microk8s --classic
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
sudo microk8s config > ~/.kube/config
```

If you are like me, you may want to change the CLI commands to be a little more manageable with the following aliases:

```
echo "alias kubectl='microk8s kubectl'" >> ~/.bashrc
alias "helm='microk8s helm3'" >> ~/.bashrc
source ~/.bashrc
```

Enable services in Microk8s that we'll need

```
microk8s enable helm3
microk8s enable dns
```

Next we will enable services in MicroK8s and install the helm chart for Helpy.  This will bootstrap a Helpy cluster complete with a database installed in the cluster.  

```
helm repo add helpyio https://scott.github.io/helpy-helm/
helm repo update
helm install release helpyio/helpy
```

