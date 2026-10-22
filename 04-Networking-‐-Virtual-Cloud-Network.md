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
### 5. Availability Domains
### 6. IPv6 in a VCN
### 7. VCN as a Software-Defined Network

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

### What is CIDR?

CIDR, or Classless Inter-Domain Routing, is a compact notation used to represent a range of IP addresses. 

It is written as an IP address followed by a slash and a prefix length, such as 10.0.0.0/16. 

The prefix length tells how many leading bits are fixed, while the remaining bits can vary to create the address range. 

Since IPv4 addresses have 32 bits and each octet has 8 bits, the total number of addresses in a CIDR block is calculated with 2^(32 − prefix length). 

For example, 10.0.0.0/16 covers 10.0.0.0 through 10.0.255.255 and contains 2^16 = 65,536 total addresses. 

Understanding binary helps explain how CIDR works behind the scenes: each decimal octet is converted into 8 bits using place values such as 128, 64, 32, 16, 8, 4, 2, and 1. 

By mastering CIDR prefixes, you can quickly describe IP ranges, calculate network sizes, and understand how IPv4 addressing is organized.


### CIDR Notation

**A.B.C.D/x**

- **A.B.C.D** is an IP address.
- **/** is the slash character.
- **x** is a decimal number called the **prefix length**.

For example, instead of writing:

**10.0.0.0 to 10.0.255.255**

we can write:

**10.0.0.0/16**

The `/16` tells us how many leading bits are fixed. In this case, the first 16 bits—the first two octets—do not change. The remaining bits can vary, which creates the address range.

## Octets and IPv4 Bits

An **octet** is a group of 8 bits. IPv4 addresses have four octets:

**10 . 0 . 0 . 0**

Each octet contains 8 bits, so IPv4 has a total of:

**4 × 8 = 32 bits**

In the example **10.0.0.0/16**, the first two octets are fixed because the prefix length is 16. That means the first 16 bits are the network portion, and the remaining 16 bits are available for hosts. So the range becomes:

**10.0.0.0 – 10.0.255.255**

## How Many IP Addresses Are in a CIDR Block?

To calculate the total number of IP addresses in a CIDR block, use this formula:

**2^(32 − prefix length)**

The **32** comes from the total number of bits in an IPv4 address. The **prefix length** is the number after the slash.

For **10.0.0.0/16**:

**2^(32 − 16) = 2^16 = 65,536 addresses**

So a `/16` block contains 65,536 total IP addresses. In practical networking, the first and last addresses may be reserved for the network address and broadcast address, but the total block size is still 2^16.

Another example: a `/24` block has:

**2^(32 − 24) = 2^8 = 256 addresses**

## Understanding the Binary Behind CIDR

To really understand CIDR, it helps to see how decimal octets become binary. Each octet uses these place values:

**128, 64, 32, 16, 8, 4, 2, 1**

These correspond to powers of 2 from 2^7 down to 2^0.

## Why CIDR Matters

CIDR allows networks to be described efficiently without being tied to traditional fixed address classes. The prefix length tells you how many bits identify the network, while the remaining bits identify hosts. This makes CIDR useful for subnetting, routing, and allocating IP address ranges of different sizes.

# CIDR Blocks/Prefixes - part 2

CIDR blocks provide a compact way to represent IP address ranges using notation such as **A.B.C.D/x**. 

The prefix length indicates how many bits are used for the network portion, while the remaining bits are used for hosts. 

Subnetting allows larger networks to be divided into smaller ones, and a key rule is that a smaller prefix number represents a larger network—so **/16** is bigger than **/24**. For example, **/16** gives **2^16 = 65,536** addresses, while **/24** gives **2^8 = 256** addresses. 

In a **/24** network, the first 24 bits are the network address and the last 8 bits are the host address. 

Using the example **192.168.1.2/24**, the subnet mask is **255.255.255.0**, and a logical AND operation between the IP address and the subnet mask produces the network address **192.168.1.0**. 

Understanding these concepts helps you read CIDR notation, calculate network sizes, identify network addresses, and prepare for more advanced topics such as subnetting and virtual cloud networks.


### 1. CIDR Notation Recap

A CIDR prefix represents an IP address or a range of IP addresses. It is written in the form:

**A.B.C.D/x**

For example:

**192.168.1.0/24**

The notation contains:

- An IP address, such as **192.168.1.0**
- A slash character **/**
- A prefix length, such as **24**

The prefix length tells us how many leading bits are used for the network portion.

### 2. Subnetting

Subnetting is the process of breaking a larger network into smaller networks. Using subnetting, a larger CIDR prefix can be divided into smaller CIDR prefixes.

For example, a larger network can be split into multiple smaller subnets to organize devices, improve routing, or separate departments.

We will explore subnetting in more detail in upcoming sections.

### 3. Prefix Length and Network Size

An important rule to remember is:

**The smaller the prefix number, the larger the network.**

For example:

- **/16** is a larger network than **/24**
- **/16** gives **2^(32−16) = 2^16 = 65,536** addresses
- **/24** gives **2^(32−24) = 2^8 = 256** addresses

So even though `/16` looks like a smaller number than `/24`, it actually represents a much larger address range.

### 4. Network Bits and Host Bits

The prefix length separates the network portion from the host portion.

For a **/24** network:

- The first **24 bits** are the network address
- The last **8 bits** are the host address

For a **/16** network:

- The first **16 bits** are the network address
- The remaining **16 bits** are for host addresses

In a **/16** network, the host portion can range from:

**0.0 to 255.255**

### 5. Example: 192.168.1.2/24

Consider the IP address:

**192.168.1.2/24**

The `/24` subnet mask is:

**255.255.255.0**

This is because the first 24 bits are all set to 1:

**11111111.11111111.11111111.00000000**

Now convert the IP address to binary:

**192 = 128 + 64 = 11000000**  
**168 = 128 + 32 + 8 = 10101000**  
**1 = 00000001**  
**2 = 00000010**

So:

**192.168.1.2 = 11000000.10101000.00000001.00000010**

When we perform a logical **AND** between the IP address and the subnet mask, we get the network address.

Logical AND works like this:

- **1 AND 1 = 1**
- **1 AND 0 = 0**
- **0 AND 1 = 0**
- **0 AND 0 = 0**

Applying the AND operation:

11000000.10101000.00000001.00000010  AND  11111111.11111111.11111111.00000000 =  11000000.10101000.00000001.00000000

This gives:

**192.168.1.0**

So **192.168.1.0** is the network address for **192.168.1.2/24**.

# 3. Virtual Cloud Network

A Virtual Cloud Network, or VCN, is a software-defined private network that you create inside an Oracle Cloud Infrastructure region. 

It is a core OCI networking building block and acts like a private, isolated network for your cloud resources. 

When you create a VCN, you must attach at least one CIDR block, and you can have up to five IPv4 CIDR blocks and up to five IPv6 CIDR blocks, as long as they do not overlap. 

VCN CIDR sizes can range from `/16` to `/30`, and CIDR blocks can be resized after creation. 

Inside any CIDR, the first IP is the network address, the second IP is the subnet default gateway, and the last IP is the broadcast address; these are reserved and cannot be assigned to hosts. 

A VCN is regional, meaning it resides in one region, but it can span multiple availability domains within that region—it cannot span multiple regions. 

For IPv6, you can use an Oracle-allocated `/56` prefix or bring your own IPv6 prefix. Understanding VCNs is essential for designing secure and scalable OCI network architectures.

### What Is a VCN?

