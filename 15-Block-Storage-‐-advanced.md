# 1. Module Overview
# 2. Resizing a Volume

## 2.1 Key Rule: Volume Size Can Only Increase
## 2.2 Online Resizing
## 2.3 Offline Resizing Options

# 3. Block Volume Backups
# 4. Block Volume Clones
# 5. Block Volume Backup vs Clone Operation
# 6. Block Volume: Cross-Region Replication
# 7. Volume Groups
# 8. Block Volume: Cross Availability Domain Replication

---

.\
.\
.\
.\
.

---

# 1. Module Overview
# 2. Resizing a Volume


## Lesson Overview
This lesson discusses how to **resize a block volume** in Oracle Cloud Infrastructure (OCI). You will learn about online resizing, offline resizing options, key rules, and important considerations for expanding volume size.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what online resizing is and how it works.
- Describe the rules and limitations of volume resizing.
- Identify the steps required after resizing a volume.
- Describe offline options for increasing volume size.
- Explain the impact of resizing on backups and cross-region replication.

---

## Key Rule: Volume Size Can Only Increase
The most important rule to remember:

- You can **only increase** the size of a volume.
- You **cannot decrease** the size.

**Example:** If a volume is 1,024 GB, you can increase it to up to 32 TB, but you cannot decrease it to 512 GB.

---

## Online Resizing

### What Is Online Resizing?
Online resizing allows you to **expand an existing volume in place** without detaching the volume from an instance.

### Key Characteristics
| Feature | Description |
|---|---|
| Detachment Required | No |
| Size Change | Increase only |
| Recommended | Yes, preferred way to avoid impact on applications or workloads |
| First Backup After Resize | Full backup |

### Cross-Region Replication Consideration
If cross-region replication is enabled for the volume you want to resize:

1. **Disable** cross-region replication before resizing.
2. Resize the volume.
3. **Re-enable** cross-region replication after resizing.

### Post-Resize Steps
After the resize operation:

- You must **extend the partition** for the resize to take effect.
- If the volume is **attached to an instance**, you must also run the applicable **rescan commands** in addition to extending the partition manually.
- If the volume is **not attached** to any instance, you only need to extend the partition.

---

## Offline Resizing Options

There are three offline options to increase volume size:

### 1. Expand an Existing Detached Volume
- Detach the volume from the instance before expanding.
- Resize the volume.
- Reattach the volume.
- Extend the partition.
- **No rescan needed** because the volume was detached.

### 2. Restore from a Volume Backup to a Larger Volume
- While restoring a backup, you can also increase the size of the volume.

### 3. Clone an Existing Volume to a New, Larger Volume
- Clone an existing volume to a new, larger volume.
- Backups and clones are covered in upcoming lessons.

---

## Comparison: Online vs. Offline Resizing

| Feature | Online Resizing | Offline Resizing (Detached Volume) |
|---|---|---|
| Detachment Required | No | Yes |
| Application Impact | Minimal | Some downtime |
| Post-Resize Steps | Extend partition + rescan (if attached) | Extend partition only |
| Recommended | Yes | When online is not possible |

---

## Important Notes

- You can only **increase** volume size, never decrease.
- After a volume is resized, the first backup on the resized volume is a **full backup**.
- Online resizing is the **recommended and preferred** method.
- Cross-region replication must be **disabled before** resizing and can be **re-enabled after**.
- After resizing, you must **extend the partition** for the change to take effect.
- If the volume is attached, you must also run **rescan commands**.

---

## Knowledge Check

1. Can you decrease the size of a volume?  
   **Answer:** No, you can only increase the size.

2. What is online resizing?  
   **Answer:** Expanding an existing volume in place without detaching it from an instance.

3. Is online resizing the recommended method?  
   **Answer:** Yes, it is the recommended and preferred way to avoid impact on applications or workloads.

4. What happens to the first backup after a volume is resized?  
   **Answer:** It is a full backup.

5. What must you do before resizing a volume if cross-region replication is enabled?  
   **Answer:** Disable cross-region replication.

6. What can you do after the volume is resized regarding cross-region replication?  
   **Answer:** Re-enable cross-region replication.

7. What must you do after a resize operation for it to take effect?  
   **Answer:** Extend the partition.

8. What additional step is needed if the volume is attached to an instance during resize?  
   **Answer:** Run the applicable rescan commands.

9. What is the first offline option for increasing volume size?  
   **Answer:** Expand an existing detached volume.

10. What is the second offline option for increasing volume size?  
    **Answer:** Restore from a volume backup to a larger volume.

