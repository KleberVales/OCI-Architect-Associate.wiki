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


## Executive Summary

This lesson covers **OCI Object Storage Multipart Uploads**, detailing the benefits, size limits and constraints, retention management for incomplete uploads, and implementation methods using the **REST API** versus the **OCI Command Line Interface (CLI)**.

---

## 1. Overview and Core Benefits

A **Multipart Upload** allows you to break a large file into smaller parts, upload those parts independently and in parallel, and assemble them into a single object in OCI Object Storage.

* **Performance & Efficiency:** Parallel part uploads significantly improve speed and throughput over high-bandwidth connections.
* **Fault Tolerance & Resiliency:** If a single part fails during transfer, you only need to retry uploading that specific part rather than restarting the entire file upload.
* **Pause & Resume Flexibility:** You can pause uploads of individual parts and resume them when schedule or system resources permit.

---

## 2. Technical Constraints and Limits

| Metric / Parameter | Value / Recommendation |
| --- | --- |
| **Recommended Threshold** | Consider multipart upload for objects $> 100\text{ MiB}$ |
| **Maximum Parts per Object** | $10,000\text{ parts}$ |
| **Minimum Part Size** | $10\text{ MiB}$ |
| **Maximum Part Size** | $50\text{ GiB}$ |

> *Unit Note:* $1\text{ MiB} \approx 1.05\text{ MB}$; $1\text{ GiB} \approx 1.07\text{ GB}$.

---

## 3. Lifecycle Management for Incomplete Uploads

Active or failed multipart uploads consume storage resources until they are committed or aborted.

* **Automatic Cleanup:** You can configure **Object Lifecycle Management Rules** to automatically delete uncommitted or failed multipart uploads after a specified number of days.
* **Management Interface:** These lifecycle rules can be created and managed via the **OCI Console**, CLI, or API.

---

## 4. Implementation Methods: REST API vs. OCI CLI

The workflow for executing a multipart upload depends on whether you interact with OCI via raw REST API calls or through the OCI CLI.

### Option A: REST API Workflow (Manual Management)

When using the REST API, you are responsible for splitting the file, tracking parts, and sending the final assembly request:

1. **Split File into Parts:** Pre-upload requirement.
Split the local object into parts compliant with size constraints (e.g., splitting a $200\text{ MiB}$ file into $10$ parts of $20\text{ MiB}$ each).


2. **Initiate Multipart Upload:** REST call: CreateMultipartUpload.
Make a `CreateMultipartUpload` REST call. OCI Object Storage returns a unique **Upload ID** and marks the upload session as active.


3. **Upload Individual Parts:** REST call: UploadPart.
Upload each part using an `UploadPart` request. OCI returns an **Entity Tag (ETag)** HTTP header for each successfully received part.


4. **Commit Upload:** REST call: CommitMultipartUpload.
Issue a `CommitMultipartUpload` request containing the **Part Numbers** and their corresponding **ETag** values. OCI reconstructs the single object.


---

### Option B: OCI CLI Workflow (Automated Management)

The **OCI CLI** abstracts the underlying API steps, handling file splitting, upload orchestration, and final assembly automatically.

* **Automatic Splitting:** You do not split the file manually; specify the `--part-size` flag (in MiB), and the CLI divides the object automatically.
* **Implicit Assembly:** The CLI automatically commits the upload once all parts complete successfully—no manual commit step is needed.
* **Parallelization Control:** Use the `--parallel-upload-count` parameter to cap the maximum number of concurrent threads.

#### Example Command

```bash
oci os object put \
  --namespace-name <namespace> \
  --bucket-name <bucket> \
  --name <object_name> \
  --file <path_to_file> \
  --part-size 20 \
  --parallel-upload-count 5

```

# 6. Managing Buckets and Objects


## Executive Summary

This lesson covers fundamental operational constraints and management features for **Oracle Cloud Infrastructure (OCI) Object Storage** buckets and objects, including naming conventions, object immutability, data protection mechanisms, lifecycle automation, and access governance.

---

## 1. Naming and Operational Constraints

Understanding storage limitations and boundaries prevents configuration errors during object lifecycle management:

