# 1. Module Overview
# 2. Network Command Center Overview
# 3. Inter-Region Latency
# 4. Network Path Analyzer
# 5. Network Visualizer
# 6. Capture filters
# 7. Virtual Test Access Points

---

.\
.\
.\
.\
.

---

# 1. Module Overview

# 2. Network Command Center Overview

### 1. What is it?

The **Network Command Center** is a service that offers a **unified experience** for monitoring virtual networks. The central idea is: instead of using various scattered tools, you access everything in **one single place**.

The tools help in three areas:

- **Visualizing** the network
- **Monitoring** the network
- **Troubleshooting**


### 2. The tools

#### 🗺️ Network Visualizer
Interactively displays the topology of your virtual network: what resources exist, how they are **interconnected**, and what the **dependencies** are between them.

*Think of it as a "map" of your network.*

#### 🔍 Network Path Analyzer
Helps **identify configuration problems** by analyzing the connectivity you have configured.

*Example: "Why can't machine A talk to machine B?" It analyzes the path and points out where the configuration is blocking or incorrect.*

#### 📋 Flow Logs
Record **information about network traffic**, supporting **monitoring and security** needs.

*Think of it as a "history" of who communicated with whom.*

#### 🌐 Inter-region Latency Dashboard
Provides a view of the **network health and metrics** of network service elements **across all regions**.

*Useful for viewing latency (delay) in communication between different regions.*

#### 🔌 VTAP (Virtual Test Access Point)
**Mirrors all traffic** to or from a designated source and sends it to a **chosen destination**. It serves for:

- Troubleshooting
- Security analysis
- Data monitoring

*Analogy: It's like "tapping" a line so a copy of the traffic can be analyzed without interfering with the original.*

#### 🎯 Capture Filter

A set of **rules that defines which traffic will be captured** by a VTAP or a Flow Log.

*Without a filter, you capture everything; with it, you only capture what interests you.*


### 3. Quick Summary (table)

| Tool | Main Function | Category |
|---|---|---|
| Network Visualizer | Interactive topology map | Visualization |
| Network Path Analyzer | Detects connectivity configuration errors | Troubleshooting |
| Flow Logs | Records traffic information | Monitoring / Security |
| Inter-region Latency Dashboard | Health and latency between regions | Monitoring |
| VTAP | Mirrors traffic for analysis | Troubleshooting / Security |
| Capture Filter | Rules for what will be captured | VTAP and Flow Logs support |


### 4. Key points to remember

1. Network Command Center = **single hub** for monitoring virtual networks.
2. **Visualizer** → *view* the topology.
3. **Path Analyzer** → *diagnose* configuration.
4. **Flow Logs** → *record* traffic.
5. **Latency Dashboard** → *measure* health between regions.
6. **VTAP** → *mirror* traffic.
7. **Capture Filter** → *filter* what VTAP and Flow Logs capture.

# 3. Inter-Region Latency

### 1. Basic Concept: OCI Backbone Network

The **OCI Backbone Network** is the **global private IP network** that Oracle Cloud workloads use to communicate **between different regions**.

The **Inter-Region Latency** reflects the traffic passing through this backbone network.

### 2. What is the Inter-Region Latency Dashboard?

It's a dashboard that displays the **average round-trip latency** between **all region pairs** within an OCI **realm**.

*Example from the lesson: current and historical latency information between the **Phoenix** and **Melbourne** regions, helping clients choose regions intelligently (e.g., for business expansion).*

#### ⚠️ Points to note (may be on the exam!)

- **Not available in realms with only one region.**
- The information is **not specific to your tenancy's workloads**. It's general statistics between regions.

- It serves to provide **visibility** and help **plan scenarios** such as **data transfer** and **backups**.

### 3. The two dashboard graphs

#### 📍 Graph 1: Current Inter-Region Round-Trip Time

| Characteristic | Detail |
|---|---|
| What it shows | A **current/near real-time** "snapshot" |
| Unit | **Milliseconds (ms)** | | Calculation | **Average of values ​​over the last 5 minutes** |
| Update | **Every 1 minute** |

**How ​​to read:** This is a matrix where each cell shows the round-trip time between an **origin** and a **destination**.

*Example from the lesson: from **Frankfurt (Central Germany)** to **Ashburn (US East)** the latency was approximately **97.24 ms**, based on the average of the last 5 minutes.*

#### 📈 Graph 2: Inter-Region Round-Trip Time (historical)

| Characteristic | Detail |
|---|---|
| What it shows | **Historical view** |
| Period | **Last 30 days** |
| Unit | **Milliseconds (ms)** |
| How to use | You choose the **origin and destination region** |

