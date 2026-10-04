# 1. Module Overview
# 2. Overview of Compute Service
# 3. Platform and Custom Images
# 4. Import Export and BYOI
# 5. Compute Shapes
# 6. GPU Shapes
# 7. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 8. Capacity Types Preemptible Instances
# 9. Capacity Types Capacity Reservations
# 10. Capacity Types Dedicated VM Host
# 11. Dedicated VM Host

---

.\
.\
.\
.\
.

---

# 1. Module Overview

# 2. Overview of Compute Service

In OCI, an **image** is the template used when you create a compute instance. When you launch an instance, you must choose both a **shape** (CPU, memory, hardware profile) and an **image** (operating system and preinstalled software). You can think of the image as a template for the instance’s virtual hard drive.

### Image sources in OCI

1. **Platform images**  
   Pre-built operating systems provided by Oracle for OCI. Examples include:
   - Oracle Linux
   - Ubuntu
   - CentOS
   - Microsoft Windows
   - Oracle Autonomous Linux  
   The full list is in the OCI documentation.

2. **Oracle images**  
   Oracle Enterprise images and Oracle solutions that are enabled for OCI.

3. **Custom images**  
   Images you create from existing OCI instances. They capture the instance’s configuration, customization, and installed software. This is useful for:
   - Standardizing deployments
   - Creating backups
   - Scaling identical instances
   - Preserving a configured environment

4. **Partner images**  
   Trusted third-party images published in the OCI Marketplace by Oracle partners.

5. **Imported custom images / Bring Your Own Image (BYOI)**  
   You can import your own operating system images into OCI as long as the underlying hardware supports it.  
   - Maximum importable image size: **400 GB**.

### Important details about custom images

- When you create an image from a **running instance**, the instance shuts down and remains unavailable for several minutes. It restarts automatically when the image creation process finishes.
- Instances launched from that custom image will include the same customizations, configuration, and software that were present when the image was created.
- For **Windows custom images**, there are two types:
  - **Generalized images**: cleaned of instance-specific information, so they are suitable for reuse and deployment.
  - **Specialized images**: point-in-time snapshots of the boot disk of a running instance. These are useful mainly for backups.
    - Note: the file says “good disk,” but this likely means **boot disk**.

# 3. Platform and Custom Images

This transcription is a short lesson about **images in Oracle Cloud Infrastructure (OCI)** — specifically **platform images** and **custom images**.

Here’s what it explains:

### 1. What an instance image is
When you create a compute instance in OCI, you must choose:
- a **shape** — the hardware profile, such as CPU and memory
- an **image** — the operating system and other software

An image is basically a **template of a virtual hard drive**. It defines what OS and software the instance starts with.

### 2. Sources of images in OCI
The lesson lists several image sources:

- **Platform images** — pre-built operating systems provided by Oracle for OCI. Examples include:
  - Oracle Linux
  - Ubuntu
  - CentOS
  - Microsoft Windows
  - Oracle Autonomous Linux

- **Oracle images** — Oracle Enterprise images and Oracle solutions enabled for OCI.

- **Custom images** — images you create from existing OCI instances. These capture the configuration, customization, and installed software of that instance.

- **Partner images** — trusted third-party images published in the OCI Marketplace by Oracle partners.

- **Imported custom images / Bring Your Own Image (BYOI)** — you can import your own OS images into OCI, as long as the underlying hardware supports it.

### 3. Important details about custom images
When you create a custom image from a **running instance**:
- The instance **shuts down**
- It remains unavailable for several minutes
- It restarts automatically when the image creation process finishes

Instances launched from that custom image will include the same:
- customization
- configuration
- installed software

### 4. Bring Your Own Image limitation
You can import your own operating system images into OCI, but there are limits. For example:
- The **maximum image size that can be imported is 400 GB**.

### 5. Windows custom images
For Windows, there are two types of custom images:

- **Generalized images** — cleaned of instance-specific information, so they are suitable for reuse and deployment.
- **Specialized images** — point-in-time snapshots of the boot disk of a running instance. These are useful for creating backups.

Note: the transcript says “good disk,” but that is likely a transcription error for **boot disk**.



# 4. Import Export and BYOI

This transcription is a lesson about **OCI image import/export** and the **Bring Your Own Image (BYOI)** feature.

