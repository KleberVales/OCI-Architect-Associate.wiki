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



**Bring Your Own IP (BYOIP)** allows customers to migrate their own public IPv4 CIDR blocks or IPv6 prefixes from their on-premises environment to Oracle Cloud Infrastructure. This is particularly valuable when applications have hard-coded IP addresses or architectural dependencies on specific IPs, enabling smooth migration and solution continuity. The process involves requesting an import, receiving a verification token from Oracle, adding that token to your Regional Internet Registry (RIR) records, creating a Route Origin Authorization (ROA) with Oracle's BGP ASN, and waiting for Oracle to validate ownership. Once validated, the IP addresses are provisioned to your compartment, where you can manage them through IP pools and advertise them to the internet.

---

## Lesson Definition

**Bring Your Own IP (BYOIP)** is an OCI service that enables customers to import their own public IPv4 CIDR blocks or IPv6 prefixes into Oracle Cloud Infrastructure. Oracle validates ownership of these addresses through a supported Regional Internet Registry (RIR) before provisioning them to the customer's compartment. This service provides solution continuity for migrations, supports IP reputation, and allows customers to maintain control over their public IP address space.

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define Bring Your Own IP (BYOIP) and its purpose.
- Explain why organizations use BYOIP for cloud migration.
- Describe the BYOIP import process step by step.
- Identify the role of Regional Internet Registry (RIR) and Route Origin Authorization (ROA).
- Understand the limits for IPv4 CIDR blocks and IPv6 prefixes.
- Recognize the benefits of using BYOIP.

---

## 1. What Is Bring Your Own IP (BYOIP)?

When you use a public IP address in OCI, it is typically owned by Oracle. However, some organizations have their own public IP addresses that they want to use in the cloud.

**BYOIP** allows you to:
- Bring your own IPv4 CIDR block or IPv6 prefix to OCI.
- Use those IP addresses with your OCI resources.
- Maintain IP address continuity during migration.

### Why Use BYOIP?
- **Hard-coded IP addresses:** Applications may have IP addresses hard-coded in devices or configurations.
- **Smooth migration:** Enables seamless migration to OCI without changing IP addresses.
- **Solution continuity:** Ensures that existing architectures and dependencies remain intact.

---

## 2. Prerequisites and Limits

### Ownership Validation
- You must be the **owner** of the IPv4 CIDR block or IPv6 prefix.
- Ownership must be registered with a **supported Regional Internet Registry (RIR)** .
- Oracle validates your ownership before importing the addresses.

### Limits

| Address Type | Minimum | Maximum |
|---|---|---|
| **IPv4 CIDR Block** | /24 | /8 |
| **IPv6 Prefix** | /48 or larger | — |

---

## 3. BYOIP Process Overview

The BYOIP import process involves several steps:

### Step 1: Request to Import
- You request to import a public IPv4 CIDR block or IPv6 prefix that you own into OCI.

### Step 2: Receive Verification Token
- Oracle issues a **verification token**.
- You must add this token to the information about your IP addresses kept by your **Regional Internet Registry (RIR)** .
- This step can take up to **one day**.

### Step 3: Create Route Origin Authorization (ROA)
- Create a **ROA** with your RIR.
- Provide Oracle's **BGP ASN** for the commercial cloud.
- The ROA allows Oracle to advertise the BYOIP CIDR block.

### Step 4: Request Oracle to Finish Import
- Request that Oracle complete the import process.
- This workflow can take up to **10 business days**.
- Oracle communicates with the RIR to verify ownership.

### Step 5: Provisioning
- Oracle provisions the BYOIP addresses to your **compartment** within your tenancy.
- The IPv4 CIDR block or IPv6 prefix is now yours to manage.

### Step 6: Advertise to Internet
- You can advertise the CIDR block or prefix to the internet.

---

## 4. Key Concepts

### Regional Internet Registry (RIR)
- An organization that manages the allocation and registration of IP addresses.
- Your IP addresses must be registered with a supported RIR.
- Oracle validates ownership through the RIR.

### Route Origin Authorization (ROA)
- A cryptographic signed statement that authorizes an ASN to advertise a specific IP prefix.
- You provide Oracle's BGP ASN to the RIR as part of the ROA.
- The ROA allows Oracle to advertise your BYOIP CIDR block.

---

## 5. Managing BYOIP Addresses

After the import process is complete:
- The BYOIP addresses are provisioned to your **compartment**.
- You can manage IPv4 addresses through **IP pools**.
- IP pools allow you to:
  - Summarize groups of IPv4 addresses.
  - Create resources for deployment, such as load balancers.

> **Note:** IP pools are specifically for IPv4 addresses.

---

## 6. Benefits of BYOIP

| Benefit | Description |
|---|---|
| **Smooth Migration** | Enables migration to OCI without changing hard-coded IP addresses. |
| **Solution Continuity** | Maintains architectural dependencies on specific IP addresses. |
| **IP Reputation** | Some internet services rely on contiguous IP address space. |
| **IP Pool Management** | Allows summarization of IPv4 addresses into pools for resource deployment. |
| **Load Balancer Support** | BYOIP addresses can be used with load balancers and other resources. |

---


# 4. Public IP Pools

## Paragraph Summary

**Public IP Pools** are sets of IPv4 CIDR blocks allocated to a tenancy, created from Bring Your Own IP (BYOIP) address space. These pools are exclusively available for your tenancy and provide a centralized way to manage your public IP addresses. Once you import your addresses and create a public IP pool, you have two options: create reserved public IPs from the pool and attach them to resources like NAT gateways, load balancers, or compute instances, or enable direct launch from the pool where resources are launched with an IP directly allocated from the pool. Public IP pools currently support IPv4 CIDR blocks, with a minimum size of /28 and a maximum size of /24.

---

## Lesson Definition

A **Public IP Pool** is a collection of IPv4 CIDR blocks allocated to a tenancy, derived from Bring Your Own IP (BYOIP) address space. It is exclusively available for use within that tenancy and allows you to create reserved public IPs or directly allocate public IPs to resources during launch.

---

## 1. What Is a Public IP Pool?

A **Public IP Pool** is a set of IPv4 CIDR blocks allocated to a tenancy.

### Key Characteristics
- Created from your **Bring Your Own IP (BYOIP)** CIDR block.
- Can be the **entire BYOIP CIDR block** or **part of it**.
- **Exclusively available** for your tenancy — no other tenancy can use it.
- Currently supports **IPv4 CIDR blocks only**.
- IPv6 addresses do **not** use the IP pools functionality.

### Prerequisites
Before creating a Public IP Pool:
1. You must **import your addresses** using the BYOIP process.
2. After import, you can create a Public IP Pool from your BYOIP CIDR block.

---

## 2. Using Public IP Pools

Once you have a Public IP Pool, you have two options for using the IP addresses:

### Option 1: Create Reserved Public IPs
- Create a **reserved public IP** from the pool.
- Attach the reserved IP to resources such as:
  - **NAT Gateway**
  - **Load Balancer**
  - **Compute Instances**
- This provides flexibility to reassign the IP as needed.

### Option 2: Direct Launch from Pool
- **Launch resources directly** with an IP allocated from the pool.
- No need to create a reserved IP first.
- The IP is **directly allocated** from the Public IP Pool during resource creation.

### Comparison

| Method | Description | Use Case |
|---|---|---|
| **Create Reserved IP** | Reserve an IP from the pool, then attach to a resource | When you need flexibility to reassign IPs |
| **Direct Launch from Pool** | Launch a resource with an IP directly from the pool | When you want immediate allocation without reservation |

---

## 3. Limits and Quotas

When creating a Public IP Pool:

| Parameter | Value |
|---|---|
| **Number of CIDR Ranges** | Zero or more |
| **Minimum Size Range** | /28 |
| **Maximum Size Range** | /24 |

> **Note:** The pool can have zero CIDR ranges initially, and you can add ranges later.

---

## 4. Benefits of Public IP Pools

| Benefit | Description |
|---|---|
| **Exclusive Access** | Available only for your tenancy. |
| **Centralized Management** | Manage all your BYOIP addresses in one place. |
| **Flexibility** | Choose between reserving IPs or direct allocation. |
| **Resource Integration** | Works with NAT gateways, load balancers, and compute instances. |
| **IP Reputation** | Maintain consistent IP addresses for your resources. |

---

## 5. Workflow Summary

1. **Import your IP addresses** using the BYOIP process.
2. **Create a Public IP Pool** from your BYOIP CIDR block.
   - Use the entire CIDR block or part of it.
3. **Choose how to use the pool:**
   - **Option A:** Create a reserved public IP and attach it to a resource.
   - **Option B:** Launch a resource directly from the pool.
4. **Manage your IPs** through the Public IP Pool.

