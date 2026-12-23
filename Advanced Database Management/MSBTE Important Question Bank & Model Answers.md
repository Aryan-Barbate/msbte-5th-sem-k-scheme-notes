---
title: "MSBTE Important Question Bank & Model Answers"
course_code: "315324"
subject: "Advanced Database Management (ADMS)"
semester: "5th Semester (Information Technology / Computer Engineering)"
k_scheme: true
total_marks: 70
tags:
  - msbte
  - adms
  - question-bank
  - model-answers
  - exam-prep
  - k-scheme
---

# 📝 MSBTE Important Question Bank & Model Answers

> [!abstract] Exam Preparation Hub (With Extra Safety Points)
> This question bank contains high-probability MSBTE Board Examination questions organized by Unit and Mark Weightage.
> 
> **Key Exam Features:**
> - Written in **simple, student-friendly English** that is easy to understand and memorize.
> - **Extra Backup Points for 4-Mark & 6-Mark Questions:** We provide **6–8 points for 4-mark questions** and **8–10 points for 6-mark questions** so that if you forget 1 or 2 points during the exam, you still have plenty of backup points to score full marks!
> - Essential examiner keywords are highlighted in **bold**.
> - Includes clean, pencil-drawable diagrams and structured comparison tables.
> 
> - **Related Vault Notes:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 1 - Database System Architecture|Unit 1 (10M)]], [[Unit 2 - Parallel and Distributed Database System|Unit 2 (12M)]], [[Unit 3 - Object Based Database and XML|Unit 3 (18M)]], [[Unit 4 - NoSQL and MongoDB|Unit 4 (18M)]], [[Unit 5 - Data Mining and Warehousing|Unit 5 (12M)]], [[MSBTE Formula & Numerical Problem Solver|Formula Solver]], [[MongoDB Commands & Practical Reference|MongoDB Practical Reference]], [[Advanced Database Management/References/PYQ/MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|PYQ Master Blueprint]].

---

## 🏛️ Unit I: Database System Architecture (10 Marks)

> 🔗 **Detailed Unit Notes:** [[Unit 1 - Database System Architecture]]

### Unit I: 2-Mark Short Questions

#### Q1.1: Define Concurrency Control. State why it is required. `[Tier 1 - Recurring Core Concept]`
- **Definition (1 Mark):**
  - **Concurrency Control** is the mechanism in a DBMS that manages multiple transactions running at the same time so they do not interfere with each other.
- **Why it is Required (1 Mark - Any two points):**
  1. To maintain **database consistency** and protect **ACID properties**.
  2. To prevent concurrency problems like **Lost Updates** and **Dirty Reads**.
  3. To allow multiple users to access the database at the same time without data corruption.

#### Q1.2: State the difference between Shared Lock ($S$) and Exclusive Lock ($X$). `[Tier 1 - W25 Q1(a)]`

| Shared Lock ($S$) | Exclusive Lock ($X$) |
| :--- | :--- |
| 1. Used for **Reading data only**. | 1. Used for **Writing / Modifying** (and reading) data. |
| 2. Multiple transactions can hold $S$-lock on the same data item at the same time. | 2. Only **one** transaction can hold an $X$-lock at any time. |
| 3. Compatible with other Shared ($S$) locks; incompatible with $X$-locks. | 3. Incompatible with **both** Shared ($S$) and Exclusive ($X$) locks. |
| 4. Requested using command **`lock-S(Q)`**. | 4. Requested using command **`lock-X(Q)`**. |

*(Any two points for 2 Marks; four points for complete 2 Marks)*

#### Q1.3: State the two phases of Two-Phase Locking (2PL) Protocol. `[Tier 1 - 2/2 Papers: W25 Q1(a), S26 Q1(a)]`
1. **Growing Phase (1 Mark):**
   - The transaction can **only acquire (get) locks**, but cannot release any lock.
2. **Shrinking Phase (1 Mark):**
   - The transaction can **only release locks**, but cannot acquire any new lock.
- *Key Exam Term:* The point where a transaction holds the maximum number of locks is called the **Lock Point**.

#### Q1.3b: Define Two-Tier and Three-Tier Client-Server Models. `[Tier 2 - S26 Q1(b)]`
- **Two-Tier Client-Server Model (1 Mark):**
  - The client machine runs both the user interface and business logic (**Fat Client**), and connects directly to the database server using **ODBC / JDBC**.
- **Three-Tier Client-Server Model (1 Mark):**
  - The application is divided into three separate layers:
    1. **Client Tier (Thin Client):** Web browser or lightweight UI.
    2. **Application Server Tier:** Runs the business logic and rules.
    3. **Database Server Tier:** Stores and manages the database.

---

### Unit I: 4-Mark & 6-Mark Long Questions (With Extra Backup Points)

#### Q1.4: Explain Two-Phase Locking (2PL) Protocol with a diagram. `[Tier 1 - 2/2 Papers: W25 Q2(a), S26 Q1(a)]`

**1. Concept & Definition:**
- **Two-Phase Locking (2PL)** is a concurrency control protocol that guarantees **conflict serializability** by dividing transaction locking operations into two distinct, sequential phases.

**2. The Two Phases Explained:**
- **Growing Phase (Expanding Phase):** The transaction acquires all the locks it needs ($S$ or $X$). **No lock can be released** during this phase.
- **Lock Point:** The exact instant when the transaction acquires its final lock (maximum locks held). The order of Lock Points determines the serializability order of concurrent transactions.
- **Shrinking Phase (Contracting Phase):** The transaction releases locks one by one. Once shrinking starts, **no new lock can be acquired**.

**3. Neat Exam Diagram:**
```text
Locks ▲             [ Lock Point ]
Held  │                   /      │    GROWING       /  \      SHRINKING
      │     PHASE       /    \       PHASE
      │ (Only Acquire) /      \  (Only Release)
      └───────────────┴────────┴───────────────► Time
```

**4. Example Schedule:**
- Valid 2PL Schedule:
  - `lock-S(A)` $
ightarrow$ `lock-X(B)` $
ightarrow$ **[Lock Point]** $
ightarrow$ `unlock(A)` $
ightarrow$ `unlock(B)`.
  - Since all locks are acquired before the first unlock, this schedule strictly follows 2PL.

**5. Golden Rules of 2PL (Extra Backup Points):**
- *Rule 1:* Once an unlock operation is executed, no more lock operations are permitted.
- *Rule 2:* A transaction cannot read or write a data item without first acquiring the appropriate lock.
- *Rule 3:* Two transactions cannot hold conflicting locks ($X$ with $S$, or $X$ with $X$) on the same data item simultaneously.

**6. Advantages & Limitations (Extra Backup Points):**
- **Advantages:**
  - Guarantees **conflict serializability** (zero data corruption).
  - Eliminates concurrency anomalies like **Lost Updates** and **Inconsistent Analysis**.
- **Limitations:**
  - Basic 2PL does **not prevent deadlocks** (transactions can still enter cyclic wait states).
  - May lead to **cascading aborts** if a transaction aborts after releasing a lock (solved by **Strict 2PL**).

**7. Types of 2PL (Extra Bonus Points):**
- **Strict 2PL:** Holds all Exclusive ($X$) locks until the transaction commits or aborts (prevents cascading aborts).
- **Rigorous 2PL:** Holds **all** locks ($S$ and $X$) until transaction commits or aborts (easiest to implement in practice).

---

#### Q1.5: Differentiate between Transaction Server and Data Server Architecture. `[Tier 2 - W25 Q2(b), S26 Q4(a)]`

*(Write any 4–6 points in the exam; 9 points provided for safety)*

| Transaction Server (Query Server) | Data Server (Storage / Page Server) |
| :--- | :--- |
| 1. Operates on **Query Shipping**: The server executes the entire query. | 1. Operates on **Data Shipping**: The client executes the entire query locally. |
| 2. Transfers only **final result rows / tuples** across the network. | 2. Transfers **raw disk pages or blocks** (e.g., 4 KB / 8 KB) across the network. |
| 3. **Server CPU** performs all query parsing, optimization, and execution. | 3. **Client CPU** performs query parsing, optimization, and filtering in local RAM. |
| 4. Uses **Thin Clients** (minimal processing power and RAM required). | 4. Requires **Fat Clients** (powerful workstations with large RAM for caching). |
| 5. **Low Network Traffic:** Only filtered output rows travel over the network. | 5. **High Network Traffic:** Entire data pages travel, even if only one row is needed. |
| 6. Works efficiently over standard **LAN, WAN, and Internet** connections. | 6. Requires high-speed, dedicated local networks (**Gigabit LAN or SAN**). |
| 7. Concurrency is managed centrally by a single **Lock Manager on Server**. | 7. Concurrency requires complex distributed **Cache Coherency Protocols**. |
| 8. Also called **SQL Server** or Query Server model. | 8. Also called **Page Server** or Storage Server model. |
| 9. Ideal for enterprise web apps, Online Banking, and ERP systems. | 9. Ideal for engineering workstations (CAD/CAM), GIS, and software design. |

---

#### Q1.6: Explain Two-Tier Client-Server Database Model with a Diagram. `[Tier 2 - W25 Model / S26 1.2]`

**1. Working & Architecture:**
- In a **Two-Tier Architecture**, processing is split directly between two computing machines:
  - **Tier 1 (Client Tier - Fat Client):** Runs the **User Interface (UI)** and the entire **Business Logic / Application Rules**. The client directly initiates SQL queries and calls database functions.
  - **Tier 2 (Server Tier - Database Server):** Dedicated to database operations: query compilation, query optimization, transaction processing, concurrency locking, and disk storage.
- The client connects directly to the database server over a network using database API drivers such as **ODBC (Open Database Connectivity)** or **JDBC (Java Database Connectivity)**.

**2. Architecture Diagram:**

![Two-Tier Client-Server Architecture](assets/two_tier_client_server_architecture.png)
*Figure Q1.6: Two-Tier Architecture (Client Tier with UI & Business Logic connecting via ODBC/JDBC to Database Server)*

**3. Advantages of Two-Tier Architecture (Extra Backup Points):**
1. **Fast UI Response:** Screen display, input forms, and data validations run locally on the client without extra network round-trips.
2. **Server Offloading:** Clients process their own business rules, reducing computation burden on the central database server.
3. **Simple Implementation:** Easy to design, build, and deploy for small departmental networks or local intranet offices.
4. **Direct Control:** Applications have direct communication with the DBMS without middle-tier complexity.

**4. Disadvantages of Two-Tier Architecture (Extra Backup Points):**
1. **High Maintenance & Deployment Cost:** Any change to application logic requires upgrading the software manually on **every single client PC**.
2. **Poor Security:** Database login credentials and direct SQL permissions reside on client machines, creating security risks.
3. **Network Congestion:** Every client maintains an active database socket connection, saturating network bandwidth.
4. **Limited Scalability:** Does not scale well beyond 100–200 concurrent users.

---

#### Q1.6b: Differentiate between Two-Tier and Three-Tier Client-Server Architecture. `[Tier 2 - High Probability Target]`

*(Write any 4–6 points in the exam; 9 points provided for safety)*

| Two-Tier Client-Server Architecture | Three-Tier Client-Server Architecture |
| :--- | :--- |
| 1. Consists of **2 layers**: Client Tier and Database Server Tier. | 1. Consists of **3 layers**: Client Tier, Application Server Tier, and Database Tier. |
| 2. Uses **Fat Client**: Client machine runs both User Interface and Business Logic. | 2. Uses **Thin Client**: Client runs only User Interface (web browser or mobile app). |
| 3. Business logic resides directly on the **Client Workstation**. | 3. Business logic resides centrally on the **Application Server (Middle Tier)**. |
| 4. Client connects directly to Database using **ODBC / JDBC**. | 4. Client connects to Application Server via **HTTP / APIs** (never connects directly to Database). |
| 5. **Lower Security:** Database credentials and connection strings are stored on client machines. | 5. **Higher Security:** Database is completely hidden behind middle-tier firewalls. |
| 6. **Difficult Maintenance:** Software must be updated manually on every single client PC. | 6. **Easy Maintenance:** Updates are deployed once on the central application server with zero client installation. |
| 7. **Low Scalability:** Supports limited users ($\le 100\text{–}300$) due to open direct connections. | 7. **High Scalability:** Supports millions of users using **Connection Pooling** and load balancing. |
| 8. **High Network Traffic:** Raw data tables are sent directly over the network to the client. | 8. **Low Network Traffic:** Application server processes queries and sends only final results. |
| 9. Examples: Local billing counters, desktop accounting software (e.g., Tally LAN). | 9. Examples: E-Commerce (Amazon), Online Banking, Ticket Booking (IRCTC). |

