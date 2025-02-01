Data Science is only configured to run within the compartment `cloud-engineering-shared / DataScience`.  In order to gain access to the compartment, there is a group you must request access to.  This group is called `cloud-engineering-domain / cloud-engineering-datascience-users`.  This group and the associated compartment-based dynamic group have access to resources in the same compartment, and could be modified to add access elsewhere. 

## Request Access

Follow the Screens below, starting at "My Profile", which is accessed from the person icon (top right) and then "User settings":

Click on the button to request a group:

![Request](images/DS-NoGroups.png)

Add the Data Science group:

![Request](images/DS-RequestGroup.png)

Justify:

![Request](images/DS-Justification.png)

Group (and thus permissions) are present:

![Request](images/DS-Groups.png)

## Using Data Science

Again, put all assets in the correct compartment.  Follow the docs or [LiveLabs](https://apexapps.oracle.com/pls/apex/dbpm/r/livelabs/view-workshop?wid=673)

**NOTE - Read but skip the tenancy configuration section - the dynamic group and policy already exist. **

Contact the slack channel with any issues.