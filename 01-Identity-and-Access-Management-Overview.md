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
## 4.5 Multiple identity domains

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

<p align="justify">Compartments are logical containers that help you organize, isolate, and secure resources in OCI, and they work hand in hand with policies, which scope permissions to a tenancy or a specific compartment. The lesson ends by pointing to a demo.</p>

**The folder analogy**

<p align="justify">When you open an OCI account, you get a tenancy, which is also called the **root compartment**. Think of it as the main folder on your computer. Just as you create sub-folders to organize files, you create more compartments inside the root compartment. For example, a Network compartment might hold a Virtual Cloud Network and a Load Balancer, while a Storage compartment holds Block Storage and File Storage.</p>

<p align="justify">You're free to organize however suits you: by project, by region, or by team (like the production and development compartments from the earlier demos). You *can* keep everything in the root compartment, but the best practice is to create dedicated compartments to isolate and manage resources.</p>

**Key features**

1. One compartment per resource: every resource belongs to exactly one compartment. A virtual machine can be in Compartment A or B, but not both at once.

2. Access control: a policy statement specifies the tenancy or a particular compartment, so users get access only to resources within that scope. Example: allow a group to manage block storage, but only in Compartment A.

3. Cross-compartment interaction: resources in different compartments can still interact. A virtual machine can use a VNIC from a Virtual Cloud Network in another compartment, so you can keep all VCNs in one compartment and all VMs in another.

4. Moving resources: you can move a resource from one compartment to another, for example a VM from Compartment A to B.

5. Global scope: compartments span regions. If you create one in your home region (the lesson uses Phoenix), it's available in every region your tenancy is subscribed to. So instances in Phoenix and Lisbon can both sit in Compartment A.

6. Nested compartments: compartments can be nested up to **six levels deep**. For example, a project compartment, then a sub-compartment per team, then sub-compartments for each team's specific needs. This lets you map your logical hierarchy to your project structure and define more granular access control.

**Policy attachment note**

<p align="justify">The lesson says that when you attach a policy to a compartment, you are defining who can access, modify, or delete that policy. It defers the details to the upcoming policy attachment lesson.</p>

## 2.2 Compartment Quotas

how to control resource consumption in compartments using quota policies, and how to control spending using budgets.

<p align="justify">Quotas (set, unset, zero) control how much of a resource a compartment can use, and budgets control how much it can spend. Together they keep resource use efficient and costs under control.</p>

<p align="justify">One small note: the transcript says "set keyword for setting resource quota limit, and set keyword to reset quota," but the second one should be unset, as the rest of the lesson makes clear.</p>

**The scenario**

<p align="justify">Say you want only 10 bare metal instances across three departments, with the production team limited to 4 of them. As an administrator, you set compartment quotas to limit how much of a resource each compartment can consume.</p>

**Quota policy syntax**

Using the lesson's example (limit production to 4 VCNs), a quota policy has these parts:

1. Action keyword: `set`
2. Service (resource) family: such as compute-core, object-storage, or vcn. The documentation lists the family name for each resource.
3. `quota` keyword, followed by the quota name, which depends on the family. For VCN, the options include vcn-count and reserved-public-ip-count.
4. Quota count: a number, such as 4.
5. Location: `in tenancy` or `in compartment <name>`, here the production compartment.

Result: a policy that limits the number of VCNs to 4 in the production compartment.

**More examples from the lesson**

- Limit an expensive resource like Exadata to one across the entire tenancy.
- Set a limit of 10 cores for VM Standard 2 and bare metal standard compute series across the tenancy (or scope it down to one compartment).

**The three quota actions**

| Action | Purpose |
|---|---|
| set | Sets a quota limit for a resource |
| unset | Resets the quota back to the default service limit of your tenancy |
| zero | Sets the quota to zero, effectively removing access to the resource in that compartment |

**Combining zero and unset**

The lesson's example uses two statements:
1. Zero all Exadata resources for the entire tenancy, using a wildcard in place of the quota name so every Exadata resource is covered.
2. Unset the Exadata quota for the production compartment, which creates an exception: production gets the default service limit back, so Exadata is available only there.

**Budgets**

