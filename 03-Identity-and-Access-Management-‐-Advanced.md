# 1. Policy Inheritance and Attachment for Compartments
# 2. Conditional Policies
# 3. Advanced Polices
# 4. Tag Based Access Control
# 5. Network Sources
# 6. Dynamic Groups
# 7. IAM Policy Optimization 
# 8. Use-Case: Object Level IAM

---

.\
.\
.\
.\
.

---

# 1. Policy Inheritance and Attachment for Compartments

### Policy Inheritance

Definition: It is the principle by which a compartment automatically inherits any policy from its parent compartment. That is, access permissions flow downstream in the compartment hierarchy.

Example taught:

- There is a default administrator policy in the root compartment that cannot be edited or deleted. The "admin" group (without a domain prefix, indicating it belongs to the default domain) has permission to manage all resources in any compartment of the tenancy.
- If we have a hierarchy: Root → A → B → C, and we write a policy in compartment A giving the Domain1/NetworkAdmin group permission to manage VCNs (Virtual Cloud Networks) in compartment A, this group will also be able to manage VCNs in compartments B and C, as the permission flows down.

Conclusion: Inheritance explains why a policy written at the root (tenancy) can manage resources in any descendant compartment.

### Policy Attachment

Definition: When creating a policy, it must be attached to a specific compartment (or to the tenancy/root). The location where the policy is attached determines who can modify or delete it.

Example taught:

- Policy 1 attached to the root compartment → any user with permission to manage policies in the tenancy can update or delete it.
- Policy 2 attached to the parent compartment → only those who manage policies in that compartment can change it.
- Policy 3 attached to the child compartment → only those who manage policies in that child compartment can change it.
- A user with access only to the child compartment cannot modify or delete policies attached to the root compartment.

Important point: The policy can be attached at any level of the hierarchy, but the full path must be provided when the policy is written at a higher level that does not directly "see" the target compartment.

<img width="1518" height="766" alt="Screenshot from 2026-09-24 11-32-53" src="https://github.com/user-attachments/assets/f4dbb8b2-2e5f-46a7-a9b8-5c741b03cd63" />

<img width="1518" height="766" alt="Screenshot from 2026-09-24 11-33-23" src="https://github.com/user-attachments/assets/c8e21fda-6df1-4077-ab08-9a7fd2efebcd" />

<img width="1557" height="773" alt="Screenshot from 2026-09-24 11-33-55" src="https://github.com/user-attachments/assets/6a2694cf-dee4-4162-99c2-55a833135500" />

<img width="1558" height="794" alt="Screenshot from 2026-09-24 11-34-46" src="https://github.com/user-attachments/assets/9417e9a5-3ad3-44bb-b404-f176902b162c" />

# 2. Conditional Policies

This section explains how to create conditional policies in Oracle Cloud Infrastructure (OCI) using the `where` clause to add conditions that make access control more advanced, refined, and granular. The complete content definition follows.

### What are Conditional Policies?

Definition: These are policies that, in addition to the basic structure Allow <subject> to <action> in <location>, include a where clause with conditions. These conditions are evaluated as True, False, or Not Applicable.

Why use them?

- They allow for more complex, advanced, and refined access control.
- They restrict broad permissions to specific cases (e.g., region, compartment, resource type, specific permission).

### Condition Variables

Conditions use variables prefixed by request or target, followed by a period.

Request variable

Refers to attributes about the request itself (who is making the request and what is being requested).

Examples:

- request.user.id → allows access only to a user with a specific OCID.
- request.permission → restricts a broad permission (e.g., manage) to only specific permissions such as `OBJECT_INSPECT` and `OBJECT_CREATE`.
- request.region → restricts access to a specific region.

Target variable

Refers to the resource targeted by the request and its attributes.

Examples:

- target.bucket.name → limits access to a specific bucket.
- target.compartment.id → restricts access to a specific compartment.
- target.workload.type → restricts access to specific workload types (e.g., OLTP, Data Warehouse, Autonomous JSON Database).

### Types of Conditions

Single Condition

Uses an equality (=) or inequality (!=) operator. The result is True or False.

Example:
```text
request.region = 'Phoenix'
target.compartment.id != 'ocid1.compartment.oc1..xxxx'
```

Multiple Conditions

They use two keywords: any and all.

Example with any:
```text
where any { request.region = 'Phoenix', request.region = 'Ashburn' }
```

