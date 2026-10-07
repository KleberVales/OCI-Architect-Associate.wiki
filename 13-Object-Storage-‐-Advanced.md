# 1. Module Overview
# 2. Object Storage Replication
# 3. Object Versioning
# 4. Retention Rules
# 5. Object Copy
# 6. Object Storage Logging
# 7. Securing Object Storage
# 8. Pre-Authenticated Requests

---

.\
.\
.\
.\
.

---

# 1. Module Overview
# 2. Object Storage Replication


## Lesson Overview
This lesson explains **Object Storage replication** in Oracle Cloud Infrastructure (OCI). Using a replication policy, you can replicate objects from one bucket to another bucket in the same region or a different region. This lesson covers how replication works, its benefits, how to create a policy, and important limitations.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what Object Storage replication is.
- Describe how objects are replicated after a policy is created.
- Identify the benefits of Object Storage replication.
- List the steps to create a replication policy.
- Explain key limitations and considerations.
- Describe how to stop replication.

---

## What Is Object Storage Replication?
Using a **replication policy**, you can replicate objects in one bucket to another bucket in the same or a different region.

Example scenario:

- OCI Mumbai region on the left.
- OCI Hyderabad region on the right.
- Two buckets exist in Mumbai.
- Using a replication policy, objects in these buckets can be replicated to:
  - Another bucket in the same region, or
  - A target bucket in a different region.

---

## How Replication Works
After the replication policy is created:

- The **destination bucket becomes read-only**.
- The destination bucket is updated **only by replication** from the source bucket.
- Objects uploaded to the source bucket **after** policy creation are **asynchronously replicated** to the destination bucket.

Important behavior:

| Action | Result |
|---|---|
| Object uploaded to source **before** policy creation | Not replicated. |
| Object uploaded to source **after** policy creation | Asynchronously replicated to destination. |
| Object deleted from source **after** policy creation | Automatically deleted from destination. |
| Object in destination with same name as source object | Overwritten by replication. |

---

## Benefits of Object Storage Replication
Object Storage replication provides several benefits:

1. **Disaster recovery** – Helps support disaster recovery efforts.
2. **Data residency and compliance** – Addresses data residency and compliance requirements.
3. **Protection from regional outages** – Data is copied to another region.
4. **Reduced latency** – Maintaining multiple copies in regional locations closer to users can help reduce latency.

---

## Creating a Replication Policy
To create a replication policy, you need to provide:

- A **name**.
- A **destination region**.
- A **destination bucket**.

Important note:

- The replication policy **does not automatically create** the destination bucket.
- You must create the destination bucket before creating the replication policy on the source bucket.

---

## Limitations and Considerations
Keep the following limitations and considerations in mind:

- Replication policy creation does **not** automatically create a destination bucket.
- A source or destination bucket can be in **Standard** or **Archive Storage**.
- Maximum of **one replication policy per source bucket**.
- Maximum of **one source for each replication destination bucket**.
- Maximum of **one destination for each replication source bucket**.
- A destination bucket **cannot** also be the replication source.
  - This means **chain replication is not supported**.
- After the policy is created, the destination bucket becomes **read-only**.
  - You cannot upload objects directly to the destination bucket.
  - You must upload objects to the source bucket, which then get replicated.
- You **cannot delete** a replication destination bucket unless you:
  - Stop replication, and
  - Make the bucket writable again.

### Stopping Replication
There are two ways to stop replication:

1. Delete the replication policy from the source.
2. Make the destination bucket writable by stopping replication in the destination.

---

## Knowledge Check

1. What is Object Storage replication?  
   **Answer:** Replicating objects from one bucket to another bucket in the same or a different region using a replication policy.

2. When are objects replicated to the destination bucket?  
   **Answer:** Objects uploaded to the source bucket after policy creation are asynchronously replicated.

3. Are objects uploaded before policy creation replicated?  
   **Answer:** No.

4. What happens to objects deleted from the source bucket after policy creation?  
   **Answer:** They are automatically deleted from the destination bucket.

5. What happens to the destination bucket after the policy is created?  
   **Answer:** It becomes read-only and is updated only by replication from the source bucket.

6. What are the benefits of Object Storage replication?  
   **Answer:** Disaster recovery, data residency and compliance, protection from regional outages, and reduced latency.

7. What information is needed to create a replication policy?  
   **Answer:** A name, a destination region, and a destination bucket.

8. Does creating a replication policy automatically create the destination bucket?  
   **Answer:** No.

