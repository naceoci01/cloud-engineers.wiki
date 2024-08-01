# OSMH Overview

We have enabled the new (2024) OS Management Hub for use with instances.  More details on the [OSMH service](https://docs.oracle.com/en-us/iaas/osmh/doc/home.htm)

Please follow the basic troubleshooting AFTER attempting to set up on our tenancy.  We should not need to make changes to the OCI Policies on our tenancy, so please see below for the *Dynamic Group* step.

## Required Enablement Steps

Edit the Dynamic Group and add a matching rule for your compartment.  This will allow instances in your compartment to function with OSMH.  For example, 
`any { instance.compartment.id = 'ocid1.compartment.oc1..aaaaaaaavvl3kdmymc6utwulzejg3fbwrni2gs4h2rpdg44rtpau2jbwm2ja' }`

![Dynamic Groups](images/OSMH-DynamicGroup.png)

## Existing Instances

In order to set up OSMH on existing instances, you must first disable OSMS from the Oracle Cloud Agent if enabled.  To do this, go into the running Instance and Oracle Cloud Agent page, then disable the OSMS Plugin.

Once the rule is in place, use the instance's Oracle Cloud Agent page to enable OSMH Plugin.  

** We have created a Profile for OL8/OL9 x86_64 in the (root) compartment.  Please use this one instead of creating your own profile.

Once running (in a few minutes), you should see this.
![Cloud Agent](images/OSMH-EnabledPlugin.png)


4) Restart the instance and ensure that you wait a few minutes for the plugin to work. 

## New Instances

For new instances, use the advanced section at the very bottom of the compute instance creation screens to enable OSMH.  Select the profile in (root) for the OS desired.  Currently OL8 and OL9 are available for Linux and Windows 2019, 2022 are also there for Windows Instances.

![New Instance](images/OSMH-Create-Compute.png)
![New Instance](images/OSMH-Create-Compute-Profile.png)

## Usage

Refer to the product documentation for specifics. 

Once enabled, create update jobs as shown below:
![Create Job](images/OSMH-CreateUpdateJob1.png)
![Create Job](images/OSMH-CreateUpdateJob2.png)

# Troubleshooting

As per the docs, refer to the following:

[File Locations](https://docs.oracle.com/en-us/iaas/osmh/doc/troubleshoot-log-files.htm#locate-log-files)