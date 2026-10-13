# 1. Burstable Instances
# 2. Compute Vertical Scaling
# 3. Compute AutoScaling
# 4. Oracle Cloud Agent
# 5. Oracle OS Management Hub
# 6. OS Management Hub - Workflow
# 7. OS Management Hub - Components
# 8. OS Management Hub for OCI Instances
# 9. Run Command
# 10. Instance Console Connection
# 11. Infrastructure Maintenance
# 12. Shielded Instances
# 13. Confidential Computing

---

.\
.\
.\
.\
.

---

# 1. Burstable Instances

Burstable instances are a cost-effective virtual machine option for workloads with low average CPU usage and occasional spikes. They provide a guaranteed baseline of CPU performance—either 12.5% or 50% of each core—and allow bursting above that baseline when the host has available resources. However, bursting is not guaranteed and depends on the instance's average CPU usage over the past 24 hours. Memory does not burst, only CPU. Supported shapes include VM.Standard3.Flex, VM.Standard.E3.Flex, and VM.Standard.F4.Flex. Creating a burstable instance involves selecting a supported shape, specifying the OCPU count, enabling the burstable option, and setting the baseline. Pricing is based solely on the baseline OCPU, making burstable instances an economical choice for microservices, dev/test environments, CI/CD tools, static websites, and monitoring systems.

## 1.1 Introduction

In this lesson, we explore the concept of **burstable instances**—a type of virtual machine instance designed to provide flexibility and cost savings for workloads with variable CPU demands.

---

## 1.2 What Are Burstable Instances?

A **burstable instance** is a virtual machine instance that offers a **baseline level of CPU performance** with the ability to **burst to a higher level** when needed to support occasional spikes in usage. These instances are ideal for scenarios where the instance is typically idle or has low CPU utilization, with only occasional increases in demand.

---

## 1.3 Key Characteristics

- **Cost-Effective**: Burstable instances cost less than regular instances with the same total OCPU count.
- **Baseline CPU Utilization**: When creating a burstable instance, you specify:
  - The **total OCPU count**
  - The **baseline CPU utilization**, which is a fraction of each CPU core—either **12.5%** or **50%**
- **Minimum Guaranteed CPUs**: The baseline represents the minimum CPU resources that can be used constantly.
- **No Burst Guarantee**: If the physical host is oversubscribed, there is no guarantee that the instance will be able to burst.

---

## 1.4 When Can Bursting Occur?

The system allows bursting **only if** the average CPU utilization for the instance has been **below the baseline over the last 24 hours**.

> **Important**: Memory does **not** burst—only CPU does.

---

## 1.5 Supported Shapes

Not all shapes support burstable instances. Supported shapes include:

- `VM.Standard3.Flex`
- `VM.Standard.E3.Flex`
- `VM.Standard.F4.Flex`

---

## 1.6 Use Cases

Burstable instances are well-suited for:

- Microservices
- Development and test environments
- CI/CD tools
- Static websites
- Monitoring systems

These workloads typically run at a fraction of CPU capacity most of the time and can burst to full CPUs for limited periods.

---

## 1.7 Creating a Burstable Instance

The process is similar to creating an on-demand instance, with a few key differences:

1. **Change the shape** to one of the supported burstable shapes.
2. **Specify the number of OCPUs** (maximum CPU count).
3. **Select the burstable option**.
4. **Set the baseline** (e.g., 12.5% or 50%).

---

## 1.8 Pricing

Pricing for burstable instances is based on the **baseline OCPU**. Even if your instance bursts above the baseline, you still pay only for the baseline OCPU.

---

# 2. Compute Vertical Scaling

Compute vertical scaling—also known as scaling up or scaling down—allows you to change the shape of a virtual machine instance to add or remove resources without rebuilding instances or redeploying applications. Scaling up increases performance, while scaling down saves costs. When performing vertical scaling, the instance's public and private IP addresses, volume attachments, and VNIC attachments remain unchanged. However, the number of OCPUs, memory, network bandwidth, and maximum number of VNICs are all affected. The target shape you can select depends on the current shape series and image, and if the instance is running during the change, it will be rebooted. You can automate vertical scaling by using the monitoring service to trigger alarms that call functions to adjust the shape as needed. Just remember: scaling a virtual machine will always cause a reboot.

## 2.1 Introduction

In this lesson, we explore **compute vertical scaling**—the process of adding or removing resources from an instance to meet changing demand. This is also commonly referred to as **scaling up** and **scaling down**.

---

## 2.2 What Is Vertical Scaling?

**Vertical scaling** means you add additional resources to an instance so that it meets demand. It allows you to change the **shape** of a virtual machine instance **without having to rebuild your instances or redeploy your applications**.

There are two directions you can scale:

- **Scale Up**: Increases performance by adding more resources.
- **Scale Down**: Helps you save costs by reducing resources.

As shown in the screenshot, there is an option to **edit the shape** of your instance.

---

## 2.3 Shape Selection Considerations

When changing the shape of an instance, keep in mind:

- The **shape series** and **image** of the original shape determine which shapes you can select as the target for the new shape.

