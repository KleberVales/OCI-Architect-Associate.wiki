# 1. Module Overview
# 2. Burstable Instances
# 3. Compute Vertical Scaling
# 4. Compute AutoScaling
# 5. Oracle Cloud Agent
# 6. Oracle OS Management Hub
# 7. OS Management Hub - Workflow
# 8. OS Management Hub - Components
# 9. OS Management Hub for OCI Instances
# 10. Run Command
# 11. Instance Console Connection
# 12. Infrastructure Maintenance
# 13. Shielded Instances
# 14. Confidential Computing

---

.\
.\
.\
.\
.

---

# 1. Module Overview
# 2. Burstable Instances


### Overview

A **burstable instance** is a virtual machine (VM) designed to deliver a baseline level of CPU performance with the ability to temporarily burst to higher CPU performance during periodic workload spikes. They offer a cost-effective solution for environments that do not require continuous full CPU capacity.

---

### Key Concepts & Characteristics

* **Cost Savings:** Burstable instances cost less than standard instances with equivalent CPU counts because billing is calculated based on the **baseline OCPU**, not the peak/burstable performance.
* **Baseline OCPU Options:** When provisioning, you set a baseline utilization per CPU core, typically:
* **12.5%**
* **50%**


* **Guaranteed Minimums:** The baseline provides a guaranteed minimum CPU level available for constant use.
* **Oversubscription Limits:** Bursting is **not guaranteed** if the underlying physical host machine is oversubscribed at the moment extra capacity is needed.
* **Bursting Condition:** The system permits bursting **only if** the instance's average CPU utilization over the previous **24 hours** has remained below its designated baseline.
* **CPU vs. Memory:** **Only CPU bursts**—memory allocations remain fixed and do not burst.

---

### Supported Shapes

Burstable configurations are only available on specific flex shapes, including:

* `VM.Standard3.Flex`
* `VM.Standard.E3.Flex`
* `VM.Standard.E4.Flex`

---

### Common Use Cases

Burstable instances are ideal for low-utilization or idle workloads with occasional compute spikes, such as:

* Microservices
* Development and testing (Dev/Test) environments
* Continuous Integration / Continuous Deployment (CI/CD) pipelines
* Static websites
* System monitoring tools

---

### Provisioning Steps

Creating a burstable instance follows a process similar to launching a regular on-demand VM:

1. **Select Shape:** Choose a compatible flex shape (e.g., `VM.Standard.E3.Flex`).
2. **Specify Maximum OCPUs:** Set the total number of OCPUs for peak usage.
3. **Enable Bursting:** Check the option to make the instance burstable.
4. **Set Baseline:** Select the desired baseline CPU performance fraction (**12.5%** or **50%**).

---

### Pricing Summary

* Charges are billed strictly according to the **baseline OCPU** selected during creation.
* Even if the instance bursts to full capacity, you **only pay for the baseline OCPU rate**.

# 3. Compute Vertical Scaling


## 1. What is Vertical Scaling?

**Vertical scaling** is the process of adding or removing resources from an existing compute instance to meet changing workload demands.

It is also commonly called:

* **Scale Up** → increase resources/performance.
* **Scale Down** → decrease resources/cost.

In OCI, you can change the **shape** of a virtual machine instance without rebuilding the instance or redeploying the application.

### Example

Suppose you have:

```text
VM
├── 2 OCPUs
└── 16 GB RAM
```

Your application starts receiving more traffic and requires more resources.

You can change the shape to:

```text
VM
├── 4 OCPUs
└── 32 GB RAM
```

The same VM and application remain in place; you are simply changing the compute resources allocated to it.

---

# 2. Scale Up vs. Scale Down

### Scale Up

Increase the resources of the instance.

```text
2 OCPUs + 16 GB RAM
          ↓
4 OCPUs + 32 GB RAM
```

**Purpose:**

* Improve performance
* Handle increased workload
* Support applications requiring more CPU or memory

### Scale Down

Reduce the resources.

```text
4 OCPUs + 32 GB RAM
          ↓
2 OCPUs + 16 GB RAM
```

**Purpose:**

* Reduce unnecessary resources
* Lower infrastructure costs
* Adapt to lower workloads

---

# 3. Changing the Shape

