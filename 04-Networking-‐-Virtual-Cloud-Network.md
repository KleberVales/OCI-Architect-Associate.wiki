# 1. CIDR Blocks/Prefixes 

### 1. What is CIDR?
### 2. Octets and Bits
### 3. Formula to Calculate the Number of IPs
### 4. Decimal to Binary Conversion

# 2. Virtual Cloud Network

### 1. What is a VCN?
### 2. CIDR Blocks in the VCN
### 3. Allowed VCN Size
### 4. Reserved IP Addresses
### 5. VCN as a Regional Construct
### 6. VCN as a Software-Defined Network

# 3. VCN Components 

### 1. Subnet
### 2. Route Table
### 3. DHCP Options
### 4. Security Components
### 5. Gateways 
### 6. Visualized Architecture

# 4. Subnets

### 1. What is a Subnet?
### 2. Non-Overlapping Rule
### 3. Subnet Types Regarding Availability
### 4. Subnet-Level Configurations
### 5. Subnet Types Regarding Access

# 5. Route Tables
# 6. Internet Gateway
# 7. NAT Gateway
# 8. Service Gateway
# 9. Public Subnet
# 10. Private Subnet
# 11. VCN Security
# 12. Network Security Groups
# 13. Security Lists

---

.\
.\
.\
.\
.

---

# 1. CIDR Blocks/Prefixes 

This video lesson teaches the concept of **CIDR (Classless Inter-Domain Routing)** and how to interpret **CIDR block notations**, including conversion between IP address ranges, CIDR notation, and binary representation. It is the first lesson in the **networking** section of the course.

### 1. What is CIDR?

**Definition:**
- **CIDR** stands for **Classless Inter-Domain Routing**.

- In layman's terms, it denotes a **range of IP addresses** — from an initial IP to a final IP.

**CIDR Notation:**
```
A.B.C.D/x
```
Where:

- `A.B.C.D` = IP address.

- `/` = slash character.

- `x` = decimal number (prefix length).

**Example:**
- Range: `10.0.0.0` to `10.0.255.255`
- Equivalent CIDR notation: `10.0.0.0/16`

### 2. Octets and Bits

**Definition of Octet:** An octet is a group of **8 bits**. An IPv4 address has **4 octets**, totaling **32 bits**.

**Example:** `10.0.0.0`
- `10` → 1st octet
- `0` → 2nd octet
- `0` → 3rd octet
- `0` → 4th octet

**Note:** In the example `10.0.0.0/16`, the **first two octets do not change** (10.0), so the prefix is ​​16 (2 octets × 8 bits = 16 bits).

### 3. Formula to Calculate the Number of IPs

**Formula:**

``` Number of IPs = 2^(32 - prefix length)

```

**Example:** For `10.0.0.0/16`:

```
2^(32 - 16) = 2^16 = 65,536 IPs

```

### 4. Decimal to Binary Conversion

This lesson explains how to convert decimal numbers (octets) to binary using powers of 2:

| Power | Value |
|----------|-------|
| 2^0 | 1 |
| 2^1 | 2 |
| 2^2 | 4 |
| 2^3 | 8 |
| 2^4 | 16 |
| 2^5 | 32 |
| 2^6 | 64 |
| 2^7 | 128 |

**Rule:** Bits are written in **reverse order** (from 128 to 1).

**Example 1: Convert 10 to binary**

**Calculation:** 10 = 8 + 2

| Bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----|-----|----|----|----|---|---|---|---|
| Value | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |

**Result:** `00001010`

**Example 2: Convert 192.168.0.2 to binary**

**Octet 192:** 192 = 128 + 64

| Bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----|-----|----|----|---|---|---|---|---|
| Value | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

**Result:** `11000000`

---

**Octet 168:** 168 = 128 + 32 + 8

| Bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----|-----|----|----|----|---|---|---|---|
| Value | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |

**Result:** `10101000`

---

**Octet 0:** 0 = no active bits

**Result:** `00000000`

---

**Octet 2:** 2 = 2

| Bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----|-----|----|----|----|---|---|---|---|
| Value | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

**Result:** `00000010`

---

**Full binary address:**
```
192.168.0.2 = 11000000.10101000.00000000.00000010
```

