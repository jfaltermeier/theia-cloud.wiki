# Initial Setup Theia.Cloud

1. Set up your [[Kubernetes Environment|Kubernetes Setup]]
2. Configure [[Keycloak|Keycloak Config]]
3. Create a new namespace and switch to it:\
`kubectl create namespace theiacloud`\
`kubectl config set-context --current --namespace=theiacloud`
3. The repository contains some demo files at `demo/k8s/demo-k8s-yaml/*`.\
In the `coffee-template-spec.yaml` you have to adjust the hostname to fit your cluster (have a look at your KeyCloak hostname for reference)\
In `configmap-oauth2proxy-keycloak.yaml` adjust the `oidc_issuer_url` to your KeyCloak, the `client_secret` to the secret you noted while creating the theia-cloud client in Keycloak, `cookie_secret` to a new generated value, as well as `cookie_domains` and `whitelist_domains`