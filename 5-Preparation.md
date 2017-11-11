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
<li>Two <i>rolling ID count</i> RGs for initial and then subsequent CSR 1000v deployments per-zone/service in each region if deploying CSR 1000v VMs from the Azure Marketplace (16.6 image – each VM deployment to a new/empty RG). &nbsp; Child resources:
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

#### Summary (green dashed lines denote RG boundaries):
![](../raw/master/Images/Summary-ResourceGroups.jpg)

<br><br>

### Here is an example RG naming scheme for separate Dev+QA and Prod network/VPN overlays across 3 Azure Regions for a fictional application/service called ‘AAA’:

<br>

- **Storage Accounts - Disks.**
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

- **Storage Accounts – Diagnostics.**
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

- **Public IPs – CSR 1000v Management.**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-pipm-rg&lt;id&gt;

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

- **Public IPs – CSR 1000v 'Outside' Interfaces (optional).**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-pipd-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |    |     |
|     | West Europe | rb-we-aaa-dqa-pipd-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-pipd-rg01 |
|     | East US | rb-eus-aaa-dqa-pipd-rg01 |
|     |     |     |
| AAA - Prod |     |     |
|     | West Europe | rb-we-aaa-prod-pipd-rg01 |
|     | South East Asia | rb-sea-aaa-prod-pipd-rg01 |
|     | East US | rb-eus-aaa-prod-pipd-rg01 |

<br>

- **Connectivity Test VMs and all associated Resources such as Storage Accounts and NICs (optional).**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-tstvm-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |     |     |
|     | West Europe | rb-we-aaa-dqa-tstvm-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-tstvm-rg01 |
|     | East US | rb-eus-aaa-dqa-tstvm-rg01 |
|     |     |     |
| AAA - Prod |     |     |
|     | West Europe | rb-we-aaa-prod-tstvm-rg01 |
|     | South East Asia | rb-sea-aaa-prod-tstvm-rg01 |
|     | East US | rb-eus-aaa-prod-tstvm-rg01 |

<br>

- **CSR 1000v associated Resources - common and static.**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-csrcr-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |    |     |
|     | West Europe | rb-we-aaa-dqa-csrcr-rg01 |
|     | South East Asia | rb-sea-aaa-dqa-csrcr-rg01 |
|     | East US | rb-eus-aaa-dqa-csrcr-rg01 |
|     |     |     |
| AAA - Prod |     |     |
|     | West Europe | rb-we-aaa-prod-csrcr-rg01 |
|     | South East Asia | rb-sea-aaa-prod-csrcr-rg01 |
|     | East US | rb-eus-aaa-prod-csrcr-rg01 |

<br>

- **CSR 1000v VMs - Initial and then subsequent deployments (Azure Marketplace).**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-csrvm-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | CSR 1000v HA Node | RG Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |   |   |   |
|   | West Europe |   |   |
|   |   | A | rb-we-aaa-dqa-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-we-aaa-dqa-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |
|   |   |   |   |
|   | South East Asia |   |   |
|   |   | A | rb-sea-aaa-dqa-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-sea-aaa-dqa-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |
|   |   |   |   |
|   | East US |   |   |
|   |   | A | rb-eus-aaa-dqa-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-eus-aaa-dqa-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |
|   |   |   |   |
|   |   |   |   |
| AAA - Prod |   |   |   |
|   | West Europe |   |   |
|   |   | A | rb-we-aaa-prod-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-we-aaa-prod-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |
|   |   |   |   |
|   | South East Asia |   |   |
|   |   | A | rb-sea-aaa-prod-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-sea-aaa-prod-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |
|   |   |   |   |
|   | East US |   |   |
|   |   | A | rb-eus-aaa-prod-csrvm-rg101 <br> --> &#39;111&#39; --> &#39;121&#39; --> 1n1 |
|   |   | B | rb-eus-aaa-prod-csrvm-rg102 <br> --> &#39;112&#39; --> &#39;122&#39; --> 1n2 |

<br>

**OR**

<br>

- **CSR 1000v VMs (templates in this repo).**
  - Naming Standard = &lt;orgprefix&gt;-&lt;regioncode&gt;-&lt;service&gt;-&lt;stage&gt;-csrvm-rg&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | RG Name Examples |