<p align="justify">Beyond quotas, you can limit OCI spending with budgets on a compartment. For example, if you allocate $2,000 per month to the production compartment, you set a budget with a threshold. You can then track actual spending and receive alerts when you reach the threshold percentage.</p>


## 2.3 Policies

### A. What is policies?

<p align="justify">A policy combines a subject (who), an action (verb and resource type), and a placement (where), with optional conditions for finer control. The lesson also showed the documentation pages for the core services, where each service lists its aggregate and individual resource types.</p>

**Ground rules**

- Everything is denied by default. Policies only ever allow something; there is no such thing as a deny policy.
- Follow least privilege: give only the minimum permission needed for someone to do their task.

**Policy syntax: four key aspects**

1. Subject: who is allowed.
2. Action: what the subject can do on which resources (verb + resource type).
3. Placement (location): the scope where access applies.
4. Condition: optional, for going more granular.

**1. Subject clause**

- Group: use the `group` keyword, then `domain name/group name`. Example: a network admin group in the production domain.
- Dynamic group: `dynamic-group` followed by `domain name/dynamic group name`, used when one service needs to call another (for example, compute instances calling Object Storage or Vault).
- OCIDs: you can use the unique identifier instead of the name.
- Any user: means anybody in the tenancy.
- Chaining groups: if several groups need the same permissions, list them in one policy (for example, `A-admin, B-admin`) instead of writing multiple policies.
- Default domain pitfall: if you don't prefix a domain name, the default domain is implied. Always prefix the domain name, even for the default domain (write `Default/group-name`), for readability.

**2. Action clause**

<p align="justify">Behind the scenes, permissions are API operations. To keep things manageable, OCI bundles them into verb and resource type pairs in plain-English syntax.</p>

Verbs (access increases as you go down):

| Verb | Meaning |
|---|---|
| inspect | Observe and monitor; nothing beyond that |
| read | Basic access, but not all capabilities of the resource |
| use | Modify pre-existing resources |
| manage | Do anything on the resource |

<p align="justify">Object examples from the lesson: inspect lets you learn about objects in a bucket (like how many, or whether one exists) without accessing the object; read lets you read the content; use covers things like re-encrypting an object with a different key version; manage covers creating and deleting. These four levels are consistent across all OCI resources.</p>

**Resource types:**

- all-resources: every resource in OCI, including future services. This is the highest level.
- Aggregate (family) types: group related resources, such as the database family, instance family, object family, volume family, or virtual network family.
- Individual types: granular choices, such as `manage db-nodes`, `use databases`, `manage vcn`, `use subnet`, or `read vcn`. These avoid granting access to every component of a service.
- Exception: some resources have no aggregate type, such as identity. To let admins create compartments or manage users and groups, you must write policies at the individual resource type level.

**3. Placement (location)**
- `in tenancy` for the entire tenancy.
- `in compartment <name>` for a specific compartment by name.
- `in compartment id <OCID>` for a compartment by OCID.

<p align="justify">Example from the lesson: allow the network admin subject to manage the virtual network family in compartment sandbox, which scopes their permissions to that compartment only.</p>

### B. Conditional Policies

how to add conditions to policies using the `where` keyword, for more advanced and fine-grained access control.

The `where` clause adds conditions to a policy using `request` and `target` variables, equal and not-equal operators, `any` and `all` for combining conditions, and strings or patterns as values. The lesson ends with a console demo.

**Recap and purpose**

A basic policy lets a subject perform actions in a placement (a compartment or the tenancy). Adding a `where` clause lets you narrow that down. A condition evaluates to True, False, or Not Applicable.

**Variables: `request` and `target`**

Conditions use variables whose names start with `request` or `target`, followed by a period.

- `request`: attributes about the request itself, meaning who or what is making it.
  - `request.user.id` with a user's OCID allows one specific user to make the request.
  - `request.permission` narrows a broad verb. For example, if a group has `manage` on objects, a condition can limit them to only `OBJECT_INSPECT` and `OBJECT_CREATE`.
  - `request.region` restricts the region the request is made in.
- `target`: attributes about the resource being acted upon.
  - `target.bucket.name` limits access to a specific bucket.
  - `target.compartment.id` refers to the compartment being acted upon.

