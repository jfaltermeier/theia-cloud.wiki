It is possible to run and test Theia.Cloud with Minikube. 

Download and install Minikube from https://minikube.sigs.k8s.io/docs/start/

After installation run\ 
`minikube start --addons=ingress --vm=true --memory=8192 --cpus=6 --disk-size=75g`\
to create a cluster for our needs