In OCI, vertical scaling is performed by changing the **shape** of the compute instance.

Conceptually:

```text
Current Instance
       │
       │ Change Shape
       ↓
New Shape
       │
       ├── More/Fewer OCPUs
       ├── More/Fewer Memory
       ├── Different Network Bandwidth
       └── Different VNIC limits
```

You don't need to:

* Create a new VM
* Rebuild the application
* Redeploy the application

However, there is an important limitation:

> The available target shapes depend on the instance's current **shape series** and **image**.

Therefore, you cannot necessarily change an instance to any arbitrary OCI shape.

---

# 4. What Remains Unchanged?

One of the important advantages of vertical scaling is that several characteristics of the instance remain unchanged.

### IP Addresses

Both IP addresses remain unchanged:

```text
Private IP → unchanged
Public IP  → unchanged
```

This is important because applications or clients using the instance's IP don't need to be reconfigured simply because the shape changed.

### VNIC Attachments

The instance's **VNIC attachments** are not affected.

### Volume Attachments

Attached storage volumes also remain attached.

So, conceptually:

```text
                Change Shape
                     │
        ┌────────────┼────────────┐
        ↓            ↓            ↓
      IPs          VNICs       Volumes
   unchanged     unchanged    unchanged
```

---

# 5. What Changes?

When you change the shape, the compute resources associated with the instance can change.

The main affected resources are:

### OCPUs

The number of CPU cores allocated to the instance can increase or decrease.

```text
2 OCPUs → 4 OCPUs
```

### Memory

The amount of RAM can also change.

```text
16 GB → 32 GB
```

### Network Bandwidth

The available network bandwidth can be affected by the new shape.

### Maximum Number of VNICs

The maximum number of VNICs supported by the instance can also change.

Therefore:

| Resource           | Vertical Scaling |
| ------------------ | ---------------- |
| OCPUs              | Changes          |
| Memory             | Changes          |
| Network bandwidth  | Can change       |
| Maximum VNICs      | Can change       |
| Public IP          | Remains          |
| Private IP         | Remains          |
| VNIC attachments   | Remain           |
| Volume attachments | Remain           |

---

# 6. What Happens If the VM Is Running?

This is one of the most important points for the exam.

If the instance is **running** when you change its shape:

> **The instance is rebooted as part of the change-shape operation.**

Therefore:

```text
Running VM
    │
    │ Change Shape
    ↓
Reboot
    ↓
VM starts with new shape
```

This means applications running on the instance may experience downtime during the operation.

### Exam Tip

Remember:

> **Changing the shape of a running VM causes a reboot.**

---

# 7. Monitoring and Automatic Scaling

Vertical scaling doesn't necessarily have to be performed manually.

OCI **Monitoring** can collect metrics from your compute instances.

For example, you could monitor CPU utilization:

```text
CPU Usage
   │
   ├── 40%
   ├── 60%
   ├── 80%
   └── 90%  ← Alarm threshold
             │
             ↓
           Alarm
             │
             ↓
          Function
             │
             ↓
      Change VM Shape
```

For example:

> If CPU utilization exceeds a certain threshold, an alarm can trigger a function that changes the VM's shape.

This allows you to automate the vertical scaling process.

# 4. Compute AutoScaling


## 1. What is Compute Autoscaling?

**Compute Autoscaling** in OCI automatically adjusts the number of compute instances running in response to demand.

Instead of manually creating or removing VMs, OCI can automatically:

* **Scale out** → add instances.
* **Scale in** → remove instances.

The main goal is to maintain application performance while avoiding unnecessary infrastructure costs.

A typical architecture looks like:

```text
                 ┌──────────────────┐
                 │  Load Balancer   │
                 └────────┬─────────┘
                          │
              ┌───────────┼───────────┐
              ↓           ↓           ↓
           ┌─────┐     ┌─────┐     ┌─────┐
           │ VM  │     │ VM  │     │ VM  │
           └─────┘     └─────┘     └─────┘
              Instance Pool
```

The number of VMs in the pool can automatically increase or decrease.

---

# 2. The Three Main Concepts

To understand OCI Compute Autoscaling, you need to understand three important constructs:

1. **Instance Configuration**
2. **Instance Pool**
3. **Autoscaling Policy**

The relationship is:

```text
Instance Configuration
          │
          ↓
    Instance Pool
          │
          ↓
 Autoscaling Policy
          │
          ↓
  Add/remove instances
```

---

# 3. Instance Configuration

An **Instance Configuration** is a **template** that defines the settings OCI should use when creating compute instances.

Think of it as a blueprint for a VM.

For example:

```text
Instance Configuration
├── Operating System Image
├── Shape
├── VNIC configuration
├── Storage configuration
├── Subnet
└── Metadata
```

You can use the configuration to:

* Launch an individual compute instance.
* Create instances inside an Instance Pool.

### Important

The instance configuration **does not include the contents of attached block volumes**.

It describes the configuration necessary to create the instance, but it isn't a backup of the data contained in attached block volumes.

---

# 4. Creating an Instance Configuration

There are two approaches mentioned in the lesson.

### Option 1 — Use an existing instance

You can create an instance configuration based on an existing compute instance.

For example:

```text
Existing VM
    │
    │ Create Instance Configuration
    ↓
Instance Configuration
```

The configuration can contain information such as:

* OS image
* Metadata
* Shape
* VNIC configuration
* Storage configuration
* Subnet information

This is useful when you already have a correctly configured VM and want to use it as a template.

### Option 2 — Define the settings manually

You can also provide the desired configuration settings directly when creating the instance configuration.

---

# 5. Important: Instance Configurations Are Immutable

One important exam point:

> **You cannot modify an existing instance configuration.**

If you need different settings, you create a **new instance configuration**.

For example:

```text
Instance Configuration v1
        │
        │ Need different shape
        ↓
Create
        │
        ↓
Instance Configuration v2
```

You don't edit `v1` directly.

### Exam Tip

Remember:

> **Modify instance configuration = create a new instance configuration.**

---

# 6. Instance Pool

An **Instance Pool** is a group of compute instances that OCI manages together.

Instead of managing:

```text
VM 1
VM 2
VM 3
VM 4
```

individually, you manage:

```text
        Instance Pool
        ┌───────────┐
        │ VM 1      │
        │ VM 2      │
        │ VM 3      │
        │ VM 4      │
        └───────────┘
```

The instances belong to the same pool and are managed as a group.

---

# 7. Instance Pool and Instance Configuration

An Instance Pool uses an Instance Configuration to create its instances.

The relationship is important:

```text
             Instance Configuration
                      │
                      │
             ┌────────┴────────┐
             ↓                 ↓
        Instance Pool A   Instance Pool B
```

### Important rule

> **One Instance Configuration can be used by multiple Instance Pools.**

But:

> **An Instance Pool can have only one Instance Configuration associated with it.**

So:

```text
                 Configuration A
                  /           \
                 ↓             ↓
             Pool A          Pool B
```

is valid.

But:

```text
Configuration A ──┐
                   ├── Instance Pool
Configuration B ──┘
```

is not the model described in the lesson.

---

# 8. What Can You Do With an Instance Pool?

After creating an Instance Pool, you can manage the group.

You can:

* Increase or decrease the pool size.
* Add existing instances.
* Remove existing instances.
* Attach a Load Balancer.
* Detach a Load Balancer.
* Configure autoscaling.

For example:

```text
Instance Pool
Target count = 2

      ↓

┌─────────┐   ┌─────────┐
│   VM 1  │   │   VM 2  │
└─────────┘   └─────────┘
```

If the target count changes to 4:

```text
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│   VM 1  │   │   VM 2  │   │   VM 3  │   │   VM 4  │
└─────────┘   └─────────┘   └─────────┘   └─────────┘
```

---

# 9. Instance Pool Across Availability Domains

Instances in an Instance Pool can be deployed across different **Availability Domains (ADs)**.

This can improve availability.

For example:

```text
Region
│
├── AD 1
│    └── VM 1
│
├── AD 2
│    └── VM 2
│
└── AD 3
     └── VM 3
```

If one Availability Domain has a problem, the other instances can continue serving traffic.

The instances can also be placed behind a **Load Balancer**:

```text
                  Load Balancer
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
        VM 1          VM 2          VM 3
          └──────── Instance Pool ──┘
```

---

# 10. Why Use an Instance Pool?

The key idea is:

> **Manage multiple instances as a single group.**