A simple way to remember it: `request` describes who is making the request, and `target` describes what is being acted on.

**Writing conditions**

Single condition: a variable is either equal or not equal to a value, which returns True or False.

Multiple conditions: use `any` or `all` with curly braces.

| Keyword | Logic | Meaning |
|---|---|---|
| any | OR | If any sub-condition inside the braces is true, the whole condition is true |
| all | AND | Every sub-condition must be true |

**Values in conditions**

- Strings: such as an email ID or an OCID. Enclose them in single quotes.
- Pattern matching: use wildcards, for example a pattern that starts with `HR` followed by any characters.

**Examples from the lesson**

1. Restrict to a region: compartments are global and users can be enrolled in multiple regions, so a policy can let a Phoenix admin group manage resources only `where request.region = 'phoenix'`. If they try to act in another region, the condition evaluates to false and access is not granted.

2. Exclude a compartment: allow a network admin group to manage the virtual network family across the entire tenancy, except for one compartment, using `where target.compartment.id != '<compartment OCID>'`.

3. Restrict by workload type: allow the Autonomous Database admins group to manage autonomous databases where the target workload type is OLTP, Data Warehouse, or Autonomous JSON Database.

**Connection to earlier lessons**

- The network sources lesson used a condition (`request.networkSource.name`) to limit access by IP address.
- The policy optimization lessons used `target.compartment.name` conditions and `any`/`all` to consolidate statements. This lesson explains how those pieces work.

### C. Advanced Policies

how to enforce least privilege by going beyond verbs and writing policies at the level of individual permissions and API operations.

Verbs are a shortcut that hides predefined permission sets. For least privilege, combine `manage` or other verbs with conditions on specific permissions, operations, resources, or time so users get only what they need.

**Background: what verbs actually do**

A permission is the atomic unit of authorization controlling a user's ability to perform operations on resources. When you write a verb plus resource type (like `inspect volume`), OCI quietly grants one or more predefined permissions, so you don't have to know exactly which ones you need.

Permissions are always written in **ALL CAPS**, such as `VOLUME_INSPECT`, `VOLUME_UPDATE`, or `VOLUME_WRITE`.

**Volume example, level by level**

- inspect: `VOLUME_INSPECT`, which maps to the `ListVolume` and `GetVolume` API operations.
- read and use: permissions are added at each level. `use` includes inspect, update, and write permissions.
- manage: all permissions of the resource, including `CREATE`, `DELETE`, and `MOVE`.

Verbs are convenient, but they bundle permissions you may not need. To go more granular, you select individual permissions with conditions.

**Example 1: audit group and objects**

- Policy A: allow the audit group to `manage` objects in compartment Acme. The `manage` verb grants everything, so this does not enforce least privilege.
- Rewrite: limit it to a specific bucket with `target.bucket.name`, and limit it to the create permission only, so they can't update or delete anything. Access is now restricted to one bucket and one permission.

**Example 2: block volumes without delete**

Group XYZ should list, create, update, write, or move block volumes, but not delete them. Two ways to write it:
- Use `manage` with `request.permission` conditions that list each allowed permission, leaving out `VOLUME_DELETE`.
- Use `manage` with a **not-equal** condition on `VOLUME_DELETE`, so they can do everything except delete.

**Using API operations instead of permissions**

Instead of `request.permission`, you can use `request.operation` and list the API operations to allow.

**Example 3: inspect and upload objects**

To let a group inspect or upload objects in any bucket of a compartment, limit them to `OBJECT_INSPECT` and `OBJECT_CREATE`. To narrow further, add `target.bucket.name` so it applies to one bucket only.

**Going beyond permissions: time-based access**

Conditions can also use time-based variables. For example, a contractor group can be allowed to use instances only during a specific time period.

**Summary of the granularity options**

| Technique | Variable | Effect |
|---|---|---|
| Limit to a resource | `target.bucket.name` | Applies to one bucket |
| Limit to permissions | `request.permission` | Only the listed permissions |
| Exclude a permission | `request.permission !=` | Everything except that permission |
| Limit to API calls | `request.operation` | Only the listed operations |
| Limit by time | time-based variables | Access only within a time frame |

**Connection to earlier lessons**