11. What is the third offline option for increasing volume size?  
    **Answer:** Clone an existing volume to a new, larger volume.

12. In offline resizing of a detached volume, do you need to rescan the disk?  
    **Answer:** No, you only need to extend the partition.

13. What is the key takeaway regarding volume resizing?  
    **Answer:** You can only increase the size of the volume, and you cannot decrease the size.

14. In the example, what was the initial volume size?  
    **Answer:** 1,024 GB.

15. What is the maximum size a volume can be increased to?  
    **Answer:** 32 TB.

---

## Summary
Resizing a block volume in OCI allows you to increase storage capacity, but you cannot decrease it. **Online resizing** is the preferred method, allowing you to expand a volume without detaching it from an instance. If cross-region replication is enabled, you must disable it before resizing and re-enable it afterward. After resizing, you must extend the partition, and if the volume is attached, you must also run rescan commands. **Offline options** include expanding a detached volume, restoring from a backup to a larger volume, or cloning to a new, larger volume. Remember that the first backup after a resize is a full backup, and the key rule is that volume size can only increase.

# 3. Block Volume Backups


## Lesson Overview
This lesson discusses **Block Volume Backups** in Oracle Cloud Infrastructure (OCI). You will learn how backups work, where they are stored, how they can be restored, and the different backup types and policies available.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what a Block Volume backup is.
- Describe where backups are stored and how they are restored.
- Identify backup and restoration options, including cross-region copy.
- Differentiate manual backups and policy-based backups.
- Explain incremental and full backup types.
- Describe Oracle-defined and user-defined backup policies.

---

## What Is a Block Volume Backup?
Using Block Volume Backups, you can make a **point-in-time snapshot** of the data on a Block Volume.

Key characteristics:

- Backups are **encrypted**.
- Backups are stored in **OCI Object Storage**.
- Backups can be restored as **new volumes** to any availability domain within the **same region**.
- Provides **disaster recovery** benefits within the same region.
- When a volume backup is created, the **source volume stacks** are automatically included in the volume backup.

---

## Backup and Restore Architecture
Example scenario:

1. A Block Volume is created in **Availability Domain 1**.
2. It is attached to an instance running in the same availability domain.
3. A backup is taken and stored in **Object Storage**.
4. At restoration time, the backup can be restored to another availability domain, such as **Availability Domain 2**.
5. The restored volume can be attached to an instance running in Availability Domain 2.

---

## Additional Backup and Restore Considerations

| Consideration | Description |
|---|---|
| Cross-Region Copy | You can copy block volume backups between regions. This helps rebuild applications and data in the destination region if a region-wide disaster occurs in the source region. |
| Resized Volumes | After a volume has been resized, the first backup on the resized volume is a **full backup**. |
| Attached or Detached | You can back up a volume when it is attached to an instance or while it is detached. |

---

## Ways to Initiate a Backup

### 1. Manual Backup
- Think of it as an **on-demand, one-off backup**.
- You specify whether an **incremental** or **full** backup should be performed.

### 2. Policy-Based Backup
- A policy defines a **set backup schedule**.
- There are two kinds of backup policies:
  - **Oracle-defined**
  - **User-defined**

---

## Backup Policies

### Oracle-Defined Policies
Oracle-defined policies are predefined backup policies with a set backup frequency and retention period. You **cannot modify** these policies.

There are three Oracle-defined backup policies:

| Policy | Backups Included | Retention |
|---|---|---|
| Bronze | Monthly incremental backups on the first day of the month. | 12 months |
| Bronze | Yearly incremental backup during the first part of January. | 5 years |
| Silver | In addition to Bronze: weekly incremental backups on Sunday. | Retained for weeks |
| Gold | In addition to Silver and Bronze: daily incremental backups. | 7 days, plus weekly, monthly, and yearly backups |

### User-Defined Policies
User-defined policies are **custom backup policies** that you can create.

A user-defined backup policy has two parts:

1. **The backup policy itself**
2. **One or more schedules** in the policy

Schedules define:

- Backup frequency: daily, weekly, monthly, or yearly.
- Retention period: amount of time to keep the backup in days, weeks, months, or years.

You can also enable **scheduled cross-region automated backups** using user-defined policies.

---

## Volume Backup Types

| Backup Type | Description |
|---|---|
| Incremental | Includes only the changes since the last backup. |
| Full | Includes all the changes since the volume was created. |

Important note:

- If the first backup on a volume is created as **incremental**, it is **effectively a full backup**.

---

## Knowledge Check

1. What is a Block Volume backup?  
   **Answer:** A point-in-time snapshot of the data on a Block Volume.

