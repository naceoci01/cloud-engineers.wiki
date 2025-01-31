# External Access to APEX or SQLDevWeb on ADB-Dedicated

You can use APEX or SDW on and Autonomous Dedicated instance.  In order to do that, we need to go through a load balancer to get to the private addresses for the Autonomous VM Clusters.  This is set up for you already.  Use the following links to access the ORDS landing pages for each of the Autonomous VM Clusters, and then populate your DB Name and proceed.  You are also able to get the APEX or SDW URL into your clipboard, and paste in the hostname part from below.

[ADB-Dedicated 19c - cloud-engineering-ADBD-PHX-AD1-19c](https://adb19c.oci-naceoci01.com/ords/_/landing)

[ADB-Dedicated 23ai - cloud-engineering-ADBD-PHX-AD1-23ai](https://adb23ai.oci-naceoci01.com/ords/_/landing)

## Screen Shots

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

## Using a Load Balancer for SQL (1521)

TBD
