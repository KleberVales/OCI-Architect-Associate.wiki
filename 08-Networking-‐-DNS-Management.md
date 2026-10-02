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

The private zone allows you to resolve hostnames in private networks (within the VCN, between VCNs, and with on-premises), and works through resolver → views → zones → records, with listeners and forwarders handling queries entering and leaving the VCN.

### Before the private zone: the 3 DNS options in the VCN

For instances within a VCN (Virtual Cloud Network), there are three name resolution choices. The configuration is done **per subnet**.

| Option | What it does |
|---|---|
| **Internet and VCN Resolver** (default) | Resolves names published on the internet **and** names of other instances in the **same VCN** (e.g., instance A accesses B by FQDN, even in different subnets) |
| **Custom Resolver** | You choose the DNS server: it can be on the internet, in your VCN, or in your on-premises environment |
| **Private DNS** | Resolves names **within the VCN, between VCNs, and between the VCN and on-premises networks or other private networks** |

The strength of Private DNS: before it, resolving names between VCNs required a **custom solution**. Now OCI offers this natively.

### Private DNS Features

#### Zone
Contains the **DNS data** (the records).

#### Records
The private zone supports several types, for example:

- **A**: hostname → IPv4
- **AAAA**: hostname → IPv6
- **PTR** (pointer): the reverse, IP → hostname

#### View

It is a **collection of private zones**. Each zone belongs to **a single view**.

#### Resolver

Contains the **configuration that responds to DNS queries within the VCN**. The resolver views determine **which zones and records** are valid for the response.

#### Resolver Endpoints

Configure the **ingress and egress** of queries in the VCN. Each endpoint **consumes a private IP** and has a **VNIC** created for it. There are two types:

| Endpoint | Function |
|---|---|
| Listener | **Responds** to queries coming from **outside** the VCN/OCI |
| Forwarder | Uses **rules** to **redirect** queries to other DNS servers |

### Example from the lesson: VCN connected to on-premises

Imagine an on-premises network connected to the VCN via **site-to-site VPN** (with CPE on the on-premises side and DRG on the VCN side):

- If an **on-premises** VM wants to resolve the name of a VM **in the OCI**, the **listener** comes into play, listening for queries coming from outside.
- If a VM **in the OCI** wants to resolve a name that is **on-premises**, the query goes to the **forwarder**, which redirects it to the appropriate DNS server.

### The hierarchy you need to memorize

```
Resolver
└── Views
└── Zones
└── Records
```

The professor insists: **resolver → views → zones → records**. Understanding this chain well makes everything else easier.

### Comparison with the public zone (previous lesson)

| | Public zone | Private zone |
|---|---|---|
| Resolves | Names on the **internet** | **Private** names (VCN, between VCNs, on-premises) |
| Requires delegation in the registrar | Yes | Not mentioned in the lesson |

# 7. Private Views

A private view groups private zones (each zone in a single view) and, when attached to the resolver of one or more VCNs, makes those zones resolvable within them, allowing private DNS sharing between VCNs. 

### What is a private view?

A **private view** is a **collection of private DNS zones**. It serves to **logically group** a set of private zones.

### Most Important Rule

**Each zone can belong to only one view.**

Example from the lesson: if the zone `samvit.com` is in view A, it **cannot** also be in view B.

### Default View and Custom View

When you create a **VCN**, it already comes with a **resolver**, and this resolver has a **default view**:

- You can add zones **to the default view**.
- You can also **create another view** and **attach it to the resolver**, in addition to the default one. The default view **always exists**.

```
VCN
└── Resolver
├── Default view (always present) → zones → records
└── View created by you (attached) → zones → records

```

### Why create and attach a view to the resolver?

So that the **zones in this view are resolvable within the VCN**, since the zones contain the records. In practice, the goal is to **share private DNS data between VCNs**.

### Relationship between view and resolver

| Relationship | Allowed? |
|---|---|
| One **zone** in **multiple views** | No |
| One **view** used by **multiple resolvers** | Yes |

Therefore, the view is the component that allows sharing: you create the view once, with its zones, and **attach it to resolvers from different VCNs**.

### Connection to the previous lesson

Reinforces the hierarchy: **Resolver → Views → Zones → Records**. Now you also know that a view can be reused by more than one resolver.


# 8. HTTP redirects

OCI DNS HTTP Redirect allows you to send traffic from one domain or subdomain to another URL (including port), either temporarily (302) or permanently (301), but only works if there is a CNAME record in the zone.

### What is it?

The OCI DNS service allows you to **redirect HTTP traffic to another URL**. It is one of the services that supports DNS management.

Example from the lesson:** A company owns `test.net` and `test.com`. It can redirect all traffic from `test.net` to `test.com`. This redirection is **one-to-one**.

The 4 scenarios

| # | Scenario | Example |
|---|---|---|
| 1 | Redirect **all HTTP traffic from one zone** to another | `test.net` → `test.com` |
| 2 | Redirect a **specific subdomain** to an HTTP URL | a subdomain of `test.net` → a URL |
| 3 | Redirect a subdomain to a **URL with a port number** | `example.test.net` → `http://sample.test.net:8080` |
| 4 | Permanently redirect a domain name | Deprecated domain |

### Permanent redirect (301)

Used, for example, when a domain has been deprecated. The 301 code informs search engines and browsers what to do with that information (the address has changed permanently).

### Response codes