| --- | --- | --- |
| AAA - Dev and QA |   |   |
|   | West Europe | rb-we-aaa-dqa-csrvm-rg01 |
|   | South East Asia | rb-sea-aaa-dqa-csrvm-rg01 |
|   | East US | rb-eus-aaa-dqa-csrvm-rg01 |
|   |   |   |
| AAA - Prod |   |   |
|   | West Europe | rb-we-aaa-prod-csrvm-rg01 |
|   | South East Asia | rb-sea-aaa-prod-csrvm-rg01 |
|   | East US | rb-eus-aaa-prod-csrvm-rg01 |

<br><br>

### Individual Resource naming examples for the same topology as above:

<br>

- **Storage Accounts – Disks.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;&lt;stage&gt;sadisk&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-sdisk-rg01 | rbweaaadqasadisk01 |
|     | South East Asia | rb-sea-aaa-dqa-sdisk-rg01 | rbneaaadqasadisk01 |
|     | East US | rb-eus-aaa-dqa-sdisk-rg01 | rbeusaaadqasadisk01 |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-sdisk-rg01 | rbweaaaprodsadisk01 |
|     | South East Asia | rb-sea-aaa-prod-sdisk-rg01 | rbneaaaprodsadisk01 |
|     | East US | rb-eus-aaa-prod-sdisk-rg01 | rbeusaaaprodsadisk01 |

<br>

- **Storage Accounts – Diagnostics.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;&lt;stage&gt;sadiag&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-sdiag-rg01 | rbweaaadqasadiag01 |
|     | South East Asia | rb-sea-aaa-dqa-sdiag-rg01 | rbneaaadqasadiag01 |
|     | East US | rb-eus-aaa-dqa-sdiag-rg01 | rbeusaaadqasadiag01 |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-sdiag-rg01 | rbweaaaprodsadiag01 |
|     | South East Asia | rb-sea-aaa-prod-sdiag-rg01 | rbneaaaprodsadiag01 |
|     | East US | rb-eus-aaa-prod-sdiag-rg01 | rbeusaaaprodsadiag01 |

<br>

- **Public IPs - Management.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-pipm&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-dqa-pipm-rg01 | rb-we-aaa-dqa-pipm01 |
|     |     | rb-we-aaa-dqa-pipm-rg01 | rb-we-aaa-dqa-pipm02 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-dqa-pipm-rg01 | rb-sea-aaa-dqa-pipm01 |
|     |     | rb-sea-aaa-dqa-pipm-rg01 | rb-sea-aaa-dqa-pipm02 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-dqa-pipm-rg01 | rb-eus-aaa-dqa-pipm01 |
|     |     | rb-eus-aaa-dqa-pipm-rg01 | rb-eus-aaa-dqa-pipm02 |
|     |     |     |     |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-prod-pipm-rg01 | rb-we-aaa-prod-pipm01 |
|     |     | rb-we-aaa-prod-pipm-rg01 | rb-we-aaa-prod-pipm02 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-prod-pipm-rg01 | rb-sea-aaa-prod-pipm01 |
|     |     | rb-sea-aaa-prod-pipm-rg01 | rb-sea-aaa-prod-pipm02 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-prod-pipm-rg01 | rb-eus-aaa-prod-pipm01 |
|     |     | rb-eus-aaa-prod-pipm-rg01 | rb-eus-aaa-prod-pipm02 |

<br>

- **Public IPs - CSR 1000v Outside Interfaces (Data plane).**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-pipd&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-dqa-pipd-rg01 | rb-we-aaa-dqa-pipd01 |
|     |     | rb-we-aaa-dqa-pipd-rg01 | rb-we-aaa-dqa-pipd02 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-dqa-pipd-rg01 | rb-sea-aaa-dqa-pipd01 |
|     |     | rb-sea-aaa-dqa-pipm-rg01 | rb-sea-aaa-dqa-pipd02 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-dqa-pipd-rg01 | rb-eus-aaa-dqa-pipd01 |
|     |     | rb-eus-aaa-dqa-pipd-rg01 | rb-eus-aaa-dqa-pipd02 |
|     |     |     |     |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-prod-pipd-rg01 | rb-we-aaa-prod-pipd01 |
|     |     | rb-we-aaa-prod-pipd-rg01 | rb-we-aaa-prod-pipd02 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-prod-pipd-rg01 | rb-sea-aaa-prod-pipd01 |
|     |     | rb-sea-aaa-prod-pipd-rg01 | rb-sea-aaa-prod-pipd02 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-prod-pipd-rg01 | rb-eus-aaa-prod-pipd01 |
|     |     | rb-eus-aaa-prod-pipd-rg01 | rb-eus-aaa-prod-pipd02 |

