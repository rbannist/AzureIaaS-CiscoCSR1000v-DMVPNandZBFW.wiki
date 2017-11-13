<br><br><br><br>

# What is DMVPN and what are its USPs?

<br>

Take 3 sites, each with a pair of Active/Active HA routers. &nbsp; A small network. &nbsp; When using _normal_ IPSec site-to-site VPNs to build a full mesh of encrypted tunnels the following is needed:

<ul><li>24 tunnel interfaces.<li>12 subnets.<li>24 IP addresses.</ul>

<br>

#### Full mesh (blue lines denote 'overlay' tunnels over the green 'underlay'):
![](../raw/master/Images/Diagram-Mesh-1.jpg)

<br>

#### Full mesh - _Site 2 to Site 3_ traffic flow (red line):
![](../raw/master/Images/Diagram-Mesh-2.jpg)

<br>

If a choice is made to build a partial mesh instead - resulting in less tunnel interfaces and therefore less subnets and IP addresses - then hair-pinning of traffic, via a _central site_ in cases when sites with IP flows between them don't have direct site-to-site VPNs, must be accepted.

#### Partial mesh:
![](../raw/master/Images/Diagram-Mesh-3.jpg)

<br>

#### Partial mesh - _Site 2 to Site 3_ traffic flow:
![](../raw/master/Images/Diagram-Mesh-4.jpg)

<br>

A partial mesh results in:
<ol>
<li>Extra bandwidth utilisation/a need for extra bandwidth provision at the central, 'hub', site.
<ul>
<li>Higher costs if charges apply.
</ul>
<li>Additional latency between endpoints when traffic flows do occur.
</ol>

<br>

***

DMVPN combines mGRE tunneling and IPsec encryption with Next-Hop Resolution Protocol (NHRP) routing in a manner that addresses the dilemma described above. &nbsp; DMVPN makes building a IPSec VPN overlay network simple and scalable.

<br>

### **DMVPN Components**

| **Component** | **What it's for** |
| --- | --- |
| ***[mGRE tunnel interface](https://supportforums.cisco.com/t5/security-documents/mgre/ta-p/3115315)*** | <br>This allows a single [GRE tunnel interface](https://learningnetwork.cisco.com/blogs/vip-perspectives/2017/03/14/anatomy-of-gre-tunnels) on each router to support multiple IPsec tunnels which simplifies the size and complexity of each router's configuration. &nbsp; Classic GRE tunnels are point-to-point. &nbsp; mGRE allows a tunnel to have multiple destinations.<br><br> |
| <br> ***Dynamic discovery of [IPsec tunnel endpoints and crypto profiles](https://www.cisco.com/c/en/us/td/docs/ios/12_2/security/configuration/guide/fsecur_c/scfipsec.html)*** <br><br> | <br>This eliminates the need to configure static maps defining every pair of IPsec peers.<br><br> |
| ***[NHRP](https://en.wikipedia.org/wiki/Next_Hop_Resolution_Protocol)*** | <br>This is a Client-Server protocol. &nbsp; 'Hub' site routers are Servers and 'Spoke' site routers are Clients. &nbsp; NHRP allows spoke routers to be deployed with dynamically assigned _public IP addresses_ (these can be both RFC1918 and non-RFC1918 addresses). &nbsp; Hub routers maintain an NHRP database of the public interface addresses of each spoke router. &nbsp; Each spoke router registers its real address when it boots; when it needs to build direct tunnels with other spokes, it queries the NHRP database for real addresses of the destination spokes. &nbsp; NHRP offers a routing optimisation scheme inside NBMA networks which is essentially what the underlying hub-and-spoke mGRE tunneling provides.<br><br> |

<br><br>

![](../raw/master/Images/Diagram-DMVPN.gif)

<br><br>

***

### **DMVPN USPs**

| **Attribute** | **Detail** |
| --- | --- |
| ***On-demand full mesh connectivity with simple hub-and-spoke configuration*** | <br>Massively scalable.<br><br>Lower admin costs - a dramatic simplification of the router configurations and a massive reduction in the number of VPN configuration lines.<br><br>Taking the example above, with DMVPN, the requirement would be:<br><ul><li>6 tunnel interfaces total for 1 overlay across 3 sites with HA routers in each site.</ul><br> All spokes in the same subnet (i.e. 4 spokes with 2 hubs = 6 IP addresses). <br>The option to overlay encryption on a tunnel or not (i.e. mGRE-only or IPSec-on-mGRE tunnel).<br><ul><li>Mix encrypted and non-encrypted using different topologies.</ul><br><br>VRF-aware and routing-based failover.<br><br> |
| ***Zero-touch deployment when adding remote sites*** | <br>Adding new spokes to the VPN requires no changes at the hub.<br><br>A centralised configuration controls split-tunneling behaviour at a spoke.<br><br> |
| ***Reduced latency and bandwidth savings*** | <br>Automatic IPsec triggering for building an IPsec tunnel - dynamic spoke-to-spoke tunnels.<br><br>Support for IP Multicast over tunnels.<br><br> |
| ***Extensive QoS support*** | <br>Traffic shaping (per-spoke or per-spoke group).<br><br>Policing (per-spoke).<br><br>Hub-to-spoke and spoke-to-spoke policies.<br><br>QoS templates attached dynamically/automatically to tunnels as they come up.<br><br> |

***

<br>