**Purpose:** Use historical data to **validate network performance**.

### 4. Quick Graph Comparison

| | Current RTT | Historical RTT |
|---|---|---|
| Period | Average of the last **5 min** | Last **30 days** |
| Update | Every **1 min** | N/A (historical) |
| Typical Use | See current status | See **trends** and validate performance |

### 5. Use Cases

#### 1️⃣ Network Planning
Several factors are considered when choosing a region:
- **Disaster recovery**
- **Compliance**
- **Data residency**
- **Performance**

The dashboard shows the **performance impact** of each regional choice, helping you make the **best selection** for your deployment.

#### 2️⃣ Performance Troubleshooting

Allows you to **validate network performance**, both **in real time** (current graph) and **historically** (last 30 days).

#### 3️⃣ Monitoring and Alerts

- Latency data is available through the **Monitoring API**.
- You can **integrate the metrics into your on-premises monitoring platform**.
- This way, you receive **notifications when defined latency thresholds are exceeded**.

### 6. Key points to remember

1. **OCI Backbone** = global private network between regions.
2. The dashboard shows the **average round-trip latency** between **all region pairs in the realm**.
3. **Does not work** in **single-region** realms.
4. The data is **not specific to your tenancy**.
5. **Current graph**: **5-minute** average, updated every **1 minute**.
6. **Historical graph**: **30 days**.
7. Unit: **milliseconds**.
8. Access via **Monitoring API** to integrate with on-premises tools and alerts.

# 4. Network Path Analyzer

### 1. What is it?

The **Network Path Analyzer** is a tool in the **Network Command Center** that **identifies connectivity problems** in your virtual network.

*Think of it as a "diagnostic GPS": you provide the origin and destination, and it shows you if the path exists and, if not, where the blockage is.*

### 2. How does it work?

- **Automated configuration analysis**: analyzes **routing rules** (route tables) and **security rules** (security lists / NSGs).
- **Consults network resources** (networking constructs) to verify if the configuration allows **reachability**.
- Offers **hop-by-hop path visualization**.
- Supports **bidirectional** (round-trip path) and **unidirectional** analysis.

#### ⚠️ Important Point
**No real traffic is sent.** The tool only **examines the configuration** and, based on it, confirms whether there would be connectivity. This is different from a ping or traceroute.

### 3. Main Features

| Feature | Detail |
|---|---|
| Diagnostics | Accurately points out **routing and security** problems |
| Oracle Services Network | Supports connectivity via **service gateway** or **private endpoint** |
| Traffic | **Does not send real traffic**, only analyzes configuration |
| Cost | **Free**, no matter how many analyses you run |
| Direction | **Bidirectional** (round trip) or **unidirectional** |

### 4. Supported Scenarios

Source and destination can be:

- Within the **OCI** (e.g., between VCNs)
- Between **OCI and on-premises**
- Between **OCI and the internet**

### 5. Lesson Examples

#### Scenario 1: VCN to VCN via DRG

- An instance in one VCN attempts to access another instance in another VCN.
- Both VCNs are connected to the **DRG (Dynamic Routing Gateway)** via **VCN attachments**.
- Traffic is **denied** in the segment from the DRG to the destination instance because the **security list is misconfigured**.
- **Result: "Unreachable" status**.

#### Scenario 2: OCI to Internet

- Analyzes the flow of a resource in the OCI to a resource on the internet (example: **Google Public DNS**).
- Problems encountered:
- **No route configured**

- An **egress rule** is **denying** access
- **Solution:** Configure the route and necessary security rules.

### 6. Use Cases

1. **Troubleshooting** routing and security errors that cause connectivity problems, which **reduces MTTR** (Mean Time To Resolution).
2. **On-demand validation** of logical network paths to confirm they match the **project intent**, **before putting applications into production**. This avoids deployment delays.
3. **Proactive verification** of routing configurations and security policies.

### 7. Key points to remember

1. Network Path Analyzer = **connectivity diagnostic tool**.
2. Analyzes **routes + security rules**.
3. **Does not send real traffic**, only analyzes the configuration. 4. It is **free** and **unlimited** in the number of analyses.
5. It supports **bidirectional** and **unidirectional** analysis.
6. It provides **hop-by-hop** visualization.
7. It works between **OCI ↔ OCI**, **OCI ↔ on-premises**, and **OCI ↔ internet**.
8. It supports **Oracle Services Network** via **service gateway** or **private endpoint**.
9. Typical failure result: **Unreachable** status.
10. Main uses: **reduce MTTR** and **validate before production**.