This is especially useful for applications that need multiple identical application servers.

For example, a Spring Boot application:

```text
                    Load Balancer
                         │
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
     Spring Boot    Spring Boot    Spring Boot
        VM 1           VM 2           VM 3
```

Instead of manually managing every VM, the Instance Pool manages them as a group.

---

# 11. Autoscaling Policies

OCI provides two important types of autoscaling policies:

1. **Metric-based autoscaling**
2. **Schedule-based autoscaling**

---

# 12. Metric-Based Autoscaling

**Metric-based autoscaling** changes the number of instances based on a performance metric reaching or exceeding a defined threshold.

For example:

```text
CPU utilization > 70%
           │
           ↓
     Scale Out
           │
           ↓
    Add instances
```

When demand decreases:

```text
CPU utilization < 70%
           │
           ↓
      Scale In
           │
           ↓
    Remove instances
```

Metrics can include resource utilization such as:

* CPU
* Memory

The exact policy determines the threshold and scaling action.

---

# 13. Why Use Metric-Based Autoscaling?

There are two major benefits.

### High demand

When demand increases:

```text
High traffic
     ↓
High CPU/Memory
     ↓
Autoscaling
     ↓
More instances
     ↓
Better performance
```

This helps maintain a consistent experience for users.

### Low demand

When demand decreases:

```text
Low traffic
     ↓
Lower CPU/Memory
     ↓
Autoscaling
     ↓
Fewer instances
     ↓
Lower cost
```

So metric-based autoscaling provides both:

**Performance + Cost optimization**

---

# 14. Schedule-Based Autoscaling

**Schedule-based autoscaling** changes the number of instances at a predefined time.

It doesn't wait for CPU or memory utilization to cross a threshold.

For example, imagine an application used heavily during business hours.

```text
08:00 → Increase to 4 instances
18:00 → Decrease to 2 instances
```

This is useful when you know in advance when demand will increase.

### Example

```text
Time
 │
 ├── 08:00 → Scale Out
 │
 ├── 12:00 → 4 instances
 │
 └── 18:00 → Scale In
```

---

# 15. Metric-Based vs Schedule-Based

| Feature                 | Metric-Based       | Schedule-Based |
| ----------------------- | ------------------ | -------------- |
| Trigger                 | Performance metric | Time           |
| Example                 | CPU > 70%          | 08:00          |
| Reacts to actual demand | Yes                | No             |
| Predictable workloads   | Useful             | Very useful    |
| Automatic scaling       | Yes                | Yes            |

### Easy way to remember

> **Metric = "How busy is the system?"**

> **Schedule = "What time is it?"**

---

# 16. How to Configure Compute Autoscaling

The lesson presents four main steps.

## Step 1 — Create Instance Configuration

First create the VM template.

```text
Instance Configuration
```

This defines how new instances should be created.

---

## Step 2 — Create Instance Pool

Use the Instance Configuration to create the pool.

```text
Instance Configuration
          ↓
    Instance Pool
```

For example:

```text
Target Instance Count = 2
```

OCI creates:

```text
VM 1
VM 2
```

---

## Step 3 — Configure the Instance Pool

You configure things such as:

* Pool size
* Existing instances
* Load Balancer

For example:

```text
Minimum = 1
Target  = 2
Maximum = 4
```

---

## Step 4 — Define Autoscaling Policy

Finally, define the rules that control when the pool scales.

Example:

```text
CPU/Memory > 70%
        ↓
Add 2 instances

CPU/Memory < 70%
        ↓
Remove 2 instances
```

---

# 17. Complete Example

Let's put everything together.

Suppose we start with:

```text
Instance Configuration
        │
        ↓
Instance Pool
Target = 2
Min = 1
Max = 4
```

Initially:

```text
┌───────┐     ┌───────┐
│ VM 1  │     │ VM 2  │
└───────┘     └───────┘
```

CPU utilization increases:

```text
CPU > 70%
```

The autoscaling policy says:

```text
Add 2 instances
```

Therefore:

```text
Before:

VM 1 + VM 2
    = 2 instances

        ↓ Scale Out

After:

VM 1 + VM 2 + VM 3 + VM 4
    = 4 instances
```

The pool has reached its maximum:

```text
Maximum = 4
```