<img width="1210" height="718" alt="Screenshot from 2026-09-24 13-50-02" src="https://github.com/user-attachments/assets/964ba672-989f-43c0-b51b-32265185107e" />

<img width="1210" height="718" alt="Screenshot from 2026-09-24 13-50-40" src="https://github.com/user-attachments/assets/3c62e467-11de-47d9-a8d3-3bbd80a7eaba" />

<img width="1210" height="718" alt="Screenshot from 2026-09-24 13-51-07" src="https://github.com/user-attachments/assets/c42a891e-c0ce-4652-b408-3aac4900f636" />

# CIDR Blocks/Prefixes - part 2

This video lesson is a **revision** of the content studied on **CIDR Block Prefixes**, reinforcing the main concepts and briefly introducing the concept of **subnetting** and **subnet masks**.

### 1. Review of CIDR Notation

**Definition:** A CIDR prefix represents an IP address or a range of IP addresses in the form:

```
A.B.C.D/x
```

**Components:**
- **Network address** — the fixed part of the address.

- **Network prefix** — indicated by `/x`.

- **Slash character (/)** — separator between address and prefix.

### 2. Subnetting

**Definition:** It is the concept of **dividing a larger network into smaller networks**. From a CIDR prefix (larger network), it is possible to create smaller subnets. **Note:** This topic will be explored in more detail in future sections.

### 3. Important Rule: "Small Means Large"

**Fundamental rule taught:**

> **The smaller the prefix number, the larger the network.**

**Explanation:**

- `/16` → `2^(32-16) = 2^16 = 65,536` addresses → **larger network**.

- `/24` → `2^(32-24) = 2^8 = 256` addresses → **smaller network**.

**Conclusion:** `/16` is a **larger** network than `/24`, because the **smaller** the number after the slash, the **greater** the number of available IP addresses.

4. Example: /24 and /16 Structure

**For `/24`:**
- **First 24 bits** → network address.
- **Last 8 bits** → host address (0 to 255).

**For `/16`:**
- **First 16 bits** → network address.
- **Last 16 bits** → host addresses (0.0 to 255.255).

5. Practical Example: 192.168.1.2/24

**IP Address:** `192.168.1.2`
**CIDR Prefix:** `/24`

**Subnet Mask for /24:**
```
255.255.255.0
```

**Conversion to Binary:**
```
192.168.1.2 = 11000000.10101000.00000001.00000010
255.255.255.0 = 11111111.11111111.11111111.00000000
```

**Logical AND Operation:**
- AND Rule: **1 AND 1 = 1**; any other case = 0.
- Result: `192.168.1.0` → **network address**.

**Explanation:** The last octet (`0`) represents the network address, while the host bits (last 8 bits) are zeroed.

<img width="1309" height="827" alt="Screenshot from 2026-09-24 13-52-33" src="https://github.com/user-attachments/assets/e634dc8e-58a8-474b-8102-f569b509b43c" />

<img width="1381" height="890" alt="Screenshot from 2026-09-24 13-53-07" src="https://github.com/user-attachments/assets/ad84733a-9a6c-42b7-913e-1768cd84ce90" />

<img width="1373" height="767" alt="Screenshot from 2026-09-24 13-53-46" src="https://github.com/user-attachments/assets/a075214b-c242-47a2-9a95-1cf878b737f9" />


# 3. Virtual Cloud Network

This video lesson teaches the concept of a **Virtual Cloud Network (VCN)**, one of the fundamental network constructs in Oracle Cloud Infrastructure (OCI). A VCN is a **virtual private network** created within an OCI region, serving as the main building block for networking.

### 1. What is a VCN?

**Definition:** A VCN (Virtual Cloud Network) is a **virtual private network** that you create within an Oracle Cloud Infrastructure **region**.

**Analogy taught:**
- The **OCI region** is like the **company building** (data center).

- The **VCN** is like an **isolated room** (auditorium/amphitheater) within that building — a private and isolated space for communication.

### 2. CIDR Blocks in the VCN

When creating a VCN, it is mandatory to associate **at least one CIDR block**.

**Limits:**
| Type | Limit | 
|------|--------|
| IPv4 | Up to **5** CIDR blocks |
| IPv6 | Up to **5** CIDR blocks (if enabled) |

**Important condition:** CIDR blocks **cannot overlap** (non-overlapping).

