# 1. OCI IAM 

## 1.1 What is  OCI IAM?
## 1.2 Authentication(AuthN)
## 1.3 Authorization(AuthZ)
## 1.4 OCI IAM Components

# 2. Compartments

## 2.1 Introduction
## 2.2 Compartment Quotas
## 2.3 Policies

# 3. Default Domains

# 4. Identity Domains 

## 4.1 Introduction
## 4.2 OCI IAM Identity Domain Types
## 4.3 Objects
## 4.4 Administrations Roles

# 5. Network Sources

---

.\
.\
\
.\
.\
.

---

# 1. Introduction to OCI IAM 

## 1.1 What is  OCI IAM?

<p align="justify">OCI IAM (Oracle Cloud Infrastructure Identity and Access Management) is a cloud-native service that handles identity and access management for OCI. It has two main parts: Authentication(AuthN) and Authorization(AuthZ).</p>

## 1.2 OCI IAM: Authentication(AuthN)

<p align="justify">This confirms who is requesting access. It covers the full identity lifecycle and supports inbound, outbound, and SSO scenarios. It can also integrate with existing identity stores, external identity providers, and applications.</p>

Authentication methods

- Username and password (or passwordless)
- API keys (a public/private key pair for signing SDK and CLI calls)
- OAuth 2.0 tokens
- Instance principals (compute instances access resources without stored credentials)
- Federated identity through external providers that support SAML 2.0
- Multi-factor authentication as an extra security layer

## 1.3 OCI IAM: Authorization(AuthZ)

<p align="justify">This controls what an authenticated identity can do. It provides fine-grained, role-based access control through policies that define which actions users, groups, or services can perform on OCI resources. When someone tries to act on a resource, OCI IAM checks the associated policies to decide whether to allow it.</p>

In short, it lets you control who has access to which cloud resources.

## 1.4 OCI IAM Components

Core components

- Identity domains: logical containers for users, groups, and applications (for example, separating production and development teams)
- Compartments: logical containers that isolate and secure resources in a tenancy

# 2. Compartments

## 2.1 Introduction
## 2.2 Compartment Quotas
## 2.3 Policies

# 3. Default Domains

<p align="justify">The Default domain is the first identity domain that OCI creates automatically when your tenancy is set up. As the lesson explains, an identity domain is a container for storing and managing users and their roles, federating and provisioning users, and securing application integration through SSO using protocols like SAML or OAuth. The Default domain lives in the root compartment of your tenancy, and you can use it for any users, groups, or applications you want to create or integrate there.</p>

### Key facts about the Default domain

- Cannot be deactivated or deleted, because it is created with the tenancy.
- Cannot be hidden from the Sign In page.
- Always replicates to all regions your tenancy is subscribed to.

### What it contains out of the box

- One user: your admin (super) user.
- Two groups: All Domain Users and Administrators.
- The admin user belongs to the Administrators group. This group cannot be deleted and must always contain at least one user.
- A tenancy policy gives the Administrators group access to all OCI cloud resources. This policy cannot be updated or deleted.

<p align="justify">Any additional user you add to the Administrators group gets full access to every OCI service, so be careful with that group. The default admin user is the first IAM user in the tenancy and is responsible for initially setting up other administrators.</p>

### What the administrator should do

- Assign roles to manage users, groups, applications, system configuration, and security settings.
- Delegate administration by assigning users to roles such as domain administrator or security administrator.
- Enable multi-factor authentication and configure MFA and other authentication factors.
- Create self-registration profiles to manage different sets of users.
- Handle approvals for policies and applications.

### What the administrator should avoid

- Adding more users to the Administrators group.
- Using the admin/super user account for day-to-day routine tasks.

# 4. Identity Domains 

## 4.1 Introduction

<p align="justify">An Identity Domain is a logical container that represents a user population in OCI, along with its associated configurations and security settings. Think of it as a self-contained Identity and Access Management (IAM) service that handles various IAM use cases.</p>

### What you can do with an identity domain

