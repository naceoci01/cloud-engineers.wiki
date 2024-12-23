# Oracle Integration 3 (OIC)

Here are details on the OIC intance that is shared.  The instance is set to run 24/7.

## Details

Compartment: `cloud-engineering-shared / OIC`

### OIC Instance

Name: `cloud-engineering-shared-oic`

Links: [Design Time](https://design.integration.us-phoenix-1.ocp.oraclecloud.com?integrationInstance=cloud-engineering-shared-oic-axxduehrw7lz-px) - [Run Time](https://cloud-engineering-shared-oic-axxduehrw7lz-px.integration.us-phoenix-1.ocp.oraclecloud.com/)

### Process Automation 

Name: `opa-oic-cloud-engineering-shared-oic-1733963190663`

Links: [Designer](https://opaoiccloudengineeringsharedoic173396319066321-axxduehrw7lz-phx.process.oci.oraclecloud.com/process/designer) - [Runtime](https://opaoiccloudengineeringsharedoic173396319066321-axxduehrw7lz-phx.process.oci.oraclecloud.com/process/workspace)

### Visual Builder

Name: `oic_vbcs_cloud-engineering-shared-oic`

Link: [VBCS from OIC](https://oic-vbcs-cloud-engineering-shared-oic-vb-axxduehrw7lz.builder.us-phoenix-1.ocp.oraclecloud.com/ic/builder/)

### File Services

Host: `fs-cloud-engineering-shared-oic-axxduehrw7lz-px.integration.us-phoenix-1.ocp.oraclecloud.com`
IP: `138.1.125.218`
Port: `10150`

File services are enabled, however only OIC Admins can enable individual users.  If you need to use file services, you must create an SSH Keypair and request OIC File Access, providing the public key.  Here is an example of creating a key pair.  Below, you will use the key to connect.

```bash
agregory@agregory-mac ~ % ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/agregory/.ssh/id_ed25519): /Users/agregory/.ssh/id_ed25519_oic
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /Users/agregory/.ssh/id_ed25519_oic
Your public key has been saved in /Users/agregory/.ssh/id_ed25519_oic.pub
The key fingerprint is:
SHA256:j8xnCwhvR5QlAQ07LnDQTWo3HgTJgGAlDrh5h1ASG+o agregory@agregory-mac
The key's randomart image is:
+--[ED25519 256]--+
|O*==.==+o..      |
|O+..+o...+       |
|o=..+ * o        |
|+ o+.+ =         |
| E .o o S        |
|     + = o       |
|      + * +      |
|     . . + .     |
|          .      |
+----[SHA256]-----+
agregory@agregory-mac ~ % ssh-keygen -lf  ~/.ssh/id_ed25519_oic
256 SHA256:j8xnCwhvR5QlAQ07LnDQTWo3HgTJgGAlDrh5h1ASG+o agregory@agregory-mac (ED25519)
```

Once created and uploaded by the OIC Admins, connecting to the SFTP endpoint requires using the key that you created, along with the Address and Port.  See the example SFTP command for the options that work. Options `-o` for user, `-P` for port, and `-i` for private key work.

```bash
agregory@agregory-mac ~ % sftp -i ~/.ssh/id_ed25519_oic -P 10150 -o User=andrew.gregory@oracle.com fs-cloud-engineering-shared-oic-axxduehrw7lz-px.integration.us-phoenix-1.ocp.oraclecloud.com
Connected to fs-cloud-engineering-shared-oic-axxduehrw7lz-px.integration.us-phoenix-1.ocp.oraclecloud.com.
sftp>
```

## Projects

We have created a shared Project that anyone can use, called `Cloud-Engineering-Shared`.  You can also manipulate your oewn projects here.  Take note of the user filter, which you may need to change in order see both your own and the shared projects.

![OIC Project Selection](images/OIC-Projects.png)
