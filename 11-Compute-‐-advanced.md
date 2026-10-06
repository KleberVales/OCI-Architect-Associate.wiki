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

