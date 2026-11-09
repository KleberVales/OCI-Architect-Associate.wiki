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

OCI IAM (Oracle Cloud Infrastructure Identity and Access Management) is a cloud-native service that handles identity and access management for OCI. It has two main parts: Authentication(AuthN) and Authorization(AuthZ).

## 1.2 OCI IAM: Authentication(AuthN)

This confirms who is requesting access. It covers the full identity lifecycle and supports inbound, outbound, and SSO scenarios. It can also integrate with existing identity stores, external identity providers, and applications.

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
## 4.2 OCI IAM Identity Domain Types
## 4.3 Objects
## 4.4 Administrations Roles

# 5. Network Sources

