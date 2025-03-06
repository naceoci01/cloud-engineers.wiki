For users who do not want to create their own VCN ,and simply need to deploy a VM, or connect to a private resource, there is a shared VCN located within the `cloud-engineering-shared` compartment. You are able to use the shared bastion within the compartment, as it attached to the DRG.

## VCN Resolver

In order to use FQDNs within a bastion, the VCN must be able to resolve the address in question.  If this address is in YOUR VCN,the way to have the FQDN available in the shared VCN's DNS is to add YOUR VCN's private view to that of the shared VCN.  By doing this, you can resolve your own endpoints (FQDN) from the shared VCN.  

## Bastion

The bastion in the shared VCN allows you to connect to your own resources without a jump server or a public subnet.  For examplke, if you have a VCN with only a private subnet, you can use the bastion to establish a port forward to your VM or DB Instance, even if private.

Screen shots TBD 