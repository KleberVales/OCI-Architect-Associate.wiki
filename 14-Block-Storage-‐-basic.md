# 1. Module Overview
# 2. Overview of Block Volume

## 2.1 What Is Block Volume?
## 2.2 OCI Storage Services
## 2.3 Block Volume Specifications

# 3. Volume Attachment Types

# 4. Volume Access Types

# 5. Boot Volumes

## 5.1 What Is a Boot Volume?
## 5.2 Boot Volume Performance
## 5.3 Boot Volume Size Options
## 5.4 Boot Volume Preservation
## 5.5 Troubleshooting with Boot Volumes

# 6. Block Volume Performance

## 6.1 Default Performance Configuration
## 6.2 Four Block Volume Performance Levels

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


## Lesson Overview
This lesson discusses the volume access types available in the OCI Block Volume service. OCI allows multiple instances to connect to the same block volume, and the access type you choose determines whether the volume is read/write, shareable, or read-only. This lesson covers the three access types, their use cases, and important configuration requirements.

## Learning Objectives
By the end of this lesson, you should be able to:

- Identify the three block volume access types.
- Explain the difference between read/write, read/write shareable, and read-only shareable.
- Describe when a clustered file system is required.
- State the maximum number of instances for shareable access types.
- Explain why the Block Volume service does not coordinate concurrent write operations.

---

## Volume Access Types
The OCI Block Volume service supports three access types:

1. Read/Write
2. Read/Write Shareable
3. Read-Only Shareable

---

## 1. Read/Write Access Type
- Configures the volume attachment as **read/write**.
- **Not shareable** with other instances.
- Enables attachment to a **single instance**.
- This is the **default configuration**.

---

## 2. Read/Write Shareable Access Type
- Configures the volume attachment as **read/write** that is **shareable** with other instances.
- Enables read/write attachments to **multiple instances**.
- To prevent data corruption, you must configure a **clustered file system** on the volume.
- The Block Volume service does **not** provide coordination for concurrent write operations to a shared volume.

---

## 3. Read-Only Shareable Access Type
- Configures the volume attachment as **read-only**.
- Enables attachment to **multiple instances**.

---

## Maximum Attachments
- You can attach a block volume as **read/write shareable** or **read-only shareable** up to a maximum of **eight instances**.

---

## Comparison of Access Types

| Access Type | Read/Write? | Shareable? | Max Instances | Requires Clustered File System? |
|---|---|---|---|---|
| Read/Write | Yes | No | 1 | No |
| Read/Write Shareable | Yes | Yes | 8 | Yes |
| Read-Only Shareable | No (Read-only) | Yes | 8 | No |

---

## Important Considerations
- The default access type is **Read/Write** and is limited to a single instance.
- For **Read/Write Shareable**, you must install and configure a clustered file system before using the volume.
- OCI Block Volume service does **not** coordinate concurrent write operations to a shared volume.
- **OCFS2** is an example of a clustered file system that can be used; a demonstration on installing and configuring OCFS2 is mentioned in the course.
- Shareable access types (read/write shareable and read-only shareable) support up to **eight instances**.

---

## Knowledge Check

1. What are the three block volume access types?  
   **Answer:** Read/Write, Read/Write Shareable, and Read-Only Shareable.

2. Which access type is the default?  
   **Answer:** Read/Write.

3. Can a Read/Write volume be shared with other instances?  
   **Answer:** No. It is not shareable and attaches to a single instance.

4. What does Read/Write Shareable allow?  
   **Answer:** Read/write attachments to multiple instances.

5. What must you configure to prevent data corruption when using Read/Write Shareable?  
   **Answer:** A clustered file system on the volume.

6. Does the Block Volume service coordinate concurrent write operations to a shared volume?  
   **Answer:** No.

7. What does Read-Only Shareable allow?  
   **Answer:** Read-only attachment to multiple instances.

8. What is the maximum number of instances for shareable access types?  
   **Answer:** Eight.

9. Which access types are shareable?  
   **Answer:** Read/Write Shareable and Read-Only Shareable.

10. Which access type is limited to a single instance?  
    **Answer:** Read/Write.

11. What is an example of a clustered file system mentioned in the lesson?  
    **Answer:** OCFS2.

