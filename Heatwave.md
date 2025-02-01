# Shared MySQL Heatwave

There are shared instances of MySQL with Heatwave within the NACEOCI01 tenancy.  These have been set up with [MySQL proxy users](https://docs.oracle.com/en-us/iaas/mysql-database/doc/connecting-mapped-proxy-user1.html), such that anyone within `cloud-engineering-domain-users` group can log into the database.

This means that all of the cloud-engineering group connects as the same MySQL user, and thus we are sharing the instances.  Depending on the work needed, you can:
* Create a new database
* Use an existing Database, such as airportdb (for Heatwave demo)

**NOTE - MySQL shared is only in PHX region at this time**

## Setup 

These instances are both set up for MySQL Proxied Groups.  This works by having a local MySQL user (cloudeng) that can be logged into by anyone in the `cloud-engineering-domain-users` group from the tenancy.

To create, follow the basic steps:

0) Request access to the `cloud-engineering-mysql-users` group from "User Settings" -> Groups
1) Connect from your VCN to the Regional DRG
2) Configure Egress and Route to MySQL VCN
3) Add MySQL Private View to your VCN DNS Resolver
4) Create or use a VM instance with an OCI Config (create/use your own API Key)
5) Install MYSQLH on your VM using DNF

### VCN Connect

Attach your VCN to the regional DRG, located in `cloud-engineering-shared` compartment

### VCN Egress and Route

Your private subnet needs a route to the DRG for the MySQL CIDR Range `172.17.102.0/24`

Your Security List or NSG needs an Egress All or specific Egress to destination port 3306 and 33060 on `172.17.102.0/24`

### VCN DNS Resolver

To perform nslookup and dig operations, add the MySQL VCN private view to your DNS Resolver configuration.

![Resolver](images/MySQL-PrivateView.png)

Once set up, the Hostnames and IPs for the MySQL Databases are resolvable from your local VM.

```bash
[opc@instance ~]$ nslookup mysql-prod.mysqlsubnet.mysqlvcn.oraclevcn.com
Server:		169.254.169.254
Address:	169.254.169.254#53

Non-authoritative answer:
Name:	mysql-prod.mysqlsubnet.mysqlvcn.oraclevcn.com
Address: 172.17.102.20

[opc@instance ~]$ nslookup mysql-dev.mysqlsubnet.mysqlvcn.oraclevcn.com
Server:		169.254.169.254
Address:	169.254.169.254#53

Non-authoritative answer:
Name:	mysql-dev.mysqlsubnet.mysqlvcn.oraclevcn.com
Address: 172.17.102.96

```

### Create an API Key 

From your "User Settings" page, create an API Key for yourself.  This can be used elsewhere or even use the same key you generated in the past.

![API Key](images/MySQL-APIKey.png)

Download the file and ensure you have your private key in the correct path on your VM.  

Example:

```bash
[opc@instance-osmh ~]$ cat ~/.oci/config
[DEFAULT]
user=ocid1.user.oc1..aaaaaaaan6dpwgyr43ds6hyuijgt73eq67tqb4ntcxstxntpjikifw7uj4qa
fingerprint=5b:0a:43:58:38:3c:47:e7:77:e9:9e:4b:78:46:cb:54
key_file=/home/opc/.oci/oci_api_key.pem
tenancy=ocid1.tenancy.oc1..aaaaaaaaym4bdw2ixry2j5njloudpbmer3hu3epvthxzk4aqzcymk5vfku6q
region=us-phoenix-1
```

## Connecting

This method of connecting to MySQL uses your USER OCID, which will appear in the config file you created.  The user group `cloud-engineering-mysql-users` is already mapped to an internal user called `cloudeng` on MySQL, which will be the real database user.  Connect like this:

```
[opc@instance ~]$ mysqlsh <your user ocid>@mysql-prod.mysqlsubnet.mysqlvcn.oraclevcn.com --auth-method=authentication_oci_client
```
Once connected, switch between JS and SQL modes in MySQL Shell using `\js` and `\sql`.  Switch databases using `use` command.

```bash
MySQL  mysql-prod.mysqlsubnet.mysqlvcn.oraclevcn.com:3306 ssl  SQL > use airportdb;
Default schema set to `airportdb`.
Fetching global names, object names from `airportdb` for auto-completion... Press ^C to stop.
```

## Loading and Unloading from Heatwave

The databases are configued to allow our users to use the heatwave engine without root-level privileges:

```
\sql
\use airportdb;
CALL sys.heatwave_unload(JSON_ARRAY("airportdb"),NULL);
CALL sys.heatwave_load(JSON_ARRAY("airportdb"),NULL);
```

## Monitoring MySQL

Database Management is set up for MySQL instances.  Navigate using the OCI Console to the instance page, and you will see the metrics available.  Metrics Explorer and alarms are also available to members of the MySQL group.
