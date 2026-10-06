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
# 5. Object Copy
# 6. Object Storage Logging
# 7. Securing Object Storage
# 8. Pre-Authenticated Requests