* **Case Sensitivity:** Bucket names and object names are **case-sensitive** (`DemoBucket` and `demobucket` are distinct).
* **Flat Structure:** Buckets **cannot be nested** within other buckets. Storage remains flat, with folder structures only simulated via prefixes.
* **Size Limit:** Individual objects can be up to **10 Tebibytes (TiB)**.
* **Immutability (No Append/Edit):** Object Storage is an un-appendable, non-editable storage medium. You **cannot append or edit** portions of an existing object—updating data requires replacing the entire object.

---

## 2. Object Versioning and Pre-Authenticated Requests (PARs)

### Object Versioning

* **Behavior:** When enabled at the bucket level, replacing or deleting an object retains previous iterations rather than overwriting them permanently.
* **Use Case:** Protects against accidental overwrites or unauthorized deletions, enabling point-in-time recovery.

### Pre-Authenticated Requests (PARs)

* **Behavior:** Generates a unique URL that grants temporary read or write access to a bucket or specific object.
* **Use Case:** Allows third-party users or external services to access or upload data **without requiring OCI IAM credentials**.

---

## 3. Data Protection, Governance, and Security

OCI provides native tools to enforce compliance, residency, and strict isolation policies:

| Feature / Mechanism | Operational Scope | Core Function & Primary Use Case |
| --- | --- | --- |
| **Retention Rules** | Bucket Level | Configures immutable (WORM — Write Once, Read Many) storage options to meet legal, regulatory compliance, and governance mandates. |
| **Replication Policies** | Bucket Level | Automatically replicates objects asynchronously to another bucket in the **same region or across regions** for disaster recovery. |
| **Object Copy** | Object Level | Allows manual or programmatic copying of individual objects to buckets in the same or different regions. |
| **Security Zones** | Tenancy / Compartment | Enforces strict, non-permissive security baselines (e.g., mandating that all buckets within the zone **must remain strictly private**). |

---

## 4. Lifecycle Automation

To optimize storage costs and streamline data retention management, OCI Object Storage supports automated rule execution:

* **Object Lifecycle Management Policies:** Define custom rules to automatically transition objects to lower-cost tiers (**Infrequent Access** or **Archive**) or delete them permanently based on object age, creation date, or prefix patterns.

# 7. Object Storage Tiers


## Executive Summary

This lesson covers **Oracle Cloud Infrastructure (OCI) Object Storage Tiers**, focusing on how storage tiers optimize cost and performance. It explores bucket-level tier configurations, standard vs. archive bucket behaviors, auto-tiering, and the specific retention, cost, and retrieval characteristics of the **Standard**, **Infrequent Access**, and **Archive** tiers.

---

## 1. Storage Tiers Overview and Bucket Configurations

Storage tiers allow organizations to balance performance requirements against cost. Configuration occurs at both the **bucket level** and **object level**.

### Bucket Creation Options

When creating a bucket, you select its **default storage tier**. This setting **cannot be changed** after the bucket is created:

1. **Standard Tier Bucket:**
* Serves as a flexible container.
* Objects within a Standard bucket can be assigned to **Standard**, **Infrequent Access**, or **Archive** tiers on an individual basis.


2. **Archive Tier Bucket:**
* Serves strictly as a cold-storage container.
* Can **only** host objects assigned to the Archive tier.



---

## 2. Comparison of OCI Object Storage Tiers

| Characteristic | Standard Tier | Infrequent Access (Cool) Tier | Archive Tier |
| --- | --- | --- | --- |
| **Primary Access Pattern** | Immediate, frequent access ("Hot" data). | Immediate, occasional access ("Warm" data). | Seldom or rare access ("Cold" data). |
| **Storage Cost** | Highest | Intermediate (Lower than Standard) | Lowest |
| **Retrieval Fee** | None | Charged per GB data retrieved | Charged upon restoration |
| **Minimum Retention Period** | None | **31 days** | **90 days** |
| **Access Latency** | Immediate | Immediate | **~1 hour** (Must restore to Standard tier first) |
| **Auto-Tiering Support** | Yes (Can be enabled at bucket creation) | N/A | N/A |

---

## 3. Tier Deep-Dive and Use Cases

### A. Standard Tier