2. Are backups encrypted?  
   **Answer:** Yes.

3. Where are backups stored?  
   **Answer:** In OCI Object Storage.

4. Where can backups be restored?  
   **Answer:** As new volumes to any availability domain within the same region.

5. What disaster recovery benefit do backups provide?  
   **Answer:** Disaster recovery within the same region.

6. What is automatically included when a volume backup is created?  
   **Answer:** The source volume stacks.

7. Can you copy block volume backups between regions?  
   **Answer:** Yes.

8. Why would you copy backups between regions?  
   **Answer:** To rebuild applications and data in the destination region if a region-wide disaster occurs in the source region.

9. What is the first backup on a resized volume?  
   **Answer:** A full backup.

10. Can you back up a volume when it is attached to an instance?  
    **Answer:** Yes.

11. Can you back up a volume when it is detached?  
    **Answer:** Yes.

12. What are the two ways to initiate a backup?  
    **Answer:** Manual backup and policy-based backup.

13. What is a manual backup?  
    **Answer:** An on-demand, one-off backup where you specify incremental or full.

14. What is a policy-based backup?  
    **Answer:** A backup defined by a set backup schedule.

15. What are the two kinds of backup policies?  
    **Answer:** Oracle-defined and user-defined.

16. Can you modify Oracle-defined backup policies?  
    **Answer:** No.

17. What are the three Oracle-defined backup policies?  
    **Answer:** Bronze, Silver, and Gold.

18. What does the Bronze policy include?  
    **Answer:** Monthly incremental backups on the first day of the month retained for 12 months, and a yearly incremental backup during the first part of January retained for 5 years.

19. What does the Silver policy add to Bronze?  
    **Answer:** Weekly incremental backups on Sunday retained for weeks.

20. What does the Gold policy add to Silver and Bronze?  
    **Answer:** Daily incremental backups retained for seven days, plus weekly, monthly, and yearly backups.

21. What are the two parts of a user-defined backup policy?  
    **Answer:** The backup policy itself and one or more schedules.

22. What do schedules define?  
    **Answer:** Backup frequency (daily, weekly, monthly, yearly) and retention period (days, weeks, months, years).

23. What can you enable using user-defined policies?  
    **Answer:** Scheduled cross-region automated backups.

24. What are the two volume backup types?  
    **Answer:** Incremental and full.

25. What does an incremental backup include?  
    **Answer:** Only the changes since the last backup.

26. What does a full backup include?  
    **Answer:** All changes since the volume was created.

27. If the first backup on a volume is incremental, what is it effectively?  
    **Answer:** A full backup.

---

## Summary
Block Volume Backups provide point-in-time snapshots of volume data. Backups are encrypted and stored in OCI Object Storage, and they can be restored as new volumes to any availability domain within the same region. You can copy backups between regions for broader disaster recovery. Backups can be initiated manually or through policies. Oracle-defined policies include Bronze, Silver, and Gold, while user-defined policies let you customize schedules and retention. Backup types are incremental and full, with the first incremental backup effectively acting as a full backup. You can back up volumes whether they are attached or detached, and after a resize, the first backup is always a full backup.

# 4. Block Volume Clones

# Lesson: Block Volume Clones

## Lesson Overview
This lesson discusses **Block Volume Clones** in Oracle Cloud Infrastructure (OCI). Cloning enables you to make a copy of an existing block volume without going through the backup and restore process. You will learn how cloning works, its characteristics, limitations, and use cases.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what a block volume clone is.
- Describe how cloning differs from the backup and restore process.
- Identify the scope and location requirements for cloning.
- Explain clone limits based on source volume state.
- Describe what can be cloned.

---

## What Is a Block Volume Clone?
Cloning enables you to make a **copy of an existing block volume** without needing to go through the backup and restore process.

Key characteristics:

- A cloned volume is a **point-in-time, direct disk-to-disk deep copy** of the source volume.
- All data in the source volume at the time the clone is created is copied to the cloned volume.
- **Subsequent changes** to the data on the source volume are **not copied** to the clone.

---

## Clone Operation and Availability

| Aspect | Description |
|---|---|
| Operation Timing | The clone operation occurs **immediately**. |
| Usability | You can attach and use the cloned volume as a regular volume as soon as the state changes to **available**. |
| Background Copy | Volume data is copied in the background. |
| Copy Duration | Can take up to **30 minutes**, depending on the size of the volume. |

---

## Clone Scope and Location
You can only create a clone for a volume within the:

- **Same region**
- **Same Availability Domain**
- **Same tenant**

