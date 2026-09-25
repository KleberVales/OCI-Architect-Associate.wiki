# 1. Module Overview

# 2. Default Domain

# 3. Creating Identity Domains

## 3.1 Why do we need multiple identity domains?
## 3.2 Creating identity domains

# 4. Managing Groups

## 4.1 Groups
## 4.2 Default groups in identity domains

# 5. Managing User

## 5.1 Stages of the IAM User Life Cycle
## 5.2 Who can create User?
## 5.3 Onboarding Users
## 5.4 Bringing Users from External Sources

# 6. Understanding Administrator Role

## 6.1 Types of Administrator Roles

# 7. Policies

## 7.1 Policies
## 7.2 Subjects Clause
## 7.3 Actions Clause
## 7.4 Placement

# 8. Compartments
# 9. Compartment Quotas

---

.\
.\
.\
.

---

# 1. Module Overview

<img width="1081" height="432" alt="Captura de tela 2026-09-24 095459" src="https://github.com/user-attachments/assets/d86fe644-80d6-41dd-8324-b7f637480155" />

# 2. Default Domain

The Default Domain is the first identity domain automatically created when you create a tenancy in Oracle Cloud Infrastructure (OCI). It acts as a container to store and manage users, groups, and their roles, and allows for federation, user provisioning, and secure application integration via SSO or protocols such as SAML and OAuth.

Key features:

- It is created in the tenancy's root compartment.
- It can be used for users, groups, and applications in the root compartment.
- It cannot be disabled or deleted.
- It cannot be hidden from the Sign In page.
- It is automatically replicated to all regions where the tenancy is enrolled.

<img width="978" height="531" alt="Captura de tela 2026-09-24 095623" src="https://github.com/user-attachments/assets/19c6b8c7-90a4-48e9-b4e9-8faa826ef797" />

<img width="1037" height="582" alt="Captura de tela 2026-09-24 095657" src="https://github.com/user-attachments/assets/2213515e-fab8-4a4f-9f72-8bb7e5955b91" />

<img width="1097" height="487" alt="Captura de tela 2026-09-24 095734" src="https://github.com/user-attachments/assets/8c142eba-37a9-46bf-88e0-5cc848ddfb4e" />

<img width="1068" height="585" alt="Captura de tela 2026-09-24 095819" src="https://github.com/user-attachments/assets/e5b26c77-f7eb-45f7-8a0f-78c4d62279ea" />


# 3. Creating Identity Domains

Additional Identity Domains in OCI, going beyond the Default Domain.

Although every tenancy already has a Default Domain, it may be necessary to create multiple Identity Domains to achieve:

- Administrative and identity isolation — separating teams, departments, or environments, such as production and development.
- Differentiated security and compliance — each domain can have its own access, security, and compliance policies.
- More organized management — domains function as "folders" to organize users, groups, and applications.
- Granular administration — each domain can have its own administrators, responsible for users, applications, and policies.

When creating a new Identity Domain, OCI automatically creates:

- An administrator group;
- A domain administrator user.

This administrator can manage domain users, groups, and applications, assign administrative roles, configure MFA, password policies, and auto-enrollment profiles.

Key points taught:

- The region selected in the console at the time of creation becomes the home region of the domain.
- Unlike the Default Domain, additional domains are not automatically replicated to all regions of the tenancy.
- If domain users need to access OCI resources in other regions, replication must be enabled manually.

<img width="1615" height="680" alt="Screenshot from 2026-09-24 10-04-06" src="https://github.com/user-attachments/assets/88004bc8-36b5-405c-91af-fe5ba23def88" />

<img width="1530" height="711" alt="Screenshot from 2026-09-24 10-05-04" src="https://github.com/user-attachments/assets/b7867daa-c133-476b-a7c2-11a5c1d4bef4" />


# 4. Managing Groups

In IAM, a group is a collection of users who share common roles, permissions, and access policies. Instead of granting permissions individually to each user, you grant permissions to the group, which simplifies administration and facilitates auditing and security.

- Groups help to:
   - Simplify resource access management;
   - Organize users by role, team, or department;
   - Facilitate auditing and compliance by showing which groups have access to which resources.
- Após criar um identity domain, o domain admin pode criar grupos alinhados à estrutura da organização, como:
   - Engineering, Marketing, Finance, etc.;
   - Adicionar usuários a esses grupos conforme seus papéis;
   - Definir permissões por meio de políticas.
