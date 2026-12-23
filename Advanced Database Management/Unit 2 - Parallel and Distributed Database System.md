---
title: "Unit II: Parallel & Distributed Database System"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 2
unit_name: "Parallel & Distributed Database System"
weightage_marks: 12
learning_hours: 8
mapped_co: "CO2 - Analyse various database architectures."
aliases:
  - "Unit 2"
  - "Parallel and Distributed Database System"
  - "Parallel & Distributed DB"
tags:
  - msbte
  - adm
  - unit2
  - semester5
  - diploma
  - parallel-database
  - distributed-database
  - shared-nothing
  - shared-memory
  - shared-disk
  - speedup
  - scaleup
  - two-phase-commit
---

# ⚡ Unit - II Parallel & Distributed Database System

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 12 Marks
> - **Learning Hours:** 08 Hours
> - **Course Outcome:** CO2 — Analyse various database architectures.
> - **MSBTE Syllabus Topics:**
>   - **2.1 Introduction to parallel Systems:** Parallel database system architecture, Measure of Performance- Throughput, Response time, scaleup and speed up
>   - **2.2 Introduction to distributed database, Types of Distributed Database Systems, Benefits of distributed database system, Advantages and Disadvantages of Distributed Database**
>   - **2.3 Transaction Processing in Parallel and Distributed Database Systems**
> - **Connected Units:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 1 - Database System Architecture]], [[MSBTE Important Question Bank & Model Answers|MSBTE Important Question Bank & Model Answers]], [[MSBTE Formula & Numerical Problem Solver|Formula & Numerical Solver]].

> [!warning] 🎯 MSBTE Exam Blueprint (12 Marks • 8 Hrs • CO2)
> - **2-Mark Targets:** Define Throughput, Response Time, Speedup ($S=T_1/T_p$), Scaleup, Shared Nothing Architecture, Homogeneous vs Heterogeneous DDBMS.
> - **4-Mark Targets:** Speedup vs Scaleup (with 3 bottlenecks: Startup, Interference, Skew), Homogeneous vs Heterogeneous DDBMS, Two-Phase Commit (2PC) Protocol with diagram, Solved Speedup/Throughput numerical.
> - **6-Mark Targets:** **3 Parallel DB Architectures** (Shared Memory, Shared Disk, Shared Nothing) with diagrams & comparison; **Parallel DB vs Distributed DB** (6-point comparison).

> [!tip] 🎯 MSBTE PYQ High-Yield Insights (W25 & S26 Ground Truth)
> - **Unit Weightage:** 12 Marks out of 70 (CO2).
> - **🌟 Tier 1 (Must Master | Recurrence: 2/2 Papers):**
>   - **Benefits, Advantages & Disadvantages of Distributed DB** (Tested in both W25 and S26).
>   - **Parallel Database vs. Distributed Database Comparison** (Tested in both W25 and S26).
> - **⚡ Tier 2 (Moderate Priority | Recurrence: 1/2 Papers):**
>   - **Parallel Database Architecture** (Shared Memory, Shared Disk, Shared Nothing — tested in W25).
>   - **Transaction Processing in Parallel Database** (Tested in S26).
>   - **Performance Measures: Throughput and Response Time** (Tested in S26).
> - **⚠️ Major Untapped Syllabus Blindspots (HIGH RISK Exam Targets):**
>   - **Scaleup and Speedup**: Formulas ($S = T_1/T_N$), Linear vs. Sublinear curves, and the 3 core bottlenecks (**Startup**, **Interference**, **Data Skew**). S26 asked broad performance metrics, but Scaleup/Speedup were not directly named!
>   - **Types of Distributed DB Systems**: Homogeneous vs. Heterogeneous DDBMS difference table (Gateways, unified OS, schema autonomy).
>   - **Distributed Transaction Processing & Two-Phase Commit (2PC)**: Local vs. Distributed transactions; Prepare and Commit phases.


---

## 2.1 Introduction to parallel Systems: Parallel database system architecture, Measure of Performance- Throughput, Response time, scaleup and speed up

### 2.1.1 Overview & Primary Objectives of Parallel Systems

#### What is a Parallel Database System?
A **Parallel Database System** is a DBMS that utilizes multiple central processing units (CPUs), memory units, and storage disks simultaneously to execute database operations in parallel.

```mermaid
flowchart TD
    UserQuery["User Submits Massive Query / Batch Transactions"] --> QueryCoordinator["Query Coordinator / Parallel Engine"]
    QueryCoordinator --> SubTask1["Sub-task 1 (CPU 1)"]
    QueryCoordinator --> SubTask2["Sub-task 2 (CPU 2)"]
    QueryCoordinator --> SubTask3["Sub-task 3 (CPU 3)"]
    SubTask1 --> MergeResult["Merge and Aggregate Results"]
    SubTask2 --> MergeResult
    SubTask3 --> MergeResult
    MergeResult --> FinalOutput["Fast Response to User"]
```

#### Primary Objectives of Parallel Systems
1. **High Performance:** Drastically cut query response time by dividing heavy queries into sub-tasks executed concurrently across processors.
2. **High Throughput:** Handle thousands of concurrent user transactions per second.
3. **Linear Scalability:** Ensure that adding additional processors or disks yields proportional improvements in processing speed and capacity.
4. **High Availability:** Provide continuous operation; if one processor fails, other processors continue serving queries.

---

### 2.1.2 Parallel Database System Architectures

> [!note] 🎯 MSBTE PYQ — Tier 2 (Moderate Priority | Recurrence: 1/2 Papers [W25])
> - **Winter 2025 Q3(d) [4 Marks]:** *Explain any two architectural design for parallel database.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q3(d) [4 Marks]
> **Architectural Designs for Parallel Databases (4 Marks):**
> 
> *Explain any two in the exam (2 Marks each = 4 Marks):*
> 
> **1. Shared Memory Architecture (Shared-Everything):**
> - **Concept:** Multiple processors share a **common central main memory** and **all common disk storage** via a high-speed system interconnect bus.
> - **Working:** Any processor can access any memory location or disk directly with very low latency.
> - **Advantage:** Extremely fast inter-processor communication via shared memory variables; easy to program.
> - **Limitation:** Memory bus bandwidth becomes a severe bottleneck; does not scale beyond 32–64 processors.
> 
> **2. Shared Disk Architecture:**
> - **Concept:** Each processor has its **own private local memory**, but all processors share access to **all common disks** over a high-speed interconnect network / SAN.
> - **Working:** Processors communicate by message-passing and coordinate disk block locks using a distributed lock manager.
> - **Advantage:** High fault tolerance (if one processor crashes, other processors can still access all disks).
> - **Limitation:** Disk interconnect network becomes congested under heavy concurrent write operations.
> 
> **3. Shared Nothing Architecture (Most Scalable):**
> - **Concept:** Each node has its **own private processor, private memory, and private disk**. Nodes share no physical hardware.
> - **Working:** Nodes communicate purely via message-passing over a high-speed network. Data is partitioned across nodes using range or hash partitioning.
> - **Advantage:** Near-linear scalability to hundreds or thousands of nodes (e.g., Teradata, Google BigQuery).
> - **Limitation:** High network communication overhead for distributed table joins across nodes.
> 
> **4. Quick Comparison Table (Extra Safety Points):**
> 
> | Architecture | Processors Share | Scalability | Cost | Failure Impact |
> | :--- | :--- | :--- | :--- | :--- |
> | **Shared Memory** | Memory & Disks | Low (< 64 CPUs) | High | Bus failure stops whole system |
> | **Shared Disk** | Disks only | Moderate | Moderate | One CPU fails, others access disks |
> | **Shared Nothing** | Nothing (Message Passing) | Very High (1000s) | Low (Commodity) | Node fails, only its partition affected |

