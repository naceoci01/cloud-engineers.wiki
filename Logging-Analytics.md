OCI Logging Analytics is a major component of Oracle's O&M strategy.  It can process and sift through 100s of types of logs, allowing you to find a "needle in a haystack".  

OCI Logging Analytics is enabled across the NACEOCI01 tenancy in various locations.  Engineers generally are allowed to create Log Groups, Service Connectors, and Dashboards anywhere within the `cloud-engineering` compartment.  In other parts of the tenancy, engineers can read and demo existing logs.

Additionally, within your compartment, you are free to create Entity objects, extend OOTB parsers, create Fields and Labels, create custom metrics, define your own dashboards, and pull in logs from your VMs, Databases, and other sources.

This document doesn't cover all potential use cases, but many have been tested already.  Please refer to the Logging Analytics documentation for any specifics.

## Creating a Log Group

Create a Log Analytics Log Group in YOUR compartment within the `cloud-engineering` compartment.  It is possible to upload logs either via management agents, installed on Compute Instances, or via Service Connector.  You can create Service Connectors in your compartment, with a target of Logging Analytics.  Prior to doing this, please create a Log Group within Logging Analyics.

**NOTE: Is is not required to create a policy within the Service Connector.  Although it says this is needed, the following EXISTING policy statement covers all service connectors**

```
allow any-user to {LOG_ANALYTICS_LOG_GROUP_UPLOAD_LOGS} in compartment cloud-engineering where request.principal.type='serviceconnector' // Catch all for Service Connector to Logging Analytics
```
## Ingesting Logs

This document is not meant to replace existing documentation, but shows how the typical methods of ingesting logs are enabled in the tenancy.  Specific policy statements were added in order to prevent engineers from having to add policies within individual compartments.

### Connector Hub

Using a Connector Hub is a typical path - Logs are generated to OCI Logging Service (example VCN Flow Logs), and then are automatically picked up and sent via the Connector Hub to Logging Analytics, and then are visible.

[This blog from 2021](https://blogs.oracle.com/observability/post/how-to-ingest-oci-vcn-flow-logs-into-oci-logging-analytics) covers ingesting flow logs, and works within our tenancy.

### Oracle Cloud Agent on VM

Using Oracle Management Agent to upload logs works in our tenancy.  Read through the [documentation here](https://docs.oracle.com/en/cloud/paas/logging-analytics/laagt/#step_two), but remember that you DO NOT need to add any policy statements to get this working.

It has been tested to configure Logging Analytics on VM Instances via Oracle Cloud Agent -> Oracle Management Agent and then with Agent Plugin for Logging Analytics.  Reach out on Slack if you need help configuring this.  

## Working Examples within NACEOCI01

Several Logging Analytics examples exist.  

- ExaCS Logs for VCN, VM Linux Logs, Load Balancers all in one place [here](https://cloud.oracle.com/loganalytics/explorer?jobId=ec36acdb-a917-eac1-c2a3-1076fde3d4f2&region=us-phoenix-1)
- OCI Audit Logs Dashboard for PHX [here](https://cloud.oracle.com/loganalytics/dashboards?id=OOBD-log-analytics-SOC-AUDIT-11&comp=ocid1.tenancy.oc1..aaaaaaaaym4bdw2ixry2j5njloudpbmer3hu3epvthxzk4aqzcymk5vfku6q&scopeFilters=lg%3Aroot%2Ctrue%3Brs%3Aroot%2Ctrue%3Brg%3Aus-phoenix-1&time=l60m&region=us-phoenix-1)
- OIC Integration Health dashboard for Shared PHX OIC Intances [here](https://cloud.oracle.com/loganalytics/dashboards?id=OOBD-log-analytics-OIHOOIC&comp=ocid1.compartment.oc1..aaaaaaaafaf5ex3s5spcxgzeqg3uovyjufdoioiy2pedteclojvlzyk66jmq&scopeFilters=lg%3Aocid1.compartment.oc1..aaaaaaaab5gmj3fmynb52igok7sfvp44ysu56zfjivoyyxia5eldvqpr5c4q%2Ctrue%3Brs%3Aocid1.compartment.oc1..aaaaaaaafaf5ex3s5spcxgzeqg3uovyjufdoioiy2pedteclojvlzyk66jmq%2Ctrue%3Brg%3Aus-phoenix-1&time=l60m&region=us-phoenix-1)

### Setting up VCN Flow Logs

Setting up VCN Flow Logs for Logging Analytics for your VCN is a few easy steps.

1) Using Network -> Network Command Center -> Flow Logs to enable your VCN for Flow Log creation.  You may need to create a Log Group and Capture Filter as part of the wizard.
2) Within Logging Analytics -> Administration -> Log Groups, set up a Log Group within YOUR compartment.
3) Create a Connector Hub in YOUR compartment using Logging as Source and Logging Analytics as Target.  Choose the Log(s) within your VCN Flow Logs Log Group as source, and the Logging Analytics Log Group as the target, then enable the connector.
4) Generate some activity within your VCN (start an instance for example)
5) Use Logging Analytics Dashboard for VCN Flow logs within YOUR compartment

The process is similar for other services, although dashboards only exist for some things.

### Other Services that work

API Gateway - will work with Logging Analytics Dashboard
Object Storage - Set up OSS Logging within your compartment, Connector Hub to your own Log Group, and then analyze usage patterns.
GoldenGate
Oracle Kubernetes - follow [this doc](https://docs.oracle.com/en/solutions/kubernetes-oke-logging-analytics/index.html)
Postgres - Logging is already configured