This builds on the policy syntax and conditional policies lessons (the `where` clause with `request` and `target`), and on the optimization lessons, where listing explicit permissions was used to merge statements while following least privilege.

### D. IAM Policy Optimization

IAM Policy Optimization is the practice of reducing redundancy, merging statements, and refining permissions in OCI IAM policies so they are easier to manage, more secure, and stay within service limits. The lessons cover several optimization techniques.

**Removing redundancy**

- Exact duplicates

Identical statements attached to the same compartment, often because different teams manage policies without coordination. Remove the duplicates, set clear policy ownership, and add a review process for new policies.

- Duplicates through inheritance

Policies attached to a parent compartment are inherited by all child compartments. If compartment A lets Network Admins manage the virtual network family, the same policy in child compartment B adds nothing, so remove it.

- Duplicates through verbs

| Verb | Permission Level |
|---|---|
| inspect | View basic information only (no modifications) |
| read | View detailed resource info and capabilities |
| use | Interact with the resource (specific operations) |
| manage | Full control: create, update, delete |

> Each higher-level verb includes all permissions from lower-level verbs. `manage` = use + read + inspect.

- Restrictions in a child don’t work

A child policy listing only specific permissions (for example, security list update and move) doesn’t restrict the group, because it already inherits broad manage from the parent.

Likewise, adding an MFA condition in the child is ignored. When multiple in-scope policies apply, the policy granting the maximum permission wins, regardless of where it is attached, and later conditions trying to restrict it are ignored.

- Merging policies by group membership

Parent compartment A has children B and C, each with a similar policy for network admin groups B and C.

If both groups have the same members, combine them into one statement attached to the parent, referencing both groups. But that would also grant permissions in the parent, so add a condition: where target.compartment.name = 'B' or 'C'.

If the groups have different members, use a condition with any and all operators: the policy applies if any of the sets is true, and each set requires all of: target compartment equals B and request.groups.id equals network admin B’s OCID, or the same for C. A member of B’s group accessing C is denied.

- Enforcing Least Privilege

Using verbs grants predefined permission sets that may include more than needed. To follow least privilege:

- Explicitly list only required permissions (e.g., `INSTANCE_CREATE`, `SUBNET_ATTACH`, `INSTANCE_DELETE`)
- Remove unwanted permissions from the verb's default set
- Keeps policies focused and secure

Example: If Group X only needs to launch an instance, attach it to a subnet, and assign a network security group — don't grant `manage instances`; grant only the specific actions required.

- Multiple Groups Needing the Same Permissions

Instead of separate policies per group, use one statement referencing both groups:

```
allow group X, group Y to manage instances in compartment A
```

Then refine with **explicit actions** (create, update, delete, inspect) instead of `manage` to enforce least privilege.

---

- Using Patterns in Policy Conditions

Use naming-convention patterns to dynamically apply permissions across multiple compartments:

```
allow group X to manage instances in tenancy
 where target.compartment.name like 'ProjectX*'
```

- `ProjectX*` matches all compartments whose names start with `ProjectX`
- Combines separate production/development policies into one
- Reduces redundancy and simplifies updates

---

### E. Tag Based Access Control

how tags let you write one policy that spans many compartments, groups, and resources, instead of repeating the same policy over and over.

**Background: OCI tagging**

Tags add metadata to resources as key-value pairs, grouped in a namespace for more structured tagging. For example, you might tag resources by project, cost center, or project phase (production or development).

**What tag-based access control is**

You use tags in a policy's condition to control access. Benefits:
- Write policies that span compartments, groups, and resources.
- Scope access to many groups through a single statement.
- Grant or revoke access by applying or removing tags, without changing the original policy.

**How it works**

You add conditions with tag variables, based on a tag on either:

- the requester (a group, dynamic group, or compartment), or
- the target of the request (a resource or a compartment).

**Tags on the requester**

The variable for a group is `request.principal.group.tag.<namespace>.<key>`.

- *Example 1:* allow any user to manage instances in the HR compartment where the group's tag (namespace `operation`, key `project`) equals `Prod`. Any user in a group carrying that tag gets access.
- The same approach works for dynamic groups.
- *Example 3:* tags on a compartment. Instances in a particular dynamic group that also reside in a compartment tagged `Prod` can manage objects in the tenancy.

