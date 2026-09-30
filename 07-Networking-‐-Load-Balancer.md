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

This lesson is an **introduction to the fundamental concepts of Load Balancers** in IT infrastructure and cloud computing (specifically aligned with Oracle Cloud Infrastructure - OCI concepts).

In summary, the lesson teaches the following topics:

### 1. What is a Load Balancer?

It is an intermediary entity/component that acts as a **single point of entry** for traffic coming from clients, distributing this traffic in an optimized way to multiple backend servers.

### 2. Main Benefits

* **Scalability (*Scaling*):** Allows you to easily add or remove backend servers as demand increases or decreases.

* **Resource Optimization (*Resource Utilization*):** Distributes traffic based on defined policies, ensuring that no server is overloaded while others remain idle.

* **High Availability:** If one of the servers fails or becomes unavailable, the load balancer redirects traffic only to the healthy servers.

### 3. Types of Load Balancers

* **Public Load Balancer:** Has a public IP address and is directly accessible via the internet.

* **Private Load Balancer:** Has a private IP address from its own hosting subnet and is only accessible from within the Virtual Cloud Network (VCN).

### 4. Main Concepts/Components (Part 1)

The instructor presents 4 of the 9 fundamental concepts:

1. **Backend Servers:** The actual servers that process requests and generate content/responses for the user (via TCP or HTTP).

2. **Backend Set:** A logical entity composed of:
* The list of backend servers.
* The Health Check Policy.
* The Load Balancing Policy.

3. **Health Check Policy:** A continuous test to verify if each backend server is active and functioning. If a server fails the test, it is temporarily removed from the traffic route. This can be done via:
* **TCP:** Attempts to establish a connection.
* **HTTP:** Sends a request to a specific URL and validates the received response.

4. **Listener:** The component that listens for incoming traffic on the load balancer's IP. It is configured by specifying the **protocol** (HTTP, HTTP/2, HTTPS, TCP) and the **access port**. At least one **listener** is required per traffic type.

# 1. Load Balancer - Part 2

# 1. Load Balancer - Part 3



# 2. Load Balancer Policies
# 3. Healthchecks
# 4. Public Load Balancer
# 5. Private Load Balancer
# 6. Network Load Balancer
# 7. Web Application Acceleration Overview
# 8. Web Application Acceleration Concepts

