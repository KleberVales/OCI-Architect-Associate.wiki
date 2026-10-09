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


Private IP addresses serve several important purposes in OCI. They are used for communication within the same VCN, allowing instances in different subnets to communicate with each other. They also enable communication between peered VCNs, whether in the same region or different regions. Additionally, private IP addresses facilitate on-premises communication through Site-to-Site VPN or FastConnect connections.

A VNIC can have one primary private IP address and up to 32 secondary private IPs, giving a total of 33 private IPv4 addresses per VNIC.

Public IP addresses, on the other hand, are reachable from the internet. OCI offers two types of public IPs. Ephemeral public IPs are temporary and tied to the instance's lifetime, meaning they are released when the instance is terminated. Reserved public IPs are persistent and can be reassigned to other resources even after the original instance is terminated. It is important to note that ephemeral public IPs can only be assigned to a primary private IP, while reserved public IPs can be assigned to either a primary or secondary private IP.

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

# IP Manage - part 2


Every instance in OCI has at least one primary private IP address. Each VNIC supports one primary private IP and up to 32 secondary private IPs, and if a secondary VNIC is added, it also receives its own primary private IP plus up to 32 secondary private IPs. Public IP addresses are assigned to private IP objects, and they become reachable from the internet only when an Internet Gateway exists in the VCN, the subnet’s route table points to that Internet Gateway, and the relevant Security Lists allow the traffic. Public IPs can be either ephemeral or reserved. Importantly, public IP usage is free, even for reserved public IPs that are not currently associated with any resource.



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

# 2. Reserved Public IP

A **Reserved Public IP Address** is a persistent public IP that exists beyond the lifetime of an instance. Unlike ephemeral public IPs, which are temporary and tied to the instance's lifecycle, reserved public IPs remain available even after the instance is terminated. This persistence provides greater control and flexibility in managing public IP addresses within Oracle Cloud Infrastructure.

Reserved public IPs are created one at a time, and there is a limit of **50 reserved public IP addresses per region**. The scope of a reserved public IP is regional, meaning it can be assigned to a private IP in any Availability Domain within the region. This regional availability ensures that the IP can be used flexibly across different resources and locations within the same region.

One of the key characteristics of a reserved public IP is that it is **never automatically deleted**. It exists until you explicitly delete it, giving you full control over its lifecycle. Additionally, reserved public IPs are reassignable — they can be unassigned from one resource and reassigned to another whenever needed. When a private IP moves between VNICs, the associated reserved public IP moves along with it, ensuring continuity and consistency.

Overall, reserved public IPs provide flexibility by allowing you to maintain consistent public IP addresses while changing underlying resources. This reduces security risks and simplifies IP management, making reserved public IPs an essential tool for managing public connectivity in OCI.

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

# 3. BYOIP

# 4. Public IP Pools
