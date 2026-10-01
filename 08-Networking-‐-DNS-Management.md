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
# 4. Zones
# 5. Public DNS Zones
# 6. Private DNS Zones
# 7. Private Views
# 8. HTTP redirects
# 9. Traffic Management
# 10. Traffic Management-Policy Types

