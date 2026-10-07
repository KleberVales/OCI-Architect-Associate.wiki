# 1. Module Overview
# 2. Overview of Block Volume
# 3. Volume Attachment Types
# 4. Volume Access Types
# 5. Boot Volumes
# 6. Block Volume Performance
# 7. Dynamic performance scaling

---

.\
.\
.\
.\
.

---

# 1. Module Overview

# 2. Overview of Block Volume


## Lesson Overview
This lesson provides an overview of **Block Volume** in Oracle Cloud Infrastructure (OCI). It covers the two flavors of block storage—Local NVMe and Block Volume—along with their features, use cases, specifications, and key differences. By the end of this lesson, you will understand when to use each type of block storage.

## Learning Objectives
By the end of this lesson, you should be able to:

- Differentiate between Local NVMe and Block Volume storage.
- Describe the durability and performance characteristics of each.
- Identify typical use cases for Block Volume.
- List key Block Volume features and specifications.
- Explain the customer's responsibility for Local NVMe devices.

---

## OCI Storage Services Overview
OCI provides two flavors of block storage:

| Storage Type | Persistent? | Durability | Best For |
|---|---|---|---|
| Local NVMe | Non-persistent (survives reboots) | Customer-managed | Big data, OLTP, high-performance workloads |
| Block Volume | Persistent | 99.99% (4 nines) annual durability | Sand-like features, persistent storage |

---

## Block Volume: Features and Use Cases

### What Is Block Volume?
Oracle Block Volumes provide **persistent, durable, and high-performance storage** for your data. They let you store data independently and beyond the lifespan of a compute instance. You can create, attach, connect, and move volumes as needed. Once attached and connected to an instance, you can use a volume like a regular hard drive.

### Typical Use Cases

| Use Case | Description |
|---|---|
| Persistent Storage | Enables you to migrate data between instances and ensures data is safely stored even when not connected to an instance. |
| Expanding Compute Instance Storage | Add storage capacity to an OCI instance. |
| Extend Scaling | When you terminate your instance, you can keep the associated boot volume and use it to launch a new instance with a different instance type or shape. This allows you to scale up or down. |

---

## Block Volume Specifications

| Feature | Specification |
|---|---|
| Size Range | 50 GB to 32 TB in 1 GB increments |
| Default Size | 1 TB |
| Max Volumes per Instance | Up to 32 volumes |
| Replication | Automatically replicated for data loss protection |
| Data Redundancy | Multiple copies stored redundantly across multiple storage servers with built-in repair mechanisms |
| Encryption at Rest | Always encrypted using AES with 256-bit encryption |
| In-Transit Encryption | Optional for virtualized volume attachments on VM instances |

---

## Local NVMe SSD Devices

### What Are Local NVMe Devices?
Some compute instance shapes, such as **BM.DenseIO2.52**, include locally attached NVMe devices.

### Characteristics

| Feature | Description |
|---|---|
| Latency | Extremely low |
| Performance | High-performance block storage |
| Ideal For | Big data, OLTP, and any workload benefiting from high-performance block storage |
| Persistence | Non-persistent but survive reboots |
| Data Protection | OCI does **not** take images, backups, or use RAID or other methods to protect data on NVMe devices |

### Customer Responsibility
It is the **customer's responsibility** to protect and manage the durability of data on Local NVMe devices.

### Viewing Block Devices
You can use the command `lsblk` to display details about block devices. Depending on the compute instance shape, you will see different drives.

**Example:** For the BM.DenseIO2.52 shape, you will see eight drives: NVMe0 to NVMe7.

---

## Comparison: Block Volume vs. Local NVMe

| Feature | Block Volume | Local NVMe |
|---|---|---|
| Persistence | Persistent | Non-persistent (survives reboots) |
| Durability | 99.99% (4 nines) annual durability | Customer-managed |
| Replication | Automatic | Not provided by OCI |
| Encryption at Rest | Always (AES 256-bit) | Not specified |
| In-Transit Encryption | Optional | Not specified |
| Max Size | 32 TB | Depends on instance shape |
| Use Case | Persistent storage, scaling | High-performance workloads (big data, OLTP) |
| Data Protection Responsibility | OCI | Customer |

---

## Knowledge Check

1. What are the two flavors of block storage in OCI?  
   **Answer:** Local NVMe and Block Volume.

2. Are Local NVMe devices persistent?  
   **Answer:** No, they are non-persistent but survive reboots.

3. What is the annual durability of Block Volume?  
   **Answer:** 99.99% (4 nines).

4. What is the default Block Volume size?  
   **Answer:** 1 TB.

5. What is the size range for Block Volumes?  
   **Answer:** 50 GB to 32 TB in 1 GB increments.

6. How many volumes can be attached per instance?  
   **Answer:** Up to 32 volumes.

7. Are Block Volumes automatically replicated?  
   **Answer:** Yes.

8. What encryption algorithm is used for Block Volumes at rest?  
   **Answer:** AES with 256-bit encryption.

9. Is in-transit encryption available for Block Volumes?  
   **Answer:** Yes, it is optional for virtualized volume attachments on VM instances.

10. What is a typical use case for Block Volume?  
    **Answer:** Persistent storage, expanding compute instance storage, or extend scaling.

11. What is a typical use case for Local NVMe?  
    **Answer:** Big data, OLTP, and any workload benefiting from high-performance block storage.

12. Who is responsible for protecting data on Local NVMe devices?  
    **Answer:** The customer.