* **Characteristics:** Optimized for immediate, high-throughput access. Serves as the default tier for standard buckets.
* **Auto-Tiering:** Can be enabled during bucket creation to automatically transition objects to lower-cost tiers based on access patterns.
* **Common Use Cases:**
* Scalable content repositories (hosting images, active application logs, videos).
* Primary data stores for big data and Hadoop analytics workloads.



### B. Infrequent Access Tier (Cool Tier)

* **Characteristics:** Offers reduced storage costs compared to Standard while maintaining instant availability when requested.
* **Retention Constraint:** Has a **31-day minimum retention rule**. Overwriting or deleting an object before 31 days incurs a prorated charge for the full period.
* **Data Retrieval:** Incurs a per-gigabyte data retrieval fee upon access.
* **Common Use Cases:**
* On-premises data backups.
* Secondary disaster recovery copies needing immediate recovery availability.



### C. Archive Tier

* **Characteristics:** Delivers maximum cost reduction for long-term retention. Data is offline and unreadable until restored.
* **Restore Mechanism:** Objects must be restored back to the **Standard tier** before they can be downloaded or accessed. The restoration process takes approximately **1 hour**.
* **Retention Constraint:** Enforces a **90-day minimum retention period**.
* **Common Use Cases:**
* Regulatory, legal, and compliance audit mandates.
* Historical records and long-term data preservation.

# 8. Auto-Tiering


## Executive Summary

This lesson covers **Auto-Tiering in Oracle Cloud Infrastructure (OCI) Object Storage**, explaining how it automatically optimizes storage costs based on changing or unknown access patterns without manual lifecycle policy rules or unexpected data retrieval fees.

---

## 1. Context: Standard vs. Infrequent Access Tiers

Before exploring auto-tiering, it is helpful to contrast the two storage tiers involved in the process:

* **Standard Storage Tier:**
* Optimized for hot data accessed frequently and quickly.
* No minimum retention period.
* No retrieval fees.
* Higher storage unit cost.


* **Infrequent Access (Cool) Tier:**
* Designed for warm data accessed occasionally.
* Lower storage cost compared to Standard.
* Requires a **31-day minimum retention period**.
* Incurs standard per-gigabyte data retrieval fees when accessed manually.



---

## 2. What is Auto-Tiering?

**Auto-Tiering** is a bucket-level feature that dynamically transitions objects between the **Standard Tier** and the **Infrequent Access Tier** based on observed read/write usage patterns.

```
                  Infrequently Accessed
     ┌──────────────────────────────────────────┐
     │                                          ▼
┌─────────┐                               ┌───────────┐
│Standard │                               │Infrequent │
│  Tier   │                               │  Access   │
└─────────┘                               └───────────┘
     ▲                                          │
     └──────────────────────────────────────────┘
                  Frequently Accessed

```

### Operational Mechanics

* **Bucket-Level Scope:** The feature is toggled on or off at the individual bucket level.
* **Zero Service Cost:** Enabling auto-tiering is free; OCI continually monitors object access patterns at no extra charge.
* **Object Size Threshold:** Automatically manages objects larger than **1 Mebibyte (1 MiB)**.
* **Bi-directional Movement:**
* Moves objects from Standard to Infrequent Access when read activity decreases.
* Promotes objects back to Standard when access frequency increases.


* **No Retrieval Surcharges:** Unlike standard manual transitions to Infrequent Access, objects moved via auto-tiering **do not incur retrieval fees** when accessed, and storage costs are prorated.

---

## 3. Core Benefits

1. **Eliminates Manual Policy Overhead:** Removes the need to draft and maintain complex **Object Lifecycle Management** rules for unpredictable datasets.
2. **Cost Optimization:** Ensures data resides in the most economical tier without risking expensive access charges.
3. **Automated Efficiency:** Handles both demotion (cooling) and promotion (warming) of data automatically.

---

## 4. Primary Use Cases

| Scenario | Operational Context |
| --- | --- |
| **New Application Deployments** | Storage for newly launched applications where historical access patterns are unknown or unestablished. |
| **Variable Access Workloads** | Datasets with fluctuating or seasonal access patterns (e.g., active analysis phases followed by dormant periods, followed by sudden re-analysis). |

