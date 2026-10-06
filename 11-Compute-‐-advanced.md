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


## 1. What is Oracle Cloud Agent?

**Oracle Cloud Agent** is a lightweight software process that runs on an OCI Compute instance.

Its main responsibility is to **manage plugins** that provide additional management and monitoring capabilities for the instance.

A simplified model is:

```text
OCI Compute Instance
        │
        ↓
Oracle Cloud Agent
        │
   ┌────┼────┬────────┐
   ↓    ↓    ↓        ↓
Bastion OSMS Metrics Run Command
Plugin  Plugin Plugin  Plugin
```

Think of the **Oracle Cloud Agent as a manager for OCI plugins running inside the VM**.

---

# 2. Is Oracle Cloud Agent Installed by Default?

Yes, in many cases.

If you create a Compute instance using a **current OCI platform image**, Oracle Cloud Agent is installed by default.

For example:

```text
Current Platform Image
        │
        ↓
Create Compute Instance
        │
        ↓
Oracle Cloud Agent
   installed by default
```

However, there is an important exception.

If you are using another supported image, you may need to **manually install Oracle Cloud Agent**.

So:

| Instance Image             | Oracle Cloud Agent        |
| -------------------------- | ------------------------- |
| Current OCI platform image | Installed by default      |
| Other supported image      | Can be manually installed |

---

# 3. What Are Plugins?

Plugins are components managed by Oracle Cloud Agent that provide specific functionality.

For example, one plugin may allow OCI to collect metrics from the VM, while another allows OCI to execute commands inside the instance.

The architecture is:

```text
             Oracle Cloud Agent
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
    Plugin A      Plugin B      Plugin C
       │             │             │
    Metrics        Bastion      Run Command
```

Each plugin has a specific responsibility.

---

# 4. Three Requirements for Using a Plugin

For a plugin to work, **three conditions** must be satisfied.

### 1. Oracle Cloud Agent must be installed

```text
Oracle Cloud Agent
       ↓
    Installed
```

### 2. The plugin must be enabled

```text
Plugin
  ↓
Enabled
```

### 3. The plugin must be running

```text
Plugin
  ↓
Running
```

Therefore:

```text
Agent installed
      +
Plugin enabled
      +
Plugin running
      =
Plugin functionality available
```

### Exam Tip

Don't confuse **installed**, **enabled**, and **running**.

Having Oracle Cloud Agent installed does not automatically mean every plugin is active.

---

# 5. Bastion Plugin

One important plugin is the **Bastion plugin**.

OCI Bastion provides restricted and time-limited access to resources that don't have a public endpoint.

For example, imagine a private VM:

```text
Internet
   │
   X
   │
Private VM
10.0.1.20
```

The VM doesn't have a public endpoint.

OCI Bastion can provide controlled access to that resource.

For the Bastion functionality to work with the instance:

```text
Oracle Cloud Agent
        │
        ↓
Bastion Plugin
        │
        ↓
Enabled + Running
```

### Important

> The Bastion plugin must be **enabled and running** on the instance.

---

# 6. OSMS Plugin

Another example is the **OSMS plugin**.

OSMS refers to OCI's **Operating System Management** capabilities.

It can be used to manage things such as:

* Operating system patches
* Operating system updates
* Instance OS management

The relationship is:

```text
OCI OS Management
        │
        ↓
OSMS Plugin
        │
        ↓
Oracle Cloud Agent
        │
        ↓
Compute Instance
```

For OS management functionality to work, the **OSMS plugin must be enabled and running**.

---

# 7. Run Command Plugin

Another useful plugin is the **Compute Instance Run Command plugin**.

It allows OCI to execute scripts or commands inside a Compute instance through the **Run Command** feature.

Conceptually:

```text
OCI Console
     │
     │ Run Command
     ↓
Oracle Cloud Agent
     │
     ↓
Run Command Plugin
     │
     ↓
Execute script
inside VM
```

For example, you could use Run Command to execute an administrative script without manually connecting to the VM.

---

# 8. Performance Metrics

Oracle Cloud Agent can also manage plugins that collect **performance metrics** from the Compute instance.

For example:

```text
Compute Instance
      │
      ↓
Cloud Agent
      │
      ↓
Metrics Plugin
      │
      ↓
Performance Metrics
```

These metrics can be useful for monitoring the health and performance of the instance.

Examples of monitored resources can include:

* CPU utilization
* Memory
* Network activity
* Other instance performance information

---

# 9. Enabling and Disabling Plugins

OCI provides the ability to **enable or disable plugins**.

Conceptually:

```text
Oracle Cloud Agent
       │
       ├── Bastion Plugin       → Enabled
       ├── OSMS Plugin          → Enabled
       ├── Run Command Plugin   → Disabled
       └── Metrics Plugin       → Enabled
```

You don't necessarily need every plugin for every instance.

You can enable the plugins required for the functionality you want to use.

---

# 10. Oracle Cloud Agent vs. Plugins

This distinction is important.

### Oracle Cloud Agent

The **agent** is the software running on the Compute instance that manages the plugins.

### Plugin

A **plugin** provides a specific capability.

Think about it like this:

```text
              Oracle Cloud Agent
              = Plugin Manager
                     │
       ┌─────────────┼──────────────┐
       ↓             ↓              ↓
    Bastion         OSMS        Run Command
    Plugin         Plugin          Plugin
       │             │              │
    Secure        Patching       Execute
     Access        & Updates      Scripts
```

So:

> **Agent = manages plugins**

> **Plugin = provides functionality**

---

# 11. Practical Example

Imagine you create an OCI Compute instance using a current platform image.

```text
Create VM
   │
   ↓
Current Platform Image
   │
   ↓
Oracle Cloud Agent
   Installed by default
```

Now you want to use OCI Bastion.

You check:

```text
Oracle Cloud Agent
        │
        ↓
Bastion Plugin
```

If the plugin is:

```text
Installed → Yes
Enabled   → Yes
Running   → Yes
```

then the Bastion functionality can operate with the instance.

If the plugin is disabled:

```text
Installed → Yes
Enabled   → No
Running   → No
```

the functionality won't work until the plugin is enabled and running.

---

# 12. Common Plugin Examples

| Plugin                      | Purpose                                            |
| --------------------------- | -------------------------------------------------- |
| **Bastion**                 | Enables OCI Bastion functionality for the instance |
| **OSMS**                    | Operating system patch/update management           |
| **Run Command**             | Execute scripts/commands inside the instance       |
| **Metrics-related plugins** | Collect instance performance metrics               |

The important thing for the exam is understanding the **purpose and relationship**, rather than memorizing every available plugin.

---

# 13. Oracle Cloud Agent Architecture

Putting everything together:

```text
                         OCI
                          │
            ┌─────────────┼──────────────┐
            ↓             ↓              ↓
         Bastion         OSMS        Run Command
            │             │              │
            └─────────────┼──────────────┘
                          ↓
                 Oracle Cloud Agent
                          │
                          ↓
                  Compute Instance
```

The agent runs **inside the Compute instance** and manages the plugins that enable OCI management capabilities.

---

# 14. Important Exam Concepts

### Oracle Cloud Agent

> Lightweight process that manages plugins running on OCI Compute instances.

### Current platform images

> Oracle Cloud Agent is installed by default.

### Other supported images

> Oracle Cloud Agent can be manually installed.

### Plugin requirements

To use a plugin:

```text
Agent installed
       +
Plugin enabled
       +
Plugin running
```

### Bastion

> Requires the **Bastion plugin** to be enabled and running.

### OS Management

> Requires the **OSMS plugin** to be enabled and running.

### Run Command

> Uses the **Compute Instance Run Command plugin** to execute scripts/commands inside the instance.

---

# 🧠 Exam Questions

### 1. What is Oracle Cloud Agent?

A lightweight process that manages plugins running on OCI Compute instances.

### 2. Is Oracle Cloud Agent installed by default?

**Yes**, when using current OCI platform images.

### 3. Can you install Oracle Cloud Agent manually?

**Yes**, on supported images where it isn't already installed.

### 4. What three conditions are required for a plugin to work?

1. Oracle Cloud Agent is installed.
2. The plugin is enabled.
3. The plugin is running.

### 5. Which plugin is required for OCI Bastion?

**Bastion plugin.**

### 6. Which plugin is required for OS patch and update management?

**OSMS plugin.**

### 7. Which plugin allows scripts to be executed inside a Compute instance?

**Compute Instance Run Command plugin.**

### 8. Can plugins be enabled or disabled?

**Yes.**

---

## 🎯 Final Mental Model

Remember this hierarchy:

```text
                 OCI Compute
                      │
                      ↓
             Oracle Cloud Agent
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
      Bastion        OSMS      Run Command
      Plugin         Plugin       Plugin
          │           │           │
          ↓           ↓           ↓
     Secure       OS Updates   Execute
      Access                    Scripts
```

The **Oracle Cloud Agent is the foundation**, while the **plugins provide specific management capabilities**.

> **Agent installed + Plugin enabled + Plugin running = OCI functionality available on the instance.**

# 6. Oracle OS Management Hub


## 1. What is OS Management Hub?

**OCI OS Management Hub** is a **fully managed service** designed to centralize and simplify **operating system and patch management** across an organization's infrastructure.

It helps administrators manage operating systems from a **single, centralized view**, even when those systems are distributed across:

