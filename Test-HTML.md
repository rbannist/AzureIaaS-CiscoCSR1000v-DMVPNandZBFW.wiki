# Cisco CSR 1000v-underpinned Network Security on Azure

<br><br>

## Learner Guide:

- ### Technology Overview

- ### Suggested Deployment Framework

- ### Deployment Instructions and Repository

<br><br>

#### November 2017

<br><br><br>

## **Introduction and target audience**

In CY16 Cisco enjoyed a ~56% share of the Ethernet Switch market, a ~42% share of the combined Enterprise and Service Provider Router markets, and ~13% of the highly fragmented [next-gen] firewall market – all number one positions.  The install-base of Cisco equipment in these domains is also signficant.

When combining those numbers with the Cisco Networking Academy programme, Cisco&#39;s significant technical leadership inc. R&amp;D investment, and the large number of trained Cisco Certified engineers out there, it&#39;s fair to say that _most_ organisations have a significant investment in Cisco technologies and solutions.

This investment spans across people, process, and technology.  It boils down to such things as open and proprietary technology adoption, adoption of Cisco&#39;s own and Cisco product-supporting software tooling, training/certifications/hiring and onboarding processes, architectural principles, and operational processes and documentation (i.e. validated and approved &#39;products&#39; and ITIL-aligned practices).

Organisations with an investment in Cisco Routing, Switching, and Security solutions often wish to extend at least parts of their operational model into public cloud environments so that they don&#39;t have a model per-cloud/environment.  Also, in some cases, they are getting value from a specific Cisco technology/feature and/or they have an architectural principle/pre-validated and approved service offering that dictates that they must use a specific Cisco product/feature in all deployment environments.

Two solution that they may get real value from are Dynamic Multipoint Virtual Private Network (DMVPN) and Zone Based Firewall (ZBFW).

The focus of this guide is on helping you to understand and build a DMVPN-overlay between Azure Regions/customer-defined zones spread across Azure Regions.  As the service will be internet-facing, ZBFW has been incorporated into the design and implementation.

DMVPN is an IPSec-underpinned VPN solution that is adopted by many Cisco customers and it's available on Cisco routing platforms.  In this guide we will be using the Cloud Services Router 1000v (CSR 1000v) to achieve our aim.  The CSR 1000v router is in a virtual form factor.  The CSR 1000v can be hosted on many private and public cloud platforms including Microsoft Azure.



#### **When extending service deployment across a hybrid, multi-cloud setting, Cisco&#39;s cloud-agnostic features and solutions delivered on the CSR 1000v running the IOS-XE operating system include:**

<span id="_Toc434248214" class="anchor"></span>

| **Category**                                          | **Feature(s) or Solution(s)**                                           |
|-------------------------------------------------------|-------------------------------------------------------------------------|
| Identity                                              | Authentication, Authorization, and Accounting (AAA)                     
                                                                                                                                  
                                                         -   Terminal Access Controller Access-Control System Plus (TACACS+)      
                                                                                                                                  
                                                             -   The items above are coupled with Identity Services Engine (ISE)  |
| Routing                                               | Virtual Routing and Forwarding (VRF) inc. VRF-Lite/Multi-VRF            |
|                                                       | Interior Gateway Protocols (IGP) (public cloud = over tunnels)          
                                                                                                                                  
                                                         -   Open Shortest Path First (OSPF)                                      
                                                                                                                                  
                                                         -   Enhanced Interior Gateway Routing Protocol (EIGRP)                   
                                                                                                                                  
                                                         -   Intermediate System-to-Intermediate System (IS-IS)                   |
|                                                       | Exterior Gateway Protocols (EGP)                                        
                                                                                                                                  
                                                         -   Border Gateway Protocol (BGP) inc. Multiprotocol BGP                 |
|                                                       | Locator/Identity Separation Protocol (LISP)                             |
|                                                       | Overlay Transport Virtualization (OTV)                                  |
| Tunneling and Virtual Private Networks                | Dynamic Multipoint Virtual Private Network (DMVPN)                      |
|                                                       | FlexVPN                                                                 |
|                                                       | Easy VPN                                                                |
|                                                       | Group Encrypted Transport VPN (GETVPN)                                  |
|                                                       | Virtual eXtensible Local Area Network (VXLAN)                           |
|                                                       | \[Multipoint\] Generic Routing Encapsulation (GRE/mGRE)                 |
|                                                       | Layer 2 Tunneling Protocol Version 3 (L2TPv3)                           |
|                                                       | Ethernet Virtual Connection (EVC)                                       |
| Tag/Label Switching                                   | Multiprotocol Label Switching (MPLS)                                    
                                                                                                                                  
                                                         -   MPLS Virtual Private Networking (MPLS VPN)                           
                                                                                                                                  
                                                         -   MPLS Traffic Engineering (MPLS TE)                                   
                                                                                                                                  
                                                         -   MPLS Quality of Service (MPLS QoS)                                   
                                                                                                                                  
                                                         -   Ethernet over MPLS (EoMPLS)                                          
                                                                                                                                  
                                                         -   Virtual Private LAN Service (VPLS)                                   |
