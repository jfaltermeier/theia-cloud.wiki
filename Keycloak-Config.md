Based on https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/#keycloak-oidc-auth-provider since we are using OAuth2-Proxy

1. Log in to Keycloak Admin Console
2. Create a new Realm called `TheiaCloud`
3. Create new client in your Keycloak realm with Access Type 'confidental', Client protocol 'openid-connect' and Valid Redirect URIs `https://<url-where-a-workspace-will-run>/oauth2/callback`. The Valid redirect URIs may be adjusted later if it is still unclear what to enter here. You may enter `*` **however this should not be used in a production environment**
4. Take note of the Secret in the credential tab of the client
5. Create a mapper with Mapper Type 'Group Membership' and Token Claim Name 'groups'.
6. Create a mapper with Mapper Type 'Audience' and Included Client Audience and Included Custom Audience set to your client name.
7. Create users in your Realm. Make sure that they have an Email Address set and that it is verified