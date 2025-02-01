# Self-Creation of Dynamic Groups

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