* OCI
* On-premises data centers
* Third-party cloud providers such as AWS and Azure

The main idea is:

> **Centralize OS management, automate repetitive tasks, improve security, and maintain compliance at scale.**

---

# 2. Why Is OS Management Difficult?

Managing a few servers manually may seem straightforward.

For example:

```text
Administrator
     │
     ├── VM 1 → Patch
     ├── VM 2 → Patch
     └── VM 3 → Patch
```

With only a few instances, this may be manageable.

But imagine hundreds of systems:

```text
                Administrator
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
     OCI           AWS         On-Premises
   100 VMs        100 VMs        100 VMs
```

Manually managing all these systems becomes:

* Time-consuming
* Error-prone
* Difficult to monitor
* Difficult to keep compliant
* Expensive in terms of administrator effort

---

# 3. Different Patch Cycles

One of the challenges is that operating systems and software don't necessarily follow the same update schedule.

For example:

### Oracle

Oracle releases **Critical Patch Updates (CPUs)** on a regular quarterly cycle.

### Linux

Linux security patches can be released whenever vulnerabilities are discovered.

So administrators have to continuously monitor different sources and update schedules.

Conceptually:

```text
Oracle CPU
   │
   ├── Quarterly
   │
   ↓
Regular patch cycle


Linux Security Patch
   │
   ├── Released when vulnerabilities are discovered
   │
   ↓
Less predictable
```

This creates a continuous operational responsibility.

---

# 4. Security and Compliance Challenges

Patch management isn't only about keeping software updated.

Administrators also need to answer questions such as:

* Are all systems patched?
* Which systems are missing patches?
* Are security SLAs being met?
* Are there vulnerabilities?
* Which systems are compliant?
* Can we generate compliance reports?

For example:

```text
100 Servers
     │
     ├── 90 compliant
     ├── 7 missing patches
     └── 3 critical vulnerabilities
```

Without centralized management, identifying this information can require checking many individual systems.

---

# 5. Monitoring and Assessment

Another challenge is monitoring the health of the operating systems.

Administrators need to identify:

```text
Performance problems
Security issues
Missing patches
Configuration problems
Compliance violations
```

With a small number of systems, manual monitoring might work.

At hundreds or thousands of instances, it becomes impractical.

---

# 6. The Problem Gets Bigger in Multi-Cloud Environments

Modern organizations rarely have infrastructure in only one location.

You might have:

```text
                    Organization
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
       OCI              AWS             Azure
        │                │                │
      Linux            Linux            Linux
      Servers          Servers          Servers
```

You may also have:

```text
             On-Premises Data Center
                       │
                    Linux
                    Servers
```

Now administrators have to manage:

* Different environments
* Different cloud providers
* Different operating systems
* Different update processes
* Security and compliance across everything

This is where centralized management becomes extremely valuable.

---

# 7. The Solution: OCI OS Management Hub

OCI **OS Management Hub** provides a centralized management solution for operating systems and patches.

Instead of managing each system independently:

```text id="bq1v9x"
Administrator
     │
     ├── VM 1
     ├── VM 2
     ├── VM 3
     ├── VM 4
     ├── VM 5
     └── ...
```

You can manage the environment centrally:

```text id="0lyz95"
                 OS Management Hub
                        │
       ┌────────────────┼────────────────┐
       ↓                ↓                ↓
      OCI              AWS             Azure
       │                │                │
       └──────────── On-Premises ────────┘
```

The goal is to provide a **unified management experience**.

---

# 8. Centralized Management

One of the primary benefits is **centralization**.

Instead of logging into individual servers, administrators can use a centralized service to manage operating systems across the environment.

This can help with:

* Patch management
* Update management
* Compliance
* Reporting
* Security
* Lifecycle management

The result is reduced administrative overhead.

---

# 9. Centralized Dashboard

OS Management Hub provides a centralized view of the environment.

Administrators can use this view to understand things such as:

```text
                    OS Management Hub
                           │
             ┌─────────────┼─────────────┐
             ↓             ↓             ↓
          Patches       Compliance     Reports
             │             │             │
             └─────────────┼─────────────┘
                           ↓
                    Centralized View
```

This helps administrators answer:

> **"What is the current state of my operating systems?"**

For example:

```text
Servers:              500
Compliant:            470
Missing patches:       25
Critical issues:        5
```

This type of centralized visibility is extremely important for large environments.

---

# 10. Security and Compliance

OS Management Hub helps organizations maintain security and compliance by providing visibility into patch and compliance status.

Instead of manually checking every server, administrators can centrally monitor:

* Patch status
* Compliance status
* Security posture
* Reports

This helps organizations identify systems that require attention.

---

# 11. Ksplice and Zero-Downtime Updates

One of the important features mentioned in the lesson is **Ksplice integration**.

Ksplice allows certain critical Oracle Linux updates to be applied **without rebooting the system**.

Normally:

```text
Patch
  ↓
Reboot
  ↓
System returns
```

With Ksplice:

```text
Critical Update
      ↓
    Ksplice
      ↓
Update applied
      ↓
No reboot required
```

This can significantly reduce downtime and disruption.

### Why is this important?

Consider a production server:

```text
Production Application
        │
        ↓
Critical Security Patch
        │
        ↓
Traditional update
        │
        ↓
Reboot
        │
        ↓
Downtime
```

For highly available or business-critical systems, avoiding unnecessary reboots can be extremely valuable.

---

# 12. Multi-Cloud and On-Premises Management

Another major capability is the ability to manage systems regardless of where they are located.

For example:

```text
                     OS Management Hub
                            │
          ┌─────────────────┼─────────────────┐
          ↓                 ↓                 ↓
         OCI               AWS              Azure
          │                 │                 │
      Oracle Linux      Oracle Linux      Oracle Linux
          │                 │                 │
          └─────────────────┼─────────────────┘
                            ↓
                     On-Premises
```

This means the organization can have a **single management approach** instead of maintaining completely separate processes for every environment.

---

# 13. Lifecycle Management

OS Management Hub also helps with **operating system lifecycle management**.

The basic idea is to keep systems:

```text
Installed
   ↓
Updated
   ↓
Patched
   ↓
Compliant
   ↓
Maintained
```

As the number of systems increases, lifecycle management becomes increasingly important.

Without centralized management, systems can easily become outdated or fall out of compliance.

---

# 14. Before vs. After

### Without centralized management

```text
        Administrator
             │
     ┌───────┼────────┐
     ↓       ↓        ↓
    OCI     AWS    On-Prem
     │       │        │
   Tools   Tools     Tools
     │       │        │
   Manual  Manual   Manual
```

Problems:

* Repetitive work
* Different tools
* Higher chance of mistakes
* Difficult reporting
* Difficult compliance management

### With OS Management Hub

```text
                Administrator
                      │
                      ↓
             OS Management Hub
                      │
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
       OCI            AWS         On-Premises
```

Benefits:

* Centralized management
* Better visibility
* Automation
* Reduced administrative overhead
* Improved security
* Easier compliance management

---

# 15. Why Centralization Matters

Imagine an organization with:

```text
10 servers
```

Manual management might still be reasonable.

But now imagine:

```text
500 servers
```

And eventually:

```text
5,000 servers
```

The number of manual operations grows dramatically.

OS Management Hub addresses this problem by moving from:

> **Server-by-server management**

to:

> **Centralized fleet management**

This is the fundamental reason for using the service.

---

# 16. Key Benefits

| Capability             | Benefit                                         |
| ---------------------- | ----------------------------------------------- |
| Centralized management | Manage systems from one place                   |
| Patch management       | Keep systems updated                            |
| Compliance visibility  | Identify systems that aren't compliant          |
| Reporting              | Track and report system status                  |
| Multi-cloud management | Manage systems across cloud providers           |
| On-premises management | Manage data-center systems                      |
| Ksplice integration    | Apply supported critical updates without reboot |
| Lifecycle management   | Keep systems maintained and up to date          |
| Automation             | Reduce repetitive administrative tasks          |

---

# 17. OS Management Hub vs. OS Management

For the context of this lesson, remember that **OS Management Hub** is the centralized, managed service designed to manage operating systems across a broader environment.

The important idea is:

```text
                 OS Management Hub
                        │
       ┌────────────────┼────────────────┐
       ↓                ↓                ↓
      OCI         Third-Party Cloud   On-Premises
```

It is particularly valuable when infrastructure becomes large and distributed.

---

# 🧠 Exam Questions

### 1. What is OCI OS Management Hub?

A fully managed service for centralized operating system and patch management.

### 2. What problem does it solve?

It reduces the complexity and administrative overhead of managing operating systems, patches, security, and compliance across large and distributed environments.

### 3. Can OS Management Hub manage systems outside OCI?

**Yes.**

It can support management across:

* OCI
* On-premises environments
* Third-party cloud environments such as AWS and Azure

### 4. What does centralized management provide?

A unified view of:

* Patch status
* Compliance
* Reports
* Operating system management

### 5. What is Ksplice used for?

Ksplice can apply supported critical Oracle Linux updates **without requiring a reboot**, reducing downtime.

### 6. Why is centralized management important?

Because manually managing hundreds or thousands of systems is:

* Time-consuming
* Error-prone
* Difficult to maintain
* Difficult to keep secure and compliant

---

# 🎯 Final Mental Model

The entire lesson can be summarized as:

