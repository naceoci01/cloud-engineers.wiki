Oracle Digital Assistant (ODA) has been enabled in the shared compartment `cloud-engineering-shared / OAC` ONLY.  Do not attempt to create an ODA instance in your compartment.  These instances do have the nightly shutdown imposed, but can be started as needed by any engineer.

## ODA Dynamic Group

There is no need to create a Dynamic Group for use with ODA.  There is already a group called `all-oda-instances` in the Default Identity Domain, which defines the ODA instances.  Policies are also created within `cloud-engineering-ODA-policy` in order to grant this dynamic group access to GenAI Agents. 

Please reach out on the Slack channel if you need additional access.
