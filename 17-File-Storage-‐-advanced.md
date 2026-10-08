# 1. File System Snapshots
# 2. File System Cloning
# 3. In-transit Encryption
# 4. File System Replication
# 5. File System Security
# 6. File System Usage and Metering

---

.\
.\
.\
.\
.

---

# 1. File System Snapshots

File system snapshots in OCI File Storage provide **data protection** by capturing a **consistent, point-in-time view** of a file system. Snapshots are accessible under the file system’s root directory at `.snapshot/<snapshot_name>`. For example, a snapshot named `22AprilSnapshot` can be accessed from the mount point inside the `.snapshot` directory.

Snapshots are **storage-efficient**: they initially consume no additional usage because they reference the original data rather than duplicating it. This limits usage cost, and data usage is metered only against the **differentiated snapshot data**. If nothing has changed since the last snapshot, the new snapshot does not consume more storage.


---

## What Are File System Snapshots?

Snapshots are provided for **data protection** of your file systems.

Key characteristics:
- They are a **consistent, point-in-time view** of your file systems.
- They are **accessible under the root directory** of the file system at:

```text
.snapshot/<snapshot_name>
```

---

## Accessing Snapshots

### Step 1: Create a Snapshot
Using the OCI Console, create a snapshot with a descriptive name.

**Example from the transcript:**
- Snapshot name: `22AprilSnapshot`

### Step 2: Access the Snapshot from the Mounted Instance
After the file system is mounted on an instance:
1. Navigate to the **mount point**.
2. Locate the `.snapshot` directory inside the mount point.
3. Open the `.snapshot` directory to see the snapshot.

**Example directory structure:**

```text
<mount_point>/
├── .snapshot/
│   └── 22AprilSnapshot/
└── (other file system contents)
```

---

## Snapshot Storage and Cost

### Initial Storage Usage
Snapshots **initially consume no additional usage** in the file system because they **reference the original data** instead of duplicating it.

### Benefit
- Limits **usage cost**.
- Data usage is metered against the **differentiated snapshot data**.

### What This Means
If **nothing has changed** within the file system since the last snapshot was taken, the **new snapshot does not consume more storage**.

| Scenario | Additional Storage Consumed |
|---|---|
| Nothing changed since last snapshot | None |
| Some data changed | Only the changed (differentiated) data |

---

## Why Use Snapshots?

| Benefit | Description |
|---|---|
| **Data protection** | Provides a point-in-time view for recovery. |
| **Consistency** | Captures a consistent state of the file system. |
| **Cost efficiency** | References original data instead of duplicating it. |
| **Limited usage cost** | Only differentiated data is metered. |

---

# 2. File System Cloning

File system cloning in OCI File Storage creates a **new file system from a snapshot** of an existing file system. At creation, the clone’s data is identical to the snapshot. After creation, the clone and the original file system evolve independently: changes in one are not reflected in the other. Cloning does **not** replicate or move data; instead, the clone **references the parent file system** for shared data.

Key concepts include:
- **Source snapshot** — the blueprint for the clone.
- **Parent file system** — the original file system whose data is referenced by clones.
- **Hydration** — indicates metadata is being copied from the source; the clone is usable during this process.
- **Clone tree** — a group of clones descending from the same root file system.

In the example, a snapshot named `22AprilSnapshot` was cloned to create `clonedfilesystem`, with hydration in progress and both **Clone Root** and **Descendants** set to false.



---

## Key Terms

| Term | Definition |
|---|---|
| **Clone** | A new file system created based on a snapshot of an existing file system. |
| **Source Snapshot** | The snapshot used as a blueprint to create a clone. It is a point-in-time reference of a file system. |
| **Parent File System** | The file system that contains data referenced by one or more clones. |
| **Hydration** | Indicates whether the clone is currently copying metadata from the source. |
| **Clone Tree** | A group of clones that descend from the same root file system. |
| **Clone Root** | Indicates whether a file system is the root of a cloned tree. |
| **Descendants** | Indicates whether a file system has been cloned. |

> **Note:** The transcript uses “clone three” and “patent file system.” These are corrected here as **clone tree** and **parent file system**.

---

## What Is a File System Clone?

A **clone** is a new file system created based on a **snapshot** of an existing file system.

Key points:
- If you take snapshots at regular intervals, you can create clones of the file system as it existed at multiple points in its lifetime.
- At the point of creation, the data in the clone is **identical to the data in the snapshot**.
- After creation, changes in the clone are **not included** in the original file system.
- Changes to the original file system are **not included** in the clone.
- Creating a clone does **not replicate or move data** from the parent file system to the clone.
- Instead, the clone **references the parent file system** for any data they share.

---

## Example: Creating a Clone

### Step 1: Start with a Snapshot
A file system snapshot is created with the name:

```text
22AprilSnapshot
```

### Step 2: Perform the Clone
In the OCI Console, select the snapshot and click **Clone**.

This creates a new file system. In the example, the new file system is named:

```text
clonedfilesystem
```

### Step 3: Review Clone Information
Under the new file system’s information, you can see:

| Property | Example Value / Meaning |
|---|---|
| **Source Snapshot** | `22AprilSnapshot` — the snapshot used to create the clone. |
| **Hydration** | In progress — the clone is currently copying metadata from the source. |
| **Parent File System** | The original file system from which the snapshot was created. |
| **Clone Root** | Indicates whether this file system is the root of a cloned tree. |
| **Descendants** | Indicates whether this file system has been cloned. |

In the example:
- The original file system was used to create the snapshot.
- The snapshot was cloned to create `clonedfilesystem`.
- Both **Clone Root** and **Descendants** were **false**.

---

## File System Cloning Concepts

### 1. Source Snapshot
The **source snapshot** is the snapshot used as a blueprint to create a clone.

- A snapshot is a **point-in-time reference** of a file system.
- The clone starts with the same data as the snapshot.

### 2. Parent File System
The **parent file system** is the file system that contains data referenced by one or more clones.

- The clone continues to reference the parent file system for any data they share in common.
- This is why cloning does not duplicate all data immediately.

### 3. Hydration
**Hydration** indicates whether the clone is currently copying metadata from the source.

- You can use the clone **while hydration is in progress**.
- Hydration does not prevent access to the clone.

### 4. Clone Tree
A **clone tree** is a group of clones that descend from the same root file system.

- It helps track the relationship between a root file system and its clones.
- **Clone Root** and **Descendants** properties help identify a file system’s position in the clone tree.

---

## How Data Changes Are Handled

| Action | Effect |
|---|---|
| Create clone from snapshot | Clone data is identical to the snapshot at creation. |
| Change data in the clone | Changes are not included in the original file system. |
| Change data in the original file system | Changes are not included in the clone. |
| Shared data | Clone references the parent file system instead of copying data. |

---

# 3. In-transit Encryption

# 4. File System Replication

# 5. File System Security

# 6. File System Usage and Metering

