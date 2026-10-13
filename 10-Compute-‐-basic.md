# 1. Compute Service
# 2. Platform and Custom Images
# 3. Import Export and BYOI
# 4. Compute Shapes
# 5. GPU Shapes
# 6. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 7. Capacity Types Preemptible Instances
# 8. Capacity Types Capacity Reservations
# 9. Capacity Types Dedicated VM Host
# 10. Dedicated VM Host

---

.\
.\
.\
.\
.

---

# 1. Compute Service

The OCI Compute Service is a foundational offering that enables you to provision and manage compute hosts called instances. It provides a range of shapes—templates defining OCPUs, memory, and other resources—to suit different compute and application needs. OCI offers both bare metal instances, which give you dedicated physical server access, and virtual machine instances, which run as independent environments on shared physical hardware. A key operational detail to remember is that any changes made to an instance's local drives are lost upon termination, while changes saved to attached volumes are retained. Understanding these fundamentals is essential for effectively using OCI Compute Service in your cloud environment.

## 1.1 Introduction

Welcome to this lesson on the **OCI Compute Service**. My name is Samvit Mishra, and I'm a senior principal training lead. In this lesson, we'll explore what the Compute Service is, how it works, and the key concepts you need to understand.

---

## 1.2 What is OCI Compute Service?

The **OCI Compute Service** allows you to **provision and manage compute hosts**, which are also known as **instances**. It serves as a **foundation for other OCI services**, meaning many other cloud services build on top of the compute layer.

---

## 1.3 Understanding Shapes

OCI offers a **variety of shapes** designed to meet a wide range of compute and application requirements. But what exactly is a shape?

> A **shape** is a template that defines:
> - The number of **OCPUs** (Oracle CPUs)
> - The amount of **memory**
> - Other **resources** allocated to an instance

In other words, when you choose a shape, you're deciding how much compute power and memory your instance will have.

---

## 1.4 Types of Compute Instances

OCI Compute Service offers two main types of instances:

### 1. Bare Metal Instances
- Provide **dedicated physical server access**
- You get the entire physical machine to yourself

### 2. Virtual Machine (VM) Instances
- An **independent computing environment** that runs on top of physical bare metal hardware
- Multiple VMs can share the same underlying hardware

---

## 1.5 Important: Data Persistence

There's a critical distinction to remember when working with instances:

| Storage Type | Behavior on Instance Termination |
|--------------|--------------------------------|
| **Local drives** | Changes are **lost** when the instance is terminated |
| **Attached volumes** | Changes are **retained** when the instance is terminated |

This means you should always save important data to attached volumes if you want it to persist beyond the life of the instance.

---

# 2. Platform and Custom Images




In this lesson, we covered the essentials of platform and custom images in OCI. When creating a compute instance, you must specify both a shape and an image—the image acts as a template for the virtual hard drive, determining the operating system and software. OCI offers multiple image sources: platform images (pre-built operating systems like Oracle Linux, Ubuntu, CentOS, Windows, and Oracle Autonomous Linux), Oracle images (enterprise solutions), custom images (created from existing OCI instances), partner images (third-party images from the Marketplace), and bring-your-own-image (importing your own OS versions, with a 400 GB maximum size limit). When creating a custom image from a running instance, the instance shuts down temporarily and restarts once complete, and any instances launched from that image will inherit the captured customizations. For Windows custom images, you can choose between generalized images (cleaned of instance-specific data) and specialized images (point-in-time snapshots useful for backups). Understanding these image types and their behaviors is essential for efficiently deploying and managing compute instances in OCI.

## 2.1 Introduction

Welcome to this lesson on **platform and custom images**. In this lesson, we'll explore how images work in Oracle Cloud Infrastructure, the different sources of images available to you, and some important considerations when working with custom images. Let's get started.

---

## 2.2 What is an Instance Image?

When you create a compute instance, you need to specify two things:

1. **Shape** – defines the compute resources (OCPUs, memory, etc.)
2. **Image** – determines the **operating system and other software** for an instance

You can think of an image as a **template of a virtual hard drive**. It provides the foundational software environment that your instance will run on.

---

## 2.3 Image Sources