# 5. Network Visualizer

### 1. The problem it solves

In a simple OCI architecture, it's easy to see everything: a region with some VCNs, gateways (**service gateway**, **local peering gateway**, **DRG**), a **CPE** (Customer Premises Equipment) on the on-premises side, subnets with resources such as **VMs**, **database systems**, and **Object Storage** in the Oracle Services Network.

But as you add more VCNs, subnets, and gateways, it becomes **difficult to visualize the complete architecture**.

That's where the **Network Visualizer** comes in.

### 2. What is it?

It's a service that helps you **visualize networks of any complexity** in a simple way. It generates a **diagram of the implemented topology** of **all VCNs** in a selected **region and tenancy**.

*Think of it as a "Google Maps" of your network: you start with the overview and zoom in to the details.*

**Example from the lesson:** a **hub-and-spoke** architecture:
- **Spoke VCNs** connected to the **Hub VCN**
- The Hub VCN is connected to the **DRG**
- The DRG connects to the **remote peering connection** (other regions) and the **on-premises network**
- You can **quickly navigate** between the main components

### 3. The three levels of topology

Navigation is **from general to specific**: it starts at the regional level and **drills down** to the subnet.

| Level | What it shows |
|---|---|
| **Regional Topology Map** | **High-level** view of the entire configuration: **DRGs, VCNs, CPEs** and the different types of **gateways** |
| **VCN Topology Map** | The organization of **a single VCN**: its **subnets** and **routing configuration** |
**Subnet Topology** | Information about **instances, load balancers**, and services such as **OKE clusters** within the subnet |

### 4. Use Cases

#### 1️⃣ Visualize and troubleshoot security issues

Shows the **relationship between security lists and NSGs** (Network Security Groups) and other network resources.

#### 2️⃣ Understand the impact of changes

Provides **deeper insights** into the **relationships between resources**, helping to understand the **impact of any change** to the architecture before or after making it.

#### 3️⃣ DRG Troubleshooting

Offers an **enhanced view of DRG attachments**, making it easier to identify **transit routing configuration** problems.

### 5. Key Points to Remember

1. Network Visualizer = **diagram of the implemented topology** of all VCNs in a **region and tenancy**.
2. Solves the difficulty of visualizing **large and complex** networks.
3. Three levels: **Regional → VCN → Subnet** (drill down).
4. **Regional**: DRGs, VCNs, CPEs, gateways.
5. **VCN**: subnets and routing.
6. **Subnet**: instances, load balancers, OKE.
7. Shows the relationship of **security lists and NSGs** with other resources.
8. Helps assess the **impact of changes**.
9. Facilitates troubleshooting of **DRG attachments** and **transit routing**.

# 6. Capture filters

### 1. What is it?

Within the **Network Command Center**, there are **Flow Logs** and **VTAPs** (Virtual Test Access Points). Both can capture traffic, and the **Capture Filter** is the feature that defines **which traffic will be included** in each.

*Think of it as an "email filter": instead of receiving everything, you define rules for what goes in and what stays out.*

### 2. Why use it?

Capturing **all** the traffic passing through the network can cause **performance degradation**. With the capture filter, you include **only the necessary traffic**.

### 3. Basic rules (appear on exams!)

| Item | Detail |
|---|---|
| Association | The capture filter is **associated with the VTAP configuration** |
| Requirement | **Every VTAP needs to have a capture filter** |
| Number of rules | **Minimum 1, maximum 10** per filter |
| Evaluation order | Rules are evaluated **sequentially (in order)** |
| Match behavior | The rule is executed and **the others are not evaluated** for that package |

4. Elements of a Rule

Each rule can have an **Include** or **Exclude** action, and can specify:

- **Source CIDR**
- **Destination CIDR**
- **Protocol** (TCP, UDP, etc.)
- **Source port** and **Destination port**
- **Traffic direction**: **ingress** or **egress**

⚠️ "Blank field" rule
If the rule **does not specify** a CIDR/prefix or an IP protocol, **all** IP addresses or **all** protocols are accepted in that rule.

### 5. Lesson Example: Detecting Anomalous Web Traffic

**Scenario:**
- **VTAP source:** a **load balancer** that distributes web traffic to back-end servers (on **subnet A**)
- **VTAP target:** a **network load balancer**
- **Objective:** capture incoming **HTTP** traffic from the internet to identify anomalous web traffic

**Rule created:**

| Field | Value |
|---|---|
| Direction | **Ingress** |
| Source CIDR | **0.0.0.0/0** (internet) |
| Destination CIDR | CIDR of **subnet A** |
| Protocol | **TCP** |
| Destination port | **80** (HTTP) |