```text
                Growing Infrastructure
                         │
                         ↓
             Hundreds/Thousands of OS
                         │
                         ↓
              Manual Management
                         │
             ┌───────────┴───────────┐
             ↓                       ↓
        Time-consuming          Error-prone
             │                       │
             └───────────┬───────────┘
                         ↓
                OS Management Hub
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
       OCI              AWS           On-Premises
        │                │                │
        └────────────────┼────────────────┘
                         ↓
              Centralized Management
                         │
       ┌─────────────────┼─────────────────┐
       ↓                 ↓                 ↓
    Patching         Compliance         Reporting
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ↓
              Security + Efficiency
```

> **The key idea:** OCI OS Management Hub centralizes and simplifies OS, patch, security, compliance, and lifecycle management across OCI, on-premises, and third-party cloud environments, with Ksplice providing supported zero-downtime Oracle Linux updates.

# 7. OS Management Hub - Workflow


## 1. Overview

In the previous lesson, we learned **why OCI OS Management Hub is useful**.

Now let's understand **how it actually works**.

The main idea is to provide a centralized way to manage operating systems across:

* OCI
* On-premises data centers
* Third-party clouds

The architecture can be summarized as:

```text
                    OS Management Hub
                           │
                    Centralized Console
                           │
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                  ↓
       OCI            Management          Management
     Instances          Station A           Station B
                           │                  │
                        On-Prem             AWS/Azure
                        Instances           Instances
```

---

# 2. Grouping Managed Instances

Suppose you have several OCI Compute instances that need OS management.

You can organize them into groups.

However, instances grouped together must share the same:

* **OS type**
* **OS release**
* **Architecture**

For example:

```text
Group: Oracle Linux 9 / x86_64

├── Instance 1
├── Instance 2
├── Instance 3
└── Instance 4
```

This makes it easier to manage the fleet consistently.

### Why grouping?

Instead of applying operations individually:

```text
VM 1 → Patch
VM 2 → Patch
VM 3 → Patch
VM 4 → Patch
```

you can manage the group:

```text
          Group
            │
            ↓
     Apply Patch Policy
            │
    ┌───────┼───────┐
    ↓       ↓       ↓
   VM 1    VM 2    VM 3...
```

This is especially valuable when managing large fleets.

---

# 3. Management Agent

Each managed instance has a **management agent** deployed on it.

The agent is responsible for communicating information about the instance to OS Management Hub.

For example, the agent can report:

* Patch status
* Compliance status
* System information
* Other management information

Conceptually:

```text
Compute Instance
       │
       ↓
Management Agent
       │
       │ Reports information
       ↓
OS Management Hub
```

This allows OS Management Hub to maintain a centralized view of the environment.

---

# 4. OCI Instance Architecture

For instances running directly in OCI, the architecture is relatively simple.

```text
                OCI
                 │
        ┌────────┴────────┐
        ↓                 ↓
     Instance 1        Instance 2
        │                 │
      Agent             Agent
        │                 │
        └────────┬────────┘
                 ↓
        OS Management Hub
```

The agents communicate with the service and provide information about the managed systems.

---

# 5. Hybrid and Multi-Cloud Environments

The architecture becomes more interesting when your infrastructure isn't entirely inside OCI.

Imagine an organization with:

```text
┌──────────────┐
│ OCI          │
│ Instances    │
└──────┬───────┘
       │
       │
       ↓
OS Management Hub
       ↑
       │
┌──────┴────────┐
│ Management    │
│ Station       │
└──────┬────────┘
       │
 ┌─────┴──────┐
 ↓            ↓
On-Prem      AWS/Azure
Instances    Instances
```

For these environments, OS Management Hub uses **Management Stations**.

---

# 6. What is a Management Station?

A **Management Station** acts as a bridge between managed instances outside OCI and OS Management Hub.

It is particularly useful for:

* On-premises environments
* Third-party cloud environments

The basic architecture is:

```text
Managed Instance
       │
       ↓
Management Station
       │
       ↓
OS Management Hub
```

The Management Station essentially provides a local point through which systems can communicate with the OS Management Hub environment.

---

# 7. Management Station as a Local Repository

One of the important responsibilities of the Management Station is to **mirror the software repository**.

Instead of every managed instance downloading updates individually from OCI:

```text
           OCI Repository
            /    |    \
           /     |     \
         VM1    VM2    VM3
```

the Management Station can maintain a local copy:

```text
             OCI
              │
              ↓
      Management Station
       Local Repository
          /    |    \
         ↓     ↓     ↓
       VM1   VM2    VM3
```

This reduces bandwidth usage.

### Why?

If 100 servers need the same update, you don't necessarily need all 100 systems to independently retrieve the update from OCI.

The Management Station can distribute the update locally.

---

# 8. Communication Model

An important concept from the lesson is that the managed instances outside OCI don't need direct access to the OCI service.

Instead:

```text
On-Premises / Cloud
        │
        ↓
Management Station
        │
        ↓
OS Management Hub
```

Only the Management Station needs to communicate directly with the OCI service.

The managed instances communicate with the Management Station.

---

# 9. Management Agents on Both Sides

The architecture uses management agents on:

* Managed instances
* Management Stations

For example:

```text
                 OS Management Hub
                        │
                        ↓
                Management Station
                   [Agent]
                        │
              ┌─────────┼─────────┐
              ↓         ↓         ↓
            VM 1      VM 2      VM 3
           [Agent]   [Agent]   [Agent]
```

The agents help keep information synchronized with OS Management Hub.

---

# 10. Centralized Console

The administrator interacts with OS Management Hub through a centralized console.

From the console, you can monitor systems across different environments.

For example:

```text
                    OS Management Hub
                          Console
                             │
          ┌──────────────────┼──────────────────┐
          ↓                  ↓                  ↓
         OCI             On-Premises       Third-Party Cloud
       Instances          Instances           Instances
```

This gives administrators a unified view of their infrastructure.

---

# 11. Monitoring Instance Status

The console provides information about the managed instances.

For example, administrators can determine:

* Which systems are managed
* Whether systems are communicating properly
* Which security updates are available
* Which bug fixes are available
* Which patches have not yet been applied

This helps administrators identify systems that require attention.

---

# 12. Status Check

OS Management Hub also provides a **status check** to verify that managed instances are properly communicating with the service.

Conceptually:

```text
Instance
   │
   ↓
Management Agent
   │
   ↓
Communication
   │
   ├── Healthy
   │
   └── Problem detected
```

This is important because centralized management only works properly if the managed systems can communicate with the service.

---

# 13. Security and Compliance Reports

OS Management Hub provides **real-time reporting** about security patch compliance.

For example:

```text
Fleet: 500 Instances

Compliant             450
Missing patches        35
Critical vulnerabilities 15
```

The administrator can use this information to identify systems that require action.

Reports can include detailed **security advisory information**.

This makes it easier to determine:

> What vulnerability exists, which systems are affected, and what action should be taken?

---

# 14. Applying Updates

From the OS Management Hub console, administrators can apply updates in different ways.

### Immediately

```text
Select instances
      ↓
Apply update
      ↓
Update immediately
```

### Scheduled

```text
Select instances
      ↓
Configure schedule
      ↓
Update at planned time
```

Scheduled updates are particularly useful in production environments where administrators want to control when maintenance occurs.

---

# 15. Downloading Reports

The real-time reports can also be **downloaded** for further analysis or record keeping.

This can be useful for:

* Compliance reviews
* Security audits
* Internal reporting
* Management reports
* Historical analysis

---

# 16. Four Key Benefits

The lesson highlights four major benefits of OS Management Hub.

## 1. Security

Keeping systems updated helps reduce vulnerabilities.

```text
Security Patches
       ↓
Fewer Vulnerabilities
       ↓
More Secure Environment
```

---

## 2. Time Savings

Automation reduces repetitive administrative work.

Instead of:

```text
Patch VM 1
Patch VM 2
Patch VM 3
...
Patch VM 500
```

you can automate patching through policies and schedules.

```text
          Patch Policy
               │
               ↓
          Instance Group
        ┌──────┼──────┐
        ↓      ↓      ↓
       VM1    VM2    VM3...
```

---

## 3. Cost Reduction

OS Management Hub is a **fully managed service**.

This can reduce the need for:

* Additional administrative resources
* Separate third-party OS management tools

The organization can manage more systems with fewer manual resources.

---

## 4. Simplified Management

Instead of managing systems individually across multiple environments, administrators have a centralized console.

```text
                 One Console
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
      OCI         On-Prem         AWS
       │             │             │
       └─────────────┼─────────────┘
                     ↓
            Centralized Management
```

---

# 17. Complete Architecture

Let's combine everything.

```text
                         OS Management Hub
                                │
                       Centralized Console
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ↓                 ↓                 ↓
           OCI Fleet       Management        Management
                            Station A         Station B
                               │                 │
                         ┌─────┴─────┐      ┌────┴────┐
                         ↓           ↓      ↓         ↓
                       On-Prem      On-Prem AWS      Azure
                        VM 1         VM 2   VM 1      VM 2
                         │            │      │         │
                       Agent        Agent  Agent     Agent
                         │            │      │         │
                         └──────┬─────┘      └────┬────┘
                                │                 │
                                └─────────────────┘
```

The key components are:

```text
Instance
   ↓
Management Agent
   ↓
Management Station (if required)
   ↓
OS Management Hub
   ↓
Centralized Console
```

