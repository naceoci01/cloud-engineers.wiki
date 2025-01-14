# Shared ExaCS and Autonomous Dedicated (ADB-D)
These services both exist in the tenancy as a way for us to utilize dedicated resources and save on costs of using serverless Autonomous and DBaaS.  We have set these services up in such a way that engineers can use them.

All Infrastructure and VM Clusters exist in Phoenix only, in the compartment called `(root) / cloud-engineering-shared / ExaCS `.  The VCN that all shared clusters utilizes is attached to a Dynamic Routing Gateway, and this document will describe how to connect to this DRG from any other VCN in the region.

## Clusters and Versions

All in compartment `cloud-engineering-shared / exacs`.  For ExaCS the administrators have created DB Homes and will update them from time to time.  If you require an additional home or temporary VM access, please post a note to the Slack Channel

| Version | Region | Product | Cluster Name                                | SCAN Name                                           |
| :------ | :----- | :------ | :------------------------------------------ | :-------------------------------------------------- |
| 23ai    | PHX    | ExaCS   | cloud-engineering-ExaCS-PHX-AD1-VMC-01-23ai | exacs-phx1-5dhbj-scan.client.exacsvcn.oraclevcn.com |
| 19c     | PHX    | ExaCS   | cloud-engineering-ExaCS-PHX-AD1-VMC-02-19c  | exacs-phx2-nlqwo-scan.client.exacsvcn.oraclevcn.com |
| 23ai    | PHX    | ADB-D   | cloud-engineering-ADBD-PHX-AD1-23ai         | host-p5ssd-scan.client.exacsvcn.oraclevcn.com       |
| 19c     | PHX    | ADB-D   | cloud-engineering-ADBD-PHX-AD1-19c          | host-zrvck-scan.client.exacsvcn.oraclevcn.com       |

## Diagram of Compartment, VCN, Infra, Clusters, Connections

TBD

## Using APEX or SQLDevWeb on ADB-Dedicated

You can use APEX or SDW on and Autonomous Dedicated instance.  In order to do that, we need to go through a load balancer to get to the private addresses for the Autonomous VM Clusters.  This is set up for you already.  Use the following links to access the ORDS landing pages for each of the Autonomous VM Clusters, and then populate your DB Name and proceed.  You are also able to get the APEX or SDW URL into your clipboard, and paste in the hostname part from below.

[ADB-Dedicated 19c - cloud-engineering-ADBD-PHX-AD1-19c](https://adb19c.oci-naceoci01.com/ords/_/landing)
[ADB-Dedicated 23ai - cloud-engineering-ADBD-PHX-AD1-23ai](https://adb23ai.oci-naceoci01.com/ords/_/landing)

### Screen Shots

Load Balancer Landing Page:

![ADBD LB Landing Page](images/ADBD-LoadBalancer.png)

Obtain the actual DB Name (Not display):

![ADBD Obtain DB Name](images/ADBD-DBName.png)

Select Tool using the DB name:

![ADBD Select Tool](images/ADBD-UseName.png)

Sign in using your ADMIN credentials:

![ADBD Sign In](images/ADBD-SignIn.png)

Select additional Tools using top menu:

![ADBD Additional Tool](images/ADBD-SelectTool.png)

# Setup

The following section shows how to link your VCN to ExaCS for private access from applications and workloads you are building.

## Pre-requisite 1 - DRG Attachment

In order to access databases from VMs in your VCN, you must attach your VCN to a shared Dynamic Routing Gateway, located in each region:
- PHX - `cloud-engineering-shared / CloudEngineering-DRG-PHX`
- IAD - `cloud-engineering-shared / CloudEngineering-DRG-IAD`
- BOM - `cloud-engineering-shared / CloudEngineering-DRG-BOM`

![VCN Before](images/VCN-Before-Attach.png)

![Attach](images/VCN-Select-DRG.png)

## Pre-requsisite 2 - VCN DNS Resolver

You should use the ExaCS VCN private DNS view in your VNC, as shown here:

![VCN Before](images/ExaCS-VCN-DNS.png)

![View Compartment](images/ExaCS-Select-View-Comp.png)

![View Select](images/ExaCS-Select-DNS-View.png)

Once this is done, `nslookup` works from VMs in your VCN.  The example below is an ADB-D SCAN Address being lookup up from a compute VM in an engineer compartment.

```
[opc@instance-osmh ~]$ nslookup host-zrvck-scan.client.exacsvcn.oraclevcn.com
Server:         169.254.169.254
Address:        169.254.169.254#53

Non-authoritative answer:
Name:   host-zrvck-scan.client.exacsvcn.oraclevcn.com
Address: 172.17.100.130
Name:   host-zrvck-scan.client.exacsvcn.oraclevcn.com
Address: 172.17.100.44
Name:   host-zrvck-scan.client.exacsvcn.oraclevcn.com
Address: 172.17.100.83
** server can't find host-zrvck-scan.client.exacsvcn.oraclevcn.com: NXDOMAIN
```

## Pre-requisite 3 - VCN Routing to DRG

Once the DRG is attached to your VCN, route traffic destined to the Client Subnet of ExaCS, which is *172.17.100.0/24*.

This requires a Route Rule in any Route table within your VCN that needs access.  Typically this is your private subnet where an application tier would live, or a database tier containing other DB instances.

![VM Cluster](images/ExaCS-Route-Table.png)

## Pre-requisite 4 - Egress

This requirement is to allow outbound traffic from your VCN to ExaCS subnet.  If you already have Egress to all IPs (VCN default), then there is no action here.

![VM Cluster](images/ExaCS-Open-Egress.png)

Otherwise, use either a Security List or VCN to establish Egress to *172.17.100.0/24*

## Connection Test

```bash
[opc@instance-osmh ~]$ sqlplus admin@(DESCRIPTION=(CONNECT_TIMEOUT=120)(RETRY_COUNT=20)(RETRY_DELAY=3)(TRANSPORT_CONNECT_TIMEOUT=3)(ADDRESS_LIST=(LOAD_BALANCE=ON)(ADDRESS=(PROTOCOL=TCP)(HOST=host-zrvck-scan.client.exacsvcn.oraclevcn.com)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME=CT5MYJ8N6BD7KHCZ_low.atp.oraclecloud.com)))

SQL*Plus: Release 23.0.0.0.0 - for Oracle Cloud and Engineered Systems on Wed Dec 18 20:07:32 2024
Version 23.6.0.24.10

Copyright (c) 1982, 2024, Oracle.  All rights reserved.

Enter password: 
Last Successful login time: Tue Dec 17 2024 00:48:15 +00:00

Connected to:
Oracle Database 19c EE Extreme Perf Release 19.0.0.0.0 - Production
Version 19.25.0.1.0

SQL>
```

# Creation of ExaCS Database
Create an ExaCS DB within one of the existing ExaCS VM Clusters.  We recommend using your initials as part of the database name.  Also note the SCAN name and IP addresses for the chosen DB Cluster.  

## Use of Autonomous Recovery Service

ARS is configured within the tenancy.  It can be enabled for ExaCS databases.  Please choose the Bronze policy to save on cost.


# Creation of ADB Database

TBD

## Using Database Management

DB Management is available for any database on ExaCS or ADB-D.  Please only use Full Management if needed.  We have created a Private Endpoint for DBM, so please do not try to create one yourself.


## ADB Free Option

Per the [announcement](https://blogs.oracle.com/database/post/introducing-autonomous-database-for-developers) of Free ADB-D instances, this can be set up as an option.  Simply select an ACD without Data Guard.

![ADB-Free](images/ADB-Free-Developers.png)
