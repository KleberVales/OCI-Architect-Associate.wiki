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
# 4. Object Storage Characteristics
# 5. Multipart Uploads
# 6. Managing Buckets and Objects
# 7. Object Storage Tiers
# 8. Auto-Tiering
# 9. Object Lifecycle Management