### 1. Image import/export

You can use image import/export to share **custom images across tenancies and regions**. When you replicate an image to another region, OCI uses **Object Storage** as the transfer mechanism.

When importing an image, you can choose a **launch mode** depending on where the image came from and what drivers it supports:

- **Emulation mode**  
  Use this for virtual machines that do **not** support paravirtualized drivers. These are typically older on-premises physical or virtual machines created outside OCI.

- **Paravirtualized mode**  
  Use this for virtual machines that **do** support paravirtualized drivers, but were created outside OCI.

- **Native mode**  
  Use this for images that were originally **exported from OCI**.

### 2. Steps to replicate an image across regions

To copy a custom image from one region to another:

1. **Export** the image to an Object Storage bucket in the **same region** as the image.
2. **Copy** the image to an Object Storage bucket in the **destination region**.
3. Get the **URL path** to the image object.
4. **Import** the image in the destination region.

So Object Storage acts as the middle step for moving images between regions.

### 3. Bring Your Own Image (BYOI)

BYOI lets you take virtual machines from your existing virtualization environment and import them directly into OCI as **custom images**.

Supported image formats include:

- **qcow2**
- **VMDK**

After importing the image, you can create an OCI instance from that custom image.

BYOI is useful because it:

- Helps with **virtual machine cloud migration** projects
- Supports both **old and new operating systems**
- Encourages **experimentation**
- Increases **infrastructure flexibility**

However, you must comply with all **licensing requirements** for the operating systems and software you import.


# 5. Compute Shapes

This transcription is a lesson about **compute shapes in Oracle Cloud Infrastructure (OCI)**.

### What a shape is
A **shape** is a template that defines the resources allocated to an instance, such as:
- number of **OCPUs** (Oracle CPUs)
- amount of **memory**
- other resources like network capacity

Compute shapes are available with:
- **AMD processors**
- **Intel processors**
- **ARM-based processors**

### Two main types of shapes

#### 1. Fixed shapes
- You **cannot customize** the number of OCPUs or the amount of memory.
- You can use a fixed shape to create either:
  - a **bare metal instance**
  - a **virtual machine (VM) instance**

#### 2. Flexible shapes
- You **can customize** the number of OCPUs and the amount of memory.
- You can only create a **virtual machine instance** using flexible shapes.
- The maximum OCPUs and memory depend on the processor type.
- Network bandwidth and the number of vNICs scale proportionally with the number of OCPUs.
- You can customize resources when launching or resizing a VM.

### Benefit of flexible shapes
Flexible shapes let you build VMs that match your workload. This helps you:
- optimize performance
- minimize cost

### Example from the lesson
The example uses **VM.Standard3.Flex**, a flexible shape.
- OCPUs can be customized from **1 to 32**.
- Maximum memory is **64 GB per OCPU**.
- If you select **4 OCPUs**, the maximum memory you can select is:
  - 4 × 64 GB = **256 GB**

So you can choose fewer resources than the maximum, but not more.

# 6. GPU Shapes

This transcription is a lesson about **Compute GPU shapes in Oracle Cloud Infrastructure (OCI)**.

### What GPU shapes are
**GPU shapes** are compute shapes designed for **hardware-accelerated workloads**. They combine CPUs with NVIDIA GPUs to speed up tasks that would be slow on a standard CPU-only instance.

### What “hardware acceleration” means
Hardware acceleration is when an application **offloads certain tasks to specialized hardware** instead of doing everything on the CPU. The purpose is to **accelerate those tasks** and improve performance.

### GPU models mentioned
OCI offers bare metal and virtual machine instances powered by NVIDIA GPUs. Examples include:

- **A100**
- **A10**
- **V100**
- **P100**

For **VM GPU shapes**, you can choose from NVIDIA **Ampere**, **Volta**, and **Pascal** GPU generations.

### Common use cases
GPU shapes are useful for:

- Mainstream **graphics and video** workloads
- Demanding **AI training**
- **High performance computing (HPC)** workloads
- Other GPU-accelerated applications

### Networking and clustering
Oracle provides **ultra-low latency cluster networking** based on **RDMA**. This delivers **microsecond-level latency**. It allows customers to host **more than 500 GPUs in a cluster** without compromising performance.

