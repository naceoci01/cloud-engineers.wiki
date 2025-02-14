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

Current as of January 2025:

![ExaCS Arch PHX](images/ExaCS-ADB-NACEOCI01-Jan%202025.png)

# Connections

We have established multiple paths to connect to databases.

1) via ExaCS Bastion (already created)
2) Load Balancers for ADB-D (for APEX / SQLDevWeb)
3) From OCI VMs using SQL*Plus, SQLcl and other tools
4) Using [SQL Tools within OCI](./Database-Management-And-Tools.md#sql-worksheet)

### Bastion 

Create a bastion session on the ExaCS Bastion:

![ExaCS VSCode](./images/ExaCS-Bastion-Session.png)

Then connect via your local shell - leve the shell open as it appears to "hang":

```bash
agregory@agregory-mac ~ % ssh -N -L 1521:172.17.100.18:1521 -p 22 ocid1.bastionsession.oc1.phx.amaaaaaabv6267iafqng2jshy5dt2aa2qliprde5wempsoijkfbsvjzwzqiq@host.bastion.us-phoenix-1.oci.oraclecloud.com
(hang)

```
Connect via SQLDev, VSCode, or other tools to your local host on 1521.  This is VSCode

![ExaCS VSCode](./images/ExaCS-VSCode-Bastion.png)

VSCode uses Oracle's SQL Developer plugin (recommended).  You can open SQLcl right from your shell:

![SQLCL via Bastion](./images/ExaCS-SQLCL.png)

### Direct OCI VM Connections

Please read over and connect to the DRG prior to continuing:

[CONNECT TO DRG!!](./Dynamic-Routing-Gateway.md)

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

Create Autonomous Container Databases or Autonomous Databases within the ExaCS compartment.  These can be connected to via your OCI VMs (See [DRG Page](./Dynamic-Routing-Gateway.md)).  

## Using Database Management

DB Management is available for any database on ExaCS or ADB-D.  Please only use Full Management if needed.  We have created a Private Endpoint for DBM, so please do not try to create one yourself.

## ADB Free Option

Per the [announcement](https://blogs.oracle.com/database/post/introducing-autonomous-database-for-developers) of Free ADB-D instances, this can be set up as an option.  Simply select an ACD without Data Guard.

![ADB-Free](images/ADB-Free-Developers.png)