- In each domain, there are two default groups created by IAM:
   - Domain Administrators
       - The domain admin is added to this group;
       - It cannot be deleted;
       - It must contain at least one user;
       - Any user added to it will have full control over the identity domain.
   - All Domain Users
       - Automatically assigned to every new user;
       - Does not appear in the Groups tab;
       - Cannot be deleted;
       - If this group is associated with an application, all users in the domain will be able to access it.

<img width="1550" height="801" alt="Screenshot from 2026-09-24 10-06-15" src="https://github.com/user-attachments/assets/210bece6-f84d-42a0-b207-c16d61aad1f8" />

<img width="1588" height="784" alt="Screenshot from 2026-09-24 10-06-53" src="https://github.com/user-attachments/assets/f9ab96a4-57eb-4d9a-b315-cbc7826f9585" />

# 5. Managing User

User management in OCI IAM involves controlling the entire lifecycle of an identity, from creation to deletion, as well as defining permissions, groups, and administrative roles.

- User Lifecycle
   - Non-existent: profile not yet created.
   - Activated: user created and with active access to resources and applications according to permissions.
   - Deactivated: user cannot log in or use resources; can be reactivated.
   - Deleted: when the user leaves the company; groups, applications, and privileges are revoked.
- Who can manage/create users?
   - Tenancy admin: manages all tenancy resources.
   - Domain admin: manages users, groups, and domain capabilities.
   - Administrator with a delegated role: e.g., user manager admin.
   - User with permission via policy: e.g., allow group <name> to manage users in tenancy.
- User Onboarding Methods
   - OCI Console or API.
   - CSV import for large volumes.
   - Self-registration for consumer users.
   - Integration with external sources via:
      - App Catalog (Oracle HCM, Oracle Unified Directory, Oracle Internet Directory);
      - SCIM APIs;
      - Active Directory Bridge and Provisioning Bridge (on-premises);
      - Just-In-Time provisioning via federation.

<img width="1400" height="852" alt="Screenshot from 2026-09-24 10-08-27" src="https://github.com/user-attachments/assets/9e01fa06-fa22-4cdc-826a-a8f280f4685c" />

<img width="1524" height="862" alt="Screenshot from 2026-09-24 10-09-18" src="https://github.com/user-attachments/assets/84137c72-3803-4ca2-a201-ae2c859460d2" />

<img width="1498" height="825" alt="Screenshot from 2026-09-24 10-09-49" src="https://github.com/user-attachments/assets/28c5389f-f512-43aa-bb02-581638fe3706" />

<img width="1498" height="825" alt="Screenshot from 2026-09-24 10-10-21" src="https://github.com/user-attachments/assets/97c168fe-7bb0-4963-ab1a-757f2b768c5b" />

# 6. Understanding Administrator Role

The use of Administrator Roles in OCI IAM, what permissions each role grants, and how they allow domain admins to delegate responsibilities within an identity domain.

Administrator Roles are predefined roles in OCI IAM that allow you to delegate administrative tasks to other users in an identity domain without having to create complex policies. They are domain-specific and grant granular permissions to manage users, groups, applications, security, auditing, and domain settings.

Key points taught:

- The domain admin is the superuser of the domain and can manage users, groups, applications, system settings, security, auditing, and notifications.
- To share these responsibilities, the domain admin can assign predefined administrative roles to other users.
- These roles already come with broad and specific permissions, without requiring the writing of complex policies.

Administrative roles presented:

- Identity Domain Administrator — superuser of the domain; can delegate roles to others.
- Security Administrator — manages security settings, password policies, login, MFA, and identity providers.
- Application Administrator — creates, updates, and manages applications; grants or revokes access for users and groups.
- User Administrator — manages users, groups, and memberships in the domain.
- User Manager — limited permissions; can manage all users or only specific groups, including activation, deactivation, password reset, etc.
- User Support / Help Desk Administrator — manages user accounts, unlocking, password reset, authentication factors, and code bypass.
- Audit Administrator — generates and runs audit reports and monitors identity domain activities.

<img width="1593" height="792" alt="Screenshot from 2026-09-24 10-15-17" src="https://github.com/user-attachments/assets/c809334d-50f6-451c-9b9b-8105ea3b6386" />

<img width="1593" height="792" alt="Screenshot from 2026-09-24 10-15-45" src="https://github.com/user-attachments/assets/dcc5753f-b357-498e-b3fe-61e4dce149bd" />

<img width="1593" height="792" alt="Screenshot from 2026-09-24 10-16-05" src="https://github.com/user-attachments/assets/6b67e544-3646-48b9-817a-ceb710de6454" />