12. Why is a clustered file system required for Read/Write Shareable?  
    **Answer:** To prevent data corruption because the Block Volume service does not provide coordination for concurrent write operations.

---

## Summary
OCI Block Volume service offers three access types: **Read/Write**, **Read/Write Shareable**, and **Read-Only Shareable**. Read/Write is the default and attaches to a single instance. Read/Write Shareable and Read-Only Shareable can attach to up to eight instances. When using Read/Write Shareable, you must configure a clustered file system, such as OCFS2, because OCI does not coordinate concurrent write operations to a shared volume. Choose the access type that matches your workload’s sharing and performance requirements.

# 5. Boot Volumes


## Lesson Overview
This lesson introduces **Boot Volumes** in Oracle Cloud Infrastructure (OCI). Boot volumes provide remote boot disks for bare metal and virtual machine instances. They are encrypted by default, offer faster performance and lower launch times, and provide higher durability. This lesson covers boot volume features, size options, performance changes, and troubleshooting use cases.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what a boot volume is and its key features.
- Describe the default and customizable boot volume sizes for Linux and Windows.
- Explain how to change boot volume performance after instance creation.
- Describe what happens to the boot volume when an instance is terminated.
- Explain how to use a boot volume for troubleshooting.

---

## What Is a Boot Volume?
Boot volumes provide **remote boot disks** for your bare metal and virtual machine instances.

Key features:

- **Encrypted by default**
- **Faster performance** and **lower launch times**
- **Higher durability** for bare metal and virtual machine instances
- Supports both **backup** and **clone** operations

---

## Boot Volume Performance
Once an instance has been created, you can change the volume performance of the boot volume to either:

- **Balanced**
- **Higher performance** level

---

## Boot Volume Size Options
When you launch an instance, you can choose:

- The **selected image's default boot volume size**, or
- Specify a size up to **32 terabytes**

### Default Boot Volume Sizes

| Operating System | Default Boot Volume Size |
|---|---|
| Linux | 46.6 GB |
| Windows | 47 GB |

### Customizable Size Range
You can specify any number between **50 GB and 32 TB**.

---

## Boot Volume Preservation
When you **terminate the instance**, you can **preserve the boot volume and its data**. This allows you to keep the boot volume for future use or attach it to another instance.

---

## Troubleshooting with Boot Volumes
From a troubleshooting standpoint, you can:

1. **Detach** a boot volume from its associated instance.
2. **Attach** it to an instance as a **block volume**.

This allows you to access and repair the boot volume without booting the original instance.

---

## Knowledge Check

1. What is a boot volume?  
   **Answer:** A remote boot disk for bare metal and virtual machine instances.

2. Are boot volumes encrypted by default?  
   **Answer:** Yes.

3. What are the key performance benefits of boot volumes?  
   **Answer:** Faster performance and lower launch times.

4. What durability benefit do boot volumes provide?  
   **Answer:** Higher durability for bare metal and virtual machine instances.

5. What operations are supported for boot volumes?  
   **Answer:** Backup and clone operations.

6. After an instance is created, what can you change about the boot volume?  
   **Answer:** You can change the volume performance to either balanced or higher performance level.

7. What is the default boot volume size for Linux?  
   **Answer:** 46.6 GB.

8. What is the default boot volume size for Windows?  
   **Answer:** 47 GB.

9. What is the customizable size range for boot volumes?  
   **Answer:** 50 GB to 32 TB.

10. What happens to the boot volume when you terminate the instance?  
    **Answer:** You can preserve the boot volume and its data.

11. How can you use a boot volume for troubleshooting?  
    **Answer:** Detach the boot volume from its associated instance and attach it to an instance as a block volume.

---

## Summary
Boot volumes in OCI provide remote boot disks for bare metal and virtual machine instances. They are encrypted by default, offer faster performance and lower launch times, and provide higher durability. Both backup and clone operations are supported. After instance creation, you can change the boot volume performance to balanced or higher performance. Default boot volume sizes are 46.6 GB for Linux and 47 GB for Windows, but you can specify any size from 50 GB to 32 TB. When terminating an instance, you can preserve the boot volume and its data. For troubleshooting, you can detach a boot volume and attach it as a block volume to another instance.

# 6. Block Volume Performance