9. What happens if an object in the destination bucket has the same name as an object in the source bucket?  
   **Answer:** Replication overwrites the destination object.

10. What storage tiers can source or destination buckets use?  
    **Answer:** Standard or Archive Storage.

11. How many replication policies can a source bucket have?  
    **Answer:** Maximum of one.

12. Is chain replication supported?  
    **Answer:** No. A destination bucket cannot also be the replication source.

13. Can you upload objects directly to the destination bucket after policy creation?  
    **Answer:** No. The destination bucket is read-only.

14. What must you do before deleting a replication destination bucket?  
    **Answer:** Stop replication and make the bucket writable again.

15. What are the two ways to stop replication?  
    **Answer:** Delete the replication policy from the source, or make the destination bucket writable by stopping replication in the destination.

---

## Summary
Object Storage replication uses a replication policy to copy objects from a source bucket to a destination bucket in the same or a different region. After policy creation, the destination bucket becomes read-only and receives only asynchronously replicated objects uploaded after policy creation. Objects uploaded before policy creation are not replicated, and deletions from the source are reflected in the destination. Replication supports disaster recovery, compliance, regional outage protection, and latency reduction. Remember the key limitations: create the destination bucket first, only one policy per source bucket, no chain replication, and the destination cannot be deleted until replication is stopped and the bucket is made writable.

# 3. Object Versioning

## Lesson Overview
This lesson introduces **Object Versioning** in Oracle Cloud Infrastructure (OCI). Versioning directs Object Storage to automatically create an object version each time a new object is uploaded, an existing object is overwritten, or an object is deleted. It provides data protection against accidental or malicious object update, overwrite, or deletion. Versioning is enabled at the bucket level.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what Object Versioning is.
- Describe how versioning is enabled and managed.
- Differentiate the three versioning statuses: Disabled, Enabled, and Suspended.
- Explain how versioning interacts with other Object Storage features.
- Identify key limitations and considerations.

---

## What Is Object Versioning?
Object Versioning directs Object Storage to automatically create an object version when:

- A new object is uploaded.
- An existing object is overwritten.
- An object is deleted.

Key characteristics:

- Enabled at the **bucket level**.
- Can be enabled at bucket creation time or later.
- **Cannot be disabled** once enabled, but can be **suspended**.
- Provides data protection against accidental or malicious update, overwrite, or deletion.
- There is always **one latest version** and **zero or more previous versions**.
- You are charged for **all** latest and previous object versions.
- Previous object versions are retained until you **explicitly delete** them.

---

## Versioning Statuses
There are three versioning statuses: **Disabled**, **Enabled**, and **Suspended**.

| Status | Upload Behavior (same name) | Delete Behavior | Retention of Previous Versions |
|---|---|---|---|
| Disabled | Overwrites existing object. Overwritten object is not retained or recoverable. | Deletion is permanent. Objects cannot be recovered. | None. |
| Enabled | Existing object becomes a previous version. Newly uploaded object becomes the latest version. | Object Storage retains a version of the deleted object. | Previous versions retained until explicitly deleted. Each uploaded object gets a unique version identifier. |
| Suspended | Upload and delete behavior is the same as a bucket with versioning disabled. | Same as Disabled. | Object versions created before suspension are retained unless explicitly deleted. You can re-enable versioning at any time. |

---

## Interaction with Other Object Storage Features

| Feature | Interaction with Versioning |
|---|---|
| Bucket Re-encryption | Existing versions are re-encrypted. |
| Lifecycle Policies | Can archive the latest version or previous versions of an object. When lifecycle policies delete the latest version, that object becomes a previous version, and a delete marker is created. When lifecycle policies delete a previous version, that deletion is permanent. |
| Copy Object | Only the selected version will be copied. |
| Replication | Replication cannot replicate previous object versions. You cannot enable versioning on a replication destination bucket because it is read-only. |
| Retention Rules | You cannot enable versioning on a bucket with active retention rules. |

---

## Key Limitations and Considerations
- Versioning cannot be disabled; it can only be suspended.
- You are charged for all versions (latest and previous).
- Previous versions are retained until explicitly deleted.
- Replication does not support previous object versions.
- Versioning cannot be enabled on a replication destination bucket.
- Versioning cannot be enabled on a bucket with active retention rules.

---

## Knowledge Check

1. What is Object Versioning?  
   **Answer:** A bucket-level feature that automatically creates an object version when a new object is uploaded, an existing object is overwritten, or an object is deleted.

2. Can you disable Object Versioning once enabled?  
   **Answer:** No. You can only suspend it.