Parallel database systems are classified according to how processors, memory, and disks are interconnected:
1. **Shared Memory Architecture (Shared-Everything)**
2. **Shared Disk Architecture**
3. **Shared Nothing Architecture**

---

#### 1. Shared Memory Architecture (Shared-Everything)

#### Concept & Working:
In a **Shared Memory** system (also known as Symmetric Multiprocessing / SMP), multiple processors are connected to a **common central memory (RAM)** and a **common disk** through a shared high-speed bus or interconnection network.
All processors run under the control of a single operating system and have unrestricted direct access to the entire memory address space and all database disks.

```mermaid
flowchart TD
    P1["CPU 1"] --> Bus["⚡ High-Speed Common Bus"]
    P2["CPU 2"] --> Bus
    P3["CPU 3"] --> Bus
    Bus --> SharedRAM["🧠 Shared Memory (RAM)"]
    SharedRAM --> SharedDisk[("💽 Shared Disk")]
```

#### Advantages:
- **Extremely Fast Inter-Processor Communication:** Processors communicate at memory speeds (nanoseconds) by reading and writing into shared memory addresses without network overhead.
- **Simple Software Architecture:** The DBMS code is straightforward because data sharing is managed transparently by the operating system.


#### Disadvantages & The Memory Bus Bottleneck:
- **Bottleneck:** As the number of CPUs increases (typically beyond 32 or 64 processors), the shared memory bus becomes heavily congested. CPUs spend most of their time waiting for bus arbitration.
- **Limited Scalability:** Cannot scale beyond a single physical machine.

---

#### 2. Shared Disk Architecture

#### Concept & Working:
In a **Shared Disk** system, each processor possesses its own **independent private memory (RAM)**, but all processors have direct access to a **common shared disk subsystem** via a high-speed Storage Area Network (SAN) or Network Attached Storage (NAS).
Processors communicate with one another by passing messages across a dedicated high-speed inter-processor communication network.

```mermaid
flowchart TD
    P1["CPU 1"] --> M1["Private RAM 1"]
    M1 --> Interconnect["⚡ Inter-Processor Communication Bus"]
    P2["CPU 2"] --> M2["Private RAM 2"]
    M2 --> Interconnect
    P3["CPU 3"] --> M3["Private RAM 3"]
    M3 --> Interconnect
    Interconnect --> SAN["🖧 Storage Area Network (SAN)"]
    SAN --> SharedDisks[("💽 Common Shared Disk")]
```

#### Advantages:
- **Memory Contention Eliminated:** Because each processor has its own private RAM, there is zero memory bus contention.
- **Fault Tolerance:** If a processor fails, other processors can immediately access the exact same disk storage and continue serving user requests.
- **Cost-Effective Clustering:** Standard commodity servers can be clustered together around an existing SAN.

#### Disadvantages & Disk Interconnect Bottleneck:
- **Disk Bottleneck:** As nodes multiply, the shared storage network (SAN/NAS) and disk controllers become saturated with concurrent I/O requests.
- **Distributed Cache Coherency:** Because nodes cache disk blocks in their private RAM, the DBMS must maintain complex distributed lock managers to prevent dirty reads across nodes.

---

#### 3. Shared Nothing Architecture

#### Concept & Working:
In a **Shared Nothing** architecture, each node is a completely autonomous computer consisting of its own **CPU, private memory (RAM), and private disks**. 
Nodes share **neither memory nor disk storage**. 
The nodes are interconnected over a high-speed local area network or switch fabric. All coordination, query execution, and data movement between nodes occur strictly via **message passing**.

```mermaid
flowchart TD
    P1["CPU 1"] --> M1["Private RAM 1"]
    M1 --> D1[("Private Disk 1")]
    D1 --> Network["🌐 High-Speed Network Switch"]
    P2["CPU 2"] --> M2["Private RAM 2"]
    M2 --> D2[("Private Disk 2")]
    D2 --> Network
    P3["CPU 3"] --> M3["Private RAM 3"]
    M3 --> D3[("Private Disk 3")]
    D3 --> Network
```

#### Advantages:
- **Massive Horizontal Scalability:** Because there is no shared hardware component to cause a bottleneck, Shared Nothing systems can scale linearly to hundreds or thousands of nodes (e.g., Teradata, Google Spanner, Hadoop/Spark).
- **Fault Isolation:** The physical failure of one node does not crash the memory or disks of other nodes.
- **Cost Efficiency:** Built entirely out of inexpensive, commodity off-the-shelf (COTS) server hardware.

#### Disadvantages:
- **High Communication Cost:** When a query requires data stored on another node, the DBMS must transmit data across the network, which is significantly slower than reading from local memory.
- **Complex Software Logic:** The DBMS software is far more complex; it must partition tables, route queries, manage distributed transactions, and coordinate multi-node joins.

---

#### 4. Comprehensive Comparison of Parallel Architectures

| Shared Memory | Shared Disk | Shared Nothing |
| :--- | :--- | :--- |
| 1. Processors share **both RAM and Disks**. | 1. Processors share **Disks only**; each CPU has private RAM. | 1. **Nothing is shared**; each node has private RAM and private Disks. |
| 2. Communicates via fast memory read/write over a central bus. | 2. Communicates via message passing for state and common disk access. | 2. Communicates exclusively via message passing across the network. |
| 3. Primary bottleneck is **memory bus contention** (bandwidth limit). | 3. Primary bottleneck is **disk controller / SAN interconnect** contention. | 3. Primary bottleneck is **network bandwidth & latency** for cross-node joins. |
| 4. Low scalability limit (typically $\le 32$ to $64$ CPUs). | 4. Moderate scalability limit (tens of nodes). | 4. **Virtually unlimited scalability** (hundreds to thousands of nodes). |
| 5. Poor fault isolation (a RAM crash halts all processors). | 5. Moderate fault isolation (if one CPU fails, disks remain accessible). | 5. **High fault isolation** (a hardware failure is isolated to the local node). |
| 6. High hardware cost (requires expensive custom SMP hardware). | 6. Medium-high hardware cost (requires expensive SAN storage). | 6. **Low hardware cost** (built using standard commodity servers). |