## Lesson Overview
This lesson discusses **Block Volume Performance** in Oracle Cloud Infrastructure (OCI). The Block Volume service uses NVMe-based storage infrastructure designed for consistency and offers flexible, elastic performance. You will learn about the four performance levels, their characteristics, and how to choose the right one for your workload.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain how block volume performance is configured and controlled.
- Identify the four block volume performance levels.
- Describe the IOPS, throughput, and cost characteristics of each performance level.
- Determine which performance levels are available for block volumes and boot volumes.
- Choose the appropriate performance level based on workload requirements.

---

## Default Performance Configuration
When you create a volume:

- By default, it is configured for **Balanced** performance level.
- You can change this when you create the volume, or update it at any point after creation.
- You can control the target volume performance using either:
  - The **slider**, or
  - The **volume performance unit control**

---

## Four Block Volume Performance Levels
There are four block volume performance levels:

1. Lower Cost
2. Balanced
3. Higher Performance
4. Ultra High Performance

---

## 1. Lower Cost Performance Level

| Characteristic | Value |
|---|---|
| Recommended For | Throughput-intensive workloads |
| IOPS | 2 IOPS per GB up to a maximum of 3,000 IOPS per volume |
| Throughput | 240 KBPS per GB up to a maximum of 480 MBPS per volume |
| Cost | Pay only for storage cost; no additional VPU cost |
| Availability | Block volumes only (not available for boot volumes) |
| Recommended Workloads | Streaming, log processing, data warehouses |

---

## 2. Balanced Performance Level

| Characteristic | Value |
|---|---|
| Recommended For | Most workloads; default performance level |
| IOPS | 60 IOPS per GB up to 25,000 IOPS per volume |
| Throughput | 480 KBPS per GB up to a maximum of 480 MBPS per volume |
| Cost | 10 volume performance units (VPUs) per GB per month |
| Availability | Block and boot volumes |
| Benefits | Good balance between performance and cost-saving |

---

## 3. Higher Performance Level

| Characteristic | Value |
|---|---|
| Recommended For | Workloads with high I/O requirements that don't require ultra high performance |
| IOPS | 75 IOPS per GB up to a maximum of 50,000 IOPS per volume |
| Throughput | 600 KBPS per GB up to a maximum of 680 MBPS per volume |
| Cost | 20 VPUs per GB per month |
| Availability | Block and boot volumes |

---

## 4. Ultra High Performance Level

| Characteristic | Value |
|---|---|
| Recommended For | Workloads with highest I/O requirements requiring best possible performance |
| IOPS | 225 IOPS per GB (range: 90 to 225) |
| Throughput | 1,800 KBPS per GB up to a maximum of 2,680 MBPS per volume |
| Cost | 30 to 120 VPUs per GB per month |
| Availability | Block volumes only |

---

## Comparison of Performance Levels

| Performance Level | IOPS per GB | Max IOPS | Throughput per GB | Max Throughput | VPU Cost | Block | Boot |
|---|---|---|---|---|---|---|---|
| Lower Cost | 2 | 3,000 | 240 KBPS | 480 MBPS | None | Yes | No |
| Balanced | 60 | 25,000 | 480 KBPS | 480 MBPS | 10 | Yes | Yes |
| Higher Performance | 75 | 50,000 | 600 KBPS | 680 MBPS | 20 | Yes | Yes |
| Ultra High Performance | 90–225 | — | 1,800 KBPS | 2,680 MBPS | 30–120 | Yes | No |

---

## Key Considerations

- **Balanced** is the default and is suitable for most workloads.
- **Lower Cost** is ideal for throughput-intensive workloads but is not available for boot volumes.
- **Higher Performance** is for high I/O workloads that don't need ultra high performance.
- **Ultra High Performance** is for the most demanding workloads and is only available for block volumes.
- VPU (Volume Performance Unit) costs apply to Balanced, Higher Performance, and Ultra High Performance levels.
- Lower Cost has no additional VPU cost—you only pay for storage.

---

## Knowledge Check

1. What is the default performance level for block and boot volumes?  
   **Answer:** Balanced.

2. How can you control the target volume performance?  
   **Answer:** Using the slider or the volume performance unit control.

3. What are the four block volume performance levels?  
   **Answer:** Lower Cost, Balanced, Higher Performance, and Ultra High Performance.

4. Which performance level is recommended for throughput-intensive workloads?  
   **Answer:** Lower Cost.