13. What command can you use to display details about block devices?  
    **Answer:** `lsblk`.

14. In the example, how many NVMe drives does the BM.DenseIO2.52 shape have?  
    **Answer:** Eight drives (NVMe0 to NVMe7).

15. Does OCI take images or backups of Local NVMe devices?  
    **Answer:** No.

16. What is the key difference between Block Volume and Local NVMe in terms of data protection?  
    **Answer:** Block Volume is automatically replicated and protected by OCI, while Local NVMe data protection is the customer's responsibility.

---

## Summary
OCI offers two block storage options: **Block Volume** and **Local NVMe**. Block Volume provides persistent, durable (99.99% annual durability), and high-performance storage with automatic replication and encryption. It is ideal for persistent storage, expanding instance storage, and scaling. Local NVMe provides extremely low latency and high performance but is non-persistent and not protected by OCI—customers are responsible for data durability. Block Volumes range from 50 GB to 32 TB, with up to 32 volumes per instance, and are always encrypted at rest with AES 256-bit encryption. Local NVMe devices are found on certain instance shapes like BM.DenseIO2.52 and are best for high-performance workloads such as big data and OLTP.

# 3. Volume Attachment Types


## Lesson Overview
This lesson discusses the two attachment types available when you attach a **block volume** to a **VM instance** in Oracle Cloud Infrastructure (OCI): **iSCSI** and **paravirtualized**. You will learn how each attachment type works, their differences, and which one to choose based on performance requirements.

## Learning Objectives
By the end of this lesson, you should be able to:

- Identify the two block volume attachment types for VM instances.
- Explain how iSCSI attachment works.
- Explain how paravirtualized attachment works.
- Compare the performance and configuration characteristics of each.
- Choose the appropriate attachment type based on workload needs.

---

## Block Volume Attachment Types
When you attach a block volume to a VM instance, you have two options for attachment type:

1. **iSCSI**
2. **Paravirtualized**

---

## iSCSI Attachment

### How It Works
- iSCSI block storage attachment utilizes the **internal storage stack in the guest operating system** and **network hardware virtualization** to access block volumes.
- The **hypervisor is not involved** in the iSCSI attachment process.

### Key Characteristics
- Uses the guest OS storage stack.
- Uses network hardware virtualization.
- Hypervisor is not part of the data path.
- Recommended when storage **IOPS performance** is of paramount importance.

---

## Paravirtualized Attachment

### How It Works
- Paravirtualization is a **light virtualization technique**.
- The VM or guest operating system utilizes **hypervisor APIs** to access remote storage directly as if it were a local device.
- This is **more efficient than full virtualization**.

### Key Characteristics
- Simplifies block storage configuration.
- Removes the extra commands needed before accessing a volume.
- Due to virtualization overhead, it **reduces maximum IOPS performance** for larger block volumes compared to iSCSI attachments.

---

## Comparison: iSCSI vs. Paravirtualized

| Feature | iSCSI | Paravirtualized |
|---|---|---|
| Access Method | Guest OS internal storage stack and network hardware virtualization | Hypervisor APIs |
| Hypervisor Involvement | Not involved | Involved via APIs |
| Configuration | Requires extra commands before accessing a volume | Simplifies configuration by removing extra commands |
| Performance | Better for high IOPS workloads | Reduced maximum IOPS for larger block volumes due to virtualization overhead |
| Best For | Workloads where storage IOPS performance is paramount | Simpler configuration and efficient access |

---

## Choosing the Right Attachment Type

- Choose **iSCSI** if storage **IOPS performance** is critical for your workloads.
- Choose **paravirtualized** if you want a simpler configuration and can accept the performance trade-off for larger block volumes.

---

## Knowledge Check

1. What are the two block volume attachment types for VM instances?  
   **Answer:** iSCSI and paravirtualized.

2. What does iSCSI attachment utilize to access block volumes?  
   **Answer:** The internal storage stack in the guest operating system and network hardware virtualization.

3. Is the hypervisor involved in the iSCSI attachment process?  
   **Answer:** No.

4. What is paravirtualization?  
   **Answer:** A light virtualization technique where the VM or guest operating system uses hypervisor APIs to access remote storage directly as if it were a local device.

5. Is paravirtualization more efficient than full virtualization?  
   **Answer:** Yes.

6. What is a benefit of paravirtualized attachment?  
   **Answer:** It simplifies the process of configuring block storage by removing extra commands needed before accessing a volume.

7. What is a drawback of paravirtualized attachment?  
   **Answer:** Due to virtualization overhead, it reduces maximum IOPS performance for larger block volumes compared to iSCSI attachments.

8. When should you use iSCSI attachments?  
   **Answer:** When storage IOPS performance is of paramount importance for your workloads.

9. Which attachment type is better for high IOPS workloads?  
   **Answer:** iSCSI.

10. Which attachment type is simpler to configure?  
    **Answer:** Paravirtualized.

---

## Summary
When attaching a block volume to a VM instance, you can choose between **iSCSI** and **paravirtualized** attachment types. iSCSI uses the guest OS storage stack and network hardware virtualization without hypervisor involvement, making it the better choice for high IOPS workloads. Paravirtualized attachment uses hypervisor APIs for direct access, simplifying configuration but reducing maximum IOPS for larger block volumes due to virtualization overhead. Choose iSCSI when performance is critical, and paravirtualized when simpler configuration is more important.

# 4. Volume Access Types

# 5. Boot Volumes

# 6. Block Volume Performance

# 7. Dynamic performance scaling