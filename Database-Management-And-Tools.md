# Setting up Database Management and SQL Worksheet

DB Management is available for all databases on ExaCS, ADB-D, and ADB-S.  The setup varies between database.  Generally, the secrets required for each type of connection live in YOUR compartment, while the Vault and Master Key live in the `cloud-engineering-shared` compartment.  Each type of connection requires different secrets to be created, but when set up, you will have DB Management and SQL Worksheet access available for any database you create.

[SQL Worksheet](#sql-worksheet) connections live in YOUR compartment, using secrets that you create for use with it.  Once enabled, you have access to [SQLcl](#sqlcl) for running SQL directly within the OCI Console. 

The same strategy applies - the vault and master key are in the shared compartment, while your connections and secrets live in your compartment.

## DB Management for ADB Serverless

Once you create ADB in instances in your compartment, you can enable them for DB Management as necessary.  This enables Performance Hub and other features needed to see how your database is performing.  

We have already set up policies to enable this, so PLEASE DO NOT CLICK "Add Policy" on the screens where it asks you to - it is not necessary.

### Enablement

To start, go to your DB page in the console and then download the Wallet to your desktop.  Locate the Database Management section in your ADB page and click on "Enable".  The dialog box here is important, as it guides you through making selections and creating your required secrets.  

For Database Wallet, click the dropdown and follow the screenshot to create the wallet.  You will need to extract the cwallet.sso file from the downloaded Wallet zip and upload it here.  Also important, follow closely as you need to keep your compartment selected for the SECRET, and select the `cloud-engineering-shared` compartment for both the VAULT and MASTER KEY.  Also pay close attention to which vault is chosen - it should match the region you are in (IAD = Ashburn, PHX = Phoenix, ORD = Chicago, BOM = Mumbai).

Wallet Section

![Wallet Create](images/DBM-Wallet.png)

For the password, it is recommended to use the user `ADBSNMP`, which is locked.  Using whichever SQL tool you like, unlock the user and give it a password. 

``sql
alter user ADBSNMP account unlock;
alter user ADBSNMP identified by xxxxxxxx;
``

The ADBSNMP password is then populated into a secret as per below.

![Password Create](images/DBM-Password-Screen.png)

Completed Secrets

![Policy](images/DBM-Policy.png)

Once you click enable, wait about 5 minutes and click through the Performance hub.

## DB Management for ADB Dedicated

For Dedicated Autonomous DB Management, a wallet is not necessary.  Similarly, the password secret can be stored in YOUR compartment, even though the Database exists within the `cloud-engineering-shared / ExaCS` compartment.

### Enablement

The main difference here is that because ADB-Dedicated is private, you must use a Private Endpoint.  Do not attempt to create one, as there is one already there - simply use it.

![DB Mgmt Private Endpoint](images/DBM-ADBD-PE.png)

Once enabled, the performance hub is available.

## DB Management for ExaCS

Databases for ExaCS live only in the `cloud-engineering-shared / ExaCS` compartment.  The secret for monitoring can live in YOUR compartment or the shared compartment, so keep that in mind when following the screen below.

### Enablement

ExaCS requires the use of the `DBSNMP` user.  Before setting up Database Management, you must log into the database and execute the following in order to enable the correct user:

``sql
alter user DBSNMP account unlock;
alter user DBSNMP identified by xxxxxxxx;
``

NOTE - there is a MOS note on how to enable a new user for DB Monitoring, but DBSNMP is sufficient.

Password

![ExaCS Password](images/DBM-ExaCS-PWD.png)

Enable the database for Basic Monitoring unless you need Full, as there is a cost difference.

## SQL Worksheet (ADB Public Access)

The Database Tool / SQL Worksheet is convenient for creating multiple connections to the database, especially as different users.  It can connect to multiple types of database and is conventient for opening SQL Worksheets and launching SQLcL.  You can have conenctions in your compartment to any ADB-S, ADB-D, ExaCS, DBaaS, and even MySQL.

The methods for connecting vary, but for ADB-S, the following shows how to use a Wallet connection for a publicly available instance:

![Tools Wallet](images/TOOLS-Wallet.png)

NOTE: you can also upload a Wallet zip file, but since it will collect your regional wallet automatically, this is easier.

For ExaCS and ADB-D, you will need to use the existing Private Endpoint:

![PE](images/TOOLS-PE.png)

### SQLcl

SQLCL is the newer "replacement" for SQL PLus.  By clicking the button for it on a configured connection, it will open a Cloud Shell window with SQL access to the database:

![SQLcl](images/TOOLS-SQLCL.png)

SQLcl also requires a bastion for private connections.  For ADB-S with Public access, this is not required.  Below is a screen shot of using the existing ExaCS bastion:

![Bastion](images/TOOLS-Bastion.png)

You should see this after some time: 

```
Welcome to Oracle Cloud Shell.

Upgrade Notification: Cloud Shell will be upgrading to Oracle Linux 8.

Your Cloud Shell machine comes with 5GB of storage for your home directory. Your Cloud Shell (machine and home directory) are located in: US West (Phoenix).
You are using Cloud Shell in tenancy naceoci01 as OCI local user andrew.gregory@oracle.com

Type `help` for more info.

Starting SQLcl and connecting to database...

Action completed. Waiting until the work request has entered state: ('SUCCEEDED',)
FIPS mode initialized.
Warning: Permanently added 'host.bastion.us-phoenix-1.oci.oraclecloud.com,138.1.114.141' (ECDSA) to the list of known hosts.                                                                           
SQL> 
```

## SQL Worksheet (Private ADB or DBaaS)

In order to access your private DBaas or ADB instance in your own compartment, you need 2 things, which have been created for the tenancy to share:

1) A DB Tools Private Endpoint (which you cannot create in your compartment due to tenancy limits)
2) OCI Bastion Service (which you cannot create in your compartment due to tenancy limits)

In order to support this, we have created another shared VCN, which houses both of these.  In order to connect via SQL Tools, you use these in conjunction with your DB Tools Connection and Vault Secret.

### Enablement

Start by creating a secret in the Vault.  Remember to use the shared compartment's Vault and MEK, and then you can place the secret for your database password in your compartment:

![Secret](images/TOOLS-Priv-Vault-Secret.png)

Next, update your DRG-connected VCN's Security List Ingress to allow traffic from the Shared VCN on port 1521 (or correct DB Port):

![Ingress](images/TOOLS-Priv-VCN-Ingress.png)

Next, Update the Shared VCN's DNS Resolver so that it can resolve your named DB Connection.  Permission to change the Shared VCN's Resolver allows all users to add their private view here:

![Resolver](images/TOOLS-Priv-VCN-View-Main.png)

![Resolver View](images/TOOLS-Priv-VCN-View-Add.png)

Now create the SQL Tools connection in YOUR compartment.  Use the Vault Secret you created, and the Private Endpoint from `cloud-engineering-shared`.  

![Conn 1](images/TOOLS-Priv-Conn1.png)

![Conn 2](images/TOOLS-Priv-Conn2.png)

Validate the connection:

![Validate](images/TOOLS-Validate.png)

### SQLcL and Worksheet

SQL Worksheet should work at this point.  In order to use the SQLcL button, select the Bastion in the `cloud-engineering-shared` compartment.

![SQLcL](images/TOOLS-Priv-SQLCL-Launch.png)

![SQLcL View](images/TOOLS-Priv-SQLCL-Shell.png)

In this screen shot, both are working at the same time!

![SQLcl Worksheet](images/TOOLS-Priv-SQLCL-Worksheet.png)