| Packet Inspection                                     | Network-Based Application Recognition Version 2 (NBAR2)                 |
|                                                       | Application Visibility and Control (AVC)                                |
| Packet Filtering and Context-based Firewall/Filtering | Access Control List (ACL)                                               |
|                                                       | Zone-based Firewall (ZBFW)                                              |
|                                                       | TrustSec                                                                
                                                                                                                                  
                                                         -   Security Group Tag (SGT)                                             
                                                                                                                                  
                                                         -   Security Group ACL (SGACL)                                           
                                                                                                                                  
                                                         -   SGT Exchange Protocol (SXP)                                          |
| Multicast (public cloud = tunneled)                   | Internet Group Management Protocol (IGMP)                               |
|                                                       | Protocol Independent Multicast (PIM)                                    |
| Traffic Redirection                                   | Policy Based Routing (PBR)                                              |
|                                                       | Web Cache Communication Protocol (WCCP)                                 |
|                                                       | AppNav                                                                  |
| Performance Monitoring and Control                    | \[Hierarchical\] Modular Quality of Service (QoS)                       |
|                                                       | Simple Network Management Protocol (SNMP)                               |
|                                                       | Syslog                                                                  |
|                                                       | \[Flexible\] NetFlow                                                    |
|                                                       | Internet Protocol Service Level Agreement (IPSLA)                       |
| Other                                                 | Network Address Translation (NAT)                                       |
|                                                       | Bidirectional Forwarding Detection (BFD)                                |
|                                                       | Domain Name System (DNS)                                                |
|                                                       | NETCONF                                                                 |
|                                                       | Embedded Event Manager (EEM)                                            |
|                                                       | Network Function Virtualization (NFV)                                   |
|                                                       | Smart Call Home                                                  |




#### **A table that lists Microsoft Azure and Cisco IOS-XE features and functions alongside each other that are [almost] synonymous can be found below:**

| **Microsoft Azure (Fabric-wide mgmt)** | **Cisco IOS-XE (Per-hop mgmt)** |
| --- | --- |
| Resource Name/ID | Hostname |
| Azure Active Directory (AAD) | AAA and TACACS+ (+ ISE) |
| Network Interface (NIC) | Interface |
| Virtual Network (VNET) | Virtual Routing and Forwarding Table (VRF) |
| Subnet | Routed Interface |
| VNET Peering | Inter-VRF Route Leaking |
| User Defined Route table (UDR) | Static Routes and Route Redistribution in &#39;Customer&#39; VRF
(Route to &#39;None&#39; = Route to Null0 interface) |
| INTERNET route | Global Routing Table (GRT)/&#39;Common Services&#39; VRF to &#39;Customer&#39; VRF 0.0.0.0/0 (default) route leaking |
| BGP route | Prefix learned from BGP neighbor(s)
In some cases, also target &#39;Customer&#39; VRF (Route Distinguishers and Route Targets) |
| Service Endpoint | Tunnel with IGP (and Route Filtering) |
| Endpoint Access Control List (ACL) | Access Control List (ACL) |
| Network Security Group (NSG) | Zone-based Firewall (ZBFW) [with ACL inc. Network Object Groups], or Cisco TrustSec Security Group Tags (SGT) and Security Group ACLs (SGACL) |
| NSG Default Tags and Service Tags for NSGs | Templated Network Object Groups, Templated ZBFW Zones, or Templated/Propagated TrustSec SGTs |
| Application Security Group (ASG) | [ZBFW with] Automated ACL with Custom Object Groups  or  Cisco TrustSec SGT Static/Dynamic Classification with SGT Mapping Propagation (+ ISE VM for a comparable capability) |
| Augmented Security Rules for NSGs | Network Object Groups and Service Object Groups  and/or  ZBFW Class Maps and Policy Maps |
| Marketplace – Next-Gen Firewall ISV Solution – &#39;Application Control&#39; | Application Visibility and Control (AVC) - Network Based Application Recognition 2 (NBAR2) and ACLs |
| NSG Data plane logs and analytics | Netflow/Flexible-Netflow (and a Netflow Collector for a comparable capability) |
| VPN Gateway | &#39;crypto&#39; and &#39;tunnel&#39; |
| VPN Gateway peer count limit | &#39;crypto call admission&#39; (IKE Phase 1) |
| Restricted/no Broadcast or Multicast | Feature/protocol support for Non-broadcast multiple access networks (NBMA) |
| Public IP (PIP) | Static Network Address Translation (NAT) |
| &#39;Route = INTERNET&#39; PAT/NAT Pool addresses | Port Address Translation (PAT) - &#39;overload&#39; on Outside interface |
| Load Balancer NAT Rule | NAT and Static Port Address Translation |



This document is aimed at an audience of Azure IaaS technical specialists and the Cisco elements hit a &#39;201&#39; level.  i.e. you will be exposed to more of the &#39;What?&#39; rather than the &#39;How?&#39;.

While we&#39;re not aiming for a full production-grade setup, to be &#39;sensible&#39; in the approach, you will be exposed to a few concepts and features beyond those that come together to form DMVPN.  This will include a relatively significant exposure to Zone Based Firewall (ZBFW) as the routers that we will be provisioning will be exposed to the internet so they, and VMs behind them, need to be protected from attacks up to a basic level.