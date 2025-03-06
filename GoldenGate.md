GG Service is enabled in a shared location in PHX - namely compartment `cloud-engineering-shared / GoldenGate`.  Engineers can create connections and run GoldenGate, but not create Deployment instances.  The Deployments have been pre-created within the compartment, enabled for external access, and are set up to automatically shut down at night and on weekends.  Any engineer is able to start a service so that work can be performed.

## Roles / Permissions

GG Service has 4 roles, all of which are currently assigned to the `cloud-engineering-domain-users` group, which all engineers are automatically members of.  This means that aside from being unable to create or delete GG Deployments, engineers can log in as their SSO users and run GoldenGate. 

Engineers are able to start GG Deployments, as they auto-stop each night (Phoenix time). If there is a need for 24/7 or alternate uptime, please notify the admins.

## Logins

Each deployment except GGSA is tied to IAM, which means you can log in with SSO.  The GG Streaming Analytics deployment uses `ggsa` and a password located here: [vault pwd](https://cloud.oracle.com/security/kms/vaults/ocid1.vault.oc1.phx.eftvgpwqaaa2i.abyhqljscurjhoweqfyeuzk7guidx6hesvfrn6gh65flmgpm3o7zafckc7qq/secrets/ocid1.vaultsecret.oc1.phx.amaaaaaabv6267ia6iyt4inp4dbgnyqypsa63lclbissqx3ahojucvvylt7a?region=us-phoenix-1)
 
## Connections

Create Connection objects in the shared compartment, and then assign them to the shared service instance.  

**NOTE - use Shared Endpoint instead of dedicated**

## Streaming Analytics

TBD 

## Data Transforms

TBD 

## Admin Client

Documented here:

[Admin Client](https://docs.oracle.com/en-us/iaas/goldengate/doc/using-admin-client.html)