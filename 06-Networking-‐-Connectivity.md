# 1. Module Overview
# 2. VCN Connectivity Options
# 3. Local VCN Peering 
# 4. Remote VCN Peering
# 5. BGP Basics
# 6. Dynamic Routing Gateway 
# 7. Site-to-Site VPN 
# 8. Fast Connect Overview - Part 1
# 9. Fast Connect With an Oracle Partner
# 10. Fast Connect With a Third-Party Provider
# 11. Fast Connect Colocation with Oracle
# 12. FastConnect Redundancy Best Practices
# 13. Transit Routing Scenarios

---

.\
.\
.\
.\
.

---

# 1. Module Overview

<img width="929" height="799" alt="Screenshot from 2026-09-24 16-47-35" src="https://github.com/user-attachments/assets/361af344-84fd-4724-954d-1b2a52bd16d7" />

# 2. VCN Connectivity Options

An **overview of VCN (Virtual Cloud Network) connectivity options** in Oracle Cloud Infrastructure (OCI). This is an introductory overview: the instructor advises that each topic will have dedicated lessons later on.

### 1. Connecting one VCN to another (peering)

- **Local peering**: the two VCNs are in the **same region**. It can be configured in two ways:
   - with **Local Peering Gateways (LPG)**, one in each VCN;
   - with **Dynamic Routing Gateway (DRG)**: instead of two LPGs, you use a single DRG and attach both VCNs to it.

- **Remote peering**: the VCNs are in **different regions**. Uses the **DRG**.

- After configuring peering, you need to add **route rules** to the route tables.

### 2. Connecting the VCN to the on-premises network

There are three options:

| Option | How it works | Features |
|---|---|---|
| **Public Internet** | Uses Internet Gateway or NAT Gateway | Unencrypted traffic (encryption may be applied at the application layer). Useful for POC and SaaS applications. |
| **Site-to-site VPN** | Encrypted IPsec tunnel over the internet | Secure, but **no guaranteed throughput**, as it passes through the internet. Free service, managed by OCI. Recommended for POC. |
| **FastConnect** | **Dedicated** connection between the client's location and OCI | Low latency, high bandwidth (up to **100 Gbps**), consistent and secure performance. No egress data transfer charges; you only pay for **port usage per hour**. Suitable for critical and latency-sensitive applications, and for compliance and security requirements.

<img width="1183" height="690" alt="Screenshot from 2026-09-24 16-48-26" src="https://github.com/user-attachments/assets/4cff390c-82f0-4534-a8d6-5c144a868766" />

<img width="1183" height="690" alt="Screenshot from 2026-09-24 16-48-49" src="https://github.com/user-attachments/assets/77d7c5b8-c853-4c7d-a458-a1e8dadc8fff" />

<img width="1381" height="784" alt="Screenshot from 2026-09-24 16-49-11" src="https://github.com/user-attachments/assets/372b1032-d8e2-4395-8a39-4bc1e739e446" />

<img width="1381" height="784" alt="Screenshot from 2026-09-24 16-49-30" src="https://github.com/user-attachments/assets/ddc724cf-5cab-4c8e-8347-492e3541e5e5" />

<img width="1568" height="771" alt="Screenshot from 2026-09-24 16-50-02" src="https://github.com/user-attachments/assets/9e77cec6-cb9d-4d66-a42c-356aacb50616" />

<img width="1565" height="682" alt="Screenshot from 2026-09-24 16-50-22" src="https://github.com/user-attachments/assets/96195b7f-cdda-45ad-90cb-5b1959781efc" />

# 3. Local VCN Peering 

<img width="1167" height="679" alt="Screenshot from 2026-09-24 16-51-11" src="https://github.com/user-attachments/assets/f0638463-4224-4f54-ad60-7e9772b43695" />

<img width="1114" height="637" alt="Screenshot from 2026-09-24 16-51-51" src="https://github.com/user-attachments/assets/556edaa4-cfd9-4d1b-a2ac-58b0351212dc" />

<img width="1158" height="679" alt="Screenshot from 2026-09-24 16-52-32" src="https://github.com/user-attachments/assets/66d791bb-ff10-4010-b966-b1ee84405563" />

# Local VCN Peering - PART 2