---

# 18. Important Distinction: OCI vs External Systems

This distinction is important for understanding the architecture.

### OCI Instances

```text
OCI Instance
     │
   Agent
     │
     ↓
OS Management Hub
```

### On-Premises / Third-Party Cloud

```text
External Instance
       │
     Agent
       │
       ↓
Management Station
       │
       ↓
OS Management Hub
```

So the **Management Station is the bridge** for systems outside OCI.

---

# 19. Why Use Management Stations?

Suppose you have 1,000 on-premises Linux servers.

Without a local Management Station:

```text
1,000 servers
      │
      └──────────────→ OCI
```

This could generate significant network traffic.

With a Management Station:

```text
                 OCI
                  │
                  ↓
          Management Station
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
      VM         VM         VM
      VM         VM         VM
      VM         VM         VM
```

The station can mirror the repository and distribute updates locally.

### Main benefits

* Reduced bandwidth usage
* Centralized communication
* Local distribution of software updates
* Better management of external environments

---

# 20. Key Exam Concepts

### Managed Instance

A system registered with OS Management Hub for centralized OS management.

### Management Agent

Software deployed on managed instances that communicates management information with OS Management Hub.

### Management Station

A bridge used to connect on-premises or third-party cloud environments with OS Management Hub.

### Grouping

Instances can be grouped when they have the same:

* OS type
* OS release
* Architecture

### Repository Mirroring

Management Stations can mirror software repositories and distribute updates locally.

### Centralized Console

Provides visibility into:

* Instance status
* Patch status
* Compliance
* Security advisories
* Available updates

### Updates

Updates can be:

* Applied immediately
* Scheduled for later

### Reports

Real-time compliance reports can be reviewed and downloaded.

---

# 🧠 Exam Questions

### 1. What is the purpose of grouping instances?

To simplify fleet management and apply management operations consistently across systems with the same OS type, release, and architecture.

### 2. What is deployed on each managed instance?

A **management agent**.

### 3. What does the management agent do?

It gathers information about the managed instance, such as patch and compliance status, and communicates with OS Management Hub.

### 4. What is a Management Station?

A bridge between on-premises or third-party cloud instances and OS Management Hub.

### 5. Why does a Management Station mirror the software repository?

To locally distribute updates and **reduce bandwidth usage**.

### 6. Do external managed instances need direct access to the OCI service?

According to this architecture, **no**. They communicate through the Management Station.

### 7. Can OS Management Hub manage on-premises systems?

**Yes.**

### 8. Can it manage systems in third-party clouds?

**Yes**, such as AWS and Azure.

### 9. Can updates be scheduled?

**Yes.**

### 10. Can compliance reports be downloaded?

**Yes.**

---

# 🎯 Final Mental Model

The most important concept from this lesson is:

```text
                    OS Management Hub
                           │
                    Centralized View
                           │
          ┌────────────────┴────────────────┐
          ↓                                 ↓
     OCI Instances                    External Systems
          │                                 │
        Agent                        Management Station
                                            │
                                      ┌─────┴─────┐
                                      ↓           ↓
                                  On-Prem       AWS/Azure
                                  Instances     Instances
                                      │           │
                                    Agent       Agent
```

And the workflow is:

```text
Group Systems
     ↓
Deploy Management Agents
     ↓
Connect to OS Management Hub
     ↓
Monitor Compliance
     ↓
Identify Available Updates
     ↓
Apply Immediately or Schedule
     ↓
Generate/Download Reports
```

> **Core idea:** OS Management Hub provides centralized OS and patch management across OCI, on-premises, and third-party clouds. **Management Agents** provide communication with managed systems, while **Management Stations** act as a bridge and local repository for external environments.

# 8. OS Management Hub - Components


## 1. Introduction

**OS Management Hub (OSMH)** is an OCI service designed to centrally manage operating systems, software, patches, security updates, and system health across managed instances.

To understand how OSMH works, you need to know three major areas:

1. **Core OSMH components**
2. **IAM configuration**
3. **Supported operating systems**

A useful high-level model is:

```text
                    OCI
                     │
             OS Management Hub
                     │
       ┌─────────────┼─────────────┐
       │             │             │
    Profiles   Software Sources   Reports
       │             │
       └─────────────┬─────────────┘
                     │
                  Agents
                     │
       ┌─────────────┴─────────────┐
       │                           │
 OCI Managed Instances      External Instances
                             │
                       Management Station
```

---

# 2. Core Components of OS Management Hub

OSMH relies on several components that work together to provide centralized OS management.

The main components are:

* Management Station
* Profiles
* Software Sources
* Management Agents
* Network Configuration
* Ksplice
* Reports

Let's examine each one.

---

## 3. Management Station

A **Management Station** is primarily used when managing systems outside OCI, such as:

* On-premises servers
* Third-party cloud environments

It acts as a bridge between external managed instances and OS Management Hub.

```text
On-Prem / Third-Party Cloud
       │
       │
 Managed Instances
       │
       ▼
Management Station
       │
       ▼
OS Management Hub
       │
       ▼
       OCI
```

The Management Station has two important roles:

### 3.1 Software repository mirroring

It can mirror software repositories and distribute software locally.

This reduces the amount of network traffic between external environments and OCI.

```text
             OCI
              │
      Software Repository
              │
              ▼
     Management Station
              │
       Local Repository
        ┌─────┴─────┐
        ▼           ▼
    Server A     Server B
```

### 3.2 Communication bridge

It also provides communication between external managed instances and OSMH.

**Exam Tip:**

> Management Station = bridge + repository mirror for on-premises and third-party cloud environments.

---

# 4. Profiles

**Profiles** are essentially blueprints for managing systems.

They define configurations that should be applied to managed instances.

They help provide:

* Consistency
* Standardization
* Simplified management

Think of a profile as a predefined configuration:

```text
Profile
   │
   ├── Configuration
   ├── Software settings
   └── Management settings
          │
          ▼
   Managed Instances
```

Instead of configuring every server individually, administrators can use profiles to standardize configurations.

### Mental model

> **Profile = blueprint for system management**

---

# 5. Software Sources

**Software Sources** define which software repositories managed instances should use.

They allow administrators to control and standardize software availability across the environment.

For example:

```text
Software Source
      │
      ├── Oracle Linux Packages
      ├── Security Updates
      └── Bug Fixes
             │
             ▼
      Managed Instances
```

This helps ensure that systems are receiving software from the expected repositories.

### Mental model

> **Software Source = where the instance gets its software**

---

# 6. Management Agents

A **Management Agent** is a software component installed on each instance managed by OSMH.

The agent enables communication between the managed instance and OS Management Hub.

```text
Managed Instance
      │
      ▼
Management Agent
      │
      ▼
OS Management Hub
```

The agent allows OSMH to obtain information about the instance and perform management operations.

For external instances, the architecture can be:

```text
External Instance
      │
      ▼
Management Agent
      │
      ▼
Management Station
      │
      ▼
OS Management Hub
```

### Important distinction

Don't confuse:

* **Management Agent** → software running on the managed instance
* **Management Station** → infrastructure component that bridges external environments to OSMH

---

# 7. Network Configuration

OSMH also requires appropriate network connectivity.

The network configuration must allow the Management Station to communicate with:

1. OS Management Hub
2. Managed instances

Conceptually:

```text
              OS Management Hub
                     ▲
                     │
              Network / Firewall
                     │
                     ▼
            Management Station
                     │
              Network / Firewall
                     │
                     ▼
              Managed Instances
```

Therefore, firewall and network rules are important when configuring OSMH, particularly in hybrid and multicloud environments.

---

# 8. Ksplice

**Ksplice** is an important Oracle technology for applying certain Linux kernel security updates without rebooting the system.

Normally:

```text
Kernel Update
     │
     ▼
   Reboot
     │
     ▼
Updated Kernel
```

With Ksplice:

```text
Kernel Security Update
          │
          ▼
       Ksplice
          │
          ▼
Running System
   without reboot
```

This improves:

* Availability
* Security
* Operational continuity

### Exam Tip

Remember:

> **Ksplice = kernel updates without reboot**

It is particularly valuable for systems where downtime is undesirable.

---

# 9. OS Management Hub Reports

OSMH provides reports that give administrators visibility into their managed environment.

The transcript identifies three important areas.

### Software updates

Shows the update status across instances.

### Security vulnerabilities

Helps identify potential security risks and determine which systems require attention.

### System health

Provides visibility into the overall state and health of managed systems.

Conceptually:

```text
                 OS Management Hub
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
         Updates   Vulnerabilities  Health
             │          │          │
             └──────────┼──────────┘
                        ▼
                    Reporting
```

---

# 10. IAM in OS Management Hub

Before configuring OSMH, you need to configure **IAM (Identity and Access Management)**.

IAM controls:

* Who can manage OSMH
* Which resources can interact with OSMH
* Which actions are permitted

The three important IAM concepts in this lesson are:

```text
IAM
 │
 ├── User Groups
 │
 ├── Dynamic Groups
 │
 └── Policies
```

---

# 11. User Groups

A **user group** defines which users or administrators can access and manage OSMH.

For example:

```text
User Group:
OS Management Hub Admins

        │
        ├── Administrator A
        ├── Administrator B
        └── Administrator C
```

You could create an administrative group such as:

**OS Management Hub Admins**

This group can receive permissions to administer OSMH across the tenancy.

