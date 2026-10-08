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
# 3. NFS Export Options
# 4. File System Paths