<img width="1558" height="794" alt="Screenshot from 2026-09-24 11-38-53" src="https://github.com/user-attachments/assets/7afce8ba-5fe9-48d1-8bc6-8b58f7d0cf87" />

<img width="1569" height="799" alt="Screenshot from 2026-09-24 11-39-49" src="https://github.com/user-attachments/assets/9a351fe2-2b9c-4d80-a0ac-e3ab9bd86a0c" />

<img width="1597" height="731" alt="Screenshot from 2026-09-24 11-40-38" src="https://github.com/user-attachments/assets/593ea8c6-26a9-4d82-8168-cdf31bd00ad7" />

<img width="1597" height="731" alt="Screenshot from 2026-09-24 11-41-08" src="https://github.com/user-attachments/assets/ef45d7f8-a105-4cea-8a3c-775ae2bb3814" />

<img width="1613" height="785" alt="Screenshot from 2026-09-24 11-41-42" src="https://github.com/user-attachments/assets/a6d85670-566d-4742-a740-3f9d94030313" />

# 3. Advanced Polices

How to apply the Least Privilege Principle when writing policies in Oracle Cloud Infrastructure (OCI), going beyond the permissions predefined by verbs (manage, inspect, use, read) and using individual permissions, API operations, conditions, and even time-based variables.

### What are Permissions?

- Definition: Permissions are the atomic units of authorization that control a user's ability to perform operations on resources.
- In OCI, permission management is done through verbs: manage, inspect, use, read.
- These verbs simplify the granting of multiple related permissions, covering a broad set of access rights.
- When writing a policy, we use verb + resource type. OCI, in the background, grants one or more predefined permissions.

### Applying the Principle of Least Privilege

Example 1: Restricting manage access to a specific bucket and permission 

- Original policy (without least privilege):
```text
Allow group Audit to manage objects in compartment Acme
```
The verb "manage" grants all permissions, violating even the least privileged.

- Policy rewritten (with less privilege):
```text
Allow group Audit to manage objects in compartment Acme
where target.bucket.name = 'bucket-name'
```

- Restricts it to a specific bucket.
```text
Allow group Audit to manage objects in compartment Acme
where request.permission = 'OBJECT_CREATE'
```

### Allow everything except volume deletion

Purpose: Group XYZ can list, create, update, write, and move block volumes, but cannot delete them.

Approach 1 — List allowed permissions:

```text
Allow group XYZ to manage volumes in compartment Acme
where request.permission = 'VOLUME_LIST'
   or request.permission = 'VOLUME_CREATE'
   or request.permission = 'VOLUME_UPDATE'
   or request.permission = 'VOLUME_WRITE'
   or request.permission = 'VOLUME_MOVE'
```

VOLUME_DELETE is not included.

Approach 2 — Use inequality operator:

```text
Allow group XYZ to manage volumes in compartment Acme
where request.permission != 'VOLUME_DELETE'
```

### Inspect or upload objects in a specific bucket

Purpose: The group can inspect or upload objects in any bucket within a compartment, but is limited to a specific bucket.

```text
Allow group GroupName to manage objects in compartment Acme
where any {
   request.permission = 'OBJECT_CREATE',
   request.permission = 'OBJECT_INSPECT'
}
``` 

### Time-Based Access

Objective: A group of contractors can access or use instances only during a specific period.

```text
Allow group Contractors to use instances in compartment Acme
where request.time >= '2024-01-01T00:00:00Z'
  and request.time <= '2024-12-31T23:59:59Z'
```
It uses time-based variables to restrict access to specific time intervals.


<img width="1610" height="826" alt="Screenshot from 2026-09-24 11-46-10" src="https://github.com/user-attachments/assets/c61c9598-93d3-4211-b788-33be187a1b92" />

<img width="1598" height="768" alt="Screenshot from 2026-09-24 11-46-42" src="https://github.com/user-attachments/assets/0d5f5e11-b193-4dbf-8a99-73fc78df8ac6" />

<img width="1606" height="848" alt="Screenshot from 2026-09-24 11-47-11" src="https://github.com/user-attachments/assets/68deee0e-1586-4779-b4af-fdfbef635287" />

<img width="1606" height="848" alt="Screenshot from 2026-09-24 11-47-35" src="https://github.com/user-attachments/assets/afc56d40-dc4a-4479-b745-606a55ed17fd" />

# 4. Tag Based Access Control

How to use tags in Oracle Cloud Infrastructure (OCI) to simplify and make access control more flexible, allowing you to write policies that cover multiple compartments, groups, and resources without having to create repeated policies for each one.