A VCN is:

- A virtual private network inside an OCI region
- A software-defined network
- A regional construct
- A network that can span multiple availability domains (ADs) within the same region

A VCN **cannot** span multiple regions. It always resides within a single region.

For example, if a region has three availability domains—AD1, AD2, and AD3—a VCN can span all three. But a VCN in Region 1 cannot extend into Region 2.

### CIDR Blocks in a VCN

When you create a VCN, you must associate **at least one CIDR block**. A CIDR block defines the IP address range for the VCN.

Key rules for VCN CIDR blocks:

- You can have up to **five IPv4 CIDR blocks**.
- If IPv6 is enabled, you can also have up to **five IPv6 CIDR blocks**.
- At least one CIDR block is mandatory.
- CIDR blocks must be **non-overlapping**.
- You can resize CIDR blocks even after the VCN is created.

#### Allowed VCN Size

A VCN can be created with a CIDR prefix length from **/16 to /30**.

Examples:

- `/16` is a very large VCN.
- `/24` is a smaller VCN.
- `/30` is a very small VCN.

### Reserved IP Addresses

Within any CIDR block, some IP addresses are reserved and cannot be assigned to hosts. The reserved addresses are:

1. The **first IP address** — network address
2. The **second IP address** — subnet default gateway address
3. The **last IP address** — broadcast address

#### Example: 192.168.0.0/24

Consider the CIDR block:

**192.168.0.0/24**

The reserved IP addresses are:

| Address | Purpose |
|---|---|
| 192.168.0.0 | Network address |
| 192.168.0.1 | Subnet default gateway |
| 192.168.0.255 | Broadcast address |

These three IPs cannot be allocated to hosts.

### VCN and Availability Domains

An OCI region can have:

- One availability domain, or
- Three availability domains

A VCN is regional, so it resides in a single region. However, if the region has multiple availability domains, the VCN can span across them. This allows resources in different ADs to be part of the same VCN.

Remember:

- **VCN can span multiple ADs within one region.**
- **VCN cannot span multiple regions.**

### IPv6 in a VCN

When using IPv6, you have two main options:

1. **Oracle-allocated IPv6 prefix** — Oracle provides a `/56` prefix.
2. **Bring Your Own IPv6 prefix (BYOIPv6)** — You can use your own IPv6 prefix.

This gives flexibility depending on your organization’s addressing needs.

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

# 5. Subnets

Subnets is a fundamental building block of a Virtual Cloud Network. 

We learned that a VCN can be divided into subnets, each represented in CIDR notation, and that a larger CIDR number means a smaller network. 

Subnet IP address ranges within a VCN must not overlap—if one CIDR is part of another, they overlap and cannot both be used. 

Subnet CIDRs can be changed even after creation. 

Subnets come in two types: AD-specific subnets, which reside in a single Availability Domain, and regional subnets, which can span all Availability Domains in a multi-AD region and are the recommended best practice. 

When creating a subnet, you specify its route table, security list, and DHCP options, and all instances in that subnet inherit this configuration. 

Finally, subnets can be public (VMs get both public and private IPs) or private (VMs get only private IPs), and this choice must be made at creation time since it cannot be changed later—databases typically belong in private subnets, while web servers typically belong in public subnets.

---

## 1. Dividing a VCN into Subnets

The first thing to understand is that a VCN can be divided into subnets. For example, if you have a VCN with the CIDR block `10.0.0.0/16`, you can divide it into multiple subnets. In our example, we create two subnets:

- **Subnet A:** `10.0.1.0/24`
- **Subnet B:** `10.0.2.0/24`

Like the VCN itself, each subnet is represented in CIDR notation.

### Key Rule: Larger Number = Smaller Network

Out of `/16` and `/24`, the `/16` is the bigger network, and the `/24` is the smaller network compared to `/16`. Keep this relationship in mind: **the larger the number after the slash, the smaller the network.**

---

## 2. Subnet IP Address Ranges Cannot Overlap

If a VCN contains multiple subnets (A, B, C, and D), each subnet has its own IP address range—and **those ranges cannot overlap**.

**Example 1 — Overlapping:**
Consider two CIDR blocks where one CIDR is a part of the other. In that case, they **do** overlap, and you cannot use both as subnet ranges.

**Example 2 — Not Overlapping:**
In this case, the two CIDR blocks are distinct and do not contain one another, so they do **not** overlap. This means we can safely use these IP addresses as the IP address range for our subnets.

> **Quick Check:** When presented with two CIDR blocks, pause and ask yourself: "Is one CIDR a part of the other?" If yes, they overlap.

---

## 3. Changing a Subnet's CIDR

Just like a VCN, you can also **change the CIDR of a subnet even after the subnet has been created**.

---

## 4. Types of Subnets: AD-Specific vs. Regional

A VCN always resides in a region. Some OCI regions have multiple Availability Domains (ADs)—for example, AD 1, AD 2, and AD 3—and a VCN can span multiple Availability Domains.

Subnets come in two types:

### AD-Specific Subnet
A subnet created in a **specific Availability Domain**. For example:
- Subnet A created inside Availability Domain 1
- Subnet B created inside Availability Domain 2
- Subnet C created inside Availability Domain 3

### Regional Subnet (Recommended)
A **regional subnet** can span **all three Availability Domains** in a region. This is typically the choice when creating a subnet and is considered the **best practice / recommended option**.

**Important caveat:** This multi-AD spanning only applies in a **multi-AD region**. If your region has a single Availability Domain, AD-specific and regional subnets are one and the same.

---

## 5. Subnet-Level Configuration

When you create a subnet, you typically specify information such as:

- Which **route table** should be associated with the subnet
- What **security list** should be associated with the subnet
- What **DHCP options** are associated with the subnet

### How Instances Inherit Configuration

All instances that are part of a subnet (Instance A, Instance B, Instance C, etc.) **draw their configuration from the subnet**. For example, if the Default Route Table is associated with the subnet, then all routing information in that Default Route Table is drawn by the instances—because instances are ultimately placed in subnets. This is a key learning objective.

---

## 6. Public Subnets vs. Private Subnets

Because we have different types of workloads, we have different subnet types:

### Public Subnet
A subnet inside which the virtual machine has **both a public IP and a private IP address** assigned to the vNIC.

### Private Subnet
A subnet inside which the VM has **only a private IP address**—no public IP is assigned to the vNIC.

### Which Workloads Go Where?

- **Database servers** → typically deployed in a **private subnet**
- **Web servers** → typically deployed in a **public subnet**

### A Critical Decision Point

When you create a subnet, you must decide **at that moment** whether the subnet will be public or private—**you cannot change it later**. So, while creating a subnet, decide whether you require public or private.

# 6. Route Tables 

A route table determines how traffic flows inside the VCN and how it flows outward when originating from the VCN, effectively defining the path to a destination. 

There are two types of route tables: the default route table, which is automatically created with every VCN, and custom route tables, which you create yourself. 

Both types contain an implicit local route—invisible in the console, making the default route table appear empty when it isn't—that enables subnets and their instances to communicate with each other without any additional rules. 

Custom route tables are useful because public and private subnets typically cannot share a single route table when you need to influence their routing differently. 

A route table consists of two columns: the destination CIDR block (such as `0.0.0.0/0` for the internet) and the target or next hop (such as an internet gateway). 

Beyond internet gateways, allowed targets include service gateways, NAT gateways, dynamic routing gateways, local peering gateways, and private IPs.

---

## 1. What Does a Route Table Do?