**Tags on the target**

The variable is `target.resource.tag.<namespace>.<key>`.
- *Example:* allow group A to manage all resources in compartment HR only if the target resources are tagged `operation.project = Prod`.
- You can also tag the target compartment, using `target.resource.compartment.tag...`.

**Real-life example 1: shared admin access to a new compartment**

- Compartments project A, B, and C each have an admin group (A-Admin, B-Admin, C-Admin) with full access to its own compartment. All three groups are tagged with namespace `employee group`, key `role`, value `Admin`.
- You now add a Test compartment that all three admin groups should manage, without creating and maintaining a separate group (people leave and join, so keeping it in sync would be painful).
- Policy: `allow any-user to manage all-resources in compartment Test where request.principal.group.tag.<employee group>.role = 'Admin'`.
- All three groups get access, and any group you tag the same way later gets access automatically, with no policy change.

**Real-life example 2: tagged compartments**

- Projects A, B, and C each contain a test and a prod child compartment. Every test compartment is tagged `ResourceGroup.Role = Test`.
- Policy: `allow group DomainA/Testers to use all-resources in tenancy where target.resource.compartment.tag.ResourceGroup.Role = 'Test'`.
- Testers get access to all three test compartments. To revoke it, change the tag value, with no policy edits.

**Service support note**

All OCI services support the policy variables `request.principal.compartment`, `request.principal.group`, and `target.resource.compartment.tag`. But not all services support `target.resource.tag`, so check the official documentation for the current list of supported services.

**Summary**

| Tag location | Variable | Use |
|---|---|---|
| Requesting group | `request.principal.group.tag...` | Access based on how the group is tagged |
| Target resource | `target.resource.tag...` | Access based on how the resource is tagged |
| Target compartment | `target.resource.compartment.tag...` | Access based on how the compartment is tagged |

Tag the requester or the target, write the policy against the tag, and manage access just by changing tags.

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

### Users

A User is a profile that represents an individual (or system) that needs to access OCI resources and applications. Users are created and managed within an identity domain, and their access is controlled by the permissions and group memberships assigned to them.

**A. User Lifecycle**

four stages in the user lifecycle:

| Stage | Description |
|---|---|
| Non-existent | The user profile has not yet been created |
| Activated | The user is created (e.g., by HR for a new hire) and has active access to OCI resources and applications based on their permissions |
| Deactivated | The user is restricted from signing in or using OCI resources (e.g., sabbatical leave). Can be reactivated later |
| Deleted | When a user retires or leaves the company, the account is deleted and all group, application, and admin role privileges are revoked |

**B. Who Can Manage/Create Users?**

The transcript identifies three ways users can be managed:

1. Tenancy Admin  
- Has permission to manage all resources in the tenancy
- Can manage users, groups, and all related identity components

2. Domain Admin  
- Part of the domain admin group
- Can manage all capabilities of that particular domain, including users and groups
- Can assign administrator roles to other users (e.g., user manager admin role), who can then manage users and groups within that domain

3. Policy-Based Permissions
- Any user can be granted permission via policies
- Example: `allow group <group_name> to manage users in tenancy`
- This allows any user in that group to manage users across the entire tenancy

**C. How to Onboard Users**

lists several methods for onboarding users to OCI IAM:

- Manual / Console Methods  
   - OCI Console or API — quick creation of users
   - CSV import (in console) — for large numbers of users and groups
   - IAM Self-Registration — for consumer users needing self-service capabilities

- External Source Integration  
   - App Catalog — bring users from applications like Oracle HCM, Oracle Unified Directory, or Oracle Internet Directory
   - SCIM APIs (Cross-domain Identity Management) — for user lifecycle automation
   - Active Directory Bridge and Provisioning Bridge — software components installed locally on-prem to sync and provision users to OCI IAM
   - Just-In-Time (JIT) Provisioning — to import users as part of federation

**Summary**  
<p align="justify">Users move through non-existent, activated, deactivated, and deleted stages. Tenancy admins, domain admins, and policy-authorized users can manage them, and you can onboard them manually, in bulk, through self-registration, or through automated integrations with external systems. The next lesson is a demo of some of these onboarding methods.</P>

