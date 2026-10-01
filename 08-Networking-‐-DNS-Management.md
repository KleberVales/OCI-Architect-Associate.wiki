# 1. Module Overview
# 2. What is DNS?
# 3. DNS Service Components
# 4. Zones
# 5. Public DNS Zones
# 6. Private DNS Zones
# 7. Private Views
# 8. HTTP redirects
# 9. Traffic Management
# 10. Traffic Management-Policy Types

---

.\
.\
.\
.\
.

---

# 1. Module Overview
# 2. What is DNS?

DNS is the "internet's agenda": it converts domain names into IP addresses through a chain of queries (recursive → root → TLD → authoritative), and OCI offers a managed, fast, and secure service for hosting these zones.

The **DNS (Domain Name System)** translates easy-to-remember names (like `www.oracle.com`) into **IP addresses**, which is what computers actually understand. The professor uses an analogy with a cell phone's address book: you don't memorize anyone's number, you save it with a name and just click on it. DNS does the same with websites.

### How the query works (step by step)

Imagine you want to access `www.example.com`:

1. **Your browser** asks the DNS server what the IP address of that website is, because the machine doesn't know.
2. The **recursive DNS server** (also called non-authoritative) asks the **root servers** (root, represented by ".").
3. The root server doesn't know the IP address, but indicates who manages the **`.com`**. (The transcript shows "ask.com", but this is a transcription error: the correct form is ".com".)
4. The DNS server queries the **TLD (Top Level Domain) server for `.com`, which responds: "ask the server responsible for `example.com`".
5. The DNS server then queries the **authoritative server** for `example.com`, which **holds the records** and returns the IP address.

6. The DNS server forwards the IP address to the browser, and the website loads.

### Two types of DNS server

| Type | Function |
|---|---|
| **Recursive** (non-authoritative) | Performs the "search work", querying other servers until it finds the answer |
| **Authoritative** | Stores the official domain records and provides the final answer |

What OCI (Oracle Cloud) DNS Offers

- **Create and manage DNS zones** for your company's domains. In the example, a public zone (*PublicZone*) of type *primary*.
- **Records** within the zone, such as the **NS** (name server) and the **SOA** (start of authority), which are already created.
- **OCI edge network** responding to DNS queries for your domains.
- **Import zones** in **BIND** format, the industry standard.

Benefits of OCI Public DNS

- **Low latency** in queries, via *anycast* from OCI's global regions.
- **Built-in DDoS protection**.
- **High resilience** against outages and attacks.
- **Fast propagation** of DNS changes.

# 3. DNS Service Components

To publish a domain on the internet, you create a zone (with SOA and NS), add resource records (A, AAAA, MX...), use labels to form subdomains, and, if you want to separate administration, create child zones delegated by an NS in the parent zone.

This lesson presents the **building blocks** used to assemble a DNS zone and make it accessible over the internet.

### The Components

**1. Domain**
A location, or group of locations, on the internet. Example: `oracle.com`. It is a complete part of the DNS tree that has been **delegated to a user's control**.

**2. Zone**
A part of the DNS *namespace*. Whenever you create a zone, two records are automatically created:
- **SOA** (Start of Authority)
- **NS** (Name Server)

**3. Label**
This is the part that comes before the zone name, separated by a dot, to form a subdomain. In `www.oracle.com`, the **`www`** is the label.

**4. Child Zone**
An **independent subdomain**. Because it is independent, it has its **own SOA and NS records**. Important point: the **parent zone** needs to have an **NS** record that forwards DNS queries to the name servers responsible for the child zone. Without this, delegation doesn't work.

**5. Resource Records**

These contain domain-specific information within a zone. Examples:

| Record | What it stores |
|---|---|
| **A** | IPv4 address of a domain name |
| **AAAA** | IPv6 address of a domain name |
| **MX** | Email server for the domain |

*(The lesson mentions A and AAAA together; the IPv4/IPv6 distinction is my addition, it wasn't explicitly stated.)*

### How everything connects

```
oracle.com (domain / zone)

├── SOA + NS (created with the zone)
├── www (label → forms www.oracle.com)
├── A, AAAA, MX records...
└── sub.oracle.com (child zone, with its own SOA and NS)

↑ the parent zone needs an NS pointing to it
```

# 4. Zones

A zone is the administrative space where a domain's DNS records are located, and in the OCI it can be public (accessible via the internet) or private (resolves names only within its VCN).

A **DNS zone** is the part of the DNS *namespace* that is managed by a specific organization or administrator. Think of it as an **administrative space** that gives more granular control over DNS components, primarily the **authoritative name servers**.

### What it stores

The zone stores **trusted (authoritative) DNS records**, which reside on the **OCI name servers**. Examples of records:

- **A**: name → IPv4 address
- **AAAA**: name → IPv6 address
- **MX**: email server
- **CNAME**: alias that points to another name

Whenever you create a zone, two records are **automatically created**:

- **NS** (Name Server)
- **SOA** (Start of Authority)

### Types of zones in the OCI

| Type | Purpose |
|---|---|
| **Public Zone** | Stores trusted DNS records, hosted on OCI name servers, accessible via the internet |
| **Private Zone** | Contains domain names that resolve DNS queries to **private addresses within the VCN** (Virtual Cloud Network) |

### How this connects to previous lessons

- In the first lesson, we saw that the **authoritative** server is the one that stores the records. The zone is precisely where these records are located.
- In the second lesson, we saw that every zone starts with **SOA and NS**. This is reinforced here.

# 5. Public DNS Zones

To publish a domain on the internet using OCI, you create a zone with the same name as the domain, delegate the zone by changing the name servers at the registrar, and add the desired records.

A **public DNS zone** is used to **resolve hostnames on the internet**. Because it's a zone, it stores **trusted DNS records**, which are located on the **OCI name servers**. (The other option is the private zone, which will be covered in another lesson.)

### The 3 steps to implement

#### 1. Create the public zone

When creating it, the OCI automatically generates the **NS** (name server) and **SOA** (start of authority) records. The generated list of name servers will be used in step 2.

**Important rule:** the zone name must be **exactly the same as the domain name** you purchased. If you purchased `abc.com`, create the zone `abc.com` in the OCI.

#### 2. Delegate the zone

While the zone is not delegated, it is **not accessible from the internet**. Delegating means:

1. Copying the **NS** records generated in the OCI when you created the zone.
2. Go to the DNS panel of your **domain registrar** (in the example, **GoDaddy**).
3. **Replace** the name servers that the registrar provided when you purchased the domain with those from the OCI.

**Example from the lesson:** You buy `samvit.site` from GoDaddy. GoDaddy gives you default name servers. You create the public zone `samvit.site` in the OCI and replace the GoDaddy servers with those from the OCI. From then on, queries to your domain will be answered by the OCI.

#### 3. Add records to the zone

After delegation, you add the records. Every record has **record data**. For example, in an **A** record, the data is an **IP address**.

### Visual Summary

``` Buy domain (registrar)

↓ Create public zone in OCI (same name as domain) → generates NS + SOA
↓ Copy NS from OCI → paste into the registrar panel (delegation)
↓ Add records (A, MX, etc.) with your data

```

## Key Concepts

| Term | Meaning |
|---|---|
| **Registrar** | Company where you buy the domain (e.g., GoDaddy) |
| **Delegating the zone** | Pointing the domain, in the registrar, to the OCI name servers |
| **Record data** | The information contained in the record (e.g., the IP of an A record) |

# 6. Private DNS Zones
# 7. Private Views
# 8. HTTP redirects
# 9. Traffic Management
# 10. Traffic Management-Policy Types