OCI provides several sources for images. Let's look at each one:

### 1. Platform Images
- **Pre-built operating systems** for Oracle Cloud Infrastructure
- Provided directly by Oracle

### 2. Oracle Images
- **Oracle Enterprise images and solutions** enabled for OCI

### 3. Custom Images
- Created from **existing instances running in OCI**
- Capture your own configurations and software

### 4. Partner Images
- **Trusted third-party images** published in the Marketplace by Oracle partners

### 5. Bring Your Own Image (BYOI)
- Using the custom image feature, you can **import custom images** into the OCI environment
- Allows you to bring your own versions of operating systems to the cloud

---

## 2.4 Platform Images: Examples

Oracle provides several pre-built operating systems for OCI, including:

- **Oracle Linux**
- **Ubuntu**
- **CentOS**
- **Microsoft Windows**
- **Oracle Autonomous Linux**

> For a detailed list, visit the OCI documentation.

---

## 2.5 Custom Images: Key Details

### Creating a Custom Image from a Running Instance
- The instance **shuts down** and remains **unavailable for several minutes**
- The instance **restarts** when the process completes
- Instances launched from your custom image will include the **customization, configuration, and software** installed when you created the image

### Bring Your Own Image (BYOI)
- Enables you to bring your own versions of operating systems to the cloud
- **Requirement:** The underlying hardware must support it
- **Limitation:** The maximum image size that can be imported is **400 GB**

---

## 2.6 Windows Custom Images

When creating a Windows custom image, there is support for two kinds of images:

| Image Type | Description | Use Case |
|------------|-------------|----------|
| **Generalized** | Images that have been cleaned of instance-specific information | Standard deployments |
| **Specialized** | Point-in-time snapshots of the boot disk of a running instance | Creating backups of an instance |

---

# 3. Import Export and BYOI

In this lesson, we explored image import/export and the Bring Your Own Image feature in OCI. Image import/export allows you to share custom images across tenancies and regions, using OCI Object Storage as the mechanism for replication. When importing images, you can choose from three launch modes: emulation mode (for VMs without paravirtualized drivers created outside OCI), paravirtualized mode (for VMs with paravirtualized drivers created outside OCI), and native mode (for images exported from OCI itself). To replicate an image across regions, you export it to a bucket in the source region, copy it to a bucket in the destination region, and then import it using the object's URL path. The Bring Your Own Image feature lets you export VMs from your existing virtualization environment and import them directly into OCI as custom images in either qcow2 or VMDK format, after which you can launch instances from them. BYOI supports cloud migration projects, works with both old and new operating systems, encourages experimentation, and increases infrastructure flexibility—though you must always comply with licensing requirements.

## 3.1 Introduction

Welcome to this lesson on **Import/Export and Bring Your Own Image**. In this lesson, we'll cover how to share custom images across tenancies and regions, the different launch modes available for importing images, the steps to replicate an image across regions, and how the Bring Your Own Image feature works. Let's get started.

---

## 3.2 Image Import/Export

You can **share custom images across tenancies and regions** using image import/export. This is a powerful capability that allows you to distribute your customized images wherever you need them.

### Region Replication and Object Storage

When you **replicate an image across a region**, you leverage **OCI Object Storage** as the transport mechanism. The image is exported to object storage, copied to the destination region's bucket, and then imported there.

---

## 3.3 Launch Modes for Importing Images

Importing an image supports **three different launch modes**. Choosing the right mode depends on where the image came from and what drivers it supports.

| Launch Mode | When to Use It |
|-------------|----------------|
| **Emulation Mode** | For virtual machines that **don't support paravirtualized drivers** and were created **outside of OCI** — such as older on-premises physical or virtual machines |
| **Paravirtualized Mode** | For virtual machines that **support paravirtualized drivers** but were created **outside of the OCI environment** |
| **Native Mode** | For images that were **exported from Oracle Cloud Infrastructure** |

---

## 3.4 Steps to Replicate an Image Across Regions

If you want to replicate an image from one region to another, follow these three steps:

1. **Export** the image to an object storage bucket in the **same region** as the image
2. **Copy** the image to an object storage bucket in the **destination region**
3. **Import** the image in the destination region using the **URL path** to the image object

