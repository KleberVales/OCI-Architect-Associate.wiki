# 1. IP Management 
# 2. Reserved Public IP
# 3. BYOIP
# 4. Public IP Pools


---

.\
.\
.\
.\
.

---

# 1. IP Management 


**IP Management** in OCI covers the allocation, assignment, and use of **private IP addresses** and **public IP addresses** for cloud resources. It explains how private IPs enable internal, peered, and on-premises communication, how IPs are assigned to VNICs, and the difference between **ephemeral** and **reserved** public IPs.

---

## Learning Objectives
By the end of this lesson, you will be able to:
- Distinguish between private and public IP addresses.
- Identify the use cases for private IP addresses.
- Describe how private IP addresses are assigned to primary and secondary VNICs.
- Explain the maximum number of private IPv4 addresses per VNIC.
- Differentiate between ephemeral and reserved public IP addresses.
- Understand where each type of public IP can be assigned.

---

## 1. Private IP Addresses

### What Is a Private IP?
A private IP address is used for internal communication. It is assigned to a VNIC on an instance.

### Use Cases for Private IP Addresses
1. **Communication within the same VCN**
   - Instances can communicate with other instances in the same VCN.
   - The instances may be in different subnets, as long as they are in the same VCN.

2. **Peering**
   - When two VCNs are peered, instances communicate using private IP addresses.
   - Peered VCNs can be in the **same region** or **different regions**.

3. **On-Premises Communication**
   - Instances can communicate with hosts in an on-premises network.
   - This is typically enabled through:
     - **Site-to-Site VPN**
     - **FastConnect**
   - Communication uses private IP addresses.

---

## 2. Private IP Assignment to VNICs

An instance can have:
- A **primary VNIC**
- One or more **secondary VNICs**

### Primary VNIC
- Has **one primary private IP address**.
- Can have up to **32 secondary private IP addresses**.

### Secondary VNIC
- Also has **one primary private IP address**.
- Can have up to **32 secondary private IP addresses**.

### Maximum Private IPv4 Addresses per VNIC
- **1 primary private IP**
- **32 secondary private IPs**
- **Total: 33 private IPv4 addresses per VNIC**

> **Note:** Any of these private IP addresses can have a public IP address assigned to it, at your discretion.

---

## 3. Public IP Addresses

### What Is a Public IP?
A public IP address is reachable from the internet. Some OCI resources, such as a **NAT Gateway**, are designed to be directly reachable from the internet and therefore come with a public IP address.

### Types of Public IP Addresses in OCI
There are two types:
1. **Ephemeral Public IP**
2. **Reserved Public IP**

---

## 4. Ephemeral vs. Reserved Public IPs

| Feature | Ephemeral Public IP | Reserved Public IP |
|---|---|---|
| **Persistence** | Temporary, not permanent | Persistent |
| **Lifetime** | Exists for the lifetime of the instance | Exists beyond the lifetime of the instance |
| **On Instance Termination** | The public IP goes away | The public IP remains and can be reassigned |
| **Assignment** | Can only be assigned to a VNIC’s **primary private IP** | Can be assigned to either a **primary** or **secondary private IP** |

### Ephemeral Public IP
- Temporary public IP.
- Deleted when the instance is terminated.
- Exists only for the lifetime of the instance.

### Reserved Public IP
- Persistent public IP.
- Survives instance termination.
- Can be reassigned to another instance whenever needed.

---

## 5. Summary
- **Private IP addresses** are used for:
  - Communication within the same VCN.
  - Peered VCN communication.
  - On-premises communication via VPN or FastConnect.
- A VNIC can have:
  - **1 primary private IP**
  - **32 secondary private IPs**
  - **Total: 33 private IPv4 addresses**
- **Public IP addresses** are reachable from the internet.
- OCI offers two types of public IPs:
  - **Ephemeral** — temporary, tied to instance lifetime.
  - **Reserved** — persistent, can be reassigned.
- Ephemeral public IPs can only be assigned to a **primary private IP**.
- Reserved public IPs can be assigned to a **primary or secondary private IP**.

---

# IP Manage - part 2


**IP Management Overview** covers how private and public IP addresses are assigned and managed for OCI resources. Every instance has at least one **primary private IP address**, and each VNIC can have **one primary private IP plus up to 32 secondary private IPs**. Public IP addresses are reachable from the internet and are always assigned to a private IP object on a resource. Public IPs can be either **ephemeral** or **reserved**, and their reachability depends on proper routing, an Internet Gateway, and correctly configured security rules.

---

## Learning Objectives
By the end of this lesson, you will be able to:
- Describe how private IP addresses are assigned to instances and VNICs.
- Explain the relationship between private IPs and public IPs.
- Identify the conditions required for a public IP to be reachable over the internet.
- Differentiate between ephemeral and reserved public IPs.
- Understand how many private and public IP addresses a resource can have.
- Recognize that public IP usage is not charged.

---

## 1. Private IP Addresses

### Assignment
- Every instance has **at least one primary private IP address**.
- This primary private IP can optionally have a **public IP address** assigned to it.
- In a **public subnet**, an instance will typically have both a **private IP** and a **public IP**.

### VNIC and Private IP Limits
Each VNIC supports:
- **1 primary private IP address**
- Up to **32 secondary private IP addresses**

If an instance has:
- **Only a primary VNIC** → 1 primary private IP + up to 32 secondary private IPs.
- **A primary VNIC and a secondary VNIC** → each VNIC gets its own primary private IP and up to 32 secondary private IPs.

This means a single instance can have many private IP addresses across multiple VNICs.

