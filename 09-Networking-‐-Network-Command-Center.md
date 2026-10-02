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
# 4. Network Path Analyzer
# 5. Network Visualizer
# 6. Capture filters
# 7. Virtual Test Access Points