### 1. What is Tag-Based Access Control?

Definition: It's an OCI feature that allows you to add metadata (key-value pairs) to resources and use them in policies to control access. Instead of writing policies for each compartment, group, or resource individually, you write a single tag-based policy.

How it works:

- You add tags to resources (e.g., Project, CostCenter, ProjectPhase as Production or Development).
- You use tag variables in the policy conditions (where clauses).
- Access is granted or revoked by applying or removing tags, without altering the original policy.

Advantages:

- Avoids creating the same policy repeatedly for each compartment/resource.
- A single policy can cover multiple groups, resources, and compartments.
- Easy to manage: to revoke access, simply change or remove the tag.
- New groups/resources with the correct tag automatically gain access.

### 2. Tag Variables in Policies

Tags are used in conditions with variables prefixed by request or target. Tags always have a namespace + key + value.

**Tags in the Requester (request.principal)**

Used when the tag is applied to the one making the request (group, dynamic group, or compartment).

| Variável |	Aplicação |
|----------|--------------|
| request.principal.group.tag |	Tag aplicada a um grupo (ou usuários do grupo).|
| request.principal.dynamicgroup.tag |	Tag aplicada a um dynamic group. |
| request.principal.compartment.tag |	Tag aplicada a um compartimento do solicitante.|

Example — Tag in the group:

```text
Allow any-user to manage instances in compartment HR
where request.principal.group.tag.Operations.Project = 'Prod'
```

Any user belonging to a group with the tag Operations.Project = 'Prod' can manage instances in the HR compartment.

**Tags on the Target**

Used when the tag is applied to the target resource or the compartment where the target resource resides.

| Variable | Application |
|----------|--------------|
| target.resource.tag | Tag applied to the target resource. |
| target.resource.compartment.tag | Tag applied to the target resource's compartment.|

Example — Tag on the target resource:

```text
Allow group GroupA to manage all-resources in compartment HR
where target.resource.tag.Operations.Project = 'Prod'
```

### 3. Practical Examples in Real-World Scenarios

Example: Test Compartment with Multiple Admin Groups

Scenario:

- Three compartments: Project A, Project B, Project C.
- Each has its own admin group: A-Admin, B-Admin, C-Admin.
- All three admin groups have the tag EmployeeGroup.Role = 'Admin'.
- Each admin has full access to their own compartment via traditional policies.

Problem: Create a new "Test" compartment and grant access to all three admin groups without creating a new group and without manually managing user login/logout.

Solution with Tag-Based Access Control:
```text
Allow any-user to manage all-resources in compartment Test
where request.principal.group.tag.EmployeeGroup.Role = 'Admin'
```

<img width="1606" height="848" alt="Screenshot from 2026-09-24 11-48-14" src="https://github.com/user-attachments/assets/25baa0de-c0e5-480a-a132-c75ec0212ec7" />

<img width="1606" height="848" alt="Screenshot from 2026-09-24 11-48-37" src="https://github.com/user-attachments/assets/565e4b6a-9c98-4415-bddb-84d57bf82d54" />

<img width="1598" height="843" alt="Screenshot from 2026-09-24 11-49-15" src="https://github.com/user-attachments/assets/de326e3b-7d7f-46e5-a24e-50bac496a648" />

<img width="1598" height="843" alt="Screenshot from 2026-09-24 11-49-39" src="https://github.com/user-attachments/assets/09363e88-6a19-4c67-aa64-976f2f3dced6" />

<img width="1598" height="843" alt="Screenshot from 2026-09-24 11-50-05" src="https://github.com/user-attachments/assets/5fa4b30e-fbdd-4323-b96c-22d9a5dc90c4" />

<img width="1601" height="754" alt="Screenshot from 2026-09-24 11-50-31" src="https://github.com/user-attachments/assets/9d5c0f41-e3ae-4b7d-92db-9cf444f2fcb9" />

# 5. Network Sources

How to use Network Sources in Oracle Cloud Infrastructure (OCI) to control access to resources based on the source IP addresses of requests. It's a mechanism that adds an extra layer of security, allowing only requests from trusted IPs to access specific resources.

### 1. What is Network Sources?

Definition: Network Sources is a mechanism that controls access based on the source IP addresses of requests. It works like a gatekeeper that only allows access to your resources if the request comes from the IP addresses you have specified.

Analog used: It's like a gatekeeper that only allows access if the request comes from authorized IPs.