- Manage users, groups, and dynamic groups.
- Secure applications using OAuth and federation.
- Enable multifactor authentication and configure adaptive security.
- Provision users and import them from Active Directory using the AD Bridge, or from any other directory using the Provisioning Bridge.
- Configure PAM and RADIUS Proxy applications.
- Configure app gateways for applications that don’t support OAuth or SAML.
- Add applications from the application catalog (400+ preconfigured templates) or through SAML, OpenID Connect, or proxy gateways and bridges, whether on-premises or in the cloud.

### Example use cases

- Employees: one domain to manage access to cloud and on-premises applications, simplifying authentication and authorization.
- Business partners: an isolated domain for supply chain and ordering systems, with its own user population, authentication, and access policies.
- Consumers: a separate domain for public-facing applications, with authentication settings suited to end users.

### Four core capabilities

- Inbound authentication and SSO: how users authenticate into the service, including social logon and federated logon (so you can use Active Directory without moving AD credentials to the cloud), delegated authentication between AD and IAM via the AD Bridge, plus MFA and adaptive security.
- Identity store and lifecycle management: onboarding users through bridges, the console, CLI, or API, with self-service registration, automated provisioning and de-provisioning, synchronization, and management of roles and group membership.
- Outbound authentication and SSO: once the user and their permissions are known, single sign-on to target applications such as SaaS apps, enterprise apps, Linux hosts, or VPN clients.
- OCI authorization using access policies: IAM policies that manage access to OCI resources like compute, storage, and networking.

## 4.2 OCI IAM Identity Domain Types



**1. Free**
- Every OCI account includes the default identity domain, which is of the Free type, and it lets you manage access to all OCI resources.
- It's the right choice if you don't need anything additional or any application integration.
- It supports various authentication methods, but is limited to **2,000 users**.
- It is not suitable for enterprise-level workforce access management.

**2. Oracle Apps**
- This type is tied to certain Oracle services. If you purchase Oracle SaaS, PaaS, or GBU applications, or VBCs, the domain comes bundled with them.
- You can't select or create it in the console, because it's associated with the service teams.

**3. Oracle Apps Premium**
- This one **can** be selected in the console.
- It supports hybrid IAM scenarios, including proxies, gateways, and bridges that extend IAM to on-premises or OCI-hosted Oracle applications such as Oracle E-Business Suite, PeopleSoft, or databases.
- It's built for Oracle applications, letting you keep an on-premises environment while managing identities in the cloud.
- You can add non-Oracle applications, but only **six**.

**4. Premium**
- Fully loaded, with all features and no restrictions.
- Limits on users, groups, and applications are set high to support enterprise requirements.
- Compatible with hybrid scenarios, so on-premises workloads are supported.
- Choose it if you want Oracle as your identity and access management provider.

**5. External User**
- Meant for non-employees and consumer use cases, such as contractors or a consumer application that must scale to a large number of users.
- Supports social logon, self-service, password management, and similar features, plus hybrid features.

| Type | Best for | Notable limit or note |
|---|---|---|
| Free | Basic OCI access, no integrations | 2,000 users |
| Oracle Apps | Bundled with Oracle SaaS/PaaS/GBU/VBC | Not selectable in console |
| Oracle Apps Premium | Hybrid Oracle app scenarios | Only 6 non-Oracle apps |
| Premium | Enterprise workforce IAM | High limits, no restrictions |
| External User | Contractors and consumers | Built for large-scale external identities |

**Key takeaway**
Your tenancy starts with a default domain of the Free type. If you need more users or integration of Oracle and non-Oracle applications, you can switch from Free to Premium or External User depending on your requirements.

This also lines up with my first answer about the Default domain: its type does start as Free, but the lesson doesn't mention the variation by tenancy age that I raised there, so rely on the lesson and the official documentation for that.

## 4.3 Objects

Users: These represent individuals or systems that need to access OCI resources.

Groups: Collections of users who need the same type of access to a specific set of resources.

Dynamic Groups: Group resources (such as compute instances) using matching rules, rather than manually listing members.

Applications: Applications integrated via SSO (single sign-on) or OAuth.

## 4.4 Administrations Roles

# 5. Network Sources