Some **bare metal GPU shapes** also support **cluster networking**, which is important for large-scale distributed workloads.

### Instance options
You can choose GPU shapes as:

- **Virtual machine (VM) instances** — with NVIDIA Ampere, Volta, or Pascal GPUs
- **Bare metal instances** — some of which support cluster networking

GPU shapes generally include:

- **Intel or AMD CPUs**
- **NVIDIA graphics processors**

# 7. Bare Metal vs Virtual Machine vs Dedicated Hosts

This transcription is a lesson about three compute deployment options in Oracle Cloud Infrastructure (OCI):

### 1. Bare metal instances
- You get **direct access to the underlying physical hardware**.
- It is a **dedicated physical server** for your use.
- Provides **highest performance** and **strong isolation**.
- Best for:
  - Workloads that are **not virtualized**
  - **Performance-intensive** workloads
  - **Bring Your Own License (BYOL)** scenarios
  - Workloads that require a **specific hypervisor**

### 2. Virtual machine (VM) instances
- VMs run **on top of bare metal hardware**.
- A **hypervisor** sits on the bare metal server and virtualizes it into smaller VMs.
- Multiple VMs can share the same physical hardware.
- Ideal for applications that **do not need the full performance and resources of an entire physical machine**.
- More flexible and generally more cost-efficient for ordinary workloads.

### 3. Dedicated hosts
- A dedicated host is a way to combine the benefits of bare metal and VMs.
- You get a **physical server dedicated to a single customer/tenant**.
- You can run **multiple VMs on that dedicated bare metal host**.
- Helps meet **compliance and regulatory requirements** for isolation.
- Useful when you cannot use **shared infrastructure**.

### Quick comparison

| Option | What you get | Isolation | Best for |
|---|---|---|---|
| Bare metal | Entire physical server | Strongest | High performance, BYOL, custom hypervisor |
| VM | Virtualized slice of hardware | Shared / less isolated | General applications, flexibility |
| Dedicated host | Dedicated physical server for your VMs | Strong tenant isolation | Compliance, regulatory, isolation needs |

# 8. Capacity Types Preemptible Instances

This transcription is a lesson about **preemptible instances** in Oracle Cloud Infrastructure (OCI).

Preemptible instances are a low-cost option for short-term, interruptible workloads. They offer a 50% discount, but OCI can terminate them at any time. They have several restrictions — no bare metal, no instance pools, no shape changes after launch, and no conversion to on-demand — so they are best for batch or temporary jobs rather than critical long-running services.

### What preemptible instances are
Preemptible instances are almost the same as **on-demand instances**, with one major difference:

- If OCI needs the compute capacity elsewhere, it can **terminate** the preemptible instance.

They run on **unused on-demand capacity**, which lets OCI offer them at a **50% discount** compared to on-demand instances.

### Key characteristics
- Can be terminated by OCI at any time.
- Not suitable for **long-running workloads**.
- Designed for **short-term usage**.
- Pricing is simple: always **50% cheaper** than on-demand rates.
- OCI can reclaim the capacity if demand for on-demand instances increases.

### Restrictions and limitations
When using preemptible instances:
- When editing the instance, you can only change the **name**.
- You **cannot change the shape** after launch.
- You **cannot convert** a preemptible instance into an on-demand instance.
- **Bare metal instances** are not supported.
- You **cannot use preemptible instances** to create **instance configurations**.
- Preemptible instances **cannot be used in instance pools**.

### Termination notice
OCI sends a **termination notice through the Event Service** before terminating a preemptible instance.

- The **instance preemption action event** is limited to **30 seconds** before termination begins.
- This gives you a short window to react, but you should design workloads to handle sudden termination.

### Common use case
A good use case is **batch jobs**, such as:
- Video encoding
- Other short-term, fault-tolerant processing tasks

These workloads can often be restarted or retried if the instance is terminated.

### How to create one
Preemptible instances use the same management experience as on-demand instances.

In the OCI Console:
1. Go to the **placement** section.
2. Under **capacity type**, select **preemptible capacity** instead of **on-demand capacity**.

# 9. Capacity Types Capacity Reservations

This transcription is a lesson about **capacity reservations** in Oracle Cloud Infrastructure (OCI).