A route table is going to determine:

- **How traffic flows inside the VCN**
- **How traffic flows when it originates from the VCN** and heads outward
- **The path for a destination**—in a way, the route table defines the path traffic takes

---

## 2. Two Types of Route Tables

### Default Route Table

The **default route table** is **automatically created**. Whenever you create a VCN, a default route table is created for you.

**The Implicit Local Rule:**
The default route table has a rule that is **implicit**. Consider a VCN with three subnets—Subnet A, Subnet B, and Subnet C. When you create the VCN, you get the default route table, and all these subnets are associated with it. This means **they can communicate with each other**, and there is **no requirement to add any rule** to establish communication between subnets inside the VCN.

**Why is this so?** Because the default route table contains a **local route**—which is why it's called implicit. If you go to the route table, you will not be able to see this local route. It will feel like the default route table is empty—**but it is not empty**. It has a local route that facilitates communication between the subnets (and the instances within them). That is the significance of the local route and the default route table.

### Custom Route Table

The second type is the **custom route table**—one that you create yourself. When creating it, you give it a name and click Create.

**Key point:** Whether it is a default route table or a custom route table, it is **going to have the local route**.

**Why create a custom route table?** Because your VCN can have two types of subnets—**public and private**. To influence the routing of each of these subnets differently, they typically cannot be associated with a single route table. Hence, we create custom route tables and associate them with, for example, our public subnet.

---

## 3. Anatomy of a Route Table

A route table has **two columns**:

| Destination CIDR Block | Target (Next Hop) |
|---|---|
| The CIDR range of the destination | Where to send the traffic |

### Example: Routing Traffic to the Internet

Imagine a VCN containing Subnet A, with an instance that wants to talk to the internet. Between the VCN and the internet sits an **internet gateway**.

- **Destination CIDR block:** The destination is the internet, so we specify the internet's CIDR range: `0.0.0.0/0`
- **Target (next hop):** We want to send the traffic to the **internet gateway**, so we specify the internet gateway as the target

This is just one example to show how a route table looks.

---

## 4. Other Allowed Target Types

An internet gateway is just one example of a target. Other allowed target types for a route rule include:

- **Service gateway**
- **NAT gateway**
- **Dynamic routing gateway**
- **Local peering gateway**
- **A private IP**

(These will be covered in more detail in the slide deck.)

---

# Route Table part 2


A route table is always associated with a subnet, and the association is one-to-many: one subnet can be associated with only one route table, but one route table can be associated with multiple subnets (as with the default route table). 

The VCN local route enables communication between instances in different subnets. 

When rules overlap, the most specific rule wins—for example, traffic to Object Storage goes through the service gateway rather than the internet gateway because the Object Storage CIDR is more specific than `0.0.0.0/0`—and if no rule matches, traffic is dropped. 

The default route table shows zero rules despite containing an implicit local route, and each rule specifies a destination CIDR and route target. 

Supported targets include internet gateways (public internet access), NAT gateways (unidirectional internet access for private subnets), service gateways (private access to Oracle services), local peering gateways (same-region VCN peering), dynamic routing gateways (on-premises connectivity), and private IPs (routing to an instance in the VCN).

---

## 1. Route Table Basics

As mentioned earlier, **a route table defines the path for the destination**. It determines how traffic is going to flow—specifically, **when you are sending traffic out of the VCN**. Local traffic inside the VCN is already taken care of by the **local route**.

### Route Tables Are Associated with Subnets

Inside the VCN, we can have different subnets—Subnet 1, Subnet 2, and so on. **A route table is always associated with a subnet.**

---

## 2. Key Rule: One-to-Many Association

This is a key learning objective:

- **One subnet can be associated with only one route table.**
- **The same route table can be associated with multiple subnets.**

For example, the default route table can be associated with three subnets if there are three subnets.

Now consider two route tables—a default route table and a custom route table—and two subnets, Subnet A and Subnet B. **It cannot be the case where one subnet is associated with both route tables.** That configuration is not possible.

**What is possible:** One subnet is associated with only one route table. But the reverse is possible—**each route table can be associated with multiple subnets**. That is exactly the case with the default route table.

---

## 3. Local Routing

The **VCN local route** enables communication between instances in different subnets inside the VCN. This is another key point.

---

## 4. The Most Specific Rule Wins

When rules overlap, **the most specific rule wins**. What does "most specific" mean? Let's look at two examples:

- Compare a generic CIDR with a narrower one—the narrower one is the **most specific**.
- Consider this setup: a VCN, a Subnet, the Internet, and the Oracle Services Network (for example, Object Storage). The subnet's route table has two entries:
  - `0.0.0.0/0` → **Internet Gateway**
  - The Object Storage CIDR range → **Service Gateway**

Because `0.0.0.0/0` denotes everything on the internet, the Object Storage public IP address is obviously a subset of it. So when traffic originates from the subnet and wants to reach Object Storage, which gateway does it choose—the internet gateway or the service gateway?

**It chooses the service gateway**, because that rule is **most specific**. This concept is very critical, which is why we took extra time to explain it. **The most specific rule wins in case of overlapping rules.**

### No Match = Drop

**If there is no matching rule, the traffic is going to be dropped.** This is also a key learning objective.

---

## 5. The Two Types of Route Tables

As mentioned at the start:

1. **Default route table** — created automatically when you create a VCN
2. **Custom route table** — created by you whenever you need it

**Interesting detail:** In the default route table, the number of rules shows **zero**—even though there is one implicit rule, the local route. It does not say one; it says zero. Make a note of that. Each rule specifies the **destination CIDR** and the **route target**.

---

## 6. Key Diagram: Public and Private Subnets

Consider a VCN with a **public subnet** and a **private subnet**, each with its own route table:

### Private Subnet Route Table
- **Database systems downloading patches from the internet** → `0.0.0.0/0` → **NAT Gateway**
- **Interacting with Object Storage** (part of the Oracle Services Network) → Object Storage CIDR → **Service Gateway**

Traffic from the private subnet destined for Object Storage could also match `0.0.0.0/0`, but the Object Storage rule is **most specific**, so traffic goes via the **service gateway**.

### Public Subnet Route Table
- **Instances interacting with the internet** → `0.0.0.0/0` → **Internet Gateway**

---

## 7. Supported Target Types

The following are all valid targets for a route rule:

| Target Type | Typical Use Case |
|---|---|
| **Internet Gateway** | Public subnets needing direct access to the internet |
| **NAT Gateway** | Private subnets whose instances need to download from the internet—**unidirectional, not bidirectional** |
| **Service Gateway** | Private access to Oracle services like Object Storage |
| **Local Peering Gateway** | Talking to another VCN in the same region that you've peered with (local/remote peering covered in upcoming lessons) |
| **Dynamic Routing Gateway** | Communication between your on-premises network and your VCN |
| **Private IP** | Routing traffic to an instance in the VCN |

---

# 7. Internet Gateway

An internet gateway is the gateway you add to a VCN to enable direct connectivity to the internet, and it supports both **ingress** traffic (internet → VCN) and **egress** traffic (VCN → internet)—making it a **bidirectional** communication path where even internet instances can reach instances within the VCN. 

To use it, three conditions must be met: the instance must be in a **public subnet**, the instance must have a **public IP**, and the subnet's **route table must contain a valid entry pointing to the internet gateway** (destination `0.0.0.0/0`, target: internet gateway). 

Only **one internet gateway is needed per VCN**—in fact, you cannot create multiple—and as a managed service, OCI handles its scaling, high availability, and fault tolerance. 