5. What is the maximum IOPS for the Lower Cost performance level?  
   **Answer:** 3,000 IOPS per volume.

6. Is the Lower Cost performance level available for boot volumes?  
   **Answer:** No, only for block volumes.

7. What is the default performance level's IOPS per GB?  
   **Answer:** 60 IOPS per GB.

8. What is the maximum IOPS for the Balanced performance level?  
   **Answer:** 25,000 IOPS per volume.

9. How many VPUs per GB per month does the Balanced level cost?  
   **Answer:** 10 VPUs per GB per month.

10. Which performance level is recommended for high I/O requirements that don't require ultra high performance?  
    **Answer:** Higher Performance.

11. What is the maximum IOPS for the Higher Performance level?  
    **Answer:** 50,000 IOPS per volume.

12. How many VPUs per GB per month does the Higher Performance level cost?  
    **Answer:** 20 VPUs per GB per month.

13. Which performance level is recommended for the highest I/O requirements?  
    **Answer:** Ultra High Performance.

14. What is the IOPS per GB range for Ultra High Performance?  
    **Answer:** 90 to 225 IOPS per GB.

15. What is the maximum throughput for Ultra High Performance?  
    **Answer:** 2,680 MBPS per volume.

16. How many VPUs per GB per month does Ultra High Performance cost?  
    **Answer:** 30 to 120 VPUs per GB per month.

17. Which performance level is only available for block volumes?  
    **Answer:** Lower Cost and Ultra High Performance.

18. Which performance levels are available for both block and boot volumes?  
    **Answer:** Balanced and Higher Performance.

---

## Summary
OCI Block Volume service offers four performance levels: **Lower Cost**, **Balanced**, **Higher Performance**, and **Ultra High Performance**. Balanced is the default and provides a good balance between performance and cost. Lower Cost is ideal for throughput-intensive workloads but is not available for boot volumes. Higher Performance is for high I/O workloads, while Ultra High Performance is for the most demanding workloads and is only available for block volumes. Each level has specific IOPS, throughput, and VPU cost characteristics. Choose the performance level that best matches your workload requirements.

# 7. Dynamic performance scaling


## Lesson Overview
This lesson covers **Block Volume dynamic performance scaling with autotuning** in Oracle Cloud Infrastructure (OCI). This feature enables you to configure volumes so that the service automatically adjusts the performance level to optimize performance. You will learn about the two types of autotuning: performance-based and detached-volume.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what dynamic performance scaling with autotuning is.
- Differentiate between performance-based autotuning and detached-volume autotuning.
- Describe how to configure each autotuning type.
- Identify the metrics Block Volume uses to determine performance adjustments.
- Explain the behavior when autotuning is turned off.

---

## What Is Dynamic Performance Scaling with Autotuning?
Block Volume provides **dynamic performance scaling with autotuning**. This feature enables you to configure your volumes so that the service can **adjust the performance level automatically** to optimize performance.

There are two types of dynamic performance scaling with autotuning:

1. **Performance-Based Autotuning**
2. **Detached-Volume Autotuning**

---

## 1. Performance-Based Autotuning

### How It Works
When this option is enabled, Block Volume adjusts the volume's performance between the levels you specify, based on the **monitored performance** for the volume.

### Configuration Settings
When you enable performance-based autotune, you specify:

| Setting | Description |
|---|---|
| Default VPUs per GB | The lowest performance level the volume will be adjusted to when attached to an instance. |
| Maximum VPUs per GB | The maximum performance level the volume will be adjusted to. |

### Important Rules
- The **default VPUs per GB** cannot be set to either **zero** or **120**.
- The **maximum VPUs per GB** must be at least **10 VPUs per GB higher** than the default VPUs per GB.
- When you turn off performance-based autotuning, the volume's performance changes back to the **default VPUs per GB** setting.

### Metrics Used for Monitoring
Block Volume monitors the volume's performance using the following metrics:

| Metric | Description |
|---|---|
| Volume Throttled Operations | Total sum of all I/O operations throttled during a given time interval. |
| Volume Guaranteed VPUs per GB | The guaranteed VPUs per GB for the volume. |
| Volume Guaranteed IOPS | The guaranteed IOPS for the volume. |
| Volume Guaranteed Throughput | The guaranteed throughput for the volume. |