### 6. The Importance of Rule ORDER

**Objective:** Capture **all traffic from CIDR 10.1.0.0/16, except IP 10.1.1.1**.

#### ✅ Correct Form

| # | Action | Source CIDR |
|---|---|---|
| 1 | **Exclude** | 10.1.1.1/32 |
| 2+ | **Include** | 10.1.0.0/16 (other rules include) |

**What happens:** A packet from 10.1.1.1 matches **rule 1**, is **excluded**, and the evaluation stops. The remaining packets from 10.1.0.0/16 proceed to the include rules.

#### ❌ Wrong Format

If the **Exclude** rule for 10.1.1.1/32 is moved to **position 3**:

- A packet from 10.1.1.1 matches the **Include** rule first (which covers 10.1.0.0/16).
- It is **included** in the mirrored traffic.
- Rule 3 is **never evaluated**.
- **Result: the objective is not achieved.**

**Lesson:** **Changing the order changes the behavior** of the filter. More **specific** rules (such as exceptions) should come **before** more **general** ones.

### 7. Key Points to Remember

1. Capture Filter defines **which traffic** Flow Logs and VTAP capture.
2. Prevents **performance degradation** due to excessive capture.
3. **Every VTAP needs** a capture filter.
4. **1 to 10 rules** per filter.
5. Rules are evaluated **in order**; on the **first match**, the others are ignored.
6. Actions: **Include** or **Exclude**.
7. Criteria: CIDR source/destination, protocol, source/destination ports, direction (ingress/egress).
8. Blank field = **accepts all**.
9. **The order of the rules is critical.**
10. Exceptions (**Exclude**) usually come **first**.


# 7. Virtual Test Access Points

### 1. What is it?

The **VTAP** allows you to **mirror** traffic from a **designated source** to a **chosen destination**, facilitating:
- **Troubleshooting**
- **Security analysis**
- **Data monitoring**

*Analogy: It's like a "carbon copy" of the traffic. The original follows its normal path, and the copy goes to an analysis tool.*

#### ⚠️ Overlap Rule
If there are **multiple VTAPs with overlapping source configurations**, the traffic is mirrored by the VTAP with the **most specific source**.

### 2. The three components of a VTAP

| Component | Function |
|---|---|
| **VTAP Source** | The resource that the VTAP **monitors** |
| **VTAP Target** | Who **receives** the mirrored traffic |
| **Capture Filter** | **Rules** that define which traffic will be mirrored |

### ⚠️ Important Rule
**Source and target must be in the same VCN.**

### 3. VTAP Source: What can be monitored?

- **VNIC of a compute instance** in a subnet
- **Load balancer**
- **Database system**
- **Exadata VM cluster**
- **Autonomous Database**

### 4. VTAP Target

| Requirement | Detail |
|---|---|
| Type | Must be a **Network Load Balancer (NLB)** |
| Listener | **UDP on port 4789** |
| Location | **Same VCN** as the VTAP source |
| Analysis | The NLB's **backend set** analyzes the mirrored traffic |

### 5. How Traffic Travels

Mirrored traffic is **encapsulated in VXLAN** and sent to the target (the NLB) via **UDP port 4789**.

### 6. Example from the lesson

1. A **VM in subnet A** sends traffic to a **VM in subnet B**.
2. The **VTAP** in subnet A monitors the traffic **leaving** the VM.
3. If the traffic **matches the capture filter**, the VTAP **mirrors** it.
4. The target is a **Network Load Balancer** in **subnet C**.
5. The NLB's **backend set** performs the **analysis** of the mirrored traffic.

**Flow:** VM (subnet A) → VTAP + Capture Filter → VXLAN/UDP 4789 → NLB (subnet C) → Backend set (analysis)

### 7. Use Cases

1. **Deep packet inspection** to detect **anomalous behavior**.
2. **Compliance**: when there is a requirement to **log and monitor traffic**.
3. **Troubleshooting**: to identify problems that affect **application performance**.

### 8. Key Points to Remember

1. VTAP = **traffic mirroring** from a source to a destination.
2. Three components: **Source, Target, Capture Filter**.
3. Source and target in the **same VCN**.

4. Sources: **VNIC of compute, load balancer, database system, Exadata VM cluster, Autonomous Database**.
5. Target: **Network Load Balancer** with **UDP listener port 4789**.
6. Encapsulation: **VXLAN**.
7. Source overlap: VTAP is valid with the **most specific origin**.
8. Uses: **deep packet inspection, compliance, troubleshooting**.

