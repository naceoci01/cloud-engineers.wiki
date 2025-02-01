# Oracle Integration 3 (OIC)

Here are details on the OIC intance that is shared.  The instance is set to run 24/7.  In addition, it has been tested to run with multiple types of authenticated users for REST and SFTP.  Details below include a PostMan project that will demonstrate use of OAUTH.

**NOTE - Shared instances are in PHX only at this time.**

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

## REST Adapter (OAUTH)

In order to invoke a REST endpoint from OIC, the requirement is to have a confidential app created in the Identity Domain.  We have done this for you, and this section will detail the invocation of the adapter.  This work follows the documentation for [Invoking OIC Flows](https://docs.oracle.com/en/cloud/paas/application-integration/rest-adapter/authenticate-requests-invoking-oic-integration-flows.html) .

### Test Integration

There is a project called `Cloud-Engineering-Shared` where an integration called `Test OAUTH Service Invocation` exists.  This integration simply lists the Object Buckets within the OIC compartment, using Resource Principals.  Calling it via OAUTH demonstrates how we can avoid using API Keys within the tenancy.

### Using Postman

All of the requests are set up using a Postman shared project.  To get access to the shared project, create a Postman account using your `oracle.com` email and then click here:

[PostMan](https://naceoci01-admin-team.postman.co/workspace/1704f888-d3f6-4ff8-a6ee-90223d4fbd99)

Within Postman, you can edi

The assumption is that there a deployed OIC Integration with a Trigger for REST.  An example using the shared OIC instance is as follows:

`https://cloud-engineering-shared-oic-axxduehrw7lz-px.integration.us-phoenix-1.ocp.oraclecloud.com/ic/api/integration/v2/flows/rest/project/CLOUD_ENGINEERING_SHARED/TEST_OAUTH_SERVICE_INVOCATI/1.0/list`

### Creating (or using) a Base64 Header

Per the docs, you use the Confidential App's Client ID and Secret to generate a base64-encoded string to use in order to invoke the OAuth endpoint for an actual access token.

To obtain the Client ID and Secret, log in to the tenancy and [click here for the application](https://cloud.oracle.com/identity/domains/ocid1.domain.oc1..aaaaaaaagq3ren5ge2cm6snyzwpcw2ojpmys4kkzfhj3c7xi43eqq6ozfkia/applications/ocid1.domainapp.oc1.phx.amaaaaaacusexaiancfsxrgis4m42uv34xf5o6uwf7rp5des4te4yxuyrmza?tenant=naceoci01&domain=Default&region=us-phoenix-1)

Copy the Client ID and Secret:

![Client Creds](images/OIC-CC-Creds.png)

Now use base64 (with whitespace removed) to create the header string:

```bash
prompt>>  echo -n "a7102355341048b08d1ab273bbbbad9f:xxxxx-xxxx-xxxx" |base64 -w 0
XXXXMDIzNTUzNDEwNDhiMDhkMWFiMjczYmJiYmFkOWY6YmU1NjZiYzMtZmIwNS00MTNjLTgzMmItY2RiZmZiZDEzZjc5
```

To make things easy, add the value to an environment variable:
```bash
prompt>>> export BASIC="XXXXMDIzNTUzNDEwNDhiMDhkMWFiMjczYmJiYmFkOWY6YmU1NjZiYzMtZmIwNS00MTNjLTgzMmItY2RiZmZiZDEzZjc5"
```
### Invoke the OAuth Access Endpoint

Paste in the following, assuming the environmment variable `BASIC` is in place from the previous step.
```bash
prompt >>> curl -H "Authorization: Basic ${BASIC}" -H 'Content-Type: application/x-www-form-urlencoded;charset=UTF-8' --request POST https://idcs-896afd3fc6ca4e659b896064314abb7e.identity.oraclecloud.com:443/oauth2/v1/token -d 'grant_type=client_credentials&scope=https://8A01FB56E56249E0803F927566344A1E.integration.us-phoenix-1.ocp.oraclecloud.com:443urn:opc:resource:consumer::all'
{"access_token":"ey...some_long_token","token_type":"Bearer","expires_in":3600}
```

Now copy the entire `access_token` into a new environment variable:

```bash
prompt >>> export ACCESS="ey...some_long_token"
```

### Invoke OIC Endpoint

The actual Endpoint URL will come from the Endpoint Metadata section of the OIC Integration:

![Invoke Endpoint](images/OIC-CC-InvokeEndpoint.png)

Copy this link into an environment variable:

```bash
prompt >>> export OIC_URL=the_copied_endpoint_url
```

Invoke using the `ACCESS` and `OIC_URL` as follows:

```bash
prompt >>> curl --location --request GET "${OIC_URL}" --header "Authorization: Bearer ${ACCESS}"
{
  "glossary" : {
    "title" : "foo"
  }
}
```