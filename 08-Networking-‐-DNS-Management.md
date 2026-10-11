# 1. What is DNS?
# 2. DNS Service Components
# 3. Zones
# 4. Public DNS Zones
# 5. Private DNS Zones
# 6. Private Views
# 7. HTTP redirects
# 8. Traffic Management
# 9. Traffic Management-Policy Types

---

.\
.\
.\
.\
.

---

# 1. What is DNS?

This lesson introduced the **Domain Name System (DNS)**, explaining that its primary function is to translate easy-to-remember domain names into IP addresses — much like how we save contacts by name on our phones instead of memorizing numbers. Using the example of visiting `www.example.com`, the lesson walked through the full DNS resolution flow: the browser queries a **recursive (non-authoritative) DNS server**, which then asks the **root servers**, followed by the **TLD servers**, and finally the **authoritative customer DNS servers** that hold the actual records — with the resulting IP address eventually returned to the browser. The lesson distinguished between **authoritative** servers (which hold records) and **recursive** servers (which query on your behalf). It then covered **OCI DNS capabilities**, including creating and managing public zones, adding records (such as NS and SOA records), letting OCI's edge network handle DNS queries, and importing zone files in **standard BIND format**. Finally, the benefits of **OCI Public DNS** were highlighted: lowest query latency via **anycast** across OCI's global regions, built-in **DoS protection** for resilience against outages and attacks, and **industry-leading propagation time** for fast responses to DNS changes.

### Introduction to DNS

The **Domain Name System (DNS)** plays a critical role on the internet, and many internet services are closely related to it.

The main functionality of DNS is to **translate easy-to-remember symbolic domain names into IP addresses**.

#### A Simple Analogy

Think about your phone: if you want to call someone, what are the chances you remember their mobile number before dialing? Very slim. So what do you do? You **save the number, assign it a name**, and when calling, you just **click on the name**.

DNS works the same way. If you want to visit `www.oracle.com`, *you* understand the domain name — but **computers and machines don't understand domain names**. All they understand is an **IP address**. So DNS is essentially the **mapping of a domain name to an IP address**.

DNS can also associate domain names with other forms of information, but the most common example is associating **human-friendly domain names** with **numerical IP addresses**.

---

### How DNS Resolution Works: A Step-by-Step Example

Let's say you're operating a laptop (or a compute instance) with a browser, and you want to visit `www.example.com`.

The machine doesn't know what `www.example.com` is, so here's what happens:

1. **The browser queries the DNS server** (a recursive/non-authoritative server).
2. **The DNS server reaches out to the root servers (`.`)** and asks: *"What is the IP for www.example.com?"*
3. **The root server responds:** *"Ask `.com`."*
4. **The DNS server asks the TLD (Top Level Domain) servers for `.com`:** *"What is the IP of www.example.com?"*
5. **The TLD server responds:** *"Ask example.com."*
6. **The DNS server reaches out to the customer's DNS servers** — which are **authoritative** and actually hold the records.
7. **The authoritative DNS server returns the answer** — for example, the IP address for `www.example.com`.
8. **The recursive DNS server returns this IP to the browser**, and now you can see the contents of `example.com`.

#### Two Types of DNS Servers

| Type | Role |
|------|------|
| **Recursive (Non-Authoritative)** | The DNS server in the middle — queries other servers on your behalf. |
| **Authoritative** | The servers on the right — they **actually hold the records** for a domain. |

> **Key point:** The servers on the right are **authoritative** and **not recursive**, whereas the DNS server in the center is **recursive**.

---

### OCI Domain Name System Capabilities

OCI provides a DNS service with the following capabilities:

- **Create and manage DNS zones** — including zones your company owns.
- After creating a zone, you can **add records** to it.
- Allow **OCI's edge network to handle your domain's DNS queries**.
- **Import zone files** — the service supports import in **standard BIND zone data format**, the industry-preferred zone file format (also supported by OCI DNS).

In the screenshot shown, a **Public Zone** was created with:
- Zone type: **Primary**
- Two associated records:
  - **Name Server (NS) record**
  - **Start of Authority (SOA) record**

---

### Benefits of OCI Public DNS

1. **Consistently lowest query latency performance** — queries are served via **anycast** from OCI's global commercial regions.
2. **Built-in DoS protection** — highly resilient against outages and attacks.
3. **Industry-leading propagation time** — ensures fast response to DNS changes.

---

# 2. DNS Service Components

This lesson explained the five core components used to build a DNS zone and make it accessible from the internet. A **domain** is a specific location or group of locations on the internet — a complete part of the DNS tree delegated to a user's control, such as `oracle.com`. A **zone** is a part of the DNS namespace that always includes a **Start of Authority (SOA)** record and a **Name Server (NS)** record. A **label** is prepended to the zone name (or separated by a period) to form a subdomain — for example, `www` in `www.oracle.com`. A **child zone** is an independent subdomain with its own SOA and NS records; the parent zone must contain an NS record that refers DNS queries to the child zone's nameservers. Finally, **resource records** contain specific domain information for a zone — such as **A records** (mapping a domain name to an IP address), **AAAA records** (IPv6 addresses), and **MX records** (mail server information). Together, these components form the structure that makes DNS zones functional and accessible on the internet.

### Overview

This lesson covers the components used to build a **DNS zone** and make it accessible from the internet. There are **five key components** to understand.

---

### 1. Domain

A **domain** can be thought of as a **specific location or a group of locations** on the internet as a whole.

- **Example:** `oracle.com`
- It is a **complete part of the DNS tree** that has been **delegated to a user's control**.

---

### 2. Zone

A **zone** is a **part of the DNS namespace**.

- Whenever you create a zone, it will contain:
  - A **Start of Authority (SOA) record**
  - A **Name Server (NS) record**

---

### 3. Label

**Labels** are **prepended to the zone name**, or they can be **separated by a period** to form the name of a **subdomain**.

- **Example:** In `www.oracle.com`, the `www` is the **label**.

---

### 4. Child Zone

A **child zone** is fundamentally an **independent subdomain**.

- Because it is independent, it has its **own Start of Authority (SOA) and Name Server (NS) records**.
- **Important:** The **parent zone** of a child zone must contain a **Name Server (NS) record** that refers DNS queries to the nameservers responsible for the **child zone**.

---

### 5. Resource Records

**Resource records** contain **specific domain information** for a particular zone.

**Examples:**

| Record Type | Purpose |
|-------------|---------|
| **A record** | Contains an IP address for a domain name |
| **AAAA record** | Contains an IPv6 address for a domain name |
| **MX record** | Contains information about the mail server for a particular domain |

---

# 3. Zones
# 4. Public DNS Zones
# 5. Private DNS Zones
# 6. Private Views
# 7. HTTP redirects
# 8. Traffic Management
# 9. Traffic Management-Policy Types