These metrics help the service determine the load on the Block Volume and decide whether the performance level needs to be adjusted.

---

## 2. Detached-Volume Autotuning

### How It Works
When this option is enabled, Block Volume adjusts the volume's performance level based on whether the volume is **attached or detached** from an instance.

### Behavior
| Volume State | Performance Adjustment |
|---|---|
| Detached | Performance level is automatically changed to **Lower Cost**, which means **zero VPUs per GB** for both block volumes and boot volumes. |
| Reattached | Performance is automatically adjusted back to the **previous setting** (default VPUs per GB). |

### Interaction with Performance-Based Autotuning
If performance-based dynamic scaling with autotuning is also enabled, it will take effect when the volume is reattached to further dynamically scale performance as needed by workloads using the volume.

---

## Comparison of Autotuning Types

| Feature | Performance-Based Autotuning | Detached-Volume Autotuning |
|---|---|---|
| Trigger | Monitored performance metrics | Volume attachment state (attached/detached) |
| Configuration | Default VPUs per GB and Maximum VPUs per GB | No additional configuration |
| Behavior When Detached | Not applicable | Performance changes to Lower Cost (0 VPUs per GB) |
| Behavior When Reattached | Adjusts between default and maximum based on load | Returns to previous setting (default VPUs per GB) |
| Key Rules | Default cannot be 0 or 120; maximum must be at least 10 VPUs higher than default | None |

---

## Knowledge Check

1. What is dynamic performance scaling with autotuning?  
   **Answer:** A feature that enables Block Volume to automatically adjust the performance level of a volume to optimize performance.

2. What are the two types of dynamic performance scaling with autotuning?  
   **Answer:** Performance-based autotuning and detached-volume autotuning.

3. How does performance-based autotuning work?  
   **Answer:** It adjusts the volume's performance between specified levels based on monitored performance for the volume.

4. What two settings do you specify when enabling performance-based autotune?  
   **Answer:** Default VPUs per GB and maximum VPUs per GB.

5. What is the default VPUs per GB setting?  
   **Answer:** The lowest performance level the volume will be adjusted to when attached to an instance.

6. What is the maximum VPUs per GB setting?  
   **Answer:** The maximum performance level the volume will be adjusted to.

7. What are the rules for setting default VPUs per GB?  
   **Answer:** It cannot be set to zero or 120.

8. What is the rule for setting maximum VPUs per GB?  
   **Answer:** It must be at least 10 VPUs per GB higher than the default VPUs per GB.

9. What happens when you turn off performance-based autotuning?  
   **Answer:** The volume's performance changes back to the default VPUs per GB setting.

10. What metrics does Block Volume use to monitor volume performance?  
    **Answer:** Volume throttled operations, volume guaranteed VPUs per GB, volume guaranteed IOPS, and volume guaranteed throughput.

11. How does detached-volume autotuning work?  
    **Answer:** It adjusts the volume's performance level based on whether the volume is attached or detached from an instance.

12. What happens when a volume is detached with detached-volume autotuning enabled?  
    **Answer:** The performance level is automatically changed to Lower Cost (zero VPUs per GB) for both block volumes and boot volumes.

13. What happens when a detached volume is reattached?  
    **Answer:** Performance is adjusted back to the performance level specified by the default VPUs per GB setting.

14. What happens if performance-based autotuning is also enabled when the volume is reattached?  
    **Answer:** It takes effect to further dynamically scale performance as needed by workloads.

15. Which autotuning type requires no additional configuration?  
    **Answer:** Detached-volume autotuning.

---

## Summary
Block Volume dynamic performance scaling with autotuning allows OCI to automatically adjust volume performance. There are two types:

- **Performance-Based Autotuning**: Adjusts performance between default and maximum VPU levels based on monitored metrics such as throttled operations, guaranteed VPUs, IOPS, and throughput. Default VPUs cannot be 0 or 120, and maximum must be at least 10 VPUs higher than default.
- **Detached-Volume Autotuning**: Adjusts performance to Lower Cost (0 VPUs per GB) when the volume is detached and returns to the previous setting when reattached.

If both are enabled, performance-based autotuning takes over when the volume is reattached. When performance-based autotuning is turned off, the volume reverts to the default VPUs per GB setting. This feature helps optimize performance and cost based on actual workload demands and volume attachment state.