3. What are the three versioning statuses?  
   **Answer:** Disabled, Enabled, and Suspended.

4. In the Disabled state, what happens when you upload an object with the same name as an existing object?  
   **Answer:** The existing object is overwritten, and the overwritten object is not retained or recoverable.

5. In the Enabled state, what happens when you delete an object?  
   **Answer:** Object Storage retains a version of the deleted object.

6. In the Suspended state, what happens to object versions created before suspension?  
   **Answer:** They are retained unless you explicitly delete them.

7. Are you charged for previous object versions?  
   **Answer:** Yes, you are charged for all latest and previous object versions.

8. How does bucket re-encryption affect existing versions?  
   **Answer:** Existing versions are re-encrypted.

9. What happens when a lifecycle policy deletes the latest version of an object?  
   **Answer:** The object becomes a previous version, and a delete marker is created.

10. Can replication replicate previous object versions?  
    **Answer:** No.

11. Can you enable versioning on a replication destination bucket?  
    **Answer:** No, because the destination bucket is read-only.

12. Can you enable versioning on a bucket with active retention rules?  
    **Answer:** No.

13. When using Copy Object, which version is copied?  
    **Answer:** Only the selected version.

---

## Summary
Object Versioning is a bucket-level feature that automatically creates versions when objects are uploaded, overwritten, or deleted. It protects against accidental or malicious changes. You can enable it at bucket creation or later, but you cannot disable it—only suspend it. There are three statuses: Disabled, Enabled, and Suspended. Enabled versioning retains previous versions and assigns unique version identifiers. Suspended versioning behaves like Disabled for new operations but retains existing versions. Versioning interacts with re-encryption, lifecycle policies, copy, replication, and retention rules in specific ways. Remember that you are charged for all versions, replication does not replicate previous versions, and you cannot enable versioning on a replication destination bucket or a bucket with active retention rules.

# 4. Retention Rules


## Lesson Overview
This lesson introduces **Retention Rules** in Oracle Cloud Infrastructure (OCI) Object Storage. Retention rules protect your data from accidental or malicious update, overwrite, or deletion. They provide immutable WORM-compliant (Write Once, Read Many) storage options for data in Object Storage and Archive Storage. Retention rules can also be locked to prevent rule modification and data deletion or modification, even by administrators.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what retention rules are and why they are used.
- Differentiate between time-bound and indefinite retention rules.
- Describe the purpose and implications of the Retention Rule Lock.
- Explain how retention duration is applied to individual objects.
- Identify common use cases for retention rules.
- Describe how retention rules integrate with other Object Storage features.

---

## What Are Retention Rules?
Retention rules protect your data from accidental or malicious update, overwrite, or deletion. They also provide immutable WORM-compliant storage options for data stored in Object Storage and Archive Storage.

Key characteristics:

- Configured at the **bucket level**.
- Can be **locked** to prevent rule modification and data deletion or modification, even by administrators.

---

## Types of Retention Rules
There are two types of retention rules:

| Type | Description |
|---|---|
| Time-Bound | You specify a duration during rule creation. Object modification and deletion are prevented for the duration you specify. |
| Indefinite | Object modification and deletion are prevented until you delete the rule. |

### Time-Bound Rules
When you select **Time-Bound**, you must specify:

- **Retention Time Amount**
- **Retention Time Unit**

You can optionally enable **Retention Rule Lock**.

### Indefinite Rules
When you select **Indefinite**, you do **not** specify a Retention Time Amount. The rule remains in effect until you delete it.

---

## Retention Rule Lock
When you select **Time-Bound**, there is an option to enable **Retention Rule Lock**.

Important points:

- Enabling the lock is an **irreversible operation**.
- Not even a tenancy administrator can delete a locked rule.
- There is a **mandatory 14-day delay** before a rule is locked.
- During this delay, you can test, modify, or delete the rule or the rule lock before it is permanently locked.
- When a retention rule is locked, the rule can only be deleted by **deleting the bucket**.

---

## Retention Duration for Time-Bound Rules
Even though you create retention rules for a bucket, the duration of a rule is applied to **each object in the bucket individually**. The duration is based on the object's **last modified timestamp**.

### Example
Suppose you have a bucket named **OCI** with two objects:

| Object | Last Modified |
|---|---|
| OCI test | 14 months ago |
| OCI demo | 3 months ago |

You create a time-bound retention rule with a duration of **1 year**.

What happens?

