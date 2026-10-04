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
# 5. Compute Shapes
# 6. GPU Shapes
# 7. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 8. Capacity Types Preemptible Instances
# 9. Capacity Types Capacity Reservations
# 10. Capacity Types Dedicated VM Host
# 11. Dedicated VM Host
