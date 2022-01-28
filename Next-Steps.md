* Review and refactor the existing TemplateAddedHandler and WorkspaceAddedHandler. The goal is to move reuseable code in helper classes and to clearly separate between common code and code that is specific to one of our chosen technologies (e.g oauth-proxy, keycloak). Clients should be able to write their own handler exchanging some of those technologies with their choices and should still be able to reuse lots of the code base.
* Deploy Operator to Cluster as well (we need to take create a proper service account with just the necessary rights)
* Sample Service (and Website using this service) that is responsible for creating/deleting the custom workspace resource definitions in the cluster
* Review Kubernetes Security Best Practices early
* Deploy to GKE (don't just implement against Minikube)
* React and patching/deletion of workspaces/templates. Currently we only handle addition. 
* Check how we could use lets encrypt/cert-manager