<img width="1573" height="738" alt="Screenshot from 2026-09-24 17-03-11" src="https://github.com/user-attachments/assets/18216e32-452f-4840-a3f6-313040e79bfb" />

## Prerequisites for Local VCN Peering
- Both VCNs must be in the **same region**.
- CIDR blocks must be **non-overlapping**.
  - Example: `10.0.0.0/16` and `192.168.0.0/16`.

## Approach 1: Local VCN Peering Using Local Peering Gateways
### Components Required
- Two VCNs in the same region.
- One **local peering gateway (LPG)** on each VCN (total of two LPGs).
- A **connection** between the two LPGs.

### Post-Configuration Requirements
- **Route tables**: Add route rules to allow traffic flow between VCNs.
- **Security rules**: Control allowed traffic between instances in the two VCNs.

### Route Table Example
- For VCN 1:
  - Destination: VCN 2 CIDR
  - Target: Local Peering Gateway 1
- For VCN 2:
  - Destination: VCN 1 CIDR
  - Target: Local Peering Gateway 2

## Approach 2: Local VCN Peering Using Upgraded Dynamic Routing Gateway

### Components Required
- Two VCNs with non-overlapping CIDRs in the same region.
- A **single dynamic routing gateway (DRG)**.
- The DRG is attached to **both VCNs**.

### Post-Configuration Requirements
- Configure **route tables** and **security lists**.
- Route table example:
  - Destination: Other VCN’s CIDR
  - Target: Dynamic Routing Gateway


# 4. Remote VCN Peering

<img width="1135" height="567" alt="Screenshot from 2026-09-24 17-07-40" src="https://github.com/user-attachments/assets/0a34b9cf-938f-42a6-9c0b-7b9bf1ebfacd" />

# 5. BGP Basics

The fundamentals of BGP (Border Gateway Protocol) are explained, along with why it is important for connectivity in the OCI.

BGP chooses the best path between autonomous systems by exchanging routes between BGP peers. In the OCI, it is optional in site-to-site VPNs and mandatory in FastConnect.

### What is BGP?

- It is the **internet routing protocol**.
- Its function is to **discover routes** and **select the best path** for data to travel from origin to destination, since it typically passes through several networks along the way.
- **Analogy used:** It works like a map application, showing the optimized route for traffic.

### Key Concepts

- **Autonomous System (AS):** A smaller network, or a set of connected IP networks, under the control of **a single administrative entity**. Each AS has an **Autonomous System Number (ASN)**.

- **BGP peer:** A device located at the **edge** of an autonomous system. Peers from neighboring autonomous systems **exchange routing information** with each other.

<img width="1044" height="469" alt="Screenshot from 2026-09-24 17-08-53" src="https://github.com/user-attachments/assets/b504b431-cc94-4021-b97c-f925968b099e" />

<img width="1052" height="526" alt="Screenshot from 2026-09-24 17-09-19" src="https://github.com/user-attachments/assets/32a235f7-ca85-47fe-80bf-87072240dfc0" />

# 6. Dynamic Routing Gateway 

The DRG is the virtual router that connects the VCN to other VCNs (in the same region or in different regions) and to the on-premises network via VPN or FastConnect, always through private paths.

The Dynamic Routing Gateway (DRG) is an OCI virtual router that allows private traffic between your VCN and external networks. It acts as the entry and exit point for private VCN traffic, bypassing the public internet.

# 7. Site-to-Site VPN 

A site-to-site VPN creates an encrypted IPsec connection in tunnel mode, with two redundant tunnels, between the client's CPE and the VCN's DRG. It is inexpensive and quick to set up, but it uses internet traffic. This connects to the first lesson, where it was recommended for POC purposes, without guaranteed throughput.

### What is it?

- It provides an IPsec connection between the on-premises environment and the VCN, terminating at the DRG on the OCI side and the CPE on the client side.
- Former service names: VPN Connect and IPsec VPN.
- Traffic passes through the public internet, but in encrypted form: IP packets are encrypted before sending and decrypted upon arrival.

# 8. Fast Connect Overview - Part 1

FastConnect combines a physical layer (cross-connect, terminated at the Oracle edge physical device) and a logical layer (virtual circuit, terminated at the logical device), using BGP for routing and BFD for fault detection. Understanding the difference between Oracle partner, third-party provider, and co-location is essential because it defines whether you need LOA and how the physical connection is set up.