You can also create more restrictive groups.

For example:

```text
OSMH Admins
     │
     └── Full administration

OSMH Operators
     │
     └── Limited management

OSMH Viewers
     │
     └── Read-only access
```

This follows the principle of providing users only the permissions they need.

---

# 12. Dynamic Groups

A **Dynamic Group** is used to automatically group OCI resources based on matching rules.

For OSMH, dynamic groups can identify resources that need to interact with the service.

For example:

```text
Dynamic Group
      │
      │ Rule
      ▼
Compartment A
      │
      ├── Instance 1
      ├── Instance 2
      └── Instance 3
```

If another instance is created in the matching compartment:

```text
Compartment A
      │
      ├── Instance 1
      ├── Instance 2
      ├── Instance 3
      └── Instance 4  ← automatically included
```

Similarly, when an instance is removed, it no longer matches the rule.

### Key benefit

Dynamic groups eliminate the need to manually maintain membership.

> **Dynamic Group = automatically selected OCI resources based on rules**

---

# 13. Dynamic Groups for Non-OCI Instances

OSMH can also manage instances outside OCI.

For non-OCI instances, the dynamic group rules include the **Management Agent resource** in the appropriate compartment.

Conceptually:

```text
On-Premises Server
       │
       ▼
Management Agent
       │
       ▼
Dynamic Group
       │
       ▼
OS Management Hub
```

This allows OSMH to manage non-OCI systems through their management agents.

---

# 14. IAM Policies

Policies define **what users, groups, and resources are allowed to do**.

The architecture can be summarized as:

```text
Dynamic Groups
      │
      │ Policy
      ▼
Managed Instance Agents
      │
      ▼
OS Management Hub

User Groups
      │
      │ Policy
      ▼
OS Management Hub Administration
```

There are two major categories discussed in the lesson:

1. Policies for dynamic groups
2. Policies for the user group managing OSMH

---

# 15. Dynamic Group Policy

The dynamic group policy allows agents running on managed instances to interact with OSMH.

The important concept is **managed instance access**.

In simplified form:

```text
Managed Instance
      │
      ▼
Management Agent
      │
      │ IAM permission
      ▼
OS Management Hub
```

Without the appropriate IAM permission, the agent cannot perform the required interactions with the service.

### Exam Tip

If the question asks:

> Which IAM mechanism allows managed instances/agents to interact with OS Management Hub?

Think:

**Dynamic Group + IAM Policy**

---

# 16. User Group Policies

The user group responsible for administering OSMH needs appropriate permissions.

The lesson identifies three important policy areas.

### Policy 1 — OSMH administration

The administrative user group receives permission to manage OSMH resources across the tenancy.

Conceptually:

```text
OS Management Hub Admins
            │
            ▼
   Manage OSMH Resources
            │
            ▼
         Tenancy
```

---

## 17. Management Agent and Agent Key Permissions

The second and third policies relate to the Management Station.

They allow users to manage:

* Management Agents
* Agent Keys

within the tenancy.

Conceptually:

```text
OSMH Administrator
       │
       ├── Manage Management Agents
       │
       └── Manage Agent Keys
```

These permissions are important when configuring management for external environments.

---

# 18. Tenancy-Level vs Compartment-Level Permissions

OSMH permissions can be scoped more narrowly to compartments.

For example:

```text
Tenancy
 │
 ├── Compartment A
 │     ├── Instances
 │     └── Management resources
 │
 └── Compartment B
       ├── Instances
       └── Management resources
```

Instead of giving access across the entire tenancy, you can restrict permissions to a specific compartment.

However, there is an important detail from the lesson:

> If permissions are scoped at the compartment level, read access to **profiles and software sources** must still be granted at the **tenancy level**.

Why?

Because this is required for:

* Replicating software sources
* Using service-provided profiles

### Exam Tip

This is an easy detail to miss:

**Compartment-level permissions → profiles and software sources still require tenancy-level read access.**

---

# 19. Complete IAM Mental Model

Put everything together:

```text
                    IAM
                     │
          ┌──────────┴──────────┐
          │                     │
     User Groups          Dynamic Groups
          │                     │
          │                     │
          ▼                     ▼
   Human Administrators    Managed Resources
          │                     │
          │                     │
          └──────────┬──────────┘
                     ▼
              IAM Policies
                     │
                     ▼
          OS Management Hub
```

The distinction is critical:

| IAM Component      | Purpose                             |
| ------------------ | ----------------------------------- |
| User Group         | Controls human users                |
| Dynamic Group      | Automatically groups resources      |
| Policy             | Defines allowed actions             |
| Management Agent   | Software running on managed systems |
| Management Station | Bridge for external environments    |

---

# 20. Supported Operating Systems

The lesson also highlights an important limitation: **supported platforms differ depending on where the instance runs.**

### OCI

OSMH supports:

* Oracle Linux
* Specific Windows Server versions

for OCI instances.

### On-Premises / Third-Party Cloud

For external environments, the lesson specifies support for:

* Oracle Linux 7
* Oracle Linux 8
* Oracle Linux 9

So the distinction is:

| Environment       | Supported Platforms                             |
| ----------------- | ----------------------------------------------- |
| OCI               | Oracle Linux + specific Windows Server versions |
| On-premises       | Oracle Linux 7, 8, 9                            |
| Third-party cloud | Oracle Linux 7, 8, 9                            |

**Exam Tip:** Pay attention to the environment. Don't assume that every OS supported in OCI is also supported for on-premises or third-party cloud instances.

---

# 21. Complete OSMH Architecture

Putting all components together:

```text
                         OCI
                          │
                  ┌───────▼────────┐
                  │ OS Management   │
                  │      Hub        │
                  └───────┬────────┘
                          │
          ┌───────────────┼────────────────┐
          │               │                │
          ▼               ▼                ▼
      Profiles     Software Sources      Reports
          │               │                │
          └───────────────┼────────────────┘
                          │
                    Management
                       Agents
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
       OCI Instances           External Systems
                                      │
                                      ▼
                              Management Station
                                      │
                              ┌───────┴───────┐
                              │               │
                         Repository      Managed Agents
                         Mirroring             │
                                              ▼
                                           Servers
```

And IAM controls access to this entire architecture:

```text
                 IAM
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
 User Groups           Dynamic Groups
       │                     │
       ▼                     ▼
 Administrators       Managed Resources
       │                     │
       └──────────┬──────────┘
                  ▼
               Policies
                  │
                  ▼
          OS Management Hub
```

---

# 22. Key Component Comparison

| Component                 | Main Purpose                                                 |
| ------------------------- | ------------------------------------------------------------ |
| **Management Station**    | Bridge external environments to OSMH and mirror repositories |
| **Profile**               | Blueprint for system management configuration                |
| **Software Source**       | Defines software repositories available to instances         |
| **Management Agent**      | Enables communication between managed instance and OSMH      |
| **Network Configuration** | Provides required connectivity and firewall access           |
| **Ksplice**               | Applies supported Linux kernel updates without reboot        |
| **Reports**               | Provide update, vulnerability, and health visibility         |
| **User Group**            | Controls administrator/user permissions                      |
| **Dynamic Group**         | Automatically groups resources based on rules                |
| **Policy**                | Defines permitted actions                                    |

---

# 23. Most Important Exam Concepts

### 1. Management Station

Remember:

> **External environment → Management Station → OS Management Hub**

It is particularly important for:

* On-premises
* Third-party cloud

---

### 2. Management Agent

Remember:

> **Agent runs on the managed instance.**

It enables communication with OSMH.

---

### 3. Profile

Remember:

> **Profile = blueprint/configuration**

---

### 4. Software Source

Remember:

> **Software Source = repository/software origin**

---

### 5. Ksplice

Remember:

> **Ksplice = Linux kernel updates without reboot**

---

### 6. User Group vs Dynamic Group

This is a very important IAM distinction:

```text
User Group
   ↓
Humans / administrators

Dynamic Group
   ↓
OCI resources / instances / agents
```

---

### 7. Policy

Remember:

> **Policy determines what the group/resource is allowed to do.**

---

### 8. Dynamic Groups are automatic

A dynamic group can automatically include or exclude resources based on matching rules.

```text
Rule
 │
 ├── Instance A ✓
 ├── Instance B ✓
 ├── Instance C ✗
 └── Instance D ✓
```

You don't manually add individual resources to the dynamic group.

---

### 9. External instances

For external systems:

```text
External Instance
      ↓
Management Agent
      ↓
Management Station
      ↓
OS Management Hub
```

---

# 24. Exam Questions

### Question 1

**What is the primary purpose of a Management Station?**

A. Store compute instance boot volumes
B. Act as a bridge for external managed instances and mirror software repositories
C. Replace IAM policies
D. Create OCI user accounts

**Answer: B**

---

### Question 2

**Which component is installed on a managed instance?**

A. Management Station
B. Management Agent
C. User Group
D. Software Source

**Answer: B**

---

### Question 3

**What is the purpose of a Profile?**

A. Define management configuration for systems
B. Provide network connectivity
C. Store IAM credentials
D. Replace a Management Agent

**Answer: A**

---

### Question 4

**What does Ksplice provide?**

A. Automatic VM creation
B. Kernel updates without reboot for supported Linux updates
C. Repository mirroring
D. IAM authentication

**Answer: B**

---

### Question 5

