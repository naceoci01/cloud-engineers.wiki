# Using OCI Functions

We have enabled OCI Functions within the tenancy, which you can use from within your own compartment.  Functions require setup from either Cloud Shell or Local Laptop, but either are supported and work with our tenancy.

## Basic Setup

Follow the guides here:  [Functions Getting Started](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsquickstartguidestop.htm)

We recommend Cloud Shell, but it is possible to use your local host.  Oracle does not allow Docker on our computers, so you must use Rancher Desktop.  Once running, it is similar to docker.

If running locally, we recommend installing `fn` via Homebrew on Mac or similar package installer on other platforms.  

## Caveats to note
* For OCI Login via Docker, we have an Identity Domain.  Your Docker Login will look like this: `docker login -u 'axxduehrw7lz/cloud-engineering-domain/andrew.gregory@oracle.com' phx.ocir.io`
* DO NOT create policies yet - these are here for you already at the tenancy level. 

## Step Detail

1) Create VCN in your compartment
2) Create Auth Token for your user
3) Create Function App in your compartment (use your VCN)
4) Open Cloud Shell
5) Jot down your compartment OCID
6) Docker Login
```bash
cloud shell>> docker login -u 'axxduehrw7lz/cloud-engineering-domain/andrew.gregory@oracle.com' -p '<auth-code>' phx.ocir.io
WARNING! Using --password via the CLI is insecure. Use --password-stdin.
WARNING! Your password will be stored unencrypted in /home/andrew_gre/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

7) Update FN Context
```bash
cloud shell>> fn update context oracle.compartment-id <ocid1.compartment.oc1..your-ocid>
cloud shell>> fn update context oracle.image-compartment-id <ocid1.compartment.oc1..your-ocid>
cloud shell>> fn update context registry phx.ocir.io/axxduehrw7lz/<your-repo-name>
```

8) Clone Function Samples for starting point
```bash
cloud shell>> git clone https://github.com/oracle-samples/oracle-functions-samples.git
```

9) CD to a directory, and deploy
```bash
cloud shell>> cd oracle-functions-samples/samples/helloworld/python
cloud shell>> fn deploy --app AG-FunctionsApp
Deploying hello-python to app: AG-FunctionsApp
....
Successfully created function: hello-python with phx.ocir.io/axxduehrw7lz/ag-repo/hello-python:0.0.2
```

10) Invoke the function (shown here without and with argument)
```bash
cloud shell>> fn invoke AG-FunctionsApp hello-python
{"message": "Hello World"}

cloud shell>> echo '{"name": "andrew"}' | fn invoke AG-FunctionsApp hello-python
{"message": "Hello andrew"}
```

## Advanced

If connecting to OCI Services, additional steps are needed to allow your function to interact with OCI APIs.  Even though your OCI user can do something (ie manipulate object storage, call notifications), the function is operating with no identity until it is a member of a dynamic group with a policy added.

### Dynamic Group

The Cloud Samples documentation refers to creation of a compartment-based dynamic group like this:
`ALL {resource.type = 'fnfunc', resource.compartment.id = 'ocid1.compartment.oc1..aaaaaaaamnzulntwzxpawkp3e23dxahqbvsuov4zdgk6xi2sii3hd2py2kma'}`

**YOU DO NOT NEED TO DO THIS!! There is a global and generic Dyanmic Group called `all-functions-DG`.  This dynamic group can be given policy-permissions per compartment, and your function will operate under this Dynamic Group.**

### Policy

Policy creation is discouraged unless needed.  For OCI Functions, you may need to add a policy in your compartment, in order to allow access for the `all-functions-DG` dynamic group to operate on resources within your compartment.  There is already a policy statement in place in order to allow *most* access to resources within the `cloud-engineering` compartment tree, but more can be added.  READ: Try your function before adding a policy, and ASK in the slack channel if there are questions.

### Example OCI API Call

The following example shows calling a function (ONS Notifications) WITHOUT any new Dynamic Group or Policy.  Because there is already a DG covering all functions, and because there is already a policy statement within `cloud-engineering-FUNCTIONS-policy` as such:
`allow dynamic-group 'cloud-engineering-domain'/'all-functions-DG' to manage ons-family in compartment cloud-engineering`
This allows the deployed function to all OCI Notifications.

Other OCI APIs may not be covered, but can be with a message to the slack channel.
