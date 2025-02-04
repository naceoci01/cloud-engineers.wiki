We have restricted the ability for engineers to create DRGs in order to interconnect regions.  Rather, we have pre-created and RPC-connected all supported regions.  Each region has a DRG called `CloudEngineeringDRG-<region>` within the `cloud-engineering-shared` compartment.

We strongly recommend following a strategy where you create your VCNs in your compartment using smaller /24 CIDR blocks, and then subdivide subnets within the overall CIDR.  In order to connect to a DRG with potentially 100+ attachments, it is required to check for a unique CIDR block prior to attaching and prior to creating the VCN.

| Region  | Code |     VCN CIDR      |
| :------ | :--: | :---------------: |
| Phoenix | PHX  |    11.X.Y.0/24    |
| Ashburn | IAD  |    10.X.Y.0/24    |
| Mumbai  | BOM  |    12.X.Y.0/24    |
| Chicago | ORD  |    13.X.Y.0/24    |

You can choose an appropriate X and Y value for your subnet by checking the list of attached VCNs and choose a free /24 range, click this link:

[DRG PHX](https://cloud.oracle.com/networking/drgs/ocid1.drg.oc1.phx.aaaaaaaauqqutjxczld3g675nu3hk4ojgwk2ke6cmrbtbo7unpzhmwxprgta/drg-route-table/ocid1.drgroutetable.oc1.phx.aaaaaaaa37z3navbozoorjig3v2xwfj5gyxeujy63xxkyvp5anriviokqltq?region=us-phoenix-1)

Look at the "Get all Route Rules" output, and choose any unused X and Y within the larger CIDR range shown above.  By creating your VCNs in multiple regions as such, you can guarantee compatibility with other users and set up products and services requiring multiple regions.

For example, if you need PHX and IAD, you might choose `11.65.40.0/24` for PHX and `10.65.40.0/24` for IAD if 65 and 40 are free.  Once you create and attach your VCNs to the regional DRG, you can test connectivity after creating Route Rules and Security List / NSG within each VCN.

## ExaCS or ADB-Dedicated

For more details on setting up ExaCS or ADB-d connectivity (Infra only in Phoenix), please check here:

[ExaCS](https://github.com/naceoci01/cloud-engineers/wiki/ExaCS-or-ADB-Dedicated.md#pre-requisite-1---drg-attachment)

**NOTE - You can conenct to ExaCS or ADB from other regions, even though they are in PHX.  The DRG and Remote Peering should work.**