- **OCI test**: The rule allows modification or deletion because the duration (1 year) is less than the last modified time (14 months).
- **OCI demo**: The rule prevents modification or deletion for the next **9 months** (1 year − 3 months = 9 months).

---

## Multiple Retention Rules and Precedence
You can create multiple retention rules for a bucket.

- An **indefinite retention rule** is applied **before** any time-bound rule is considered.
- In the example above, the rule prevents modification or deletion of **OCI demo** for the next 9 months and allows modification or deletion of **OCI test** because its last modified time exceeds the duration specified in the retention rule.

---

## Use Cases
Retention rules support several important use cases:

| Use Case | Description | Recommended Rule Type |
|---|---|---|
| Regulatory Compliance | Your industry may require you to retain a certain class of data for a defined length of time. | Time-bound (possibly locked) |
| Data Governance | You may need to protect certain data sets as part of internal business process requirements. The retention period can change, so you may not want to lock the rule. | Time-bound (not locked) |
| Legal Hold | You may need to preserve certain business data in response to potential or ongoing lawsuits. A legal hold does not have a defined retention period and remains in effect until removed. | Indefinite |

---

## Integration with Other Object Storage Features
Retention rules interact with other Object Storage features in specific ways:

| Feature | Interaction |
|---|---|
| Bucket Re-encryption | Retention rules do **not** block bucket re-encryption using either Oracle-managed or your own Vault Master encryption keys. |
| Lifecycle Policies | Lifecycle policies can update the storage tier of objects protected by retention rules. However, lifecycle management **cannot remove** objects protected by active retention rules. |
| Replication | You can create retention rules on a replication **source** bucket. |
| Versioning | You **cannot** add retention rules to a bucket that has versioning enabled. |

---

## Knowledge Check

1. What do retention rules protect against?  
   **Answer:** Accidental or malicious update, overwrite, or deletion.

2. At what level are retention rules configured?  
   **Answer:** Bucket level.

3. What are the two types of retention rules?  
   **Answer:** Time-bound and indefinite.

4. What must you specify when creating a time-bound retention rule?  
   **Answer:** Retention Time Amount and Retention Time Unit.

5. What is the purpose of the Retention Rule Lock?  
   **Answer:** To prevent rule modification and data deletion or modification, even by administrators.

6. Is enabling the Retention Rule Lock reversible?  
   **Answer:** No, it is an irreversible operation.

7. How long is the mandatory delay before a rule is locked?  
   **Answer:** 14 days.

8. How is the retention duration applied to objects in a bucket?  
   **Answer:** Individually, based on each object's last modified timestamp.

9. In the example, which object could be modified or deleted and why?  
   **Answer:** OCI test, because its last modified time (14 months) exceeded the retention duration (1 year).

10. Which rule type is applied before any time-bound rule?  
    **Answer:** Indefinite retention rule.

11. What is a common use case for an indefinite retention rule?  
    **Answer:** Legal hold.

12. Do retention rules block bucket re-encryption?  
    **Answer:** No.

13. Can lifecycle management remove objects protected by active retention rules?  
    **Answer:** No.

14. Can you add retention rules to a bucket with versioning enabled?  
    **Answer:** No.

15. Can you create retention rules on a replication source bucket?  
    **Answer:** Yes.

---

## Summary
Retention rules protect data in OCI Object Storage from accidental or malicious modification or deletion. They are configured at the bucket level and come in two types: time-bound and indefinite. Time-bound rules apply a specified duration to each object based on its last modified timestamp. You can optionally lock a time-bound rule, but this is irreversible and includes a mandatory 14-day delay. Indefinite rules remain until deleted and take precedence over time-bound rules. Retention rules support regulatory compliance, data governance, and legal hold use cases. They do not block bucket re-encryption, but they prevent lifecycle management from removing protected objects. You cannot add retention rules to a bucket with versioning enabled, but you can create them on a replication source bucket.

# 5. Object Copy


## Lesson Overview
This lesson introduces **Object Copy** in Oracle Cloud Infrastructure (OCI) Object Storage. Using object copy, you can copy objects to other buckets in the same region or to buckets in other regions. The Object Storage service handles copy requests asynchronously. This lesson covers how object copy works, the four overwrite rules, required parameters, and important limitations.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what Object Copy is and how it works.
- Describe the asynchronous nature of copy requests.
- Identify the four overwrite rules and when to use each.
- List the parameters required to perform a copy operation.
- State key limitations of Object Copy.

---

## What Is Object Copy?
Using object copy, you can copy objects to:

- Other buckets in the **same region**.
- Buckets in **other regions**.

Important characteristics:

- The Object Storage service handles copy requests **asynchronously**.
- Objects **cannot** be copied directly from **Archive Storage**.
- The copy operation does **not** automatically create the destination bucket.
- When an object is copied, the destination object receives a **new ETag value**.

---

## Overwrite Rules
There are four different overwrite rules you can choose from when performing a copy operation.

| Rule | Description | When to Use |
|---|---|---|
| Override destination object | The default option. Can be used for any copy operation. Does not limit the copy operation by ETag value. | When you do not want to limit the copy operation by ETag value. |
| Do not overwrite any destination object | Prevents overwriting of an existing copy of an object in the destination location, regardless of the destination object's ETag value. | To prevent overwriting an existing object in the destination location. |
| Override destination object only if it matches the specified ETag | The copy operation only succeeds if the ETag you supply matches the ETag of the **destination** object. | To prevent accidental overwriting of an object in the destination location that does not have the specified ETag. |
| Copy object only if the source matches the specified ETag | The copy operation is successful only if the ETag you supply matches the ETag of the **source** object. | To ensure that only the specified version of the object is allowed to be copied. |

---

## Parameters Required for Object Copy
To perform a copy operation, you need to provide:

- **Destination namespace**
- **Destination region**
- **Destination bucket**
- **Destination object name** (optional)
- **Destination storage tier** (optional)

You also select one of the four overwrite rules based on your requirements.

---

## Key Limitations and Considerations
Keep the following in mind when using Object Copy:

- Objects cannot be copied directly from **Archive Storage**.
- The copy operation does **not** automatically create the destination bucket.
- The destination object receives a **new ETag value**.
- Copy requests are handled **asynchronously**.
- You can copy objects to buckets in the same region or different regions.

---

## Knowledge Check

1. What does Object Copy allow you to do?  
   **Answer:** Copy objects to other buckets in the same region or to buckets in other regions.

2. How does Object Storage handle copy requests?  
   **Answer:** Asynchronously.

3. Can objects be copied directly from Archive Storage?  
   **Answer:** No.

4. Does the copy operation automatically create the destination bucket?  
   **Answer:** No.

5. What happens to the ETag value of the destination object after a copy?  
   **Answer:** It receives a new ETag value.

6. What is the default overwrite rule?  
   **Answer:** Override destination object.

7. When would you use the "Do not overwrite any destination object" rule?  
   **Answer:** To prevent overwriting an existing copy of an object in the destination location, regardless of the destination object's ETag value.

8. What does the "Override destination object only if it matches the specified ETag" rule do?  
   **Answer:** The copy operation only succeeds if the ETag you supply matches the ETag of the destination object.

9. When would you use the "Override destination object only if it matches the specified ETag" rule?  
   **Answer:** To prevent accidental overwriting of an object in the destination location that does not have the specified ETag.

10. What does the "Copy object only if the source matches the specified ETag" rule do?  
    **Answer:** The copy operation succeeds only if the ETag you supply matches the ETag of the source object.

11. What is the benefit of the "Copy object only if the source matches the specified ETag" rule?  
    **Answer:** It ensures that only the specified version of the object is allowed to be copied.

12. What parameters are required to perform a copy operation?  
    **Answer:** Destination namespace, destination region, destination bucket, and optionally destination object name and destination storage tier.

13. Can you copy objects to a bucket in a different region?  
    **Answer:** Yes.

14. Can you copy objects to a bucket in the same region?  
    **Answer:** Yes.

15. What happens if you do not specify a destination object name?  
    **Answer:** The object is copied with its original name (implied, though not explicitly stated, this is typical behavior).

---

## Summary
Object Copy allows you to copy objects to other buckets in the same or different regions. Copy requests are handled asynchronously, and objects cannot be copied directly from Archive Storage. The destination bucket must already exist, and the copied object receives a new ETag. You can choose from four overwrite rules: override destination (default), do not overwrite, override only if destination ETag matches, and copy only if source ETag matches. Required parameters include destination namespace, region, and bucket, with optional object name and storage tier. This feature provides flexibility and control over how objects are copied across your Object Storage environment.

# 6. Object Storage Logging


## Lesson Overview
This lesson introduces **Object Storage Logging** in Oracle Cloud Infrastructure (OCI). You can configure Object Storage to send read access and write access events to the OCI Logging service. This lesson covers what service logs are, how logging works at the bucket level, the two log categories, and how to enable logging.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what Object Storage Logging is.
- Describe the format and integration of service logs.
- Differentiate between read access and write access log categories.
- Identify the request action values for each log category.
- Explain how to enable logging at the bucket level.