**Flexibility:** Even after creating the VCN, you can **resize** the CIDR blocks (e.g., change to `/24`).

### 3. Allowed VCN Size

**Size range:** The VCN can be created with a prefix from **`/16` to `/30`**.

### 4. Reserved IP Addresses

In any CIDR (example: `192.168.0.0/24`), the following IPs are **reserved** and **cannot be assigned to hosts**:

| Position | Address (example `192.168.0.0/24`) | Function |
|---------|-------------------------------------|--------|
| **First IP** | `192.168.0.0` | **Network address** |
| **Second IP** | `192.168.0.1` | **Subnet default gateway address** |
| **Last IP** | `192.168.0.255` | **Broadcast address** |

**Rule:** The **first two** and the **last** IP addresses of a CIDR are always reserved.

### 5. VCN as a Regional Construct

**Definition:** A VCN is a **regional construct** — it always resides in **a single region**.

**Behavior Regarding Availability Domains (ADs):**

- An OCI region can have **1 or 3 Availability Domains**.

- A VCN **can encompass multiple ADs** within the same region (in multi-AD regions).

- A VCN **cannot encompass multiple regions**.

**Summary:**
| Characteristic | Behavior |
|----------------|---------------|
| Residence | Always in **a single region** |
| AD Coverage | Can encompass **multiple ADs** in the same region |
| Region Coverage | **Cannot** encompass multiple regions |

### 6. VCN as a Software-Defined Network

**Definition:** A VCN is a **software-defined network** — a virtual private network within the OCI region.

7. IPv6 in the VCN

**IPv6 Prefix Options:**

| Option | Description |
|-------|-----------|
| **Oracle-allocated prefix** | Oracle allocates a **`/56`** prefix. |
| **Bring Your Own IPv6 prefix** | You bring your own IPv6 prefix. |

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-55-08" src="https://github.com/user-attachments/assets/93cf73aa-93f9-4d35-a01c-a0fe5247e4b8" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-55-50" src="https://github.com/user-attachments/assets/9dc3bfbf-df07-4c7a-9e64-06c55cf938b6" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-56-21" src="https://github.com/user-attachments/assets/46409226-0f96-4151-99d4-2e2cb2abec07" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-56-45" src="https://github.com/user-attachments/assets/392a0492-4950-47df-b0df-dcbfae6b2202" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-57-10" src="https://github.com/user-attachments/assets/1199311d-05df-412a-b2ee-db2cd23f20b3" />

# 4. VCN Components - Quick Overview

This video lesson provides a **10,000-foot overview** of the **components of a VCN (Virtual Cloud Network)** in OCI. The goal is to give a high-level introduction before delving deeper into each component in subsequent lessons.

### 1. Subnet

**Definition:** A subnet is a **division of the VCN**—a smaller network within the larger network.

**Example taught:**

- VCN CIDR: `10.0.0.0/16`

- Divided into three subnets:

- `10.0.1.0/24`

- `10.0.2.0/24`

- `10.0.3.0/24`

**Why it's important:**

- It's the **configuration unit** of the VCN.

- Virtual machine (VM) instances reside within the subnet.

- Some constructs are defined **at the subnet level**:

- **Route table**

- **Security list**

- **DHCP options**

- If you attach a route table to a subnet, it affects **all VMs** within it.

**Subnet Types:**
| Type | Description |
|------|-----------|
| **Public Subnet** | Public subnet. |
| **Private Subnet** | Private subnet. |

### 2. Route Table

**Definition:** Determines **how traffic flows** within the VCN and defines the **path to the destination**.

**Analogy taught:**

- Roads with intersections and a **traffic warden** controlling the flow of vehicles.

- The route table is like that warden: it decides where the traffic goes.

**Note:** Every VCN has a **default route table** when it is created.

### 3. DHCP Options

**Definition:** DHCP = **Dynamic Host Configuration Protocol**.

**Function:** To **automatically provide configuration information** to instances when they initialize (boot).

**Importance:** Essential component for the automatic configuration of instances.

### 4. Security Components

There are **two main** security components in the VCN:

**Security List**

- Defines **which traffic is allowed to enter and exit**.

- **Associated with a subnet**.

**Network Security Group (NSG)**

- Also defines **which traffic is allowed to enter and exit**.

- **Associated with a Virtual Network Interface Card (VNIC)**.

**Main difference:**