The clone is created in the **same Availability Domain** as the original volume.

**Example:** If you have a block volume created in **Availability Domain 81** in the Phoenix region, and you create a clone, the clone is created in the same **Availability Domain 81**.

---

## Clone Limits Based on Source Volume State

| Source Volume State | Clone Limit |
|---|---|
| Attached | You can only create **one clone at a time**. You must wait for the first clone operation to complete before creating additional clones. |
| Detached | You can create up to **10 clones** from the same source volume simultaneously. |

---

## What Can Be Cloned?
You can create clones of:

- **Volumes**
- **Volume groups**

---

## Comparison: Clone vs. Backup and Restore

| Feature | Clone | Backup and Restore |
|---|---|---|
| Process | Direct disk-to-disk deep copy | Backup to Object Storage, then restore |
| Speed | Immediate (available quickly) | Requires backup and restore steps |
| Background Copy | Yes, up to 30 minutes | N/A |
| Scope | Same region, Availability Domain, and tenant | Can restore to any Availability Domain in the same region; can copy backups across regions |
| Subsequent Changes | Not copied to clone | Depends on backup type |

---

## Knowledge Check

1. What is a block volume clone?  
   **Answer:** A copy of an existing block volume created without going through the backup and restore process.

2. What type of copy is a cloned volume?  
   **Answer:** A point-in-time, direct disk-to-disk deep copy of the source volume.

3. Are subsequent changes to the source volume copied to the clone?  
   **Answer:** No.

4. When does the clone operation occur?  
   **Answer:** Immediately.

5. When can you attach and use the cloned volume?  
   **Answer:** As soon as the state changes to available.

6. How long can the background copy process take?  
   **Answer:** Up to 30 minutes, depending on the size of the volume.

7. Where can you create a clone?  
   **Answer:** Within the same region, Availability Domain, and tenant.

8. In the example, if the source volume is in Availability Domain 81, where is the clone created?  
   **Answer:** In the same Availability Domain 81.

9. If the source volume is attached, how many clones can you create at a time?  
   **Answer:** Only one clone at a time.

10. If the source volume is detached, how many clones can you create simultaneously?  
    **Answer:** Up to 10 clones.

11. What can you create clones of?  
    **Answer:** Volumes and volume groups.

12. What must you wait for before creating additional clones when the source volume is attached?  
    **Answer:** The first clone operation to complete from the source volume.

13. Does cloning require the backup and restore process?  
    **Answer:** No.

14. What happens to data in the source volume when the clone is created?  
    **Answer:** All data in the source volume at the time the clone is created is copied to the cloned volume.

15. Can you create a clone in a different region?  
    **Answer:** No, the clone must be in the same region.

---

## Summary
Block Volume Clones provide a fast way to create a copy of an existing block volume without using the backup and restore process. A clone is a point-in-time, direct disk-to-disk deep copy of the source volume. The clone operation occurs immediately, and the volume becomes available quickly, though data is copied in the background and can take up to 30 minutes. Clones must be created within the same region, Availability Domain, and tenant. If the source volume is attached, you can only create one clone at a time; if detached, you can create up to 10 clones simultaneously. You can clone both volumes and volume groups. Remember that subsequent changes to the source volume are not copied to the clone.

# 5. Block Volume Backup vs Clone Operation

Block Volume Backups and Clones both provide point-in-time copies, but they serve different needs. Backups are slower, stored in Object Storage, can restore multiple volumes, and support retention policies—making them ideal for business continuity and compliance. Clones are faster, stored as Block Volumes, create a single copy with no expiration, and are best for rapidly duplicating environments for testing. Both can be applied to volume groups. Choose the method that matches your speed, cost, retention, and use-case requirements.

---

## Block Volume Backups: Key Points
- Creates a **point-in-time backup** of data on a volume.
- Can **restore multiple new volumes** from that backup.
- Takes **minutes to hours** to complete.
- Stores backups in **Object Storage**, which costs less than Block Volume storage.
- Supports **retention policies** for backups.
  - **Policy backups** expire.
  - **Manual backups** do not expire.
- Can back up a **volume group** (a grouping of boot and block volumes).
- Use cases:
  - Supporting **business continuity** requirements.
  - Meeting **compliance and regulatory** requirements because data in a backup remains unchanged over time.

---

## Block Volume Clones: Key Points
- Creates a **single point-in-time copy** of a volume.
- Does **not** require the backup and restore process.
- Takes **seconds** to complete.
- Uses **Block Volume** as the storage location, which costs more than Object Storage.
- A clone is a **regular volume** and has **no expiration**.
- Can clone a **volume group**.
- Use cases:
  - **Rapidly duplicating** an existing environment.
  - Using the clone for **testing**.