So it cannot scale beyond four instances under this configuration.

---

# 18. Scale Out vs. Scale In

These terms are very important.

### Scale Out

**Add instances.**

```text
2 instances
     ↓
4 instances
```

Used when demand increases.

### Scale In

**Remove instances.**

```text
4 instances
     ↓
2 instances
```

Used when demand decreases.

Don't confuse this with vertical scaling:

| Type                   | What changes?       |
| ---------------------- | ------------------- |
| **Vertical scaling**   | Resources of one VM |
| **Horizontal scaling** | Number of VMs       |

---

# 19. Complete Architecture

Putting all components together:

```text
                  Load Balancer
                       │
                       ↓
              ┌─────────────────┐
              │  Instance Pool  │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
        VM 1          VM 2          VM 3
          │            │            │
          └────────────┼────────────┘
                       │
                Instance Config
                       │
                       ↓
                Autoscaling Policy
                  /            \
                 /              \
          CPU/Memory          Schedule
              │                   │
              ↓                   ↓
          Scale Out/In        Scale Out/In
```

---

# 20. Key Points for the OCI Exam

### Instance Configuration

> A **template** that defines settings used to create compute instances.

Remember:

* Can be used to launch individual instances.
* Can be used to create Instance Pools.
* Does **not** contain the contents of attached Block Volumes.
* Cannot be modified directly.
* To change it, create a **new Instance Configuration**.

---

### Instance Pool

> A group of compute instances managed together.

Remember:

* Uses an Instance Configuration.
* Multiple pools can use the same Instance Configuration.
* One pool has only one associated Instance Configuration.
* Can be connected to a Load Balancer.
* Can span Availability Domains.
* Its size can be adjusted.

---

### Metric-Based Autoscaling

> Scaling triggered by a performance metric reaching a threshold.

Example:

```text
CPU > 70% → Scale Out
CPU < 70% → Scale In
```

---

### Schedule-Based Autoscaling

> Scaling triggered at a predefined time.

Example:

```text
08:00 → 4 instances
18:00 → 2 instances
```

---

### Scaling Terminology

```text
Scale Out = Add instances
Scale In  = Remove instances

Scale Up  = Increase resources of a VM
Scale Down = Decrease resources of a VM
```

---

# 🧠 Exam Questions

### 1. What is an Instance Configuration?

A template that defines the settings used when creating compute instances.

### 2. Can you modify an existing Instance Configuration?

**No.** Create a new Instance Configuration with the desired settings.

### 3. Can multiple Instance Pools use the same Instance Configuration?

**Yes.**

### 4. Can one Instance Pool use multiple Instance Configurations?

**No.** An Instance Pool has one associated Instance Configuration.

### 5. What is an Instance Pool?

A group of compute instances managed as a single unit.

### 6. What triggers metric-based autoscaling?

A performance metric reaching or exceeding a configured threshold.

### 7. What triggers schedule-based autoscaling?

A predefined schedule/time.

### 8. What is the purpose of autoscaling?

To **maintain performance during high demand** and **reduce costs during low demand**.

### 9. What happens if the pool has:

```text
Minimum = 1
Maximum = 4
Current = 2
```

and the policy says:

```text
CPU > 70% → add 2
```

The result is:

```text
2 → 4 instances
```

because the maximum is 4.

---

## 🎯 The Big Picture

The most important mental model from this lesson is:

```text
           TEMPLATE
      Instance Configuration
               │
               ↓
             GROUP
        Instance Pool
               │
               ↓
         AUTO MANAGEMENT
       Autoscaling Policy
          /           \
     Metrics        Schedule
        │               │
        └───────┬───────┘
                ↓
        Scale Out / Scale In
```

**In one sentence:**

> **Instance Configuration defines how instances are created, Instance Pool manages multiple instances as a group, and Autoscaling automatically changes the number of instances according to metrics or a schedule.**

# 5. Oracle Cloud Agent
# 6. Oracle OS Management Hub
# 7. OS Management Hub - Workflow
# 8. OS Management Hub - Components
# 9. OS Management Hub for OCI Instances
# 10. Run Command
# 11. Instance Console Connection
# 12. Infrastructure Maintenance
# 13. Shielded Instances
# 14. Confidential Computing