<img width="1593" height="792" alt="Screenshot from 2026-09-24 10-16-30" src="https://github.com/user-attachments/assets/9cb27b2c-f169-463a-81f5-847df66bc419" />

<img width="1607" height="796" alt="Screenshot from 2026-09-24 10-16-55" src="https://github.com/user-attachments/assets/f224bf6d-1c8f-4fff-aaf0-74df0aa5034c" />

<img width="1607" height="796" alt="Screenshot from 2026-09-24 10-17-19" src="https://github.com/user-attachments/assets/28544c85-636b-4f46-9133-47ed0252a66a" />

<img width="1607" height="796" alt="Screenshot from 2026-09-24 10-17-40" src="https://github.com/user-attachments/assets/8b9e07d8-d191-49a0-aeef-fc918349d8dc" />

<img width="1559" height="806" alt="Screenshot from 2026-09-24 10-18-15" src="https://github.com/user-attachments/assets/9c10f46c-f767-4619-8550-93606cbdffe3" />

# 7. Policies

In OCI, authorization is the mechanism that grants granular permissions for users to access resources and services. This is done through policies, which implement Role-Based Access Control (RBAC). Policies define who can do what, within what scope, and optionally, under what conditions.

- Policy Syntax
   - Subject: who receives the permission (group, dynamic group, OCID, any-user, etc.).
   - Action: what action the subject can perform (verb + resource type).
   - Placement/Location: where the permission applies (tenancy or compartment).
   - Condition: optional, for additional granularity.
- Important Principles
   - By default, everything is denied.
   - There is no "deny" policy; policies always start by allowing something.
   - The principle of least privilege applies: grant only the minimum necessary.
- Subject Clause
   - You can use groups: group <domain>/<group-name>.
   - You can use dynamic groups: dynamic-group <domain>/<dynamic-group-name>.
   - You can use OCIDs.
   - You can use any-user.
   - Multiple groups can be chained in a single policy.
   - If the domain is not prefixed, the default domain is assumed; prefixing is always recommended.
- Action Clause
   - Available verbs, in ascending order of access:
      - inspect: observe/monitor.
      - read: basic read access.
      - use: use/modify existing resources.
      - manage: full control over the resource.
   - Resource Types:
      - all-resources: all OCI resources.
      - Aggregate resource type: family of resources (e.g., virtual network family, database family).
      - Individual resource type: specific resource (e.g., VCN, subnet, DB nodes).
   - Identity does not have an aggregate resource type; individual resources must be used.
- Placement/Location
   - Could it be:
      - in tenancy
      - in compartment <name>
      - in compartment id <OCID>

<img width="1630" height="782" alt="Screenshot from 2026-09-24 10-31-52" src="https://github.com/user-attachments/assets/3cc49745-9c73-4360-8434-20dc9538a1c4" />

<img width="1613" height="707" alt="Screenshot from 2026-09-24 10-32-28" src="https://github.com/user-attachments/assets/020c80fb-862e-49a5-9d1c-e8f075008aca" />

<img width="1613" height="707" alt="Screenshot from 2026-09-24 10-32-58" src="https://github.com/user-attachments/assets/eeed8ce4-9467-4284-8120-84062d362050" />

<img width="1613" height="842" alt="Screenshot from 2026-09-24 10-33-38" src="https://github.com/user-attachments/assets/d94bc4c9-6ade-4bfe-a9be-fe1ca3e0a300" />

<img width="1616" height="826" alt="Screenshot from 2026-09-24 10-34-07" src="https://github.com/user-attachments/assets/cca981ba-b76f-436c-8587-e12010793bcb" />

<img width="1616" height="826" alt="Screenshot from 2026-09-24 10-34-43" src="https://github.com/user-attachments/assets/098d9fc0-3283-4933-9dca-7502031994c2" />

# 8. Compartments

The video teaches the concept of compartments in OCI, which are logical containers used to organize, isolate, and manage cloud resources within a tenancy. They function like folders: they help separate resources by project, environment, team, region, or any other criteria, and are also fundamental for implementing access control through policies.

- A tenancy is also called a root compartment, where all resources can reside.
- From it, you can create subcompartments, such as:
   - Network compartment for VCNs and Load Balancers;
   - Storage compartment for Block Storage and File Storage;
   - Compartments by project, such as production and development.
- Creating dedicated compartments is a good practice for isolating and organizing resources.

Compartment Characteristics:

- Each resource belongs to a single compartment—it cannot be in two at the same time.
- Access is controlled by policies—for example, allowing a group to manage block storage only in Compartment A.
- Resources in different compartments can interact—for example, a VM in one compartment and a VCN in another.
- Resources can be moved between compartments.
- Compartments are global—the same compartment exists in all subscribed regions of the tenancy.
- Compartments can be nested—up to 6 levels deep, allowing for complex hierarchical structures.
- Policies can be attached to compartments, defining who can access, modify, or delete resources.

<img width="1254" height="787" alt="Screenshot from 2026-09-24 10-36-15" src="https://github.com/user-attachments/assets/e5397e81-5b74-4795-9c3d-aae898785cad" />

<img width="1250" height="843" alt="Screenshot from 2026-09-24 10-36-43" src="https://github.com/user-attachments/assets/3677234f-c7ac-4b86-bfe8-0f1522e942b4" />

<img width="1490" height="857" alt="Screenshot from 2026-09-24 10-37-16" src="https://github.com/user-attachments/assets/6ce0b700-f52e-4e41-b5bd-f97e8c14fe37" />

<img width="1493" height="779" alt="Screenshot from 2026-09-24 10-37-49" src="https://github.com/user-attachments/assets/ad0d5086-5c25-4eb4-87d3-ab8bf53cd66c" />

<img width="1209" height="782" alt="Screenshot from 2026-09-24 10-38-25" src="https://github.com/user-attachments/assets/67db1f3a-99f8-4780-b2cd-0c19615a6527" />

<img width="1481" height="592" alt="Screenshot from 2026-09-24 10-38-58" src="https://github.com/user-attachments/assets/37c9bcef-4c3d-4d3a-ba1b-7e5304cb2367" />

<img width="1481" height="592" alt="Screenshot from 2026-09-24 10-39-27" src="https://github.com/user-attachments/assets/91e8c9de-a09d-4957-9305-5c68e7069681" />

<img width="1415" height="750" alt="Screenshot from 2026-09-24 10-40-14" src="https://github.com/user-attachments/assets/f3ceeeae-5e7a-4919-85ed-83737aeb35c0" />

<img width="1300" height="759" alt="Screenshot from 2026-09-24 10-41-03" src="https://github.com/user-attachments/assets/d95a4fdc-5f54-4287-b22a-d8ed4f2b8b8e" />

# 9. Compartment Quotas

Compartment Quotas in OCI are limits used to control resource consumption within compartments. Additionally, it shows how to use quota policies to define, reset, or block resource usage, and how to complement this control with budgets to limit spending.

Key points taught:

- Purpose of quotas: to control the amount of resources each compartment can consume, preventing excessive use of expensive or critical resources.
- Quota policies: policies written to define consumption limits per service, resource family, or compartment.
- Basic syntax of a quota policy:
   - Use the `set` keyword to define a limit.
   - Then define the service family / resource family (e.g., vcn, compute-core, object-storage).
   - Next, the quota name (e.g., vcn-count, reserved-public-ip-count).
   - Then the numerical value of the limit.
   - And finally, the application location: in tenancy or in compartment <name>.

Example taught:

```text
set vcn quota vcn-count to 4 in compartment production
```
This limits the creation of 4 VCNs in the production compartment.

<img width="1586" height="740" alt="Screenshot from 2026-09-24 10-45-59" src="https://github.com/user-attachments/assets/646d46d0-99d1-4f38-8e40-66d0bc5eec68" />

<img width="1552" height="735" alt="Screenshot from 2026-09-24 10-46-55" src="https://github.com/user-attachments/assets/b632576c-61af-4fb0-b378-97a0c7f1bea4" />

<img width="1552" height="735" alt="Screenshot from 2026-09-24 10-47-46" src="https://github.com/user-attachments/assets/896014e7-5bfd-43cf-aa2e-ab1fd3ab8975" />

<img width="1552" height="735" alt="Screenshot from 2026-09-24 10-48-11" src="https://github.com/user-attachments/assets/1ee4593a-5687-4b1a-92cd-b9979fc4a6c5" />

<img width="1455" height="807" alt="Screenshot from 2026-09-24 10-48-48" src="https://github.com/user-attachments/assets/de728c96-6faa-4c0b-973b-0f5261e6e8f5" />

<img width="1509" height="774" alt="Screenshot from 2026-09-24 10-49-42" src="https://github.com/user-attachments/assets/5d2b0122-796c-4c8e-bab5-a318482c360c" />

