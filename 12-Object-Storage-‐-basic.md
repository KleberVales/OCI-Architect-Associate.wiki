# 1. Module Overview
# 2. Overview of Object Storage
# 3. Object Storage Resources
# 4. Object Storage Characteristics
# 5. Multipart Uploads
# 6. Managing Buckets and Objects
# 7. Object Storage Tiers
# 8. Auto-Tiering
# 9. Object Lifecycle Management

---

.\
.\
.\
.\
.

---

# 1. Module Overview

# 2. Overview of Object Storage

## Executive Summary

This lesson introduces **Oracle Cloud Infrastructure (OCI) Object Storage** and **Archive Storage**, highlighting their core characteristics, scale, access methods, and common enterprise use cases.

---

## 1. Introduction to OCI Storage Services

OCI provides highly durable and scalable storage solutions designed to handle massive volumes of **unstructured data** (such as logs, images, videos, and analytics data).

### Key Architectural Characteristics

* **Unlimited Capacity:** Scale storage seamlessly without capacity planning.
* **Maximum Object Size:** Supports individual objects from **0 bytes up to 10 Tebibytes (TiB)**.
> *Unit Note:* $1\text{ TiB} \approx 1.1\text{ TB}$ (Terabytes).


* **High Durability & Availability:** Engineered for high data durability and **99.9% availability**.
* **Account Scale:** Supports creation of thousands of buckets per OCI account, with each bucket hosting an unlimited number of objects.

---

## 2. Infrastructure & Access Mechanics

### Regional Deployment & Internet-Scale Access

* **Regional Service:** Object Storage resides at the region level, ensuring data availability across Availability Domains.
* **Public Endpoints:** Data can be accessed from anywhere over the internet via OCI Object Storage endpoints.

### Private Connectivity (Service Gateway)

* Resources running inside an OCI **Virtual Cloud Network (VCN)**—such as instances in private subnets—can access Object Storage endpoints privately.
* **Service Gateway:** Enables private connectivity using private IP addresses without traversing the public internet.

---

## 3. Storage Tiers

OCI Object Storage offers tiering options to optimize performance and cost based on data access patterns:

| Storage Tier | Primary Intent & Access Pattern |
| --- | --- |
| **Standard Tier** | Hot data requiring fast, immediate, and frequent access. |
| **Infrequent Access Tier** | Warm data accessed occasionally, balancing low storage cost with quick retrieve times. |
| **Archive Tier** | Cold data stored long-term for compliance or backup; lowest cost with higher retrieval latency. |

---

## 4. Primary Use Cases

1. **Content Repository:** High-availability storage for media files, images, videos, and general static assets.
2. **Log Analytics & Troubleshooting:** Centralized target for capturing and retaining application and system logs for downstream analysis.
3. **Big Data Data Lakes:** Acts as the primary, scalable data store for unstructured and semi-structured big data analytics workflows.
4. **Long-Term Data Preservation & Archiving:** Backup targets and historical data retention using the Archive tier.

# 3. Object Storage Resources


## Executive Summary

This lesson covers the fundamental organizational constructs of **Oracle Cloud Infrastructure (OCI) Object Storage**: Namespaces, Buckets, Objects, Endpoint URL structures, and how to simulate directory hierarchies using prefixes.

---

## 1. Core Organizational Constructs

OCI Object Storage uses three main building blocks to organize data:

```
Namespace (Top-level Tenant Container)
 └── Bucket (Regional Container)
      └── Object (Data + Metadata)

```

### Namespace

* **Definition:** A top-level container for all buckets and objects within an OCI tenancy.
* **Scope:** Each OCI tenant is automatically assigned **one unique namespace** at account creation time.

### Bucket

* **Definition:** A logical container inside a namespace used for storing objects.
* **Uniqueness Constraint:** A bucket name must be **unique within a region** for a given tenancy.
* *Example:* You can create a bucket named `demo-bucket` in the **Mumbai** region (`ap-mumbai-1`) and another bucket named `demo-bucket` in the **Hyderabad** region (`ap-hyderabad-1`). However, you **cannot** create a second `demo-bucket` in the Mumbai region within the same tenancy.



### Object

* **Definition:** The actual data payload (images, videos, logs, etc.) stored along with its associated metadata.

---

## 2. Structural Hierarchy & Namespace Flatness

Within an OCI Object Storage namespace, buckets and objects exist in a **flat structure**. There are no native OS-style folders or subdirectories at the storage engine level.

---