---

## Comparison Table: Backups vs. Clones

| Feature | Block Volume Backup | Block Volume Clone |
|---|---|---|
| Purpose | Point-in-time backup; restore multiple volumes | Single point-in-time copy without backup/restore |
| Speed | Minutes to hours | Seconds |
| Storage Location | Object Storage (lower cost) | Block Volume (higher cost) |
| Retention | Policy backups expire; manual backups do not expire | No expiration (regular volume) |
| Multiple Copies | Can restore multiple new volumes from one backup | Creates a single copy |
| Volume Group Support | Yes | Yes |
| Primary Use Cases | Business continuity, compliance, regulatory requirements | Rapid environment duplication, testing |

---

## When to Use Backups vs. Clones

### Use Backups When:
- You need to retain data for compliance or regulatory purposes.
- You want to restore multiple volumes from a single backup.
- You need a cost-effective storage option (Object Storage).
- You want to support business continuity and disaster recovery.

### Use Clones When:
- You need a fast, immediate copy of a volume.
- You want to duplicate an environment for testing or development.
- You do not need long-term retention or expiration management.
- You can accept the higher cost of Block Volume storage.

---

## Knowledge Check

1. What is the main difference between a backup and a clone?  
   **Answer:** A backup creates a point-in-time backup that can restore multiple volumes and is stored in Object Storage; a clone creates a single point-in-time copy directly without backup/restore and is stored as a Block Volume.

2. How long does a backup take compared to a clone?  
   **Answer:** Backups take minutes to hours; clones take seconds.

3. Which is cheaper: backup or clone?  
   **Answer:** Backup, because it uses Object Storage.

4. Do policy backups expire?  
   **Answer:** Yes.

5. Do manual backups expire?  
   **Answer:** No.

6. Does a clone expire?  
   **Answer:** No, it is a regular volume with no expiration.

7. Can you back up a volume group?  
   **Answer:** Yes.

8. Can you clone a volume group?  
   **Answer:** Yes.

9. What is a primary use case for backups?  
   **Answer:** Business continuity, compliance, and regulatory requirements.

10. What is a primary use case for clones?  
    **Answer:** Rapidly duplicating an environment for testing.

11. How many volumes can you restore from a single backup?  
    **Answer:** Multiple new volumes.

12. How many copies does a clone create?  
    **Answer:** A single copy.


# 6. Block Volume: Cross-Region Replication

Cross-region replication provides ongoing asynchronous replication of boot and block volumes to other regions. It is complementary to backup, not a replacement. Replication starts with an initial sync, then continues continuously without downtime. You cannot resize a volume while replication is enabled, and replication is not supported for volumes using customer-managed vault encryption keys. You can create a new volume by activating a replica. Costs include replica storage in the destination region and network costs, with the replica billed at the lower cost block storage price. Use cases include disaster recovery, migration, and business expansion. To enable replication, ensure you are subscribed to the target region, then edit the volume and select the destination region, availability domain, and replica name.

---

## What Is Cross-Region Replication?
Using cross-region replication, you can perform **ongoing automatic asynchronous replication** of block volumes to other regions.

Key points:

- Supports both **boot volumes** and **block volumes**.
- Replication is **asynchronous**.
- Cross-region replication is **complementary to backup**, not a replacement.
  - **Backups** give you a point-in-time snapshot of volumes.
  - **Replicas** give you the current version of the data.
- Cross-region replication does **not** cause downtime or impact on source volumes.

---

## How Replication Works
When you enable replication for a volume:

1. An **initial sync** of data occurs from the source to the replica.
   - Depending on volume size and amount of data written, the sync can take **hours**.
2. After the initial synchronization completes, replication becomes **continuous**.

---

## Resizing a Volume with Cross-Region Replication
You **cannot resize** a volume while cross-region replication is enabled.

To resize a volume:

1. **Disable** cross-region replication.
   - This **deletes the volume replica**.
2. Resize the volume.
3. **Re-enable** cross-region replication.
   - Replication starts again **from scratch**.

---

## Encryption Limitation
Cross-region replication is **not supported** for volumes encrypted using **customer-managed vault encryption keys**.

---

## Creating a Volume from a Replica
To create a new volume from a volume replica, you must **activate the replica**.

- The activation process creates a new volume by **cloning the replica**.

---

## Cost Considerations
From a cost standpoint, your bill includes:

