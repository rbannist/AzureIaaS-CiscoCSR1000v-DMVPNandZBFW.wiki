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

<br>

### An example RG naming scheme for separate Dev+QA and Prod network/VPN overlays across 3 Azure Regions for a fictional application/service called ‘AAA’:

