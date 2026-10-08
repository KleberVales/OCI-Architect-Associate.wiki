# 1. File Storage
# 2. File Storage Concepts
# 3. NFS Export Options
# 4. File System Paths

---

.\
.\
.\
.\
.

---

# 1. File Storage

OCI File Storage is a fully managed, elastic, NFS v3.0-compatible shared file system. It replicates data within an availability domain for durability, scales automatically up to 8 exabytes, and requires no upfront provisioning. It can be accessed from bare metal, virtual machine, and container instances inside a VCN, or externally through VCN peering, FastConnect, or IPsec VPN. Common use cases include enterprise application migration, analytics, scale-out apps, test/dev workloads, containers, and high-performance computing. Security features include snapshots, AES-256 encryption at rest, Oracle-managed or customer-managed keys via OCI Vault, and TLS in-transit encryption.
## Lesson Content

### 1. Introduction

OCI provides several storage services. This lesson focuses on **File Storage**.

### 2. What Is OCI File Storage?

OCI File Storage is a **fully managed, elastic file system** designed for shared file storage.

Key features:
- Supports **Network File System version 3.0 (NFS v3.0)**.
- Data is replicated for durability **within each availability domain**.
- Scales automatically to accommodate growth **up to 8 exabytes**.
- Provisioning is fully managed and automatic.
- Scales from a **single byte to exabytes** without upfront provisioning.
- Well-suited for applications that require a **shared file system**.
- Provides a **durable, scalable, secure, enterprise-grade** network file system.
- Supports the **Network Lock Manager (NLM)** protocol for file locking.

### 3. Connectivity

You can connect to OCI File Storage from:
- Bare metal instances
- Virtual machine instances
- Container instances
- Resources inside your **Virtual Cloud Network (VCN)**

You can also access the file system from outside the VCN using:
- **VCN peering**
- **OCI FastConnect**
- **IPsec VPN connection**

### 4. Use Cases

OCI File Storage supports many workloads:

- **Lift and shift of enterprise applications**  
  Migrate existing Oracle applications that need NFS storage, such as Oracle E-Business Suite.

- **Structured and unstructured data growth**  
  Provides access to an unlimited pool of file systems to manage growing data.

- **Analytic workloads**  
  Use shared file systems to store persistent data.

- **Scale-out applications**

- **Test and development workloads**

- **Stateful persistent storage for containers**  
  Easily scale as your container-based environment grows.

- **High-performance shared storage**  
  Large compute clusters of thousands of instances can use file storage for high-performance shared storage.

### 5. Data Protection and Security

OCI File Storage includes several protection features:

- **Snapshots** for data protection of your file system.
- **Encryption at rest by default** for all stored data and snapshot data using **AES-256**.
- By default, file systems use **Oracle-managed encryption keys**.
- Customers can optionally use **customer-managed keys** through **OCI Vault**.
- **In-transit encryption** can be configured using **TLS** to secure data between instances and mounted file systems.

# 2. File Storage Concepts

OCI File Storage uses three main constructs: the **file system**, the **Mount Target**, and **exports**. The file system stores files. The Mount Target is the highly available NFS endpoint in a subnet that clients connect to. Exports control client access, and each Mount Target maintains an export set containing one or more exports. Export paths uniquely identify file systems within a Mount Target, and export options define client access levels. To mount a file system, you open ports, launch and SSH into an instance, install the NFS client, create a mount point, check Mount Targets in the OCI Console, and run the mount command.

---

## Key Terms

| Term | Definition |
|---|---|
| **File System** | The storage where files exist. |
| **Mount Target** | An NFS endpoint that lives in a subnet and is highly available. It provides the IP address or DNS name used in the mount command. |
| **Export** | The NFS control layer that controls how NFS clients access file systems when they connect to a Mount Target. |
| **Export Set** | A collection of one or more exports maintained by a Mount Target. |
| **Export Path** | A path specified when an export is created. It uniquely identifies the file system within the Mount Target. |
| **Export Options** | Parameters within an export that specify the level of access granted to NFS clients. Up to 100 options are allowed per export. |

---

## Core Concepts

### 1. File System
The file system is the actual storage location where files exist. It is exported or made available through Mount Targets.

### 2. Mount Target
A Mount Target is an NFS endpoint that:
- Lives in a subnet.
- Is highly available.
- Provides the IP address or DNS name used in the mount command.
- Allows NFS clients to connect to a file system.

File systems are exported through Mount Targets. You can reuse the same Mount Target for multiple file systems by specifying an export in the Mount Target for each file system.

### 3. Export and Export Set
Exports control how NFS clients access file systems when they connect to a Mount Target.

- Each Mount Target maintains an **export set**.
- An export set contains one or many exports.
- A file system must have at least one export in one Mount Target for instances to mount it.
- You can create as many exports in a Mount Target for different file systems as you wish.
- Each file system associated with the Mount Target has at least one export in the export set.

### 4. Export Path
The export path is specified when an export is created. It:
- Uniquely identifies the file system within the Mount Target.
- Lets you associate many file systems to a single Mount Target.

### 5. Export Options
Export options are a set of parameters within the export. They specify the level of access granted to NFS clients when they connect to a Mount Target. You can have up to **100 options per export**.

# 3. NFS Export Options

# 4. File System Paths