| Code | Meaning |
|---|---|
| 301 | Moved permanently |
| 302 | Temporary redirect |

### What you specify when creating the redirect

- The **zone** and the **source domain/subdomain**
- The **target**: **protocol**, **host**, **port**, and optionally, **path** and **query**
- The **response code** (301 or 302)

### Critical point: the CNAME record

After creating the redirect, you need to **create the corresponding DNS record, a CNAME**, in the DNS zone. **Without the CNAME, the redirect will not work.** The creation screen has an option that helps create this record automatically.

# 9. Traffic Management

Traffic Management uses steering policies (with rules and answer pools), attached to a public zone, to intelligently respond to DNS queries, choosing the endpoint based on conditions such as location and health, instead of using the zone's fixed records.

### What is it?

Traffic Management is a key component of the OCI DNS service that sits between the user and the endpoints. Instead of always returning the same fixed response, it serves intelligent responses to DNS queries based on conditions you define.

Example from the lesson: A user tries to access `abc.com` (this is a DNS query). Traffic Management evaluates the conditions and decides whether the traffic goes to endpoint 1, 2, or 3.

What conditions can be used?

- User's geographic location
- Endpoint health

Usage examples

| Objective | How it works |
|---|---|
| Load balancing | Distributes traffic between endpoints |
| Failover | Sends traffic to the primary endpoint; if it is unavailable, sends it to endpoint 2 |

### The 4 Components

| Component | What it is |
|---|---|
| **Steering policy** | Contains the **rules/logic** for intelligently serving DNS responses. It's the framework that defines the traffic behavior of public zones |
| **Attachment** | The **link** between the steering policy and a **public DNS zone** |
| **Rule** | The guideline that the policy uses to **filter responses** based on query properties (e.g., geolocation, endpoint health) |
| **Answer pool** | Contains the **records that will be delivered as a response**. These are the "endpoints" in the example |

### Important point: attachment changes the origin of the response

When a steering policy is **attached to a public zone**, the DNS response is **constructed from the steering policy**, and **not from the records** you created in the zone. The zone still has its records, but they are **not used** to assemble the response.

### Types of steering policy

This lesson only **mentions** the types (they will be detailed in the next lesson):

- **Failover**
- **Load balancer**
- **Geolocation steering**
- **ASN steering**

- **IP prefix steering**

### Where it acts in the flow

```
User → Recursive server → OCI DNS (steering policies apply here)
↓
Endpoint 1 / 2 / 3 (answer pool)
```

# 10. Traffic Management-Policy Types

OCI offers five types of steering policy (Failover, Load Balancer, Geolocation, ASN, and IP Prefix) to decide which endpoint responds to each DNS query, addressing scenarios such as failover, gradual migration, canary testing, and zero-rating, provided the endpoints are publicly accessible.

### The 5 Types of Steering Policy

| Type | How it decides where to send DNS traffic |
|---|---|
| **Failover** | By **priority** (primary and secondary) |
| **Load Balancer** | By **weights** distributed among endpoints |
| **Geolocation** | By **end user location** |
| **ASN Steering** | By **ASN** (Autonomous System Number) of the query origin |
| **IP Prefix** | By **IP prefix** of the query origin |

### Detailing each type

#### 1. Failover
You define the **priority order** of responses: one **primary** endpoint and one **secondary** endpoint. The OCI **health check** monitors both.

- If both are healthy, DNS traffic goes to the **primary** endpoint.

- If the primary endpoint becomes unavailable (*unhealthy*), traffic will **automatically** be routed to the **secondary** endpoint.

#### 2. Load Balancer

Distributes traffic among multiple endpoints, with **configurable weights**:
- **50/50**: uniform distribution.
- **Custom**: for example, 10% to one endpoint and 90% to another.

- If one endpoint becomes *unhealthy*, traffic will be routed to the other.

Reminder: here we are talking about **DNS traffic** (the responses to queries), not the application traffic itself.

#### 3. Geolocation Steering
Distributes traffic according to **where the user is**. Example: a user in **Australia** is sent to a different endpoint than the others.

#### 4. ASN Steering
Directs traffic based on the **ASN** (Autonomous System Number). Queries originating from a specific ASN, or a set of ASNs, go to a specific endpoint.

#### 5. IP Prefix Steering
Directs based on the **IP prefix** of the originating query.

### Use Cases

| Use Case | Policy Involved | How it Works |
|---|---|---|
| **Automatic Failover** | Failover | Switches between primary and secondary |
| **Cloud Migration** | Load Balancer (weights) | Sends, for example, **10%** of the traffic to the new cloud resource to test and **increases** until 100% is migrated |
| **Balancing / Scaling** | Load Balancer | Distributes across multiple servers |
| **Global Geolocation** | Geolocation | Divides the global database into **regions**, even by **country** |
| **Canary Testing** | IP Prefix | Different responses for **internal** and **external** users |
| **Zero-rating** | ASN | Preferred ASNs (operator or originating company) go to **free** resources; the rest go to **paid** resources |

### Important point: service agnostic

Traffic Management can direct to:
- **OCI** resources
- **Other cloud provider** resources
- **On-premises** data centers

**Requirement:** the resource needs to be **publicly exposed**, i.e., resolvable on the internet.

### Connection to the previous lesson

In the previous lesson we saw the components (steering policy, attachment, rule, answer pool). Now we see the **types of logic** that the steering policy can use to choose the response.