Finally, remember that routing alone isn't enough: you must also ensure the appropriate **ports are opened** via security lists or network security groups, which are covered in dedicated upcoming lessons.

---

## 1. Ingress and Egress Traffic

Picture a VCN and the internet. Now, consider the **direction of the arrow**:

- If the arrow points **towards the VCN**—traffic flowing from the internet to the VCN—we call it **ingress** traffic. This is ingress **to** the VCN.
- If the arrow points **outward from the VCN to the internet**—traffic flowing out of the VCN—we call it **egress** traffic.

Why draw both diagrams? To illustrate a key fact: **an internet gateway supports both configurations—it supports ingress as well as egress traffic.**

---

## 2. What Is an Internet Gateway?

A VCN is a construct. If you would like to enable **direct connectivity to the internet**, the gateway you add to the VCN is the **internet gateway**.

---

## 3. Conditions for Using the Internet Gateway

To use the gateway, some conditions must be met. Who can send traffic to the internet? For that to occur:

1. **The instance must be in a public subnet.**
2. **The instance must have a public IP.**
3. **The subnet in which the instance resides must have a valid route table entry pointing to the internet gateway.**

### One Gateway per VCN

For a VCN, **you just need one internet gateway**—only one internet gateway is needed for each VCN. It's a **managed service**: you don't need to worry about scaling, high availability, or fault tolerance. Oracle Cloud Infrastructure takes care of these things.

---

## 4. Key Characteristics (from the Deck)

- Using an internet gateway, you can **talk to the internet**.
- It enables **bidirectional communication**—even instances on the internet will be able to talk to instances within the VCN.
- It enables **direct connectivity to the internet**.
- It supports both **egress** (traffic originating from the VCN toward the internet) and **ingress** (traffic originating from the internet to your VCN).
- It's a managed offering, so you don't need to create multiple internet gateways. In fact, **you cannot create multiple internet gateways for a VCN**. Only **one internet gateway per VCN** is what you need.

---

## 5. Internet Gateway as a Route Target

Here's how the internet gateway appears as a route target in a route table. **Focus on the public subnet**—when we talk about the private subnet, the internet gateway is not relevant (we'll cover the NAT gateway in an upcoming lesson).

Consider a virtual machine inside a public subnet that wants to talk to the internet. Note the **bidirectional** nature of the traffic.

For this to work, the VM has:

- A **public IP address** associated with it (not represented in the diagram, but present)
- Deployment in a **public subnet**
- A **route table associated with the public subnet** that contains a route out to the internet through the internet gateway

The route entry looks like this:

| Destination CIDR | Route Target |
|---|---|
| `0.0.0.0/0` | Internet Gateway |

---

## 6. A Word of Caution: Security Rules

Apart from the routing conditions, you also need to take care of **opening the ports**. We're not covering that here, but there are dedicated lessons on **security lists** and **network security groups** coming up—that is also important. The routing may be fine, the VM may have a public IP, and the VM may be in a public subnet—but **you also need the ports opened** for communication to be successful. Keep a note of that: we're talking about the **security rules**.

---

# 8. NAT Gateway

Whose purpose is to give instances in a private subnet—which have only private IPs—access to the internet (a key use case being database servers downloading patches). 

The NAT gateway is **unidirectional**: private instances can initiate outbound connections and receive responses, but inbound connections initiated from the internet are denied—unlike the bidirectional internet gateway. 

Outbound traffic carries the NAT gateway's **public IP** as its source IP, and when you create a NAT gateway you can choose either an **ephemeral** or **reserved** public IP. 

It supports **TCP, UDP, and ICMP ping** traffic, supports **20,000 concurrent connections**, and as a managed, highly available solution it replaces the older NAT instance approach. 

A notable feature is the ability to **block all traffic through the gateway** regardless of route or security rules. 

For routing, the private subnet must be associated with a route table containing a route to the internet via the NAT gateway—and critically, a NAT gateway **can only be used by resources in its own VCN**, not by peered VCNs or connected on-premises networks. 

This is why the architecture places database servers in the private subnet: they can reach out to the internet when needed, but nothing on the internet can initiate a connection back to them.

---

## 1. The Problem NAT Solves

Picture a VCN containing a **private subnet**, with an instance inside it, and the internet outside. Instances deployed in a private subnet have **only a private IP address—no public IP**. Therefore, they **cannot communicate directly with the internet** because they lack a public IP.

The NAT gateway provides those instances with **access to the internet**.

**A key use case:** database servers deployed in a private subnet that need to **download patches from the internet** can use the NAT gateway.

---

## 2. Outbound Only: NAT Is Unidirectional

There are two or three important things to know:

- **Instances in the private subnet can initiate connections to the internet.** Along with that, they can also **receive responses**—responses to the connections they have initiated. That is allowed.
- **Inbound connection requests are not allowed.** If these instances receive inbound connections initiated from the internet, that is **denied**.

So: they can initiate connections to the internet and receive responses, but inbound connections initiated from the internet are denied. **Unlike the internet gateway, the NAT gateway is unidirectional in nature.**

---

## 3. The Source IP for Outbound Traffic

For outbound traffic, since these instances don't have a public IP address, what is the source IP of the outbound request? **It is the NAT device's public IP—in our case, the NAT gateway's public IP.**

This also means that **whenever you create a NAT gateway, a public IP address is assigned to the NAT gateway**.

---

## 4. Supported Traffic Types

The NAT gateway supports:

- **TCP traffic**
- **ICMP ping traffic**
- **UDP traffic**

---

## 5. Blocking Traffic Through the NAT Gateway

One interesting feature: let's say you created the NAT gateway and would like to **block traffic flowing through it**. There is functionality for that—after creating the NAT gateway, you can go ahead and block the traffic.

**What happens then?** Regardless of any route rules or security rules you have in the VCN, **all traffic that flows through the NAT gateway is going to be blocked.**

---

## 6. Key Data Points (from the Deck)

### Concurrent Connections
The number of concurrent connections supported is **20,000**. Good to know.

### Public IP Options
When you create a NAT gateway, you have **two options**:

1. **Ephemeral IP address** — Oracle assigns an IP address to the NAT gateway. As the name suggests, it is **not permanent**.
2. **Reserved IP address** — if you have reserved an IP address, you can assign it to the NAT gateway.

Either way, this is a **public IP address**—unlike the instances in the private subnet, which have only a private IP.

### Routing
For instances in a private subnet to talk to the internet, **the subnet must be associated with a route table that has a route out to the internet through the NAT gateway**.

### Scope Limitation: Own VCN Only
A NAT gateway **can be used only by resources in the gateway's own VCN**. Why is this important?

- If your VCN is **peered with another VCN** (peering is covered in upcoming lessons), and your VCN has a NAT gateway, resources in the *other* VCN **cannot** access the internet through your NAT gateway.
- Similarly, if your VCN is **connected to your on-premises network**, resources in the on-prem network **cannot** use the NAT gateway.

**The conclusion is simple: a NAT gateway can be used only by resources that exist in the VCN to which the NAT gateway is attached.**

---

## 7. Architecture Example

Consider a private subnet containing a database system. The database servers want to communicate with the internet. Note the **direction of the arrow—it's unidirectional**. They can do this through the NAT gateway. But instances on the internet **cannot** initiate a connection and reach the database system.

And that is exactly what we need—which is precisely why we put the database servers in the private subnet.

---

# 9. Service Gateway