<br>

- **Connectivity Test VMs** (1 per-zone/site for &#39;Inside&#39; subnet or 2 per-zone/site for &#39;Inside&#39; and &#39;DMZ&#39; subnets).
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-tstvm&lt;id&gt;  (15 character limit: &lt;service&gt;&lt;regioncode&gt;tst&lt;id&gt; )

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-tstvm-rg01 | rb-we-aaa-dqa-tstvm01  (15: aaadqawetst1) |
|     | South East Asia | rb-sea-aaa-dqa-tstvm-rg01 | rb-sea-aaa-dqa-tstvm01  (15: aaadqanetst1) |
|     | East US | rb-eus-aaa-dqa-tstvm-rg01 | rb-eus-aaa-dqa-tstvm01  (15: aaadqaeustst1) |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-tstvm-rg01 | rb-we-aaa-prod-tstvm01  (15: aaaprodwetst1) |
|     | South East Asia | rb-sea-aaa-prod-tstvm-rg01 | rb-sea-aaa-prod-tstvm01  (15: aaaprodnetst1) |
|     | East US | rb-eus-aaa-prod-tstvm-rg01 | rb-eus-aaa-prod-tstvm01  (15: aaaprodeustst1) |

<br>

- **Connectivity Test VMs&#39; NICs.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-tstvm&lt;id&gt;-nic&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-tstvm-rg01 | rb-we-aaa-dqa-tstvm01-nic01 |
|     | South East Asia | rb-sea-aaa-dqa-tstvm-rg01 | rb-sea-aaa-dqa-tstvm01-nic01 |
|     | East US | rb-eus-aaa-dqa-tstvm-rg01 | rb-eus-aaa-dqa-tstvm01-nic01 |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-tstvm-rg01 | rb-we-aaa-prod-tstvm01-nic01 |
|     | South East Asia | rb-sea-aaa-prod-tstvm-rg01 | rb-sea-aaa-prod-tstvm01-nic01 |
|     | East US | rb-eus-aaa-prod-tstvm-rg01 | rb-eus-aaa-prod-tstvm01-nic01 |


<br>

- **Availability Sets for CSR 1000v VMs.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-csrvm-as&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-csrvm-rg01 | rb-we-aaa-dqa-csrvm-as01 |
|     | South East Asia | rb-sea-aaa-dqa-csrvm-rg01 | rb-sea-aaa-dqa-csrvm-as01 |
|     | East US | rb-eus-aaa-dqa-csrvm-rg01 | rb-eus-aaa-dqa-csrvm-as01 |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-csrvm-rg01 | rb-we-aaa-prod-csrvm-as01 |
|     | South East Asia | rb-sea-aaa-prod-csrvm-rg01 | rb-sea-aaa-prod-csrvm-as01 |
|     | East US | rb-eus-aaa-prod-csrvm-rg01 | rb-eus-aaa-prod-csrvm-as01 |

Note.  The Marketplace templates for the CSR 1000v do not allow for putting CSR 1000v VMs in Availability Sets as all new deployments go in new/empty RGs.  These resources are added for if you&#39;re using the GitHub repo templates or as a future-proofing exercise should Cisco add the ability to deploy to existing RGs in future releases.

<br>

- **Virtual Networks.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-vn&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe | rb-we-aaa-dqa-csrcr-rg01 | rb-we-aaa-dqa-vn01 |
|     | South East Asia | rb-sea-aaa-dqa-csrcr-rg01 | rb-sea-aaa-dqa-vn01 |
|     | East US | rb-eus-aaa-dqa-csrcr-rg01 | rb-eus-aaa-dqa-vn01 |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe | rb-we-aaa-prod-csrcr-rg01 | rb-we-aaa-prod-vn01 |
|     | South East Asia | rb-sea-aaa-prod-csrcr-rg01 | rb-sea-aaa-prod-vn01 |
|     | East US | rb-eus-aaa-prod-csrcr-rg01 | rb-eus-aaa-prod-vn01 |

<br>

- **Subnets**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-vn&lt;id&gt;-sn&lt;id&gt;  (If ER = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-vn&lt;id&gt;-gwsn01 )

| Service/App Zone | Azure Region ('Site') | Parent RG | Parent VNET | Resource Name Examples |
| --- | --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |     |
|     | West Europe | rb-we-aaa-dqa-csrcr-rg01 | rb-we-aaa-dqa-vn01 |     |
|     |     |     |     | rb-we-aaa-dqa-vn01-sn01 |
|     |     |     |     | rb-we-aaa-dqa-vn01-sn02 |
|     |     |     |     | rb-we-aaa-dqa-vn01-sn03 |
|     |     |     |     | rb-we-aaa-dqa-vn01-sn04 |
|     |     |     |     | rb-we-aaa-dqa-vn01-gwsn01 |
|     |     |     |     |     |
|     | South East Asia | rb-sea-aaa-dqa-csrcr-rg01 | rb-sea-aaa-dqa-vn01 |     |
|     |     |     |     | rb-sea-aaa-dqa-vn01-sn01 |
|     |     |     |     | rb-sea-aaa-dqa-vn01-sn02 |
|     |     |     |     | rb-sea-aaa-dqa-vn01-sn03 |
|     |     |     |     | rb-sea-aaa-dqa-vn01-sn04 |
|     |     |     |     | rb-sea-aaa-dqa-vn01-gwsn01 |
|     |     |     |     |     |
|     | East US | rb-eus-aaa-dqa-csrcr-rg01 | rb-eus-aaa-dqa-vn01 |     |
|     |     |     |     | rb-eus-aaa-dqa-vn01-sn01 |
|     |     |     |     | rb-eus-aaa-dqa-vn01-sn02 |
|     |     |     |     | rb-eus-aaa-dqa-vn01-sn03 |
|     |     |     |     | rb-eus-aaa-dqa-vn01-sn04 |
|     |     |     |     | rb-eus-aaa-dqa-vn01-gwsn01 |
|     |     |     |     |     |
|     |     |     |     |     |
| AAA - Prod |     |     |     |     |
|     | West Europe | rb-we-aaa-prod-csrcr-rg01 | rb-we-aaa-prod-vn01 |     |
|     |     |     |     | rb-we-aaa-prod-vn01-sn01 |
|     |     |     |     | rb-we-aaa-prod-vn01-sn02 |
|     |     |     |     | rb-we-aaa-prod-vn01-sn03 |
|     |     |     |     | rb-we-aaa-prod-vn01-sn04 |
|     |     |     |     | rb-we-aaa-prod-vn01-gwsn01 |
|     |     |     |     |     |
|     | South East Asia | rb-sea-aaa-prod-csrcr-rg01 | rb-sea-aaa-prod-vn01 |     |
|     |     |     |     | rb-sea-aaa-prod-vn01-sn01 |
|     |     |     |     | rb-sea-aaa-prod-vn01-sn02 |
|     |     |     |     | rb-sea-aaa-prod-vn01-sn03 |
|     |     |     |     | rb-sea-aaa-prod-vn01-sn04 |
|     |     |     |     | rb-sea-aaa-prod-vn01-gwsn01 |
|     |     |     |     |     |
|     | East US | rb-eus-aaa-prod-csrcr-rg01 | rb-eus-aaa-prod-vn01 |     |
|     |     |     |     | rb-eus-aaa-prod-vn01-sn01 |
|     |     |     |     | rb-eus-aaa-prod-vn01-sn02 |
|     |     |     |     | rb-eus-aaa-prod-vn01-sn03 |
|     |     |     |     | rb-eus-aaa-prod-vn01-sn04 |
|     |     |     |     | rb-eus-aaa-prod-vn01-gwsn01 |

<br>

- **UDR Tables.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-udrvn&lt;id&gt;sn&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Linked Subnet | Resource Name Examples |
| --- | --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |     |
|     | West Europe | rb-we-aaa-dqa-csrcr-rg01 |     |     |
|     |     |     | rb-we-aaa-dqa-vn01-sn01 | rb-we-aaa-dqa-udrvn01sn01 |
|     |     |     | rb-we-aaa-dqa-vn01-sn02 | rb-we-aaa-dqa-udrvn01sn02 |
|     |     |     | rb-we-aaa-dqa-vn01-sn03 | rb-we-aaa-dqa-udrvn01sn03 |
|     |     |     | rb-we-aaa-dqa-vn01-sn04 | rb-we-aaa-dqa-udrvn01sn04 |
|     |     |     | rb-we-aaa-dqa-vn01-gwsn01 | rb-we-aaa-dqa-udrvn01gwsn01 |
|     |     |     |     |     |
|     | South East Asia | rb-sea-aaa-dqa-csrcr-rg01 |     |     |
|     |     |     | rb-sea-aaa-dqa-vn01-sn01 | rb-sea-aaa-dqa-udrvn01sn01 |
|     |     |     | rb-sea-aaa-dqa-vn01-sn02 | rb-sea-aaa-dqa-udrvn01sn02 |
|     |     |     | rb-sea-aaa-dqa-vn01-sn03 | rb-sea-aaa-dqa-udrvn01sn03 |
|     |     |     | rb-sea-aaa-dqa-vn01-sn04 | rb-sea-aaa-dqa-udrvn01sn04 |
|     |     |     | rb-sea-aaa-dqa-vn01-gwsn01 | rb-sea-aaa-dqa-udrvn01gwsn01 |
|     |     |     |     |     |
|     | East US | rb-eus-aaa-dqa-csrcr-rg01 |     |     |
|     |     |     | rb-eus-aaa-dqa-vn01-sn01 | rb-eus-aaa-dqa-udrvn01sn01 |
|     |     |     | rb-eus-aaa-dqa-vn01-sn02 | rb-eus-aaa-dqa-udrvn01sn02 |
|     |     |     | rb-eus-aaa-dqa-vn01-sn03 | rb-eus-aaa-dqa-udrvn01sn03 |
|     |     |     | rb-eus-aaa-dqa-vn01-sn04 | rb-eus-aaa-dqa-udrvn01sn04 |
|     |     |     | rb-eus-aaa-dqa-vn01-gwsn01 | rb-eus-aaa-dqa-udrvn01gwsn01 |
|     |     |     |     |     |
|     |     |     |     |     |
| AAA - Prod |     |     |     |     |
|     | West Europe | rb-we-aaa-prod-csrcr-rg01 |     |     |
|     |     |     | rb-we-aaa-prod-vn01-sn01 | rb-we-aaa-prod-udrvn01sn01 |
|     |     |     | rb-we-aaa-prod-vn01-sn02 | rb-we-aaa-prod-udrvn01sn02 |
|     |     |     | rb-we-aaa-prod-vn01-sn03 | rb-we-aaa-prod-udrvn01sn03 |
|     |     |     | rb-we-aaa-prod-vn01-sn04 | rb-we-aaa-prod-udrvn01sn04 |
|     |     |     | rb-we-aaa-prod-vn01-gwsn01 | rb-we-aaa-prod-udrvn01gwsn01 |
|     |     |     |     |     |
|     | South East Asia | rb-sea-aaa-prod-csrcr-rg01 |     |     |
|     |     |     | rb-sea-aaa-prod-vn01-sn01 | rb-sea-aaa-prod-udrvn01sn01 |
|     |     |     | rb-sea-aaa-prod-vn01-sn02 | rb-sea-aaa-prod-udrvn01sn02 |
|     |     |     | rb-sea-aaa-prod-vn01-sn03 | rb-sea-aaa-prod-udrvn01sn03 |
|     |     |     | rb-sea-aaa-prod-vn01-sn04 | rb-sea-aaa-prod-udrvn01sn04 |
|     |     |     | rb-sea-aaa-prod-vn01-gwsn01 | rb-sea-aaa-prod-udrvn01gwsn01 |
|     |     |     |     |     |
|     | East US | rb-eus-aaa-prod-csrcr-rg01 |     |     |
|     |     |     | rb-eus-aaa-prod-vn01-sn01 | rb-eus-aaa-prod-udrvn01sn01 |
|     |     |     | rb-eus-aaa-prod-vn01-sn02 | rb-eus-aaa-prod-udrvn01sn02 |
|     |     |     | rb-eus-aaa-prod-vn01-sn03 | rb-eus-aaa-prod-udrvn01sn03 |
|     |     |     | rb-eus-aaa-prod-vn01-sn04 | rb-eus-aaa-prod-udrvn01sn04 |
|     |     |     | rb-eus-aaa-prod-vn01-gwsn01 | rb-eus-aaa-prod-udrvn01gwsn01 |

<br>

- **CSR 1000v VMs - Azure Marketplace.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-csrvm&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-dqa-csrvm-rg101 | rb-we-aaa-dqa-csrvm101 |
|     |     | rb-we-aaa-dqa-csrvm-rg102 | rb-we-aaa-dqa-csrvm102 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-dqa-csrvm-rg101 | rb-sea-aaa-dqa-csrvm101 |
|     |     | rb-sea-aaa-dqa-csrvm-rg102 | rb-sea-aaa-dqa-csrvm102 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-dqa-csrvm-rg101 | rb-eus-aaa-dqa-csrvm101 |
|     |     | rb-eus-aaa-dqa-csrvm-rg102 | rb-eus-aaa-dqa-csrvm102 |
|     |     |     |     |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-prod-csrvm-rg101 | rb-we-aaa-prod-csrvm101 |
|     |     | rb-we-aaa-prod-csrvm-rg102 | rb-we-aaa-prod-csrvm102 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-prod-csrvm-rg101 | rb-sea-aaa-prod-csrvm101 |
|     |     | rb-sea-aaa-prod-csrvm-rg102 | rb-sea-aaa-prod-csrvm102 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-prod-csrvm-rg101 | rb-eus-aaa-prod-csrvm101 |
|     |     | rb-eus-aaa-prod-csrvm-rg102 | rb-eus-aaa-prod-csrvm102 |

<br>

**OR**

<br>

- **CSR 1000v VMs – This repo's templates.**
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-csrvm&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Parent RG | Resource Name Examples |
| --- | --- | --- | --- |
| AAA - Dev and QA |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-dqa-csrvm-rg01 |     |
|     |     |     | rb-we-aaa-dqa-csrvm101 |
|     |     |     | rb-we-aaa-dqa-csrvm102 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-dqa-csrvm-rg01 |     |
|     |     |     | rb-sea-aaa-dqa-csrvm101 |
|     |     |     | rb-sea-aaa-dqa-csrvm102 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-dqa-csrvm-rg01 |     |
|     |     |     | rb-eus-aaa-dqa-csrvm101 |
|     |     |     | rb-eus-aaa-dqa-csrvm102 |
|     |     |     |     |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-prod-csrvm-rg01 |     |
|     |     |     | rb-we-aaa-prod-csrvm101 |
|     |     |     | rb-we-aaa-prod-csrvm102 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-prod-csrvm-rg01 |     |
|     |     |     | rb-sea-aaa-prod-csrvm101 |
|     |     |     | rb-sea-aaa-prod-csrvm102 |
|     |     |     |     |
|     | East US |     |     |
|     |     | rb-eus-aaa-prod-csrvm-rg01 |     |
|     |     |     | rb-eus-aaa-prod-csrvm101 |
|     |     |     | rb-eus-aaa-prod-csrvm102 |


<br>

- CSR VM NIC (4 NIC SKU + This repo's templates).
  - Naming Standard = &lt;orgprefix&gt;&lt;regioncode&gt;&lt;service&gt;-&lt;stage&gt;-csrvm&lt;id&gt;-nic&lt;id&gt;

| Service/App Zone | Azure Region ('Site') | Associated CSR 1000v VM | Resource Name Examples |
| --- | --- | --- | --- |
|     |     |     |     |
| AAA - Dev and QA |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-dqa-csrvm-rg101 |     |
|     |     |     | rb-we-aaa-dqa-csrvm101-nic01 |
|     |     |     | rb-we-aaa-dqa-csrvm101-nic02 |
|     |     |     | rb-we-aaa-dqa-csrvm101-nic03 |
|     |     |     | rb-we-aaa-dqa-csrvm101-nic04 |
|     |     | rb-we-aaa-dqa-csrvm-rg102 |     |
|     |     |     | rb-we-aaa-dqa-csrvm102-nic01 |
|     |     |     | rb-we-aaa-dqa-csrvm102-nic02 |
|     |     |     | rb-we-aaa-dqa-csrvm102-nic03 |
|     |     |     | rb-we-aaa-dqa-csrvm102-nic04 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-dqa-csrvm-rg101 |     |
|     |     |     | rb-sea-aaa-dqa-csrvm101-nic01 |
|     |     |     | rb-sea-aaa-dqa-csrvm101-nic02 |
|     |     |     | rb-sea-aaa-dqa-csrvm101-nic03 |
|     |     |     | rb-sea-aaa-dqa-csrvm101-nic04 |
|     |     | rb-sea-aaa-dqa-csrvm-rg102 |     |
|     |     |     | rb-sea-aaa-dqa-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-dqa-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-dqa-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-dqa-csrvm102-nic01 |
|     |     |     |     |
|     |     | rb-eus-aaa-dqa-csrvm-rg101|     |
|     |     |     | rb-eus-aaa-dqa-csrvm101-nic01 |
|     |     |     | rb-eus-aaa-dqa-csrvm101-nic02 |
|     |     |     | rb-eus-aaa-dqa-csrvm101-nic03 |
|     |     |     | rb-eus-aaa-dqa-csrvm101-nic04 |
|     |     | rb-eus-aaa-dqa-csrvm-rg102|     |
|     |     |     | rb-eus-aaa-dqa-csrvm102-nic01 |
|     |     |     | rb-eus-aaa-dqa-csrvm102-nic02 |
|     |     |     | rb-eus-aaa-dqa-csrvm102-nic03 |
|     |     |     | rb-eus-aaa-dqa-csrvm102-nic04 |
|     |     |     |     |
|     |     |     |     |
| AAA - Prod |     |     |     |
|     | West Europe |     |     |
|     |     | rb-we-aaa-prod-csrvm-rg101 |     |
|     |     |     | rb-we-aaa-prod-csrvm101-nic01 |
|     |     |     | rb-we-aaa-prod-csrvm101-nic02 |
|     |     |     | rb-we-aaa-prod-csrvm101-nic03 |
|     |     |     | rb-we-aaa-prod-csrvm101-nic04 |
|     |     | rb-we-aaa-prod-csrvm-rg102 |     |
|     |     |     | rb-we-aaa-prod-csrvm102-nic01 |
|     |     |     | rb-we-aaa-prod-csrvm102-nic02 |
|     |     |     | rb-we-aaa-prod-csrvm102-nic03 |
|     |     |     | rb-we-aaa-prod-csrvm102-nic04 |
|     |     |     |     |
|     | South East Asia |     |     |
|     |     | rb-sea-aaa-prod-csrvm-rg101 |     |
|     |     |     | rb-sea-aaa-prod-csrvm101-nic01 |
|     |     |     | rb-sea-aaa-prod-csrvm101-nic02 |
|     |     |     | rb-sea-aaa-prod-csrvm101-nic03 |
|     |     |     | rb-sea-aaa-prod-csrvm101-nic04 |
|     |     | rb-sea-aaa-prod-csrvm-rg102 |     |
|     |     |     | rb-sea-aaa-prod-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-prod-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-prod-csrvm102-nic01 |
|     |     |     | rb-sea-aaa-prod-csrvm102-nic01 |
|     |     |     |     |
|     |     | rb-eus-aaa-prod-csrvm-rg101|     | 
|     |     |     | rb-eus-aaa-prod-csrvm101-nic01 |
|     |     |     | rb-eus-aaa-prod-csrvm101-nic02 |
|     |     |     | rb-eus-aaa-prod-csrvm101-nic03 |
|     |     |     | rb-eus-aaa-prod-csrvm101-nic04 |
|     |     | rb-eus-aaa-prod-csrvm-rg102|     |
|     |     |     | rb-eus-aaa-prod-csrvm102-nic01 |
|     |     |     | rb-eus-aaa-prod-csrvm102-nic02 |
|     |     |     | rb-eus-aaa-prod-csrvm102-nic03 |
|     |     |     | rb-eus-aaa-prod-csrvm102-nic04 |

<br>