---

## 2.4 What Stays the Same?

When you perform vertical scaling, the following remain **unchanged**:

- **IP address** of the instance (both public and private)
- **Volume attachments**
- **VNIC attachments**

---

## 2.5 What Changes?

When a vertical scaling operation is performed, the following are **affected**:

- **Number of OCPUs**
- **Memory**
- **Network bandwidth**
- **Maximum number of VNICs**

> **Note**: If the instance is running when you change the shape, it is **rebooted** as part of the change shape operation.

---

## 2.6 Automation Possibility

You can use the **monitoring service** to monitor metrics and **raise an alarm** when a particular metric is met. The alarm notification can then **call a function** to adjust the shape of the virtual machine as needed—allowing you to **automate** the vertical scaling process.

---

## 2.7 Important Callouts

1. **Automation**: Monitoring + alarms + functions can automate shape adjustments.
2. **Reboot Required**: Scaling a virtual machine will cause a **reboot**.

---

# 3. Compute AutoScaling

Compute autoscaling relies on two key constructs: **instance configurations** (templates defining instance settings) and **instance pools** (groups of instances managed together within a region). An instance configuration can be created from an existing instance or defined manually, and it excludes block volume contents. An instance pool can have only one instance configuration but can be used across multiple pools, and its size can be adjusted manually or automatically. Autoscaling can be **metric-based** (triggered by performance thresholds) or **schedule-based** (triggered at specific times). To configure autoscaling, you create an instance configuration, create an instance pool from it, configure the pool (size, instances, load balancers), and define an autoscaling policy. For example, a pool with an initial size of 2, a minimum of 1, and a maximum of 4 can scale out by adding 2 instances when CPU or memory utilization exceeds 70%, and scale in by removing 2 instances when utilization drops below 70%. This ensures consistent performance during high demand while reducing costs during low demand.

## 3.1 Introduction

In this lesson, we discuss **compute autoscaling**—the ability to automatically adjust the number of compute instances in a pool based on demand. We will explore the key constructs involved, the types of autoscaling policies, and the steps to configure autoscaling.

---

## 3.2 Key Constructs

### 1. Instance Configuration

An **instance configuration** is a **template** that defines the settings to use when creating compute instances.

- You can use an instance configuration to create **one or more instances** in an **instance pool**.
- You can also use it to create **individual instances**.
- **Important**: It does **not** include the contents of any block volumes attached to the instance.

You have the option to:
- Launch an instance from the instance configuration.
- Create an instance pool from the instance configuration.

> **Note**: To modify an existing instance configuration, you must **create a new instance configuration** with the desired settings.

When creating an instance configuration, you can either:
- Use an **existing compute instance** as a template, or
- Provide a **list of configuration settings**.

The instance configuration typically contains:
- Operating system image
- Metadata
- Shape
- VNICs
- Storage
- Subnet information

---

### 2. Instance Pool

**Instance pools** allow you to create and manage **multiple compute instances within the same region as a group**.

Key points:
- You can use the **same instance configuration** for multiple instance pools.
- However, an instance pool can have **only one instance configuration** associated with it.
- After creating an instance pool, you can:
  - Update the **size** of the pool
  - **Add or remove** existing instances from the pool
  - **Attach or detach** load balancers
- You can adjust the number of instances running in the pool using either **metrics** or a **schedule**.

Instances in a pool can be:
- Deployed in **different availability domains**
- Placed **behind a load balancer**

> The whole point of grouping multiple instances together is to **manage them as a group**.

---

## 3.3 Types of Autoscaling Policies

### 1. Metric-Based Autoscaling

An autoscaling action triggered when a **performance metric meets or exceeds a threshold**.

**Benefits**:
- Provides **consistent performance** for end users during periods of high demand.
- Helps **reduce costs** during periods of low demand.

### 2. Schedule-Based Autoscaling

An autoscaling event that takes place at **specific times that you schedule**.

---

## 3.4 Steps to Configure Autoscaling

1. **Create the instance configuration**.
2. **Create the instance pool** from the instance configuration.
3. **Configure the instance pool**:
   - Update the size of the pool
   - Add or remove existing instances
   - Attach or detach the load balancer
4. **Define a policy or rule** using autoscaling configuration.

---

## 3.5 Example Architecture

Consider the following setup:

- **Initial pool size**: 2 instances
- **Scaling rule**:
  - Add **2 instances** if CPU or memory utilization is **greater than 70%**
  - Remove **2 instances** if utilization is **below 70%**
- **Minimum size**: 1 instance
- **Maximum size**: 4 instances

When a **scale-out event** happens, two instances are added to the pool, scaling it from **2 to 4 instances**.

---

# 4. Oracle Cloud Agent
# 5. Oracle OS Management Hub
# 6. OS Management Hub - Workflow
# 7. OS Management Hub - Components
# 8. OS Management Hub for OCI Instances
# 9. Run Command
# 10. Instance Console Connection
# 11. Infrastructure Maintenance
# 12. Shielded Instances
# 13. Confidential Computing