---

## 3.5 Bring Your Own Image (BYOI)

The **Bring Your Own Image** feature allows you to **export virtual machines from your existing virtualization environment** and **import them directly into OCI as a custom image**.

### Supported Formats

You can import images in either of the following formats:
- **qcow2**
- **VMDK**

Once the image is imported, you can **create an instance from that custom image**.

### Benefits of BYOI

The Bring Your Own Image feature provides several advantages:

- **Enables virtual machine cloud migration projects**
- **Supports both old and new operating systems**
- **Encourages experimentation**
- **Increases infrastructure flexibility**

### Important Note

> You must comply with all **licensing requirements** when using the Bring Your Own Image feature.

---

# 4. Compute Shapes

In this lesson, we covered compute shapes in OCI. A shape is a template that defines the number of OCPUs, amount of memory, and other resources allocated to an instance, and shapes are available with AMD, Intel, and ARM-based processors. There are two categories of shapes: fixed shapes, where you cannot customize OCPUs or memory and can create either bare metal or virtual machine instances; and flexible shapes, where you can customize OCPUs and memory but can only create virtual machine instances. Flexible shapes allow you to adjust resources at launch or when resizing, with network bandwidth and vNIC count scaling proportionately with OCPUs. For example, with the VM.Standard3.Flex shape, you can select 1 to 32 OCPUs with up to 64 GB of memory per CPU—so choosing 4 OCPUs allows up to 256 GB of memory. The key benefit of flexible shapes is the ability to build VMs that match your workload, optimizing performance while minimizing cost.

## 4.1 Introduction

Welcome to this lesson on **compute shapes**. In this lesson, we'll explore what shapes are, the different processor types available, the two main categories of shapes (fixed and flexible), and the benefits of using flexible shapes. Let's get started.

---

## 4.2 What is a Shape?

A **shape** is a template that determines:

- The number of **OCPUs**
- The amount of **memory**
- Other **resources** allocated to an instance

### Processor Types

Compute shapes are available with three processor types:

- **AMD** processors
- **Intel** processors
- **ARM-based** processors

---

## 4.3 Two Options for Shapes

OCI offers two categories of shapes, each with different capabilities.

### 1. Fixed Shapes

- You **cannot customize** the number of OCPUs or the amount of memory
- You can create **either** a **bare metal instance** or a **virtual machine instance** using fixed shapes

### 2. Flexible Shapes

- You **can customize** the number of OCPUs and the amount of memory
- You can **only** create a **virtual machine instance** using flexible shapes
- The maximum number of OCPUs and maximum amount of memory depend on the **processor type**

---

## 4.4 Understanding Flexible Shapes

Flexible shapes give you control over the resources allocated to your VM at launch or when resizing.

### Key Characteristics

- Lets you **customize** the number of OCPUs and amount of memory when **launching or resizing** your VM
- **Network bandwidth** and the **number of vNICs** scale proportionately with the number of OCPUs

### Naming Convention

Flexible shapes follow a naming pattern, for example:

- `VM.Standard.E3.Flex`
- `VM.Standard3.Flex`

---

### Example: VM.Standard3.Flex

Let's walk through a practical example using the flexible shape **VM.Standard3.Flex**:

| Parameter | Range |
|-----------|-------|
| **OCPUs** | 1 to 32 (customizable) |
| **Maximum memory per CPU** | 64 GB |

**Example calculation:**
- If you select **4 OCPUs**, the maximum memory you can select is **256 GB** (4 × 64 GB)

This demonstrates how flexible shapes let you scale memory in proportion to the OCPUs you choose.

---

## 4.5 Benefits of Flexible Shapes

The primary benefit of flexible shapes is:

> You can build VMs that **match your workload**, enabling you to **optimize performance** and **minimize cost**.

Instead of being locked into a fixed resource configuration, you can tailor your instance to precisely fit your application's needs.

---


# 5. GPU Shapes
# 6. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 7. Capacity Types Preemptible Instances
# 8. Capacity Types Capacity Reservations
# 9. Capacity Types Dedicated VM Host
# 10. Dedicated VM Host