## 3. Object Storage Endpoint URL Structure

OCI Object Storage endpoints follow a predictable REST URL pattern to reference specific objects:

$$\text{Endpoint Format: } \texttt{https://objectstorage.\{region\}[.oraclecloud.com/n/](https://.oraclecloud.com/n/)\{namespace\}/b/\{bucket\}/o/\{object\_name\}}$$

### Breakdown of Endpoint Components

| Path Segment | Description | Example Value |
| --- | --- | --- |
| **Service & Region** | OCI Object Storage service domain for the specific region | `objectstorage.us-ashburn-1.oraclecloud.com` |
| `/n/` | Identifier for the **Namespace** | `ociarchassociate` |
| `/b/` | Identifier for the **Bucket** | `training` |
| `/o/` | Identifier for the **Object** | `oci.jpg` |

**Full Endpoint Example:**

`[https://objectstorage.us-ashburn-1.oraclecloud.com/n/ociarchassociate/b/training/o/oci.jpg](https://objectstorage.us-ashburn-1.oraclecloud.com/n/ociarchassociate/b/training/o/oci.jpg)`

---

## 4. Simulating Directory Structures with Prefixes

Although the underlying storage engine is flat, you can simulate a hierarchical folder structure by adding a **prefix string** (containing forward slashes `/`) to the object name.

* **Example:** Naming an object `training/oci/oci.jpg` instead of just `oci.jpg`.
* **Prefix:** `training/oci/`
* **Object File:** `oci.jpg`



### Operational Benefits of Prefixes

1. **Console Visualization:** The OCI Console interprets forward slashes as virtual folders, providing a familiar nested view for users.
2. **Bulk Automation (CLI/API):** Enables targeted bulk operations (such as bulk downloads or bulk deletes) across all objects sharing a common prefix path.

# 4. Object Storage Characteristics


## Executive Summary

This lesson details the foundational characteristics, resilience mechanisms, security controls, and operational limits of **Oracle Cloud Infrastructure (OCI) Object Storage**, focusing on data consistency, durability, automated integrity management, and default encryption.

---

## 1. Data Consistency Model

OCI Object Storage delivers a **Strong Consistency** model.

* **Behavior:** When a read request is initiated, Object Storage guarantees that it always serves the most recent copy of the written data.
* **Impact:** Applications immediately read back the latest version of an object following a successful write or update operation—eliminating the lag associated with eventual consistency models.

---

## 2. Durability and High Availability

The service is engineered to achieve **eleven 9s durability ($99.999999999\%$)** through multi-layered redundancy across physical infrastructure:

```
Multi-AD Region:  Object  ──►  AD 1  +  AD 2  +  AD 3
Single-AD Region: Object  ──►  FD 1  +  FD 2  +  FD 3

```

### Redundancy Strategy

* **Multi-Availability Domain (AD) Regions:** Objects are redundantly stored across **3 distinct Availability Domains**.
* **Single-AD Regions:** Objects are redundantly stored across **3 separate Fault Domains (FDs)** within that single Availability Domain.

### Proactive Data Integrity & Self-Healing

* **Checksum Monitoring:** Continuous background checksum validation actively checks for data integrity and corruption.
* **Automated Repair:** If corrupted data or a loss of redundancy is detected, Object Storage automatically repairs and restores full redundancy.
* **Zero Customer Impact:** The remediation process takes place automatically without service degradation or manual intervention.

---

## 3. Security Architecture

Data security is built into Object Storage by default across transit, storage, and access control levels:

* **Encryption at Rest:** All objects stored in Object Storage are encrypted by default using strong encryption algorithms.
* **Encryption in Transit:** All upload and download operations occur over secure **SSL endpoints** using the **HTTPS protocol**.
* **Identity & Access Control:** Native integration with **OCI Identity and Access Management (IAM)** enforces fine-grained access policies for buckets and objects.

---

## 4. Operational Limits & Scale

OCI Object Storage provides internet-scale storage capacity with high object limits:

| Metric / Dimension | Scale / Support Limit |
| --- | --- |
| **Total Storage Capacity** | Unlimited |
| **Buckets per Tenancy** | Thousands per account |
| **Objects per Bucket** | Unlimited |
| **Object Size Limits** | $0\text{ bytes} \le \text{Object Size} \le 10\text{ TiB}$ |

# 5. Multipart Uploads
# 6. Managing Buckets and Objects
# 7. Object Storage Tiers
# 8. Auto-Tiering
# 9. Object Lifecycle Management