---

## What Is Object Storage Logging?
You can configure Object Storage to send **read access** and **write access** events to the **OCI Logging service**.

Key points:

- **Service logs** are logs emitted by OCI services, such as Object Storage.
- Service logs are based on the open source **Fluentd** format.
- The Logging service integrates with **OCI Logging Analytics Service**, which can help you enrich and visualize log data.

---

## Logging at the Bucket Level
Logging is enabled at the **bucket level**.

There are two log categories:

| Log Category | Description | Request Action Values |
|---|---|---|
| Read Access Events | Logs read access events. | GET, LIST, HEAD |
| Write Access Events | Logs write access events. | PUT, POST, DELETE |

---

## How to Enable Logging
You can enable service logs in two ways:

### Option 1: From the Bucket
1. Go to the bucket.
2. Under **Resources**, select **Logs**.
3. Enable both **read** and **write** access events.

### Option 2: From Observability and Management
1. Go to the **Observability and Management** section.
2. Enable the service log.

When you enable these logs, you must specify:

- A **log group**
- A **log name**

---

## Key Reminders
- Logging is enabled at the **bucket level**.
- There are **two log categories**: one for read access events and one for write access events.
- Read access events include request actions: **GET, LIST, HEAD**.
- Write access events include request actions: **PUT, POST, DELETE**.
- Service logs are based on the **Fluentd** format.
- The Logging service integrates with **OCI Logging Analytics Service** for enrichment and visualization.

---

## Knowledge Check

1. What can you configure Object Storage to send to the OCI Logging service?  
   **Answer:** Read access and write access events.

2. What are service logs?  
   **Answer:** Logs emitted by OCI services, such as Object Storage.

3. What format are service logs based on?  
   **Answer:** Open source Fluentd format.

4. Which OCI service can help you enrich and visualize log data?  
   **Answer:** OCI Logging Analytics Service.

5. At what level is logging enabled?  
   **Answer:** Bucket level.

6. What request action values are included in read access logs?  
   **Answer:** GET, LIST, HEAD.

7. What request action values are included in write access logs?  
   **Answer:** PUT, POST, DELETE.

8. How many log categories are there for Object Storage?  
   **Answer:** Two.

9. What are the two log categories?  
   **Answer:** Read access events and write access events.

10. Where can you enable logs from the bucket?  
    **Answer:** Under Resources, select Logs.

11. Where else can you enable service logs?  
    **Answer:** From the Observability and Management section.

12. What must you specify when enabling logs?  
    **Answer:** A log group and a log name.

---

## Summary
Object Storage Logging allows you to send read and write access events to the OCI Logging service. Logging is enabled at the bucket level, and there are two log categories: read access events (GET, LIST, HEAD) and write access events (PUT, POST, DELETE). Service logs are based on the Fluentd format and integrate with OCI Logging Analytics Service for enrichment and visualization. You can enable logging from the bucket's Resources section or from the Observability and Management section, specifying a log group and log name.

# 7. Securing Object Storage


## Lesson Overview
This lesson covers how to secure Object Storage in Oracle Cloud Infrastructure (OCI). It is divided into two parts: initial security tasks and routine security tasks. You will learn about IAM policies, network sources, encryption keys, security zones, key rotation, security audits, object versioning, data integrity verification, and retention rules.

## Learning Objectives
By the end of this lesson, you should be able to:

- Identify initial security tasks for Object Storage.
- Explain how to restrict access using IAM policies and network sources.
- Describe the importance of custom encryption keys and key rotation.
- Explain how security zones help with compliance.
- Describe routine security tasks including audits, versioning, and integrity verification.
- Explain the role of retention rules in securing Object Storage.

---

## Part 1: Initial Security Tasks

### 1. Use IAM Policies
Use **IAM policies** to grant access to users and resources. This ensures that only authorized users can access your Object Storage resources.

### 2. Restrict Access by IP Address
Use a **network source** to restrict access to requests that originate from an allowed IP address. This adds an additional layer of security by limiting where requests can come from.

### 3. Prevent Deletion of Buckets and Objects
Ensure that you are preventing the deletion of buckets and objects. This can be done by limiting permissions and using retention rules.

### 4. Create and Manage Custom Encryption Keys
Although default encryption keys can be generated automatically when you create certain OCI resources, Oracle recommends that you **create and manage your own custom encryption keys** in the **Vault service**.

