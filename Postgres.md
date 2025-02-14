Postgres is enabled in a shared compartment.  Request access to the group called `cloud-engineering-postgres-users`.  

## Connections

Connect via OCI VM or a Bastion.

## Bastion

Bastion is created in `cloud-engineering-shared / Postgres` and all users in the group listed above can create sessions.  Follow docs here:

[OCI Postgres](https://docs.oracle.com/en-us/iaas/Content/postgresql/connect-to-db.htm)

You can use VSCode extensions, command line on your machine, or code/scipts to connect.

## Connect via OCI VM

To connect to Postgres VCN from your VCN, follow the same steps as Exa or MySQL.  Please read over and connect to the DRG prior to continuing:

[CONNECT TO DRG!!](./Dynamic-Routing-Gateway)

For Postgres specifically, you need egress to port 5432 and a route to DRG for 172.17.104.0/24 

## Install client

On OCI VM, install Postgres client via DNF:

```
[opc@instance-osmh ~]$ sudo dnf install postgresql
This system is receiving updates from OSMH.
Last metadata expiration check: 0:53:40 ago on Thu 13 Feb 2025 07:37:05 PM GMT.
Dependencies resolved.
==============================================================================================================================================================
 Package                                        Architecture                  Version                              Repository                            Size
==============================================================================================================================================================
Installing:
 postgresql                                     x86_64                        13.18-1.el9_5                        ol9_appstream                        1.8 M
Installing dependencies:
 postgresql-private-libs                        x86_64                        13.18-1.el9_5                        ol9_appstream                        136 k

Transaction Summary
==============================================================================================================================================================
Install  2 Packages

Total download size: 1.9 M
Installed size: 6.0 M
Is this ok [y/N]: y
```
## Connect

You can connect either from an OCI VN via the DRG, or via Bastion.  The bastion has already been created in the `cloud-engineering-sahred/Postgres` compartment.   You must create a Port Forward session to port 5432 and then copy the URL.

![Bastion Session](images/Postgres-Bastion-Session.png)

From your local host, open the SSH Forward and leave it open.  Note that the local host and port 5432 will be open while this command appears to "hang":

```
agregory@agregory-mac ~ % ssh  -N -L 5432:172.17.104.158:5432 -p 22 ocid1.bastionsession.oc1.phx.amaaaaaabv6267iayb2vgvn5mqfxomixlz7iddlx4ajeij4bsnglaggayeoa@host.bastion.us-phoenix-1.oci.oraclecloud.com
```

Then from another shell, connect as per the documentation:

```
agregory@agregory-mac ~ % psql "sslmode=verify-full sslrootcert=/tmp/postgres-ca.pub host=primary.7pay6bjfabupdtxjmg2dtvcba4jjsa.postgresql.us-phoenix-1.oci.oraclecloud.com hostaddr=127.0.0.1 dbname=andrew2 user=postgres"
Password for user postgres:
psql (17.3, server 15.6)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, compression: off, ALPN: none)
Type "help" for help.

andrew2=>
```