GG Service is enabled in a shared location in PHX - namely compartment `cloud-engineering-shared / GoldenGate`.  Engineers can create connections and run GoldenGate, but not create Deployment instances.  The Deployments have been pre-created within the compartment, enabled for external access, and are set up to automatically shut down at night and on weekends.  Any engineer is able to start a service so that work can be performed.

## Roles

GG Service has 4 roles, all of which are currently assigned to the `cloud-engineering-domain-users` group, which all engineers are automatically members of.  This means that aside from being unable to create or delete GG Deployments, engineers can log in as their SSO users and run GoldenGate.
 
## Connections

Create Connection objects in the shared compartment, and then assign them to the shared service instance.  

## Streaming Analytics

TBD - V2

## Data Transforms

TBD 

## Admin Client

Documented here:

[Admin Client](https://docs.oracle.com/en-us/iaas/goldengate/doc/using-admin-client.html)