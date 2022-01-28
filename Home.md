# About

Theia.Cloud's goal is to allow users to easily start workspaces for their users. 

Currently the project is in a very early phase, meaning lots of prototyping and drastic change is going on. 

See [[Next steps|Next Steps]] for what is next on the agenda. 

# Initial Setup Theia.Cloud

1. Set up your [[Kubernetes Environment|Kubernetes Setup]]
2. Configure [[Keycloak|Keycloak Config]]
3. Create a new namespace and switch to it:\
`kubectl create namespace theiacloud`\
`kubectl config set-context --current --namespace=theiacloud`
4. The repository contains some demo files at `demo/k8s/demo-k8s-yaml/*`.\
In the `coffee-template-spec.yaml` you have to adjust the hostname to fit your cluster (have a look at your KeyCloak hostname for reference)\
In `configmap-oauth2proxy-keycloak.yaml` adjust the `oidc_issuer_url` to your KeyCloak, the `client_secret` to the secret you noted while creating the theia-cloud client in Keycloak, `cookie_secret` to a new generated value, as well as `cookie_domains` and `whitelist_domains`
5. Install custom resource definitions:\
`kubectl apply -f k8s/operator-k8s-yaml/template-spec-resource.yaml`\
`kubectl apply -f k8s/operator-k8s-yaml/workspace-spec-resource.yaml`
6. Install sample template and configmaps:\
`kubectl apply -f demo/k8s/demo-k8s-yaml/coffee-template-spec.yaml`\
`kubectl apply -f demo/k8s/demo-k8s-yaml/configmap-oauth2proxy-keycloak.yaml`\
`kubectl apply -f demo/k8s/demo-k8s-yaml/configmap-htmlpage.yaml`
7. Adjust the `user`s in `coffee-workspace-*.yaml`-files in `demo/k8s/demo-k8s-yaml/` to have an email-address of a user you want to test with.
8. Launch the Theia.Cloud Operator from your IDE (in Eclipse you may use the `Main with Logging` or `Main` launch configs)
9. Finally apply a sample workspace to start it `kubectl apply -f demo/k8s/demo-k8s-yaml/coffee-workspace-1.yaml`
10. Check the Ingress in the `theiacloud` namespace to find the workspace URL

# Architecture

[[Operator|Operator Overview]]