### Groups

<p align="justify">A group is a collection of users who share common roles, permissions, and access policies. For example, you might have a network admin group for users who manage the network in your tenancy, or groups for people handling instances or certificate management.</P>

**Why groups are needed**  
- Simpler access management: you grant permissions to a group of users instead of to each individual user.
- Easier tracking and auditing: you can see which groups have access to specific resources, which matters for security and compliance and makes it easier to spot potential security risks.

**How groups are used in a domain**  
1. After an identity domain is created, the domain admin creates groups aligned to your organization structure and access requirements (for example engineering, marketing, or finance).
2. The domain admin adds users to those groups based on their roles, so people with similar responsibilities are together.
3. Permissions are then set through policies, which define what the users in each group can do. The lesson says policies are covered in an upcoming lesson.

**Default groups in every domain**  

IAM creates two groups in each domain:

- Domain Administrators
  - If you create an admin user during domain creation, that user is added to this group.
  - It cannot be deleted, and it must always have at least one user.
  - Any user added to it gets full control over the capabilities of that identity domain, so be careful about who you add.

- All Domain Users
  - Automatically assigned whenever a new user is created, so all new users are part of it by default.
  - It does not appear in the Groups tab.
  - If you assign this group to an application, every user in it can access that application, so keep that in mind.
  - It is created by IAM rather than by the administrator, so it cannot be deleted.

Beyond these two, you can create additional groups as needed. The lesson ends with a demo of creating groups in the console.

One note: the transcript at one point says "all identity domain" for the second group, but from context and the earlier mention it is the All Domain Users group.

### Dynamic Group

<p align="justify">A dynamic group is a group of resources (not people) whose membership is decided automatically by matching rules you write. Instead of adding members one by one, you define rules, and any resource that matches becomes a member.</p>


**Recap of terms**

- Principal: the identity of a caller trying to access or operate on a resource.
- User: any human with access to OCI resources.
- Instance: a unique virtual machine host in your tenancy.
- Service: an application developed and operated by OCI (compute, networking, IAM, and so on) that provides functionality to end users.
- Resource: a unit exposed by a service, such as a database, a load balancer, or anything you create in the cloud.

**Resource principal patterns**

The lesson uses analogies to explain three patterns.

1. Infrastructure principal (birth certificate): provisioning a resource proves it exists. IAM lets instances become authorized actors, so an instance, or an application running on it, can call other services. Example: an instance principal calling Object Storage.
2. Stack principal (passport): one principal is projected on top of another, giving the resource the permissions and credentials to act within OCI. Example: a database calling Object Storage to keep backups.
3. Ephemeral principal (temporary one-day badge): short-lived credentials using injected identifiers. Example: functions given limited-time access to Object Storage.

**What a dynamic group is**

<p align="justify">A dynamic group groups these resource principals together as "principal actors," similar to how user groups group people. You then write policies for the dynamic group that permit its members to make API calls to OCI services. Examples: an instance calling Object Storage, a database calling the Vault service, or a function calling another service.</p>

**Why "dynamic"**

<p align="justify">Membership is defined by matching rules. For example, a rule can say that instances in a particular compartment are members. If you launch or delete instances in that compartment, membership updates automatically, with no manual adding or removing.</p>

**Matching rule examples**

- All instances in a compartment, by specifying the compartment ID.
- A specific instance, by specifying its instance ID.
- A resource type (for example `dbaas`) combined with a compartment.
- Resource types such as functions or certificates within a compartment.

**Policies for dynamic groups**

<p align="justify">A policy uses the keyword `dynamic-group`, followed by the domain name and group name. The lesson's example allows the members to manage objects in the tenancy, with additional conditions limiting it to a particular bucket and a specific region. Members could be a group of instances or a certificate authority keeping records in buckets. A similar policy lets a `DatabaseBackUp` dynamic group manage objects, again with extra conditions.</p>

**Workflow**

1. Create the dynamic group.
2. Define the matching rule that adds principal actors to it.
3. Write policies granting access.

Without a policy, the members can't do anything.

## 4.4 Administrations Roles