| Component | Associated with |
|------------|-------------|
| **Security List** | Subnet |
| **NSG** | Virtual Network Interface Card (VNIC) |

## 5. Gateways (Communication Portals)

**Definition:** These are "portals" that allow communication between the VCN and other destinations.

**Analogy taught:**

- To go from home to the market, you need to **exit through a gate**.

- In the VCN, gateways are these "gates" to different destinations.

**Types of gateways presented:**

| Gateway | Function |
|---------|--------|
| **Internet Gateway** | Allows communication with the **internet**. |
| **NAT Gateway** | Allows instances in a **private subnet** to access the internet (without being accessed from outside). |
| **Service Gateway** | Allows communication with the **Oracle Services Network** (e.g., Object Storage). |

### 6. Visualized Architecture

This lesson presents an architecture with:

- **OCI Region**

- **VCN**

- **Public Subnet**

- **Private Subnet**

- **Customer Data Center** (left) — with Customer Premises Equipment.

- **Oracle Services Network** (right) — e.g., Object Storage.

- **Gateways** (middle) — Internet Gateway, NAT Gateway, Service Gateway.

**Note:** The terms will be detailed in subsequent lessons; the objective here is only to **visualize** the architecture.

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-58-21" src="https://github.com/user-attachments/assets/1b70a158-6c5f-4b64-95cf-2a497bf39f9d" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-59-04" src="https://github.com/user-attachments/assets/e67ffd1a-6233-4719-8858-84568546358e" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 13-59-40" src="https://github.com/user-attachments/assets/a0341924-f257-4d42-a43e-3f13188d1b4e" />

# 5. Subnets

This video lesson teaches the concept of **subnets** in OCI (Oracle Cloud Infrastructure), a fundamental component of a VCN (Virtual Cloud Network). Subnets are **sub-networks** created by dividing a VCN, with their own IP ranges, types, and configuration rules.

### 1. What is a Subnet?

**Definition:** A subnet is a **sub-network** — a division of the VCN into smaller networks. It is represented in **CIDR notation**.

**Example taught:**
- VCN: `10.0.0.0/16`
- Subnet A: `10.0.1.0/24`
- Subnet B: `10.0.2.0/24`

**Important rule:**
> The **larger** prefix number, the **smaller** the network.

> - `/16` = larger network
> - `/24` = smaller network

### 2. Non-Overlapping Rule

If a VCN has multiple subnets (A, B, C, D), each has its own **IP address range**, and these ranges **cannot overlap**.

**Example 1 — Overlapping:**
- CIDR 1: `10.0.0.0/16`
- CIDR 2: `10.0.0.0/24`
- **Result:** There is overlap, because `/24` is part of `/16`.

**Example 2 — No overlap:**
- CIDR 1: `10.0.1.0/24`
- CIDR 2: `10.0.2.0/24`
- **Result:** There is no overlap — they can be used as subnet ranges. **Flexibility:** Just like the VCN, the subnet's CIDR can be **changed after creation**.

### 3. Subnet Types Regarding Availability

#### 3.1 AD-Specific Subnet

- Created in a **specific Availability Domain**.

- Example:

- Subnet A → AD1

- Subnet B → AD2

- Subnet C → AD3

#### 3.2 Regional Subnet

- **Recommended as best practice.**

- Can **cover all Availability Domains** in a region.

- Valid only in **multi-AD regions**.

- In regions with **a single AD**, creating an AD-specific or regional subnet is the same thing.

### 4. Subnet-Level Configurations

When creating a subnet, you specify:

- Associated **Route Table**.

- Associated **Security List**.

- Associated **DHCP Options**.

**Importance:** All instances within the subnet **inherit the configuration** defined at the subnet level.

**Example:** If the Default Route Table is associated with the subnet, all instances in that subnet will use the routing information from that table.

**Key Concept:** The subnet is the **configuration unit** of the VCN.

### 5. Subnet Types Regarding Access

#### 5.1 Public Subnet

- VMs within it receive a **public IP** and a **private IP** on the vNIC.

- **Typical Use:** Web servers.

5.2 Private Subnet

- VMs within it receive **only private IPs**.

- They **do not** receive a public IP on the vNIC.

- **Typical use:** Database servers.

**Important decision:**
> When creating the subnet, you must decide whether it will be **public or private**. This choice **cannot be changed later**.