**Which IAM mechanism automatically groups OCI resources based on rules?**

A. User Group
B. Dynamic Group
C. Tenancy
D. Compartment

**Answer: B**

---

### Question 6

**Which IAM construct controls what users and resources are allowed to do?**

A. Policy
B. Profile
C. Management Station
D. Software Source

**Answer: A**

---

### Question 7

**What is the role of a Software Source?**

A. Define which repositories instances should access
B. Manage IAM users
C. Provide kernel patches without reboot
D. Replace the Management Station

**Answer: A**

---

### Question 8

**What is the correct architecture for an external instance?**

A.

```text
Instance → IAM → OCI Compute
```

B.

```text
Instance → Management Agent → Management Station → OSMH
```

C.

```text
Instance → Profile → IAM
```

D.

```text
Instance → Ksplice → Management Station
```

**Answer: B**

---

# 25. Final Mental Model

Think of **OS Management Hub** as a centralized operating-system management platform.

```text
                    OS MANAGEMENT HUB
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
     Profiles       Software Sources       Reports
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                      Management
                         Agents
                           │
             ┌─────────────┴─────────────┐
             │                           │
          OCI                         External
        Instances                    Instances
                                       │
                                       ▼
                              Management Station
                                       │
                                       ▼
                                      OSMH
```

And remember the IAM side separately:

```text
            IAM
             │
      ┌──────┴──────┐
      │             │
 User Groups   Dynamic Groups
      │             │
   Humans        Resources
      │             │
      └──────┬──────┘
             ▼
          Policies
             │
             ▼
       OSMH Permissions
```

### The 7 components to memorize

**Management Station → Profiles → Software Sources → Agents → Network → Ksplice → Reports**

And the **3 IAM concepts**:

**User Groups → Dynamic Groups → Policies**

If you can clearly distinguish **Management Agent vs Management Station**, **User Group vs Dynamic Group**, and **Profile vs Software Source**, you have the core concepts from this lesson well covered.


# 9. OS Management Hub for OCI Instances


## Lesson Overview
This lesson explains how to configure the OS Management Hub (OSMH) service for OCI compute instances. It covers the end-to-end workflow: verifying network connectivity, setting up software sources, configuring profiles, and registering instances so they appear as managed instances in OSMH.

## Learning Objectives
By the end of this lesson, you should be able to:

- Describe the prerequisites for using OS Management Hub with OCI instances.
- Verify network configuration for private and public subnets.
- Explain the three types of software sources.
- Configure profiles to standardize instance registration.
- Register an OCI instance with OS Management Hub.
- Confirm that an instance appears as a managed instance.

## Prerequisites
Before starting, ensure that:

- OS Management Hub is enabled in your tenancy.
- Required IAM policies and dynamic groups are already in place.
- You have a working compartment and compute instances to manage.
- For Windows instances, security rules allow access to Windows Update servers.

## Scenario
Suppose you want to manage four compute instances in your working compartment using OS Management Hub. The service is already enabled in your tenancy, and all required IAM policies and dynamic groups are configured. You now need to prepare the environment and register the instances.

## Workflow Overview
The configuration workflow has three main stages:

1. Verify network configuration.
2. Set up software sources and profiles.
3. Create and register compute instances with OSMH.

---

## 1. Verify Network Configuration
Network connectivity is required for instances to communicate with OS Management Hub and external update services.

### Private Subnet
If your instances are in a private subnet, you need one of the following:

- A VCN connected to a **service gateway** with the **All region** label in the Oracle Services network.
- A **NAT gateway** configured for the VCN to allow outbound internet access.

### Public Subnet
If your instances are in a public subnet, you need an **internet gateway** so the instances can communicate with required external services.

### Windows Instances
For Windows instances, make sure security lists or network security groups allow access to Windows Update servers. Open the necessary ports and IP addresses so Windows updates can function properly.

---

## 2. Set Up Software Sources
Software sources are the first level of control over the content available to instances managed by OS Management Hub.

A software source is a collection of packages and modules, similar to repositories used for updates. Once added to OS Management Hub, it is available across all compartments, regions, and management stations. This helps administrators control which packages can be installed without manually setting up repositories.

You must add **at least one vendor software source** before registering any instances.

### Types of Software Sources

| Type | Description | Key Use |
|---|---|---|
| Vendor | Basic repository of all software provided by the OS vendor. It is the foundation for other software sources. | Required before registering instances. |
| Custom | Starts with a vendor software source and applies filters to include or exclude specific packages. | Tailor repositories to specific instance needs. |
| Versioned Custom | Similar to a custom source, but assigned a specific version number. Once created, its contents cannot be modified. | Maintain consistency across development, testing, and production lifecycle environments. |

---

## 3. Configure Profiles
Profiles simplify and standardize instance registration. Instead of manually configuring each instance, you can use a profile to apply the same settings to multiple instances at once.

A profile acts as a template that defines:

- **Software sources** – locations from which updates and packages are retrieved.
- **Lifecycle stage membership** – where an instance fits in the lifecycle, such as development, testing, or production.
- **Group membership** – which groups an instance belongs to, making it easier to manage and update instances together.

Important notes:

- Profiles only affect instances during the registration process.
- Once an instance is registered, the profile no longer affects it.
- Profiles are location-specific, so verify compatibility with the target environment.

---

## 4. Create and Register Instances
Registering an instance with OS Management Hub involves three main steps.

### Step 1: Create the Instance
Create the instance based on your required configuration. Ensure the network setup includes the required gateways:

- Service gateway for private subnets, or NAT gateway for outbound internet.
- Internet gateway for public subnets.

### Step 2: Enable the OS Management Hub Agent
From the Oracle Cloud Agent, activate the **OS Management Hub agent plugin**. This plugin allows communication between your instance and the OS Management Hub service.

During activation, select a profile for the instance. The profile automatically applies the necessary configurations, including:

- Software sources
- Lifecycle stage membership
- Group membership

Once complete, the instance becomes ready for centralized management and appears as a managed instance in OS Management Hub.

### Step 3: Verify the Oracle Cloud Agent Version
Verify the version of the Oracle Cloud Agent. Run the documented command to install or update to the latest version to ensure compatibility. This is especially useful when registering existing OCI instances.

After confirming the agent version, enable the OS Management Hub agent plugin. Within a few minutes, the instance should appear in the **Managed Instances** list and be ready for management through OS Management Hub.

---

## Knowledge Check

1. What must be added before registering any instance with OS Management Hub?  
   **Answer:** At least one vendor software source.

2. Which software source type cannot be modified after creation?  
   **Answer:** Versioned custom software source.

3. What settings can a profile define?  
   **Answer:** Software sources, lifecycle stage membership, and group membership.

4. When does a profile affect an instance?  
   **Answer:** Only during the registration process.

5. What plugin must be enabled for an instance to communicate with OS Management Hub?  
   **Answer:** The OS Management Hub agent plugin in Oracle Cloud Agent.

6. What network option is needed for a private subnet?  
   **Answer:** A service gateway with the All region label in the Oracle Services network, or a NAT gateway for outbound internet access.

7. What network option is needed for a public subnet?  
   **Answer:** An internet gateway.

---

## Summary
In this lesson, you learned the workflow for configuring OS Management Hub for OCI instances. You reviewed network requirements, software source types, profile configuration, and the steps to register an instance. Once registered, the instance appears in the Managed Instances list and can be managed centrally through OS Management Hub.


# 10. Run Command


## Lesson Overview
This lesson introduces the **Run Command** feature. Run Command allows you to remotely configure, manage, and troubleshoot compute instances by running scripts directly within the instance.

## Learning Objectives
By the end of this lesson, you should be able to:

- Define what Run Command is.
- Identify the supported operating systems.
- Describe how scripts run on Linux and Windows instances.
- Explain script and output size limits.
- List common use cases for Run Command.

---

## What Is Run Command?
Run Command lets you remotely configure, manage, and troubleshoot compute instances by running scripts within the instance.

A key benefit is that you can run commands on an instance **even when the instance does not have SSH access or open inbound ports**.

---

## Supported Platforms
Run Command is supported on compute instances that use platform images.

### Supported
- Oracle Autonomous Linux
- Oracle Linux
- CentOS
- Windows Server

### Not Supported
- Ubuntu

---

## Script Execution Environment
The script execution environment depends on the instance operating system:

| Instance OS | Default Script Environment |
|---|---|
| Linux | Bash shell |
| Windows | Batch file |

---

## Script and Output Limits
There are limits to what you can upload and retrieve directly in plain text.

| Item | Limit | Workaround for Larger Size |
|---|---|---|
| Script file uploaded directly in plain text | 4 KB | Save the file in Object Storage |
| Script output written as plain text | Last 1 KB | Save the output to Object Storage |

---

## Common Use Cases
Run Command can be used for tasks such as:

- Automating tasks.
- Configuring secondary virtual network interface cards (VNICs).
- Troubleshooting SSH connectivity.

---

## Knowledge Check

1. What can Run Command do?  
   **Answer:** Remotely configure, manage, and troubleshoot compute instances by running scripts within the instance.

2. Does Run Command require SSH access or open inbound ports?  
   **Answer:** No. It can run commands even when the instance does not have SSH access or open inbound ports.

3. Which operating systems are supported?  
   **Answer:** Oracle Autonomous Linux, Oracle Linux, CentOS, and Windows Server.

