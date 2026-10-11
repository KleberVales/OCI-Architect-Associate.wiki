# 1. Load Balancer 
# 2. Load Balancer Policies
# 3. Healthchecks
# 4. Public Load Balancer
# 5. Private Load Balancer
# 6. Network Load Balancer
# 7. Web Application Acceleration Overview
# 8. Web Application Acceleration Concepts


---

.\
.\
.\
.\
.

---

# 1. Load Balancer - Part 1

This lesson introduced the fundamentals of load balancers. A load balancer acts as a single entry point between clients and multiple backend servers, distributing incoming traffic to ensure no single server is overwhelmed. Its three key benefits are scaling, resource utilization, and high availability. Load balancers come in two types: public (reachable from the internet via a public IP) and private (visible only within the Virtual Cloud Network via a private IP). The lesson also covered the first four of nine core load balancer concepts: **backend servers** (which generate content), **backend sets** (logical groups of servers plus health check and load balancing policies), **health check policies** (tests at the TCP or HTTP level that determine server health and remove failed servers from rotation), and **listeners** (which check for incoming traffic on the load balancer's IP address and are configured with a protocol and port number). The remaining concepts will be covered in the next lesson.

### 1. What Is a Load Balancer?

A load balancer is an entity that sits between a client and a group of backend servers. The client sends its request to a single entry point — the load balancer — which then distributes the incoming traffic across multiple backends (servers). In simple terms, instead of one server handling all requests, the load balancer spreads the traffic across several servers so that no single server is overwhelmed.

### 2. Benefits of Load Balancing

There are three main benefits:

1. **Scaling** – You can increase (or decrease) the number of backend servers at any time. For example, if you had three servers, you can easily add a fourth. This flexibility allows your system to grow with demand.
2. **Resource Utilization** – The load balancer distributes traffic to different backends based on load balancing policies, ensuring that resources are used efficiently and properly.
3. **High Availability** – Because there are multiple backends behind a load balancer, if one server becomes unhealthy, the load balancer continues sending traffic to the remaining healthy servers. This keeps your application available even when a server fails.

### 3. Types of Load Balancers

There are two types:

- **Public Load Balancer** – Has a public IP address and is reachable from the internet.
- **Private Load Balancer** – Has a private IP address taken from the hosting subnet where it resides. It is only visible from within the Virtual Cloud Network (VCN).

### 4. The Nine Load Balancer Concepts (Part 1: Concepts 1–4)

### Concept 1: Backend Servers
Backend servers are the servers placed behind the load balancer that actually generate the content. The load balancer receives incoming traffic (which can be TCP or HTTP) and forwards or distributes it to these backend servers.

#### Concept 2: Backend Set
A backend set is a logical entity — essentially a list of backend servers (e.g., Backend Server 1, Backend Server 2). It also includes:
- The **health check policy**
- The **load balancing policy**

So a backend set = list of backend servers + health check policy + load balancing policy.

#### Concept 3: Health Check Policy
A health check policy is a test that confirms whether a backend server is available and healthy. If a backend server fails the test, the load balancer takes it out of rotation. There are two ways to perform a health check:
- **TCP level** – a connection attempt
- **HTTP level** – a request sent to a specific URI, with the response validated

The primary purpose is to determine whether backend servers are available and healthy.

#### Concept 4: Listener
A listener checks for incoming traffic on the load balancer's IP address. To configure a listener, you provide:
- **Protocol** – HTTP, HTTP/2, HTTPS, or TCP
- **Port number**

If you are handling multiple traffic types, you need to configure at least one listener per traffic type.

---

# 2. Load Balancer Policies

This lesson teaches in detail how the three distribution algorithms work, how weighting applies, and how traffic behavior varies depending on the protocol and session state (TCP, HTTP *sticky*, and HTTP *non-sticky*).

### 1. The 3 Main Load Balancing Policies

* **Round Robin (Default):** Distributes traffic sequentially among the servers in the *backend set* list.

   * **When to Use (Use Cases):**
      1. When the backend servers have similar hardware capabilities.

      2. When the load/processing time required by each request does not vary significantly between users.

* **Least Connections:** Forwards the new request to the server with the fewest active connections at the moment, balancing the actual workload.

* **IP Hash:** Uses the client's source IP as a hash key to map and direct all requests from the same client to the same backend server.

### 2. Weighting Policies

The instructor highlights that it is possible to assign weights to backend servers. More powerful servers can receive a larger proportion of traffic in weighted algorithms (e.g., Weighted Round Robin or Weighted Least Connections).

### 3. How Policies Behave by Traffic Type

The way the load balancer applies the policy and weight varies drastically depending on the connection type:

* **TCP Traffic:** The defined policy and weights are applied only to the initial request/connection. All subsequent packets from that same TCP connection are maintained and sent to the same backend endpoint.

* **Sticky HTTP Requests (Persistent Session):** The load balancer ignores the default policy from the first request and routes traffic to the specific server based on the information contained in the **session cookie**.

* **Non-Sticky HTTP Requests (No Persistence):** The load balancing policy and weights are **evaluated individually for each received HTTP request**. This means that an `R1` request from a client might go to Server 1, and the `R2` request from the same client might go to Server 2.

# 3. Healthchecks

This lesson teaches how the Load Balancer continuously monitors backend servers to ensure high availability and how to configure the parameters of this monitoring.

### 1. The Concept of Health Check

* **Objective:** To confirm that the backend servers are available and healthy to receive requests.

* **Protection Mechanism:** If a server fails or becomes ill, the Load Balancer temporarily removes it from the traffic route (*out of rotation*), ensuring that users do not receive errors.

### 2. Protocol Implementation Levels

* **TCP Level (Connection Attempt):** Attempts to establish a low-level TCP connection with the server. If the connection is accepted, the server is considered healthy.

* **HTTP Level (Request Submission):** Sends a real HTTP request to a path/URI and validates the response (status code) returned by the application.

### 3. Practical Configuration Parameters

This lesson details the 4 main fields configured in the console during the creation of a Health Check:

1. **Protocol:** Selection of the protocol (HTTP or TCP) aligned with the type of hosted application.
2. **Interval in milliseconds:** The frequency with which the test is executed. The default is **10,000 ms (10 seconds)**.
3. **Timeout in milliseconds:** The maximum time the load balancer waits for a response before considering that attempt a failure. The default displayed is **3,000 ms (3 seconds)**.
4. **Number of Retries:** How many consecutive failures must occur before the server is officially marked as *unhealthy*. The default is **3 attempts**. *(This same rule of consecutive successful attempts is used to mark the server as healthy again when it recovers.)*

# 4. Public Load Balancer

This lesson teaches the operation, deployment requirements, and architecture of **Public Load Balancers** in Oracle Cloud Infrastructure (OCI).

The instructor's main focus is to explain how OCI ensures the **high availability and fault tolerance** of the load balancer itself at the infrastructure level.


### 1. Subnet Requirements and IP Addressing

* **Required in Public Subnets:** A *Public Load Balancer* can only be created in public subnets, receiving a **floating public IP** accessible from the internet.

* **Private Hosting IPs:** Each node in the load balancer pair also reserves 1 private IP from the subnet where it is hosted.


### 2. Regional Scope and Paired Architecture (Active/Standby)

The scope of the *Public Load Balancer* is **regional**. To ensure high availability, OCI always creates a **pair of load balancers** (one primary/active and one secondary/standby):

1. **In Regional Subnets:** OCI automatically places the primary load balancer in Availability Domain 1 (AD1) and the secondary load balancer in Availability Domain 2 (AD2).

2. **In AD-Specific Subnets:** If no regional subnet is available, it is mandatory to select **two subnets** in different ADs (e.g., Subnet in AD1 and Subnet in AD2) so that OCI allocates a node in each.

### 3. Failover and Matching Mechanism

**Floating Public IP:** Under normal conditions, all internet traffic arrives at the public IP and is processed by the active node.

* **Failure Behavior:** If the AD where the primary node is hosted goes down, the **floating public IP automatically moves** to the standby node on the other AD, keeping the service online without interruption.

* **Technical Equivalence:** Although they are called "primary" and "standby" for didactic purposes, OCI treats both nodes as **technically equivalent** — the user does not choose which one is the primary.

# 5. Private Load Balancer

This lesson teaches the operation, use cases, architecture, and network requirements of **Private Load Balancers** in Oracle Cloud Infrastructure (OCI).

The main points covered are:

### 1. Use Case and Security Isolation

* **Security and Isolation:** The *Private Load Balancer* is used to isolate the load balancer from the public internet, improving the application's security posture.

* **Restricted Accessibility:** Because it is deployed in a private subnet, it **does not have a public IP address** and is only accessible from within the VCN (*Virtual Cloud Network*) where the subnet is hosted or via connected networks (such as VPN / FastConnect).

### 2. Subnetting and High Availability Requirements

* **Only One Subnet Required:** Unlike a public load balancer (which may require two subnets in specific cases), a *Private Load Balancer* needs **only a single subnet** to host both the primary node and the standby node.

* **Automatic High Availability:** Even within a single regional or AD subnet, OCI continues to guarantee redundancy with the active/standby pair.

### 3. IP Addressing Requirement (Consumption of 3 Private IPs)

Unlike a public load balancer that uses a floating public IP, a private load balancer uses a **floating private IP.**
Therefore, creating a *Private Load Balancer* consumes a total of **3 private IP addresses** from the hosting subnet:

1. **1 private IP** for the primary node.
2. **1 private IP** for the standby node.
3. **1 floating private IP**, which serves as the single entry point for incoming traffic and migrates to the standby node in case of failure.

# 6. Network Load Balancer

This lesson teaches the concept, characteristics, and operation of the **Network Load Balancer (NLB)** in Oracle Cloud Infrastructure (OCI).

The instructor's main focus is to highlight how the NLB differs from traditional load balancers by operating at lower network layers, offering very high performance and very low latency.

### 1. Operation Layer and Header Preservation

* **Network/Transport Layer (L3/L4):** The Network Load Balancer operates at the connection layer (Layer 3 and Layer 4 of the OSI model).

* **IP Preservation:** One of its most important characteristics is that it **preserves the original source and destination IP addresses and ports** of the client when forwarding packets to the backend servers.


### 2. Performance and Automatic Scalability

* **Ultra-Low Latency and High Throughput:** Designed specifically for extremely latency-sensitive workloads and highly volatile traffic patterns.

* **Elastic Scalability Without Bandwidth Configuration:** Unlike the traditional OCI Load Balancer (where you define the minimum/maximum bandwidth in the *Flexible Shape*), the NLB **requires no bandwidth configuration**. It automatically scales (up or down) according to traffic demand.


### 3. Load Balancing Policies (Hash Algorithms)

NLB offers 3 policies to determine how traffic is distributed:

1. **5-Tuple Hash (Default):** Calculates the hash based on 5 packet parameters:
* Source IP
* Source Port
* Destination IP
* Destination Port
* Protocol

2. **3-Tuple Hash:** Considers only:
* Source IP
* Destination IP
* Protocol

3. **2-Tuple Hash:** Considers only:
* Source IP
* Destination IP

# 7. Web Application Acceleration Overview

This lesson teaches the operation, objectives, and components of **Web Application Acceleration (WAA)** in Oracle Cloud Infrastructure (OCI).

The instructor's main focus is to explain how WAA improves the performance of web applications directly on the **Layer 7 Load Balancer (HTTP/HTTPS)**, reducing latency for users and relieving the load on backend application servers.


### 1. What is Web Application Acceleration (WAA)?

It is an OCI service designed to **accelerate and optimize network traffic on Layer 7 (Application)** of the Load Balancer. It uses two main mechanisms:

1. **Caching:** Stores responses to frequent/static requests directly on the Load Balancer. This prevents repeated requests from reaching backend servers, **improving application performance and reducing server load**.

2. **Compression:** Compresses the data content before sending it to the client. This **reduces network bandwidth consumption and decreases transfer latency**.


### 2. Configuration Flow and Main Components

To use WAA, you need to configure two key elements:

* **Acceleration Policy:** This is where you define the rules for what will be accelerated. When creating it, you must choose between two options:
* **Caching only.**
* **Caching + Compression** (recommended combination for maximum optimization).
* **Acceleration Resource:** This is the link (association) that connects an Acceleration Policy to a specific Load Balancer.


### 3. Policy Reuse Rule

* A **single Acceleration Policy** can be reused across **multiple Load Balancers**.
* However, for each Load Balancer that uses the policy, you must create a separate **Acceleration Resource** to perform the individual linking.


### 4. Practical Benefits

* **For the End User:** Shorter page load times and faster responses (better customer experience).
* **For the Network:** Reduced network traffic consumption (*network load*) due to compressed data.
* **For Backend Servers:** Fewer direct requests processed by the application, freeing up processing and memory in the internal infrastructure.

# 8. Web Application Acceleration Concepts

This lesson provides a technical and practical overview of the concepts of **Caching** and **Compression** within the **Web Application Acceleration (WAA)** service on Oracle Cloud Infrastructure (OCI).

## 1. Caching and Compression (In-Depth)

* **Caching (Caching Storage):**
* **Functioning:** The Load Balancer (Layer 7) stores copies of backend responses.

* **Advantages:** Drastically reduces latency for the client and decreases the load on backend servers.

* **Compression:**
* **Functioning:** Backend responses are compressed before being sent to the client.

* **Advantages:** Reduces bandwidth consumption and increases network transfer speed.

* **Supported Algorithm:** WAA currently supports **only the `gzip` algorithm.

### 2. Key Infrastructure Concepts

1. **Acceleration:** This is the physical/logical association that connects a WAA Policy to a specific Load Balancer.
2. **Cache Purge:**

* Manually removes cached content to force the Load Balancer to fetch updated data directly from the backend.
* **Irreversible Action:** Once cleared, it is not possible to restore the previous cache.
* **Use Case:** When the content on the backend server changes, but the Load Balancer still has an older version in cache.

### 3. Important Cache Rules and Restrictions

| Parameter | WAA Rule |
| --- | --- |
| **Supported HTTP Methods** | Only `GET` and `HEAD` requests. |
| **HTTP Status Code** | Only responses with status **`200 OK`**. |
| **Maximum Cache Size** | Maximum limit of **100 MB**. |
| **Eviction Policy (100 MB)** | Removes **least frequently used** items to retain the most frequently used ones. |
| **Default Retention Time** | **10 minutes** by default (adjustable: longer for static, shorter for dynamic). |
| **Set-Cookie Header** | Responses containing `Set-Cookie` are **NOT cached**. |
| **Dynamic Pages** | Oracle **recommends NOT caching** dynamic pages to prevent the leakage of sensitive data/secrets (e.g., OAuth tokens). |

### 4. Graph Metrics Analysis (Baseline)

When enabling WAA with Caching and Compression, the impact on traffic metrics is as follows:

1. **Client Bytes Received:** Gradually decreases due to **compression** of responses via `gzip`.
2. **Load Balancer Bytes Sent:** Decreases because the data sent over the network is compressed.
3. **Backend Bytes Sent:** Suffers a **drastic drop** due to **caching**, as most requests are now answered directly by the Load Balancer, without consulting the backend server.