---

#### Q1.7: Explain Centralized Database Systems with an Architectural Diagram. `[Tier 2 - S26 Q2(a)]`

**1. Concept & Overview:**
- In a **Centralized Database System**, all data, DBMS software, transaction processing engine, and storage reside entirely on a **single central computer** (mainframe or central server).
- Multiple users connect to this central machine using simple display terminals or client PCs.

**2. Key Architectural Components:**
1. **User Terminals:** Simple display monitors and keyboards that handle user input and output screens only. No database processing occurs on terminals.
2. **Central DBMS Engine:** Runs query compilation, query optimization, concurrency locking, buffer memory management, and transaction recovery centrally.
3. **Central Storage (Disk Repository):** Houses all tables, indexes, schemas, and logs in a single repository without data fragmentation.

**3. Architecture Diagram:**
```text
  [ User Terminal 1 ]      [ User Terminal 2 ]      [ User Terminal 3 ]
           │                        │                        │
           └────────────────┬───────┴────────────────────────┘
                            │ (Network / Terminal Connection)
                            ▼
             ┌───────────────────────────────┐
             │    CENTRAL DATABASE SERVER    │
             │  - Query Processing Engine    │
             │  - Transaction & Lock Manager │
             │  - Buffer Memory Manager      │
             │  - Central Physical Storage   │
             └───────────────────────────────┘
```

**4. Advantages of Centralized Database Systems (Extra Backup Points):**
1. **Zero Data Redundancy:** All records reside in one place, completely avoiding duplicate or inconsistent data copies.
2. **Unified Security & Administration:** Access rights, passwords, and user privileges are configured and monitored from one central console.
3. **Easy Backup & Disaster Recovery:** Routine database backups are performed centrally without synchronizing multiple locations.
4. **Lower Hardware Cost for End-Users:** Terminals only require a screen and keyboard; no expensive client processors are needed.

**5. Disadvantages of Centralized Database Systems (Extra Backup Points):**
1. **Single Point of Failure (SPOF):** If the central server hardware fails, the entire organization stops functioning.
2. **Performance Bottleneck:** As the number of concurrent users grows, the central CPU, RAM, and disk I/O become choked.
3. **High Communication Dependency:** Remote users depend entirely on network availability; any line failure disconnects users.
4. **Limited Scalability:** Can only be upgraded by **Vertical Scaling** (buying a larger, very expensive server).

---

#### Q1.8: Explain Granting of Locks and how a Lock Manager handles Lock Requests. `[Major Syllabus Blindspot - High Risk]`

**1. What is a Lock Manager?:**
- A **Lock Manager** is an internal DBMS software module that controls concurrent data access.
- It maintains an in-memory data structure called the **Lock Table** (a hash table indexed by data item names).

**2. Structure of a Lock Table Entry:**
- For each locked data item $Q$, the lock table stores:
  1. **Granted List:** A linked list of transactions currently holding active locks on $Q$, along with the lock type (Shared $S$ or Exclusive $X$).
  2. **Waiting Queue:** A FIFO (First-In, First-Out) queue of transactions waiting for $Q$ to become free.

**3. Rules for Granting Locks:**
- **When Transaction $T$ requests a Shared ($S$) Lock on item $Q$:**
  - It is **Granted** if all currently active locks on $Q$ are Shared ($S$), AND no transaction is waiting ahead in the queue for an Exclusive ($X$) lock.
  - Otherwise, $T$ is placed into the waiting queue.
- **When Transaction $T$ requests an Exclusive ($X$) Lock on item $Q$:**
  - It is **Granted only if NO other transaction** holds any lock on $Q$ (neither $S$ nor $X$), AND the waiting queue is empty.
  - Otherwise, $T$ is placed into the waiting queue.

**4. Lock Conversion (Upgrades & Downgrades):**
- **Lock Upgrade:** Converting a Shared ($S$) lock to an Exclusive ($X$) lock. (Allowed **only in the Growing Phase** of 2PL).
- **Lock Downgrade:** Converting an Exclusive ($X$) lock to a Shared ($S$) lock. (Allowed **only in the Shrinking Phase** of 2PL).

**5. Lock Deletion / Release Process (Extra Backup Points):**
- When a transaction issues an `unlock(Q)` instruction:
  1. The lock manager removes the transaction from the Granted List of $Q$.
  2. If the Granted List becomes empty (or compatible), the lock manager inspects the Waiting Queue.
  3. It grants the lock to the next transaction(s) in FIFO order and wakes up the suspended transaction threads.

**6. Handling Deadlocks in Lock Manager (Extra Backup Points):**
- When transactions wait for locks held by each other, a **deadlock** occurs.
- The Lock Manager detects deadlocks using a **Wait-For Graph (WFG)** or a **lock timeout** mechanism, and aborts one transaction (victim selection) to break the cycle.

---

## ⚡ Unit II: Parallel and Distributed Database System (12 Marks)

### Unit II: 2-Mark Short Questions

#### Q2.1: Differentiate between Throughput and Response Time. `[Tier 2 - S26 Q1(f)]`

| Throughput | Response Time (Latency) |
| :--- | :--- |
| 1. Measures the **number of transactions or queries completed** per unit of time. | 1. Measures the **elapsed time** taken to execute a single transaction from start to finish. |
| 2. Measured in **Transactions Per Second (TPS)** or queries per second. | 2. Measured in **milliseconds (ms)** or seconds. |
| 3. Primary optimization goal is to **Maximize** (higher throughput means greater capacity). | 3. Primary optimization goal is to **Minimize** (lower response time means faster user experience). |
| 4. Critical performance metric for **OLTP systems** (banking ATMs, retail billing). | 4. Critical performance metric for **OLAP systems** (interactive search, decision support). |

---

#### Q2.2: State / Write any two benefits of a Distributed Database System. `[Tier 1 - 2/2 Papers: W25 Q1(b), S26 Q1(b)]`
1. **High Availability & Reliability (1 Mark):** If one physical site crashes or a communication line fails, the remaining sites stay online and continue serving user requests without total system shutdown.
2. **Local Autonomy (1 Mark):** Each regional department or branch has independent administrative control over its local data and can enforce local access policies.
3. *(Extra Backup Point)* **Improved Query Performance:** Queries accessing local data are processed directly on local disks, eliminating network latency.

---

#### Q2.3: Define Speedup and Scaleup. State factors limiting them. `[Major Syllabus Blindspot - High Risk]`
- **Speedup (1 Mark):**
  - Measures the ability to execute a **fixed workload faster** by adding more processors.
  - Formula: $\text{Speedup} = \frac{\text{Time on 1 Processor } (T_1)}{\text{Time on } N \text{ Processors } (T_N)}$