4. Which operating system is not supported?  
   **Answer:** Ubuntu.

5. What environment runs scripts on Linux instances?  
   **Answer:** Bash shell.

6. What environment runs scripts on Windows instances?  
   **Answer:** Batch file.

7. What is the maximum plain text script size that can be uploaded directly?  
   **Answer:** 4 KB.

8. What is the plain text output limit?  
   **Answer:** The last 1 KB.

9. How can you handle larger scripts or outputs?  
   **Answer:** Save them in Object Storage.

10. Name two example uses of Run Command.  
    **Answer:** Configuring secondary VNICs and troubleshooting SSH connectivity.

---

## Summary
Run Command provides a way to run scripts on supported compute instances without needing SSH access or open inbound ports. Remember that it supports Oracle Autonomous Linux, Oracle Linux, CentOS, and Windows Server, but not Ubuntu. Linux scripts run in Bash by default, while Windows scripts run as batch files. Keep the 4 KB script limit and 1 KB plain text output limit in mind, and use Object Storage for larger files or outputs.

# 11. Instance Console Connection


## Lesson Overview
This lesson introduces **Instance Console Connection** in OCI. An instance console connection gives you a display of what is happening during the boot process so you can remotely troubleshoot malfunctioning instances.

This is a special troubleshooting feature, not something you use for normal operations.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what an instance console connection is.
- Identify the two ways to launch a console connection.
- Differentiate between serial console connection and VNC console connection.
- Describe common use cases for instance console connections.

---

## What Is an Instance Console Connection?
An instance console connection provides a display of the instance boot process. It allows you to remotely troubleshoot instances that are malfunctioning or unresponsive.

It is intended for **troubleshooting only**, not for normal day-to-day operations.

---

## Connection Options
There are two options for launching a console connection:

| Option | Description |
|---|---|
| Cloud Shell connection | Automatically creates the instance console connection and a temporary SSH key. |
| Local connection | Requires you to generate an SSH key pair or upload your own public key. |

---

## Types of Instance Console Connections

### 1. Serial Console Connection
- Mainly used for **Linux servers** and other CLI-based operating systems.
- After creating the console connection, you connect to the serial console using **SSH**.

### 2. VNC Console Connection
- Commonly used for servers with a **graphical user interface (GUI)**.
- Requires setting up a **secure tunnel** to the VNC server on the instance.
- You then connect with a **VNC client**.
- **Note:** Cloud Shell cannot be used for VNC console connections. Cloud Shell can only be used for serial console connections.

---

## Common Use Cases
Once connected through an instance console connection, you can:

- Edit system configuration files.
- Add or reset SSH keys for the **OPC user**.
- Troubleshoot an imported or customized image that is not booting successfully.
- Troubleshoot an instance that was working fine but suddenly stops responding.

---

## Knowledge Check

1. What is the purpose of an instance console connection?  
   **Answer:** To display what is happening during the boot process and remotely troubleshoot malfunctioning instances.

2. Is an instance console connection used for normal operations?  
   **Answer:** No. It is a special case used for troubleshooting.

3. What are the two options for launching a console connection?  
   **Answer:** Cloud Shell connection and local connection.

4. What does Cloud Shell integration automatically create?  
   **Answer:** The instance console connection and a temporary SSH key.

5. What is required for a local connection?  
   **Answer:** You must generate an SSH key pair or upload your own public key.

6. Which type of console connection is mainly used for Linux and CLI-based systems?  
   **Answer:** Serial console connection.

7. How do you connect to a serial console?  
   **Answer:** Using SSH.

8. Which type of console connection is used for GUI-based servers?  
   **Answer:** VNC console connection.

9. Can Cloud Shell be used for VNC console connections?  
   **Answer:** No. Cloud Shell can only be used for serial console connections.

10. Name two tasks you can perform with a console connection.  
    **Answer:** Editing system configuration files and adding or resetting SSH keys for the OPC user.

---

## Summary
Instance Console Connection helps you troubleshoot instances by showing the boot process and allowing remote access when normal access methods are unavailable. You can launch it through Cloud Shell or a local connection. Use serial console connections for Linux and CLI-based systems, and VNC console connections for GUI-based systems. Remember that Cloud Shell works only with serial console connections. This feature is designed for troubleshooting, not routine operations.

# 12. Infrastructure Maintenance


## Lesson Overview
This lesson explains how Oracle Cloud Infrastructure (OCI) performs routine maintenance on the physical infrastructure that supports virtual machine instances. It covers the three migration options OCI offers to minimize disruption: live migration, reboot migration, and manual migration. It also describes how OCI recovers instances when underlying infrastructure fails.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain why infrastructure maintenance is necessary.
- Describe live migration and its limitations.
- Explain reboot migration and how to control downtime.
- Identify when manual migration is required.
- Describe how OCI recovers standard VMs and dense I/O VMs after infrastructure failure.

---

## Why Maintenance Matters
Maintenance is a necessary part of any environment. OCI performs routine maintenance on the physical infrastructure for virtual machine instances. To reduce inconvenience, OCI offers different options to relocate virtual machines:

1. Live migration
2. Reboot migration
3. Manual migration

---

## 1. Live Migration
During an infrastructure maintenance event, OCI live migrates supported virtual machine instances from the physical VM host that needs maintenance to a healthy VM host.

Key points:

- There is **minimal disruption** to running instances.
- Infrastructure maintenance events are emitted when live migration begins and ends.
- Live migration is only supported by **Linux operating systems**.
- It is restricted to **specific shapes**.

---

## 2. Reboot Migration
If a virtual machine instance does not support live migration, OCI schedules a due date for reboot migration within **14 to 16 days** and sends you a notification.

How it works:

- If you do **not** proactively reboot the instance before the due date, the instance is stopped, migrated to a healthy host, and restarted.
- There is a **short downtime** during the migration.
- You can control when the downtime occurs by proactively reboot migrating the instance before the maintenance due date.

Important note:

- Rebooting the operating system is **not** the same as rebooting the instance from the Console, CLI, or API.
- An operating system reboot does **not** trigger the migration.

---

## 3. Manual Migration
Sometimes manual migration is required.

When manual migration applies:

- For instances **without a date** in the reboot maintenance field, you must move the instance manually.
- In this scenario, the instance must be **terminated and recreated**.

Important reminder:

- When it is time to terminate, do **not** forget to **preserve the boot volume**.

---

## Infrastructure Failure Recovery
When the underlying infrastructure of a virtual machine instance fails, OCI automatically attempts to recover the instance.

### Standard Virtual Machine Instances
- Recovered using **reboot migration**.
- OCI automatically restores the virtual machine on a healthy host.

### Dense I/O VMs
- Recovered by rebooting the instance on the **same physical host**.
- If recovering the dense I/O instance on the same physical host is not possible, OCI notifies you to delete or terminate the instance within **14 days**.
- If you do not delete the instance before the deadline:
  - OCI disables the instance on the deadline.
  - OCI deletes it within the next **seven days**.

Preserved volumes:

- The **boot volume** and **remote-attached data volumes** are preserved.

---

## Comparison of Migration Options

| Migration Type | Disruption | When Used | Key Notes |
|---|---|---|---|
| Live Migration | Minimal | Supported instances during infrastructure maintenance | Linux only; specific shapes; events emitted at start and end |
| Reboot Migration | Short downtime | Instances that do not support live migration | Due date in 14–16 days; proactive reboot controls downtime |
| Manual Migration | Requires terminate and recreate | Instances without a reboot maintenance date | Preserve boot volume before termination |

---

## Knowledge Check

1. What are the three migration options for infrastructure maintenance?  
   **Answer:** Live migration, reboot migration, and manual migration.

2. What is live migration?  
   **Answer:** OCI migrates supported VM instances from a physical host needing maintenance to a healthy host with minimal disruption.

3. Which operating system supports live migration?  
   **Answer:** Linux.

4. What happens if an instance does not support live migration?  
   **Answer:** OCI schedules a due date for reboot migration within 14 to 16 days and sends a notification.

5. How can you control when reboot migration downtime occurs?  
   **Answer:** Proactively reboot migrate the instance before the maintenance due date.

6. Does rebooting the operating system trigger migration?  
   **Answer:** No. An OS reboot does not trigger migration.

7. When is manual migration required?  
   **Answer:** For instances without a date in the reboot maintenance field.

8. What must you remember before terminating an instance for manual migration?  
   **Answer:** Preserve the boot volume.

9. How are standard VM instances recovered after infrastructure failure?  
   **Answer:** Using reboot migration, which automatically restores the VM on a healthy host.

10. How are dense I/O VMs recovered?  
    **Answer:** By rebooting the instance on the same physical host. If that is not possible, OCI notifies you to delete or terminate it within 14 days.

11. What happens if you do not delete a dense I/O instance before the deadline?  
    **Answer:** OCI disables the instance on the deadline and deletes it within the next seven days.

12. What volumes are preserved during dense I/O failure recovery?  
    **Answer:** The boot volume and remote-attached data volumes.

---

## Summary

OCI performs routine maintenance on physical infrastructure and offers live, reboot, and manual migration options. Live migration provides minimal disruption for supported Linux instances and specific shapes. Reboot migration gives you a 14–16 day window to control downtime. Manual migration requires terminating and recreating the instance while preserving the boot volume. When infrastructure fails, standard VMs use reboot migration, while dense I/O VMs attempt recovery on the same host. If that fails, OCI follows a 14-day notification and deletion process while preserving boot and remote-attached data volumes.