Capacity reservations let you guarantee compute capacity in advance for planned or unexpected needs. They are availability-domain-specific, cannot be moved or shared across ADs or tenancies, and cannot be used with dedicated VM hosts. You pay for reserved capacity even when it is unused, but you can delete the reservation at any time to stop paying. They are best for migrations, failover planning, seasonal workloads, and protecting against capacity shortages.

### What a capacity reservation is
A **capacity reservation** lets you reserve compute capacity in advance. You then create instances against that reservation. When those instances are terminated, the capacity is returned to the reservation, so it can be used again.

The main purpose is to give you **assurance that the capacity you need will be available** when you need it.

### Key characteristics
- You can reserve as little or as much capacity as you need.
- There are **no size or time constraints**.
- You can delete the reservation at any time to stop paying for it.
- However, reserved capacity **incurs charges even when unused**.
- According to the transcript, unused reserved capacity is billed at **85%**, while instances created against the reservation are billed at **100%**.  
  Note: the transcript says “built,” but this is likely a transcription error for **billed**.

### Configuration
When you create a capacity reservation, you specify:
- The **availability domain** where you want the capacity reserved.
- The **capacity configuration**, such as the shape and number of instances.

Example from the lesson:
- Availability domain 1
- One `VM.Standard.E3.Flex`
- Used capacity initially 0

### When capacity reservations are useful
They help in scenarios such as:
- **Large migrations** or new project launches with big capacity needs.
- Ensuring capacity is available when you need to **fail over to a secondary location**.
- Handling **maintenance or seasonal adjustments** that change your usage.
- Reserving capacity as a **buffer for unexpected workload spikes**.

### Limitations and important rules
- Capacity reservations are tied to a specific **availability domain**.
- They **cannot be shared between availability domains**.
- They **cannot be moved** from one availability domain to another.
- They **cannot be moved** from one tenancy to another.
- They **cannot be used with the dedicated virtual machine host feature**.
- Capacity is allocated when the reservation is created.
- If there is not enough capacity to fulfill the whole request, OCI creates the reservation with as many instances as possible.  
  Example: if you request 20 instances but only 10 are available, the reservation is created with 10.
- The instance shape is limited to the shape defined in the reservation’s configuration.



# 10. Capacity Types Dedicated VM Host

This transcription is a lesson about the **dedicated virtual machine host (DVH) capacity type** in Oracle Cloud Infrastructure (OCI).

A **dedicated virtual machine host** gives you a single-tenant physical server for running OCI VM instances. You pay for the host itself, not for each VM’s compute. It is useful for isolation, compliance, and host-based licensing. However, it has important limitations, including no support for autoscaling, capacity reservations, instance pools, burstable instances, and remote migration.

### What a dedicated virtual machine host is

A **dedicated virtual machine host** is a physical server dedicated to a **single tenant**. You can run compute VM instances on it, and those VMs are **not shared with other customers**.

Key billing point:
- You are billed for the **dedicated VM host** as soon as you create it.
- You are **not billed for the individual VM instances** you place on that host.

### How capacity is determined
When you create a dedicated VM host, you choose a **shape** for the host. That shape determines:
- how much capacity is available
- what type of VM instances can be launched on the host

Some OCPUs are reserved for **virtual machine management**, so there is a difference between:
- **billed OCPUs** — the number you pay for
- **usable/available OCPUs** — the number actually available for your VMs

### Use cases
Dedicated VM hosts are useful when you need:

1. **Compliance and regulatory isolation**  
   Because you are not using shared infrastructure, you can meet strict isolation requirements.

2. **Host-based licensing requirements**  
   Some software licenses require you to license an entire physical server. A dedicated host fits that model.

### Example shapes and capacity
The lesson gives examples:

- **DVH.Standard3.64**
  - 60 usable OCPUs
  - 960 GB usable memory

- **DVH.Standard2.52**
  - Supports `VM.Standard2` series instances

The usable OCPUs and usable memory depend on the host shape you choose. The supported VM shapes also depend on the host shape.

### Limitations
Most compute features for VM instances are supported on dedicated VM hosts, but the following are **not supported**:

- Autoscaling
- Capacity reservations
- Instance configurations
- Instance pools
- Burstable instances
- Remote migration

So if your design depends on any of those features, a dedicated VM host may not be suitable.

# 11. Dedicated VM Host