<img width="1190" height="719" alt="Screenshot from 2026-09-24 14-00-12" src="https://github.com/user-attachments/assets/eb120724-4168-4653-bada-20d2018dd7c4" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 14-00-43" src="https://github.com/user-attachments/assets/bea5d573-2b1f-4d79-b611-2fef0ee47eaa" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 14-01-10" src="https://github.com/user-attachments/assets/c24d4f55-f28f-4981-a6cb-2797ea01edfe" />

<img width="1190" height="719" alt="Screenshot from 2026-09-24 14-01-59" src="https://github.com/user-attachments/assets/ee5d95ee-95f5-418f-9f79-0f74c68a0249" />

# Subnet part 2

<img width="1561" height="781" alt="Screenshot from 2026-09-24 15-28-31" src="https://github.com/user-attachments/assets/79f23076-c7d3-44aa-a2aa-9f953f402e6f" />

<img width="1561" height="781" alt="Screenshot from 2026-09-24 15-29-23" src="https://github.com/user-attachments/assets/4bff94d2-8f5a-44fe-b5d6-8d85349aa253" />

<img width="1561" height="781" alt="Screenshot from 2026-09-24 15-29-47" src="https://github.com/user-attachments/assets/25373019-2688-4c62-9f7e-ff897215f969" />

# 6. Route Tables 

## Introduction

In this lesson, we will explore the concept of **Route Tables** within a Virtual Cloud Network (VCN). We will cover what they are, the different types available, and how they function to direct traffic flow within and outside your network.

---

## What is a Route Table?

A route table is a set of rules that determines how traffic flows inside a VCN and how traffic originating from the VCN flows to external destinations. Essentially, it defines the path for data packets to reach their destination.

## Types of Route Tables

There are two primary types of route tables in a VCN:

### 1. Default Route Table
- **Creation:** This is automatically created when you create a VCN.
- **Implicit Rules:** The default route table contains an **implicit local route**.
    - *What this means:* All subnets within the VCN are associated with this table by default.
    - *Function:* This rule allows all subnets and instances within the VCN to communicate with each other without requiring any additional configuration.
    - *Note:* While the table may appear empty in the interface, this local route exists behind the scenes to facilitate internal communication.

### 2. Custom Route Table
- **Creation:** This is a user-created route table.
- **Implicit Rules:** Like the default table, a custom route table also includes the implicit local route for internal VCN communication.
- **Purpose:** Custom route tables are used to influence the routing of specific subnets.
    - *Example:* If you have both **Public** and **Private** subnets in your VCN, they likely require different routing rules. A single route table cannot handle both scenarios efficiently, so you create custom tables to associate with specific subnets (e.g., a custom table for the public subnet).

## Anatomy of a Route Rule
A route table consists of two main columns that define a route rule:

1.  **Destination CIDR Block:** This defines the IP range of the traffic's destination.
2.  **Target (Next Hop):** This defines where the traffic should be sent to reach that destination.

### Example Scenario
Imagine an instance in a subnet that wants to communicate with the Internet.

- **Destination:** The Internet is the destination. In CIDR notation, this is represented as `0.0.0.0/0`.
- **Target:** The traffic needs to pass through an **Internet Gateway**.
- **The Rule:** To enable this, you create a rule where the Destination is `0.0.0.0/0` and the Target is the Internet Gateway.

## Types of Targets (Next Hops)
While the Internet Gateway is a common target, route tables can direct traffic to various other targets, including:

- **Service Gateway:** For accessing Oracle services without going over the internet.
- **NAT Gateway:** For allowing private subnets to access the internet for updates without being exposed.
- **Dynamic Routing Gateway (DRG):** For connecting to on-premises networks or other VCNs.
- **Local Peering Gateway (LPG):** For connecting to another VCN in the same region.
- **Private IP:** For routing traffic to a specific private IP address (e.g., a firewall appliance).

