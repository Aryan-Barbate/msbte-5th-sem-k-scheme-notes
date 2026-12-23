---
title: "Unit I: Database System Architecture"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 1
unit_name: "Database System Architecture"
weightage_marks: 10
learning_hours: 6
mapped_co: "CO1 - Apply the concept of concurrency control and analyze database architectures."
aliases:
  - "Unit 1"
  - "Database System Architecture"
  - "Concurrency Control & 2PL"
tags:
  - msbte
  - adm
  - unit1
  - semester5
  - diploma
  - concurrency-control
  - two-phase-locking
  - lock-protocols
  - transaction-server
  - data-server
  - centralized-database
---

# 🏛️ Unit - I Database System Architecture

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 10 Marks
> - **Learning Hours:** 06 Hours
> - **Course Outcome:** CO1 — Apply the concept of concurrency control and analyze database architectures.
> - **MSBTE Syllabus Topics:**
>   - **1.1 Concurrency Control Techniques:** Concurrency control protocols: Locked Based protocols, granting of locks, Two Phase Locking protocol
>   - **1.2 Database Model:** Centralized Database System, Server System Architecture, Transaction Server, Data Server
> - **Connected Units:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 2 - Parallel and Distributed Database System]], [[MSBTE Important Question Bank & Model Answers|MSBTE Important Question Bank & Model Answers]], [[MSBTE Formula & Numerical Problem Solver|Formula Solver]].

> [!warning] 🎯 MSBTE Exam Blueprint (10 Marks • 06 Hrs • CO1)
> - **2-Mark Targets:** Define Concurrency Control, ACID properties, Shared ($S$) vs Exclusive ($X$) Lock, Growing vs Shrinking Phase in 2PL, Two-Tier vs Three-Tier model.
> - **4-Mark Targets:** 4 Concurrency Anomalies (Lost Update, Dirty Read, Non-Repeatable Read), Shared vs Exclusive Lock comparison & Compatibility Matrix, Centralized DB architecture, Two-Tier vs Three-Tier Client-Server.
> - **6-Mark Targets:** **Two-Phase Locking (2PL) Protocol** with Lock Point diagram & schedule validation; **Transaction Server vs Data Server Architecture** comparison & diagrams.

> [!tip] 🎯 MSBTE PYQ High-Yield Insights (W25 & S26 Ground Truth)
> - **Unit Weightage:** 10 Marks out of 70 (CO1).
> - **🌟 Tier 1 (Must Master | Recurrence: 2/2 Papers):** **Lock-Based Concurrency Control & Two-Phase Locking (2PL)**. Appeared in W25 Q1/Q5 and S26. Guaranteed scoring target on lock types, compatibility matrix, growing/shrinking phases, and Lock Point.
> - **⚡ Tier 2 (Moderate Priority | Recurrence: 1/2 or Varied):** **Centralized Database Architecture** (tested via architecture diagrams in S26 and client-server in W25); **Transaction Server vs. Data Server Architecture** (tested in S26).
> - **⚠️ Untapped Syllabus Blindspot (Medium Risk):** **Granting of Locks & Lock Table**. W25 tested lock categories and 2PL, but the actual step-by-step lock-granting algorithm and in-memory Lock Table structure remain unasked.
> - **🚫 Scope Guardrail (Excluded Outdated Topic):** W25 Q1(a) asked to *enlist types of concurrency control protocols*. **Do NOT** study validation-based or multiversion timestamp protocols. MSBTE K-Scheme Unit I explicitly restricts scope to **Lock-Based Protocols, Granting of Locks, and Two-Phase Locking**.


---

## 1.1 Concurrency Control Techniques: Concurrency control protocols: Locked Based protocols, granting of locks, Two Phase Locking protocol

### 1.1.1 Concurrency Control Fundamentals & ACID Properties

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Summer 2026 Q1(g) [2 Marks]:** *State any two advantages of Concurrency Control.*
> - **Winter 2025 Q1(a) [2 Marks]:** *Enlist different types of concurrency control protocol.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(g) [2 Marks]
> **Advantages of Concurrency Control (2 Marks):**
> 
> *State any two advantages (1 Mark each):*
> 1. **High System Concurrency & Throughput:** Allows multiple users and transactions to execute concurrently on the database without waiting sequentially, maximizing CPU and resource utilization.
> 2. **Guarantees Data Consistency & Serializability:** Prevents dangerous concurrency anomalies such as Lost Updates, Dirty Reads (uncommitted dependency), and Inconsistent Analysis.
> 3. *(Extra Backup Point)* **Reduced Waiting Time & Low Latency:** Transactions execute with minimal queuing delays, providing fast response times for end users.

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q1(a) [2 Marks]
> **Types of Concurrency Control Protocols (2 Marks):**
> 
> *Enlist any four types (0.5 Mark each):*
> 1. **Lock-Based Protocols:** Transactions acquire locks (Shared or Exclusive) before accessing data items (e.g., Two-Phase Locking / 2PL, Strict 2PL, Rigorous 2PL).
> 2. **Timestamp-Based Protocols:** Uses unique system timestamps to order transaction execution chronologically (e.g., Basic Timestamp Ordering, Thomas Write Rule).
> 3. **Validation-Based (Optimistic) Protocols:** Transactions execute without locking, and validate changes before writing (Read Phase, Validation Phase, Write Phase).
> 4. **Graph-Based (Tree) Protocols:** Uses graph tree ordering of data items to prevent deadlocks without requiring unlocks to be delayed.
> 5. *(Extra Backup Point)* **Multiple Granularity Locking (MGL):** Hierarchical locking using intention locks (IS, IX, SIX).

