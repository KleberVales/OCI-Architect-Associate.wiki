# 1. Object Storage Replication

## 1.1 Introduction
## 1.2 What Is Object Storage Replication?
## 1.3 Benefits of Object Storage Replication
## 1.4 Creating a Replication Policy
## 1.5 Limitations and Other Considerations

# 2. Object Versioning

## 2.1 Introduction
## 2.2 What Is Object Storage Replication?
## 2.3 Benefits of Object Storage Replication
## 2.4 Creating a Replication Policy
## 2.5 Limitations and Other Considerations

# 3. Retention Rules

## 3.1 Introduction
## 3.2 What Is Object Storage Replication?
## 3.3 Benefits of Object Storage Replication
## 3.4 Creating a Replication Policy
## 3.5 Limitations and Other Considerations

# 4. Object Copy

## 4.1 Introduction
## 4.2 What Is Object Storage Replication?
## 4.3 Benefits of Object Storage Replication
## 4.4 Creating a Replication Policy
## 4.5 Limitations and Other Considerations

# 5. Object Storage Logging

## 5.1 Introduction
## 5.2 What Is Object Storage Replication?
## 5.3 Benefits of Object Storage Replication
## 5.4 Creating a Replication Policy
## 5.5 Limitations and Other Considerations

# 6. Securing Object Storage

## 6.1 Introduction
## 6.2 What Is Object Storage Replication?
## 6.3 Benefits of Object Storage Replication
## 6.4 Creating a Replication Policy
## 6.5 Limitations and Other Considerations

# 7. Pre-Authenticated Requests

## 7.1 Introduction
## 7.2 What Is Object Storage Replication?
## 7.3 Benefits of Object Storage Replication
## 7.4 Creating a Replication Policy
## 7.5 Limitations and Other Considerations


---

.\
.\
.\
.\
.

---

# 1. Object Storage Replication

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 1.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, and the key limitations and considerations to keep in mind. Let's get started.

---

## 1.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to a **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 1.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 1.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- There is a small note that says replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- Another key thing to remember: **objects uploaded to the source bucket before policy creation are not replicated**

---

## 1.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 2. Object Versioning

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 2.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 2.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 2.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 2.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- There is a small note that says replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- Another key thing to remember: **objects uploaded to the source bucket before policy creation are not replicated**

---

## 2.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 3. Retention Rules

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 3.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 3.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 3.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 3.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- Replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- **Objects uploaded to the source bucket before policy creation are not replicated**

---

## 3.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 4. Object Copy

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 4.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 4.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 4.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 4.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- Replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- **Objects uploaded to the source bucket before policy creation are not replicated**

---

## 4.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 5. Object Storage Logging

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 5.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 5.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 5.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 5.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- Replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- **Objects uploaded to the source bucket before policy creation are not replicated**

---

## 5.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 6. Securing Object Storage

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 6.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 6.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 6.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 6.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- Replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- **Objects uploaded to the source bucket before policy creation are not replicated**

---

## 6.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---

# 7. Pre-Authenticated Requests

In this lesson, we explored **object storage replication** in OCI. We learned that replication policies allow you to replicate objects from one bucket to another in the **same or different region**, with the destination bucket becoming **read-only** and updated only through replication from the source. Objects uploaded **after** policy creation are asynchronously replicated, while objects uploaded **before** policy creation are **not replicated**, and deletions from the source are **automatically propagated** to the destination. We covered the key benefits—**disaster recovery, data residency and compliance, protection from regional outages, and reduced latency**—and the steps to create a replication policy, including naming it, selecting a destination region, and specifying a destination bucket (which must be created beforehand). Finally, we examined important limitations: **one policy per source bucket**, **one source per destination**, **one destination per source**, **no chain replication**, the **read-only** nature of destination buckets, and the requirement to **stop replication** before deleting a destination bucket, either by deleting the policy from the source or by making the destination writable.

## 7.1 Introduction

Welcome to this lesson on **Object Storage Replication**. In this lesson, we will explore how replication policies work in Oracle Cloud Infrastructure (OCI), the benefits they provide, how to create them, and the key limitations and considerations to keep in mind. Let's get started.

---

## 7.2 What Is Object Storage Replication?

Using a **replication policy**, you can replicate objects in one bucket to another bucket in the **same or different region**.

**Key behaviors:**

- After the replication policy is created, the **destination bucket becomes read-only** and is updated **only by replication** from the source bucket
- Objects uploaded to the **source bucket after policy creation** are **asynchronously replicated** to the destination bucket
- Objects uploaded to the source bucket **before policy creation** are **not replicated**
- Objects **deleted from the source bucket** after policy creation are **automatically deleted** from the destination bucket

**Example:** As shown in the slide, on the left-hand side we have the OCI **Mumbai** region, and on the right, we have the **Hyderabad** region. There are two buckets in the Mumbai region. Using a replication policy, you can replicate the objects in these buckets to either another bucket in the **same region** or to a target bucket in a **different region**.

---

## 7.3 Benefits of Object Storage Replication

Let's talk about the benefits of performing object storage replication:

1. **Disaster recovery** – Aids in disaster recovery efforts
2. **Data residency and compliance** – Addresses data residency and compliance requirements
3. **Protection from regional outages** – Your data is copied to another region
4. **Reduced latency** – Maintaining multiple copies of the data in regional locations closer to user access can help reduce latency

---

## 7.4 Creating a Replication Policy

To create a replication policy, you need to provide:

- A **name**
- Select a **destination region**
- Specify a **destination bucket**

**Important notes:**

- This replication policy does **not automatically create** the destination bucket
- Replication is going to **overwrite any objects in the destination bucket** that have the **same name** as an object in the source bucket
- **Objects uploaded to the source bucket before policy creation are not replicated**

---

## 7.5 Limitations and Other Considerations

Let's talk about some limitations and other considerations:

- **Destination bucket must be created first** – Replication policy creation does not automatically create a destination bucket; you must create the destination bucket **before** creating the replication policy on the source bucket
- **Storage tier support** – A source or destination bucket can be in the **Standard** or the **Archive** storage tier
- **Policy limits:**
  - Maximum of **one replication policy per source bucket**
  - Maximum of **one source for each replication destination bucket**
  - Maximum of **one destination for each replication source bucket**
- **No chain replication** – A destination bucket cannot also be the replication source; **chain replication is not supported**
- **Destination bucket becomes read-only** – After you create the replication policy, the destination bucket becomes **read-only**, meaning you cannot upload objects to that bucket directly. The only option is to upload objects to the **source bucket**, which then get replicated
- **Cannot delete destination bucket directly** – You cannot delete a replication destination bucket unless you **stop replication** and make the bucket **writable again**

**Two ways to stop replication:**

1. **Delete the replication policy** from the source
2. **Make the destination bucket writable** by stopping the replication in the destination

---


