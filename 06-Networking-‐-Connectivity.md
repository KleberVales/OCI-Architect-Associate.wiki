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

