Welcome to the cloud-engineers wiki!

## Onboarding and Login Tips
The *NACEOCI01* tenancy is reserved for engineers in Vinay's org.  This is a lab environment, and is not for use with customer data.  To get access, [email](mailto:orasenatdpltintegration01_us@oracle.com) or [#integration01_tenancy_collaboration](https://sales-tech-div.slack.com/archives/C01SPKENK1C) the admins and we will create or activate your account.

Your account will be based on SSO login, and require you to set up a second factor.  If this becomes broken for you, we can reset factors by contacting us on slack.

# Onboarding SSO
The tenancy has an Identity Domain called `cloud-engineering-domain`, in which all users are enabled for login via SSO.  Upon first login, you will be in the correct group, called `cloud-engineering-domain-users`, which gives you limited permission within the tenancy.

There is (currently) an hourly script that creates both compartments and quota policies for new users, so you must wait up to an hour for your compartment and quota policies to be created.

## General Guidelines
The following general guidelines should be adhered to.  Please read over these prior to creating resources:

1) BYOL Only - For any service offering a BYOL or license-included SKU, *NEVER* choose License-Included.  The functionality is the same, so chooe BYOL for the lower price.
2) Cost - Our cost center pays for everything we spin up.  Do not spin up environments the stay running indefinitely.  The smallest possible OCPU count, storage, etc.  Also if it is a new or limited resource, please ask in the channel, as we may need to add limits, permissions, bidgets, etc.
4) Tagging / Naming - Please make sure names make sense.  Calling things "test" or "demo" with no additional context makes things hard to find.
5) Nightly Shutdown - Most services will allow the tenancy admins to perform nightly shutdown using the Schedule tags that get applied.  Please respect these tags and do not change anything to 24/7 unless there is a reason.  If you come in and find your DB or VMs shut down after creating, simply start them back up.
6) Regions - We are supporting multiple regions.  Please create your resources correctly (Names, IP CIDR) based on what is needed.  In order to use cross-region networking and in order to have shutdiwn tags work properly, this matters.

## Regions

The tenancy supports the following regions:
- Phoenix - PHX (Home)
- Ashburn - IAD
- Mumbai - BOM
- Chicago (GenAI)

## Compartments to use

Each engineer will use a compartment under `root / cloud-engineering`.  Put your resources there.  Each compartment will be granted a resource quota and will be limited in the types of resources to create.

## IP CIDR Ranges

In order to allow Dynamic Routing Gateway and connections to ExaCS and between regions, we are asking that engineers use /24 for any VCN you create.  DO NOT use a /16 default size or default CIDR range for your VCN.  The following are required if you plan to conenct to the DRG:

| Region            | VCN CIDR    |
| :---------------- | :---------: |
| Phoenix           | 11.X.Y.0/24 |
| Ashburn           | 10.X.Y.0/24 |
| Mumbai            | 12.X.Y.0/24 |

### Choosing a CIDR

We will publish a list of connected DRG CIDR blocks, so chooses an appropriate X and Y value that is not taken already, and then attach to the DRG so that your CIDR is in the list.

More details TBD

## Engineer Services Available

Generally, this tenancy supports many of the core OCI services within engineer compartments, but feel free to ask on the channel if there are questions.  Please create resources only in your compartment.  All Engineer resources are located under the cloud-engineering compartment.
 
- IAM
  - Dynamic Groups
  - Policies
  - API Keys / CLI / Rest / Python API
- VMs (Standard)
  - Run Commands
  - Cloud Agent
  - OS Management Hub
  - Stack Monitoring
- Virtual Cloud Networks
- Object Storage
- Block Storage 
- FSS File Systems
- Cloud Shell
- Events / Metrics / Alarms
- Email Delivery
- Logging Analytics

** We do not support creating GenAI clusters, as they are in high demand, and not allocated to our tenancy.


## Shared Services

The following shared services exist.  We do this as some resources would be difficult to maintain in different compartments, or if it is a limited resource:

* ExaCS and Autonomous Dedicated - these are located ONLY in Phoenix in `root / cloud-engineering-shared / ExaCS`
* Vault - these are located in each region (Ashburn, Phoenix, Mumbai) in `root / cloud-engineering-shared`
* Oracle Integration Cloud (OIC) - Single shared instance in PHX within `root / cloud-engineering-shared / OIC`
* Visual Builder Studio - Tenancy root PHX

Where created, these will have policy access granted to engineers to operate within these resources in a limited manner.