- **Storage costs** for the volume replica in the destination region.
  - The replica is billed using the **block storage lower cost option price**, regardless of the volume type in the source region.
- Any applicable **network costs** for the replication process between regions.

---

## Destination Region Selection
When you enable replication for a volume, you select a destination region.

- The **source region** determines which target regions are available as destination regions.

Examples:

| Source Region | Available Destination Regions |
|---|---|
| UK West | UK South or London |
| US West / Phoenix | Ashburn and San Jose |

---

## Use Cases for Cross-Region Replication
Cross-region replication can help with:

- **Disaster recovery** if the primary region is unavailable.
- **Migration** scenarios.
- **Business expansion** scenarios.

---

## How to Enable Cross-Region Replication
Steps to enable:

1. Ensure you are **subscribed** to the target region available as a possible destination region.
2. Edit the volume properties.
3. Enable **cross-region replication**.
4. Select the **region** and, if applicable, the **availability domain**.
5. Provide a **name** for your volume replica.

---

## Knowledge Check

1. What does cross-region replication do?  
   **Answer:** Performs ongoing automatic asynchronous replication of block volumes to other regions.

2. Which volume types are supported?  
   **Answer:** Boot volumes and block volumes.

3. Is replication synchronous or asynchronous?  
   **Answer:** Asynchronous.

4. Is cross-region replication a replacement for backup?  
   **Answer:** No, it is complementary to backup.

5. What is the difference between a backup and a replica?  
   **Answer:** A backup is a point-in-time snapshot; a replica gives the current version of the data.

6. What happens during the initial sync?  
   **Answer:** Data is synced from the source to the replica.

7. How long can the initial sync take?  
   **Answer:** Hours, depending on volume size and amount of data written.

8. Does cross-region replication cause downtime?  
   **Answer:** No.

9. Can you resize a volume with cross-region replication enabled?  
   **Answer:** No.

10. What happens when you disable cross-region replication to resize a volume?  
    **Answer:** The volume replica is deleted.

11. What happens after you re-enable cross-region replication following a resize?  
    **Answer:** Replication starts again from scratch.

12. Is cross-region replication supported for volumes encrypted with customer-managed vault keys?  
    **Answer:** No.

13. How do you create a new volume from a replica?  
    **Answer:** Activate the replica.

14. What does activating a replica do?  
    **Answer:** Creates a new volume by cloning the replica.

15. What costs are included with cross-region replication?  
    **Answer:** Storage costs for the volume replica in the destination region and any applicable network costs.

16. How is the replica billed?  
    **Answer:** Using the block storage lower cost option price, regardless of the source volume type.

17. What determines which destination regions are available?  
    **Answer:** The source region.

18. Name an example source and destination region pair.  
    **Answer:** UK West to UK South or London.

19. What are the use cases for cross-region replication?  
    **Answer:** Disaster recovery, migration, and business expansion.

20. What must you ensure before enabling cross-region replication?  
    **Answer:** You are subscribed to the target region.

21. What information must you provide when enabling replication?  
    **Answer:** Destination region, applicable availability domain, and a name for the volume replica.


# 7. Volume Groups

Volume groups in OCI allow you to group multiple volumes—both boot and block volumes—into a single logical unit. You can create point-in-time, crash-consistent backups and clones of the entire group. A volume group can contain up to 32 volumes with a maximum combined size of 128 TB. Each volume can only belong to one volume group. Deleting a volume group does not delete its volumes, and you must remove a volume from a group before deleting it. Volume groups simplify backing up multi-tier enterprise applications and support scheduled, policy-based backups with full group restore capability. Best of all, volume groups are available at no additional charge.

---

## What Is a Volume Group?
OCI Block Volume service provides the capability to group together multiple volumes in a **volume group**.

A volume group can include both types of volumes:

- **Boot volumes** – the system disks for your compute instances.
- **Block volumes** – for your data storage.

You can use volume groups to create **volume group backups** and **clones** that are **point-in-time** and **crash-consistent**.

---

## Volume Group Limits

| Limit | Value |
|---|---|
| Maximum volumes per volume group | 32 |
| Maximum combined size | 128 TB |
| Volume size variation | Volumes can vary in size |
| Combined size constraint | The overall combined size of all block and boot volumes must be 128 TB or less |

---

## Volume Group Membership Rules
Important rules to remember:

- Each volume may only be in **one volume group**.
- When you **delete a volume group**:
  - The individual volumes in the group are **not deleted**.
  - Only the volume group is deleted.
- When you **delete a volume** that is part of a volume group:
  - You must **first remove it** from the volume group before you can delete it.