The Oracle Services Network is reserved for Oracle services that have public IP addresses, which are typically reached over the internet—but that is not the best practice, because it exposes data. 

The service gateway enables cloud resources with only private IPs to privately access Oracle services, with traffic traveling over the Oracle network fabric and never traversing the internet—providing a secure and private path. 

Hosts in the VCN need no public IPs, and neither an internet gateway nor a NAT gateway is required—the service gateway alone suffices. 

A key concept is the **services CIDR label**, a string representing all regional public IP address ranges; using it instead of manually entered ranges means you don't have to adjust routing, security rules, or route tables if the service's public IPs change (for example, `OCI PHX Object Storage`). 

In the architecture example, a private subnet's route table sends internet-bound traffic to the NAT gateway and object-storage-bound traffic to the service gateway, with the services CIDR label used as the destination. 

Finally, the service gateway is a **regional** service, enabling access to supported Oracle services in the same region.

---

## 1. Understanding the Oracle Services Network (OSN)

The **Oracle Services Network** is basically **reserved for Oracle services**. These services have **public IP addresses**. So, typically, when you try to access these Oracle services, you reach them **over the internet**.

**However**—if we use or leverage a service gateway, then cloud resources that **don't have public IPs**—that is, cloud resources with only **private IP addresses**—can reach out to these Oracle services, and that communication is going to be **private**. Basically, this enables **private access**.

**The best part:** your hosts in the VCN can **privately access the Oracle Services Network**. And when I say private access, **the traffic is never going to traverse over the internet**—the traffic always travels over the **Oracle network fabric**.

---

## 2. Why Does Private Access Matter?

You may wonder: why are we so concerned about privately accessing the Oracle Services Network? Because **it all boils down to not exposing data when traffic goes over the internet.**

The best practice is to access those services **privately without exposing the data**—and that is where the service gateway comes into action.

---

## 3. Services CIDR Label

Let me now introduce a concept known as the **services CIDR label**.

A services CIDR label is **a string which represents all regional public IP address ranges**.

### The Problem with Manual Ranges

I mentioned that all the Oracle services in the Oracle Services Network have public IP addresses—and that is a **range**, not a single public IP address. One way to use those ranges is to **manually enter the public IP address ranges**.

**The problem with this approach:** if the service's public IP addresses change, you might have to adjust different things—routing, security rules, route tables—everywhere you have to **manually adjust**.

### The Benefit of Services CIDR Labels

If you use a **string that corresponds to the public IP address ranges**, then you **don't have to make those adjustments**. That is the benefit of using the services CIDR label.

**Example:** `OCI PHX Object Storage` — the services CIDR label for Phoenix Object Storage looks like a string representing those ranges.

---

## 4. Service Gateway on the Deck

As mentioned, the Oracle Services Network is reserved for Oracle services. Typically, we reach those services **over the internet** because these services have public IP addresses. **But is this the best practice? No.** The best practice is to access those services **privately without exposing the data**—and that is where the **service gateway** comes into action.

### Key Characteristics

Using the service gateway, you can access Oracle services **privately**, wherein:

- The traffic travels over the **Oracle network fabric**
- It **never traverses the internet**
- It provides a **secure and private path** for your network traffic

**The best part:** hosts in the VCN **don't need public IP addresses**. They can have only private IP addresses and still access Oracle services in the Oracle Services Network. What this means is: **you don't need an internet gateway, and you don't need a NAT gateway**. Just by using a service gateway, you can access those services privately.

---

## 5. Architecture Example

In this architecture, we're concerned with the **private subnet**, because there are servers deployed there. These servers have **no public IP—only a private IP**. They want to access the **object storage service**, which is part of the Oracle Services Network.

So we deploy a **service gateway** and make the corresponding changes in the **route table**. (The route table shown is for the private subnet.)

In the route table:
- If the servers want to talk to the **internet**, the route target (next hop) is the **NAT gateway**
- If the servers want to communicate with **object storage services privately**, the route target is the **service gateway**

### Using the Services CIDR Label in the Route Table

Remember, the destination CIDR is usually the range of IP addresses—in previous lessons, we put `0.0.0.0/0`. But in the case of Oracle services in the Oracle Services Network, **we use the services CIDR label**, such as `OCI PHX Object Storage`. So rather than manually entering IP addresses in the destination, **just use the services CIDR label** and define the route target.

---

## 6. Regional Scope

One last point: the service gateway is **regional**. That means it enables access to supported Oracle services **in the same region**, because it is a regional service.

---

# 9. Public Subnet

## Lesson Definition
A **Public Subnet** is a subnet within a VCN that allows instances deployed inside it to be assigned **public IP addresses** on their Virtual Network Interface Cards (VNICs). When combined with a route table entry pointing to an Internet Gateway and appropriate security rules, a public subnet enables instances to communicate directly with the internet.

---

## Learning Objectives
By the end of this lesson, you will be able to:
- Define a public subnet and its purpose.
- Explain how public IP addresses are assigned to instances in a public subnet.
- Identify the components required for internet communication from a public subnet.
- Configure a public subnet with the necessary route table and security rules.
- Visualize the architecture of a public subnet with internet access.

---

## 1. Types of Subnets in a VCN
Inside a VCN, there are two types of subnets:
1. **Public Subnet**
2. **Private Subnet**

This lesson focuses on the **public subnet**.

---

## 2. What Is a Public Subnet?
When creating a subnet in the OCI Console, you will see an option under **Subnet Access**:
- **Public Subnet** — This is the **default choice**.
- **Private Subnet**

### Key Feature
Selecting **Public Subnet** enables the ability to assign **public IP addresses** to the virtual NICs (VNICs) of instances deployed within that subnet.

- If you do **not** select public subnet, you **cannot** assign a public IP address to instances.
- A public IP address is allocated to the **instance's VNIC**, not the subnet itself.

---

## 3. How Public Subnet Works
Consider a VCN with a public subnet containing virtual machine instances (VM1, VM2). The public subnet allows these instances to have public IP addresses.

For an instance in a public subnet to communicate with the internet, the following must be in place:

### Step 1: Create a Public Subnet
- Select **Public Subnet** under Subnet Access when creating the subnet.

### Step 2: Deploy Instances
- Deploy virtual machine instances inside the public subnet.
- Enable **public IP address** for the instance's VNIC.

### Step 3: Associate a Route Table
- Associate the subnet with a route table that has a route entry to the internet.

| Destination CIDR | Target |
|---|---|
| `0.0.0.0/0` | Internet Gateway |

### Step 4: Configure Security Rules
- Open the required ports using:
  - **Security Lists** (associated with the subnet)
  - **Network Security Groups (NSGs)**
- Without proper security rules, communication will fail even if routing is correct.

---

## 4. Architecture Overview
Imagine the following setup:

- **VCN**
  - **Private Subnet**
  - **Public Subnet**
    - VM instance with public IP enabled on its VNIC
    - Route table: `0.0.0.0/0` → Internet Gateway
    - Security rules allowing traffic

- **Internet Gateway** attached to the VCN.

This configuration allows the VM in the public subnet to communicate with the internet.

---

## 5. Summary
- A **public subnet** allows instances to have **public IP addresses** on their VNICs.
- **Public Subnet** is the default option when creating a subnet in OCI.
- To enable internet communication from a public subnet, you need:
  1. A public subnet.
  2. An instance with a public IP on its VNIC.
  3. A route table with `0.0.0.0/0` → Internet Gateway.
  4. Security rules (Security Lists or NSGs) allowing the traffic.
