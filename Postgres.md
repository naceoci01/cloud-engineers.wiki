Postgres is enabled in a shared compartment.  You have the option to connect to a pre-existing shared instance, or to request access to the group called `cloud-engineering-postgres-users`.  Engineers only need to add the group to your profile in order to create new Postgres resources.  The shared Postgres systems can simply be connected to with no other permission.

## Accessing Postgres

Connect to Postgres either via your own OCI VM or publicly via OCI Bastion, which is already created.

### Bastion

Bastion is created in `cloud-engineering-shared / Postgres` and all users in the group listed above can create sessions.  Follow docs here:

[OCI Postgres](https://docs.oracle.com/en-us/iaas/Content/postgresql/connect-to-db.htm)

You can use VSCode extensions, command line on your machine, or code/scipts to connect.

### Connect via OCI VM

To connect to Postgres VCN from your VCN, follow the same steps as Exa or MySQL.  Please read over and connect to the DRG prior to continuing:

[CONNECT TO DRG!!](./Dynamic-Routing-Gateway)

For Postgres specifically, you need egress to port 5432 and a route to DRG for 172.17.104.0/24 

## Install Client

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

We have creae a user called `cloudeng` with the ability to create a database and with the role `pg_write_all_data`.
The password for this user is located in the Vault - [click here](https://cloud.oracle.com/security/kms/ocid1.vault.oc1.phx.eftvgpwqaaa2i.abyhqljscurjhoweqfyeuzk7guidx6hesvfrn6gh65flmgpm3o7zafckc7qq/secrets/ocid1.vaultsecret.oc1.phx.amaaaaaabv6267iagfgcezp6fsc4yyujlhqqni6o5c4kygbk2ombes5ahzbq?region=us-phoenix-1)

You can connect either from an OCI VN via the DRG, or via Bastion.  The bastion has already been created in the `cloud-engineering-sahred/Postgres` compartment.   You must create a Port Forward session to port 5432 and then copy the URL.

### From an OCI VM 

If you connected your VCN to the DRG and set up routing, you can simply connect from the VM to Postgres:

```
[opc@instance-osmh ~]$ psql -U cloudeng -h primary.7pay6bjfabupdtxjmg2dtvcba4jjsa.postgresql.us-phoenix-1.oci.oraclecloud.com
Password for user cloudeng:
psql (13.18, server 15.6)
WARNING: psql major version 13, server major version 15.
         Some psql features might not work.
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, bits: 256, compression: off)
Type "help" for help.

cloudeng=> \l
                                         List of databases
   Name    |     Owner     | Encoding |   Collate   |    Ctype    |        Access privileges
-----------+---------------+----------+-------------+-------------+---------------------------------
 agdemo    | cloudeng      | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 cloudeng  | cloudeng      | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 postgres  | postgres      | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template0 | oci_superuser | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/oci_superuser               +
           |               |          |             |             | oci_superuser=CTc/oci_superuser
 template1 | oci_superuser | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/oci_superuser               +
           |               |          |             |             | oci_superuser=CTc/oci_superuser
(5 rows)

cloudeng=>
```

### From Local PC

If you need to connect to Postgres from your laptop or a client such as VSCode, first establish a bastion session.

![Bastion Session](images/Postgres-Bastion-Session.png)

From your local host, open the SSH Forward and leave it open.  Note that the local host and port 5432 will be open while this command appears to "hang":

```
agregory@agregory-mac ~ % ssh  -N -L 5432:172.17.104.158:5432 -p 22 ocid1.bastionsession.oc1.phx.amaaaaaabv6267iayb2vgvn5mqfxomixlz7iddlx4ajeij4bsnglaggayeoa@host.bastion.us-phoenix-1.oci.oraclecloud.com
```

Then from another shell, connect as per the documentation:

```
agregory@agregory-mac ~ % psql -U cloudeng -h localhost
Password for user cloudeng:
psql (17.3, server 15.6)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, compression: off, ALPN: none)
Type "help" for help.
cloudeng=>
```

## Create a Database

Once connected, create a database and select it.

```
cloudeng=> create database agdemo;
CREATE DATABASE
cloudeng=> \c agdemo
psql (17.3, server 15.6)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, compression: off, ALPN: none)
You are now connected to database "agdemo" as user "cloudeng".
agdemo=>
```