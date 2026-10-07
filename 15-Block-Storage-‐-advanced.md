# 1. Module Overview
# 2. Resizing a Volume

## 2.1 Key Rule: Volume Size Can Only Increase
## 2.2 Online Resizing
## 2.3 ## Offline Resizing Options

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
# 6. Block Volume: Cross-Region Replication
# 7. Volume Groups
# 8. Block Volume: Cross Availability Domain Replication
