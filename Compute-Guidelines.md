Compute VMs are a core OCI service, and are available to engineers.  Over time we may allow different types, as per requirements.  Compute is often created as part of POCs, LiveLabs, and Marketplace, so this information may change.

## Recommended Shapes and Sizes

We have limited the per-compartment quota for compute to allow for the following:

- 8 OCPU / 120G of E5 Flex (AMD)
- 8 OCPU / 120G of A1 (Ampere)
- 8 OCPU / 120G of Standard3 (Intel) 

In general, you should create compute instances as small as needed, and allow for the shutdown tags to operate.  Start any needed instances daily, use them, and re-size as necessary for your project work. 

### Bastion

To create a small public bastion server for yourself, we recommend a small Autonomous Linux 8 VM on your public subnet.  In addition, it is recommended to use the OS Management Plugin for added visibility and package awareness.  Alternatively, an A1/6GB VM is sufficient for a bastion host.

Bastions make it easy to keep your workload in a PRIVATE subnet, and thus secure.  The simplest case is a VCN with a public subnet with a single bastion VM and Load Balancer, while the bulk of the workload is located in private subnet VMs.  

Use the SSH *Jump* command to SSH *through* your bastion host, into your privagte VM(s):

```bash
prompt> ssh -J opc@<IP of public VM> opc@<IP of private VM>
```

This takes you directly to your private VM.  

### SSH Tunneling

Bastion VMs also support tunneling, which is very handy.  More on that here:

[Tunneling](https://www.ssh.com/academy/ssh/tunneling-example)

## Bursting

In order to save on cost, you are able to implement Bursting, which allows a VM to run well below the full capacity requersted.  For example, a 2 OCPU VM running at 12.5% bursting only consumes .25 OCPU unless the CPU is needed.  Configure Bursting on as shown:

![Bursting](images/Compute-Bursting.png)

## Oracle Cloud Agent

Compute VMs have many options within the Cloud Agent tab.  We have ewnabled many of these to work in our tenancy, out of the box.  Although there are documented policies and dynamic groups for enabling Run Command, OS Management Hub, and Management Agent, these  have been created ahead of time at the tenancy level, so they will work. Enable the Cloud Agent plugins you require upon VM creation or after the fact.

### OS Managmement Hub

This is a free OCI service designed to manage fleets of VMs, with the ability to detect patching needs and apply updates directly, or in groups.  The plugin can be enabled on most Compute VMs.  More details here:

[OSMH](./OS-Management-Hub.md)

You can set up OCA plugin for OSMH, and communicate with OSMH.  The correct policies and dynamic groups are in place at the tenancy level, in order to avoid unnecessary resources. The profile to set up is located in the root of the tenancy, and is available for OL8, OL9, and Windows. 

Refer to screen shot below.

![OSMH Plugin](./images/OSMH-EnabledPlugin.png)

Refer to OSMH docs for using OS Management Hub.

### Run Command

This functionality is fully documented here:
[Run Command](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/runningcommands.htm)

**NOTE - Within our tenancy, the dynamic group and policy already exist globally.  No need to create as per the docs.**

### Management Agent

The Management Agent plugin is also enabled.  Use it to enable internal plugins, such as Logging Analytics, Stack Monitoring, and others.  

View from the Cloud Agent:

![OCA Management Agent](images/Compute-OCA-Management.png)

Once enabled, the Agents screen has more details and allows plugin enablement.

![Agent](images/Agent-Plugins.png)