### 2. How Does it Work? (2-Step Process)

**Step 1: Define the IP Addresses (Create the Network Source)**

- Create a list of IP addresses you wish to allow.
- These IPs can come from:
   - Virtual Cloud Network (VCN) — Private IPs from your cloud network.
   - Public IPs — Trusted external addresses.
- Create a Network Source object and add the IPs to it.
- The Network Source can contain:
   - A long list of IPs.
   - Or just a single IP.
   - The choice depends on your needs.

Summary of Step 1: Create a Network Source object containing the list of allowed IPs (VCN and/or public).

**Step 2: Write the policy with the Network Source condition**

- Write a policy that allows a group of users to perform actions on resources in a compartment or tenancy.
- Add a condition to restrict access to the Network Source created in Step 1.
- Use the keyword request.networkSource.name in the policy, passing the Network Source name as a parameter.

Syntax of politics:
```text
Allow group <nome-do-grupo> to <ação> <recurso> in <compartimento/tenancy>
where request.networkSource.name = '<nome-do-network-source>'
```

What this policy does:

It allows the user group to manage resources in the tenancy only if the request originates from the IP addresses specified in the Network Source.

### 3. Practical Example

Scenario: You want a group of users to only be able to manage resources if they are accessing them from the company network.

**Step 1 — Create Network Source:**

- Name: OfficeNetwork
- Included IPs: Public IPs of the office and/or CIDR of the company's VCN.

**Step 2 — Write the policy:**
```text
Allow group Developers to manage all-resources in tenancy
where request.networkSource.name = 'OfficeNetwork'
```

<img width="1601" height="754" alt="Screenshot from 2026-09-24 11-51-50" src="https://github.com/user-attachments/assets/b055e532-ba0a-41d4-bd61-f8d563f76947" />

<img width="1598" height="849" alt="Screenshot from 2026-09-24 11-52-36" src="https://github.com/user-attachments/assets/00597f69-3324-474e-9326-97f63acda8b3" />

<img width="1598" height="849" alt="Screenshot from 2026-09-24 11-53-16" src="https://github.com/user-attachments/assets/30cc64e7-5407-41ee-84b4-c18567270d41" />

# 6. Dynamic Groups

The concept of Dynamic Groups in Oracle Cloud Infrastructure (OCI) allows you to group resource principals (such as instances, functions, databases) and write policies so that these resources can make API calls to other OCI services. Before getting to Dynamic Groups, the lesson recaps important terms and introduces the three resource principal patterns.

### 1. Recap of Important Terms

| Term | Definition |
|------|------------|
| Principal | Identity of the person attempting to access or operate on a resource.|
| User | Any human being with access to OCI resources.|
| Instance | A virtual machine/single computer host in the OCI tenancy.|
| Service | Application developed and operated by OCI (e.g., Compute, Networking, IAM).|
| Resource | Unit or instance of an entity exposed by a service (e.g., database, load balancer).|

### 2. Resource Principal Patterns (Principal Types)

Before understanding Dynamic Groups, it is necessary to know the three resource principal patterns:

**Infrastructure Principal (Instance Principal)**

Analogy: Birth certificate — proves the existence of a resource in OCI.

Definition: OCI IAM has the ability to make instances authorized actors (principals). That is, instances and applications running on them can call and manage other services (e.g., Object Storage).

Example: Instance Principal — the instance acts as the principal and performs actions on service resources.

**Stacked Principal**

Analogy: Someone with a birth certificate obtains a passport—the passport represents the ability to interact with other resources.

Definition: You project one principal on top of another. A service controls a resource that specifies the intent of the resource.

Example: A database that calls Object Storage to store backups.

**Ephemeral Principal**

Analogy: Temporary badge valid for one day — temporary credentials for short-term actions.

Definition: Uses injected identifiers to grant temporary access.

Example: Functions — a function is created and temporary access to other services (e.g., Object Storage) is granted for a limited time.

### 3. Dynamic Groups

**What are they?**

Definition: Dynamic Groups allow you to group resource principals (instances, functions, databases, etc.) as "principal actors," similar to user groups. Then, policies are written for these dynamic groups, allowing the principal actors to make API calls against OCI services.

Examples of use:

- Instance calling Object Storage.
- Database calling Vault Service.
- Functions calling any other OCI service.

**Why "Dynamic"?**

Because Dynamic Groups are created using matching rules. Members can change dynamically—if you create or delete instances in a compartment, the group membership changes automatically, without manual maintenance.

