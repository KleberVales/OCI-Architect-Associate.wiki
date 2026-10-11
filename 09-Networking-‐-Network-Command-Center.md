# 1. Network Command Center Overview
# 2. Inter-Region Latency
# 3. Network Path Analyzer
# 4. Network Visualizer
# 5. Capture filters
# 6. Virtual Test Access Points

---

.\
.\
.\
.\
.

---

# 1. Network Command Center Overview

This lesson provided a high-level overview of **Network Command Center**, an OCI service that delivers a **unified experience for all virtual network monitoring needs** — giving you access to every tool from a single place for **visualizing, monitoring, and troubleshooting** your network. The tools covered include: **Network Visualizer** (interactive visualization of virtual network topology, showing resource interconnections and dependencies), **Network Path Analyzer** (identifies virtual network configuration issues by analyzing configured connectivity), **Flow Logs** (captures network traffic information for monitoring and security), the **Inter-Region Latency Dashboard** (provides a view of network health and metrics across all regions), **Virtual Test Access Points (VTAP)** (mirrors traffic from a designated source to a selected target for troubleshooting, security analysis, and data monitoring), and **Capture Filter** (a set of rules governing what traffic is captured by a VTAP or flow log). This was a 10,000-foot overview, with subsequent lessons diving into some of these services in greater detail.

### What Is Network Command Center?

**Network Command Center** is a tool (or service) that provides a **unified experience for all your virtual network monitoring needs**. It gives you access to all the tools from a **single place**.

These tools help you:
- **Visualize** your network
- **Monitor** your network
- **Troubleshoot** your network

---

### Tools Within Network Command Center

#### 1. Network Visualizer
Provides an **interactive visualization** of your virtual network topology, showing **resource interconnections and dependencies**.

#### 2. Network Path Analyzer
Helps you **identify virtual network configuration issues** by **analyzing the configured connectivity**.

#### 3. Flow Logs
Helps you **capture network traffic information** that supports your **monitoring and security needs**.

#### 4. Inter-Region Latency Dashboard
Provides a **view of network health and metrics** for network service elements **across all regions**.

#### 5. Virtual Test Access Points (VTAP)
Allows you to **mirror all traffic** to or from a **designated source** and send it to a **selected target**. This facilitates:
- **Troubleshooting**
- **Security analysis**
- **Data monitoring**

#### 6. Capture Filter
Contains a **set of rules** governing **what traffic is captured** by a **Virtual Test Access Point (VTAP)** or a **flow log**.

---

# 2. Inter-Region Latency

This lesson explained the **Inter-Region Latency Dashboard** in OCI, a tool that reflects traffic flowing through the **OCI backbone network** — the global private IP network used for communication between regions. The dashboard displays the **average inter-region round-trip latency** for all pairs of regions in an OCI realm, helping customers make **intelligent region selections** for business expansion. It is **not available in single-region realms**, and the latency data is **not specific to your tenancy's workloads** — it provides general visibility to help plan **data transfer and backups**. The dashboard presents **two charts**: the **Current Inter-Region Round-Trip Time** (a real-time snapshot in milliseconds, averaged over the last five minutes and updated every minute — for example, Frankfurt to Ashburn at approximately 97.24 ms), and the **Inter-Region Round-Trip Time** historical view (covering the last 30 days, with selectable source and destination regions for validating network performance). The primary use cases include **network planning** (evaluating the performance impact of different regional selections, alongside factors like disaster recovery, compliance, and data residency), **troubleshooting performance issues** (validating real-time and historic performance), and **monitoring integration** (accessing latency data via the Monitoring API and integrating metrics into on-prem monitoring platforms to receive alerts when latency thresholds are exceeded).

### The OCI Backbone Network

In OCI, there is a concept called the **OCI backbone network** — the **global private IP network** that Oracle Cloud workloads use when communicating **between different regions**.

**Inter-region latency** reflects the traffic flowing through this backbone network.

---

### What Is the Inter-Region Latency Dashboard?

The **Inter-Region Latency Dashboard** displays the **average inter-region round-trip latency** for **all pairs of regions in an OCI realm**.

**Key points:**
- This information helps customers make **intelligent region selections** for business expansion reasons.
- It is **not available in realms that have only one region**.
- The latency information provided is **not specific to your tenancy's workloads** — it provides visibility into latency between all regions to help you **plan scenarios** such as **data transfer and backups**.

---

### The Two Charts

The dashboard shows **two charts**:

#### Chart 1: Current Inter-Region Round-Trip Time

- A **current or real-time snapshot** expressed in **milliseconds**.
- The snapshot is an **average of values over the last five minutes**.
- This view **updates every minute**.

