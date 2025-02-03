OAC has been enabled in the shared compartment `cloud-engineering-shared / OAC` ONLY.  

## Roles

OAC has a tiered Role structure, outlined here:

![OAC Roles](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acabi/img/approlehier_ac.jpg)

All users in the `cloud-engineering-domain-users` group have access with the default role of ServiceUser, which grants the ability to access OAC and perform any actions that DV Authors and BI Authors can do.  Additionally, all cloud engineers can start an idle instance of OAC directly from the OCI Console.

Upon request, users can be added to the additional group called `cloud-engineering-oacadmin-users`, which gives access to the OAC Role `ServiceAdministrator` (All Permissions).