Example rule: "Instances from a given compartment will be members of this dynamic group."

### 4. Matching Rules

When creating a Dynamic Group, a matching rule is defined to specify the members. Examples shown:

| Rule Type | Description |
|-----------|-------------|
| All instances in a compartment | Specifies the compartment ID.|
| Any instance in a compartment | Specifies the compartment ID.|
| Specific instance | Specifies the instance ID.|
|Resource type + compartment |Ex.: dbaas (Database as a Service) in a specific compartment.|
|Functions or certificates | Resources of type functions or certificates in a compartment. |

### 5. Writing Policies for Dynamic Groups

After creating the Dynamic Group with the matching rule, it is necessary to write a policy to grant access to the main actors. Without a policy, the members of the dynamic group cannot do anything.

Syntax:
```text
Allow dynamic-group <domain>/<group-name> to <ação> <recurso> in <compartimento/tenancy>
where <condições adicionais>
```

<img width="1560" height="570" alt="Screenshot from 2026-09-24 12-10-36" src="https://github.com/user-attachments/assets/0607c1dc-8123-41bc-ad5d-0eff08c2c9e7" />

<img width="1544" height="684" alt="Screenshot from 2026-09-24 12-11-15" src="https://github.com/user-attachments/assets/da47acbf-ea49-4288-aac9-59bc55b68be5" />

<img width="1530" height="766" alt="Screenshot from 2026-09-24 12-12-29" src="https://github.com/user-attachments/assets/abfc98e1-9607-4e26-b50c-538c3d0aa121" />

<img width="1530" height="766" alt="Screenshot from 2026-09-24 12-12-58" src="https://github.com/user-attachments/assets/e9c2af7f-79fa-4d56-9697-e2f73d38dc18" />

<img width="1530" height="766" alt="Screenshot from 2026-09-24 12-13-19" src="https://github.com/user-attachments/assets/a8def5e5-38f7-40c7-acfa-72ac3a6115a7" />

<img width="1596" height="783" alt="Screenshot from 2026-09-24 12-14-04" src="https://github.com/user-attachments/assets/1b4ef611-da88-4d57-85f1-813909096ff6" />

<img width="1535" height="773" alt="Screenshot from 2026-09-24 12-14-31" src="https://github.com/user-attachments/assets/01a8c88b-6b78-4f7c-9b0b-8c00f839c787" />

<img width="1535" height="773" alt="Screenshot from 2026-09-24 12-14-56" src="https://github.com/user-attachments/assets/7639869d-da10-4949-956c-73bd247f31bf" />

# 7. IAM Policy Optimization 

This video tutorial teaches practical ways to simplify and optimize IAM policies in Oracle Cloud Infrastructure (OCI) by removing redundancies and duplicates, grouping policies, and applying appropriate conditions. The goal is to stay within policy boundaries, facilitate management, and simplify security audits.

### 1. Why Optimize IAM Policies?

Analog used: IAM policies are like a lock and key system. Having multiple keys for the same lock complicates access and creates vulnerabilities. Ideally, the right person should have the right key for the right resource.

Reasons to optimize:

- Performance: Many policies can delay API calls and impact application performance.
- OCI Limits: OCI imposes limits on the number of policies and statements. Reaching these limits restricts the scalability of the environment.
- Management: Fewer policies are easier to manage, audit, and update.
- Security: A leaner access control model is more secure and efficient.

### 2. Optimization Examples

**Removing Exact Duplicates**

- Scenario: Identical policy statements attached to the same compartment, granting the same permissions to the same groups/users/resources.
- Cause: Different teams manage policies in the same scope without proper coordination.
- Solution:
   - Remove duplicate statements.
   - Establish clear policy ownership within the organization.
   - Implement a review process for new policies.

**Removing Redundant Policies Due to Inheritance**

Scenario: Compartment A has a policy that allows the Network Admins group to manage virtual-network-family. Compartment B (child of A) has a similar policy with the same permissions.

Problem: The second policy is redundant because IAM policies follow the inheritance model—any policy attached to a parent compartment is automatically inherited by all children.

Solution: Remove the policy from compartment B. Always check the permission scope before writing a policy.

**Redundancy by Maximum Permission**

Scenario 1:

Compartment A: group can manage virtual-network-family.

Compartment B (child): same group can use virtual-network-family.

Problem: The policy in B is redundant because B inherits manage from A — and manage already includes use and all lower levels.

Solution: Remove the redundant policy from B.

