# Preparing for a deployment

<br>

## An Azure Resource Group (RG) and Resource naming convention is needed that allows for:

<ol>
<li>A set of RGs per-zone/service in each region deployed to.
<ul>
<li>Storage Accounts - Disks.
<li>Storage Accounts - Diagnostics.
<li>Public IPs (if applicable).
<li>Connectivity Test VMs inc. any associated Resources such as NICs (optional).
</ul>
<li>A primary CSR 1000v RG per-zone/service in each region to be deployed to. &nbsp; Child resources:
<ul>
<li>Virtual Networks.
<li>User Defined Route Tables.
</ul>
<li>Two _rolling ID count_ RGs for initial and then subsequent CSR 1000v deployments per-zone/service in each region if deploying CSR 1000v VMs from the Azure Marketplace (16.6 image – each VM deployment to a new/empty RG). &nbsp; Child resources:
<ul>
<li>CSR 1000v VMs – A and B nodes.
<li>CSR 1000v NICs.
<li>CSR 1000v ‘Nic-0’ NSGs.
</ul>
</ol>

**OR**

<ol START="3">
<li>One RG for CSR 1000v deployments per-zone/service in each region if deploying CSR 1000v VMs using the templates in this repository (16.4 image with an Availability Set in the same RG). &nbsp; Child Resources:
<ul>
<li>CSR 1000v VMs – A and B nodes.
<li>CSR 1000v NICs.
<li>CSR 1000v ‘nic01’ NSGs.
<li>Availability Sets.
</ul>
</ol>

<br>

#### Summary:
![](../raw/master/Images/Summary-ResourceGroups.jpg)

<br><br>

### Here is an example RG naming scheme for separate Dev+QA and Prod network/VPN overlays across 3 Azure Regions for a fictional application/service called ‘AAA’:

<br>

- Storage Accounts - Disks.
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-sdisk-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |     |     |
|     | West Europe | rb-we-aaa-dqa-sdisk-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-sdisk-rg01 |
|     | East US | rb-eus-aaa-dqa-sdisk-rg01 |
|     |     |     |
| AAA – Prod |     |     |
|     | West Europe | rb-we-aaa-prod-sdisk-rg01 |
|     | South East Asia | rb-sea-aaa-prod-sdisk-rg01 |
|     | East US | rb-eus-aaa-prod-sdisk-rg01 |

<br>

- Storage Accounts – Diagnostics.
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-sdiag-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |     |     |
|     | West Europe | rb-we-aaa-dqa-sdiag-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-sdiag-rg01 |
|     | East US | rb-eus-aaa-dqa-sdiag-rg01 |
|     |     |     |
| AAA – Prod |     |     |
|     | West Europe | rb-we-aaa-prod-sdiag-rg01 |
|     | South East Asia | rb-sea-aaa-prod-sdiag-rg01 |
|     | East US | rb-eus-aaa-prod-sdiag-rg01 |

Note. &nbsp; At this time, the Marketplace template for the CSR 1000v does not allow you to put CSR 1000v boot diagnostics logs in a separate storage account to the OS disks. &nbsp; These resource groups names are added for if you want to subsequently move the logging destination or if you're using this repo's templates.

<br>

- Public IPs – CSR 1000v Management.
  - Naming Standard = **&lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-pipm-rg&lt;id&gt;**

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |    |     |
|     | West Europe | rb-we-aaa-dqa-pipm-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-pipm-rg01 |
|     | East US | rb-eus-aaa-dqa-pipm-rg01 |
|     |     |     |
| AAA - Prod |     |     |
|     | West Europe | rb-we-aaa-prod-pipm-rg01 |
|     | South East Asia | rb-sea-aaa-prod-pipm-rg01 |
|     | East US | rb-eus-aaa-prod-pipm-rg01 |

<br>
