# 1. Compute Service
# 2. Platform and Custom Images
# 3. Import Export and BYOI
# 4. Compute Shapes
# 5. GPU Shapes
# 6. Bare Metal vs Virtual Machine vs Dedicated Hosts
# 7. Capacity Types Preemptible Instances
# 8. Capacity Types Capacity Reservations
# 9. Capacity Types Dedicated VM Host
# 10. Dedicated VM Host

---

.\
.\
.\
.\
.

---

# 1. Compute Service

The OCI Compute Service is a foundational offering that enables you to provision and manage compute hosts called instances. It provides a range of shapes—templates defining OCPUs, memory, and other resources—to suit different compute and application needs. OCI offers both bare metal instances, which give you dedicated physical server access, and virtual machine instances, which run as independent environments on shared physical hardware. A key operational detail to remember is that any changes made to an instance's local drives are lost upon termination, while changes saved to attached volumes are retained. Understanding these fundamentals is essential for effectively using OCI Compute Service in your cloud environment.

## 1.1 Introduction

Welcome to this lesson on the **OCI Compute Service**. My name is Samvit Mishra, and I'm a senior principal training lead. In this lesson, we'll explore what the Compute Service is, how it works, and the key concepts you need to understand.

---

## 1.2 What is OCI Compute Service?

The **OCI Compute Service** allows you to **provision and manage compute hosts**, which are also known as **instances**. It serves as a **foundation for other OCI services**, meaning many other cloud services build on top of the compute layer.

---

## 1.3 Understanding Shapes

OCI offers a **variety of shapes** designed to meet a wide range of compute and application requirements. But what exactly is a shape?

> A **shape** is a template that defines:
> - The number of **OCPUs** (Oracle CPUs)
> - The amount of **memory**
> - Other **resources** allocated to an instance

In other words, when you choose a shape, you're deciding how much compute power and memory your instance will have.

---

## 1.4 Types of Compute Instances

OCI Compute Service offers two main types of instances:

### 1. Bare Metal Instances
- Provide **dedicated physical server access**
- You get the entire physical machine to yourself

### 2. Virtual Machine (VM) Instances
- An **independent computing environment** that runs on top of physical bare metal hardware
- Multiple VMs can share the same underlying hardware

---

## 1.5 Important: Data Persistence

There's a critical distinction to remember when working with instances:

| Storage Type | Behavior on Instance Termination |
|--------------|--------------------------------|
| **Local drives** | Changes are **lost** when the instance is terminated |
| **Attached volumes** | Changes are **retained** when the instance is terminated |

This means you should always save important data to attached volumes if you want it to persist beyond the life of the instance.

---