---

### 2.1.3 Quantitative Measures of Performance (Throughput, Response Time, Speedup, Scaleup)

> [!important] 🎯 MSBTE PYQ — High Yield (Recurrence: 2/2 Papers [S26, W25])
> - **Summer 2026 Q1(f) [2 Marks]:** *Differentiate between Throughput and Response Time.*
> - **Summer 2026 Q6(a) [6 Marks]:** *Explain Measures of performance in Parallel Database System with examples.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(f) [2 Marks]
> **Difference between Throughput and Response Time (2 Marks):**
> 
> | Throughput | Response Time (Latency) |
> | :--- | :--- |
> | 1. Measures the **number of transactions or queries completed** per unit of time. | 1. Measures the **elapsed time** taken to execute a single transaction from start to finish. |
> | 2. Measured in **Transactions Per Second (TPS)** or queries per second. | 2. Measured in **milliseconds (ms)** or seconds. |
> | 3. Primary goal is to **Maximize** (higher throughput means greater system capacity). | 3. Primary goal is to **Minimize** (lower response time means better user experience). |
> | 4. Critical performance metric for **OLTP systems** (banking ATMs, retail billing). | 4. Critical performance metric for **OLAP systems** (interactive search, decision support). |

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q6(a) [6 Marks]
> **Measures of Performance in Parallel Database Systems (6 Marks):**
> 
> Parallel database systems evaluate performance using four foundational quantitative metrics:
> 
> **1. Throughput (1.5 Marks):**
> - **Definition:** The number of tasks, queries, or transactions successfully completed per unit of time.
> - **Formula:** $\text{Throughput} = \frac{\text{Total Transactions Completed}}{\text{Total Time Duration}}$
> - **Goal & Example:** The goal is to **maximize** throughput. For example, a banking parallel DBMS processing 5,000 Transactions Per Second (TPS) across multiple clustered nodes during peak ATM hours.
> 
> **2. Response Time / Latency (1.5 Marks):**
> - **Definition:** The total elapsed wall-clock time required to execute a single task from user submission to receiving final results.
> - **Formula:** $\text{Response Time} = \text{Time of Completion} - \text{Time of Submission}$
> - **Goal & Example:** The goal is to **minimize** response time. For example, reducing an OLAP complex analytical query execution time from 10 seconds down to 200 milliseconds by running parallel table scans.
> 
> **3. Speedup (Fixed Workload, Growing Hardware) (1.5 Marks):**
> - **Definition:** Measures how much faster a **fixed-size task** completes when additional processing nodes are added.
> - **Formula:**
>   $$\text{Speedup} = \frac{\text{Time taken on a single processor } (T_1)}{\text{Time taken on } N \text{ processors } (T_N)}$$
> - **Linear Speedup:** Running on $N$ processors completes the job in $\frac{1}{N}$ of the original time ($\text{Speedup} = N$).
> 
> **4. Scaleup (Growing Workload, Growing Hardware) (1.5 Marks):**
> - **Definition:** Measures the ability of the system to maintain the **same execution time** when both the **workload and the hardware resources are scaled up proportionally**.
> - **Formula:**
>   $$\text{Scaleup} = \frac{\text{Time for original task on 1 processor } (T_1)}{\text{Time for } N \times \text{task on } N \text{ processors } (T_N')}$$
> - **Linear Scaleup:** If data size and processor count both increase by $N$, execution time remains identical ($\text{Scaleup} = 1$).
> 
> **5. Factors Limiting Speedup and Scaleup (Extra Safety Buffer for 6 Marks):**
> - *Startup Overhead:* Time cost to initiate, synchronize, and terminate hundreds of parallel processes.
> - *Interference & Resource Contention:* Multiple CPUs competing for shared memory, bus access, and disk channels.
> - *Data Skew:* Uneven data partitioning where one processor receives a much larger slice of data (straggler effect).
> - *Communication Bottleneck:* Message delays and network packet transfer time between nodes.

In parallel database systems, performance is evaluated using four core metrics:
1. **Throughput**
2. **Response Time**
3. **Speedup**
4. **Scaleup**

---

#### 1. Throughput
- **Definition:** The number of tasks or transactions successfully completed by the database system per unit of time.
- **Formula:**
  $$\text{Throughput} = \frac{\text{Total Number of Transactions Completed}}{\text{Total Time Taken (Seconds)}}$$
- **Standard Unit:** **Transactions Per Second ($TPS$)**.
- **Goal in Parallel Systems:** Parallel execution dramatically increases throughput by allowing concurrent transactions to execute on distinct processors simultaneously without waiting in queues.

---

#### 2. Response Time (Latency)
- **Definition:** The total time between when a user or client application submits a database request and when the final result is completely returned to the user.
- **Formula:**
  $$\text{Response Time} = \text{Time of Completion} - \text{Time of Submission}$$
- **Standard Unit:** **Milliseconds ($ms$)** or **Seconds ($s$)**.
- **Relationship with Throughput:** 
  - In a lightly loaded system, response time is small. 
  - As arrival rates exceed system capacity, queues form, causing response time to skyrocket even if maximum throughput is reached.

---

#### 3. Speedup
- **Definition:** **Speedup** measures how much faster a database system can execute a **fixed-size task** when the number of processors (or system resources) is increased.
- **Mathematical Formula:**
  $$\text{Speedup } (S) = \frac{\text{Execution Time on a Single Processor } (T_1)}{\text{Execution Time on } N \text{ Parallel Processors } (T_N)}$$

```
Speedup ▲      / Ideal Linear (S = N)
        │     /
        │    /  .-' Actual Sublinear
        │   /.-' (Startup, skew,
        │  /.'    & contention)
        └───────────────────► CPUs (N)
```

#### Linear vs. Sublinear Speedup:
- **Linear Speedup (Ideal):** Doubling the number of processors cuts execution time by exactly half ($S = N$). If a query takes 100 seconds on 1 CPU, it takes 10 seconds on 10 CPUs.
- **Sublinear Speedup (Actual):** In practice, speedup is always less than linear due to **3 Critical Bottlenecks**:
  1. **Startup Overhead:** Time required to initialize processes, allocate memory, distribute query plans, and coordinate processors.
  2. **Interference Overhead:** Processors competing for shared resources (bus, network, lock table, disks) create contention delays.
  3. **Data Skew:** Data is not partitioned equally among processors. One processor receives a larger partition (the bottleneck) and all other processors must idle while waiting for it to finish.

---

#### 4. Scaleup
- **Definition:** **Scaleup** measures the ability of a database system to maintain the **same execution time** when both the **workload size (data volume/transactions)** and the **system resources (hardware processors)** are increased by the **same factor**.
- **Mathematical Formula:**
  $$\text{Scaleup} = \frac{\text{Execution Time for Small Workload on 1 Processor } (T_1)}{\text{Execution Time for } N\text{-times Larger Workload on } N \text{ Processors } (T_N)}$$

```
Scaleup ▲  Ideal Linear (Scaleup = 1.0)
    1.0 ├─────────────────────────────
        │        .-' Actual Sublinear
        │     .-'   (Degrades with
        │  .-'       comm. overhead)
        └───────────────────► Scale (N)
```

#### Linear vs. Sublinear Scaleup:
- **Linear (Ideal) Scaleup:** The system maintains a constant execution time ($\text{Scaleup} = 1.0$). If 1 CPU processes 1,000 transactions in 10 seconds, 10 CPUs process 10,000 transactions in the exact same 10 seconds.
- **Sublinear (Actual) Scaleup:** Execution time slightly increases because coordinating a larger cluster incurs communication, distributed locking, and synchronization overheads.

---

#### Summary Comparison: Speedup vs. Scaleup

| Speedup | Scaleup |
| :--- | :--- |
| 1. Answers the question: *"How much faster can we run the same job?"* | 1. Answers the question: *"Can we handle proportionally more work in the same time?"* |
| 2. Workload size remains **fixed** (same dataset/query size). | 2. Workload size **grows** proportionally with hardware ($N \times \text{Workload}$). |
| 3. Hardware resources are **increased** ($N \times \text{Processors}$) for a fixed problem. | 3. Hardware resources are **increased** ($N \times \text{Processors}$) alongside data growth. |
| 4. Ideal goal is **$\text{Speedup} = N$** (execution speed increases linearly). | 4. Ideal goal is **$\text{Scaleup} = 1.0$** (response time remains constant). |
| 5. Formula: $\text{Speedup} = \frac{T_1}{T_N}$ | 5. Formula: $\text{Scaleup} = \frac{T_1}{T_N \text{ (scaled)}}$ |
| 6. Primarily applied to heavy analytical batch queries, reporting, and sorting. | 6. Primarily applied to transaction processing (OLTP) and growing multi-user databases. |


---

### 2.1.4 Solved Numerical & Analytical Problems (Speedup, Scaleup, Throughput)

### 🧮 Problem 1: Speedup Calculation
**Problem Statement:**
A large database aggregation query takes **120 seconds** to complete on a single-processor system. When executed on a parallel database system with **16 processors**, the same query finishes in **10 seconds**.
1. Calculate the Speedup factor ($S$).
2. Determine whether the system exhibits ideal linear speedup or sublinear speedup.

#### Step-by-Step Solution:
1. **Given Data:**
   - Time on 1 processor ($T_1$) = $120\text{ s}$
   - Time on 16 processors ($T_{16}$) = $10\text{ s}$
   - Number of processors ($N$) = $16$
2. **Formula:**
   $$\text{Speedup } (S) = \frac{T_1}{T_N} = \frac{120}{10} = 12$$
3. **Analysis:**
   - Ideal linear speedup for 16 processors would be $S = 16$.
   - Here, $S = 12 < 16$.
   - **Conclusion:** The system exhibits **sublinear speedup** due to parallel overheads (startup overhead, bus contention, and data skew).

---

### 🧮 Problem 2: Throughput Calculation
**Problem Statement:**
A banking database executes **15,000 transactions** during a **5-minute** test period. Calculate the system throughput in Transactions Per Second ($TPS$).

#### Step-by-Step Solution:
1. **Given Data:**
   - Total transactions = $15,000$
   - Total time = $5\text{ minutes} = 5 \times 60 = 300\text{ seconds}$
2. **Formula:**
   $$\text{Throughput} = \frac{\text{Total Transactions}}{\text{Total Time in Seconds}} = \frac{15,000}{300} = 50\text{ TPS}$$
3. **Conclusion:** System throughput is **$50\text{ TPS}$**.

---

### 🧮 Problem 3: Scaleup Evaluation
**Problem Statement:**
A single-processor database takes **25 seconds** to process 5,000 transactions. When the workload is scaled up to 40,000 transactions and the system is upgraded to an 8-processor cluster, the execution time is recorded as **28 seconds**. Calculate the Scaleup.

#### Step-by-Step Solution:
1. **Given Data:**
   - Base time on 1 processor ($T_1$) = $25\text{ s}$
   - Scaled workload time on 8 processors ($T_8$) = $28\text{ s}$
2. **Formula:**
   $$\text{Scaleup} = \frac{T_1}{T_N} = \frac{25}{28} \approx 0.8928 \quad (89.28\%)$$
3. **Conclusion:**
   - The ideal scaleup is $1.0$ ($100\%$).
   - The system achieves **$0.893$ scaleup**, representing a small $10.7\%$ performance loss caused by distributed coordination and network message overhead.

## 2.2 Introduction to distributed database, Types of Distributed Database Systems, Benefits of distributed database system, Advantages and Disadvantages of Distributed Database

### 2.2.1 Introduction to Distributed Database Systems (DDBMS)

> [!note] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Winter 2025 Q4(e) [4 Marks]:** *Draw and explain distributed database system architecture.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q4(e) [4 Marks]
> **Distributed Database System Architecture (4 Marks):**
> 
> **1. Minimal Exam-Ready Architecture Diagram (1.5 Marks):**
> ```text
>        +-----------------------+           +-----------------------+
>        |     SITE 1 (Pune)     |           |    SITE 2 (Mumbai)    |
>        |  +-----------------+  |           |  +-----------------+  |
>        |  | App / Users     |  |           |  | App / Users     |  |
>        |  +--------+--------+  |           |  +--------+--------+  |
>        |           |           |           |           |           |
>        |  +--------v--------+  |           |  +--------v--------+  |
>        |  | Local DBMS (1)  |  |           |  | Local DBMS (2)  |  |
>        |  +--------+--------+  |           |  +--------+--------+  |
>        |           |           |           |           |           |
>        |      [( DB 1 )]       |           |      [( DB 2 )]       |
>        +-----------+-----------+           +-----------+-----------+
>                    │                                   │
>                    │    ┌─────────────────────────┐    │
>                    └───►│  COMMUNICATION NETWORK  │◄───┘
>                    ┌───►│    (WAN / High-Speed)   │◄───┐
>                    │    └─────────────────────────┘    │
>                    │                                   │
>        +-----------+-----------+           +-----------+-----------+
>        |    SITE 3 (Nagpur)    |           |    SITE 4 (Nashik)    |
>        |  +-----------------+  |           |  +-----------------+  |
>        |  | App / Users     |  |           |  | App / Users     |  |
>        |  +--------+--------+  |           |  +--------+--------+  |
>        |           |           |           |           |           |
>        |  +--------v--------+  |           |  +--------v--------+  |
>        |  | Local DBMS (3)  |  |           |  | Local DBMS (4)  |  |
>        |  +--------+--------+  |           |  +--------+--------+  |
>        |           |           |           |           |           |
>        |      [( DB 3 )]       |           |      [( DB 4 )]       |
>        +-----------------------+           +-----------------------+
> ```
> 
> **2. Explanation of Core Architectural Components (2.5 Marks):**
> - **Local DBMS (LDBMS):** Autonomous database software running at each regional site that controls and queries the local database.
> - **Local Databases (DB 1 to DB 4):** Physical storage containing fragments or replicas of the distributed data at each geographical location.
> - **Global Transaction Manager (GTM):** Coordinates transactions accessing data across multiple sites; guarantees global ACID properties using the Two-Phase Commit (2PC) protocol.
> - **Communication Network:** High-speed network infrastructure (LAN, WAN, Internet) transmitting queries, sub-transactions, and data between remote sites.
> 
> **3. Four Foundational Characteristics (Extra Backup Points):**
> - *Local Autonomy:* Each regional site processes local transactions independently.
> - *Location Transparency:* Users query data without needing to know which physical site stores the records.
> - *High Reliability & Availability:* If one site crashes, remaining sites continue serving requests.
> - *Modular Scalability:* New sites can be added smoothly without system-wide downtime.

#### What is a Distributed Database?
A **Distributed Database System (DDBMS)** consists of multiple, logically interrelated databases distributed across physically separated geographical sites, connected to one another by a computer communication network (LAN or WAN).
To the end-user, the distributed database appears as a **single, unified database** (transparency).

```mermaid
flowchart TD
    DBMS1["Local DBMS 1"] --> DB1[("💽 DB Mumbai")]
    DB1 --> WAN["🌐 Communication Network (WAN / Internet)"]
    DBMS2["Local DBMS 2"] --> DB2[("💽 DB Pune")]
    DB2 --> WAN
    DBMS3["Local DBMS 3"] --> DB3[("💽 DB Nagpur")]
    DB3 --> WAN
```

#### Key Architectural Characteristics of DDBMS
1. **Geographic Distribution:** Sites are located in different rooms, buildings, cities, or countries.
2. **Local Autonomy:** Each local site retains the independence to execute local transactions without depending on remote sites.
3. **Logical Integration:** Despite physical separation, all data is tied together by a unified global conceptual schema.

---

### 2.2.2 Types of Distributed Database Systems

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (Types of Distributed DB — HIGH RISK Exam Target)
> - **Examiner Angles:** Differentiate between Homogeneous and Heterogeneous Distributed Database Systems (4 Marks).
> - **Must-Know Items:** Homogeneous (same DBMS, unified catalog, easy optimization); Heterogeneous (different DBMS, requires **Gateways / Wrappers**, complex query translation).


> [!success] 📝 Exam-Ready Model Answer: Core Syllabus Target [4 Marks]
> **Difference between Homogeneous and Heterogeneous DDBMS (4 Marks):**
> 
> *Write any 4 to 6 points in the exam:*
> 
> | Homogeneous DDBMS | Heterogeneous DDBMS |
> | :--- | :--- |
> | 1. Uses the **exact same DBMS software** and version across all physical sites (e.g., all Oracle). | 1. Uses **different DBMS software** across different sites (e.g., Oracle, MySQL, SQL Server). |
> | 2. Runs on **identical operating systems** across all sites (e.g., all Linux). | 2. Can run on **different operating systems** across sites (e.g., Linux, Windows, Unix). |
> | 3. Features a **single unified global schema** with consistent data types and constraints. | 3. Features **different schemas and data models**; requires schema mapping and translation. |
> | 4. **Simple Query Processing:** Identical SQL dialect; query optimizer easily splits queries. | 4. **Complex Query Processing:** Requires **Gateways / Wrappers** to translate SQL dialects. |
> | 5. **Lower Implementation Cost:** Straightforward to configure, manage, and administer. | 5. **Higher Implementation Cost:** Requires costly middleware and complex custom integration. |
> | 6. **Low Local Autonomy:** Sites cooperate closely under centralized database policies. | 6. **High Local Autonomy:** Individual sites retain their local administration and security policies. |
> | 7. Typical for a single enterprise opening new branch offices with unified IT. | 7. Typical for corporate mergers and acquisitions combining independent legacy databases. |
> 
> **Extra Backup Points:**
> - In Heterogeneous DDBMS, **Gateways** provide a translation layer converting SQL statements from the global format to each site's local dialect.

Distributed databases are classified based on the uniformity of their underlying software into two types:
1. **Homogeneous Distributed Database Systems**
2. **Heterogeneous Distributed Database Systems**

---

#### Homogeneous Distributed Database Systems
In a **Homogeneous** distributed database system, **all sites utilize the exact same DBMS software**, the same relational data model, and identical underlying operating systems.
- **Key Characteristics:**
  - Sites are aware of each other and cooperate closely.
  - A single global data dictionary is maintained.
  - Query optimization is straightforward because all nodes speak identical SQL dialects and have identical cost structures.
- **Example:** A bank using Oracle Database 19c Enterprise Edition across branches in Mumbai, Delhi, and Bangalore.

---

#### Heterogeneous Distributed Database Systems
In a **Heterogeneous** distributed database system, **different sites use different DBMS software** (e.g., Oracle at Site 1, Microsoft SQL Server at Site 2, and PostgreSQL at Site 3), different query languages, and even different operating systems (Linux vs. Windows).
- **Key Characteristics:**
  - Sites are often brought together through enterprise corporate mergers or acquisitions.
  - Requires **Gateways / Middleware / Wrappers** to translate SQL dialects and data types between different vendor engines.
  - Distributed query optimization and multi-site transaction commit are highly complex.
- **Example:** A healthcare conglomerate where hospital branches run different legacy database software unified via an enterprise data gateway.

---

#### Homogeneous vs. Heterogeneous Comparison Table

| Homogeneous DDBMS | Heterogeneous DDBMS |
| :--- | :--- |
| 1. DBMS software is **identical at all sites** (e.g., all Oracle). | 1. DBMS software is **different across sites** (e.g., Oracle + MySQL + SQL Server). |
| 2. Uses a uniform data model across all nodes (typically all Relational). | 2. Data models can vary across nodes (Relational, Object-Oriented, Legacy). |
| 3. Runs on uniform or compatible operating systems. | 3. Frequently runs on different operating systems (Linux, Windows, Unix). |
| 4. Designed intentionally top-down from scratch. | 4. Integrated bottom-up from existing independent legacy systems. |
| 5. No translation layer is required because query dialects are identical. | 5. **Requires Gateways / Wrappers** to translate schemas and query dialects. |
| 6. Global query optimization is highly optimized and easy to coordinate. | 6. Global query optimization is difficult due to incompatible query cost models. |

---

### 2.2.3 Benefits of Distributed Database Systems

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q1(b) [2 Marks]:** *State any two benefits of a Distributed Database System.*
> - **Winter 2025 Q1(b) [2 Marks]:** *Write any two benefits of distributed database system.*
> - **Winter 2025 Q2(a) [4 Marks]:** *Describe the benefits of distributed database system.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(b) / Winter 2025 Q1(b) [2 Marks]
> **Benefits of Distributed Database System (2 Marks):**
> 
> 1. **High Availability & Reliability (1 Mark):** If one physical site crashes or a communication line fails, the remaining sites stay online and continue serving user requests without total system shutdown.
> 2. **Local Autonomy (1 Mark):** Each regional department or branch has independent administrative control over its local data and can enforce local access policies.
> 3. *(Extra Backup Point)* **Improved Query Performance:** Queries accessing local data are processed directly on local disks, eliminating network latency.

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q2(a) [4 Marks]
> **Benefits of Distributed Database System (4 Marks):**
> 
> *Explain any 4 to 6 benefits in the exam (1 Mark each):*
> 
> 1. **Local Autonomy:**
>    - Each local site maintains ownership and control over its own data. Local transactions are processed locally without requiring permissions from a central headquarters.
> 2. **High Availability and Fault Tolerance:**
>    - Because data can be replicated across multiple geographic sites, a failure at Site A does not disable the entire database. Sites B and C continue serving queries seamlessly.
> 3. **Improved Performance & Fast Query Response:**
>    - Data is stored physically close to the users who access it most frequently. Local queries run at high bus speeds without traversing slow wide-area network (WAN) links.
> 4. **Modular and Incremental Scalability:**
>    - When an organization expands to a new city, a new database server node can be added to the network easily without shutting down or reconfiguring existing sites.
> 5. **Data Shareability & Global Accessibility:**
>    - Geographically separated branches can share data securely across the corporate network while maintaining local data protection rules.
> 6. **Reduced Network Communication Costs:**
>    - Since approximately 80% of transactions in typical enterprises access purely local data, network bandwidth usage is kept to a minimum.
> 
> **Real-World Example (Extra Backup Point):**
> - In a national banking network (e.g., SBI), local branches manage customer account records locally for rapid daily transactions, but inter-branch fund transfers communicate across the distributed network.

---

### 2.2.4 Advantages and Disadvantages of Distributed Databases

> [!important] 🎯 MSBTE PYQ Reference — High Weightage Question
> - **Summer 2026 Q6(c) [6 Marks]:** *Discuss advantages and disadvantages of distributed Database Systems. (Any three points)*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q6(c) [6 Marks]
> **Advantages and Disadvantages of Distributed Database Systems (6 Marks):**
> 
> **1. Advantages of Distributed Database Systems (3 Marks - Explain any 3-4):**
> 1. **Local Autonomy:** Regional sites control their own database administration, security, and local operations without central dependency.
> 2. **High Reliability & Availability:** The database survives hardware or network link failures at individual sites through data replication.
> 3. **Fast Query Response:** Local data access eliminates long-distance network latency, speeding up routine transactions.
> 4. **Cost-Effective Modular Growth:** Expanding capacity involves adding low-cost commodity servers at new sites rather than purchasing expensive mainframe upgrades.
> 
> **2. Disadvantages of Distributed Database Systems (3 Marks - Explain any 3-4):**
> 1. **Complex Concurrency Control & Deadlocks:** Coordinating locks across multiple remote sites is difficult and introduces network communication overhead.
> 2. **Higher Software Cost & Complexity:** Distributed DBMS software requires sophisticated distributed query optimizers, directory managers, and skilled administrators.
> 3. **Network Security Vulnerabilities:** Transmitting sensitive data across public or wide-area networks exposes the system to eavesdropping and requires strong encryption and firewalls.
> 4. **Data Integrity & 2PC Overhead:** Enforcing global integrity constraints and running atomic commit protocols (Two-Phase Commit) causes performance delays.
> 5. **The 2PC Blocking Problem:** If the coordinator site crashes during a transaction, participating sites remain locked waiting for the decision.
> 
> **3. Summary Comparison Table (Extra Safety Points):**
> 
> | Advantages | Disadvantages |
> | :--- | :--- |
> | • Local Autonomy & Departmental Control | • Complex Concurrency & Deadlock Detection |
> | • High Availability & Fault Tolerance | • High Software & Administration Costs |
> | • Fast Local Query Execution | • Network Latency & Security Risks |
> | • Modular, Low-Cost Scalability | • Two-Phase Commit (2PC) Blocking Overhead |

| Advantages | Disadvantages |
| :--- | :--- |
| **High Availability:** Failure of one site does not bring down the remaining operational sites. | **High Software Complexity:** Concurrency control, deadlocks, and recovery across networks require sophisticated protocols. |
| **Fast Local Response Time:** Most queries access data stored directly at the local site. | **Network Latency & Reliability Issues:** Distributed operations depend on communication link stability and bandwidth. |
| **Data Security Tailoring:** Sensitive branch data can be restricted to local machines with tailored security. | **Security Vulnerability:** Distributed communication channels are susceptible to network snooping and unauthorized intercept. |
| **Reflects Organizational Structure:** Naturally models real-world decentralized corporations. | **Complex Integrity Maintenance:** Enforcing referential integrity constraints across distant sites incurs heavy message overhead. |

---

### 2.2.5 Parallel Database vs. Distributed Database (Core MSBTE Difference)

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Winter 2025 Q6(b) [6 Marks]:** *Compare between parallel and distributed database. (Any six points)*
> - **Summer 2026 Q2(b) [4 Marks]:** *Compare parallel Database and Distributed Database. (Any four points)*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q2(b) [4 Marks] / Winter 2025 Q6(b) [6 Marks]
> **Difference between Parallel Database and Distributed Database (4M / 6M):**
> 
> *Write any 4 to 6 points for 4 Marks, or all points for 6 Marks:*
> 
> | Parallel Database System | Distributed Database System |
> | :--- | :--- |
> | 1. Primary objective is to maximize **processing speed, throughput**, and query performance. | 1. Primary objective is to maximize **data availability, reliability**, and local autonomy. |
> | 2. Processors and disks are located in **one room / single data center**. | 2. Database nodes are **geographically dispersed** across cities, regions, or countries. |
> | 3. Connected via high-speed internal bus, crossbar switch, or SAN (**near-zero latency**). | 3. Connected via standard computer networks: LAN, WAN, or Internet (**noticeable latency**). |
> | 4. **Tightly Coupled:** Processors work closely under one unified system image. | 4. **Loosely Coupled:** Each site is a complete autonomous computer system. |
> | 5. Runs under a single unified operating system or clustered OS environment. | 5. Each site runs its own independent local operating system. |
> | 6. Data is partitioned purely to divide query execution workload (hash/range). | 6. Data is fragmented and replicated to place data close to regional users. |
> | 7. Bus or switch failure can halt the entire parallel cluster. | 7. If one geographic site goes down, remaining sites continue working seamlessly. |
> | 8. Examples: Teradata, Oracle Exadata, Snowflake, Google BigQuery. | 8. Examples: Banking ATM networks (e.g., SBI), Global Airline Reservation Systems. |
> 
> **Minimal Architecture Flow (Extra Backup Points):**
> - *Parallel:* `[CPU 1] [CPU 2] [CPU 3] <== High-Speed Internal Bus ==> [Shared Disks]`
> - *Distributed:* `[Site 1: Local DB] <== LAN / WAN / Internet ==> [Site 2: Local DB]`

| Parallel Database System | Distributed Database System |
| :--- | :--- |
| 1. Processors and disks are located in **close physical proximity** (same room/cabinet). | 1. Sites are **geographically dispersed** across different cities, countries, or buildings. |
| 2. Connected via high-speed proprietary **bus, switch fabric, or backplane** (InfiniBand/SAN). | 2. Connected via **telecommunication networks** (LAN, WAN, Internet). |
| 3. **Negligible communication latency (nanoseconds)** and very high bandwidth. | 3. **Significant communication latency (milliseconds to seconds)** and variable bandwidth. |
| 4. **Performance & Scalability** (speeding up query execution and handling massive throughput). | 4. **Local Autonomy & Availability** (sharing data across distant branches). |
| 5. Usually controlled by a single unified OS or tightly coupled cluster OS. | 5. Each site runs its own autonomous local operating system. |
| 6. Features **tightly coupled** data access across processors. | 6. Features **loosely coupled** data access; local sites own their data. |

---

## 2.3 Transaction Processing in Parallel and Distributed Database Systems

> [!note] 🎯 MSBTE PYQ — Tier 2 (Parallel Transaction Processing | Recurrence: 1/2 Papers [S26])
> - **Examiner Angles:** Explain transaction processing in parallel databases; differentiate between Inter-query and Intra-query parallelism (4–6 Marks).
> - **Must-Know Items:** Inter-query = multiple concurrent transactions on separate processors, maximizes **Throughput (TPS)**, ideal for **OLTP**; Intra-query = single query decomposed across processors, minimizes **Response Time**, ideal for **OLAP**; Intra-operation vs Inter-operation parallelism.

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (Distributed Transaction Processing & 2PC — HIGH RISK Exam Target)
> - **Examiner Angles:** Explain Local vs. Distributed Transactions; Explain Two-Phase Commit (2PC) Protocol with a diagram (Phase 1 Prepare, Phase 2 Commit).
> - **Must-Know Items:** Local vs. Global transaction definitions; 2PC Coordinator role; Voting phase (`PREPARE`, `VOTE_COMMIT`, `VOTE_ABORT`); Decision phase (`GLOBAL_COMMIT`, `GLOBAL_ABORT`, `ACK`).

### 2.3.1 Transaction Processing in Parallel Databases (Inter-Query vs. Intra-Query Parallelism)

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Summer 2026 Q3(a) [4 Marks]:** *Explain transaction processing in a Parallel Database System.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q3(a) [4 Marks]
> **Transaction Processing in Parallel Database Systems (4 Marks):**
> 
> Parallel database systems speed up transaction execution by using multiple CPUs and disks simultaneously. Transaction processing is performed through two foundational mechanisms:
> 
> **1. Inter-Query Parallelism (2 Marks):**
> - **Concept:** Different, independent transactions execute concurrently on separate processors.
> - **Primary Goal:** Maximizes system **Throughput (Transactions Per Second / TPS)**.
> - **Application:** Best suited for **OLTP (Online Transaction Processing)** environments where many users perform small read/write queries (e.g., banking ATMs, retail billing).
> 
> **2. Intra-Query Parallelism (2 Marks):**
> - **Concept:** A single, large, long-running query is partitioned into multiple sub-operations that execute simultaneously across multiple processors.
> - **Primary Goal:** Minimizes individual query **Response Time (Latency)**.
> - **Application:** Best suited for **OLAP (Decision Support / Analytics)** with complex aggregations and joins.
> - **Two Forms (Extra Backup Points):**
>   - *Intra-Operation Parallelism:* The *same* operation (e.g., parallel sort or scan) runs on different processors.
>   - *Inter-Operation Parallelism:* *Different* operations in a query plan run concurrently (pipelining).
> 
> **3. Summary Comparison Table (Extra Safety Points):**
> 
> | Inter-Query Parallelism | Intra-Query Parallelism |
> | :--- | :--- |
> | 1. Executes **different independent transactions** concurrently across separate processors. | 1. Partitions a **single large query** into sub-operations executed across multiple processors. |
> | 2. Main objective is to maximize system **Throughput (TPS)**. | 2. Main objective is to minimize individual query **Response Time (Latency)**. |
> | 3. Best suited for **OLTP environments** (banking ATMs, retail checkout). | 3. Best suited for **OLAP environments** (decision support, data mining, complex joins). |

In parallel database systems, transaction processing is accelerated by executing database operations across multiple CPUs and disks simultaneously. Parallel transaction processing is categorized into two foundational execution models:
1. **Inter-Query Parallelism**
2. **Intra-Query Parallelism**

#### 1. Inter-Query Parallelism

#### Concept & Working:
In **Inter-Query Parallelism**, **different, independent transactions or queries execute concurrently on separate processors**.
- Each individual transaction runs on a single processor, but multiple transactions execute at the exact same instant across the processor cluster.
- **Primary Objective:** Maximize system **Throughput (Transactions Per Second / TPS)**.
- **Workload Suitability:** Ideal for **Online Transaction Processing (OLTP)** environments where large numbers of users execute small, quick read/write transactions simultaneously (e.g., ATM withdrawals, online banking transfers, point-of-sale retail billing).
- **Execution Across Architectures:**
  - In *Shared Memory* and *Shared Disk* systems, the operating system and DBMS simply dispatch different incoming transaction threads to idle processors.
  - In *Shared Nothing* systems, transactions accessing data stored on a single node are dispatched directly to that local node. Transactions touching multiple nodes require distributed lock coordination.

#### 2. Intra-Query Parallelism

#### Concept & Working:
In **Intra-Query Parallelism**, a **single, complex, long-running query is partitioned into multiple sub-operations that execute simultaneously across multiple processors**.
- Rather than waiting for one processor to scan a 100-million-row table, 10 processors scan 10 million rows each in parallel, and their partial results are merged.
- **Primary Objective:** Minimize individual query **Response Time (Latency)**.
- **Workload Suitability:** Essential for **Decision Support Systems (DSS)**, **Data Warehousing**, and **OLAP** reporting environments where complex aggregations, multi-table joins, and sorting operations must run over massive datasets.

#### The Two Forms of Intra-Query Parallelism:
1. **Intra-Operation Parallelism (Partitioned Parallelism):**
   - The *same relational database operation* (e.g., `SELECT`, `JOIN`, `SORT`, `GROUP BY`) is partitioned and executed concurrently on multiple processors across disjoint horizontal partitions of data.
   - *Example:* In a parallel sort of 1 crore records, each of 4 processors sorts 25 lakh records independently, followed by a final merge phase.
2. **Inter-Operation Parallelism (Pipelined & Independent Parallelism):**
   - *Different relational operations within the same query tree* execute concurrently.
   - **Pipelined Parallelism:** The output tuples generated by one operator (e.g., a join) are streamed immediately as input into the next operator (e.g., a sort or aggregate) without waiting to write intermediate results to disk.
   - **Independent Parallelism:** Operations in independent branches of a query execution tree (e.g., joining Table $A$ with $B$ while concurrently joining Table $C$ with $D$) execute at the same time.

---

#### Comprehensive Comparison: Inter-Query vs. Intra-Query Parallelism

| Inter-Query Parallelism | Intra-Query Parallelism |
| :--- | :--- |
| 1. **Multiple transactions** execute concurrently on different CPUs. | 1. A **single query** is broken into sub-tasks running across multiple CPUs. |
| 2. Maximize system **Throughput (TPS)**. | 2. Minimize query **Response Time (Latency)**. |
| 3. **OLTP (Online Transaction Processing)** (Banking, E-commerce cart, Ticket booking). | 3. **OLAP / Decision Support Systems** (Data Warehousing, Annual sales reports). |
| 4. Simple, short, lightweight read/write transactions. | 4. Highly complex, long-running batch queries with heavy joins and aggregates. |
| 5. **Lower complexity:** Standard multi-threaded scheduling on available processors. | 5. **High complexity:** Query optimizer must parallelize query trees and merge streams. |
| 6. Single-tier concurrent transaction dispatch. | 6. Divided into **Intra-Operation Parallelism** and **Inter-Operation Parallelism**. |

---

### 2.3.2 Local vs. Distributed Transactions
- **Local Transaction:** A transaction that accesses and modifies data items stored **exclusively at the local site** where the transaction was initiated.
- **Distributed Transaction:** A transaction that accesses or modifies data items stored across **two or more physically separated sites**.

### 2.3.3 The Distributed Commit Problem
In a distributed database, a transaction may update accounts at Site 1 (Mumbai) and Site 2 (Pune). 
To preserve the **Atomicity** property of transactions:
- Either **both** sites must commit their updates permanently,
- Or **both** sites must abort and rollback all changes.
If Mumbai commits but Pune crashes and aborts, the database becomes corrupt. 
The standard protocol used to solve this is the **Two-Phase Commit (2PC) Protocol**.

---

### 2.3.4 The Two-Phase Commit Protocol (2PC)

The **Two-Phase Commit (2PC)** protocol is a distributed consensus algorithm coordinated by a **Transaction Coordinator** site communicating with multiple **Participant** sites.

```
COORDINATOR              PARTICIPANTS
     │                         │
     ├─── Phase 1: PREPARE ───►│
     │◄── Phase 1: VOTES ──────┤
     │                         │
[All Vote YES?]                │
     ├─── Phase 2: COMMIT ────►│
     │◄── Phase 2: ACK ────────┤
     ▼                         ▼
```

#### Step-by-Step 2PC Walkthrough:
1. **Phase 1 — Voting Phase (Prepare):**
   - Coordinator writes `<Prepare T>` to its log and sends `PREPARE T` to all participating sites.
   - Each site checks if it can commit locally: if yes, forces `<Ready T>` to disk log and replies `VOTE_COMMIT`; if no, writes `<Abort T>` and replies `VOTE_ABORT`.
2. **Phase 2 — Decision Phase (Commit / Abort):**
   - **Global Commit:** If **ALL** participants reply `VOTE_COMMIT`, Coordinator logs `<Commit T>` and broadcasts `GLOBAL_COMMIT`. Participants commit and send `ACK`.
   - **Global Abort:** If **ANY** participant replies `VOTE_ABORT` (or times out), Coordinator logs `<Abort T>` and broadcasts `GLOBAL_ABORT`. All sites roll back.

> [!success] 📝 Exam-Ready Model Answer: Core Syllabus Target [4 Marks / 6 Marks]
> **Two-Phase Commit (2PC) Protocol in Distributed Database Systems (4M / 6M):**
> 
> **1. Core Objective (1 Mark):**
> - Guarantees **Atomicity** in distributed databases: ensures that a distributed transaction either **commits at all participant sites** or **aborts at all participant sites**.
> 
> **2. The Two Protocol Phases (2.5 Marks):**
> - **Phase 1: Prepare Phase (Voting Phase):**
>   1. The **Coordinator** sends a `PREPARE` message to all participant sites.
>   2. Each participant checks its local transaction status.
>   3. If able to commit locally, it writes `READY` to its log and replies `VOTE_COMMIT`.
>   4. If unable to commit, it writes `ABORT` to its log and replies `VOTE_ABORT`.
> - **Phase 2: Commit / Abort Phase (Decision Phase):**
>   1. If **ALL** participants vote `VOTE_COMMIT`, Coordinator writes `GLOBAL_COMMIT` to log and sends `COMMIT` message to all participants.
>   2. If **ANY** participant votes `VOTE_ABORT` (or times out), Coordinator writes `GLOBAL_ABORT` and sends `ABORT` message to all participants.
>   3. Participants execute the decision, write final status to log, release locks, and reply with an `ACK` (Acknowledgment).
> 
> **3. Minimal Text Sequence Flow (1 Mark):**
> ```text
>   Coordinator                           Participant Sites
>        | -------- 1. PREPARE --------------> |
>        | <------- 2. VOTE_COMMIT / ABORT --- |
>        |                                     |
>        | [ Decision: Global Commit / Abort ] |
>        |                                     |
>        | -------- 3. COMMIT / ABORT -------> |
>        | <------- 4. ACKNOWLEDGMENT -------- |
> ```
> 
> **4. Failure Handling & Limitations (Extra Backup Points):**
> - *Coordinator Crash (The Blocking Problem):* If the coordinator fails after participants vote `COMMIT`, participants must remain blocked waiting for the decision.
> - *Participant Crash:* If a participant fails before voting, coordinator assumes timeout and safely issues `GLOBAL_ABORT`.
> - *Log Records Written:* Coordinator writes `PREPARE`, `GLOBAL_COMMIT`/`GLOBAL_ABORT`, and `END`. Participants write `READY`, `COMMIT`/`ABORT`.



---

## 🔗 Vault Navigation & Related Notes
- 📊 **PYQ Master Blueprint:** [[MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|Past Papers Analysis & Master Blueprint]]
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 1 - Database System Architecture|Unit I: Database System Architecture]]
- ➡️ **Next Unit:** [[Unit 3 - Object Based Database and XML|Unit III: Object Based Database & XML]]
- 📝 **Exam Question Bank:** [[MSBTE Important Question Bank & Model Answers#⚡ Unit II: Parallel and Distributed Database System (12 Marks)|Unit II Model Answers]]
- 🧮 **Formula & Numerical Problem Solver:** [[MSBTE Formula & Numerical Problem Solver#1. Unit II: Parallel Database Performance Formulas|Unit II Performance Formulas]]
- 📅 **Study Schedule:** [[Schedule for W26]]
