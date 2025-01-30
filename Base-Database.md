# Using Base Database (DBaaS)

While it is not the most ideal and cost-effective product we can use within the lab environment, we have enabled the use of Base DB.  

**If you are looking for RAC, please use [ExaCS](./Using-ExaCS-or-ADB-Dedicated.md)**

We have placed quotas on each user to prevent creation of large BaseDB instances.  The maximum you can create is as follows:
* A (1) node DB System with 1 or 2 OCPU and 256 or 512GB Storage
* A (1) node system with 1 OCPU and 256 GB with Data Guard enabled

**Please do not use Data Guard unless absolutely necessary**

## Using Autonomous Recovery Service (backups)

***NOT WORKING YET***

Should you want to set up Autonomous Recovery Service (ARS) to use with Base DB, you must set up a Recovery Service Subnet, using a subnet that you will then put your DBaaS instance on.  Before provisioning the DBaaS instance or after setup, you will need to follow the screen shot:

![RSS Creation](images/DBAAS-RSS-Create.png)

As created, it will look like this:

![RSS Final](images/DBAAS-RSS-Final.png)

Enable ARS from the DBaaS "Configure Automatic Backups" button:

![ARS Enable](images/DBAAS-ARS-Enable.png)

Once the backup is created, it may look like this for a while:

![ARS Enable](images/DBAAS-ARS-Enabled.png)