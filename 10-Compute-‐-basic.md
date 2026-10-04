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
# 4. Import Export and BYOI
# 5. Compute Shapes
# 6. GPU Shapes
# 7. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 8. Capacity Types Preemptible Instances
# 9. Capacity Types Capacity Reservations
# 10. Capacity Types Dedicated VM Host
# 11. Dedicated VM Host