- Public IP addresses are assigned to the **VNIC** of the instance, not the subnet.

# 10. Private Subnet


A **Private Subnet** is a subnet within a VCN that **prohibits public IP addresses** for instances deployed inside it. Instances in a private subnet can only have **private IP addresses**. To enable outbound internet access, a **NAT Gateway** is used. To communicate with an on-premises environment, a **Dynamic Routing Gateway (DRG)** is used.

---

## Learning Objectives
By the end of this lesson, you will be able to:
- Define a private subnet and its key characteristics.
- Explain why instances in a private subnet cannot have public IP addresses.
- Identify the gateways used for internet and on-premises connectivity from a private subnet.
- Describe how a route table is configured for a private subnet.
- Visualize a typical private subnet architecture with NAT Gateway and DRG.

---

## 1. What Is a Private Subnet?
When creating a subnet inside a VCN, you have two options under **Subnet Access**:
- **Public Subnet**
- **Private Subnet**

A **private subnet**:
- Does **not** allow public IP addresses for instances.
- Allows instances to have **only private IP addresses**.
- Prohibits the assignment of public IPs to the VNICs of instances created inside it.

This is the opposite of a public subnet, where public IPs are allowed.

---

## 2. IP Addressing in a Private Subnet
- Instances deployed in a private subnet receive **only private IP addresses**.
- They **do not** have public IP addresses.
- This restriction is automatically enforced when you create the subnet as a private subnet.

Because instances lack public IPs, they cannot directly communicate with the internet or external networks.

---

## 3. Connectivity Options for Private Subnet Instances
Even though private instances lack public IPs, they can still communicate with external networks using specific gateways:

| Destination | Gateway | Purpose |
|---|---|---|
| **Internet** | **NAT Gateway** | Allows outbound internet access (e.g., downloading patches). |
| **On-Premises Network** | **Dynamic Routing Gateway (DRG)** | Enables communication with your on-premises environment. |

### NAT Gateway
- Provides outbound internet access for private instances.
- Allows responses to outbound-initiated connections.
- Blocks inbound connections initiated from the internet.
- Covered in detail in a previous lesson.

### Dynamic Routing Gateway (DRG)
- Used to connect your VCN to an on-premises network.
- Will be covered in an upcoming lesson.
- For now, note that DRG is the gateway for on-premises communication.

---

## 4. Route Table for a Private Subnet
The route table for a private subnet typically contains entries that direct traffic to the appropriate gateway.

Example route table for a private subnet:

| Destination CIDR | Target |
|---|---|
| `0.0.0.0/0` | NAT Gateway |
| On-premises CIDR | Dynamic Routing Gateway |

- Internet-bound traffic (`0.0.0.0/0`) goes through the **NAT Gateway**.
- Traffic destined for the on-premises network goes through the **DRG**.

---

## 5. Architecture Overview
Consider a VCN with a private subnet containing virtual machine instances.

- **Private Subnet**
  - Instances with only private IP addresses.
  - Route table:
    - `0.0.0.0/0` → NAT Gateway
    - On-prem CIDR → Dynamic Routing Gateway

- **NAT Gateway** attached to the VCN for internet access.
- **Dynamic Routing Gateway** attached to the VCN for on-premises connectivity.

This setup allows private instances to:
- Initiate outbound internet connections via NAT Gateway.
- Communicate with on-premises resources via DRG.
- Remain protected from inbound internet-initiated connections.

---

## 6. Summary
- A **private subnet** prohibits public IP addresses for instances.
- Instances have **only private IP addresses**.
- **NAT Gateway** provides outbound internet access.
- **Dynamic Routing Gateway (DRG)** enables on-premises communication.
- The route table for a private subnet directs traffic to these gateways.
- Private subnets are ideal for resources that should not be directly exposed to the internet, such as database servers.

---

VCN security in OCI relies on layering several strategies: private subnets, IAM policies, instance firewalls, route tables and gateways, security zones, and two virtual firewall constructs, security lists and network security groups. 

Security zones are tied to a compartment and prohibit public IP addresses, permitting only private subnets. 

The housing society analogy clarifies the two firewall constructs: a security list works like the main gate guard, protecting an entire subnet, while an NSG works like the guard at each house, protecting individual instances through their VNICs.

 You can use either construct alone or both together, with limits of up to five security lists per subnet and five NSGs per VNIC. 

Every new VCN also comes with a default route table and a default security list. 

Later lessons will cover security lists and NSGs in more depth.

## 1. Strategies for Securing a VCN

OCI offers several complementary ways to control security for a VCN:

1. **Public and private subnets:** A subnet can be designated as private so its resources are not directly reachable from the internet.
2. **Security rules:** Two constructs control traffic in a VCN: **security lists** and **network security groups (NSGs)**.
3. **Instance-level firewall rules:** Firewall rules can be configured directly on the instance.
4. **IAM policies:** Identity and Access Management policies control who can create or configure the VCN, subnets, security lists, and NSGs.
5. **Route tables and gateways:** Route tables and different gateway types shape how traffic flows in and out of the network.
6. **Security zones:** These ensure networking resources comply with Oracle's security principles and best practices.

### Security Zones

- A security zone is always associated with a **compartment**.
- It does **not permit public IP addresses**.
- As a result, it allows only **private subnets**.

## 2. The Housing Society Analogy

The two security constructs are easiest to understand through an analogy.

Imagine a **housing society** with several row houses (House A, B, C, D). The society has a **main gate with a main guard**, and **each house has its own dedicated guard**.

For a visitor to reach House A:

1. The visitor must first be allowed through the **main gate** by the main guard.
2. The visitor must then be allowed in by **House A's own guard**.

### Mapping the Analogy to OCI

| Analogy | OCI Equivalent |
|---|---|
| Housing society | Subnet |
| Individual houses | Virtual machine instances |
| Main gate guard | Security list |
| Guard at each house | Network security group (NSG) |
| Visitor / person | Network traffic |

## 3. Security Lists vs. Network Security Groups

Both are **virtual firewall** features. The key difference is where they are applied:

- **Security list:** Associated with a **subnet**. It protects everything in the subnet, like the main gate guard.
- **Network security group (NSG):** Associated with the **VNIC (virtual network interface card)** of an instance. It protects individual resources, like the guard at each house.

You may use **security lists alone**, **NSGs alone**, or **both together**.

## 4. Key Limits

| Resource | Limit |
|---|---|
| Security lists per subnet | Up to **5** |
| NSGs per VNIC | Up to **5** |

## 5. Defaults to Remember

- When you create a VCN, a **default route table** is created automatically.
- Similarly, a **default security list** is created automatically with the VCN.

## Key Terms

- **VCN (Virtual Cloud Network):** A private network you set up in OCI.
- **Security list:** A subnet-level virtual firewall.
- **Network security group (NSG):** A VNIC-level virtual firewall.
- **VNIC:** The virtual network interface card attached to an instance.
- **Security zone:** A compartment-level policy that enforces security best practices, including private-only subnets.
- **IAM policy:** A rule controlling who can manage network resources.

---

# 11. VCN Security

VCN security in OCI relies on layering several strategies: private subnets, IAM policies, instance firewalls, route tables and gateways, security zones, and two virtual firewall constructs, security lists and network security groups. 

Security zones are tied to a compartment and prohibit public IP addresses, permitting only private subnets. 

The housing society analogy clarifies the two firewall constructs: a security list works like the main gate guard, protecting an entire subnet, while an NSG works like the guard at each house, protecting individual instances through their VNICs.

 You can use either construct alone or both together, with limits of up to five security lists per subnet and five NSGs per VNIC. 

