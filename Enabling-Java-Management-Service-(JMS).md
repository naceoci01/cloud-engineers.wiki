This page covers enablement of Java Management Service (JMS) for engineers in our org.  
# DO NOT

*Do not create any policies or dynamic groups.*  Follow the step below, as all policies are already covered within `cloud-engineering-JMS-policies`.  

# One Simple Step

Add your compartment OCID as a matching rule to the dynamic group `cloud-engineering-shared-java-management-dg`:

```
ALL { resource.type='managementagent', resource.compartment.id = 'ocid1.compartment.oc1..xxxx' }
```

This will enable any instances in your compartment for JMS.  Done.

# Docs

[JMS Docs](https://docs.oracle.com/en-us/iaas/jms/index.html)