## Summary
- **Route Tables** determine traffic flow.
- **Default Route Tables** are created automatically with a VCN.
- **Custom Route Tables** are created by users for specific routing needs.
- Both table types include an **implicit local route** for internal communication.
- Route rules consist of a **Destination CIDR** and a **Target (Next Hop)**.

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-32-44" src="https://github.com/user-attachments/assets/16050a46-c901-42b8-804e-cde0234f1270" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-33-18" src="https://github.com/user-attachments/assets/e74e46ea-2535-4a42-89df-0377bc20fdd7" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-33-57" src="https://github.com/user-attachments/assets/9b707859-70f7-4d27-9371-85592394d89e" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-34-30" src="https://github.com/user-attachments/assets/5b5216d2-1d9b-4069-ab81-0617d391cb15" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-34-54" src="https://github.com/user-attachments/assets/b9c169cd-5ae6-4581-b489-28935a2e3423" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-35-16" src="https://github.com/user-attachments/assets/bc3f96bd-eb19-4009-b9a2-7d6a2219391a" />

# Route Table part 2



## 1. Route Table Basics
A **route table** defines the path for a destination. It determines how traffic flows, especially when traffic is leaving the VCN. Traffic **inside** the VCN is handled by the **local route**, so internal communication does not require additional route rules.

A route table is always associated with a **subnet**. The association rules are important:

- **One subnet can be associated with only one route table.**
- **One route table can be associated with multiple subnets.**

For example:
- The **default route table** can be associated with multiple subnets (e.g., Subnet A, Subnet B, Subnet C).
- You cannot associate a single subnet with two different route tables at the same time.

This means:
- ✅ One route table → many subnets
- ❌ One subnet → many route tables

---

## 2. Local Routing Inside the VCN
Inside a VCN, instances in different subnets can communicate with each other because of the **VCN local route**. This local route is implicit and enables internal communication without any extra configuration.

Key point:
- Local traffic is automatically handled by the local route.
- Route tables mainly influence traffic leaving the VCN or going to specific external destinations.

---

## 3. Rule Priority: Most Specific Rule Wins
When multiple route rules overlap, the **most specific rule wins**.

### Example 1: Specific vs. Generic
Compare these two CIDR blocks:

- `0.0.0.0/0` — generic, matches all internet traffic.
- A specific IP range — more specific.

The specific range is considered the **most specific** and will be chosen.

### Example 2: Internet Gateway vs. Service Gateway
Imagine a VCN with a subnet and two possible destinations:

| Destination CIDR | Target |
|---|---|
| `0.0.0.0/0` | Internet Gateway |
| Object Storage CIDR | Service Gateway |

Object Storage is part of the Oracle Services Network and has its own IP range. Because `0.0.0.0/0` also matches Object Storage traffic, both rules could apply. However, the Object Storage CIDR is **more specific**, so traffic to Object Storage goes through the **Service Gateway**, not the Internet Gateway.

> **Critical rule:** Most specific route wins in case of overlapping rules.

### What if no rule matches?
If traffic does not match any route in the route table, the traffic is **dropped**.

---

## 4. Default vs. Custom Route Tables
There are two types of route tables:

### Default Route Table
- Automatically created when you create a VCN.
- Contains an **implicit local route**.
- In the console, the number of rules may show **0**, but the local route still exists behind the scenes.
- Can be associated with multiple subnets.

### Custom Route Table
- Created by you whenever needed.
- Also contains the implicit local route.
- Used to influence routing for specific subnets, such as separating public and private subnet behavior.

Each rule in a route table has:
1. **Destination CIDR block**
2. **Route target** (next hop)

---

## 5. Example: Public and Private Subnets
Consider a VCN with:
- A **public subnet**
- A **private subnet**

### Private Subnet Route Table
Private instances may need to download patches from the internet or access Oracle services.

| Destination | Target |
|---|---|
| `0.0.0.0/0` | NAT Gateway |
| Object Storage CIDR | Service Gateway |

- Internet-bound traffic uses the **NAT Gateway**.
- Object Storage traffic uses the **Service Gateway** because it is more specific.

### Public Subnet Route Table
Public instances may need direct internet access.

| Destination | Target |
|---|---|
| `0.0.0.0/0` | Internet Gateway |

- Internet-bound traffic uses the **Internet Gateway**.

If Object Storage is also required from the public subnet, a more specific Service Gateway rule can be added.

---

## 6. Supported Route Target Types
The following target types are valid for a route rule:

| Target Type | Typical Use Case |
|---|---|
| **Internet Gateway** | Public subnets that need direct internet access. |
| **NAT Gateway** | Private subnets that need to download from the internet. This is unidirectional, not bidirectional. |
| **Service Gateway** | Private access to Oracle services such as Object Storage. |
| **Local Peering Gateway** | Access to another VCN in the same region after peering. |
| **Dynamic Routing Gateway** | Communication between an on-premises network and your VCN. |
| **Private IP** | Route traffic to a specific instance in the VCN. |

---

# 7. Internet Gateway



## 1. What Is an Internet Gateway?
An **Internet Gateway (IGW)** is a VCN component that enables direct connectivity between a VCN and the internet. It is a **managed service**, meaning Oracle Cloud Infrastructure handles scaling, high availability, and fault tolerance automatically.

Key characteristics:
- Supports **bidirectional communication** (ingress and egress).
- Enables instances in a VCN to communicate with the internet.
- Allows internet hosts to initiate communication with instances in the VCN.
- Only **one Internet Gateway per VCN** is required — and you cannot create multiple IGWs for a single VCN.

---

## 2. Ingress vs. Egress Traffic
An Internet Gateway supports both directions of traffic:

| Direction | Description | Example |
|---|---|---|
| **Ingress** | Traffic entering the VCN from the internet. | An external user connects to a web server in your VCN. |
| **Egress** | Traffic leaving the VCN to the internet. | A VM in your VCN downloads updates from the internet. |

Because it supports both, the IGW enables full bidirectional communication.

---

## 3. Conditions for Internet Access
For an instance to send traffic to the internet through an Internet Gateway, **three conditions must be met**:

1. **The instance must be in a public subnet.**
2. **The instance must have a public IP address.**
3. **The subnet’s route table must have a valid route entry pointing to the Internet Gateway.**

> **Note:** Only one Internet Gateway is needed per VCN. It is associated at the VCN level and used by subnets via route tables.

---

## 4. Route Table Configuration Example
Consider a public subnet with a VM that needs to access the internet.

| Destination CIDR | Target |
|---|---|
| `0.0.0.0/0` | Internet Gateway |

- **Destination:** `0.0.0.0/0` represents all internet traffic.
- **Target:** The Internet Gateway.

This route entry allows the VM in the public subnet to send traffic to the internet. The IGW then handles both outbound (egress) and inbound (ingress) traffic.

---

## 5. Important Reminder: Security Rules
Routing alone is not enough. Even if:
- The VM has a public IP,
- The VM is in a public subnet,
- The route table points to the Internet Gateway,

you still need to **open the required ports** using **Security Lists** or **Network Security Groups (NSGs)**. These security rules control which traffic is allowed to reach or leave the instance. Without them, communication will fail.

> **Key takeaway:** Routing determines the path; security rules determine whether traffic is permitted.

---

## 6. Summary
- An **Internet Gateway** provides direct internet connectivity for a VCN.
- It supports both **ingress** and **egress** traffic.
- It is a **managed service** with built-in high availability.
- **One IGW per VCN** is sufficient and is the maximum allowed.
- To use an IGW, an instance must be in a **public subnet**, have a **public IP**, and be associated with a **route table** that points to the IGW.
- **Security rules** (Security Lists or NSGs) must also allow the traffic.

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-36-44" src="https://github.com/user-attachments/assets/2ae99cd6-731a-46a0-903c-6eacb4a648d1" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-37-22" src="https://github.com/user-attachments/assets/ff564296-4eb8-4cb2-a2ac-742b7e40ac19" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-37-45" src="https://github.com/user-attachments/assets/435b1908-e369-4373-9ac9-0838cd22ef2c" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-38-10" src="https://github.com/user-attachments/assets/5ab2be94-7b04-4821-bf9c-709bc0327f75" />

# 8. NAT Gateway

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-39-13" src="https://github.com/user-attachments/assets/2e9356cf-a8eb-4acc-97ea-1417ed60c5ca" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-39-38" src="https://github.com/user-attachments/assets/412bdba3-4e2a-4261-bfab-928ee53ba696" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-40-00" src="https://github.com/user-attachments/assets/a0f0d953-d75d-45a2-b953-2cb6f13ad4c9" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-40-33" src="https://github.com/user-attachments/assets/6e35601d-0440-4b80-9bde-3d6e0d6530ad" />

