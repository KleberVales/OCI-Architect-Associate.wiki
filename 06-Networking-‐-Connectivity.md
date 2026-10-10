# 1. VCN Connectivity Options
# 2. Local VCN Peering 
# 3. Remote VCN Peering
# 4. BGP Basics
# 5. Dynamic Routing Gateway 
# 6. Site-to-Site VPN 
# 7. Fast Connect Overview - Part 1
# 8. Fast Connect With an Oracle Partner
# 9. Fast Connect With a Third-Party Provider
# 10. Fast Connect Colocation with Oracle
# 11. FastConnect Redundancy Best Practices
# 12. Transit Routing Scenarios

---

.\
.\
.\
.\
.

---

# 1. VCN Connectivity Options



**VCN Connectivity Options** in Oracle Cloud Infrastructure provide multiple ways to connect your Virtual Cloud Network to other VCNs or to on-premises networks. When connecting VCNs within the same region, you use **local peering**, which can be configured using either Local Peering Gateways (LPG) or Dynamic Routing Gateway (DRG). When connecting VCNs in different regions, you use **remote peering**, which is configured using Dynamic Routing Gateway (DRG). For connecting your VCN to an on-premises network, there are three options: **public internet** (via Internet Gateway or NAT Gateway), **site-to-site VPN** (encrypted connection over the internet), and **FastConnect** (dedicated, high-bandwidth, low-latency connectivity). Each option has different characteristics, use cases, and trade-offs in terms of security, performance, and cost.


---

## 1. VCN-to-VCN Connectivity

You can connect a VCN to another VCN in two scenarios:

| Scenario | Connection Type | Description |
|---|---|---|
| **Same Region** | Local Peering | Connects two VCNs within the same region. |
| **Different Regions** | Remote Peering | Connects two VCNs in different regions. |

### Local Peering
Local peering connects VCNs within the **same region**.

**Configuration Options:**
1. **Local Peering Gateway (LPG):** Create an LPG for each VCN and connect them.
2. **Dynamic Routing Gateway (DRG):** Connect both VCNs to a single DRG to establish local peering.

### Remote Peering
Remote peering connects VCNs in **different regions**.

**Configuration:**
- Uses **Dynamic Routing Gateway (DRG)** to facilitate communication between VCNs in different regions.

> **Note:** After configuring peering, you must also add appropriate **route rules** in the route tables to enable traffic flow.

---

## 2. VCN-to-On-Premises Connectivity

There are three options for connecting your VCN to an on-premises network:

| Option | Description | Security | Throughput | Cost |
|---|---|---|---|---|
| **Public Internet** | Uses Internet Gateway or NAT Gateway | Unencrypted (application-level encryption possible) | No guarantee | Standard internet costs |
| **Site-to-Site VPN** | Encrypted IPsec VPN tunnel over the internet | Encrypted | No guarantee | Free (OCI managed) |
| **FastConnect** | Dedicated private connection | Secure | Up to 100 Gbps | Port charges (hourly) |

---

## 3. Detailed Comparison of On-Premises Connectivity Options

### Option 1: Public Internet
- **How it works:** Traffic traverses over the public internet using Internet Gateway or NAT Gateway.
- **Use Case:** Suitable for **proof of concept (POC)** and **SaaS applications**.
- **Security:** Traffic is **unencrypted** by default; application-level encryption may be applied.
- **Throughput:** No guarantee.
- **Cost:** Standard internet costs apply.

### Option 2: Site-to-Site VPN
- **How it works:** Creates an **encrypted IPsec VPN tunnel** over the internet.
- **Use Case:** Suitable for **proof of concept** and scenarios requiring secure connectivity.
- **Security:** **Encrypted** — secure connectivity over the internet.
- **Throughput:** No guarantee (traffic traverses over internet).
- **Cost:** **Free** — managed by Oracle Cloud Infrastructure.

### Option 3: FastConnect
- **How it works:** Provides a **dedicated private connection** between your on-premises network and OCI.
- **Use Case:** Suitable for **business-critical applications** and **latency-sensitive applications**.
- **Security:** **Secure** — dedicated connection.
- **Throughput:** **High bandwidth** — up to **100 Gbps**.
- **Latency:** **Low latency** — consistent performance.
- **Cost:** **Port charges** on an hourly basis; **no egress data transfer charges**.
- **Compliance:** Meets both compliance and security requirements.