### 5. Secure Network Access
Ensure that you have secured network access to resources.

- Data in transit between customers, clients, and Object Storage public endpoints is encrypted with **TLS 1.2** by default.

### 6. Create a Security Zone
Use **security zones** to ensure that your resources in Object Storage comply with security best practices. Security zones help enforce policies that prevent actions that could compromise security.

---

## Part 2: Routine Security Tasks

### 1. Rotate Encryption Keys
Each master encryption key is automatically assigned a **key version**. When you rotate a key, the Vault service generates a **new key version**.

Benefits of periodic key rotation:

- Limits the amount of data encrypted or signed by one key version.
- If a key is ever compromised, you can rotate the key to reduce the risk to your data.

### 2. Perform Security Audits
Consider performing a **security audit**. The **Audit service** is provided automatically and records all API calls to OCI resources. This helps you monitor and review activity for security purposes.

### 3. Use Object Versioning
Consider strategies like **object versioning** to minimize data loss due to:

- Inadvertent deletes by an authorized user.
- Malicious deletes.

### 4. Limit Delete Permissions
Ensure that you give **BUCKET_DELETE** and **OBJECT_DELETE** permissions to a **minimum set** of IAM users or groups. This reduces the risk of accidental or malicious deletion.

### 5. Verify Data Integrity
Ensure the integrity of the data when it is moved or copied to a different location.

- An **MD5 Checksum** is provided for all objects uploaded to Object Storage.
- Oracle recommends that you verify the offline MD5 Checksum of an object matches the Checksum value returned by the console or the API after the upload operation.

### 6. Configure Retention Rules
Configure **retention rules** to protect your data from accidental or malicious update, overwrite, or deletion. Retention rules were discussed in a previous lesson.

---

## Summary of Security Tasks

| Task | Description |
|---|---|
| IAM Policies | Grant access to users and resources. |
| Network Source | Restrict access to allowed IP addresses. |
| Prevent Deletion | Prevent deletion of buckets and objects. |
| Custom Encryption Keys | Create and manage your own keys in the Vault service. |
| Secure Network Access | Data in transit encrypted with TLS 1.2 by default. |
| Security Zone | Ensure resources comply with security best practices. |
| Key Rotation | Periodically rotate keys to limit data exposure. |
| Security Audit | Audit service records all API calls. |
| Object Versioning | Minimize data loss from inadvertent or malicious deletes. |
| Limit Delete Permissions | Give BUCKET_DELETE and OBJECT_DELETE to minimum users/groups. |
| Verify Data Integrity | Verify MD5 Checksum after upload. |
| Retention Rules | Protect data from modification or deletion. |

---

## Knowledge Check

1. What can you use to grant access to users and resources?  
   **Answer:** IAM policies.

2. What can you use to restrict access to requests from an allowed IP address?  
   **Answer:** Network source.

3. What does Oracle recommend for encryption keys?  
   **Answer:** Create and manage your own custom encryption keys in the Vault service.

4. What encryption protocol is used by default for data in transit?  
   **Answer:** TLS 1.2.

5. What can you create to ensure resources comply with security best practices?  
   **Answer:** A security zone.

6. What happens when you rotate a master encryption key?  
   **Answer:** The Vault service generates a new key version.

7. Why should you periodically rotate keys?  
   **Answer:** To limit the amount of data encrypted or signed by one key version and reduce risk if a key is compromised.

8. What service automatically records all API calls to OCI resources?  
   **Answer:** The Audit service.

9. What strategy can minimize data loss from inadvertent or malicious deletes?  
   **Answer:** Object versioning.

10. Which permissions should be given to a minimum set of IAM users or groups?  
    **Answer:** BUCKET_DELETE and OBJECT_DELETE.

11. What is provided for all objects uploaded to Object Storage to verify integrity?  
    **Answer:** An MD5 Checksum.

12. What should you verify after an upload operation?  
    **Answer:** That the offline MD5 Checksum matches the Checksum value returned by the console or API.

13. What should you configure to protect data from accidental or malicious modification or deletion?  
    **Answer:** Retention rules.

---

## Summary
Securing Object Storage involves both initial and routine tasks. Initial tasks include using IAM policies, network sources, custom encryption keys, securing network access, and creating security zones. Routine tasks include rotating encryption keys, performing security audits, using object versioning, limiting delete permissions, verifying data integrity with MD5 checksums, and configuring retention rules. By following these practices, you can protect your Object Storage resources from unauthorized access, accidental deletion, and malicious activity.