#### What is Concurrency Control?
In an enterprise multi-user Database Management System (DBMS), hundreds or thousands of users execute transactions simultaneously. 
**Concurrency Control** is the management mechanism in a DBMS that coordinates concurrent transaction execution so that operations from different transactions do not conflict, preventing data corruption and maintaining the **ACID** properties of transactions.

```mermaid
flowchart TD
    T1["Transaction T1 (Transfer)"] --> CCM["🛡️ Concurrency Control Manager"]
    T2["Transaction T2 (Withdrawal)"] --> CCM
    CCM --> DB[("💽 Consistent Database")]
```

#### Summary of ACID Properties
Every transaction processing engine relies on the four classical ACID properties:
1. **Atomicity ("All or Nothing"):** Either all operations of a transaction execute completely to disk, or the entire transaction is rolled back.
2. **Consistency:** A transaction transforms the database from one valid consistent state to another valid consistent state, preserving all integrity constraints.
3. **Isolation:** The intermediate data states of an active transaction remain invisible to other concurrent transactions.
4. **Durability:** Once committed, all data modifications persist permanently, surviving even system crashes or power outages.

---

### 1.1.2 Need for Concurrency Control (Concurrency Anomalies)

> [!tip] 🎯 MSBTE PYQ Reference — Summer 2026 Q1(g) [2 Marks]
> - **Summer 2026 Q1(g) [2 Marks]:** *State any two advantages of Concurrency Control.*
> - **Exam Note:** The primary purpose and advantage of concurrency control is eliminating the 4 concurrency anomalies detailed below and guaranteeing ACID consistency. *(See full [[#1.1.1 Concurrency Control Fundamentals & ACID Properties|Exam-Ready Model Answer]] above).*
Without concurrency control, simultaneous transactions executing on shared data cause **4 major anomalies**:
1. **Lost Update ($W-W$ Conflict):** Two transactions read the same value and both write back updates; the first committed update is overwritten and lost.
2. **Dirty Read ($W-R$ Conflict):** Transaction $T_2$ reads uncommitted data modified by $T_1$, and $T_1$ subsequently rolls back.
3. **Non-Repeatable / Fuzzy Read ($R-W-R$ Conflict):** $T_1$ reads an item twice, while $T_2$ modifies and commits that item between the two reads, yielding two different values.
4. **Inconsistent Analysis (Incorrect Summary):** An aggregate query ($\text{SUM}, \text{AVG}$) reads some values before and some after another transaction transfers funds between accounts.

---

### 1.1.3 Lock-Based Concurrency Control Protocols

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Winter 2025 Q1(g) [2 Marks]:** *Define Lock and list its categories.*
> - **Winter 2025 Q5(b) [6 Marks]:** *Define lock. Explain two phase locking protocol with example.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q1(g) [2 Marks]
> **Definition & Categories of Locks (2 Marks):**
> 
> - **Definition of Lock (1 Mark):** A Lock is a synchronization variable associated with a data item that determines whether a transaction is permitted to read or modify that item.
> - **Categories of Locks (1 Mark):**
>   1. **Shared Lock ($S$-Lock / Read Lock):** Allows transactions to **read** the data item only. Multiple transactions can hold $S$-locks on the same item simultaneously.
>   2. **Exclusive Lock ($X$-Lock / Write Lock):** Allows both **read and write (modify/delete)** operations. Only one transaction can hold an $X$-lock at any time; all other lock requests are blocked.

#### What is a Lock?
A **Lock** is a synchronization variable associated with a data item that determines whether a transaction is permitted to read or modify that item.
The DBMS **Lock Manager** is the subsystem responsible for granting, denying, tracking, and releasing locks.

#### Types of Locks (Shared vs. Exclusive)

#### 1. Shared Lock ($S$-Lock / Read Lock)
- **Notation:** $S(Q)$ or `lock-S(Q)`
- **Purpose:** Acquired when a transaction only needs to **read** the contents of data item $Q$.
- **Sharing Rule:** **Multiple transactions** can simultaneously hold shared locks on the same data item. No transaction is allowed to write data while a shared lock is active.

#### 2. Exclusive Lock ($X$-Lock / Write Lock)
- **Notation:** $X(Q)$ or `lock-X(Q)`
- **Purpose:** Acquired when a transaction intends to **modify** (insert, update, or delete) data item $Q$.
- **Exclusion Rule:** Only **one transaction** can hold an exclusive lock on data item $Q$ at any given moment. No other transaction can hold an $S$-lock or an $X$-lock on that item until the exclusive lock is released.

#### Shared Lock ($S$) vs. Exclusive Lock ($X$) Comparison Table

| Shared Lock ($S$-Lock) | Exclusive Lock ($X$-Lock) |
| :--- | :--- |
| 1. Permits read operations only (`SELECT`). | 1. Permits both read and write operations (`INSERT`, `UPDATE`, `DELETE`). |
| 2. Denoted as $S(A)$ or `lock-S(A)`. | 2. Denoted as $X(A)$ or `lock-X(A)`. |
| 3. **Multiple transactions** can hold $S$-locks on the same data item simultaneously. | 3. **Exactly one transaction** can hold an $X$-lock on a data item at a time. |
| 4. **Compatible ($\checkmark$)** with other Shared ($S$) locks. | 4. **Incompatible ($\times$)** with Shared ($S$) locks. |
| 5. **Incompatible ($\times$)** with Exclusive ($X$) locks. | 5. **Incompatible ($\times$)** with other Exclusive ($X$) locks. |
| 6. Can be upgraded to an $X$-lock if no other $S$-locks exist. | 6. Can be downgraded to an $S$-lock. |

---

### 1.1.4 Lock Compatibility Matrix

The **Lock Compatibility Matrix** governs the decision-making of the Lock Manager whenever a transaction requests a lock on a data item.

| Requested Mode $\downarrow$ \ Currently Held Mode $\rightarrow$ | Shared Lock ($S$) | Exclusive Lock ($X$) |
| :--- | :---: | :---: |
| **Shared Lock ($S$)** | **Compatible ($\text{True} / \checkmark$)** | **Incompatible ($\text{False} / \times$)** |
| **Exclusive Lock ($X$)** | **Incompatible ($\text{False} / \times$)** | **Incompatible ($\text{False} / \times$)** |

### Explanation of the 4 Matrix Outcomes:
1. **$S + S \implies \text{GRANTED}$:** Multiple readers do not conflict with each other because reading data leaves it unmodified.
2. **$S + X \implies \text{WAIT}$:** If a writer holds an exclusive lock, a reader cannot be granted a shared lock, because doing so would lead to reading uncommitted (dirty) data.
3. **$X + S \implies \text{WAIT}$:** If one or more readers hold shared locks, a writer cannot acquire an exclusive lock, because modifying the item would violate isolation for active readers.
4. **$X + X \implies \text{WAIT}$:** Two transactions cannot hold exclusive locks on the same item simultaneously, as this would cause lost updates and write-write conflicts.

---

### 1.1.5 Granting of Locks & The Lock Table

> [!warning] ⚠️ MSBTE Syllabus Blindspot (Untapped in PYQs — Medium Risk Exam Target)
> - **Examiner Angle:** Explain the granting of locks mechanism in DBMS. Draw and explain the Lock Table data structure.
> - **Must-Know Items:** Lock Table in-memory hash table entries (Data Item ID, Lock Mode granted, Holding transaction list, FIFO waiting queue); 4-step lock evaluation logic (Grant immediately if free or compatible; else Enqueue and block).

#### Lock Table Architecture
The **Lock Table** is an in-memory hash table maintained by the DBMS Lock Manager. Each entry in the lock table records:
1. The **Data Item ID / Name**.
2. The **Lock Mode Granted** (Shared or Exclusive).
3. The list of **Holding Transactions**.
4. The FIFO **Waiting Queue** of blocked transactions and their requested modes.

#### Example Lock Table Structure:
| Data Item | Current Mode | Holding Transaction(s) | Waiting Queue (FIFO) |
| :---: | :---: | :---: | :--- |
| **Account $A$** | Shared ($S$) | $T_1, T_3$ | $\langle T_4, X \rangle \rightarrow \langle T_5, S \rangle$ |
| **Account $B$** | Exclusive ($X$) | $T_2$ | $\langle T_6, X \rangle$ |
| **Account $C$** | Shared ($S$) | $T_7$ | $\emptyset$ (Empty) |

#### Lock Granting Mechanism & Flowchart
When a transaction $T_i$ requests a lock on data item $Q$:
1. The Lock Manager checks the Lock Table for item $Q$.
2. If $Q$ is not currently locked, the lock is **granted immediately**, and $T_i$ is recorded as the holder.
3. If $Q$ is locked:
   - If the requested mode is **compatible** with the currently held mode AND the waiting queue for $Q$ is empty, the lock is **granted**.
   - If the requested mode is **incompatible**, or if there is already an incompatible transaction waiting in the queue, $T_i$ is placed into the **waiting queue** and suspended.
4. When a transaction releases a lock (`unlock`), the Lock Manager evaluates the waiting queue and wakes up the next eligible transaction.

```mermaid
flowchart TD
    Start(["Transaction T requests Lock on Item Q"]) --> Check{"Is Item Q already locked?"}
    Check -->|No| Grant["Grant Lock immediately<br>Add T to Lock Table"]
    Check -->|Yes| Comp{"Is requested mode compatible<br>with held mode and queue empty?"}
    Comp -->|Yes| Grant
    Comp -->|No| Wait["Suspend Transaction T<br>Add T to FIFO Waiting Queue"]
    Grant --> Exec["Transaction resumes database operation"]
    Wait --> Blocked["Transaction blocks until unlock notification"]
```

---

### 1.1.6 Two-Phase Locking (2PL) Protocol

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q1(a) [2 Marks]:** *Define Two-Phase Locking protocol.*
> - **Winter 2025 Q5(b) [6 Marks]:** *Define lock. Explain two phase locking protocol with example.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(a) [2 Marks]
> **Definition of Two-Phase Locking (2PL) Protocol (2 Marks):**
> 
> - **Definition (1 Mark):** Two-Phase Locking (2PL) is a concurrency control protocol ensuring that all concurrent schedules are **Conflict Serializable** by requiring that each transaction acquires and releases locks in two distinct, sequential phases:
> - **The Two Phases (1 Mark):**
>   1. *Growing Phase:* The transaction **may obtain locks**, but **cannot release any lock**.
>   2. *Shrinking Phase:* The transaction **may release locks**, but **cannot obtain any new locks**.

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q5(b) [6 Marks]
> **Lock Definition & Two-Phase Locking (2PL) Protocol with Example (6 Marks):**
> 
> **1. Definition of Lock (1 Mark):**
> - A **Lock** is a synchronization variable associated with a data item that determines whether a transaction is permitted to read or modify that item.
> 
> **2. The Two-Phase Locking (2PL) Protocol (3 Marks):**
> - **Phase 1: Growing Phase:** The transaction acquires all necessary locks step-by-step. **No lock can be released** in this phase.
> - **Lock Point:** The exact instant when the transaction acquires its very last lock and holds maximum locks.
> - **Phase 2: Shrinking Phase:** The transaction releases locks one-by-one. **No new lock can be acquired** in this phase.
> 
> **Minimal Exam Diagram (1 Mark):**
> ```text
> Number of ▲              [ LOCK POINT ]
> Locks     │                    ▼
> Held      │                   ╱ ╲
>           │   GROWING        ╱   ╲     SHRINKING
>           │    PHASE        ╱     ╲      PHASE
>           │  (Acquiring)   ╱       ╲  (Releasing)
>           │               ╱         ╲
>           └──────────────┴───────────┴─────────────► Time
>                     Lock-Point  End of Txn
> ```
> 
> **3. Complete Example of 2PL (1 Mark):**
> Consider transaction $T_1$ transferring ₹500 from Account $A$ to Account $B$:
> ```text
> 1. Lock-X(A)      <-- Growing Phase begins
> 2. Read(A); A = A - 500; Write(A)
> 3. Lock-X(B)      <-- LOCK POINT (final lock acquired)
> 4. Read(B); B = B + 500; Write(B)
> 5. Unlock(A)      <-- Shrinking Phase begins (no more locks allowed)
> 6. Unlock(B)
> ```
> 
> **4. Major Sub-Forms / Variants of 2PL (Extra Backup Points):**
> - *Strict 2PL:* Holds all **Exclusive ($X$) locks** until commit/abort. **Prevents Cascading Rollbacks**.
> - *Rigorous 2PL:* Holds **all locks ($S$ and $X$)** until commit/abort (most widely used commercially).
> - *Conservative 2PL:* Acquires all required locks *before* execution begins. **Prevents Deadlocks**.

#### Why Simple Locking is Not Enough
Acquiring and releasing locks arbitrarily does not guarantee serializability. If a transaction unlocks an item and later locks another item, other transactions can interleave operations, leading to non-serializable execution schedules. The **Two-Phase Locking (2PL)** protocol was designed to guarantee **Conflict Serializability**.

#### The Fundamental Rule of 2PL
> [!important] The Golden Rule of 2PL
> A transaction must acquire all required locks before releasing any lock. **Once a transaction releases its first lock, it enters the shrinking phase and can NEVER acquire any new lock.**

#### The Two Phases of 2PL (Growing & Shrinking)

```
Locks ▲        **LOCK POINT**
Held  │            ▼
      │           ╱╲
      │  GROWING ╱  ╲ SHRINKING
      │   PHASE ╱    ╲  PHASE
      │        ╱      ╲
      └───────┴────────┴───────► Time
      • Growing: Acquire only (no unlock)
      • Shrinking: Release only (no lock)
```

1. **Phase 1: Growing (Expanding) Phase**
   - The transaction may **acquire** locks (both $S$ and $X$).
   - The transaction **cannot release** any lock.
2. **Lock Point:**
   - The precise point in time when the transaction has acquired the **final lock** it needs, immediately prior to releasing its first lock.
   - The Lock Point defines the exact **serializability order** of transactions in the schedule.
3. **Phase 2: Shrinking (Contracting) Phase**
   - The transaction may **release** locks (`unlock`).
   - The transaction **cannot acquire** any new lock under any circumstances.


#### Valid 2PL vs. Invalid 2PL Schedules

#### ✅ Valid 2PL Schedule:
```sql
-- Transaction T1 adheres to 2PL:
lock-S(A);      -- Growing Phase
lock-X(B);      -- Growing Phase
-- [LOCK POINT REACHED]
Read(A);
Write(B);
unlock(A);      -- Enters Shrinking Phase
unlock(B);      -- Shrinking Phase (No new locks requested)
```

#### ❌ Invalid (Non-2PL) Schedule:
```sql
-- Transaction T2 violates 2PL:
lock-S(A);      -- Growing Phase
Read(A);
unlock(A);      -- Enters Shrinking Phase!
lock-X(B);      -- ❌ ERROR! Violated 2PL! Cannot acquire lock after unlock!
Write(B);
unlock(B);
```

#### Comprehensive Comparison: Valid 2PL vs. Invalid 2PL

| Valid 2PL Schedule | Invalid (Violated) 2PL Schedule |
| :--- | :--- |
| 1. Strictly separated into a Growing phase followed by a Shrinking phase. | 1. Violates phase separation; locks are acquired after earlier locks have been released. |
| 2. Acquiring a new lock after an unlock is **never allowed**. | 2. Acquires a new lock after an unlock operation has already occurred. |
| 3. **Guarantees Conflict Serializability.** | 3. Provides **no serializability guarantee**; may produce inconsistent results. |
| 4. Produces an acyclic precedence graph (no cycles). | 4. Precedence graph may contain directed cycles (non-serializable). |

> [!note] Deadlocks in 2PL
> While 2PL guarantees serializability, basic 2PL **does not prevent deadlocks**. If transaction $T_1$ holds a lock on $A$ and requests $B$, while $T_2$ holds a lock on $B$ and requests $A$, both transactions will wait forever unless a deadlock detection or prevention mechanism intervenes.

---

### 1.1.7 Solved Numerical & Logical Step-by-Step Problems (Locking & 2PL)

### 🧮 Problem 1: Lock Compatibility and Granting Evaluation
**Problem Statement:**
Consider a database with data items $A$ and $B$. Initially, no locks are held. Evaluate the outcome (Granted or Wait) for each request in the following sequential stream:
1. $T_1$ requests $S(A)$
2. $T_2$ requests $S(A)$
3. $T_3$ requests $X(A)$
4. $T_4$ requests $X(B)$
5. $T_5$ requests $S(B)$

#### Step-by-Step Solution:
- **Request 1 ($T_1 \rightarrow S(A)$):** Item $A$ is free. Lock is **GRANTED**. ($A$ is held in Shared mode by $T_1$).
- **Request 2 ($T_2 \rightarrow S(A)$):** Item $A$ is held in $S$-mode by $T_1$. From Lock Compatibility Matrix: $S + S \implies \text{Compatible}$. Lock is **GRANTED**. ($A$ is held in Shared mode jointly by $T_1, T_2$).
- **Request 3 ($T_3 \rightarrow X(A)$):** Item $A$ is held in $S$-mode by $T_1, T_2$. From Lock Compatibility Matrix: $X + S \implies \text{Incompatible}$. Lock is **DENIED / WAIT**. ($T_3$ is placed into the waiting queue for $A$).
- **Request 4 ($T_4 \rightarrow X(B)$):** Item $B$ is completely free. Lock is **GRANTED**. ($B$ is held in Exclusive mode by $T_4$).
- **Request 5 ($T_5 \rightarrow S(B)$):** Item $B$ is held in $X$-mode by $T_4$. From Lock Compatibility Matrix: $S + X \implies \text{Incompatible}$. Lock is **DENIED / WAIT**. ($T_5$ is placed into the waiting queue for $B$).

---

### 🧮 Problem 2: Two-Phase Locking (2PL) Protocol Validation
**Problem Statement:**
Determine whether the following transaction schedule satisfies the Two-Phase Locking (2PL) protocol:
$$T_1: \text{lock-S}(A) \rightarrow \text{Read}(A) \rightarrow \text{unlock}(A) \rightarrow \text{lock-X}(B) \rightarrow \text{Write}(B) \rightarrow \text{unlock}(B)$$

#### Solution & Justification:
1. **Analysis of Operations:**
   - Operation 1: $\text{lock-S}(A)$ $\implies$ Transaction is in the **Growing Phase**.
   - Operation 2: $\text{Read}(A)$ $\implies$ Read operation performed.
   - Operation 3: $\text{unlock}(A)$ $\implies$ First unlock operation executed. **Transaction enters the Shrinking Phase.**
   - Operation 4: $\text{lock-X}(B)$ $\implies$ Transaction attempts to acquire an exclusive lock on $B$.
2. **Evaluation:**
   - According to the fundamental rule of 2PL: *Once a transaction releases any lock, it can never acquire another lock.*
   - Here, $\text{lock-X}(B)$ occurs **after** $\text{unlock}(A)$.
3. **Conclusion:**
   - **This schedule is INVALID under 2PL (Violates 2PL).** It does not guarantee conflict serializability.
   - **Corrected 2PL Schedule:**
      $$\text{lock-S}(A) \rightarrow \text{lock-X}(B) \rightarrow \text{Read}(A) \rightarrow \text{Write}(B) \rightarrow \text{unlock}(A) \rightarrow \text{unlock}(B)$$

## 1.2 Database Model: Centralized Database System, Server System Architecture, Transaction Server, Data Server

**Database Model** encompasses the structural architecture and deployment models used by modern enterprise databases:
1. **Centralized Database Systems**
2. **Server System Architecture**
3. **Transaction Server**
4. **Data Server**

---

### 1.2.1 Centralized Database Systems

> [!note] 🎯 MSBTE PYQ — Tier 2 (Moderate Priority | Recurrence: Tested in S26 & W25)
> - **Summer 2026 Q2(a) [4 Marks]:** *Explain the architecture of a Centralized Database System with a neat diagram.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q2(a) [4 Marks]
> **Centralized Database Systems (4 Marks):**
> 
> **1. Architectural Concept (1 Mark):**
> - A centralized database system runs entirely on a **single central computer system** (server or mainframe) and does not interact with other computer systems across a distributed network for database processing.
> - All DBMS components—query optimizer, lock manager, buffer pool, and physical storage—reside on this single central machine.
> 
> **2. Architectural Block Diagram (1 Mark):**
> ```text
>   [ User Terminal 1 ]   [ User Terminal 2 ]   [ User Terminal 3 ]
>            \                     |                    /
>             +--------------------+-------------------+
>                                  |
>                     +-------------------------+
>                     |  CENTRAL SERVER MACHINE |
>                     |  - Central DBMS Engine  |
>                     |  - CPU & Main Memory    |
>                     |  - Shared Disk Storage  |
>                     +-------------------------+
> ```
> 
> **3. Core Operational Features (2 Marks):**
> - **Single System Image:** All users connect to and interact with one unified system.
> - **Shared Hardware:** All query processing, sorting, and joins compete for the central CPU, memory, and disk controllers.
> - **Terminal-Based Access:** Terminals only capture user keystrokes and display characters; the central server performs 100% of the computation.
> 
> **4. Advantages and Disadvantages (Extra Safety Points):**
> - *Advantages (Write any 2-3):*
>   1. **Easy Administration:** Backups, software patches, and security policies are maintained in one physical location.
>   2. **High Security:** Data is localized on one server, reducing risk of network packet sniffing.
>   3. **No Network Bottleneck for Queries:** Table joins happen locally via internal high-speed buses.
> - *Disadvantages (Write any 2-3):*
>   1. **Single Point of Failure (SPOF):** If the central server crashes or loses power, the entire organization stops working.
>   2. **Limited Scalability:** Can only scale vertically (buying larger CPU/RAM), which is expensive and reaches hardware limits.
>   3. **Bottlenecks:** High concurrent user load leads to severe CPU and disk I/O contention.

#### Definition & Architecture
A **Centralized Database System** is a database architecture in which the database management software, database storage, application logic, and transaction processing engine reside entirely on a **single centralized computing machine** (such as a mainframe or central server). Remote or local users access the centralized system through display terminals or client nodes over a network.

```mermaid
flowchart TD
    Term1["🖥️ User Terminal 1"] --> QP["Query Processor"]
    Term2["🖥️ User Terminal 2"] --> QP
    Term3["🖥️ User Terminal 3"] --> QP
    QP --> TM["Transaction and Lock Manager"]
    TM --> BM["Buffer Manager"]
    BM --> Storage[("💽 Centralized Storage")]
```

#### Key Components of Centralized Systems
1. **Users / Terminals:** Dumb terminals or client workstations that handle input/output and presentation only.
2. **Application Programs:** Software programs running directly on the central computer that issue SQL statements.
3. **Central DBMS Engine:** Coordinates query parsing, query optimization, concurrency control, and physical storage.
4. **Central Data Repository:** Single shared disk containing all user tables, indexes, data dictionaries, and transaction logs.
5. **Database Administrator (DBA):** Manages schema definitions, security privileges, and backups from a single central console.

#### Advantages and Disadvantages of Centralized Database Systems

| Advantages | Disadvantages |
| :--- | :--- |
| **No Data Redundancy:** All data resides in one central store, eliminating duplicate, conflicting copies. | **Single Point of Failure (SPOF):** If the central server hardware fails, the entire enterprise halts. |
| **Simplified Security:** Security policies, user roles, and access permissions are configured at one location. | **Performance Bottleneck:** As concurrent users increase, the central CPU and disk I/O become choked. |
| **Easy Backup & Recovery:** Routine database backups are performed centrally without multi-site synchronization. | **High Communication Overhead:** Remote users depend entirely on telecommunication lines to access data. |
| **Strong Consistency:** Concurrency control and lock management run in local server memory with zero network delay. | **Poor Scalability:** Upgrading requires expensive vertical scaling (purchasing a larger mainframe). |

---

### 1.2.2 Client-Server Database Systems (Two-Tier vs. Three-Tier Architecture)

> [!note] 🎯 MSBTE PYQ — Tier 2 (Client-Server Architecture: Two-Tier vs. Three-Tier | Recurrence: 2/2 Papers [W25, S26])
> - **Winter 2025 Q4(b) [4 Marks]:** *Explain two tier client server database model with diagram.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q4(b) [4 Marks]
> **Two-Tier Client-Server Database Model (4 Marks):**
> 
> **1. Architecture Diagram (1.5 Marks):**
> ```text
> +-----------------------------------------------+
> |            CLIENT TIER (Fat Client)           |
> |  - User Interface (UI / Presentation Layer)   |
> |  - Application Programs & Business Logic      |
> +-----------------------------------------------+
>                        |
>                        |  Direct SQL Queries via Network
>                        |  (ODBC / JDBC / Network APIs)
>                        v
> +-----------------------------------------------+
> |         DATABASE SERVER TIER (Data Server)    |
> |  - DBMS Software Engine                       |
> |  - Query Processing & Optimization            |
> |  - Transaction & Concurrency Management       |
> |  - Physical Database Storage & Logs           |
> +-----------------------------------------------+
> ```
> 
> **2. Working & Core Components (1.5 Marks):**
> - In a **Two-Tier Architecture**, processing workload is split directly between two computing layers:
>   1. **Client Tier (Fat / Rich Client):** Runs on client workstations. It contains both the **User Interface (UI)** and the **Business Logic / Application Code**. The client formulates SQL queries and transmits them directly to the database.
>   2. **Database Server Tier:** Dedicated server running the DBMS engine. It receives SQL queries, compiles and optimizes them, enforces relational integrity, manages locks, and writes transactions to disk.
> - **Communication Protocol:** Clients establish direct database connections using standard database connectivity drivers like **ODBC (Open Database Connectivity)** or **JDBC (Java Database Connectivity)**.
> 
> **3. Advantages & Limitations (1 Mark):**
> - **Advantages:**
>   - *Fast Local Response:* User interface rendering and local data validation occur on the client machine without network latency.
>   - *Simple Architecture:* Straightforward to design and deploy for small internal networks (e.g., local clinic, departmental store POS).
> - **Limitations:**
>   - *Maintenance Nightmare:* Any modification to business logic requires reinstalling and upgrading software on every individual client PC.
>   - *Limited Scalability & Security Risk:* Each client holds an open direct database connection and connection credentials, creating security vulnerabilities and capping concurrent users.
> 
> ---
> *(Reference: If asked to "Compare Two-Tier and Three-Tier Architecture", write the comparison table below)*
> 
> | Two-Tier Client-Server Architecture | Three-Tier Client-Server Architecture |
> | :--- | :--- |
> | 1. Consists of **2 layers**: Client Tier and Database Server Tier. | 1. Consists of **3 layers**: Client Tier, Application Server Tier, and Database Tier. |
> | 2. Uses **Fat Client**: Client machine runs both User Interface and Business Logic. | 2. Uses **Thin Client**: Client runs only User Interface (web browser or mobile app). |
> | 3. Business logic resides directly on the **Client Workstation**. | 3. Business logic resides centrally on the **Application Server (Middle Tier)**. |
> | 4. Client connects directly to Database using **ODBC / JDBC**. | 4. Client connects to Application Server via **HTTP / APIs** (never connects directly to Database). |
> | 5. **Lower Security:** Database credentials and connection strings are stored on client machines. | 5. **Higher Security:** Database is completely hidden behind middle-tier firewalls. |
> | 6. **Difficult Maintenance:** Software must be updated manually on every single client PC. | 6. **Easy Maintenance:** Updates are deployed once on the central application server with zero client installation. |
> | 7. **Low Scalability:** Supports limited users ($\le 100\text{–}300$) due to open direct connections. | 7. **High Scalability:** Supports millions of users using **Connection Pooling** and load balancing. |
> | 8. **High Network Traffic:** Raw data tables are sent directly over the network to the client. | 8. **Low Network Traffic:** Application server processes queries and sends only final results. |
> | 9. Examples: Local billing counters, desktop accounting software (e.g., Tally LAN). | 9. Examples: E-Commerce (Amazon), Online Banking, Ticket Booking (IRCTC). |

In a **Client-Server Database System**, processing tasks are distributed between front-end **Client Workstations** and back-end **Database Servers** connected over a network.

#### 1. Two-Tier Client-Server Architecture (Fat Client)

#### Architecture & Working:
In a **Two-Tier Architecture**, the application is divided directly between two physical components:
1. **Client Tier (Fat / Rich Client):** Houses both the **User Interface (Presentation Layer)** and the entire **Business Logic / Application Rules**. The client issues SQL queries directly to the database.
2. **Database Server Tier:** Runs the DBMS engine, handling query execution, transaction processing, concurrency locks, and storage on disk.
- **Communication:** Clients communicate directly with the database server using network database interface protocols such as **ODBC (Open Database Connectivity)** or **JDBC (Java Database Connectivity)**.

![Two-Tier Client-Server Architecture (Fat Client)](assets/two_tier_client_server_architecture.png)
*Figure 1.2: Two-Tier Client-Server Architecture (Fat Client — Model Answer Blueprint)*

#### Advantages and Disadvantages of Two-Tier Architecture:
- **Advantages:**
  - **Rapid Local Response:** UI presentation and form validations occur locally on the client without extra network hops.
  - **Simple Implementation:** Easy to build and deploy for small, departmental workgroups or intranet office networks.
  - **Server Offloading:** Client machines process business rules locally, reducing computation load on the database server.
- **Disadvantages:**
  - **Maintenance Nightmare:** If business rules change, the software must be manually updated and reinstalled on **every single client PC**.
  - **Security Vulnerability:** Direct database credentials and connection strings reside on the client, risking unauthorized data tampering.
  - **Limited Scalability:** Saturated network connections; typical limits of 100–300 simultaneous active connections.

---

#### 2. Three-Tier Client-Server Architecture (Thin Client & Web Architecture)

#### Architecture & Working:
To overcome the severe maintenance, security, and scalability bottlenecks of Two-Tier systems, the **Three-Tier Architecture** introduces an intermediate software layer:
1. **Presentation Tier (Client / Thin Client):** Displays the graphical interface to the end-user (e.g., standard web browser like Chrome or a lightweight mobile app). Contains **no business logic** and issues no direct SQL queries.
2. **Application Tier (Middle / Business Logic Server):** Runs the application server (e.g., Node.js, Spring Boot, Django, Apache Tomcat). Enforces business rules, access control, validations, and translates user actions into optimized SQL queries.
3. **Database Tier (Data Server):** Dedicated database server containing the enterprise database engine, tables, indexes, and logs. It only accepts trusted connections from the Application Server.

![Three-Tier Client-Server Architecture (Thin Client & Web Architecture)](assets/three_tier_client_server_architecture.png)
*Figure 1.3: Three-Tier Client-Server Architecture (Thin Client & Web Model Blueprint)*

#### Advantages and Disadvantages of Three-Tier Architecture:
- **Advantages:**
  - **Centralized Maintenance (Zero Client Deployment):** Business rules and software updates are deployed exclusively on the Application Server. Clients simply refresh their browser without client-side installation.
  - **Superior Security:** Clients have **zero direct access** to the database. The database server sits safely behind internal corporate firewalls.
  - **Massive Scalability & Connection Pooling:** The middle tier utilizes **Connection Pooling** and load balancing across application server farms, effortlessly serving millions of concurrent web users (e.g., Amazon, IRCTC).
  - **Data Abstraction:** Changing the underlying database engine (e.g., migrating from Oracle to PostgreSQL) requires updating only middle-tier adapters without altering client software.
- **Disadvantages:**
  - **Increased Architectural Complexity:** Requires deploying, configuring, and maintaining multiple server environments and network load balancers.
  - **Extra Network Hop:** Every user transaction travels across two network hops (Client $\rightarrow$ Application Server $\rightarrow$ Database Server).

---

#### 3. Comprehensive Comparison: Two-Tier vs. Three-Tier Architecture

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

### 1.2.3 Server System Architecture Overview

In modern multi-user client-server environments, DBMS workloads are divided between **Client Machines** (front-end workstations) and **Server Machines** (back-end database servers).

Depending on how query processing and storage management tasks are partitioned between client and server, Server System Architectures are divided into two primary models:
1. **Transaction Server Architecture (Query Server)**
2. **Data Server Architecture (Storage / Page Server)**

---

### 1.2.4 Transaction Server Architecture (Query Server)

#### Concept & Working
In a **Transaction Server** (also known as a **Query Server**), the client machine sends high-level database queries or transaction requests (e.g., SQL statements, stored procedure calls) over the network to the server.
The **server executes the entire query**: it parses SQL, evaluates query plans, acquires locks, reads disk blocks into its own buffer pool, processes the records, and **sends back only the final result tuples** to the client (**Query Shipping Model**).

```mermaid
sequenceDiagram
    autonumber
    participant Client as 💻 Client
    participant Server as 🏛️ Transaction Server
    participant Disk as 💽 Disk

    Client->>Server: 1. Send SQL Query
    Server->>Disk: 2. Read Data Blocks
    Disk-->>Server: 3. Return Blocks
    Server->>Client: 4. Send Result Rows (Tuples)
```

#### Server Internal Processes
A Transaction Server runs multiple server background processes that share a common memory buffer:
- **Server Processes:** Accept client connections, receive SQL requests, and return query answers.
- **Lock Manager Process:** Maintains the global lock table for concurrency control.
- **Log Writer Process:** Flushes write-ahead log records from memory buffers to persistent disk logs.
- **Buffer Manager Process:** Reads database pages into memory and flushes dirty pages to disk via checkpoints.

#### Advantages and Disadvantages of Transaction Server
- **Advantages:**
  - **Low Network Traffic:** Only filtered result rows are transmitted over the network rather than full disk blocks.
  - **Lightweight Clients (Thin Clients):** Client machines do not need powerful CPUs or large memory capacities.
  - **Centralized Concurrency & Security:** All locks, integrity constraints, and access permissions are managed directly on the server.
- **Disadvantages:**
  - **Server Workload Bottleneck:** The server handles all parsing, optimization, sorting, and execution, making it a computational bottleneck under heavy traffic.

---

### 1.2.5 Data Server Architecture (Storage / Page Server)

#### Concept & Working (Data Server)
In a **Data Server** (also known as a **Storage Server** or **Page Server**), the division of labor is inverted. 
The client machines run the full query processing engine locally. When a client executes a query, it requests **raw data pages or file blocks** from the server (**Data / Page Shipping Model**).
The server simply acts as a high-speed disk and storage manager, **shipping data pages over a high-speed Local Area Network (LAN)** to the client. The client caches these pages in its local memory, evaluates the query, and performs all processing.

```mermaid
sequenceDiagram
    autonumber
    participant Client as 💻 Client
    participant Server as 🏛️ Data Server
    participant Disk as 💽 Disk

    Client->>Server: 1. Request Data Pages
    Server->>Disk: 2. Fetch Pages
    Disk-->>Server: 3. Return Pages
    Server->>Client: 4. Ship Raw Pages
    Note over Client: Client processes locally
```

#### Key Characteristics of Data Server Systems
1. **Page / File Shipping:** The fundamental unit of network communication is a physical data page (e.g., 4 KB or 8 KB) or object, not an SQL query or tuple.
2. **Client-Side Caching:** Clients store retrieved pages in their local RAM cache. If a subsequent query needs the same data, it reads from local cache with zero server communication.
3. **Cache Coherency Protocols:** Because multiple clients cache copies of the same data pages, the server and clients must use cache coherency protocols to ensure that when one client updates a page, other cached copies are invalidated or updated.

#### Advantages and Disadvantages of Data Server
- **Advantages:**
  - **High Performance for Workstations:** Exploits the processing power and local memory of high-performance client workstations (ideal for CAD, CAM, software engineering, and GIS applications).
  - **Reduced Server CPU Load:** The server performs no query parsing or joins; its CPU is free to focus purely on rapid disk I/O and page shipping.
- **Disadvantages:**
  - **Heavy Network Traffic:** Shipping entire data pages requires very high bandwidth (fast LAN).
  - **Complex Cache Coherency:** Keeping client caches consistent when multiple clients write to the same page introduces major protocol overhead.

---

### 1.2.6 Transaction Server vs. Data Server (Core MSBTE Comparison)

> [!important] 🎯 MSBTE PYQ — Tier 2 (Moderate Priority | Recurrence: 1/2 Papers [S26])
> - **Summer 2026 Q4(a) [4 Marks]:** *Differentiate between Transaction Server and Data Server.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q4(a) [4 Marks]
> **Difference between Transaction Server and Data Server Architecture (4 Marks):**
> 
> *(Write any 4 to 6 points in the exam; 9 points provided for safety)*
> 
> | Transaction Server (Query Server) | Data Server (Storage / Page Server) |
> | :--- | :--- |
> | 1. Operates on **Query Shipping**: The server executes the entire query. | 1. Operates on **Data Shipping**: The client executes the entire query locally. |
> | 2. Transfers only **final result rows / tuples** across the network. | 2. Transfers **raw disk pages or blocks** (e.g., 4 KB / 8 KB) across the network. |
> | 3. **Server CPU** performs all query parsing, optimization, and execution. | 3. **Client CPU** performs query parsing, optimization, and filtering in local RAM. |
> | 4. Uses **Thin Clients** (minimal processing power and RAM required). | 4. Requires **Fat Clients** (powerful workstations with large RAM for caching). |
> | 5. **Low Network Traffic:** Only filtered output rows travel over the network. | 5. **High Network Traffic:** Entire data pages travel, even if only one row is needed. |
> | 6. Works efficiently over standard **LAN, WAN, and Internet** connections. | 6. Requires high-speed, dedicated local networks (**Gigabit LAN or SAN**). |
> | 7. Concurrency is managed centrally by a single **Lock Manager on Server**. | 7. Concurrency requires complex distributed **Cache Coherency Protocols**. |
> | 8. Also called **SQL Server** or Query Server model. | 8. Also called **Page Server** or Storage Server model. |
> | 9. Ideal for enterprise web apps, Online Banking, and ERP systems. | 9. Ideal for engineering workstations (CAD/CAM), GIS, and software design. |

---

## 🔗 Vault Navigation & Related Notes
- 📊 **PYQ Master Blueprint:** [[MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|Past Papers Analysis & Master Blueprint]]
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- ➡️ **Next Unit:** [[Unit 2 - Parallel and Distributed Database System|Unit II: Parallel & Distributed Database System]]
- 📝 **Exam Question Bank:** [[MSBTE Important Question Bank & Model Answers#🏛️ Unit I: Database System Architecture (10 Marks)|Unit I Model Answers]]
- 🧮 **Formula & Numerical Problem Solver:** [[MSBTE Formula & Numerical Problem Solver]]
- 📅 **Study Schedule:** [[Schedule for W26]]