---

## 4. Choosing the Right Connectivity Option

| Requirement | Recommended Option |
|---|---|
| Connect VCNs in the same region | Local Peering (LPG or DRG) |
| Connect VCNs in different regions | Remote Peering (DRG) |
| Quick POC with minimal setup | Public Internet |
| Secure connection over internet | Site-to-Site VPN |
| High bandwidth, low latency, dedicated | FastConnect |
| Business-critical, latency-sensitive apps | FastConnect |
| SaaS applications | Public Internet |

---


# 2. Local VCN Peering 

Local VCN peering privately connects two VCNs in the same region. Instead of communicating over the public internet using public IP addresses, peered instances communicate through private IP addresses. There are two ways to configure local VCN peering: using a local peering gateway (LPG) or using an upgraded dynamic routing gateway (DRG). The LPG approach provides extremely high bandwidth and super low latency, while the upgraded DRG approach provides flexibility in routing and can support up to 300 VCN attachments. A VCN can have up to 10 local peering gateways and can be attached to one dynamic routing gateway. Overall, local VCN peering enables private, efficient connectivity between VCNs within the same region.

## 1. What Is Peering?
Peering means connecting two virtual cloud networks so they can communicate with each other. For example, imagine VCN A and VCN B. If they need to talk to each other, there are two main options:

1. **Use the public internet**  
   Instances inside the subnets use public IP addresses to communicate.

2. **Use private direct access**  
   Communication happens through private IP addresses.

In this lesson, the focus is on the second option: private communication. When peering is configured, instances communicate using private IP addresses rather than public IP addresses.

## 2. Local vs. Remote VCN Peering
There are two types of VCN peering:
- **Local VCN peering**
- **Remote VCN peering**

This lesson focuses on **local VCN peering**. “Local” means the two VCNs are in the **same region**. “Peering” means the two VCNs are connected **privately**.

## 3. Gateways as Virtual Routers
When discussing VCN connectivity, you will encounter different types of gateways. These include:
- Internet gateway
- Service gateway
- NAT gateway
- Local peering gateway (LPG)
- Dynamic routing gateway (DRG)

The LPG and DRG are virtual routers. Important limits to remember:
- A VCN can have up to **10 local peering gateways**.
- A VCN can be attached to **one dynamic routing gateway**.
- A dynamic routing gateway can have up to **300 VCN attachments**.

## 4. Two Ways to Configure Local VCN Peering

### Option 1: Local VCN Peering Using LPG
The first method uses a **local peering gateway (LPG)**. This approach connects two VCNs within the same region privately.

Key benefit:
- Provides **extremely high bandwidth** and **super low latency**.

### Option 2: Local VCN Peering Using Upgraded DRG
The second method uses an **upgraded dynamic routing gateway (DRG)**. Previously, there was DRG version 1. Now there is DRG version 2. Before DRG version 2 existed, local VCN peering within the same region was done using an LPG.

Key benefit:
- Provides **flexibility in routing**.
- A DRG can be attached to up to **300 VCNs**.

## 5. Why Are There Two Types?
The two types exist because of the evolution from DRG version 1 to the upgraded DRG version 2. The LPG approach is the older method for same-region VCN peering and offers high bandwidth with low latency. The upgraded DRG approach offers greater routing flexibility and can support many VCN attachments.

# 2. Local VCN Peering - part 2

Local VCN peering connects two VCNs in the same region so their resources can communicate privately. To configure it using local peering gateways, you need non-overlapping CIDRs, one LPG on each VCN, a connection between the two LPGs, route rules on both sides, and supporting security rules. To configure it using an upgraded dynamic routing gateway, you still need non-overlapping CIDRs, but instead of two LPGs, you create one DRG and attach it to both VCNs. In both approaches, route tables must point traffic to the correct gateway, and security rules must allow the desired traffic. Finally, if VCNs are peered, one VCN cannot use the other VCN’s internet gateway for outbound internet traffic, although it can receive traffic in the reverse direction.

## 1. Scope of This Lesson
In Part 1, we introduced local VCN peering. In Part 2, we focus on **how to configure local VCN peering** in two ways:

1. Using **local peering gateways (LPGs)**
2. Using an **upgraded dynamic routing gateway (DRG)**

In both cases, the two VCNs are in the **same region**.

## 2. Prerequisites for Local VCN Peering
Before configuring local VCN peering, ensure the following:

- The two VCNs are in the **same region**.
- Their CIDR blocks do **not overlap**.
  - Example: VCN 1 uses `10.0.0.0/16`
  - Example: VCN 2 uses `192.168.0.0/16`
- You configure the required gateway resources.
- You add supporting **route rules** on both sides.
- You add supporting **security rules** to control traffic between instances.

## 3. Approach 1: Local VCN Peering Using Local Peering Gateways

### Architecture
- VCN 1 and VCN 2 are in the same region.
- VCN 1 has its own **local peering gateway**.
- VCN 2 has its own **local peering gateway**.
- A connection is created between the two local peering gateways.

### Configuration Steps
1. Create VCN 1 and VCN 2 with non-overlapping CIDRs.
2. Create **Local Peering Gateway 1** on VCN 1.
3. Create **Local Peering Gateway 2** on VCN 2.
4. Connect Local Peering Gateway 1 to Local Peering Gateway 2.
5. Configure route tables on both sides.
6. Configure security rules on both sides.

### Route Table Example
For a subnet in VCN 1:
- **Destination:** VCN 2 CIDR, such as `192.168.0.0/16`
- **Target:** Local Peering Gateway 1

For a subnet in VCN 2:
- **Destination:** VCN 1 CIDR, such as `10.0.0.0/16`
- **Target:** Local Peering Gateway 2

### Key Point
With the LPG approach, you need **two local peering gateways**—one on each VCN—and a connection between them.

## 4. Approach 2: Local VCN Peering Using an Upgraded Dynamic Routing Gateway

### Architecture
- VCN 1 and VCN 2 are in the same region.
- Their CIDRs must still be non-overlapping.
- Instead of two LPGs, you create **one dynamic routing gateway**.
- The single DRG is attached to **both VCN 1 and VCN 2**.

### Configuration Steps
1. Create VCN 1 and VCN 2 with non-overlapping CIDRs.
2. Create a single **dynamic routing gateway**.
3. Attach the DRG to both VCN 1 and VCN 2.
4. Configure route tables.
5. Configure security rules.

### Route Table Example
For a subnet in VCN 1:
- **Destination:** VCN 2 CIDR, such as `192.168.0.0/16`
- **Target:** Dynamic Routing Gateway

For a subnet in VCN 2:
- **Destination:** VCN 1 CIDR, such as `10.0.0.0/16`
- **Target:** Dynamic Routing Gateway

### Key Point
With the upgraded DRG approach, you need only **one DRG**, and it is attached to both VCNs.

## 5. Peering, Internet Gateways, and Traffic Direction
If two VCNs are **not peered**, they need an internet gateway and public IP addresses for their instances to communicate.

If two VCNs are peered locally using an LPG, and one VCN has an internet gateway, there is an important limitation:

- Instances in the other peered VCN **cannot use that internet gateway to send traffic to the internet**.
- However, they **can receive traffic** in the reverse direction.

In other words, a peered VCN’s internet gateway cannot be used by the other VCN for outbound internet access.

## 6. Comparison of the Two Approaches

| Feature | LPG Approach | Upgraded DRG Approach |
|---|---|---|
| Gateways required | Two local peering gateways | One dynamic routing gateway |
| Connection | Connection between the two LPGs | DRG attached to both VCNs |
| Route target | LPG on each side | DRG |
| Security rules | Required | Required |
| Route rules | Required on both sides | Required on both sides |
| Main idea | Peer two VCNs using LPGs | Peer two VCNs using a single DRG |

# 3. Remote VCN Peering
# 4. BGP Basics
# 5. Dynamic Routing Gateway 
# 6. Site-to-Site VPN 
# 7. Fast Connect Overview - Part 1
# 8. Fast Connect With an Oracle Partner
# 9. Fast Connect With a Third-Party Provider
# 10. Fast Connect Colocation with Oracle
# 11. FastConnect Redundancy Best Practices
# 12. Transit Routing Scenarios

