Dynamic Groups are now created within an OCI Identity Domain, which for this tenancy is called `cloud-engineering-domain`.  They can also be created in the Default Identity Domain, and thus both places need to be checked prior to needing to create one.  

## Existing Dynamic Groups

We've pre-created several Dynamic Groups in the Default Identity Domain, so as to enable multiple services without using (compartment+resource)-based Dynamic Groups, as usually documented.  Here are some examples:

| Name | Description | Condition |
| :------ | :--: | :---------------: |
| all-datascience-DG | Defines all OCI Data Science | any { resource.type='datasciencenotebooksession',resource.type='dataflow-family',resource.type='datasciencemodeldeployment',resource.type='datasciencejobrun'}   |
| all-adb-instances | Allows any instance to be an ADB instance - Resource Principal   | resource.type='autonomousdatabase' |
| all-functions-DG  | Defines all OCI Functions | resource.type = 'fnfunc' |
| all-genai-agents-DG | Defines all OCI GenaAI Agents or Ingestion Jobs | any { resource.type = 'genaiagent', resource.type='genaiagentdataingestionjob'} |


## Self-Creation of Dynamic Groups

Dynamic Groups are now created within an OCI Identity Domain, which for this tenancy is called `cloud-engineering-domain`.  Cloud engineers are not given a dynamic group by default, but can create one as per needs.  This must be done from the Identity domains screen.  Please only create a Dynamic Group if needed, and give it a good name and description.  

Once created, use the DG in a policy within your compartment. For example,

```
allow dynamic-group ‘cloud-engineering-domain’/‘agregory-DG’ to use functions-family in compartment andrew.gregory
```

This allows for an instance meeting the dynamic group criteria to call OCI Functions in the compartment. 

**NOTE: Unused Dynamic Groups will not be removed from time to time.**  

## Screen Shots

![Domain Screen](images/DynGroup-Domain.png)
![Create Screen](images/DynGroup-Create.png)

## Dynamic Group Enabled Resources

Some of what uses Dynamic Groups:

### ADB Resource Principal
### Select AI

Select AI using GenAI is enabled by using a Dynamic Group and Policy.  For more, read [this article](https://www.ateam-oracle.com/post/using-oci-genai-with-select-ai-and-apex-to-query-data-using-natural-language).  The following is already done for you in the tenancy.

Within our tenancy, the Dynamic Group is called `'default'/'all-adb-instances'`

And then this policy statement within `cloud-engineering-ADB-DG-policy`:

```
allow dynamic-group 'default'/'all-adb-instances' to use generative-ai-family in compartment cloud-engineering
```

Select AI is now enabled using and ADB instance in the tenancy.

### OIC Resource Principal
