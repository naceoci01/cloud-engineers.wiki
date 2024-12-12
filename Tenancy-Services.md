# Available Services

This is an overview of what is available to all users within the tenancy

## OCI Vault

Shared Vault located directly inside of `cloud-engineering-shared` compartment.  Create keys and secrets in this vault.  You can still use this vault and switch compartment to your own, so that your keys and secrets are located in your compartment, even though the vault is in the shared location.

Please use *Software* as the key type as there is a hard limit on Hardware keys.

## Oracle Integration Cloud (OIC)

Nolan to document.

## Logging Analytics

Logging Analytics and Service Connector is running in the tenancy root for Audit.

Also enabled within ExaCS compartment for both VCN Flow log analysis and for ExaCS-related server logs

To use within a user compartment, do the following:
- Go to Logging Analytics -> Log Groups
- Create a Log Group in YOUR compartment
- Enable Logging for any OCI resource or service or enabled Management Agents on VM instances with LA Plugin
- Create a Connector Hub 

