Engineers looking to get access externally to private resources, such as databases, VMs on private subnets, ExaCS, ADB-D, or anything without a public IP address can read this page and use one of the methods to get access.

For security reasons, it is not recommended to run any sensitive workload, such as a database or application server, on a public subnet.  You should only have Load Balancers, API Gateways, or a Bastion VM Instance on a public subnet, and the security List/NSG for that public subnet should be as tight as possible.  

## Use Cases

Depending on the use case, there are multiple methods to try.  Some common use cases:

- SSH directly to your private VM instance from your desktop
- Connecting a desktop-based SQL tool (VSCode or SQLDev) to a private DB in your compartment or on ExaCS
- Connecting to ADB Tools when ADB is on a Private Subnet
- Using your local browser to hit a web console from a product installed on a private VM.
- Running code from your local computer that needs to connect to a database in OCI

The following sections cover the various methods we have at our disposal.  Cost and Security-wise, the use of shared OCI Bastions should be the first option.

[Cloud Shell](#cloud-shell-with-private-networking)

[OCI Bastion (Shared Services)](#oci-bastion-service-services)

[OCI Bastion (Engineer VCNs)](#oci-bastion-service-engineers)

[Jump Host](#jump-host-vm) 

[ADB-D Load Balancer](#external-access-to-apex-or-sqldevweb-on-adb-dedicated)

## Cloud Shell with Private Networking

Cloud Shell offers the ability to connect directly into your private subnet, which means that tools that are on the cloud shell, as well as scripts, installed programs, etc can access the private resource.

More on this feature [in this blog](https://blogs.oracle.com/cloud-infrastructure/post/securely-access-private-resources-from-oci-cloud-shell-using-private-network-access)

The process is as simple as going into Cloud Shell, then adding your private subnet to the Private Network Definition List (optionally make it your default), and then connecting to your resource.  

In this example, the ADB-S Instance is on a private subnet, so it is not accessible outside of the VCN.  

![Private ADB](images/CloudShell-Private-ADB-no-NSG.png)

Using the Cloud Shell Private Network, connected to the subnet, it can be connected to.  The following shows using a private network definition with the cloud shell, connecting to the private ADB instance above.

![Private ADB Cloud Shell](images/CloudShell-Seclist-ADB.png)

**NOTE - Cloud Shell Private Networking only works within the Phoenix (Home) region**

### Using NSG (Example)

The most secure Security List has no ingress whatsoever.  In some environments, we'd use NSGs to allow access.  You can define NSGs as follows:

- DatabaseNSG: Ingress 1521(dest) FROM CloudShellNSG
- CloudShellNSG: Egress 1521(dest) TO DatabaseNSG

The NSGs are then applied and the connection is allowed, even with an empty or locked down SecList.

![NSG on ADB](images/CloudShell-NSG-ADB.png)

The pair of NSGs used:

![NSG From](images/CloudShell-NSG-From.png)

![NSG To](images/CloudShell-NSG-To.png)

Now from Cloud Shell (with a new Private Network Definition that includes the CLOUDSHELL NSG):

![Private ADB Cloud Shell NSG](images/CloudShell-NSG-ADB.png)

## Jump Host VM

This is the most generic method of opening outside access.  You create a simple VM Instance in your PUBLIC Subnet, and then you can SSH to the instance from anywhere that is allowed in your public subnet security list or NSG that is attached to the VM.   The most secure thing to do is define an NSG with ingress/port 22 and use only your home/office IP as the source CIDR.  You can use a /32 to define a single IP Address, or a range if you are on an office LAN or change locations.  You can have multiple ingress entries as well.

In order to keep costs down, consider using a small burstable VM, as it will consume very little CPU when simply used as a conduit to other resources:

![Burstable VM](images/JumpHost-Cheap.png)

An example of a Public Jump Host and Private VM:

![Public Private VM](images/JumpHost-IP.png)

Public access via SSH (Assumes SecList or NSG open from your home or office IP):

```
agregory@agregory-mac ~ % ssh opc@129.213.20.39
Last login: Wed Mar  5 23:04:15 2025 from 161.253.25.17
Welcome to Oracle Autonomous Linux
Effective kernel version is 5.15.0-305.176.4.el9uek.x86_64
[opc@public-jump-host ~]$
```

From here, you can access anything in your VCN, provided the Security List or NSG is open for the proper access.

### SSH Jump (-J Option)

SSH Jump is a shortcut which allows access to a private VM *through* the bastion VM.  In this scenario there is a public VM (your bastion host), a set of private VMs, Databases, etc (your workloads), and you SSH to them using the public IP of the bastion VM.  Your private Security List or VM/DB NSG must allow port 22 ingress from either the public subnet or the NSG that is tied to your bastion VM Host.  Also implied here is that the SSH Key used to create the VMs is the same and is your default SSH Key.   If not, you use the `-i` with ssh to define where you private key is located.

```
agregory@agregory-mac ~ % ssh -J opc@129.213.20.39 opc@10.99.99.250
Last login: Wed Mar  5 23:10:16 2025 from 10.99.99.73
Welcome to Oracle Autonomous Linux
Effective kernel version is 5.15.0-305.176.4.el9uek.x86_64
[opc@private-workload-instance ~]$
```

This works for VMs, DBAAS nodes, anything you can SSH to.  In the example above, the same key (the default for the laptop) was used when creating both VM Instances.

More details on [SSH Jump](https://wiki.gentoo.org/wiki/SSH_jump_host)

### Port Forwarding

You can use your bastion VM host to forward ports.  In the Application Workload console example above, assume WebLogic is on a private VM, listening on port 7001.  You can forward localhost:7001 to private-ip:7001 via the bastion:

```
your PC> ssh -L localhost:7001:<private-ip>:7001 opc@<public IP of bastion>
```

Once the shell is established, open a local browser to https://localhost:7001 and proceed.

More on [Port Forwarding](https://docs.oracle.com/en/learn/ol-ssh-tunnels/index.html)

#### Software

Engineers have used tools such as MobaXterm, SSH Tunnel Managers, and Putty to connect to these port forwarding sessions.  Consult the documentation or Google.

## OCI Bastion Service (Services)

You do not have permission to create OCI Bastion Service in your own compartment.  This is due to the limit at the tenancy to a small number of these.  Rather, we have created OCI Bastion in each of the VCNs for services, and you have permission to create *Bastion Sessions* and connect to those.  These exist for:

- [ExaCS / ADB-D](./ExaCS-or-ADB-Dedicated#bastion)
- [PostGres](./Postgres#bastion)
- [MySQL](./Heatwave#mysql-via-bastion-and-vscode)
- [OpenSearch](./OpenSearch#via-bastion)

More documentation on using the individual bastions is located on the linked pages.

## External Access to APEX or SQLDevWeb on ADB-Dedicated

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

It is possible to use a Load Balancer for SQL Connections, but connecting via SSH Port Forward or Bastion Service Session is easier.  More documentation will appear here if warranted.

## OCI Bastion Service (Engineers)

**Note - Experimental**

We've enabled a shared VCN with an OCI Bastion, with permissions for all engineers to use.  In order to use this bastion to connect to your VCN's hosts, 3 things need to happen:

1) You must be properly connected to the DRG in the region you are in.  IE your VCN CIDR must be within the allowed ranges and routed properly.
2) You must allow ingress for ports you need (22,3389) from the shared VCN's private subnet (11.255.255.128/25 in Phoenix).
3) You must add your VCN to the Shared VCN's DNS Resolver, so that it can resolve your hosts when creating a session.

While there are a couple of steps here, it can be automated, and greatly improves our overall security posture.

### Enablement

Create your VCN with a proper CIDR and connect to DRG.  Instructions are on the [DRG Page](./Dynamic-Routing-Gateway).  For this configuration, you are allowing INGRESS from the Shared VCN, as opposed to EGRESS to other VCNs.  It will work with both configurations, so that you can access ExaCS from your VMs, as well as access your VMs publicly.

Open 3389 coming from shared VCN's private subnet CIDR.  The screen shots below show a private Windows instance and an NSG allowing only ingress from the Shared VCN.  Note and copy the FQDN, as that will be required for the bastion session:

![Shared VCN](images/SharedBastion-NSGDefinition.png)

![Shared VCN](images/SharedBastion-InstanceNSG.png)

Add your VCN to the shared VCN's DNS resolver (permission is there for all engineers).  Follow the screen shots below, making sure to add an additional view with your compartment and VCN, rather than overwriting another engineer's view.

![Shared VCN](images/SharedBastion-SharedVCN.png)

![Shared VCN](images/SharedBastion-AddPrivateView.png)

![Shared VCN](images/SharedBastion-ManagePrivateView.png)

### Usage

Establish a bastion session / Port Forward / 3389 to your Windows VM via hostname (that is why you need to resolve it).

![Shared Bastion Session](images/SharedBastion-SessionConsole.png)

Use Windows App connect to localhost:

![Shared Bastion Session](images/SharedBastion-Win32Conn.png)

### Automation

In order to facilitate easier creation of bastion sessions, it is recommended to use the CLI rather than the Console.  All of the enablement steps are one-time items, so your "daily" connection simply involves running 2 commands from a local shell.

First create a bastion session via the CLI.  This example is for a Windows host on a private subnet, with 3389 open for ingress from the shared VCN:
```
agregory@agregory-mac ~ % oci --profile NACEOCI01 bastion session create-port-forwarding --bastion-id ocid1.bastion.oc1.phx.amaaaaaabv6267iarakybu4vu74ltwrh4k4gqps3uhde5plji73vale6xoqq --display-name AG-Win32-CLI --target-port 3389 --target-resource-details-target-resource-fqdn ag-win22.sub12062013381.agregoryvcn.oraclevcn.com --ssh-public-key-file ~/.ssh/id_rsa.pub

{
  "data": {
    "bastion-id": "ocid1.bastion.oc1.phx.amaaaaaabv6267iarakybu4vu74ltwrh4k4gqps3uhde5plji73vale6xoqq",
    "bastion-name": "sharedbastionphx",
    "bastion-public-host-key-info": null,
    "bastion-user-name": null,
    "display-name": "AG-Win32-CLI",
    "id": "ocid1.bastionsession.oc1.phx.amaaaaaabv6267iakb7oxvdwn6wifscgaoz4wkhe3kc5l5mnuaopctxunhwa",
    <more output>
```

The output contains the OCID (id field) of the established bastion session.  Use it to connect in your shell.  This command will appear to hang, which means that the session is established and you are ready to connect.

```
agregory@agregory-mac ~ % ssh -N -L 3389:ag-win22.sub12062013381.agregoryvcn.oraclevcn.com:3389 -p 22 ocid1.bastionsession.oc1.phx.amaaaaaabv6267iakb7oxvdwn6wifscgaoz4wkhe3kc5l5mnuaopctxunhwa@host.bastion.us-phoenix-1.oci.oraclecloud.com

<hang>
```

Finally, open your client application (could be Windows App, SQL Developer, VSCode, etc) and connect to localhost:port.  Its the same as above:

![Shared Bastion Session](images/SharedBastion-Win32Conn.png)
