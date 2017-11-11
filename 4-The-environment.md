# The environment/topology that this guide centres on

<br>

## A high-level view of what this guide helps you build:

![](../raw/master/Images/Diagram-HighLevel.jpg)

<br>

The green cloud = the Azure backbone network with the perimeter line of the cloud representing the connection of an Azure NIC into a VNet + Subnet.

<br>

Each green line denotes a connection from a 'Gigabit' interface or a Loopback interface on each CSR 1000v:
<ol>
<li>Gigabit1 = 'Management' (not shown - same path as 'Outside')
<li>Gigabit2 = 'Outside'
<li>Gigabit3 = 'DMZ'
<li>Gigabit4 = 'Inside'
</ol>

<br>

All blue lines represent logical 'overlay' networks that are formed over the green 'underlay' paths.

<br>

Each of the thick blue lines leaving each router and meeting inside the cloud represent a mGRE tunnel interface that dynamic tunnels will be built over.  2 colours = 2 separate topologies for 'Dev and QA' and 'Prod'.

<br>

Lastly, the darker thick blue lines between pairs of routers represent VXLAN GPE tunnels.

<br><br>

## A view of a single stage's resources in a single site from an Azure perspective:

![](../raw/master/Images/Diagram-1Site1Stage.jpg)

<br>

Each of the subnets has a User Defined Route (UDR) table attached.  Here are the routes that will be added:

| **Attached Subnet** | **Routes** |
| --- | --- |
| Management |    |
|    | none |
|    |    |
| Outside |    |
|    | DMZ prefix via CSR 1000v Outside (Gig2) interface IP address |
|    | Inside prefix via CSR 1000v Outside (Gig2) interface IP address |
|    |    |
| DMZ |    |
|    | 0.0.0.0/0 via CSR 1000v DMZ (Gig3) interface IP address |
|    | Outside prefix via CSR 1000v DMZ (Gig3) interface IP address |
|    | Inside prefix via CSR 1000v DMZ (Gig3) interface IP address |
|    |    |
| Inside |    |
|    | 0.0.0.0/0 via CSR 1000v DMZ (Gig4) interface IP address |
|    | Outside prefix via CSR 1000v DMZ (Gig4) interface IP address |
|    | DMZ prefix via CSR 1000v DMZ (Gig4) interface IP address |

<br>