# 13. Shielded Instances


## Lesson Overview
This lesson introduces **shielded instances** in Oracle Cloud Infrastructure (OCI). Shielded instances protect virtual machines and bare metal instances against low-level threats such as rootkits and bootkits.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what shielded instances protect against.
- Describe how to enable a shielded instance.
- Identify the three main features of shielded instances.
- Differentiate Secure Boot, Measured Boot, and Trusted Platform Module.
- Explain the role of Platform Configuration Registers (PCRs).
- State availability and cost considerations.

---

## What Are Shielded Instances?
Threats like **rootkits** and **bootkits** can have kernel-level privileges, infect firmware and the operating system, and are very difficult to detect.

Shielded instances protect **virtual machines** and **bare metal instances** against these low-level threats.

---

## Enabling Shielded Instances
Enabling shielded instances is simple. Follow the standard instance deployment flow.

1. Choose an image and shape that support shielded instances.
   - Supported images and shapes have a **shield icon** next to them.
2. In the advanced options, enable **Secure Boot** and **Measured Boot**.
3. For virtual machines, enabling **Measured Boot** automatically enables **Trusted Platform Module (TPM)** as well.

---

## Core Features of Shielded Instances
Shielded instances use a combination of:

- Secure Boot
- Measured Boot
- Trusted Platform Module (TPM)

| Feature | Description | Availability |
|---|---|---|
| Secure Boot | A Unified Extensible Firmware Interface (UEFI) feature that prevents unauthorized bootloaders and operating systems from booting. Boot components that are not properly signed are not allowed to run, preventing the system from booting. | Available on all supported bare metal and virtual machine instances. |
| Measured Boot | Complements and enhances Secure Boot by storing measurements of boot components, such as bootloaders, drivers, and operating systems. It verifies that these measurements do not change from one boot to the next. | Only available on VM instances. |
| Trusted Platform Module | A specialized security chip used by Measured Boot to store boot measurements securely. Enabling Measured Boot for virtual machines automatically enables the virtual TPM. | Available on all supported bare metal and virtual machine instances. |

These services are provided for the OCI platform **at no charge**.

---

## Platform Configuration Registers (PCRs)
Measurements taken by Measured Boot are stored in **Platform Configuration Registers (PCRs)** inside the Trusted Platform Module.

A PCR is a memory location in the TPM that holds a value summarizing all the measurement results.

---

## Knowledge Check

1. What types of threats do shielded instances protect against?  
   **Answer:** Rootkits and bootkits.

2. What do shielded instances protect?  
   **Answer:** Virtual machines and bare metal instances against low-level threats.

3. How do you know an image or shape supports shielded instances?  
   **Answer:** It has a shield icon next to it.

4. Where do you enable Secure Boot and Measured Boot?  
   **Answer:** In the advanced options during instance deployment.

5. What happens when you enable Measured Boot for a virtual machine?  
   **Answer:** Trusted Platform Module is automatically enabled.

6. What is Secure Boot?  
   **Answer:** A UEFI feature that prevents unauthorized bootloaders and operating systems from booting.

7. What does Secure Boot do with improperly signed boot components?  
   **Answer:** It does not allow them to run, preventing the system from booting.

8. What does Measured Boot do?  
   **Answer:** It stores measurements of boot components and verifies they do not change from one boot to the next.

9. What is Trusted Platform Module?  
   **Answer:** A specialized security chip used by Measured Boot to store boot measurements securely.

10. Where are Measured Boot measurements stored?  
    **Answer:** In Platform Configuration Registers (PCRs) inside the TPM.

11. What is a PCR?  
    **Answer:** A memory location in the TPM that holds a value summarizing all measurement results.

12. Which feature is only available on VM instances?  
    **Answer:** Measured Boot.

13. What is the cost of these services on the OCI platform?  
    **Answer:** They are provided at no charge.

---

## Summary
Shielded instances protect OCI virtual machines and bare metal instances from low-level threats like rootkits and bootkits. You enable them through the standard instance deployment flow by choosing a supported image and shape with a shield icon and enabling Secure Boot and Measured Boot in advanced options. Secure Boot prevents unauthorized boot components from running, Measured Boot verifies boot measurements over time, and TPM securely stores those measurements in PCRs. Secure Boot and TPM are available on supported bare metal and VM instances, while Measured Boot is only available on VMs. These services are provided at no charge.

# 14. Confidential Computing


## Lesson Overview
This lesson introduces **Confidential Computing** in Oracle Cloud Infrastructure (OCI). Confidential Computing protects data while it is loaded in memory, not just at rest or in transit. It uses hardware-level security features to encrypt and isolate data and applications during processing.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what Confidential Computing is.
- Describe how it protects data in use.
- Identify the AMD technologies used for confidential VMs and bare metal servers.
- List the OCI compute shapes that support Confidential Computing.
- Explain the benefits of Confidential Computing.

---

## What Is Confidential Computing?
Before Confidential Computing, all data running in memory was accessible as clear text.

Confidential Computing takes encryption to the next level by securing data while it is loaded in memory, not just at rest or in transit. It protects data in use at the hardware level.

In Confidential Computing:

- Both the data and the application processing the data are encrypted and isolated while the application processes the data.
- Unauthorized access or modification of either the data or the application is prevented.
- The list of trusted parties is minimized, including the operating system, ecosystem partners, and administrators.
- This helps reduce the risk of data exposure.

---

## Technologies Behind Confidential Computing
Confidential Computing is powered by **AMD EPYC processors**.

It uses **AMD Infinity Guard** features:

| Technology | Used For | Description |
|---|---|---|
| Secure Encrypted Virtualization (SEV) | Confidential virtual machines | Enables confidential VMs. |
| Secure Memory Encryption (SME) | Confidential bare metal servers | Enables confidential bare metal servers. |

These features take advantage of security components available in **second and third generation AMD EPYC processors**, available in all OCI **E3 and E4 shapes**.

---

## Supported Compute Shapes
The following compute shapes support Confidential Computing.

### Virtual Machine Compute Shapes
- `VM.Standard.E4.Flex`
- `VM.Standard.E3.Flex`

Supported on **Oracle Linux 7.x or 8.x platform images**.

### Bare Metal Instance Compute Shapes
- `BM.DenseIO.E4.128`
- `BM.Standard.E4.128`
- `BM.Standard.E3.128`

Supported on **any platform image**.

---

## Benefits of Confidential Computing

1. **Improves isolation using real-time encryption**  
   Data and applications are encrypted using a per-VM encryption key generated during VM creation.

2. **Key resides solely in the AMD secure processor**  
   The AMD secure processor is part of the CPU.

3. **Key is not accessible from any application**  
   This includes the VM, the instance, the hypervisor, or Oracle Cloud Infrastructure.

4. **No application changes required**  
   You do not need to change your application to enable confidential VMs.

5. **Little to no performance impact**  
   Applications experience little to no performance impact with Confidential Computing enabled.

---

## Knowledge Check

1. What does Confidential Computing protect?  
   **Answer:** Data while it is loaded in memory, not just at rest or in transit.

2. At what level does Confidential Computing protect data in use?  
   **Answer:** At the hardware level.

3. What is encrypted and isolated during processing?  
   **Answer:** Both the data and the application processing the data.

4. Which processor family powers Confidential Computing in OCI?  
   **Answer:** AMD EPYC processors.

5. Which AMD Infinity Guard feature enables confidential virtual machines?  
   **Answer:** Secure Encrypted Virtualization (SEV).

6. Which AMD Infinity Guard feature enables confidential bare metal servers?  
   **Answer:** Secure Memory Encryption (SME).

7. Which generation of AMD EPYC processors support these features in OCI?  
   **Answer:** Second and third generation AMD EPYC processors.

8. Which VM compute shapes support Confidential Computing?  
   **Answer:** `VM.Standard.E4.Flex` and `VM.Standard.E3.Flex`.

9. Which platform images are supported for confidential VM shapes?  
   **Answer:** Oracle Linux 7.x or 8.x platform images.

10. Which bare metal compute shapes support Confidential Computing?  
    **Answer:** `BM.DenseIO.E4.128`, `BM.Standard.E4.128`, and `BM.Standard.E3.128`.

11. What platform images are supported for confidential bare metal shapes?  
    **Answer:** Any platform image.

12. Where does the per-VM encryption key reside?  
    **Answer:** Solely in the AMD secure processor, which is part of the CPU.

13. Who cannot access the encryption key?  
    **Answer:** Any application, the VM, the instance, the hypervisor, or Oracle Cloud Infrastructure.

14. Does Confidential Computing require application changes?  
    **Answer:** No.

15. What is the performance impact of Confidential Computing?  
    **Answer:** Little to no performance impact.

---

## Summary

Confidential Computing protects data in use at the hardware level by encrypting and isolating both data and applications while they are processed in memory. It uses AMD EPYC processor features such as SEV for confidential VMs and SME for confidential bare metal servers. Supported OCI shapes include `VM.Standard.E4.Flex`, `VM.Standard.E3.Flex`, `BM.DenseIO.E4.128`, `BM.Standard.E4.128`, and `BM.Standard.E3.128`. Benefits include stronger isolation with real-time encryption, a per-VM key stored in the AMD secure processor, no application changes, and little to no performance impact.