<img width="1535" height="773" alt="Screenshot from 2026-09-24 12-16-09" src="https://github.com/user-attachments/assets/e8f5a979-26ea-40e5-b5ed-be3c47f77a0c" />

<img width="1576" height="725" alt="Screenshot from 2026-09-24 12-16-37" src="https://github.com/user-attachments/assets/1509acc7-e473-4ce5-b54d-3998b98df1f5" />

<img width="1600" height="723" alt="Screenshot from 2026-09-24 12-17-04" src="https://github.com/user-attachments/assets/f2036326-7c91-4bf1-b2e1-24eb2d1280ad" />

<img width="1600" height="723" alt="Screenshot from 2026-09-24 12-17-27" src="https://github.com/user-attachments/assets/d3e2b751-1c59-49a0-9f36-85130327368b" />

<img width="1595" height="808" alt="Screenshot from 2026-09-24 12-17-56" src="https://github.com/user-attachments/assets/621fec68-552b-436d-86a9-ce1f7f00d57b" />

<img width="1596" height="772" alt="Screenshot from 2026-09-24 12-18-30" src="https://github.com/user-attachments/assets/5a95bc2a-3cd6-4f92-9ac6-e739204c477f" />

<img width="1595" height="767" alt="Screenshot from 2026-09-24 12-18-54" src="https://github.com/user-attachments/assets/87d91843-e047-4ab0-97c7-baa2fbe64696" />

<img width="1581" height="698" alt="Screenshot from 2026-09-24 12-19-22" src="https://github.com/user-attachments/assets/bf33c94c-1310-4c6b-b9c1-0c678881eb85" />

<img width="1582" height="762" alt="Screenshot from 2026-09-24 12-19-55" src="https://github.com/user-attachments/assets/44e9b978-43ac-4f39-b641-87d750aea642" />

<img width="1582" height="762" alt="Screenshot from 2026-09-24 12-20-24" src="https://github.com/user-attachments/assets/a3650dae-8381-407f-bfe8-4929fcc46bb3" />

# IAM Policy Optimization - Part 2

Part 2 of the video lesson delves into techniques for **refining IAM policies** in Oracle Cloud Infrastructure (OCI), making them more efficient and secure. The focus is on **merging policy statements**, **applying the principle of least privilege with explicit permissions**, **combining permissions for multiple groups**, and **using patterns in conditions**.

---

### 1. Base Scenario: Launching a Compute Instance in Compartment A

To launch a compute instance, several permissions are required. In the example, the VCN has already been created by an admin, and the operator has been added to **group X**.

#### Required Policies (before optimization):

**1. Attach the instance to a subnet:**
``` Allow group X to use subnets in compartment A
```
**Included Permissions:**
- `SUBNET_READ` — view subnet details.

- `SUBNET_ATTACH` — attach the instance to the subnet.

- `SUBNET_DETACH` — detach resources from the subnet.

**2. Manage instances:**
``` Allow group X to manage instances in compartment A
```
**Included permissions:**
- `INSTANCE_CREATE` — create instances.

- `INSTANCE_DELETE` — delete instances.

- Other instance management permissions.

**3. Access the application catalog:**
``` Allow group X to read catalog listings in compartment A
```
**Included permissions:**
- View available listings for resources in the compartment.

---

### 2. Optimization 1: Merge Multiple Declarations into a Single One

**Problem:** The same group receives multiple permissions for different types of resources through separate declarations. **Solution:** Merge the permissions into **a single policy statement**, listing the explicit permissions instead of using verbs.

**Consolidated Policy (example):**

``` Allow group X to use subnets in compartment A
where request.permission = 'SUBNET_READ'
or request.permission = 'SUBNET_ATTACH'

or request.permission = 'SUBNET_DETACH'

Allow group X to manage instances in compartment A
where request.permission = 'INSTANCE_CREATE'

or request.permission = 'INSTANCE_DELETE'

or request.permission = 'INSTANCE_INSPECT'

Allow group X to read catalog listings in compartment A

```

**Benefits:**

- Minimizes the number of policy statements.

- Simplifies auditing and governance.

- Assigns **only the necessary permissions** (principle of least privilege).

### 3. Optimization 2: Applying the Principle of Least Privilege with Explicit Permissions

**Problem:** Using verbs (such as `manage`) grants **additional predefined permissions** that may not be necessary.

**Example:** If the goal is only to launch an instance, attach it to a subnet, and assign it to a network security group, using verbs may grant more permissions than necessary.

