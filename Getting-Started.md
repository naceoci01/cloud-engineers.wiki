Welcome to the cloud-engineers wiki!

## Onboarding and Login Tips
This tenancy is reserved for engineers in Vinay's org.  This is a lab environment, and is not for use with customer data.  To get access, [email](mailto:orasenatdpltintegration01_us@oracle.com) or [#integration01_tenancy_collaboration](https://sales-tech-div.slack.com/archives/C01SPKENK1C) the admins and we will create or activate your account.

Your account will be based on SSO login, and require you to set up a second factor.  If this becomes broken for you, we can reset factors by contacting us.

## General Guidelines
The following general guidelines should be adhered to.  Please read over these prior to creating resources:

1) BYOL Only - For any service offering a BYOL or license-included SKU, *NEVER* choose License-Included.  The functionality is the same, so chooe BYOL for the lower price.
2) Cost - Our cost center pays for everything we spin up.  Do not spin up environments the stay running indefinitely.  The smallest possible OCPU count, storage, etc.  Also if it is a new or limited resource, please ask in the channel, as we may need to add limits, permissions, bidgets, etc.
4) Tagging / Naming - Please make sure names make sense.  Calling things "test" or "demo" with no additional context makes things hard to find.
5) Nightly Shutdown - Most services will allow the tenancy admins to perform nightly shutdown using the Schedule tags that get applied.  Please respect these tags and do not change anything to 24/7 unless there is a reason.  If you come in and find your DB or VMs shut down after creating, simply start them back up.

## Compartments to use

Each engineer has their own (or can create) compartment under `root / cloud-engineering`.  Put your resources there.

### Exceptions

The following exceptions exist.  We do this as some resources would be difficult to maintain in different compartments, or if it is a limited resource:

* ExaCS and Autonomous Dedicated - these are located (Ashburn, Phoenix) in `root / cloud-engineering-shared / ExaCS`
* Vault - these are located (Ashburn, Phoenix) in `root / cloud-engineering-shared / ExaCS`

## Services Available

Generally, this tenancy supports many of the core OCI services, but feel free to ask on the channel if there are questions.  Of the limited resources, we maintain 2 ExaCS (Ashburn and Phoenix), and have specific instructions needed to get access to them.  Once configured, you can use ExaCS or ADB-D with your resources in your compartment.

** We do not support creating GenAI clusters, as they are in high demand, and not allocated to our tenancy.