Every new VCN also comes with a default route table and a default security list. 

Later lessons will cover security lists and NSGs in more depth.

## 1. Strategies for Securing a VCN

OCI offers several complementary ways to control security for a VCN:

1. **Public and private subnets:** A subnet can be designated as private so its resources are not directly reachable from the internet.
2. **Security rules:** Two constructs control traffic in a VCN: **security lists** and **network security groups (NSGs)**.
3. **Instance-level firewall rules:** Firewall rules can be configured directly on the instance.
4. **IAM policies:** Identity and Access Management policies control who can create or configure the VCN, subnets, security lists, and NSGs.
5. **Route tables and gateways:** Route tables and different gateway types shape how traffic flows in and out of the network.
6. **Security zones:** These ensure networking resources comply with Oracle's security principles and best practices.

### Security Zones

- A security zone is always associated with a **compartment**.
- It does **not permit public IP addresses**.
- As a result, it allows only **private subnets**.

## 2. The Housing Society Analogy

The two security constructs are easiest to understand through an analogy.

Imagine a **housing society** with several row houses (House A, B, C, D). The society has a **main gate with a main guard**, and **each house has its own dedicated guard**.

For a visitor to reach House A:

1. The visitor must first be allowed through the **main gate** by the main guard.
2. The visitor must then be allowed in by **House A's own guard**.

### Mapping the Analogy to OCI

| Analogy | OCI Equivalent |
|---|---|
| Housing society | Subnet |
| Individual houses | Virtual machine instances |
| Main gate guard | Security list |
| Guard at each house | Network security group (NSG) |
| Visitor / person | Network traffic |

## 3. Security Lists vs. Network Security Groups

Both are **virtual firewall** features. The key difference is where they are applied:

- **Security list:** Associated with a **subnet**. It protects everything in the subnet, like the main gate guard.
- **Network security group (NSG):** Associated with the **VNIC (virtual network interface card)** of an instance. It protects individual resources, like the guard at each house.

You may use **security lists alone**, **NSGs alone**, or **both together**.

## 4. Key Limits

| Resource | Limit |
|---|---|
| Security lists per subnet | Up to **5** |
| NSGs per VNIC | Up to **5** |

## 5. Defaults to Remember

- When you create a VCN, a **default route table** is created automatically.
- Similarly, a **default security list** is created automatically with the VCN.

## Key Terms

- **VCN (Virtual Cloud Network):** A private network you set up in OCI.
- **Security list:** A subnet-level virtual firewall.
- **Network security group (NSG):** A VNIC-level virtual firewall.
- **VNIC:** The virtual network interface card attached to an instance.
- **Security zone:** A compartment-level policy that enforces security best practices, including private-only subnets.
- **IAM policy:** A rule controlling who can manage network resources.

---

# 12. Network Security Groups

An NSG is a **virtual firewall** in which you define **ingress and egress security rules**, and it is **associated with the VNIC** of a compute instance—though NSGs also support other resources such as load balancers, mount targets, and API gateways. 

**Ingress rules** control traffic flowing **into** the instance and require a **source type** (CIDR block, service, or NSG), the corresponding source value, an **IP protocol** (such as RDP, SSH, or ICMP), and optional source and destination port ranges—the destination port range being automatically populated based on the chosen protocol. 

**Egress rules** mirror this structure with a **destination type** (again CIDR, service, or NSG) and the corresponding destination, plus the optional port ranges. 

After configuring rules, you associate the NSG with the desired VNICs. 

Rules can be **stateful**—where responses are automatically tracked and allowed via connection tracking, so a response to an allowed port-80 request needs no separate rule—or **stateless**, where you must explicitly define egress rules for responses to be allowed. 

A key use case is organizing security by tier: give all instances in a tier the same NSG, and use **NSG-as-source** in rules to permit tier-to-tier communication—for example, setting NSG 1 (web tier) as the source in NSG 2 (app tier) so the app tier accepts traffic from the web tier.

---

## 1. What Is a Network Security Group?

A **network security group (NSG)** is a kind of **virtual firewall**. "Virtual firewall" means we can define **ingress as well as egress security rules**.

When working with NSGs, you define **two things**:

1. **Security rules** — the ingress and egress rules themselves
2. **VNICs** — because the NSG is **associated with the VNIC of the compute instance**

### Resources That Support NSGs

It's not just compute instances that support NSGs. Other resources include:

- **Load balancers**
- **Mount targets**
- **API Gateway**

(These are just a few examples beyond compute instances.)

But those are the two things you define in order for an NSG to work: the **rules** and the **VNIC associations**.

---

## 2. Ingress Rules

Assume we have an instance with a virtual NIC (VNIC). This is where we associate the network security group.

An **ingress rule** means **ingress to the instance**—the direction of the arrow points **toward** the instance.

### What You Define in an Ingress Rule

Since traffic is coming from outside, you must decide **which traffic is allowed inside the instance**. To do this, you define:

- **Source type** — where the traffic is coming from. There are **three types of source** supported in an NSG ingress rule:
  1. **CIDR block**
  2. **Service** (for example, the object storage service)
  3. **NSG**
- Depending on the source type, you provide the **source CIDR**, **source service**, or **source NSG**
- **IP protocol** — different protocols are supported, for example **RDP**, **SSH**, **ICMP**
- **Source port range** — *optional*
- **Destination port range** — *optional*; it gets **automatically populated** depending on the IP protocol you select

---

## 3. Egress Rules

For an **egress rule**, the direction of the arrow points **out from the instance**.

The structure mirrors ingress rules:

- **Destination type** — again, it can be **CIDR**, **service**, or **NSG**
- The **destination**, depending on which destination type you select
- **Source port range** and **destination port range** — again *optional*

That's how you define ingress and egress rules for a network security group.

---

## 4. Associating the NSG

After you configure these rules, you decide **which instances or VNICs you want to apply (associate) the NSG to**.

---

## 5. Stateful vs. Stateless Rules

While creating ingress or egress rules, you have an option to specify the **rule type**: **stateful** or **stateless**.

### Stateful Rules
**Responses are automatically tracked and allowed**—fundamentally, you are using **connection tracking**.

**Example:** Consider an instance and the internet. You define an **ingress rule for destination port 80**, with source `0.0.0.0/0`. The **response traffic is automatically allowed** if the rule is stateful—responses are automatically tracked and allowed.

### Stateless Rules
You **need to define egress rules** if you want the response to be allowed.

**That is the fundamental difference between stateful and stateless rules.**

---

## 6. Key Use Case: Security by Tier

One of the use cases of network security groups:

In your VCN, you have different types of resources—resources with **different security postures**. For example:

- A **web tier** (say, three instances)
- An **app tier** (say, two instances)

When configuring NSGs, you typically have:

- **The same NSG for all three web-tier instances** (for example, NSG 1)
- **Another NSG for the app tier** (for example, NSG 2)

### NSG as a Source Type Enables Tier-to-Tier Communication

Recall that when configuring ingress or egress rules, you can have **NSG as the source type**. So if you want communication between the web tier and the app tier—say the **app tier should receive traffic from the web tier**—then in the source for **NSG 2** (the app tier's NSG), you can specify **NSG 1** (the web tier's NSG). That is a critical point.

---

# Network Security Groups - part 2

An NSG is a virtual firewall where you define ingress and egress rules, and you can create one NSG and associate it with all resources sharing the same security posture—provided they are all in the **same VCN**. 

