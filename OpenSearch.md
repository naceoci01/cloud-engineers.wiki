We have deployed a shared OpenSearch cluster in PHX region, which all engineers can use.

## Policy and User

OpenSearch cluster does not require any specific policy to use, and the resource itself (and the password in the vault) is readable within the `cloud-engineering-shared / OpenSearch` compartment.  

[OpenSearch](https://cloud.oracle.com/opensearch/clusters/ocid1.opensearchcluster.oc1.phx.amaaaaaabv6267ia6dhxp6ol3azozgohefdlecm6uvzm6jhyvm42kznyfzma?region=us-phoenix-1)

## User and Password

Username: `cloudeng`
Password: <stored in `ocid1.vaultsecret.oc1.phx.amaaaaaabv6267iakar7z55zadtshecd7rmdkuonhqqtqqo3qx25pfqt27aq`>

This user can be used in REST API calls, such as those behind the API Gateway, explained in the lab below.

## Connecting

To connect to OpenSearch, you have a couple of options, namely from a VM in your VCN, or from your PC via a bastion.

### Via DRG

To connect via DRG, follow the standard steps of connecting to the [Phoenix DRG](./Dynamic-Routing-Gateway), with the following specifics:

- Add the OpenSeach VCN Private View to your VCN's DNS Resolver
- Allow egress on port 5601 from your VCN (or egress-all)
- Route to OpenSearch VCN `172.17.105.0/24` from your private route table

## via Bastion

In order to access the OpenSearch API from the public internet, you must use the existing bastion located in the same compartment as OpenSearch.  Establish a session by creating a port forward on port `5601` and the IP shown.  You can also use the API endpoint host.

![OpenSearch Bastion](images/OpenSearch-BastionSession.png)

Then use that bastion command in your local shell.  It may appear to hang, but that is normal.

**NOTE - your ssh command will be different and must use `-i <key file>` if your key is not the default.**

```
agregory@agregory-mac ~ % ssh  -N -L localhost:5601:172.17.105.194:5601 -p 22 ocid1.bastionsession.oc1.phx.amaaaaaabv6267ia5itkbnfdfo3uhhh6o6acxvc2fsg6hvsu5gbdgd4r6j3q@host.bastion.us-phoenix-1.oci.oraclecloud.com

(hang)
```

Now connect via a browser to [https://localhost:5601](https://localhost:5601) and log in.

## LiveLab

Using this shared OpenSearch Cluster, along with shared OIC3 and shared Visual Builder, the following was completed within our tenancy.

[LiveLab](https://apexapps.oracle.com/pls/apex/r/dbpm/livelabs/run-workshop?p210_wid=3442&p210_wec=&session=1089220978932)

The following notes apply:
- No new Dynamic Group or Policy is required - it exists already
- OIC Agent is running in OIC compartment