---

## Use Case: Enterprise Application
Consider an enterprise application that spans multiple storage volumes across multiple instances:

| Tier | Storage |
|---|---|
| Web Tier | Block Volume |
| Application Tier | Block Volume |
| Database Tier | Block Volume |

Volume groups can **simplify the process** to create **time-consistent backups** of running enterprise applications.

### Additional Capabilities
- Perform volume group backups **automatically on a schedule**.
- Retain backups based on a particular **backup policy**.
- **Restore an entire group of volumes** from a volume group backup.

### Cost
Volume groups are available at **no additional charge**.

---

## Benefits of Volume Groups

| Benefit | Description |
|---|---|
| Simplified Backup | Create time-consistent backups of running enterprise applications. |
| Scheduled Backups | Automate volume group backups on a schedule. |
| Policy-Based Retention | Retain backups based on a backup policy. |
| Full Group Restore | Restore an entire group of volumes from a volume group backup. |
| No Additional Cost | Volume groups are available at no additional charge. |
| Crash Consistency | Backups and clones are point-in-time and crash-consistent. |

---

## Knowledge Check

1. What is a volume group?  
   **Answer:** A grouping of multiple volumes in the OCI Block Volume service.

2. What types of volumes can be included in a volume group?  
   **Answer:** Boot volumes (system disks) and block volumes (data storage).

3. What can you create using volume groups?  
   **Answer:** Volume group backups and clones that are point-in-time and crash-consistent.

4. How many volumes can be added to a volume group?  
   **Answer:** Up to 32 volumes.

5. What is the maximum combined size of a volume group?  
   **Answer:** 128 TB.

6. Can volumes in a volume group vary in size?  
   **Answer:** Yes.

7. Can a volume be in more than one volume group?  
   **Answer:** No, each volume may only be in one volume group.

8. When you delete a volume group, are the individual volumes deleted?  
   **Answer:** No, only the volume group is deleted.

9. What must you do before deleting a volume that is part of a volume group?  
   **Answer:** Remove it from the volume group first.

10. What is a use case for volume groups?  
    **Answer:** Simplifying the process to create time-consistent backups of running enterprise applications.

11. Can volume group backups be performed automatically on a schedule?  
    **Answer:** Yes.

12. Can you restore an entire group of volumes from a volume group backup?  
    **Answer:** Yes.

13. Is there an additional charge for volume groups?  
    **Answer:** No, volume groups are available at no additional charge.

14. What consistency do volume group backups and clones provide?  
    **Answer:** Point-in-time and crash-consistent.

15. In the enterprise application example, what tiers were mentioned?  
    **Answer:** Web tier, application tier, and database tier.

# 8. Block Volume: Cross Availability Domain Replication


Cross availability domain replication allows you to replicate block volumes, boot volumes, and volume groups to another availability domain within the same region. Key points to remember:

- **No network costs** (unlike cross-region replication).
- Storage costs apply for the replica in the destination region.
- The replica is billed at the block storage lower cost option.
- You **cannot resize** a volume while replication is enabled.
- Disabling replication deletes the replica; re-enabling starts replication from scratch.
- **Not supported** for volumes encrypted with customer-managed vault keys.
- Activate the replica to create a new volume.
- No downtime or impact on source volumes.
- To enable, select the **same region** and a **different availability domain**, then provide a name for the replica.

This feature is ideal for disaster recovery and high availability within a single region without incurring network costs.

## Lesson Overview
This lesson introduces **Cross Availability Domain Replication** in Oracle Cloud Infrastructure (OCI). Using this feature, you can replicate block volumes, boot volumes, and volume groups to another availability domain within the same region. This lesson covers how it works, cost considerations, limitations, and how to enable it.

## Learning Objectives
By the end of this lesson, you should be able to:

- Explain what cross availability domain replication is.
- Identify the volume types that can be replicated.
- Describe cost considerations for cross availability domain replication.
- Explain limitations related to resizing and encryption.
- Describe how to activate a replica to create a new volume.
- Explain how to enable cross availability domain replication.

---

## What Is Cross Availability Domain Replication?
Using cross availability domain replication, you can perform replication of:

- **Block volumes**
- **Boot volumes**
- **Volume groups**

The replication target is **another availability domain within the same region**.

Key characteristics:

- Cross availability domain replication does **not** cause any downtime or impact on source volumes.
- It is **not supported** for volumes encrypted using customer-managed vault encryption keys.

---

## Cost Considerations