### What is it?

FastConnect is a **dedicated and private** connection between the on-premises environment and the OCI. This brings three benefits: **greater bandwidth**, **more reliability**, and **a more consistent network experience**.

### Key Concepts

**Locations and Providers**
- **FastConnect location:** Oracle data center where it is possible to connect to the OCI.

- **Metro area:** Geographic area with multiple FastConnect locations.

- **Oracle partner:** Network provider that is **already integrated** with Oracle in a FastConnect location.

- **Third-party provider:** Network provider that is **not** on Oracle's list of partners.

- **Co-location:** Your equipment (cage and edge servers) is also located within the FastConnect location.

**Physical and Logical Connection**

| Aspect | Component | Function |
|---|---|---|
| **Physical** | **Cross-connect** | Physical cable that connects your network to Oracle at the FastConnect location. |
| **Physical** | **Cross-connect group** | Set of cross-connects, used when bandwidth needs increase. |
| **Logical** | **Virtual circuit** | Isolated network path that runs over the physical network. |

**Types of virtual circuit**
- **Private:** connects the on-premises system to the **VCN**. Requires a **DRG** attached to the VCN (private peering).

- **Public:** connects the on-premises system to **OCI public services**. The DRG **does not** come into play.

**Protocols**
- **BGP session:** exchanges routing information between two autonomous systems.

- **BFD (Bidirectional Forwarding Detection):** only **verifies connectivity** between devices and detects faults between adjacent networks. Does not exchange routes.

**Oracle Edge**
Within the Oracle cage at the FastConnect location, the Oracle edge has two types of devices:

- **Physical Device:** terminates the physical connection (cross-connect).

- **Logical Device:** terminates the logical connection (virtual circuit).

### LOA (Letter of Authorization)

This is a letter issued by Oracle authorizing another party to establish the physical connection within the data center.

| Template | Applicable LOA? | Who receives the letter? |
|---|---|---|
| **Oracle Partner** | **No**, as the partner already has the physical connection with Oracle | (not applicable) |
| **Third-party Provider** | **Yes** | The provider, who then installs the physical connection |
| **Co-location** | **Yes** | The FastConnect location data center technician |

# 9. Fast Connect With an Oracle Partner

With an Oracle partner, the physical connection between the partner and Oracle already exists. You request the connection from the partner, create the DRG (if it's private) and the virtual circuits, provide the OCIDs to the partner, configure BGP on your CPE, and validate the physical layer, BGP, and connectivity.

This Oracle University lesson explains how to configure **FastConnect with an Oracle partner**, which is the first connectivity model mentioned in the previous lesson on FastConnect concepts.

### Scenario

The architecture shows the OCI region (with VCN, private subnet, and public subnet), the FastConnect location with the Oracle cage and edge device, and the customer's data centers with their CPEs.

The key point: the **partner already has redundant cross-connects** with Oracle's edge devices. Therefore:

- **No LOA (Letter of Authorization) is required.**

- You only need to work with the partner to **provision the physical connection from your data center to the partner's edge**.

### Step-by-step

1. **Request the connection from the Oracle partner.** This may take some time, depending on the partner.

2. **Create the DRG**, if using **private virtual circuit** (private peering).

3. **Create the virtual circuits.** You can create one or more, and each one generates an **OCID**.
4. **Send the OCID** of each virtual circuit to the partner. The partner configures each one on their side to complete the connectivity.
5. **Configure your edge (CPE)** with the BGP peering information. There are two scenarios:

- the BGP session goes **directly to Oracle**, or
- the BGP session goes **to the partner's edge**.

6. **Verify the physical layer:** confirm that the **light levels** are good on each physical connection with the partner and that the **interfaces are active (up)**.

7. **Validate the connectivity**, according to the BGP scenario:

| BGP Scenario | What to verify |
|---|---|
| **Your edge → Oracle** | Ping the Oracle BGP IP address and confirm that the BGP session has been established. |
| Your edge → partner's edge | Ping the partner's edge address, confirm the BGP session with the partner, and then ping the Oracle BGP IP address.


# 10. Fast Connect With a Third-Party Provider

# 11. Fast Connect Colocation with Oracle

# 12. FastConnect Redundancy Best Practices

# 13. Transit Routing Scenarios