An NSG consists of two things: a set of **VNICs** it is associated with, and a set of **security rules** (ingress and egress). Besides compute instances, load balancers, mount targets, and API gateways also support NSGs. 

In the architecture example, two subnets held three instances: NSG A (stateful ingress allowing TCP port 80 from `0.0.0.0/0`, plus port 22 for SSH) was associated with the two Subnet A instances, while NSG B was associated with the Subnet B instance. Importantly, **no default NSG is created** when you create a VCN—unlike the default security list and default route table—so you must create NSGs yourself. 

Valid source/destination types are **CIDR, service, and NSG** (source type for ingress, destination type for egress), and both NSGs must be in the same VCN, enabling tier-to-tier traffic control (e.g., web tier NSG to app tier NSG). 

Finally, **stateful rules** automatically allow response traffic via connection tracking with no explicit egress rule needed, while **stateless rules** require an explicit egress rule for responses—stateless is recommended for high-volume internet-facing websites, typically for HTTP and HTTPS traffic.

---

## 1. NSG Recap: A Virtual Firewall

Primarily, a **network security group is a virtual firewall** where you can define **ingress and egress rules**.

As explained during the whiteboarding, for resources having the **same security posture**—for example, all the virtual machine instances in a **web tier or app tier**—you can create **one network security group and associate it with all the resources that have the same security posture**.

**The condition for this:** all the resources **must be in the same Virtual Cloud Network**.

### What an NSG Consists Of

A network security group basically consists of **two items**:

1. **The set of VNICs** to which it can be associated
2. **A set of security rules**, which includes both **ingress and egress rules**

### Other Supported Resources

Apart from compute instances, other resources also support network security groups—for example:

- **Load balancers**
- **Mount targets**
- **API Gateways**
- et cetera

---

## 2. Architecture Example

In the architecture, there is a VCN with **two different subnets**:

- **Subnet A** — contains **two virtual machine instances**
- **Subnet B** — contains **one instance**

We have a total of **two network security groups**, whose rules appear in the table:

### NSG A
- **Stateful** rule
- Direction: **Ingress**
- Source: `0.0.0.0/0` (the internet)
- Protocol: **TCP**
- Destination port: **80**

### NSG Associations
- **NSG A** is associated with the **two instances in Subnet A**
- **NSG B** is associated with the **instance in Subnet B**

### A Note on SSH

The two instances associated with NSG A allow **port 22**, so anyone on the internet will be able to **perform SSH** to those instances.

---

## 3. NSG Is Not Created by Default

When you create a VCN, a **default security list** is created—just like a default route table. **But when you create a VCN, a default NSG is not created.**

So if you would like to use an NSG, **you have to go ahead and create an NSG and define the security rules inside it**.

---

## 4. Source and Destination Types

As mentioned during the whiteboarding, valid types include **CIDR**, **service**, and **NSG**:

- In an **ingress rule**, this is the **source type**
- In an **egress rule**, this is the **destination type**

**Criteria:** both NSGs **must be in the same VCN**. This lets you **control traffic between two different NSGs**—for example, define one NSG for the **web tier** and another NSG for the **app tier**, then control the traffic between those two NSGs.

---

## 5. Stateful vs. Stateless Rules

### Stateful Rule Example

Consider **Instance A** and **Host B**. We create an **ingress rule that allows port 80 from the internet**.

If this rule is **stateful**:

- The **response traffic is automatically allowed**—you don't need to explicitly create an egress rule
- This also implies that you are using **connection tracking**

### Stateless Rule Example

Same example, but the rule is **stateless**:

- We must **explicitly define an egress rule** for the response to be allowed—for example: destination `0.0.0.0/0`, TCP, **source port 80**, destination port **all**
- Here, you would **not** use connection tracking

### When to Use a Stateless Rule

**Use case:** It is recommended if you have a **high-volume internet-facing website**—the typical scenario being **HTTP and HTTPS traffic**.

---

# 13. Security Lists

Like an NSG, a Security List is a common set of firewall rules—a collection of ingress and egress rules—but the key difference is that a **Security List is associated with a subnet**, whereas an NSG is associated with a VNIC. 

This makes Security Lists the best choice when you want the **same rules applied to all instances in a subnet**, since the list is applied to every instance inside it (though ultimately enforced at the **VNIC level**). 

In the architecture example, one Security List with an egress rule and an ingress rule (both stateful) was associated with all three subnets (A, B, and C). 

You can use Security Lists alone, NSGs alone, or both together—and when multiple Security Lists and NSGs apply to the same VNIC, the result is the **union** of all rules, with the guiding principle that **a packet is allowed if there is an Allow rule in either the Security List or the NSG** (any construct). 

Finally, a key difference from NSGs is the source type: Security Lists support **CIDR and service**, but **not Security List as a source type**, whereas NSG ingress rules can use **CIDR, service, or the NSG itself**.

---

## 1. What Is a Security List?

Just like a Network Security Group, a **Security List** is also a **common set of firewall rules**—that is, a **collection of both ingress and egress security rules**.

### How Is It Different from an NSG?

- A **Network Security Group is associated with a virtual NIC (VNIC)**
- A **Security List is associated with a subnet**

So, if you'd like to apply the same set of rules to **all the instances in a subnet**, the best way is to configure a Security List and associate it with the subnet.

**It is applied to all the instances inside the subnet.** It consists of both egress and ingress rules that control **which traffic is allowed to come in and which traffic is allowed to go out of the subnet in question**.

> **Keep in mind:** the Security List is *associated with a subnet*, but ultimately, **it is enforced at the VNIC level**.

---

## 2. Architecture Example

In the diagram, inside the VCN there are **three subnets**—Subnet A, Subnet B, and Subnet C. We created **one Security List** and **associated the same Security List with all three subnets**.

In the Security List, **two rules** have been added:

- One **egress** rule
- One **ingress** rule

**Both are stateful rules.**

---

## 3. Combining Security Lists and NSGs

When configuring security for the VCN, you can:

- Use **Security Lists alone**
- Use **Network Security Groups alone**
- Use **both Security Lists and Network Security Groups**

### Use Case for Security Lists

If you'd like to enforce a certain set of ingress and egress rules for **all the instances or VNICs in a VCN**, the best approach is to define those rules in a **Security List** and simply **associate the Security List with all the subnets in the VCN**. That way, you enforce the security rules on all the instances.

---

## 4. What Happens with Multiple Security Lists and NSGs?

In the example, a subnet inside a VCN is associated with **two Security Lists** (Security List 1 and Security List 2), and the virtual NIC is also associated with **NSG-A and NSG-B**.

**What happens if you apply multiple Security Lists or multiple NSGs to the same VNIC? Ultimately, the result is the union.**

When both Security Lists and NSGs are applied, it is the **union of all the security rules** defined in the Security Lists associated with the subnet, **plus** all the ingress and egress rules configured in the NSGs associated with the VNIC.

### The Guiding Principle

**A packet or traffic is allowed only if there is an Allow rule in either the Security List or the Network Security Group.** If there is an Allow rule in **any** of the constructs, then the traffic or packet in question is allowed.

---

## 5. Key Difference: Source Types

One important point—also a difference between NSGs and Security Lists:

- **Network Security Group:** when defining an ingress rule, the source type can be **CIDR**, **service**, or **the NSG itself**.
- **Security List:** the possible source types are **CIDR** and **service**—but **you don't have a Security List as a source type**.

**This is one of the key differences between a Network Security Group and a Security List.**

---