# 9. Service Gateway

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-41-14" src="https://github.com/user-attachments/assets/17b8ce12-15fc-4ca0-9f98-22bd69d95a27" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-41-38" src="https://github.com/user-attachments/assets/4a2a1cba-c4d2-4944-a15a-eab9ddf62b0f" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-41-59" src="https://github.com/user-attachments/assets/95d4a42b-aa85-4865-a7de-cf4ddc241626" />

<img width="1184" height="703" alt="Screenshot from 2026-09-24 15-42-29" src="https://github.com/user-attachments/assets/2d584765-17e9-4d79-a048-2bbd87e48c2b" />

# 10. Public Subnet

<img width="1565" height="817" alt="Screenshot from 2026-09-24 15-55-54" src="https://github.com/user-attachments/assets/958c2c1a-0c24-4f56-bd9a-fb874a5c4151" />

<img width="1579" height="718" alt="Screenshot from 2026-09-24 15-56-45" src="https://github.com/user-attachments/assets/32997e06-c64d-48fa-bd3d-644a4d53a2dd" />

# 11. Private Subnet

<img width="1588" height="812" alt="Screenshot from 2026-09-24 15-57-49" src="https://github.com/user-attachments/assets/b701ab5b-195d-4e3a-8c86-515047e59ed1" />

<img width="1523" height="586" alt="Screenshot from 2026-09-24 15-58-22" src="https://github.com/user-attachments/assets/8ff63412-5755-43db-8505-0bf3716f0b94" />

<img width="1590" height="795" alt="Screenshot from 2026-09-24 15-58-55" src="https://github.com/user-attachments/assets/dbab6840-67b1-40c6-b799-1676000fe21a" />

# 12. VCN Security

<img width="1172" height="693" alt="Screenshot from 2026-09-24 16-03-09" src="https://github.com/user-attachments/assets/e0c11fe3-1aba-4946-87e1-b01ddd2585e4" />

<img width="1172" height="693" alt="Screenshot from 2026-09-24 16-03-58" src="https://github.com/user-attachments/assets/37aa5b63-afe1-41b6-8463-5063fe032566" />

<img width="1172" height="693" alt="Screenshot from 2026-09-24 16-04-28" src="https://github.com/user-attachments/assets/479d564a-2086-41f8-9526-f3db85589860" />

<img width="1169" height="623" alt="Screenshot from 2026-09-24 16-05-02" src="https://github.com/user-attachments/assets/6b792ffe-2f4e-4467-80bd-dbaa08d61d0d" />

# 13. Network Security Groups

<img width="1169" height="623" alt="Screenshot from 2026-09-24 16-05-51" src="https://github.com/user-attachments/assets/883eb82e-0f5e-4913-a207-17711fc117f5" />

<img width="1195" height="700" alt="Screenshot from 2026-09-24 16-06-31" src="https://github.com/user-attachments/assets/e5ddb133-219e-41be-95fa-09f1836ded73" />

# VCN Security Part 2

<img width="1588" height="789" alt="Screenshot from 2026-09-24 16-07-58" src="https://github.com/user-attachments/assets/8db67542-f82c-4a7d-a582-2c9d461baae3" />

<img width="1511" height="687" alt="Screenshot from 2026-09-24 16-08-51" src="https://github.com/user-attachments/assets/4ab6bc0b-fef7-4fbe-b9c1-ee293cb63f9f" />

<img width="1595" height="817" alt="Screenshot from 2026-09-24 16-09-20" src="https://github.com/user-attachments/assets/7eee76ae-92f1-4e99-bafa-1b8dde07b48e" />

<img width="1595" height="817" alt="Screenshot from 2026-09-24 16-09-40" src="https://github.com/user-attachments/assets/f6152384-376c-465c-9e68-1e6fae1d9ae5" />


# 14. Security Lists

<img width="1624" height="851" alt="Screenshot from 2026-09-24 16-10-30" src="https://github.com/user-attachments/assets/12210c4a-b123-4691-9489-d924718153be" />

<img width="1611" height="790" alt="Screenshot from 2026-09-24 16-11-10" src="https://github.com/user-attachments/assets/b4e10030-7d38-45fd-842c-74ab3f7e02b7" />

<img width="1611" height="790" alt="Screenshot from 2026-09-24 16-11-30" src="https://github.com/user-attachments/assets/4bcbf173-187e-49ef-9f09-02cbc08b92ea" />