**Solution:** Refine the policy by **removing unwanted permissions** and including **only the necessary permissions** for the specific use case.

**Result:**

- More focused and secure policy.

- Minimizes unnecessary access.

- Alignment with the principle of least privilege.

4. Optimization 3: Combining Permissions for Multiple Groups

**Problem:** Creating separate policies for each group that needs the same permissions.

**Solution:** Use **a single policy statement** to cover all groups.

**Example:** If groups X and Y need access to instances:

``` Allow group X, Y to manage instances in compartment A

```

**Refinement with explicit permissions:**
``` Allow group X, Y to manage instances in compartment A
where request.permission = 'INSTANCE_CREATE'
or request.permission = 'INSTANCE_UPDATE'

or request.permission = 'INSTANCE_DELETE'

or request.permission = 'INSTANCE_INSPECT'

```
- Adds only the necessary permissions in a single statement.

- Follows the principle of least privilege.

- Ensures that only the necessary access is granted.

### 5. Optimization 4: Using Patterns in Conditions

**Definition:** Patterns allow you to apply permissions **dynamically** based on naming conventions.

**Example:** A pattern like `ProjectX*` matches all compartments whose names **begin with** `ProjectX`.

**Application:** Combine separate policies for production and development into **a single policy** using patterns.

**Example:**
``` Allow group Developers to manage instances in compartment ProjectX*

```
- Reduces redundancy.

- Simplifies policy updates in multi-compartment environments.

<img width="1477" height="785" alt="Screenshot from 2026-09-24 12-21-31" src="https://github.com/user-attachments/assets/637df4d9-df70-4ffa-b853-0b53b96cc02d" />

<img width="1566" height="723" alt="Screenshot from 2026-09-24 12-22-33" src="https://github.com/user-attachments/assets/591a97ed-9f65-42f7-8eb5-196da259c21d" />

<img width="1566" height="723" alt="Screenshot from 2026-09-24 12-22-53" src="https://github.com/user-attachments/assets/6498642c-bba1-41f4-a30d-c67ee39501b0" />

<img width="1566" height="723" alt="Screenshot from 2026-09-24 12-23-28" src="https://github.com/user-attachments/assets/1552ebf3-7651-4380-9e79-ac3515562fbf" />

<img width="1566" height="774" alt="Screenshot from 2026-09-24 12-24-09" src="https://github.com/user-attachments/assets/34223b55-3ef2-4864-90f4-bc1f631e0418" />

<img width="1626" height="778" alt="Screenshot from 2026-09-24 12-24-43" src="https://github.com/user-attachments/assets/6a01b016-cc76-449d-a413-2a4bd683d3db" />

<img width="1626" height="778" alt="Screenshot from 2026-09-24 12-25-08" src="https://github.com/user-attachments/assets/13d2cf4f-3a15-444e-aed7-c94da83c0b64" />

<img width="1626" height="789" alt="Screenshot from 2026-09-24 12-25-28" src="https://github.com/user-attachments/assets/1ded0e3d-5073-485f-8f46-9d0de9c32f01" />

<img width="1625" height="809" alt="Screenshot from 2026-09-24 12-25-50" src="https://github.com/user-attachments/assets/5caadff4-4086-4c95-b701-172169b096a3" />


# 8. Use-Case: Object Level IAM

This video lesson teaches how to use OCI's IAM (Identity and Access Management) to define **granular access control policies at the object level** within OCI Object Storage. This level of control is essential for workloads such as **data lakes, big data, and IoT applications**, where it is necessary to manage secure and flexible access to **millions of objects**.

### 1. Basic Review of OCI Object Storage

**Definition:** A scalable, high-performance service designed to handle large volumes of data, ensuring fast and reliable access, durability (multiple data copies), and continuous integrity monitoring.

**Main Components:**

- **Bucket:** A container that organizes and stores unstructured data (files, images, videos).

- **Object:** Each item stored within a bucket (image, video, document).

**Lesson Focus:** Applying access control at the **object** level within buckets.

### 2. Object Storage Policies (before the object level)

Traditionally, policies are defined for:
- **Buckets** (e.g., `manage buckets`).
- **Objects** (e.g., `manage objects`).
- **Single-object family policy**.

These policies can be applied at the **tenancy level** or the **compartment level**, granting access to all buckets and objects within the defined scope.

**Intermediate granularity:** Add conditions for a **specific bucket** (e.g., `target.bucket.name = 'BucketA'`), allowing only certain actions (e.g., `OBJECT_CREATE`, `OBJECT_INSPECT`).

