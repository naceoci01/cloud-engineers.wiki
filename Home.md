Welcome to the cloud-engineers wiki!

The *NACEOCI01* tenancy is reserved for engineers in Jay Heglar's (formerly Vinay) org.  This is a lab environment, and is not for use with customer data.  

**Please read this entire page before proceeding, as there are important details. Additional topics are separated into separate pages.**

**If you are looking for ANY SHARED Service (ExaCS, Data Science, Etc), [CLICK HERE!](#shared-services).**

**If you are looking for help connecting to OCI private resources, [CLICK HERE!](#networking-and-external-access).**

## Onboarding via SSO

The tenancy has an Identity Domain called `cloud-engineering-domain`, in which all users are enabled for login via SSO.  Upon first login, you will be in the correct group, called `cloud-engineering-domain-users`, which gives you limited permission within the tenancy.

**There is (currently) an cron-based script that creates both compartments and quota policies for new users, so you must wait up to an 30 min for your compartment and quota policies to be created.**

## Types of Login

SSO Login is required for console access.  Multi-Factor Auth is disabled, as SSO covers this.

API Keys, Auth tokens, and Customer Secret Keys (S3) are also allowed for your user account.  Remember that these keys should be well-protected. 

Email Delivery (SMTP) passwords are also available.

## General Guidelines
The following general guidelines should be adhered to.  Please read over these prior to creating resources:

1) BYOL Only - For any service offering a BYOL or license-included SKU, *NEVER* choose License-Included.  The functionality is the same, so chooe BYOL for the lower price.
2) Cost - Our cost center pays for everything we spin up.  Do not spin up environments the stay running indefinitely.  The smallest possible OCPU count, storage, etc.  Also if it is a new or limited resource, please ask in the channel, as we may need to add limits, permissions, bidgets, etc.
4) Tagging / Naming - Please make sure names make sense.  Calling things "test" or "demo" with no additional context makes things hard to find.  If you are creating things in multiple regions, add a region code in the name.  ie `instance-phx`.
5) Nightly Shutdown - Most services will allow the tenancy admins to perform nightly shutdown using the Schedule tags that get applied.  Please respect these tags and do not change anything to 24/7 unless there is a reason.  If you come in and find your DB or VMs shut down after creating, simply start them back up.
6) Regions - We are supporting multiple regions.  Please create your resources correctly (Names, IP CIDR) based on what is needed.  In order to use cross-region networking and in order to have shutdown tags work properly, this matters.
7) Policies - creation of policies is restricted throughout most of the tenancy.  It is possible to create a policy in your compartment, but only in support of Dynamic Groups.  If another policy statement is necessary, contact us.  
8) Dynamic Groups - These can be created as needed, but only within the `cloud-engineering-domain`.  If Dynamic Groups are not in use, they may be deleted.
9) Quotas - We have compartment quotas implemented per engineer compartment.  These are automatically allocated when you compartment is created.  More on quotas [here](#compartments-and-quota). 

## Regions and CIDR Ranges

In order to allow Dynamic Routing Gateway and connections to ExaCS and between regions, we are asking that engineers use /24 for any VCN you create.  DO NOT use a /16 default size or default CIDR range for your VCN.  The following are required if you plan to conenct to the DRG:

| Region  | Code |     VCN CIDR      |
| :------ | :--: | :---------------: |
| Phoenix | PHX  |    11.X.Y.0/24    |
| Ashburn | IAD  |    10.X.Y.0/24    |
| Mumbai  | BOM  |    12.X.Y.0/24    |
| Chicago | ORD  |    13.X.Y.0/24    |

## Choosing a CIDR

To choose an appropriate X and Y value that is not taken already, and then attach to the DRG so that your CIDR is in the list.

To see the list of attached VCNs and choose a free /24 range, click this link:
[DRG PHX](https://cloud.oracle.com/networking/drgs/ocid1.drg.oc1.phx.aaaaaaaauqqutjxczld3g675nu3hk4ojgwk2ke6cmrbtbo7unpzhmwxprgta/drg-route-table/ocid1.drgroutetable.oc1.phx.aaaaaaaa37z3navbozoorjig3v2xwfj5gyxeujy63xxkyvp5anriviokqltq?region=us-phoenix-1)

And then click "Get all Route Rules" - scroll through and choose an appropriate X and Y that is not taken in order to create your VCN.  

If you need more resources than what is allotted within a single region, please reach out to the Slack Channel and we will work with you.  

## Compartments and Quota

Each engineer will use a compartment under `root / cloud-engineering`.  Each compartment will be named as your email without @oracle.com.  Put your resources there.  Each compartment will be granted a resource quota and will be limited in the types of resources to create.

Upon first SSO login, please wait until your compartment is created - do not attempt to create yourself.  

As part of compartment creation your compartment has quotas on creation of resources.  Resources that are limited or expensive are available, but follow the shared approach.  This means that the administrators create and set up these resources, and make them available to you.

The quotas may change over time, but here is a summary of what to expect, per engineer:
- A limited number of OCPUs / Memory of specific Instance types
- (2) VCNs per region
- A limited number of OCPUs and Storage for Autonomous DBs
- 1024GB and 8OCPU for BaseDB
- 4096GB Block Storage
- 100GB of NoSQL tables
- (1) FSS Mount and (1) Filesystem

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
- OKE Clusters
  - Managed or Virtual
- OCI Functions
- Autonomous DB Serverless
  - AJD, APEX, ADW, ATP
- NoSQL Tables
- Object Storage
- Block Storage 
- FSS File Systems
- OCI DNS
- API Gateway
- AI
  - Vision (with custom projects)
  - Speech
  - Document Understanding
  - Text
- Cloud Shell / Developer
- Events / Metrics / Alarms
- Email Delivery
- Logging Analytics
- Generative AI Endpoints (Chicago)

** We do not support creating GenAI clusters, as they are in high demand, and not allocated to our tenancy.

## Shared Services

The following shared services exist.  We do this as some resources would be difficult to maintain in different compartments, or if it is a limited resource:

**NOTE - These are in PHX region unless noted otherwise.**

* **ExaCS and Autonomous Dedicated** - Compartment in `root / cloud-engineering-shared / ExaCS`.  See [ExaCS and ADB-D](./ExaCS-or-ADB-Dedicated.md) and [ADB-D External Access](./External-Access-To-ADB-Dedicated.md)
* **OCI Vault** - these are located in each region (Ashburn, Phoenix, Mumbai) in compartment `cloud-engineering-shared`.  See [Shared Vault](./Shared-Vault)
* **Oracle Integration Cloud (OIC)** - Single shared instance in PHX within compartment `cloud-engineering-shared / OIC`.  See [Integration Cloud](./Oracle-Integration) for Visual Builder, Process, and File Serveer details.
* **Oracle Analytics Cloud (OIC)** - Single shared instance in PHX within compartment `cloud-engineering-shared / OAC`.  See [Analytics Cloud](./Oracle-Analytics-Cloud)
* **GoldenGate** - Shared GoldenGate Deployments for Oracle, MySQL, Data Transforms, and Streaming Analytics all within compartment `cloud-engineering-shared / GoldenGate`.  See [GoldenGate](./GoldenGate)
* **Visual Builder Studio** - Tenancy root PHX - see [Studio](./Visual-Builder)
* **Oracle Digital Assistant** - Compartment `cloud-engineering-shared / ODA`.  See [Digital Assistant](./Digital-Assistant)
* **Data Science** - Compartment is `cloud-engineering-shared / DataScience`.  See [Using Data Science](./Data-Science)
* **MySQL / Heatwave** - Compartment is `cloud-engineering-shared / MySQL`.  See [Using MySQL](./Heatwave)
* **Postgres** - Compartment is `cloud-engineering-shared / Postgres`.  See [Using Postgres](./Postgres)
* **OpenSearch** - Compartment is `cloud-engineering-shared / OpenSearch`.  See [Using OpenSearch](./OpenSearch)

Where created, these will have policy access granted to engineers to operate within these resources in a limited manner. 

## Networking and External Access

Within this tenancy, engineers are encouraged to follow best practices around security and avoid using public subnets unless absolutely necessary.  Also, many of our shared resources are on private subnets only, so accessing them needs to occur via DRG-connected VCNs.  The following 2 links should be helpful:

[Connecting your VCN to the Shared Dynamic Routing Gateway](./Dynamic-Routing-Gateway)

[Accessing your private resources (VMs, DBs) from outside the tenancy (ie, your laptop)](./External-Access)

## Audit and Logging

OCI Audit has been enabled for Logging Analytics for each region.  See [Logging Analytics](./Logging-Analytics) for more details and examples.  

Audit data can also be queried directly via OCI Logging -> Audit