| Cost Component | Cross Availability Domain Replication | Cross Region Replication |
|---|---|---|
| Storage Costs for Replica | Yes (in destination region) | Yes (in destination region) |
| Network Costs | **No network costs** | Applicable network costs apply |
| Replica Billing | Block storage lower cost option, regardless of source volume type | Block storage lower cost option, regardless of source volume type |

**Important consideration:** Unlike cross-region replication, cross availability domain replication incurs **no network costs**.

---

## Resizing a Volume with Cross Availability Domain Replication
You **cannot resize** a volume while cross availability domain replication is enabled.

To resize a volume:

1. **Disable** cross availability domain replication.
   - This **deletes the volume replica**.
2. Resize the volume.
3. **Re-enable** cross availability domain replication.
   - Replication starts again **from scratch**.

---

## Encryption Limitation
Cross availability domain replication is **not supported** for volumes encrypted using **customer-managed vault encryption keys**.

---

## Creating a Volume from a Replica
To create a new volume from a volume replica, you must **activate the replica**.

- The activation process creates a new volume by **cloning the replica**.

---

## How to Enable Cross Availability Domain Replication

### Steps
1. Edit the volume properties.
2. Enable **replication**.
3. Select a **destination region**.
   - **Important:** For cross availability domain replication, the destination region is the **same** as the source region.
4. Select another **availability domain** to which the block volume will be replicated.
5. Provide a **name** for your volume replica.

### Example
In the screenshot example:

- The block volume is being created in the **Ashburn** region.
- The destination region is also **Ashburn** (same region).
- You select a different **availability domain** as the destination.
- You provide a name for the volume replica.

**Key difference from cross-region replication:** The region name is the same (Ashburn to Ashburn), and you simply select another availability domain.

---

## Comparison: Cross Availability Domain vs. Cross Region Replication

| Feature | Cross Availability Domain Replication | Cross Region Replication |
|---|---|---|
| Scope | Another availability domain within the same region | Another region |
| Supported Volumes | Block, boot, and volume groups | Block and boot volumes |
| Network Costs | None | Applicable network costs apply |
| Storage Costs | Yes | Yes |
| Resize Limitation | Cannot resize while enabled | Cannot resize while enabled |
| Encryption Limitation | Not supported for customer-managed vault keys | Not supported for customer-managed vault keys |
| Replica Activation | Required to create new volume | Required to create new volume |
| Downtime | None | None |

---

## Knowledge Check

1. What is cross availability domain replication?  
   **Answer:** Replication of block volumes, boot volumes, and volume groups to another availability domain within the same region.

2. What volume types can be replicated using cross availability domain replication?  
   **Answer:** Block volumes, boot volumes, and volume groups.

3. Does cross availability domain replication incur network costs?  
   **Answer:** No.

4. What costs are included with cross availability domain replication?  
   **Answer:** Storage costs for the volume replica in the destination region.

5. How is the replica billed?  
   **Answer:** Using the block storage lower cost option, regardless of the source volume type.

6. What is the key cost difference between cross availability domain and cross region replication?  
   **Answer:** Cross availability domain replication has no network costs, while cross region replication includes applicable network costs.

7. Can you resize a volume with cross availability domain replication enabled?  
   **Answer:** No.

8. What happens when you disable cross availability domain replication to resize a volume?  
   **Answer:** The volume replica is deleted.

9. What happens after you re-enable cross availability domain replication following a resize?  
   **Answer:** Replication starts again from scratch.

10. Is cross availability domain replication supported for volumes encrypted with customer-managed vault keys?  
    **Answer:** No.

11. How do you create a new volume from a replica?  
    **Answer:** Activate the replica.

12. What does activating a replica do?  
    **Answer:** Creates a new volume by cloning the replica.

13. Does cross availability domain replication cause downtime?  
    **Answer:** No.

14. When enabling cross availability domain replication, what is the destination region?  
    **Answer:** The same region as the source.

15. What do you select as the destination when enabling cross availability domain replication?  
    **Answer:** Another availability domain.

16. What information must you provide when enabling replication?  
    **Answer:** Destination region, availability domain, and a name for the volume replica.

17. In the example, what region was the block volume created in?  
    **Answer:** Ashburn.

18. In the example, what was the destination region?  
    **Answer:** Ashburn (same region).

19. What is the key difference between cross availability domain and cross region replication when selecting a destination?  
    **Answer:** In cross availability domain replication, the region name is the same, and you select another availability domain. In cross region replication, you select a different region.

20. What consistency do cross availability domain replicas provide?  
    **Answer:** Replicas give the current version of the data (implied from cross-region replication context).