# 8. Pre-Authenticated Requests

# Lesson: Pre-Authenticated Requests

## Lesson Overview
This lesson introduces **Pre-Authenticated Requests (PARs)** in Oracle Cloud Infrastructure (OCI) Object Storage. A pre-authenticated request allows users to access a bucket or an object without having their own credentials. This lesson covers what PARs are, how they work, their key characteristics, access types, and important limitations.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what a Pre-Authenticated Request is and why it is useful.
- Describe how a PAR URL works.
- Identify the key characteristics of PARs.
- Differentiate the access types available for PARs.
- Explain important limitations and considerations.

---

## What Is a Pre-Authenticated Request?
It is not a best practice to make a bucket public. Using a **Pre-Authenticated Request**, you can let users access a bucket or an object **without having their own credentials**.

### Example Use Case
You can create a request that lets a business partner access quarterly financial reports in a bucket without owning API keys.

### How It Works
When you create a pre-authenticated request:

- A **unique URL** is generated.
- Anyone you provide the URL to can access the Object Storage resources identified in the pre-authenticated request using standard SDK tools.

---

## Key Characteristics of Pre-Authenticated Requests

| Characteristic | Description |
|---|---|
| Expiration Date | Required, but has no limits. You can set it as far out in the future as you want. |
| Editing | You cannot edit a pre-authenticated request. |
| Changing Access | If you want to change user access options or enable object listing, you must create a new pre-authenticated request. |
| Creator Dependency | If the creator of a pre-authenticated request is deleted or loses the required permissions after creating the request, the request will not work. |
| Permission Dependency | Users continue to have access to the bucket or object as long as the creator of the request has permissions to access those resources. |

---

## Access Types
You can create a pre-authenticated request that grants:

| Access Type | Description |
|---|---|
| Read | Allows read access to the specified resources. |
| Write | Allows write access to the specified resources. |
| Read and Write | Allows both read and write access to the specified resources. |

---

## Resource Scope
When creating a PAR, you can select:

- A **bucket**, which means all the objects in the bucket.
- A **specific object** in the bucket.
- **All objects in the bucket that have a specified prefix**.

---

## Important Limitations
Keep the following limitations in mind:

- Pre-authenticated requests **cannot** be used to **delete buckets or objects**.
- You **cannot edit** a pre-authenticated request after creation.
- If the creator loses permissions or is deleted, the request **stops working**.
- To change access options or enable object listing, you must **create a new** pre-authenticated request.

---

## Knowledge Check

1. What is a Pre-Authenticated Request?  
   **Answer:** A feature that allows users to access a bucket or object without having their own credentials.

2. Why would you use a Pre-Authenticated Request?  
   **Answer:** To let users access Object Storage resources without owning API keys or credentials, without making the bucket public.

3. What is generated when you create a pre-authenticated request?  
   **Answer:** A unique URL.

4. How can users access the resources identified in a PAR?  
   **Answer:** Using the unique URL with standard SDK tools.

5. Is an expiration date required for a PAR?  
   **Answer:** Yes.

6. Are there limits on how far in the future the expiration date can be set?  
   **Answer:** No limits.

7. Can you edit a pre-authenticated request after creation?  
   **Answer:** No.

8. What must you do if you want to change user access options or enable object listing?  
   **Answer:** Create a new pre-authenticated request.

9. What happens if the creator of a PAR is deleted or loses required permissions?  
   **Answer:** The request will not work.

10. How long do users continue to have access to the bucket or object?  
    **Answer:** As long as the creator of the request has permissions to access those resources.

11. What access types can a PAR grant?  
    **Answer:** Read, write, or read and write.

12. What resource scopes can a PAR target?  
    **Answer:** A bucket (all objects), a specific object, or all objects with a specified prefix.

13. Can pre-authenticated requests be used to delete buckets or objects?  
    **Answer:** No.

---

## Summary
Pre-Authenticated Requests provide a way to grant access to Object Storage resources without requiring users to have their own credentials. When you create a PAR, a unique URL is generated that anyone with the URL can use to access the specified resources. Key points to remember:

- Expiration date is required but has no limits.
- PARs cannot be edited; you must create a new one to change access options.
- If the creator loses permissions or is deleted, the request stops working.
- You can grant read, write, or read and write access.
- You can target a bucket, a specific object, or objects with a specified prefix.
- PARs cannot be used to delete buckets or objects.

This feature is useful for sharing resources with business partners or external users without compromising security by making buckets public.