**Example:** To determine the inter-region round-trip time between **Germany Central (Frankfurt)** and **US East (Ashburn)**:
- Each **cell** displays the round-trip time in milliseconds, depending on the **origin and destination pair**.
- For Frankfurt → Ashburn, the latency is around **97.24 milliseconds**.
- This value is based on the **average over the past five minutes**.

#### Chart 2: Inter-Region Round-Trip Time (Historical)

- Also expressed in **milliseconds**.
- Shows a **historical view of the last 30 days**.
- You choose the **source and destination region**, and the dashboard provides a **historic snapshot** of the last 30 days.
- This historical data can be used to **validate network performance**.

---

### Use Cases

#### 1. Network Planning
Region selection is influenced by many factors, including:
- **Disaster recovery**
- **Compliance**
- **Data residency**
- **Performance**

Using the Inter-Region Latency Dashboard, you can:
- Determine the **performance impact** of different regional selections.
- Make the **optimal selection** for your cloud deployment.

#### 2. Troubleshooting Performance Issues
You can validate network performance — both **real-time** and **historic** — using the dashboard.

#### 3. Monitoring Integration
- Latency information is available through the **Monitoring API**.
- You can **integrate metrics into your on-prem monitoring platform**.
- This enables you to be **notified whenever defined latency thresholds are exceeded**.

---

# 3. Network Path Analyzer

This lesson introduced **Network Path Analyzer**, an OCI Command Center tool that identifies **connectivity problems** using **automated configuration analysis** of routing and security rules, along with queries to networking constructs to check reachability. It offers **hop-by-hop path visualization** and supports both **bi-directional** (forward and return path) and **uni-directional** analysis. Key features include precisely pinpointing routing and security configuration issues, supporting connectivity to the **Oracle Services Network** via service gateway or private endpoint, examining configuration instead of sending actual traffic to confirm reachability, and being completely **free** regardless of how many analyses you run. It supports scenarios spanning **within OCI, OCI to on-premises, and OCI to internet**. Two example scenarios illustrated its value: an OCI-to-OCI cross-VCN connection failing due to a **misconfigured security list** (status: unreachable), and an OCI-to-internet connection failing due to **no route and a restrictive egress rule** blocking access to Google Public DNS — both fixable by adjusting the relevant route and security rules. The primary use cases are **troubleshooting routing and security misconfigurations** (reducing MTTR for connectivity outages), **on-demand validation of logical network paths** (verifying connectivity works as intended before onboarding production applications, avoiding deployment delays), and **proactive verification** of routing and security policy configurations.

### What Is Network Path Analyzer?

**Network Path Analyzer** is a **Command Center tool** that **identifies connectivity problems**.

#### How It Works

It uses **automated configuration analysis**:
- Analyzes **routing rules** and **security rules**.
- Queries **networking constructs** to look for the configuration that allows it to **check reachability**.

#### Key Capabilities

- Provides **hop-by-hop path visualization**.
- Supports both **bi-directional** and **uni-directional** analysis.
  - **Bi-directional** means both the **forward and return path**.

---

### Features

- **Precisely points out** routing and security configuration issues.
- Supports connectivity to the **Oracle Services Network** via **service gateway** or **private endpoint**.
- **No actual traffic is sent** — instead, the **configuration is examined** and used to **confirm reachability**.
- The service is **free** — it incurs **no cost**, no matter how many analyses you run.
- Supports different **scenarios**:
  - Source and destination **within OCI**
  - **Across OCI and on-premises**
  - **Across OCI and the internet**

---

### Example Scenarios

#### Scenario 1: OCI-to-OCI (Across VCNs)

Two instances in **different VCNs** try to connect, with both VCNs connected to a **Dynamic Routing Gateway (DRG)** via **VCN attachments**.

- **Problem:** Traffic from the DRG and compute via the VCN to the attachment is **denied**.
- **Cause:** The **security list is misconfigured**.
- **Result:** Status shows **unreachable**.

#### Scenario 2: OCI-to-Internet

Communication between **OCI resources** and **internet resources** is analyzed.

- **Problem:** No route is configured, and an **egress rule is denying access** to the **Google Public DNS server**.
- **Fix:** Quickly configure the required **route and security rules** to resolve the issue.

---

### Use Cases

#### 1. Troubleshooting Routing and Security Misconfigurations
Identify misconfigurations causing connectivity issues — this **significantly reduces the mean time to resolution (MTTR)** for such outages.

#### 2. On-Demand Validation of Logical Network Paths
Validate network paths to **match intent** and **verify connectivity** works as expected **before onboarding production applications** — avoiding delays in actual application deployment.

#### 3. Proactive Verification
Users can **proactively verify and validate** network routing and security policy configurations.

---


# 4. Network Visualizer
# 5. Capture filters
# 6. Virtual Test Access Points