- **Scaleup (1 Mark):**
  - Measures the ability to maintain the **same execution time** when both the workload and processors are increased by the same factor.
  - Formula: $\text{Scaleup} = \frac{\text{Time for base task on 1 processor } (T_1)}{\text{Time for } N\text{-times larger task on } N \text{ processors } (T_N')}$
- *Limiting Factors (Any two):* 1. Startup overhead, 2. Resource contention/interference, 3. Data skew, 4. Communication delay.

---

#### Q2.4: What is Shared Nothing Architecture? `[Tier 2 - Parallel Architecture Core]`
- **Shared Nothing Architecture** is a parallel database design where every processor node has its own dedicated **private CPU, private memory (RAM), and private disk**.
- Nodes share no physical hardware and communicate only by sending messages over a high-speed network.
- *Advantage:* Provides near-linear horizontal scalability up to thousands of nodes (e.g., Teradata, Google BigQuery).

---

### Unit II: 4-Mark & 6-Mark Long Questions (With Extra Backup Points)

#### Q2.5: Explain any two architectural designs for parallel database with neat diagrams. `[Tier 2 - W25 Q3(d) - 4 Marks]`

*Explain any two architectures in the exam (2 Marks each = 4 Marks):*

**1. Shared Memory Architecture (Shared-Everything):**
- **Concept:** Multiple processors share a **common central main memory** and **all common disk storage** via a high-speed system interconnect bus.
- **Working:** Any processor can access any memory location or disk directly with very low latency.
- **Advantage:** Extremely fast inter-processor communication via shared memory variables; easy to program.
- **Limitation:** Memory bus bandwidth becomes a severe bottleneck; does not scale beyond 32–64 processors.

**2. Shared Disk Architecture:**
- **Concept:** Each processor has its **own private local memory**, but all processors share access to **all common disks** over a high-speed interconnect network / SAN.
- **Working:** Processors communicate by message-passing and coordinate disk block locks using a distributed lock manager.
- **Advantage:** High fault tolerance (if one processor crashes, other processors can still access all disks).
- **Limitation:** Disk interconnect network becomes congested under heavy concurrent write operations.

**3. Shared Nothing Architecture (Most Scalable):**
- **Concept:** Each node has its **own private processor, private memory, and private disk**. Nodes share no physical hardware.
- **Working:** Nodes communicate purely via message-passing over a high-speed network. Data is partitioned across nodes using range or hash partitioning.
- **Advantage:** Near-linear scalability to hundreds or thousands of nodes (e.g., Teradata, Google BigQuery).
- **Limitation:** High network communication overhead for distributed table joins across nodes.

**Quick Comparison Table (Extra Safety Points):**

| Architecture | Processors Share | Scalability | Cost | Failure Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Shared Memory** | Memory & Disks | Low (< 64 CPUs) | High | Bus failure stops whole system |
| **Shared Disk** | Disks only | Moderate | Moderate | One CPU fails, others access disks |
| **Shared Nothing** | Nothing (Message Passing) | Very High (1000s) | Low (Commodity) | Node fails, only its partition affected |

---

#### Q2.6: Explain Measures of performance in Parallel Database System with examples. `[Tier 2 - S26 Q6(a) - 6 Marks]`

Parallel database systems evaluate performance using four foundational quantitative metrics:

**1. Throughput (1.5 Marks):**
- **Definition:** The number of tasks, queries, or transactions successfully completed per unit of time.
- **Formula:** $\text{Throughput} = \frac{\text{Total Transactions Completed}}{\text{Total Time Duration}}$
- **Goal & Example:** The goal is to **maximize** throughput. For example, a banking parallel DBMS processing 5,000 Transactions Per Second (TPS) across multiple clustered nodes during peak ATM hours.

**2. Response Time / Latency (1.5 Marks):**
- **Definition:** The total elapsed wall-clock time required to execute a single task from user submission to receiving final results.
- **Formula:** $\text{Response Time} = \text{Time of Completion} - \text{Time of Submission}$
- **Goal & Example:** The goal is to **minimize** response time. For example, reducing an OLAP complex analytical query execution time from 10 seconds down to 200 milliseconds by running parallel table scans.

**3. Speedup (Fixed Workload, Growing Hardware) (1.5 Marks):**
- **Definition:** Measures how much faster a **fixed-size task** completes when additional processing nodes are added.
- **Formula:**
  $$\text{Speedup} = \frac{\text{Time taken on a single processor } (T_1)}{\text{Time taken on } N \text{ processors } (T_N)}$$
- **Linear Speedup:** Running on $N$ processors completes the job in $\frac{1}{N}$ of the original time ($\text{Speedup} = N$).

**4. Scaleup (Growing Workload, Growing Hardware) (1.5 Marks):**
- **Definition:** Measures the ability of the system to maintain the **same execution time** when both the **workload and the hardware resources are scaled up proportionally**.
- **Formula:**
  $$\text{Scaleup} = \frac{\text{Time for original task on 1 processor } (T_1)}{\text{Time for } N \times \text{task on } N \text{ processors } (T_N')}$$
- **Linear Scaleup:** If data size and processor count both increase by $N$, execution time remains identical ($\text{Scaleup} = 1$).

**5. Factors Limiting Speedup and Scaleup (Extra Safety Buffer for 6 Marks):**
- *Startup Overhead:* Time cost to initiate, synchronize, and terminate hundreds of parallel processes.
- *Interference & Resource Contention:* Multiple CPUs competing for shared memory, bus access, and disk channels.
- *Data Skew:* Uneven data partitioning where one processor receives a much larger slice of data (straggler effect).
- *Communication Bottleneck:* Message delays and network packet transfer time between nodes.

---

#### Q2.7: Draw and Explain Distributed Database System Architecture. `[Tier 2 - W25 Q4(e) - 4 Marks]`

**1. Minimal Architecture Diagram (1.5 Marks):**
```text
       +-----------------------+           +-----------------------+
       |     SITE 1 (Pune)     |           |    SITE 2 (Mumbai)    |
       |  +-----------------+  |           |  +-----------------+  |
       |  | App / Users     |  |           |  | App / Users     |  |
       |  +--------+--------+  |           |  +--------+--------+  |
       |           |           |           |           |           |
       |  +--------v--------+  |           |  +--------v--------+  |
       |  | Local DBMS (1)  |  |           |  | Local DBMS (2)  |  |
       |  +--------+--------+  |           |  +--------+--------+  |
       |           |           |           |           |           |
       |      [( DB 1 )]       |           |      [( DB 2 )]       |
       +-----------+-----------+           +-----------+-----------+
                   │                                   │
                   │    ┌─────────────────────────┐    │
                   └───►│  COMMUNICATION NETWORK  │◄───┘
                   ┌───►│    (WAN / High-Speed)   │◄───┐
                   │    └─────────────────────────┘    │
                   │                                   │
       +-----------+-----------+           +-----------+-----------+
       |    SITE 3 (Nagpur)    |           |    SITE 4 (Nashik)    |
       |  +-----------------+  |           |  +-----------------+  |
       |  | App / Users     |  |           |  | App / Users     |  |
       |  +--------+--------+  |           |  +--------+--------+  |
       |           |           |           |           |           |
       |  +--------v--------+  |           |  +--------v--------+  |
       |  | Local DBMS (3)  |  |           |  | Local DBMS (4)  |  |
       |  +--------+--------+  |           |  +--------+--------+  |
       |           |           |           |           |           |
       |      [( DB 3 )]       |           |      [( DB 4 )]       |
       +-----------------------+           +-----------------------+
```

**2. Explanation of Core Architectural Components (2.5 Marks):**
- **Local DBMS (LDBMS):** Autonomous database software running at each regional site that controls and queries the local database.
- **Local Databases (DB 1 to DB 4):** Physical storage containing fragments or replicas of the distributed data at each geographical location.
- **Global Transaction Manager (GTM):** Coordinates transactions accessing data across multiple sites; guarantees global ACID properties using the Two-Phase Commit (2PC) protocol.
- **Communication Network:** High-speed network infrastructure (LAN, WAN, Internet) transmitting queries, sub-transactions, and data between remote sites.

**3. Four Foundational Characteristics (Extra Backup Points):**
- *Local Autonomy:* Each regional site processes local transactions independently.
- *Location Transparency:* Users query data without needing to know which physical site stores the records.
- *High Reliability & Availability:* If one site crashes, remaining sites continue serving requests.
- *Modular Scalability:* New sites can be added smoothly without system-wide downtime.

---

#### Q2.8: Describe the benefits of Distributed Database System. `[Tier 1 - W25 Q2(a) - 4 Marks]`

*Explain any 4 to 6 benefits in the exam (1 Mark each):*

1. **Local Autonomy:**
   - Each local site maintains ownership and control over its own data. Local transactions are processed locally without requiring permissions from a central headquarters.
2. **High Availability and Fault Tolerance:**
   - Because data can be replicated across multiple geographic sites, a failure at Site A does not disable the entire database. Sites B and C continue serving queries seamlessly.
3. **Improved Performance & Fast Query Response:**
   - Data is stored physically close to the users who access it most frequently. Local queries run at high bus speeds without traversing slow wide-area network (WAN) links.
4. **Modular and Incremental Scalability:**
   - When an organization expands to a new city, a new database server node can be added to the network easily without shutting down or reconfiguring existing sites.
5. **Data Shareability & Global Accessibility:**
   - Geographically separated branches can share data securely across the corporate network while maintaining local data protection rules.
6. **Reduced Network Communication Costs:**
   - Since approximately 80% of transactions in typical enterprises access purely local data, network bandwidth usage is kept to a minimum.

**Real-World Example (Extra Backup Point):**
- In a national banking network (e.g., SBI), local branches manage customer account records locally for rapid daily transactions, but inter-branch fund transfers communicate across the distributed network.

---

#### Q2.9: State the difference between Homogeneous and Heterogeneous DDBMS. `[Major Syllabus Blindspot - High Risk - 4 Marks]`

*Write any 4 to 6 points in the exam:*

| Homogeneous DDBMS | Heterogeneous DDBMS |
| :--- | :--- |
| 1. Uses the **same DBMS software** and version at all physical sites (e.g., all Oracle). | 1. Uses **different DBMS software** used across sites (e.g., Oracle, MySQL, SQL Server). |
| 2. Runs identical Operating System across all sites (e.g., all Linux). | 2. Can run entirely different operating systems (e.g., Linux, Windows, Unix). |
| 3. Unified data model (same relational tables, data types, and constraints). | 3. Different schemas and data models; requires schema mapping and translation. |
| 4. Straightforward query processing: identical SQL dialect across all sites. | 4. Complex query processing: requires **Gateways / Wrappers** to translate SQL dialects. |
| 5. Lower complexity, easier to configure and administer. | 5. Higher complexity, requires costly middleware and custom integration. |
| 6. Low autonomy; sites function under central database guidelines. | 6. High autonomy; each site preserves its own local administration and rules. |
| 7. Typical in a single enterprise opening new branch offices with unified IT. | 7. Typical in mergers and acquisitions combining independent legacy databases. |

**Extra Backup Points:**
- In Heterogeneous DDBMS, **Gateways** provide a translation layer converting SQL statements from the global format to each site's local dialect.

---

#### Q2.10: Discuss advantages and disadvantages of distributed Database Systems. `[Tier 2 - S26 Q6(c) - 6 Marks]`

**1. Advantages of Distributed Database Systems (3 Marks - Explain any 3-4):**
1. **Local Autonomy:** Regional sites control their own database administration, security, and local operations without central dependency.
2. **High Reliability & Availability:** The database survives hardware or network link failures at individual sites through data replication.
3. **Fast Query Response:** Local data access eliminates long-distance network latency, speeding up routine transactions.
4. **Cost-Effective Modular Growth:** Expanding capacity involves adding low-cost commodity servers at new sites rather than purchasing expensive mainframe upgrades.

**2. Disadvantages of Distributed Database Systems (3 Marks - Explain any 3-4):**
1. **Complex Concurrency Control & Deadlocks:** Coordinating locks across multiple remote sites is difficult and introduces network communication overhead.
2. **Higher Software Cost & Complexity:** Distributed DBMS software requires sophisticated distributed query optimizers, directory managers, and skilled administrators.
3. **Network Security Vulnerabilities:** Transmitting sensitive data across public or wide-area networks exposes the system to eavesdropping and requires strong encryption and firewalls.
4. **Data Integrity & 2PC Overhead:** Enforcing global integrity constraints and running atomic commit protocols (Two-Phase Commit) causes performance delays.
5. **The 2PC Blocking Problem:** If the coordinator site crashes during a transaction, participating sites remain locked waiting for the decision.

**3. Summary Comparison Table (Extra Safety Points):**

| Advantages | Disadvantages |
| :--- | :--- |
| • Local Autonomy & Departmental Control | • Complex Concurrency & Deadlock Detection |
| • High Availability & Fault Tolerance | • High Software & Administration Costs |
| • Fast Local Query Execution | • Network Latency & Security Risks |
| • Modular, Low-Cost Scalability | • Two-Phase Commit (2PC) Blocking Overhead |

---

#### Q2.11: Differentiate between Parallel Database and Distributed Database. `[Tier 1 - 2/2 Papers: W25 Q6(b) - 6M, S26 Q2(b) - 4M]`

*Write any 4 to 6 points for 4 Marks, or all points for 6 Marks:*

| Parallel Database System | Distributed Database System |
| :--- | :--- |
| 1. Primary objective is to maximize **processing speed, throughput**, and query performance. | 1. Primary objective is to maximize **data availability, reliability**, and local autonomy. |
| 2. Processors and disks are located in **one room / single data center**. | 2. Database nodes are **geographically dispersed** across cities/countries. |
| 3. Interconnected via high-speed internal bus, crossbar switch, or SAN (**near-zero latency**). | 3. Interconnected via telecommunication networks (WAN, LAN, Internet) with higher latency. |
| 4. **No local site autonomy**; treated as a single unified system. | 4. **High local site autonomy**; each node manages its own local database. |
| 5. Node failure may halt or degrade the entire machine. | 5. **Fault-tolerant**: surviving sites continue operating independently. |
| 6. Can share memory, share disks, or share nothing. | 6. Strictly **Shared-Nothing** (message-passing across network). |

**Minimal Architecture Flow (Extra Backup Points):**
- *Parallel:* `[CPU 1] [CPU 2] [CPU 3] <== High-Speed Internal Bus ==> [Shared Disks]`
- *Distributed:* `[Site 1: Local DB] <== LAN / WAN / Internet ==> [Site 2: Local DB]`

---

#### Q2.12: Explain Transaction Processing in Parallel Databases (Inter-Query vs. Intra-Query Parallelism). `[Tier 1 - S26 Q3(a) - 4 Marks]`

Parallel database systems speed up transaction execution by using multiple CPUs and disks simultaneously. Transaction processing is performed through two foundational mechanisms:

**1. Inter-Query Parallelism (2 Marks):**
- **Concept:** Different, independent transactions execute concurrently on separate processors.
- **Primary Goal:** Maximizes system **Throughput (Transactions Per Second / TPS)**.
- **Application:** Best suited for **OLTP (Online Transaction Processing)** environments where many users perform small read/write queries (e.g., banking ATMs, retail billing).

**2. Intra-Query Parallelism (2 Marks):**
- **Concept:** A single, large, long-running query is partitioned into multiple sub-operations that execute simultaneously across multiple processors.
- **Primary Goal:** Minimizes individual query **Response Time (Latency)**.
- **Application:** Best suited for **OLAP (Decision Support / Analytics)** with complex aggregations and joins.
- **Two Forms (Extra Backup Points):**
  - *Intra-Operation Parallelism:* The *same* operation (e.g., parallel sort or scan) runs on different processors.
  - *Inter-Operation Parallelism:* *Different* operations in a query plan run concurrently (pipelining).

**3. Summary Comparison Table (Extra Safety Points):**

| Inter-Query Parallelism | Intra-Query Parallelism |
| :--- | :--- |
| 1. Parallelizes execution across **multiple transactions**. | 1. Parallelizes execution within a **single query**. |
| 2. Primary objective is to maximize **Throughput (TPS)**. | 2. Primary objective is to minimize **Response Time (Latency)**. |
| 3. Best suited for **OLTP** (ATMs, airline booking). | 3. Best suited for **OLAP** (analytics, data mining). |

---

#### Q2.13: Explain the Two-Phase Commit (2PC) Protocol with a Flow Diagram. `[Major Syllabus Blindspot - High Risk - 4M / 6M]`

**1. Core Objective (1 Mark):**
- Guarantees **Atomicity** in distributed databases: ensures that a distributed transaction either **commits at all participant sites** or **aborts at all participant sites**.

**2. The Two Protocol Phases (2.5 Marks):**
- **Phase 1: Prepare Phase (Voting Phase):**
  1. The **Coordinator** sends a `PREPARE` message to all participant sites.
  2. Each participant checks its local transaction status.
  3. If able to commit locally, it writes `READY` to its log and replies `VOTE_COMMIT`.
  4. If unable to commit, it writes `ABORT` to its log and replies `VOTE_ABORT`.
- **Phase 2: Commit / Abort Phase (Decision Phase):**
  1. If **ALL** participants vote `VOTE_COMMIT`, Coordinator writes `GLOBAL_COMMIT` to log and sends `COMMIT` message to all participants.
  2. If **ANY** participant votes `VOTE_ABORT` (or times out), Coordinator writes `GLOBAL_ABORT` and sends `ABORT` message to all participants.
  3. Participants execute the decision, write final status to log, release locks, and reply with an `ACK` (Acknowledgment).

**3. Minimal Text Sequence Flow (1 Mark):**
```text
  Coordinator                           Participant Sites
       | -------- 1. PREPARE --------------> |
       | <------- 2. VOTE_COMMIT / ABORT --- |
       |                                     |
       | [ Decision: Global Commit / Abort ] |
       |                                     |
       | -------- 3. COMMIT / ABORT -------> |
       | <------- 4. ACKNOWLEDGMENT -------- |
```

**4. Failure Handling & Limitations (Extra Backup Points):**
- *Coordinator Crash (The Blocking Problem):* If the coordinator fails after participants vote `COMMIT`, participants must remain blocked waiting for the decision.
- *Participant Crash:* If a participant fails before voting, coordinator assumes timeout and safely issues `GLOBAL_ABORT`.
- *Log Records Written:* Coordinator writes `PREPARE`, `GLOBAL_COMMIT`/`GLOBAL_ABORT`, and `END`. Participants write `READY`, `COMMIT`/`ABORT`.

---

#### Q2.14: Numerical Problem on Speedup and Throughput. `[Tier 2 - Model Practice - 4 Marks]`

**Problem Statement:**
A database query runs on a single-processor system in **120 seconds**. When executed on a parallel database system with **8 processors**, the same query executes in **20 seconds**.
1. Calculate the **Speedup**.
2. Determine whether the system achieves **Linear Speedup** or **Sublinear Speedup**, and state the reason.
3. If the single-processor system completed **10 transactions in 60 seconds**, calculate its **Throughput in TPS**.

**Step-by-Step Solution:**

**1. Calculate Speedup:**
$$\text{Speedup} = \frac{T_1}{T_N} = \frac{120\text{ s}}{20\text{ s}} = 6.0$$

**2. Analyze Speedup Quality:**
- *Ideal Linear Speedup with 8 processors:* $\text{Speedup}_{\text{ideal}} = 8.0$.
- *Observed Speedup:* $6.0$.
- *Conclusion:* The system achieves **Sublinear Speedup** ($6.0 < 8.0$).
- *Reason:* The deviation from ideal speedup ($8.0 - 6.0 = 2.0$) is caused by parallel overheads: process startup costs, communication delays, and bus/lock contention among the 8 processors.

**3. Calculate Throughput:**
$$\text{Throughput} = \frac{\text{Number of Transactions}}{\text{Time in Seconds}} = \frac{10}{60} \approx 0.167\text{ TPS}$$

---

## 📦 Unit III: Object Based Database and XML (18 Marks)

### Unit III: 2-Mark Short Questions

#### Q3.1: Define Object Identity (OID) and contrast it with Primary Key. `[Major Syllabus Blindspot - High Risk]`
- **Definition (1 Mark):**
  - An **Object Identifier (OID)** is a unique, immutable identifier automatically generated by the database system when an object is created.
- **Contrast with Primary Key (1 Mark):**
  - Unlike Primary Keys (which are user-defined, visible, and depend on data values), an OID is **system-generated**, **invisible to users**, and **never changes** even if data values change.

#### Q3.2: Differentiate between Array and Multiset in SQL. `[Tier 1 - 2/2 Papers: W25 Q1(c), S26 Q3(a)]`

| Array Type in SQL | Multiset Type in SQL |
| :--- | :--- |
| 1. Elements are stored in a **fixed, ordered sequence**. | 1. Elements are stored in an **unordered collection** (bag). |
| 2. Elements are accessed using **positional index** (e.g., `phone[1]`). | 2. No positional index; accessed using collection iteration or **`UNNEST()`**. |
| 3. Duplicate values are allowed. | 3. Duplicate values are allowed. |
| 4. Example syntax: `ARRAY['9822011111', '9822022222']`. | 4. Example syntax: `MULTISET['Java', 'Python', 'Java']`. |

#### Q3.3: What is the meaning of FLWOR in XQuery? `[Tier 1 - 2/2 Papers: W25 Q3(c), S26 Q3(c)]`
- **F – For:** Loops through an XML sequence and binds each node to a variable.
- **L – Let:** Assigns an entire sequence or expression to a variable at once (no loop).
- **W – Where:** Filters nodes using a boolean condition.
- **O – Order by:** Sorts the filtered results in ascending or descending order.
- **R – Return:** Constructs and outputs the final XML result.

#### Q3.4: Define Well-Formed XML Document and state two primary rules. `[Tier 2 - W25 Exam Concept]`
- **Definition (1 Mark):**
  - A **Well-Formed XML Document** is an XML file that satisfies all standard XML syntax rules so any XML parser can read it.
- **Two Primary Rules (1 Mark):**
  1. It must have **exactly one single root element** enclosing all other tags.
  2. Every opening tag must have an **exact matching closing tag** (`<name>...</name>`).

#### Q3.5: Differentiate between `for` and `let` clauses in XQuery. `[Tier 1 - W25 Q3(c), S26 Q3(c)]`
- **`for` clause (1 Mark):** Works as a **loop**. It iterates over each item in a sequence, executing the rest of the query once for every item.
- **`let` clause (1 Mark):** Works as an **assignment**. It binds the entire sequence or value to a single variable at once without looping.

#### Q3.6: State any four built-in functions in XQuery with their purpose. `[Major Syllabus Blindspot - High Risk]`
1. **`doc("file.xml")`:** Opens and reads an external XML document tree.
2. **`count($seq)`:** Returns the total number of items in a sequence.
3. **`sum($seq)`:** Calculates the sum of numerical values in a sequence.
4. **`upper-case($str)`:** Converts text characters to uppercase.

---

### Unit III: 4-Mark & 6-Mark Long Questions (With Extra Backup Points)

#### Q3.7: Explain Table Inheritance in Object-Relational Database with an SQL example. `[Tier 1 - 2/2 Papers: W25 Q3(a), S26 Q3(a)]`

**1. Concept & Definition:**
- In an Object-Relational DBMS (ORDBMS), **Table Inheritance** allows a child table (subtable) to inherit all columns, data types, constraints, and rows from a parent table (supertable) using the **`INHERITS`** clause.

**2. SQL Code Example:**
```sql
-- 1. Parent Supertable
CREATE TABLE Person (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT
);

-- 2. Child Subtable inheriting Person
CREATE TABLE Student (
    roll_no INT,
    branch VARCHAR(30)
) INHERITS (Person);
```

**3. Querying & The `ONLY` Keyword:**
- `SELECT * FROM Person;` $
ightarrow$ Returns rows from **both** Person and inherited Student records.
- `SELECT * FROM ONLY Person;` $
ightarrow$ Uses the **`ONLY` keyword** to return exclusively parent table records, excluding inherited child rows.

**4. Key Advantages of Table Inheritance (Extra Backup Points):**
1. **Code Reusability:** Common columns (e.g., `id`, `name`, `age`) are defined once in the parent table and reused across multiple child tables.
2. **Schema Consistency:** Changes to columns in the parent table are automatically reflected in all child tables.
3. **Polymorphic Queries:** A single query on the parent table retrieves data across all specialized child tables without needing expensive `UNION` queries.
4. **Natural Real-World Modeling:** Accurately models real-world *IS-A* relationships (e.g., A Student *IS-A* Person).

---

#### Q3.8: Differentiate between Object-Oriented Database (OODB) and Object-Relational Database (ORDB). `[Tier 2 - W25 Q3(a)]`

*(Write any 4 to 6 points in the exam for full 4 Marks; 8 simplified points provided for safety)*

| Object-Oriented DBMS (OODBMS) | Object-Relational DBMS (ORDBMS) |
| :--- | :--- |
| 1. **Core Concept:** Stores data as **pure objects** (classes & methods) without using tables. | 1. **Core Concept:** Extends traditional **relational tables** (rows & columns) by adding object features. |
| 2. **Query Language:** Uses **Object Query Language (OQL)** or programming code (Java/C++). | 2. **Query Language:** Uses **Extended SQL** (standard SQL with added object commands). |
| 3. **SQL Compatibility:** **Not compatible** with standard SQL queries or existing relational databases. | 3. **SQL Compatibility:** **100% backward compatible** with standard SQL queries and relational tools. |
| 4. **Data Storage:** Stores data as **objects with unique Object IDs (OIDs)** instead of primary keys. | 4. **Data Storage:** Stores data in **tables**, using User-Defined Types (UDTs) and primary keys. |
| 5. **Handling Relationships:** Links data directly using **object pointers** (very fast navigation without joins). | 5. **Handling Relationships:** Links data using **foreign keys and SQL JOINs** across tables. |
| 6. **Rules & Constraints:** Rules must be coded manually inside the **application program code**. | 6. **Rules & Constraints:** Rules are built directly into the database using **PRIMARY KEY, FOREIGN KEY, and CHECK**. |
| 7. **Best Suited For:** Specialized complex systems like **CAD/CAM, 3D graphics, and engineering tools**. | 7. **Best Suited For:** Standard business applications like **banking, e-commerce, and ERP systems**. |
| 8. **Software Examples:** **ObjectStore**, **db4o**, **ObjectDB**, Versant. | 8. **Software Examples:** **PostgreSQL**, **Oracle Database**, **IBM Db2**, Microsoft SQL Server. |

---

#### Q3.9: Differentiate between XML and HTML. `[Tier 2 - Core Concept]`

*(Write any 4–6 points in the exam; 8 points provided for safety)*

| XML (eXtensible Markup Language) | HTML (HyperText Markup Language) |
| :--- | :--- |
| 1. Designed to **store, describe, and transport data**. | 1. Designed to **display data and structure web pages**. |
| 2. Uses **user-defined, customizable tags** (`<student>`). | 2. Uses **fixed, predefined tags** (`<h1>`, `<p>`, `<table>`). |
| 3. Focuses on data meaning, content, and structure. | 3. Focuses on presentation, visual appearance, and styling. |
| 4. **Strictly Case-Sensitive** (`<Name>` $\ne$ `<name>`). | 4. **Case-Insensitive** (`<p>` and `<P>` are identical). |
| 5. Every tag **must have a closing tag** (`<age>20</age>`). | 5. Closing tags can be omitted in some tags (`<p>`, `<li>`). |
| 6. Strict grammar; parser throws an error on syntax errors. | 6. Forgiving; browsers render web pages even if syntax is broken. |
| 7. Preserves all whitespace characters in content. | 7. Collapses multiple spaces into a single space. |
| 8. Infinitely extensible by defining new tag schemas. | 8. Static; cannot create new tags outside HTML standards. |

---

#### Q3.10: State and explain the rules for creating a well-formed XML document. `[Tier 2 - W25 Exam Concept]`

*(Write any 4–6 rules in the exam; 8 rules provided for safety)*

1. **Mandatory Single Root Element:** Every XML document must contain exactly one root element that encloses all other child elements.
2. **Matching Closing Tags:** Every opening tag must have an exact corresponding closing tag (e.g., `<title>...</title>`). Empty tags must self-close (`<br/>`, `<img src="a.png"/>`).
3. **Strict Case Sensitivity:** XML is case-sensitive. The opening and closing tag names must match casing exactly (`<Student>` must close with `</Student>`, not `</student>`).
4. **Proper Hierarchical Nesting:** Tags must be properly nested in reverse order of opening; overlapping tags are completely invalid (e.g., `<b><i>text</i></b>` is valid, `<b><i>text</b></i>` is invalid).
5. **Quoted Attribute Values:** All attribute values must be enclosed in double quotes or single quotes (e.g., `<student rollno="101">`).
6. **Use of Entity References:** Reserved XML characters cannot be written directly in text and must use entity references:
   - `<` $
ightarrow$ `&lt;`
   - `>` $
ightarrow$ `&gt;`
   - `&` $
ightarrow$ `&amp;`
   - `"` $
ightarrow$ `&quot;`
   - `'` $
ightarrow$ `&apos;`
7. **Valid Element Naming Rules:** Tag names must start with a letter or underscore, cannot start with a number or punctuation, and cannot contain whitespace.
8. **XML Declaration Placement:** If present, the XML declaration (`<?xml version="1.0" encoding="UTF-8"?>`) must be on the very first line of the document with no preceding whitespace.

---

#### Q3.11: Differentiate between DTD and XML Schema (XSD). `[Tier 2 - W25 Q3(b)]`

*(Write any 4–6 points in the exam; 7 points provided for safety)*

| DTD (Document Type Definition) | XML Schema Definition (XSD) |
| :--- | :--- |
| 1. Uses non-XML, proprietary syntax (derived from SGML). | 1. Written in standard, well-formed **XML syntax** (`<xs:schema>`). |
| 2. Very limited data types; treats almost all data as simple text strings. | 2. Supports 40+ built-in data types (integer, decimal, string, date). |
| 3. Poor or no support for XML namespaces. | 3. Full native support for **XML namespaces** (`xmlns:xs`). |
| 4. Cardinality defined with coarse regex symbols (`?`, `*`, `+`). | 4. Cardinality defined with exact numeric boundaries (**`minOccurs`, `maxOccurs`**). |
| 5. Not extensible; does not support inheritance. | 5. Highly extensible; supports type derivation and custom UDTs. |
| 6. Cannot define custom data types or range limits. | 6. Allows custom simple and complex types with validation facets. |
| 7. Requires a dedicated non-XML parser. | 7. Can be parsed and processed using standard XML parsers. |

---

#### Q3.12: Differentiate between XPath and XQuery with examples. `[Tier 2 - XPath vs XQuery Comparison]`

*(Write any 4–6 points in the exam; 7 points provided for safety)*

| XPath (XML Path Language) | XQuery (XML Query Language) |
| :--- | :--- |
| 1. Used to **navigate and select specific nodes** in an XML tree. | 1. Used to **query, filter, transform, and construct** XML data. |
| 2. Uses path-like navigation expressions (`/`, `//`, `@`, `[]`). | 2. Uses structured **FLWOR expressions** (`for`, `let`, `where`, `order by`, `return`). |
| 3. **Cannot create** new XML elements or documents. | 3. **Can create** completely new XML documents and output tags. |
| 4. Cannot join data across different XML files. | 4. Fully supports relational joins across multiple XML files. |
| 5. Computational power is limited to node filtering predicates. | 5. Full computational language with user functions and sorting. |
| 6. XPath is a **sub-language of XQuery** (XQuery 1.0 extends XPath 2.0). | 6. XQuery superset containing all XPath expressions. |
| 7. Example: `/college/student[marks > 80]/name`. | 7. Example: `for $s in doc("college.xml")//student where $s/marks > 80 return $s/name`. |

---

#### Q3.12b: Differentiate between XML Schema (XSD) and XPath. `[Tier 3 - W25 Exam Concept]`

| XML Schema Definition (XSD) | XPath (XML Path Language) |
| :--- | :--- |
| 1. Acts as a **structural validator / blueprint** for XML files. | 1. Acts as a **query / navigation language** to locate XML nodes. |
| 2. Written in formal **XML tags** (`<xs:element>`, `<xs:complexType>`). | 2. Written in compact **path expressions** (`/root/child/name`). |
| 3. Used during **validation** to verify XML structure and types. | 3. Used during **runtime** to extract specific data from an XML file. |
| 4. Validation result is a boolean status (**Valid** or **Invalid** + error log). | 4. Primary output is selected XML elements, attributes, or text values. |
| 5. Enforces strong data types (`xs:integer`, `xs:decimal`, `xs:date`). | 5. Does not validate types; dynamically traverses node tree. |

---

#### Q3.13: Explain the components of FLWOR expression in XQuery with syntax and a complete example. `[Tier 1 - 2/2 Papers: W25 Q3(c), S26 Q3(c)]`

**1. FLWOR Components Breakdown:**
- **F – FOR:** Iterates over a sequence of XML nodes and binds each individual node to a loop variable.
  - *Example:* `for $s in doc("students.xml")/college/student`
- **L – LET:** Binds an entire sequence or computed value to a variable at once without looping.
  - *Example:* `let $passingScore := 40`
- **W – WHERE:** Applies a boolean filtering condition to select qualifying nodes (similar to SQL `WHERE`).
  - *Example:* `where $s/marks >= 75`
- **O – ORDER BY:** Sorts the filtered results in ascending or descending order.
  - *Example:* `order by $s/name ascending`
- **R – RETURN:** Formats and constructs the final output XML tags (similar to SQL `SELECT`).
  - *Example:* `return <topper>{ $s/name/text() }</topper>`

**2. Complete General Syntax:**
```xquery
for $variable in <xpath_expression>
let $computed_var := <expression>
where <boolean_condition>
order by <sort_expression> [ascending | descending]
return <xml_output>{ $variable }</xml_output>
```

**3. Complete Working Query Example:**
```xquery
<DistinctionStudents>
{
    for $s in doc("students.xml")/college/student
    where $s/marks >= 75
    order by $s/name ascending
    return
        <student>
            <name>{ $s/name/text() }</name>
            <marks>{ $s/marks/text() }</marks>
        </student>
}
</DistinctionStudents>
```

**4. Extra Exam Notes on FLWOR Clauses:**
- The **`for`** and **`return`** clauses are mandatory; **`let`**, **`where`**, and **`order by`** are optional.
- Multiple `for` clauses can be written to perform **nested loops** or **joins** across multiple XML files.

---

#### Q3.13b: Explain Sorting in XQuery using the 'order by' clause with a complete query example. `[Major Syllabus Blindspot - High Risk]`

**1. Concept & Syntax:**
- In an XQuery FLWOR expression, the **`order by`** clause sorts the items generated by the `for` loop before they are processed by the `return` clause.
- **Syntax:** `order by <expression> [ascending | descending]`
- The default sort order is **`ascending`**.

**2. Complete Working Query Example:**
```xquery
<TopStudents>
{
    for $s in doc("students.xml")/college/student
    where $s/branch = "Computer"
    order by xs:decimal($s/marks) descending
    return
        <student>
            <name>{ $s/name/text() }</name>
            <marks>{ $s/marks/text() }</marks>
        </student>
}
</TopStudents>
```

**3. Key Exam Rules for Sorting (Extra Backup Points):**
1. **Multiple Sort Keys:** You can specify multiple sort criteria separated by commas:
   - `order by $s/branch ascending, $s/marks descending`
2. **Numeric Type Casting:** When sorting numbers, always wrap nodes in `xs:decimal()` or `xs:integer()`. Without type casting, values are sorted alphabetically as text strings (where `"100"` comes before `"20"`).
3. **Empty / NULL Handling:** You can specify `empty greatest` or `empty least` to control where missing values appear in the sorted list.

---

#### Q3.14: Explain Joins in XQuery with a suitable example. `[Tier 2 - S26 Q3(c)]`

**1. Concept:**
- In XQuery, a **Join** combines related data from two different XML files by matching a common field in the `where` clause, exactly like an SQL relational join.

**2. Example Query Joining Two XML Documents:**
- Consider two XML documents: `students.xml` (containing `name` and `dept_id`) and `departments.xml` (containing `dept_id` and `dname`):
```xquery
for $s in doc("students.xml")/college/student,
    $d in doc("departments.xml")/college/department
where $s/dept_id = $d/dept_id
return
    <result>
        <studentName>{ $s/name/text() }</studentName>
        <departmentName>{ $d/dname/text() }</departmentName>
    </result>
```

**3. Key Features of XQuery Joins (Extra Backup Points):**
1. Uses multiple `for` clauses (one for each XML file).
2. Uses the `where` clause to match keys (`$s/dept_id = $d/dept_id`).
3. The `return` clause creates a new XML element combining fields from both sources.
4. Supports both **Inner Joins** and **Outer Joins** using nested FLWOR expressions.

---

#### Q3.15: Explain XML Schema (XSD) with its structure, data types, and an example. `[Tier 2 - W25 Q3(b)]`

**1. Definition & Core Role:**
- An **XML Schema (XSD)** formally defines the legal elements, attributes, data types, and hierarchy for an XML document.

**2. Key Structural Components:**
1. `<xs:schema>`: Root element declaring the XML Schema namespace (`xmlns:xs="http://www.w3.org/2001/XMLSchema"`).
2. `<xs:element>`: Defines an XML element name and its data type.
3. `<xs:complexType>`: Container tag used for elements that contain child tags or attributes.
4. `<xs:sequence>`: Enforces that child elements must appear in the exact order specified.
5. `<xs:attribute>`: Declares attributes for an element (`use="required"` or `use="optional"`).

**3. Supported Data Types (Extra Backup Points):**
- **Simple Built-in Types:** `xs:string`, `xs:integer`, `xs:decimal`, `xs:boolean`, `xs:date`, `xs:time`.
- **User-Defined Types:** Created using `<xs:simpleType>` with facets like `xs:minInclusive`, `xs:maxInclusive`, or `xs:pattern`.

**4. Complete Working XSD Example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Student">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="RollNo" type="xs:integer"/>
        <xs:element name="Name" type="xs:string"/>
        <xs:element name="Marks" type="xs:decimal"/>
      </xs:sequence>
      <xs:attribute name="branch" type="xs:string" use="required"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

---

#### Q3.16: Explain how to refer to objects using Object Identity (REF) and dereferencing in SQL with an example. `[Major Syllabus Blindspot - High Risk]`

**1. Concept of `REF` in Object-Relational SQL:**
- In SQL:1999, the **`REF`** keyword is used to store a pointer (reference) to a typed table row instead of using a traditional foreign key.
- The **`SCOPE`** clause specifies which typed table the pointer targets.

**2. Schema Definition Example:**
```sql
-- 1. Create Department Type and Typed Table
CREATE TYPE Dept_Type AS (
    dept_id INT,
    dept_name VARCHAR(30)
);

CREATE TABLE Departments OF Dept_Type (
    PRIMARY KEY (dept_id)
);

-- 2. Create Employee Table containing a REF to Departments
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_ref REF(Dept_Type) SCOPE Departments
);
```

**3. Dereferencing using Arrow Operator (`->`):**
- Attributes of the referenced object can be read directly without writing a costly SQL `JOIN`:
```sql
SELECT name, dept_ref->dept_name FROM Employees;
```

**4. Dereferencing using `DEREF()` Function (Extra Backup Point):**
- To retrieve the entire referenced object record at once:
```sql
SELECT name, DEREF(dept_ref) FROM Employees;
```

**5. Advantages of `REF` over Foreign Keys (Extra Backup Points):**
1. **Faster Query Speed:** Direct pointer traversal via `->` avoids scanning and joining entire foreign key index tables.
2. **Strong Type Safety:** The pointer is strictly bound to `Dept_Type` objects.
3. **Cleaner SQL Syntax:** Replaces multi-line `JOIN` statements with clean dot/arrow notation.

---

## 🍃 Unit IV: NoSQL and MongoDB (18 Marks)

### Unit IV: 2-Mark Short Questions

#### Q4.1: List the four types of NoSQL databases with one example each. `[Tier 2 - W25 Q1(d)]`
1. **Document Database:** MongoDB / CouchDB
2. **Key-Value Database:** Redis / Amazon DynamoDB
3. **Column-Family Database:** Apache Cassandra / HBase
4. **Graph Database:** Neo4j / Amazon Neptune

*(1/2 Mark for each category + example = 2 Marks)*

#### Q4.2: Map Relational Database terminology to MongoDB terminology. `[Tier 1 - W25 Q4(a), S26 Q4(a)]`

| Relational Database (SQL) Term | MongoDB Equivalent Term |
| :--- | :--- |
| **Database** | **Database** |
| **Table** | **Collection** |
| **Row / Tuple** | **Document (BSON)** |
| **Column / Attribute** | **Field / Key** |
| **Primary Key** | **`_id` Field (ObjectId)** |
| **Table Join** | **Embedded Document / `$lookup`** |

*(Any four mappings = 2 Marks)*

#### Q4.3: What is the function of the `$or` operator in MongoDB? Give example. `[Tier 1 - W25 Q4(b)]`
- **Function (1 Mark):** The **`$or` operator** performs a logical OR on an array of conditions and returns documents that match **at least one** condition.
- **Example (1 Mark):**
```javascript
db.students.find({
    $or: [
        { branch: "IT" },
        { marks: { $gt: 90 } }
    ]
});
```

#### Q4.3b: Differentiate between Semi-Structured Data and Unstructured Data. `[Tier 2 - S26 Q1(d)]`
- **Semi-Structured Data (1 Mark):** Data that does not have a rigid table structure, but contains internal tags, keys, or markers to organize information (e.g., JSON, XML, BSON).
- **Unstructured Data (1 Mark):** Data that has no predefined structure or tags at all (e.g., video files, audio recordings, scanned PDFs, photos).

#### Q4.3c: State the purpose of the `$type` operator in MongoDB with an example. `[Major Syllabus Blindspot - High Risk]`
- **Purpose (1 Mark):** The **`$type` operator** filters documents where a field matches a specific BSON data type (such as `"string"`, `"int"`, `"double"`, `"date"`).
- **Example (1 Mark):**
```javascript
db.students.find({
    age: {
        $type: "int"
    }
});
```

#### Q4.3d: What is the restriction on mixing field inclusion and exclusion in MongoDB projections? `[Major Syllabus Blindspot - High Risk]`
- **Rule (2 Marks):** In MongoDB projections, you **cannot mix inclusion (`1`) and exclusion (`0`)** in the same query.
- **Single Exception:** The **`_id` field** can be suppressed (`_id: 0`) while including other fields:
  - *Valid:* `{ name: 1, marks: 1, _id: 0 }` ($\checkmark$)
  - *Invalid:* `{ name: 1, age: 0 }` ($	imes$ Throws error)

#### Q4.3e: Define MongoDB Aggregation Pipeline and name any two stages. `[Tier 1 - W25 Q4(c), S26 Q4(c)]`
- **Definition (1 Mark):** The **Aggregation Pipeline** is a framework where documents pass through a sequence of stages to filter, group, compute, and transform data into summary results.
- **Two Stages (1 Mark):**
  1. **`$match`**: Filters documents (like SQL `WHERE`).
  2. **`$group`**: Groups documents and calculates sums/averages (like SQL `GROUP BY`).

#### Q4.3f: State the purpose of the `$unwind` stage in MongoDB Aggregation. `[Tier 2 - S26 Q4(c)]`
- **Purpose (2 Marks):** The **`$unwind` stage** breaks deconstructs an array field from input documents and outputs an individual document for each element of the array.

#### Q4.3g: Differentiate between `$push` and `$addToSet` accumulators in `$group`. `[Tier 2 - Aggregation Concept]`
- **`$push` (1 Mark):** Appends all values to an array, **including duplicates**.
- **`$addToSet` (1 Mark):** Appends values to an array, **ignoring duplicates** (keeps only unique values).

#### Q4.3h: Why is `_id: null` used in the `$group` stage of MongoDB Aggregation? Give an example. `[Tier 2 - Aggregation Concept]`
- **Reason (1 Mark):** `_id: null` is used when you want to calculate aggregate values (like overall average or total sum) across **all documents in the entire collection as a single group**, without dividing into categories.
- **Example (1 Mark):**
```javascript
db.students.aggregate([
    {
        $group: {
            _id: null,
            avgMarks: {
                $avg: "$marks"
            }
        }
    }
]);
```

#### Q4.3i: What is the significance of the `$match` stage placement in an Aggregation Pipeline? `[Tier 2 - Aggregation Optimization]`
- **Significance (2 Marks):** **`$match`** filters out unwanted documents. It should always be placed **at the very beginning** of the pipeline so that later resource-heavy stages (`$group`, `$sort`) process fewer documents, saving CPU and RAM.

---

### Unit IV: 4-Mark & 6-Mark Long Questions (With Extra Backup Points)

#### Q4.4: Differentiate between SQL and NoSQL Databases. `[Tier 1 - 2/2 Papers: W25 Q4(a), S26 Q4(a)]`

*(Write any 4–6 points in the exam; 8 points provided for safety)*

| SQL Database (Relational / RDBMS) | NoSQL Database (MongoDB / Document) |
| :--- | :--- |
| 1. Stores data in fixed tabular format with **Rows and Columns**. | 1. Stores data in flexible **JSON / BSON Documents**, Key-Value, etc. |
| 2. **Rigid, static predefined schema** (`CREATE TABLE`). | 2. **Dynamic / Schema-less**; fields can vary per document. |
| 3. Primarily scales via **Vertical Scalability (Scale-Up)** (add bigger CPU/RAM). | 3. Scales via native **Horizontal Scalability (Scale-Out)** via sharding. |
| 4. Uses table normalization and costly **`JOIN` operations**. | 4. Uses **Embedded sub-documents** (zero joins) or `$lookup`. |
| 5. Uses Structured Query Language (**SQL**) with declarative syntax. | 5. Uses MongoDB Query Language (**MQL**) / JSON query methods. |
| 6. Strictly enforces enterprise-grade **ACID** properties. | 6. Follows **BASE** properties (Eventual consistency). |
| 7. Slows down under massive big data read/write volumes. | 7. High-speed throughput for massive reads and writes. |
| 8. Examples: Oracle, MySQL, PostgreSQL, Microsoft SQL Server. | 8. Examples: **MongoDB**, Apache Cassandra, Redis, Neo4j. |

---

#### Q4.4b: Differentiate between Structured, Semi-Structured, and Unstructured Data. `[Tier 2 - S26 Q1(d)]`

*(6 comparison rows provided for complete safety)*

| Structured Data | Semi-Structured Data | Unstructured Data |
| :--- | :--- | :--- |
| 1. Fixed tabular format (rows/columns). | 1. Tagged, nested, flexible format. | 1. No predefined format or tags. |
| 2. **Schema-on-Write** (strictly predefined). | 2. **Schema-on-Read** (dynamic schema). | 2. **No schema exists**. |
| 3. Stored in Relational Databases (Oracle, MySQL). | 3. Stored in NoSQL Databases (MongoDB, CouchDB). | 3. Stored in Cloud Object Storage / Data Lakes (S3). |
| 4. Queried with declarative SQL (`SELECT ... FROM`). | 4. Queried with MQL, XPath, XQuery, JSON parsers. | 4. Queried with NLP, AI models, regex text search. |
| 5. Rigid; hard to modify table schema. | 5. Very flexible; tags can change per record. | 5. Completely flexible raw binary files. |
| 6. Examples: Student mark sheet table, bank accounts. | 6. Examples: JSON documents, XML files, BSON logs. | 6. Examples: Video files (.mp4), audio, scanned PDFs. |

---

#### Q4.5: Write MongoDB queries for the following requirements: `[Tier 1 - 2/2 Papers: W25 Q4(b), S26 Q4(b)]`
**Collection:** `students` `{ rollNo, name, branch, marks, address: { city, pin } }`

```javascript
// 1. Display all students in the "IT" branch:
db.students.find({
    branch: "IT"
});

// 2. Display only name and marks of all students (hide _id):
db.students.find(
    {},
    {
        name: 1,
        marks: 1,
        _id: 0
    }
);

// 3. Find students who scored marks greater than 85:
db.students.find({
    marks: {
        $gt: 85
    }
});

// 4. Find students living in city "Pune" (Embedded Dot Notation):
db.students.find({
    "address.city": "Pune"
});

// 5. Update Amit's marks to 92:
db.students.updateOne(
    { name: "Amit" },
    {
        $set: {
            marks: 92
        }
    }
);

// 6. Delete student with rollNo = 104:
db.students.deleteOne({
    rollNo: 104
});

// 7. (Bonus Backup) Sort students by marks in descending order:
db.students.find().sort({
    marks: -1
});

// 8. (Bonus Backup) Count total students in the "CO" branch:
db.students.countDocuments({
    branch: "CO"
});
```

---

#### Q4.5b: Write a MongoDB query using find() function with query Criteria. `[Tier 1 - S26 Q3(b)]`

*(MSBTE Summer 2026 Q3(b) [4 Marks] — Model Answer with Marking Scheme)*

**1. General Syntax of `find()` with Criteria (1 Mark):**
The `find()` function queries documents matching criteria filters:
```javascript
db.collection.find(
    { <field>: { <operator>: <value> } },
    { <field1>: 1, <field2>: 1, _id: 0 }
).pretty();
```

**2. Comparison Query Criteria (1.5 Marks):**
Used to compare document field values against target values:
- **Greater Than or Equal to (`$gte`):**
```javascript
// Find all employees with salary >= 50000:
db.emp.find({
    salary: {
        $gte: 50000
    }
}).pretty();
```
- **Matches Any Value in Array (`$in`):**
```javascript
// Find employees located in Pune, Mumbai, or Nagpur:
db.emp.find({
    city: {
        $in: ["Pune", "Mumbai", "Nagpur"]
    }
}).pretty();
```
- **Not Equal to (`$ne`):**
```javascript
// Find employees whose department is NOT "Sales":
db.emp.find({
    dept: {
        $ne: "Sales"
    }
}).pretty();
```

**3. Logical Query Criteria (1.5 Marks):**
Combines multiple query conditions using Boolean logic:
- **Logical AND (`$and`):** Matches documents satisfying all conditions:
```javascript
// Find employees in "CO" department AND salary > 60000:
db.emp.find({
    $and: [
        { dept: "CO" },
        { salary: { $gt: 60000 } }
    ]
}).pretty();
```
- **Logical OR (`$or`):** Matches documents satisfying at least one condition:
```javascript
// Find employees in "IT" department OR experience >= 5 years:
db.emp.find({
    $or: [
        { dept: "IT" },
        { experience: { $gte: 5 } }
    ]
}).pretty();
```
- **Logical NOR (`$nor`):** Matches documents failing all conditions:
```javascript
// Find employees NOT in "Sales" NOR having status "Resigned":
db.emp.find({
    $nor: [
        { dept: "Sales" },
        { status: "Resigned" }
    ]
}).pretty();
```

**4. Element & Field Existence Criteria (Extra Safety Points):**
- **Field Existence (`$exists`):**
```javascript
// Find documents where the 'bonus' field exists:
db.emp.find({
    bonus: {
        $exists: true
    }
}).pretty();
```
- **BSON Data Type Matching (`$type`):**
```javascript
// Find documents where 'age' is stored as a 32-bit integer:
db.emp.find({
    age: {
        $type: "int"
    }
}).pretty();
```

---

#### Q4.6: Explain the MongoDB Aggregation Pipeline with a neat diagram and describe any four stages. `[Tier 1 - W25 Q4(c), S26 Q4(c)]`

**1. Definition:**
- The **Aggregation Pipeline** is a multi-stage framework where documents pass through a sequence of processing steps to be filtered, transformed, grouped, and calculated into summarized results.

**2. Architecture Flow Diagram:**
```text
  [ Collection Documents ]
             │
             ▼
     ┌───────────────┐
     │ 1. $match     │  <-- Filters matching documents (SQL WHERE)
     └───────┬───────┘
             ▼
     ┌───────────────┐
     │ 2. $group     │  <-- Groups documents & aggregates ($sum, $avg)
     └───────┬───────┘
             ▼
     ┌───────────────┐
     │ 3. $sort      │  <-- Reorders documents (SQL ORDER BY)
     └───────┬───────┘
             ▼
     ┌───────────────┐
     │ 4. $project   │  <-- Selects & reshapes output fields (SQL SELECT)
     └───────┬───────┘
             ▼
      [ Final Result ]
```

**3. Key Pipeline Stages (6 Stages Provided for Extra Choice):**
1. **`$match`:** Filters documents based on conditions (equivalent to SQL `WHERE`).
2. **`$group`:** Groups documents by a specific key (`_id`) and computes accumulator expressions (`$sum`, `$avg`, `$min`, `$max`).
3. **`$sort`:** Reorders documents in ascending (`1`) or descending (`-1`) sequence (equivalent to SQL `ORDER BY`).
4. **`$project`:** Selects, excludes, or computes new fields for the final output (equivalent to SQL `SELECT`).
5. **`$unwind`:** Deconstructs an array field from input documents to output a document for each array element.
6. **`$limit` / `$skip`:** Restricts the number of output documents (`$limit`) or skips a specified count (`$skip`).

**4. Key Accumulator Operators (Extra Backup Points):**
- `$sum`: Adds numerical values or counts documents (`{ $sum: 1 }`).
- `$avg`: Calculates arithmetic mean.
- `$max` / `$min`: Returns highest or lowest value.
- `$push` / `$addToSet`: Builds an array of values from grouped documents.

---

#### Q4.7: Map SQL clauses to MongoDB Aggregation Pipeline stages and accumulators. `[Tier 1 - W25 Q4(c), S26 Q4(c)]`

*(8 mapping rows provided for safety)*

| SQL Clause / Function | MongoDB Aggregation Equivalent | Purpose |
| :--- | :--- | :--- |
| `WHERE condition` | `{ $match: { <condition> } }` | Filters input documents before grouping. |
| `GROUP BY column` | `{ $group: { _id: "$column" } }` | Partitions documents by key value. |
| `SELECT col1, col2` | `{ $project: { col1: 1, col2: 1 } }` | Specifies output fields. |
| `ORDER BY col DESC` | `{ $sort: { col: -1 } }` | Sorts output in descending order. |
| `LIMIT n` | `{ $limit: n }` | Restricts output row count. |
| `COUNT(*)` | `{ $count: "total" }` or `{ $sum: 1 }` | Counts qualifying records. |
| `AVG(col)` | `{ $avg: "$col" }` | Computes average value. |
| `SUM(col)` | `{ $sum: "$col" }` | Calculates total sum. |

---

#### Q4.8: Consider the `Inventory` collection with documents `{ item, qty, status }`. Write MongoDB queries to: `[Tier 1 - W25 Q4(b), S26 Q4(b)]`

```javascript
// 1. Status is either "A" or "G" (using $or or $in):
db.Inventory.find({
    $or: [
        { status: "A" },
        { status: "G" }
    ]
});
// Or using $in:
db.Inventory.find({
    status: {
        $in: ["A", "G"]
    }
});

// 2. Display all documents formatted in readable JSON:
db.Inventory.find().pretty();

// 3. Display documents where status equals "D":
db.Inventory.find({
    status: "D"
});

// 4. Calculate total quantity for each status using aggregation:
db.Inventory.aggregate([
    {
        $group: {
            _id: "$status",
            totalQty: {
                $sum: "$qty"
            }
        }
    }
]);

// 5. (Bonus Backup) Find items with quantity greater than 50:
db.Inventory.find({
    qty: {
        $gt: 50
    }
});
```

---

#### Q4.9: Consider a `students` collection with documents `{ name, department, marks, city }`. Write MongoDB aggregation pipelines to: `[Tier 1 - Aggregation Practice]`

```javascript
// 1. Count total students in the collection:
db.students.aggregate([
    {
        $count: "totalStudents"
    }
]);

// 2. Calculate overall average marks of all students (_id: null = all documents):
db.students.aggregate([
    {
        $group: {
            _id: null,
            avgMarks: {
                $avg: "$marks"
            }
        }
    }
]);

// 3. Find department-wise student count ($sum: 1):
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            count: {
                $sum: 1
            }
        }
    }
]);

// 4. Find department-wise average marks:
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            avgMarks: {
                $avg: "$marks"
            }
        }
    }
]);

// 5. Find highest marks in college:
db.students.aggregate([
    {
        $group: {
            _id: null,
            maxMarks: {
                $max: "$marks"
            }
        }
    }
]);

// 6. Display top 2 students by marks:
db.students.aggregate([
    {
        $sort: {
            marks: -1
        }
    },
    {
        $limit: 2
    }
]);
```

---

#### Q4.10: Explain MongoDB Client-Server Architecture with a neat diagram. `[Tier 2 - Client-Server Architecture]`

**1. Neat Architecture Diagram:**

![MongoDB Client-Server Architecture](assets/mongodb_client_server_architecture.png)
*Figure Q4.10: MongoDB Client-Server Architecture (Client Layer, TCP/IP Port 27017, and mongod Server Daemon)*

**2. Detailed Explanation of Architectural Components:**
1. **Client Tier:**
   - **`mongosh` (MongoDB Shell):** Interactive JavaScript command-line terminal used by administrators and developers to run queries, configure replica sets, and test aggregation pipelines.
   - **MongoDB Compass:** Official GUI client for visual document exploration, schema visualization, and performance indexing.
   - **Application Drivers:** Official language libraries (e.g., PyMongo for Python, Mongoose for Node.js, Java Driver) that convert native programming objects into BSON.
2. **Network Layer:**
   - Clients communicate with the database server over **TCP/IP** on the default port **`27017`**.
   - Data is serialized and transmitted using the high-performance **BSON Wire Protocol**.
3. **Database Server Tier (`mongod` Daemon):**
   - The core background server process that accepts client connections, authenticates users, executes queries, and manages data writes.
4. **Storage Engine Layer (WiredTiger):**
   - **WiredTiger** is the default storage engine providing:
     - **In-Memory Cache:** Keeps frequently accessed data in RAM for instant reads.
     - **Document-Level Concurrency:** Allows multiple clients to write to different documents in the same collection at the same time without table locking.
     - **Data Compression:** Uses Snappy compression to reduce disk storage by up to 70%.
     - **Write-Ahead Journal:** Logs writes to disk before committing to prevent data loss on crashes.

---

#### Q4.11: Explain NoSQL Data Modeling: Embedded Documents vs Normalized References with examples. `[Major Syllabus Blindspot - High Risk]`

**1. Embedded Data Model (Denormalization):**
- **Concept:** Related data is stored directly **inside a single parent document** as nested subdocuments (`{}`) or arrays (`[]`).
- **Example:**
  ```json
  {
      "_id": 101,
      "name": "Rahul",
      "address": { "city": "Pune", "pin": 411001 }
  }
  ```
- **Advantages:** Blazing fast read performance; fetches all related data in a **single disk read (zero joins)**.
- **Limitation:** Entire document must fit within MongoDB's **16 MB maximum document size limit**.
- **When to Use:** Best for **1-to-1** and bounded **1-to-Few** relationships where data is always read together.

**2. Referenced Data Model (Normalization):**
- **Concept:** Related data is stored in **separate collections** and linked using document `_id` references (foreign-key style).
- **Example:**
  - `departments` collection: `{ "_id": "D10", "deptName": "CO" }`
  - `students` collection: `{ "_id": 101, "name": "Rahul", "dept_id": "D10" }`
- **Advantages:** Zero data duplication; child records can grow infinitely without hitting the 16 MB limit.
- **Limitation:** Requires multiple application queries or an expensive **`$lookup` stage** to join collections.
- **When to Use:** Best for **1-to-Many (unbounded)** and **Many-to-Many** relationships where entities are updated independently.

**3. Summary Comparison Table (Extra Backup Points):**

| Embedded Data Model | Referenced Data Model |
| :--- | :--- |
| 1. Stored inside a single parent document. | 1. Stored in separate collections linked by ID pointers. |
| 2. Fast single-query read performance (zero joins). | 2. Slower; requires multiple reads or `$lookup`. |
| 3. May have duplicate copies across documents. | 3. Normalized; zero duplicate data. |
| 4. Limited by **16 MB BSON document limit**. | 4. Unlimited growth; documents live separately. |
| 5. Best suited for 1-to-1 and 1-to-Few relationships. | 5. Best suited for 1-to-Many (large) and Many-to-Many relationships. |

---

#### Q4.12: Explain Projection in MongoDB find() queries (Specifying Keys to Return) with syntax, examples, and the non-mixing restriction rule. `[Major Syllabus Blindspot - High Risk]`

**1. Definition & Purpose:**
- **Projection** in MongoDB controls which fields are returned in query results. It filters out unwanted columns, reducing network bandwidth and client memory consumption.

**2. Syntax:**
```javascript
db.collection.find({ <filter_condition> }, { <field1>: 1/0, <field2>: 1/0 });
```
- `1` (or `true`): Explicitly **includes** the field.
- `0` (or `false`): Explicitly **excludes** the field.

**3. Examples:**
```javascript
// Example 1: Return only name and marks:
db.students.find(
    {},
    {
        name: 1,
        marks: 1
    }
);

// Example 2: Return only name and marks, hiding _id:
db.students.find(
    {},
    {
        name: 1,
        marks: 1,
        _id: 0
    }
);

// Example 3: Exclude sensitive password field:
db.users.find(
    {},
    {
        passwordHash: 0
    }
);
```

**4. The Strict Non-Mixing Restriction Rule:**
- In MongoDB, you **cannot mix inclusion (`1`) and exclusion (`0`)** in the same projection object.
- **The Only Exception:** The **`_id` field is the only exception** to this rule. You can set `{ _id: 0 }` to suppress the ID while setting other fields to `1`.
- *Valid:* `{ name: 1, marks: 1, _id: 0 }` ($\checkmark$)
- *Invalid:* `{ name: 1, age: 0 }` ($	imes$ Throws `Cannot do inclusion on field ... in exclusion projection`)

---

## 🧠 Unit V: Data Mining and Warehousing (12 Marks)

### Unit V: 2-Mark Short Questions

#### Q5.1: State the four characteristics of a Data Warehouse. `[Tier 2 - S26 Q5(c)]`
According to W. H. Inmon, a Data Warehouse has four core characteristics:
1. **Subject-Oriented (1/2 Mark):** Organized around major business subjects (Sales, Customer, Product) rather than daily operations.
2. **Integrated (1/2 Mark):** Combines data from multiple different sources into a single consistent format.
3. **Time-Variant (1/2 Mark):** Stores historical data over time (5–10 years) for trend analysis.
4. **Non-Volatile (1/2 Mark):** Loaded data is read-only and is **never changed or deleted** during routine operations.

#### Q5.2: What is ETL? State its three components. `[Major Syllabus Blindspot - High Risk]`
- **Definition (1/2 Mark):** **ETL** is the software process that collects data from operational systems and loads it into a Data Warehouse.
- **Three Components (1.5 Marks):**
  1. **E – Extraction:** Fetching raw data from different source systems (databases, flat files).
  2. **T – Transformation:** Cleaning, standardizing, and organizing raw data.
  3. **L – Loading:** Inserting the transformed data into the target Data Warehouse.

#### Q5.3: Differentiate between Classification and Clustering. `[Tier 2 - W25 Q5(c)]`

| Classification | Clustering |
| :--- | :--- |
| 1. Operates under **Supervised Learning** paradigm. | 1. Operates under **Unsupervised Learning** paradigm. |
| 2. Target classes are **predefined** (e.g., Pass/Fail). | 2. No predefined classes; groups are discovered dynamically. |
| 3. Requires labeled training data to learn patterns. | 3. Works directly on raw, unlabeled data. |
| 4. Algorithms: Decision Trees, Naive Bayes, k-NN. | 4. Algorithms: **K-Means**, Hierarchical Clustering. |

*(Any two points = 2 Marks; all four for full answer)*

---

### Unit V: 4-Mark & 6-Mark Long Questions (With Extra Backup Points)

#### Q5.4: Draw and explain the Components and Architecture of a Data Warehouse. `[Tier 1 - 2/2 Papers: S26 Q5(a) 6M, W25 Q2(d) 4M, W25 Q5(a) 4M]`

**1. Enterprise Architecture & Components Diagram (2 Marks):**

![Enterprise Data Warehouse Components](assets/data_warehouse_architecture.png)
*Figure Q5.4: Enterprise Data Warehouse Components & Architecture (Data Sources -> Staging Area -> Storage Layer -> Presentation Layer)*

**2. Detailed Explanation of the Four Components (3–4 Marks):**
1. **Data Sources Layer:**
   - Ingests raw operational data from diverse organizational channels:
     - **CRMs & ERPs:** Daily business customer, supply chain, and billing records.
     - **SQL & NoSQL Databases:** Transactional databases (Oracle, MySQL, MongoDB).
     - **IoT Devices:** Real-time sensor feeds, telemetry, machine event logs.
     - **Social Media & Websites:** Customer reviews, clickstreams, social sentiment.
     - **Spreadsheets & Flat Files:** Departmental Excel sheets, CSV files.
2. **Staging Area (ETL Process):**
   - A dedicated temporary database staging area where incoming raw data is processed before permanent loading.
   - Executes **ETL (Extract, Transform, Load)**: cleans corrupt data, handles null values, converts date/currency formats, and removes duplicate rows.
3. **Storage Layer:**
   - **Central Data Warehouse:** Consolidates clean historical data across the enterprise into optimized relational storage (loaded from staging via high-speed **ELT**).
   - **Data Marts:** Smaller, departmental data subsets (Sales Mart, HR Mart, Finance Mart) for fast local querying without scanning the entire warehouse.
   - **Metadata Manager:** The central directory managing "data about data" — tracking table schemas, data origins, mapping rules, refresh cycles, and security permissions.
4. **Presentation Layer (Accessed via APIs & SQL):**
   - The user-facing analytics layer:
     - **BI Tools:** Visual dashboards (Power BI, Tableau) for executive analytics.
     - **Reporting Tools:** Tabular reports for daily operational monitoring.
     - **Business Applications:** Connects enterprise apps directly via **APIs**.
     - **Operational Systems:** Downstream automated systems and predictive ML engines executing **SQL** queries.

**3. Three-Tier Architecture Mapping (For 3-Tier Exam Questions):**
*(If the question specifically asks for "Explain 3-Tier Architecture", map the diagram as follows):*

| Tier in 3-Tier Model | Corresponding Components in Diagram | Primary Function & Technology |
| :--- | :--- | :--- |
| **1. Bottom Tier** *(Database Server)* | **Data Sources + Staging Area + Storage Layer** (Central DW & Metadata) | Physical database servers storing consolidated, cleaned historical data. |
| **2. Middle Tier** *(OLAP Server)* | **OLAP Engine + Departmental Data Marts** | Converts raw tables into **Multidimensional Data Cubes** via **ROLAP**, **MOLAP**, or **HOLAP**. |
| **3. Top Tier** *(Front-End Layer)* | **Presentation Layer** (BI Tools, Reporting, Business Apps) | Front-end interface for decision-makers (Power BI, dashboards, SQL query tools). |

---

#### Q5.5: Numerical Problem on Confusion Matrix and Accuracy. `[Tier 2 - Model Practice]`
**Problem Statement:** A classifier tested on **200 cases** produced: $TP = 80, TN = 90, FP = 10, FN = 20$. Calculate: (1) Classification Accuracy, (2) Precision, (3) Error Rate.

**Model Answer:**
1. **Given Data:**
   - True Positives ($TP$) = $80$
   - True Negatives ($TN$) = $90$
   - False Positives ($FP$) = $10$
   - False Negatives ($FN$) = $20$
   - Total Cases ($N$) = $80 + 90 + 10 + 20 = 200$

2. **Accuracy Calculation:**
   $$	ext{Accuracy} = rac{TP + TN}{TP + TN + FP + FN} = rac{80 + 90}{200} = rac{170}{200} = \mathbf{0.85 \implies 85\%}$$

3. **Precision Calculation:**
   $$	ext{Precision} = rac{TP}{TP + FP} = rac{80}{80 + 10} = rac{80}{90} = \mathbf{0.8889 \implies 88.89\%}$$

4. **Error Rate (Misclassification Rate) (Extra Backup Point):**
   $$	ext{Error Rate} = rac{FP + FN}{N} = rac{10 + 20}{200} = rac{30}{200} = \mathbf{0.15 \implies 15\%}$$
   *(Notice: $	ext{Accuracy} + 	ext{Error Rate} = 85\% + 15\% = 100\%$).*

---

#### Q5.6: Numerical Problem on Association Rules (Support & Confidence). `[Major Syllabus Blindspot - High Risk]`
**Problem Statement:** In **1,000 transactions**, **200 contain Milk**, **300 contain Bread**, and **150 contain both Milk and Bread**. Calculate Support and Confidence for the rule $	ext{Milk} \implies 	ext{Bread}$.

**Model Answer:**
1. **Given Data:**
   - Total Transactions ($N$) = $1,000$
   - Transactions with Milk = $200$
   - Transactions with Bread = $300$
   - Transactions with both Milk and Bread = $150$

2. **Support Calculation:**
   $$	ext{Support}(	ext{Milk} \implies 	ext{Bread}) = rac{	ext{Transactions with both Milk and Bread}}{N} = rac{150}{1000} = \mathbf{0.15 \implies 15\%}$$

3. **Confidence Calculation:**
   $$	ext{Confidence}(	ext{Milk} \implies 	ext{Bread}) = rac{	ext{Transactions with both Milk and Bread}}{	ext{Transactions with Milk}} = rac{150}{200} = \mathbf{0.75 \implies 75\%}$$

4. **Interpretation (Extra Backup Point):**
   - **Support (15%):** Out of all customer purchase baskets, $15\%$ contain both Milk and Bread.
   - **Confidence (75%):** When a customer purchases Milk, there is a **$75\%$ probability** that they will also purchase Bread.

---

#### Q5.7: Explain Decision-Tree Classifiers: Anatomy, IF-THEN Rules, and Pros/Cons. `[Major Syllabus Blindspot - High Risk]`

**1. Concept & Definition:**
- A **Decision Tree** is a supervised classification model that structures decision logic into an intuitive flowchart-like tree structure.

**2. Structural Anatomy (4 Core Elements):**
1. **Root Node:** The topmost node in the tree that tests the first, most influential attribute across the entire dataset.
2. **Decision Nodes (Internal Nodes):** Intermediate test nodes representing attribute checks (e.g., `Attendance >= 75%`).
3. **Branches / Edges:** Paths leading out of a node that represent the outcome of a test (`Yes` or `No`).
4. **Leaf Nodes (Terminal Nodes):** Bottom-most nodes holding final predicted discrete **Class Labels** (`Pass` or `Fail`).

**3. Neat Decision Tree Diagram:**
```text
                 [ Attendance >= 75% ]  <-- Root Node
                      /                          (Yes)/            \(No)
                    ▼              ▼
           [ Marks >= 40% ]      [ FAIL ]  <-- Leaf Node
               /                 (Yes)/          \(No)
             ▼            ▼
          [ PASS ]     [ FAIL ]  <-- Leaf Nodes
```

**4. IF-THEN Rule Extraction:**
- Tracing root-to-leaf paths creates simple, human-readable rules:
  - `Rule 1: IF Attendance >= 75% AND Marks >= 40% THEN Result = PASS`
  - `Rule 2: IF Attendance >= 75% AND Marks < 40% THEN Result = FAIL`
  - `Rule 3: IF Attendance < 75% THEN Result = FAIL`

**5. Advantages of Decision Trees (Extra Backup Points):**
1. **Easy to Understand & Interpret:** Can be visualized as a flowchart and explained easily to non-technical users.
2. **Handles Varied Data Types:** Works seamlessly on both numerical and categorical data.
3. **No Data Normalization Required:** Does not require feature scaling or complex data preprocessing.
4. **Fast Prediction Speed:** Making a classification prediction only requires a few simple comparisons down the tree.

**6. Disadvantages of Decision Trees (Extra Backup Points):**
1. **Prone to Overfitting:** Deep trees with many branches memorize noise in training data (solved by **Pruning**).
2. **Instability:** A small change in training data can lead to a completely different tree structure.

---

#### Q5.8: Explain Data Lakehouse Architecture and contrast Data Warehouse vs Data Lake vs Data Lakehouse. `[Tier 3 - S26 Q5(b)]`

**1. Concept & Definition:**
- A **Data Lakehouse** is a modern data management architecture that combines the **low cost and flexibility of a Data Lake** with the **ACID transaction safety, schema enforcement, and fast performance of a Data Warehouse**.

**2. Three Core Architectural Layers:**
1. **Storage Layer:** Stores all data types (structured tables, semi-structured JSON, and raw videos/images) on low-cost cloud object storage (e.g., AWS S3).
2. **Transactional Metadata Layer (Delta Lake / Apache Iceberg):** Brings ACID transaction guarantees to the lake, preventing dirty reads and corrupted writes.
3. **Unified Analytical Engine:** Decoupled compute that runs fast SQL queries for BI dashboards and Python scripts for machine learning from the same data repository.

**3. Comparison Table (Data Warehouse vs Data Lake vs Data Lakehouse):**

*(Write any 4–6 rows in the exam; 7 rows provided for safety)*

| Data Warehouse | Data Lake | Data Lakehouse |
| :--- | :--- | :--- |
| 1. Structured relational tables only. | 1. Structured, semi-structured, and unstructured data. | 1. **All data types** (structured, semi-structured, unstructured). |
| 2. Follows **Schema-on-Write** (must clean data first). | 2. Follows **Schema-on-Read** (raw data stored as-is). | 2. Follows **Curated Multi-Tier** (Bronze $\rightarrow$ Silver $\rightarrow$ Gold). |
| 3. High storage cost (expensive proprietary database disks). | 3. Low storage cost (cloud object storage like S3). | 3. **Low storage cost** (cloud object storage like S3). |
| 4. Full ACID transaction support. | 4. No or limited ACID support. | 4. **Full ACID support (Delta Lake)**. |
| 5. Very fast for SQL queries. | 5. Slower for direct interactive SQL queries. | 5. **Fast for both SQL queries and AI workloads**. |
| 6. Target workload: BI reporting and dashboard analytics. | 6. Target workload: Data science, machine learning, raw log archival. | 6. **Unified BI reporting + Machine Learning AI**. |
| 7. Examples: Snowflake, Teradata, Oracle Exadata. | 7. Examples: Amazon S3, Hadoop HDFS, Azure ADLS. | 7. Examples: **Databricks Delta Lake, Apache Iceberg**. |

---

#### Q5.9: Explain the Detailed Functions of ETL Tools: Extraction, Transformation, and Loading. `[Major Syllabus Blindspot - High Risk]`

**1. Data Extraction ($	ext{E}$):**
- Reading raw data from multiple operational source systems (relational databases, flat files, ERP, CRM).
- **Two Extraction Modes:**
  - *Full Extraction:* Extracts the entire dataset on every run.
  - *Incremental Extraction (CDC):* Extracts only records modified, inserted, or deleted since the last ETL run.

**2. Data Transformation ($	ext{T}$):**
- Cleaning and converting raw data into a consistent, warehouse-ready format:
  1. **Data Cleaning:** Eliminating duplicate rows, trimming whitespace, and correcting typographical errors.
  2. **Handling Missing Values:** Replacing `NULL` with default values, mathematical averages, or sentinel flags.
  3. **Format Standardization:** Unifying date formats (e.g., converting all dates to `YYYY-MM-DD`) and codes (`M/F` $
ightarrow$ `Male/Female`).
  4. **Data Aggregation:** Summarizing detailed transactional records into monthly or quarterly totals.
  5. **Data Validation:** Checking business integrity constraints before loading.

**3. Data Loading ($	ext{L}$):**
- Writing the transformed, clean data into target Data Warehouse tables.
  - *Initial Load:* Populating all warehouse tables during first setup.
  - *Incremental Refresh:* Periodically loading new data (daily or weekly batch schedules).

**4. Popular Real-World ETL Tools (Extra Backup Points):**
- Informatica PowerCenter, Talend Data Fabric, Apache NiFi, AWS Glue, Microsoft SSIS.

---

## 🎯 MSBTE Board Exam Answer Presentation Guidelines

1. **State Clear Definitions First:** In 4-mark and 6-mark questions, always start with a clean 2-line definition with key terms in bold.
2. **Draw Neat Box Diagrams:** Use simple pencil-and-ruler block diagrams for architectures (Two-Tier, Parallel DB, Aggregation Pipeline, Data Warehouse).
3. **Use Comparison Tables:** Always present differences in structured tables with a parameter column. Never write comparison answers in long paragraphs.
4. **Step-by-Step Numericals:** Always follow: Given Data $
ightarrow$ Formula $
ightarrow$ Substitution $
ightarrow$ Final Boxed Answer with units.
5. **Accurate Code Syntax:** For MongoDB and XML queries, keep JSON and tags syntactically valid (matching quotes and closed tags).

---

## 🔗 Vault Navigation
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- 🏛️ **Unit 1 Notes:** [[Unit 1 - Database System Architecture]]
- ⚡ **Unit 2 Notes:** [[Unit 2 - Parallel and Distributed Database System]]
- 📦 **Unit 3 Notes:** [[Unit 3 - Object Based Database and XML]]
- 🍃 **Unit 4 Notes:** [[Unit 4 - NoSQL and MongoDB]]
- 🧠 **Unit 5 Notes:** [[Unit 5 - Data Mining and Warehousing]]
- 🧮 **Formula & Numerical Problem Solver:** [[MSBTE Formula & Numerical Problem Solver]]
- 🍃 **MongoDB Practical Reference:** [[MongoDB Commands & Practical Reference]]
- 📅 **Study Schedule:** [[Schedule for W26]]