<p align="justify">When an identity domain is created, a domain admin is created with it. This admin is a superuser who can manage users, groups, applications, system configuration, and security settings, as well as audit and notification actions. The domain admin often wants to share some of that responsibility, for example giving one person user management duties or making someone the security admin. Administrator roles let the domain admin delegate these duties.</p>

<p align="justify">The roles are predefined and come with a broad set of permissions for managing the domain and its components, so you don't need to write complex policy statements.</p>

**The predefined roles**

| Role | What it can do |
|---|---|
| Identity Domain Administrator | Superuser with access to all capabilities of the domain; responsible for delegating roles to other users |
| Security Administrator | Manages system settings and security configurations, password policies, sign-in policies, multi-factor authentication, and identity providers |
| Application Administrator | Creates, updates, and manages applications; grants or revokes access to an application for users and groups |
| User Administrator | Manages users, groups, and their memberships: creating and deleting users and groups and related capabilities |
| User Manager | Has more limited permissions than User Administrator; can be assigned to manage all users or users in a specific group; handles account updates, activations, deactivations, password resets, and more |
| Help Desk Administrator (user support) | Manages user accounts, unlocks them, and handles password resets, authentication factors, and bypass codes |
| Audit Administrator | Generates and runs reports for the identity domain and tracks activities |

**Scope: roles vs. policies**

<p align="justify">These roles apply to users within that particular domain and give granular access to the applications and data planes integrated with it. They do not extend to compartments, which is what makes them different from policy-based access management.</p>

**Key benefits**

- Predefined roles with well-defined permissions make the domain easier to manage.
- Roles are tied to the capabilities of the identity domain, so they stay relevant to your organization's context.
- Delegation is simpler: you assign a role instead of navigating complex policies, and the user doesn't need to understand policy management in depth.
- The roles align with cloud security best practices.

**Summary**

<p align="justify">Administrator roles are an effective way to delegate responsibilities within a domain, simplify access management, and follow security best practices. The lesson ends by pointing to a demo.</p>

## 4.5 Multiple identity domains

**The core question**

If OCI already gives you a Default domain, why create more? Because one domain for everything doesn't work well in a large or complex organization.

**Reasons for multiple domains**

1. Isolation of identities and administrative control  

Each domain is like a separate container with its own users and integrated applications. Example: a Production domain and a Development domain. People in one can't interfere with the other.

2. Different security rules per domain  

Each domain can have its own security policies, access controls, and compliance settings. For instance, production users might need stricter MFA and password rules than developers.

3. Easier organization  

The lesson compares it to folders on a desktop: instead of one giant pile of identities, you group them logically.

4. Granular administration

Each domain can have its own administrators, so the team that runs Dev doesn't need power over Prod.

<img width="1623" height="544" alt="Screenshot from 2026-11-10 07-23-27" src="https://github.com/user-attachments/assets/07a28bc2-e3aa-4c3b-88bd-f14d61cef583" />


# 5. Network Sources

how to use network sources to control access in OCI based on the IP address a request comes from.

<p align="justify">Create a network source with the allowed IPs, then reference it in a policy condition. The next lesson is a demo of setting up network sources in the console.</p>

**The idea**

<p align="justify">Think of a network source as a gatekeeper: it allows access to your resources only if the request originates from the IP addresses you've specified.</p>

**How it works: two steps**

**1. Define the IP addresses**

- Create a network source object and add the IP addresses you want to allow.
- The list can include addresses from your Virtual Cloud Network (VCN), public IP addresses, or both.
- It can be a long list or just a single IP address, depending on your needs.

**2. Write a policy that uses it**

- Write a normal policy that allows a group to perform actions on resources in a compartment or tenancy.
- Scope it down with an additional condition using the variable `request.networkSource.name`, with your network source as the parameter.
- The policy then lets the group manage those resources only if the request comes from an IP address in that network source.

**Why use it**

<p align="justify">It protects critical resources by allowing access only from specific locations, such as your office, a few trusted public IP addresses, or particular VCNs.</p>

**Connection to earlier lessons**

<p align="justify">This builds on the policy syntax lesson, where the fourth element of a policy, the optional condition, lets you go more granular. Network sources are one practical use of that condition clause.</p>




