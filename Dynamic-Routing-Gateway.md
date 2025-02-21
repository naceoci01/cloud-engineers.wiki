We have restricted the ability for engineers to create DRGs in order to interconnect regions.  Rather, we have pre-created and RPC-connected all supported regions.  Each region has a DRG called `CloudEngineeringDRG-<region>` within the `cloud-engineering-shared` compartment.  How this looks in a shared environment:

![Shared DRG](images/NACIE01-Compartments-DRG.png)

## Choosing a VCN CIDR

We **strongly** recommend following a strategy where you create your VCNs in your compartment using smaller /24 CIDR blocks, and then subdivide subnets within the overall CIDR.  In order to connect to a DRG with potentially 200+ attachments, it is required to check for a unique CIDR block prior to attaching and prior to creating the VCN.  It is also recommended to use the same X and Y for each VCN you create, with the first digit unique per region.  

| Region  | Code |     VCN CIDR (per engineer)      |
| :------ | :--: | :---------------: |
| Phoenix | PHX  |    11.X.Y.0/24    |
| Ashburn | IAD  |    10.X.Y.0/24    |
| Mumbai  | BOM  |    12.X.Y.0/24    |
| Chicago | ORD  |    13.X.Y.0/24    |

You can choose an appropriate X and Y value for your subnet by checking the list of attached VCNs and choose a free /24 range, click this link (after logging in):

[DRG PHX](https://cloud.oracle.com/networking/drgs/ocid1.drg.oc1.phx.aaaaaaaauqqutjxczld3g675nu3hk4ojgwk2ke6cmrbtbo7unpzhmwxprgta/drg-route-table/ocid1.drgroutetable.oc1.phx.aaaaaaaa37z3navbozoorjig3v2xwfj5gyxeujy63xxkyvp5anriviokqltq?region=us-phoenix-1)

Look at the "Get all Route Rules" output, and choose any unused X and Y within the larger CIDR range shown above.  By creating your VCNs in multiple regions as such, you can guarantee compatibility with other users and set up products and services requiring multiple regions.

For example, if you need PHX and IAD, you might choose `11.65.40.0/24` for PHX and `10.65.40.0/24` for IAD if 65 and 40 are free.  Once you create and attach your VCNs to the regional DRG, you can test connectivity after creating Route Rules and Security List / NSG within each VCN.

## Connecting your VCN

After creating a VCN, in order to conenct to other VCNs or shared services, you need to attach to the in-region DRG.  There are 4 basic steps, which are the same for any of the shared VCNs (ExaCS, Postgres, MySQL):

### Pre-requisite 1 - DRG Attachment

In order to access databases from VMs in your VCN, you must attach your VCN to a shared Dynamic Routing Gateway, located in each region:
- Phoenix PHX - `cloud-engineering-shared / CloudEngineering-DRG-phx`
- Ashburn IAD - `cloud-engineering-shared / CloudEngineering-DRG-iad`
- Chicago ORD - `cloud-engineering-shared / CloudEngineering-DRG-ord`
- Mumbai BOM - `cloud-engineering-shared / CloudEngineering-DRG-bom`

![Attach](images/VCN-Select-DRG.png)

### Pre-requsisite 2 - VCN DNS Resolver

You should use the appropriate VCN private DNS view in your VCN, as shown here:

![VCN Before](images/ExaCS-VCN-DNS.png)

![View Compartment](images/ExaCS-Select-View-Comp.png)

![View Select](images/ExaCS-Select-DNS-View.png)

**Note - MySQL or Postgres will also have a private view in their respective compartment**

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

### Pre-requisite 3 - VCN Routing to DRG

Once the DRG is attached to your VCN, route traffic destined to the Client Subnet of destination VCN.  

| Shared Service  | VCN CIDR (for route) |
| :------ | :---------------: |
| ExaCS / ADB-D | 172.17.100.0/23 |
| MySQL | 172.17.102.23/24 |
| Postgres  | 172.17.104.23/24 |

This requires a Route Rule in any Route table within your VCN that needs access.  Typically this is your private subnet where an application tier would live, or a database tier containing other DB instances.

![VM Cluster](images/ExaCS-Route-Table.png)

**Note - you can add any or all of the above to route to any or all of the services**

### Pre-requisite 4 - Egress

This requirement is to allow outbound traffic from your VCN to ExaCS subnet.  If you already have Egress to all IPs (VCN default), then there is no action here.

![Open Egress](images/ExaCS-Open-Egress.png)

Otherwise, use either a Security List or NSG to establish Egress to the appropriate subnet.  If using NSGs, you can even open egress to a specific host and port.

## Connection Test

Once the above steps are done, test from your OCI VM using standard networking tools, such as `nslookup`, `nc`, `curl`, and others.  An example of using sqlplus after completing the steps on this page:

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