# 9. Object Lifecycle Management


## Executive Summary

This lesson covers **Oracle Cloud Infrastructure (OCI) Object Lifecycle Management**, detailing how automated policies manage data transition and deletion, supported target actions, evaluation rules, rule precedence, and object name filtering mechanisms.

---

## 1. Overview and Core Capabilities

Object Lifecycle Management enables you to automate storage operations (archiving and deletion) based on predefined rules. This reduces manual administration time and minimizes storage costs by keeping data in the appropriate tier for only as long as necessary.

### Supported Target Resources

Lifecycle rules can target:

* Standard objects
* Previous object versions (if object versioning is enabled or suspended)
* Uncommitted or failed multipart uploads

### Supported Lifecycle Actions

* **Move to Infrequent Access:** Transitions objects to a lower-cost, warm storage tier.
* **Move to Archive:** Transitions objects to a low-cost, cold storage tier.
* **Delete:** Permanently purges objects, object versions, or uncommitted upload parts.

---

## 2. Key Operational Rules and Constraints

* **Delete Rule Priority:** A rule that **deletes** an object always takes precedence over a rule that attempts to **move** that same object to another storage tier.
* **Auto-Tiering Interaction:** If **Auto-Tiering** is enabled on a bucket, you **cannot** create a lifecycle rule that moves objects to the Infrequent Access tier.
* **Archive Bucket Limitation:** Lifecycle policies created on **Archive Storage Buckets** support **Delete** rules only (since data cannot be moved to another tier within an Archive bucket).
* **Policy Limits:** You can create up to **1,000 lifecycle rules** per bucket.
* **Retroactive Application:** Policies apply immediately to pre-existing data in the bucket.
* *Example:* If a policy is configured to archive objects older than 30 days, any existing 40-day-old object is immediately identified as an archiving candidate and queued for transition.



---

## 3. Object Filtering Mechanisms & Rule Evaluation Precedence

To apply lifecycle rules selectively, OCI supports two distinct object name filtering methods:

### Filtering Methods

| Filter Type | Scope & Mechanics | Wildcard Support | Example |
| --- | --- | --- | --- |
| **Prefix Matching** | Exact match against the left-most characters of an object name. | **No** | Prefix `training/oci` matches `training/oci/os.jpg`. |
| **Pattern Matching** | Evaluated against the entire object name. | **Yes** (`*`) | Pattern `*.jpg` matches `oci.jpg` and `training/oci/test.jpg`. |

### Evaluation Precedence

When multiple filter criteria exist within a lifecycle policy, OCI evaluates them in a specific strict order:

1. **Pattern Exclusions:** Highest Priority.
Evaluates pattern-based exclusions (`Exclude by Pattern`) to immediately drop non-matching objects from policy scope.


2. **Pattern Inclusions:** Second Priority.
Evaluates pattern-based inclusions (`Include by Pattern`) on the remaining set of objects.


3. **Prefix Inclusions:** Lowest Priority.
Evaluates prefix-based inclusions (`Include by Prefix`) as the final stage of rule scoping.


---

## 4. Supported Policy Rule Configuration Options

Lifecycle policy rules can be customized using any of the following configuration options:

1. **Bucket-wide Actions:** Move or delete all objects in a bucket unconditionally.
2. **Filtered Actions:** Move or delete specific objects matching defined prefix and pattern filters.
3. **Multipart Cleanup:** Automatically purge uncommitted or failed multipart upload parts after a set number of days.
4. **Version-Specific Actions:** Move or delete previous object versions or current versions on buckets with versioning enabled/suspended (with optional filter conditions).

---

## 5. Sample Lifecycle Policy Scenario

Consider a production bucket configured with a multi-stage data retention pipeline:

```
[Object Creation] ──► (30 Days) ──► [Move to Archive Tier] ──► (180 Days Total) ──► [Permanent Deletion]

```

* **Rule 1 (Archive Transition):** Transition objects from the Standard tier to the Archive tier 30 days after creation or last modification.
* **Rule 2 (Purge Archive):** Automatically delete archived objects 180 days after creation.
* **Rule 3 (Upload Cleanup):** Delete uncommitted or failed multipart uploads 5 days after initiation.