---

## 2. Public IP Addresses

### What Is a Public IP?
A public IP address is an IP address that is **reachable from the internet**.

- It is always assigned to a **private IP object** on the resource.
- A resource can have **multiple public IP addresses** because:
  - It can have multiple VNICs.
  - Each VNIC can have one primary and up to 32 secondary private IPs.
  - Each of those private IPs can have a public IP assigned.

### Conditions for Internet Reachability
For a public IP to be reachable over the internet, the following conditions must be met:

1. **An Internet Gateway must be created in the VCN.**
2. **The public subnet must have a correctly configured route table** — specifically, a route to the internet through the Internet Gateway.
3. **Security Lists must be correctly configured** to allow the desired traffic.

> Routing and security rules must both be in place for public IP communication to work.

---

## 3. Types of Public IP Addresses

There are two types of public IP addresses in OCI:

| Type | Description | Lifetime | Reassignment |
|---|---|---|---|
| **Ephemeral** | Temporary public IP | Exists only for the lifetime of the instance | Goes away when the instance is terminated |
| **Reserved** | Persistent public IP | Exists beyond the lifetime of the instance | Can be reassigned to another resource |

### Ephemeral Public IP
- Temporary in nature.
- Deleted when the instance is terminated.
- Cannot be moved to another instance.

### Reserved Public IP
- Persistent and independent of any instance’s lifetime.
- Survives instance termination.
- Can be reassigned to another resource whenever needed.

---

## 4. Public IP Billing
- There is **no charge** for using public IP addresses.
- Even a **reserved public IP** that is **unassociated** with any resource is **not charged**.

---

## 5. Summary
- Every instance has at least one **primary private IP**.
- Each VNIC supports **1 primary private IP** and up to **32 secondary private IPs**.
- A secondary VNIC also gets its own primary private IP and up to 32 secondary private IPs.
- Public IPs are assigned to private IP objects and are reachable from the internet if:
  - An Internet Gateway exists.
  - The route table points to the Internet Gateway.
  - Security Lists allow the traffic.
- Public IPs can be **ephemeral** or **reserved**.
- Public IP usage is **free**, including unassociated reserved IPs.

---

# 2. Reserved Public IP


A **Reserved Public IP Address** is a **persistent** public IP address that exists beyond the lifetime of an instance. Unlike ephemeral public IPs, reserved public IPs are not automatically deleted when an instance is terminated. They can be unassigned and reassigned to other resources, providing flexibility and reducing security risks.

---

## Learning Objectives
By the end of this lesson, you will be able to:
- Define a reserved public IP address and its key characteristics.
- Explain the creation and assignment process for reserved public IPs.
- Identify the limits associated with reserved public IP addresses.
- Describe the regional scope of reserved public IPs.
- Understand how reserved public IPs behave when moved between VNICs.
- Recognize that reserved public IPs are never automatically deleted.

---

## 1. What Is a Reserved Public IP Address?
A **reserved public IP address** is a **persistent** public IP address.

### Key Characteristics
- **Persistent:** Exists beyond the lifetime of an instance.
- **Not automatically deleted:** Remains until you explicitly delete it.
- **Reassignable:** Can be unassigned and reassigned to other resources.
- **Regional scope:** Can be assigned to a private IP in any Availability Domain within the region.

---

## 2. Creation and Assignment

### Creation
- Reserved public IP addresses are created **one at a time**.
- When creating one, you provide:
  - A **name**
  - A **compartment**
  - The **IP address source** (e.g., Oracle)

### Assignment
- After creation, the reserved public IP can be **assigned** to a private IP.
- If **unassigned**, the IP returns to the **tenancy's pool of reserved public IPs**.
- It is **never automatically deleted** — it exists until you delete it.

### Limit
- You can have up to **50 reserved public IP addresses per region**.

---

## 3. Regional Scope
The scope of a reserved public IP address is **regional**.

- It can be assigned to a private IP in **any Availability Domain** within the region.
- This provides flexibility in how and where the IP is used.

---

## 4. Moving Reserved Public IPs Between VNICs
Consider an instance with multiple VNICs:
- **VNIC 1** has a primary private IP and up to 32 secondary private IPs.
- **VNIC 2** also has a primary private IP and up to 32 secondary private IPs.

### Moving a Private IP
If you move a **secondary private IP** from VNIC 1 to VNIC 2:
- The **reserved public IP** associated with that private IP **moves along with it**.

> **Important:** The reserved public IP follows the private IP when it is moved between VNICs.

---

## 5. No Automatic Deletion
- There is **no concept of automatic deletion** for reserved public IPs.
- The IP address exists until you **explicitly delete** it.
- This ensures you retain control over the IP address for as long as needed.

---

## 6. Benefits of Reserved Public IPs
- **Persistence:** Survives instance termination.
- **Flexibility:** Can be unassigned and reassigned to any resource.
- **Reduced security risk:** Allows you to maintain consistent public IPs while changing underlying resources.
- **Regional availability:** Can be used across Availability Domains within a region.

---

## 7. Summary
- **Reserved public IP** is a persistent public IP that exists beyond instance lifetime.
- Created **one at a time**; limit of **50 per region**.
- **Regional scope:** Can be assigned to any Availability Domain in the region.
- **Not automatically deleted:** Exists until you delete it.
- **Reassignable:** Can be moved between resources and VNICs.
- When a private IP moves between VNICs, the **reserved public IP moves with it**.
- Provides flexibility and reduces security risk.

---

# 3. BYOIP

# 4. Public IP Pools