**Limitation:** When multiple applications or users need different permissions for **different objects within the same bucket**, it is necessary to go beyond the bucket level.

3. Object-Level Permissions

**Definition:** Allows you to assign permissions to **individual objects or groups of objects** within a bucket, using the **`target.object.name`** variable.

**How ​​it works:**
- The `target.object.name` variable allows you to refine access control down to the **object level**.

- Allows you to define permissions for **specific files or folders**.

- Assigns different access levels to users or applications.

- Restricts actions such as **reading, writing, deleting, or copying** specific objects.

- Supports large workloads (buckets with millions of objects).

**IAM Scope Hierarchy:**

Tenancy → Compartment → Bucket (via conditions) → Object (via target.object.name)

### 4. Examples of IAM Policies at the Object Level

#### Example 1: Full access to objects in a specific folder

**Objective:** To grant full access (read, write, delete) to all objects within the `prod` folder in the `test` bucket.

```Allow group GroupName to manage objects in compartment Acme
where target.bucket.name = 'test'

and target.object.name = 'prod*'

```
- `target.object.name = 'prod*'` restricts access **only** to objects in the `prod` folder.

#### Example 2: Read-only access to objects in a folder

**Objective:** To provide read-only access to objects in the same folder `prod`.

```Allow group GroupName to read objects in compartment Acme
where target.bucket.name = 'test'

and target.object.name = 'prod*'

and request.permission = 'OBJECT_INSPECT'

or request.permission = 'OBJECT_READ'

```
- Allows only **viewing and reading** of objects.

#### Example 3: One-time write access or read/create access in a folder

**Objective:** To allow users to **add new data** or **read existing data**, but **not modify** or **see the complete list** of objects in the folder.

```
Allow group GroupName to manage objects in compartment Acme
where target.bucket.name = 'test'
and target.object.name = 'dev*'
and request.permission = 'OBJECT_CREATE'
or request.permission = 'OBJECT_READ'

```
- Ideal for scenarios where the user can add or read data, but not modify or list all objects.

#### Example 4: Permission targeted to a specific user for PDF files

**Objective:** Grant a **specific user** full access to all **PDF** files within the bucket `test-bucket`.

``` Allow user <user_OCID> to manage objects in compartment Acme
where target.bucket.name = 'test-bucket'

and target.object.name = '*.pdf'

```
- Uses the pattern `*.pdf` combined with the **unique user OCID**.

- Ensures that **only the specified user** can list, read, write, delete, or copy PDF files.

### 5. Use Cases Taught

| Use Case | Description |

|-------------|-----------|

| **Folder-Specific Access** | Restrict access to objects within a specific folder (e.g., `prod*`, `dev*`). |
| **Overwrite Restriction** | Allow only creation and reading, without modification or deletion. |
| **File Type-Specific Permissions** | Grant access to files with a specific extension (e.g., `*.pdf`). |

| **User-Specific Access** | Combine `target.object.name` with the user's OCID

<img width="1625" height="809" alt="Screenshot from 2026-09-24 12-31-05" src="https://github.com/user-attachments/assets/d84b1319-6eb0-431a-92c0-3eb4139c14d6" />

<img width="1625" height="809" alt="Screenshot from 2026-09-24 12-31-59" src="https://github.com/user-attachments/assets/ce2117ea-33e0-4e55-8a77-17d5c9cf7da2" />

<img width="1625" height="809" alt="Screenshot from 2026-09-24 12-32-20" src="https://github.com/user-attachments/assets/fc10f39a-7c3a-429d-a276-3b399e61e9cb" />

<img width="1625" height="809" alt="Screenshot from 2026-09-24 12-32-52" src="https://github.com/user-attachments/assets/8accffd7-00b6-4263-bb76-c1b5ea4ec8e2" />

<img width="1626" height="757" alt="Screenshot from 2026-09-24 12-33-18" src="https://github.com/user-attachments/assets/f2fbf0b2-bd95-4951-95b5-c48f33104fb1" />

<img width="1626" height="757" alt="Screenshot from 2026-09-24 12-33-43" src="https://github.com/user-attachments/assets/11d17a02-4270-4f3c-bc1d-f8fbfbcc5642" />

<img width="1626" height="757" alt="Screenshot from 2026-09-24 12-34-03" src="https://github.com/user-attachments/assets/907239e3-4bfc-4b5a-8330-a7af488c24fb" />
