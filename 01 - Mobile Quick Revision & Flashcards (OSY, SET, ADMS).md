---

title: "Mobile Quick Revision & Active-Recall Flashcards (OSY, SET, ADMS)"

semester: "5th Semester (K-Scheme)"

subjects:

  - "Operating System (315319)"

  - "Software Engineering and Testing (315332)"

  - "Advanced Database Management (315324)"

tags:

  - msbte

  - flashcards

  - quick-revision

  - mobile-learning

  - osy

  - set

  - adms

---



# ⚡ Mobile Quick Revision & Flashcards (OSY • SET • ADMS)



> [!info] 📱 Mobile Navigation

> 🏠 [[00 - Mobile Study Hub (OSY, SET, ADMS)|Mobile Hub]] • 📅 [[Schedule for W26|Schedule]] • 🖥️ [[Operating System/00 - Operating System (315319) - Master MOC|OSY MOC]] • 🛠️ [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET MOC]] • 🗄️ [[Advanced Database Management/00 - Advanced Database Management (315324) - Master MOC|ADMS MOC]]



> [!todo]- 📑 Tap to Jump to Any Section (Mobile TOC)

> - **[[#🖥️ Part 1: Operating System (OSY — 315319)|🖥️ Part 1: Operating System (OSY — 315319)]]**

>   - [[#1.1 OSY Master Formulas (Pocket Reference)|1.1 OSY Master Formulas (Pocket Reference)]]

>   - [[#1.2 OSY Tap-to-Reveal Flashcards (High-Frequency Board Qs)|1.2 OSY Tap-to-Reveal Flashcards (High-Frequency Board Qs)]]

> - **[[#🛠️ Part 2: Software Engineering & Testing (SET — 315332)|🛠️ Part 2: Software Engineering & Testing (SET — 315332)]]**

>   - [[#2.1 SET Master Formulas (Pocket Reference)|2.1 SET Master Formulas (Pocket Reference)]]

>   - [[#2.2 SET Tap-to-Reveal Flashcards (High-Frequency Board Qs)|2.2 SET Tap-to-Reveal Flashcards (High-Frequency Board Qs)]]

> - **[[#🗄️ Part 3: Advanced Database Management (ADMS — 315324)|🗄️ Part 3: Advanced Database Management (ADMS — 315324)]]**

>   - [[#3.1 ADMS Master Formulas & Query Syntax|3.1 ADMS Master Formulas & Query Syntax]]

>   - [[#3.2 ADMS Tap-to-Reveal Flashcards (High-Frequency Board Qs)|3.2 ADMS Tap-to-Reveal Flashcards (High-Frequency Board Qs)]]



---



## 🖥️ Part 1: Operating System (OSY — 315319)



### 1.1 OSY Master Formulas (Pocket Reference)



| Metric / Law | Formula |

| :--- | :--- |

| **Turnaround Time ($TAT$)** | $TAT = CT - AT$ |

| **Waiting Time ($WT$)** | $WT = TAT - BT$ |

| **Response Time ($RT$)** | $RT = \text{First CPU Time} - AT$ |

| **Banker's Need Matrix** | $Need[i,j] = Max[i,j] - Allocation[i,j]$ |

| **Banker's Safety Check** | $Need[i] \le Work \implies Work = Work + Allocation[i]$ |

| **Paging Physical Addr.** | $PA = (f \times \text{Page Size}) + d$ |

| **Segmentation Addr.** | $PA = \text{Base}[s] + d \quad (\text{valid if } d < \text{Limit}[s])$ |

| **Effective Access Time** | $EAT = (1 - p) \times ma + p \times \text{Page Fault Time}$ |

| **Linux Umask Rule** | $\text{Files} = 666 - \text{umask}, \quad \text{Dirs} = 777 - \text{umask}$ |



### 1.2 OSY Tap-to-Reveal Flashcards (High-Frequency Board Qs)



> [!question]- ❓ OSY-Q1: What is an Operating System & its two views? (2M)

> - **Definition:** System software that acts as an intermediary between computer hardware and users while managing CPU, memory, I/O, and files.

> - **1. User View:** Focuses on ease of use, convenience, and responsiveness.

> - **2. System View:** Acts as a **Resource Allocator** and **Control Program**.

> - 🔗 [[Operating System/Unit 1 - Operating System Services and Components|Full Theory: OSY Unit 1]]



> [!question]- ❓ OSY-Q2: Differentiate User Mode vs Kernel Mode (Dual-Mode). (2M/4M)

> - **User Mode (`Mode Bit = 1`):** Unprivileged execution for user applications; cannot execute hardware/privileged instructions directly.

> - **Kernel Mode (`Mode Bit = 0`):** Privileged execution for OS kernel; full access to hardware, MMU registers, and interrupts.

> - **Transition:** User process invokes a **System Call (Trap/Interrupt)** $\rightarrow$ hardware flips Mode Bit `1 → 0` $\rightarrow$ returns via `SYSRET` (`0 → 1`).



> [!question]- ❓ OSY-Q3: What are the 5 Process States & what is a PCB? (4M)

> - **5 States:**

>   1. `New`: Process is being created.

>   2. `Ready`: In RAM waiting to be assigned to a CPU.

>   3. `Running`: Instructions are being executed on CPU.

>   4. `Waiting / Blocked`: Waiting for I/O completion or event.

>   5. `Terminated`: Finished execution.

> - **PCB (Process Control Block):** Kernel data structure storing Process ID (PID), Process State, Program Counter (PC), CPU Registers, Scheduling Priority, Memory Limits, and Open File List.

> - 🔗 [[Operating System/Unit 2 - Process Management|Full Theory: OSY Unit 2]]



> [!question]- ❓ OSY-Q4: Compare Long-Term, Short-Term, and Medium-Term Schedulers. (4M)

> - **Long-Term (Job Scheduler):** Disk (Job Pool) $\rightarrow$ RAM (Ready Queue). Controls **Degree of Multiprogramming**. Runs infrequently.

> - **Short-Term (CPU Scheduler):** Ready Queue $\rightarrow$ CPU. Runs every few milliseconds (very fast).

> - **Medium-Term (Swapper):** Swaps processes out of/into RAM (`Swap Out` / `Swap In`) to reduce multiprogramming degree and free RAM.



> [!question]- ❓ OSY-Q5: State Coffman's 4 Necessary Conditions for Deadlock. (4M)

> Deadlock occurs ONLY if all 4 hold simultaneously:

> 1. **Mutual Exclusion:** At least one resource is held in a non-sharable mode.

> 2. **Hold and Wait:** A process holds at least one resource while waiting to acquire additional resources held by others.

> 3. **No Preemption:** Resources cannot be forcibly taken away; only released voluntarily.

> 4. **Circular Wait:** Closed chain $P_0 \rightarrow P_1 \rightarrow \dots \rightarrow P_n \rightarrow P_0$ waiting for resources.

> - 🔗 [[Operating System/Unit 3 - CPU Scheduling and Deadlocks|Full Theory: OSY Unit 3]]



> [!question]- ❓ OSY-Q6: Compare Internal vs External Fragmentation & Paging vs Segmentation. (4M)

> - **Internal Fragmentation:** Wasted space *inside* an allocated fixed block/partition (occurs in Fixed Partitioning & Paging last page).

> - **External Fragmentation:** Enough total free RAM exists, but it is split into non-contiguous holes too small to satisfy a request (occurs in Variable Partitioning & Segmentation; solved by **Compaction** or **Paging**).

> - **Paging:** Fixed-size **Pages** & **Frames**; invisible to programmer; 1D address; no external fragmentation.

> - **Segmentation:** Variable-size logical **Segments** (`code`, `stack`, `data`); visible to programmer; 2D address `(s, d)`; suffers external fragmentation.

> - 🔗 [[Operating System/Unit 4 - Memory Management|Full Theory: OSY Unit 4]]



> [!question]- ❓ OSY-Q7: Compare Contiguous, Linked, and Indexed File Allocation. (4M/6M)

> - **Contiguous:** Occupies $b, b+1, \dots, b+n-1$ consecutive disk blocks. Fast sequential & direct access, but suffers **external disk fragmentation** and file growth issues.

> - **Linked:** Each block holds a pointer to the next block. No external fragmentation, easy growth, but **slow direct access** (must traverse chain) and pointer overhead.

> - **Indexed:** Brings all block pointers together into one **Index Block (inode)**. Supports fast direct access without external fragmentation.

> - 🔗 [[Operating System/Unit 5 - File Management|Full Theory: OSY Unit 5]]



---



## 🛠️ Part 2: Software Engineering & Testing (SET — 315332)



### 2.1 SET Master Formulas (Pocket Reference)



| Model / Metric | Formula |

| :--- | :--- |

| **Function Points ($FP$)** | $FP = UFP \times [0.65 + (0.01 \times \sum F_i)]$ |

| **COCOMO Effort ($E$)** | $E = a \times (\text{KLOC})^b \text{ Person-Months}$ |

| **COCOMO Time ($T_{dev}$)** | $T_{dev} = c \times (E)^d \text{ Months}$ |

| **COCOMO Constants** | Organic: $(a=2.4, b=1.05, c=2.5, d=0.38)$<br>Semi-Detached: $(3.0, 1.12, 2.5, 0.35)$<br>Embedded: $(3.6, 1.20, 2.5, 0.32)$ |

| **Risk Exposure ($RE$)** | $RE = \text{Probability } (P) \times \text{Impact } (I)$ |

| **PERT Expected Time** | $t_e = \frac{t_o + 4t_m + t_p}{6}, \quad \sigma = \frac{t_p - t_o}{6}$ |

| **CPM Slack / Float** | $\text{Slack} = LS - ES = LF - EF \quad (\text{Critical Path: Slack} = 0)$ |

| **Defect Density** | $\text{DD} = \frac{\text{Total Defects}}{\text{Size in KLOC or FP}}$ |

| **Defect Removal Eff.** | $DRE = \frac{E}{E + D} \times 100\%$ ($E=\text{pre-release}, D=\text{post-release}$) |



### 2.2 SET Tap-to-Reveal Flashcards (High-Frequency Board Qs)



> [!question]- ❓ SET-Q1: What are the 4 Layers of Software Engineering & 5 Generic Framework Activities? (4M)

> - **4 Layers (Bottom to Top):**

>   1. **A Quality Focus** (Bedrock foundation)

>   2. **Process** (Framework glue holding layers together)

>   3. **Methods** (Technical "how-to" for analysis, design, coding, testing)

>   4. **Tools** (Automated/semi-automated CASE support)

> - **5 Framework Activities:** Communication $\rightarrow$ Planning $\rightarrow$ Modeling $\rightarrow$ Construction $\rightarrow$ Deployment.

> - 🔗 [[Software Engineering and Testing/Unit 1 - Basics of Software Engineering|Full Theory: SET Unit 1]]



> [!question]- ❓ SET-Q2: When to choose Waterfall vs Spiral vs Agile Scrum? (4M)

> - **Waterfall:** Requirements are 100% fixed, clear, and stable; small/well-understood project.

> - **Spiral (Boehm):** Large, high-risk, mission-critical systems; features explicit **Risk Analysis** in every loop across 4 quadrants.

> - **Agile (Scrum/XP):** Rapidly changing requirements; delivers working software in 2–4 week **Sprints** with daily standups (`Daily Scrum`).



> [!question]- ❓ SET-Q3: Contrast Cohesion vs Coupling (Golden Design Rule). (4M)

> - **Cohesion:** Measure of functional strength *within* a single module (how closely elements inside one module relate).

> - **Coupling:** Measure of interdependence *between* different modules.

> - **Golden Rule:** Aim for **High Cohesion** and **Low (Loose) Coupling**!

> - 🔗 [[Software Engineering and Testing/Unit 2 - Software Requirement, Modeling and Design|Full Theory: SET Unit 2]]



> [!question]- ❓ SET-Q4: Differentiate Error, Fault, Defect, Bug, and Failure. (4M)

> 1. **Error (Mistake):** Human mistake made by a developer/analyst while thinking or coding.

> 2. **Fault / Defect:** Manifestation of that error in the code or document (static flaw).

> 3. **Bug:** Informal tester term for a defect found during testing.

> 4. **Failure:** Dynamic deviation of actual system runtime behavior from expected customer requirements when faulty code executes.

> - 🔗 [[Software Engineering and Testing/Unit 4 - Basics of Software Testing|Full Theory: SET Unit 4]]



> [!question]- ❓ SET-Q5: Verification vs Validation & QA vs QC. (4M)

> - **Verification:** *"Are we building the product right?"* — Static checks (Reviews, Walkthroughs, Inspections) without executing code.

> - **Validation:** *"Are we building the right product?"* — Dynamic execution of code against user requirements (Unit, Integration, System, Acceptance testing).

> - **QA (Quality Assurance):** Process-oriented, proactive, prevents defects across the whole lifecycle.

> - **QC (Quality Control):** Product-oriented, reactive, identifies defects in the finished build.



> [!question]- ❓ SET-Q6: Explain the 5 CMMI Maturity Levels & Six Sigma DMAIC. (4M)

> - **CMMI Levels (1 to 5):**

>   1. **Initial:** Ad-hoc, unpredictable.

>   2. **Managed:** Project-level planning & tracking.

>   3. **Defined:** Organization-wide standardized process.

>   4. **Quantitatively Managed:** Measured with statistical metrics.

>   5. **Optimizing:** Continuous process improvement & defect prevention.

> - **Six Sigma DMAIC:** **D**efine $\rightarrow$ **M**easure $\rightarrow$ **A**nalyze $\rightarrow$ **I**mprove $\rightarrow$ **C**ontrol ($3.4$ defects per million opportunities).



> [!question]- ❓ SET-Q7: Differentiate Defect Severity vs Priority with examples. (4M)

> - **Severity:** How badly the defect impacts system functionality (technical impact: *Blocker, Critical, Major, Minor*).

> - **Priority:** How urgently the defect must be fixed (business scheduling: *High/P1, Medium/P2, Low/P3*).

> - **High Severity + Low Priority:** Crash in a legacy feature used once a year.

> - **Low Severity + High Priority:** Company logo misspelled on the main home page!

> - 🔗 [[Software Engineering and Testing/Unit 5 - Test and Defect Management|Full Theory: SET Unit 5]]



---



## 🗄️ Part 3: Advanced Database Management (ADMS — 315324)



### 3.1 ADMS Master Formulas & Query Syntax



| Concept | Formula / Syntax |

| :--- | :--- |

| **Parallel Speedup** | $\text{Speedup} = \frac{T_{\text{small system}}}{T_{\text{large system}}}$ *(Same workload, more CPUs)* |

| **Parallel Scaleup** | $\text{Scaleup} = \frac{T_{\text{1x workload on 1x CPU}}}{T_{N\text{x workload on }N\text{x CPUs}}}$ *(Ideal $= 1.0$)* |

| **Classifier Accuracy** | $\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN} \times 100\%$ |

| **Error Rate** | $\text{Error Rate} = \frac{FP + FN}{TP + TN + FP + FN} = 1 - \text{Accuracy}$ |

| **Association Support** | $\text{Support}(A \Rightarrow B) = \frac{\text{Transactions containing } (A \cup B)}{\text{Total Transactions } (N)}$ |

| **Association Confidence** | $\text{Confidence}(A \Rightarrow B) = \frac{\text{Transactions containing } (A \cup B)}{\text{Transactions containing } A}$ |

| **XQuery FLWOR** | `for $x in ... let $y := ... where ... order by ... return ...` |

| **MongoDB Find + Proj** | `db.col.find({ age: { $gt: 18 } }, { name: 1, _id: 0 })` |

| **MongoDB Aggregation** | `db.col.aggregate([{ $match: {...} }, { $group: { _id: "$dept", avg: { $avg: "$marks" } } }])` |



### 3.2 ADMS Tap-to-Reveal Flashcards (High-Frequency Board Qs)



> [!question]- ❓ ADMS-Q1: Explain Shared (S) vs Exclusive (X) Locks & Two-Phase Locking (2PL). (4M)

> - **Shared Lock ($S$):** Read-only lock; multiple transactions can hold $S$-locks on item $Q$ simultaneously ($S + S = \text{Compatible}$).

> - **Exclusive Lock ($X$):** Read + Write lock; only one transaction can hold an $X$-lock on $Q$ ($X$ conflicts with both $S$ and $X$).

> - **Two-Phase Locking (2PL):**

>   1. **Growing Phase:** Transaction may acquire locks and upgrade ($S \rightarrow X$), but **cannot release** any lock.

>   2. **Lock Point:** Moment when the transaction acquires its final lock.

>   3. **Shrinking Phase:** Transaction releases locks and downgrades ($X \rightarrow S$), but **cannot acquire** any new lock. Guarantees conflict serializability.

> - 🔗 [[Advanced Database Management/Unit 1 - Database System Architecture|Full Theory: ADMS Unit 1]]



> [!question]- ❓ ADMS-Q2: Compare Shared Memory, Shared Disk, and Shared Nothing Parallel DBs. (4M/6M)

> - **Shared Memory:** All CPUs share common RAM and disks via fast bus. Easy communication, but bus contention limits scalability beyond 32–64 CPUs.

> - **Shared Disk:** Each CPU has private RAM, but all share disks over a SAN. Fault-tolerant to CPU failure, but disk interconnect becomes a bottleneck.

> - **Shared Nothing:** Every node has its **own private CPU, private RAM, and private disk**. Highest scalability (scales to thousands of nodes).

> - 🔗 [[Advanced Database Management/Unit 2 - Parallel and Distributed Database System|Full Theory: ADMS Unit 2]]



> [!question]- ❓ ADMS-Q3: How does the Two-Phase Commit (2PC) Protocol work? (4M)

> Ensures **Atomicity** across distributed database nodes via a Coordinator and Participants:

> - **Phase 1 (Voting / Prepare Phase):** Coordinator sends `<PREPARE T>` to all sites. Each site writes `<READY T>` (if able to commit) or `<ABORT T>` to its log and replies.

> - **Phase 2 (Decision / Commit Phase):**

>   - If **ALL** participants voted `READY`, Coordinator logs & broadcasts `<GLOBAL_COMMIT>`.

>   - If **EVEN ONE** participant voted `ABORT` (or timed out), Coordinator logs & broadcasts `<GLOBAL_ABORT>`.



> [!question]- ❓ ADMS-Q4: Compare OODBMS vs ORDBMS & XPath vs XQuery. (4M)

> - **OODBMS:** Pure object database built for OOP languages (C++/Java); stores native objects with OIDs; uses OQL instead of SQL.

> - **ORDBMS:** Relational database extended with object features (User-Defined Types `CREATE TYPE`, `REF`, Table Inheritance `INHERITS`, Arrays/Multisets); uses SQL:1999+.

> - **XPath:** Path navigation syntax (`/college/student[marks>80]/name`) to select nodes in XML.

> - **XQuery:** Full functional query language built on XPath using **FLWOR** (`for, let, where, order by, return`) to join, sort, and construct new XML/HTML.

> - 🔗 [[Advanced Database Management/Unit 3 - Object Based Database and XML|Full Theory: ADMS Unit 3]]



> [!question]- ❓ ADMS-Q5: What are the 4 Types of NoSQL Databases? (4M)

> 1. **Key-Value Store:** Simple hash table (`key → opaque value`). Ultra-fast caching/sessions (*Redis, DynamoDB*).

> 2. **Document Store:** Stores self-describing JSON/BSON documents in collections (*MongoDB, CouchDB*).

> 3. **Column-Family (Wide-Column) Store:** Stores data by column families rather than rows for massive write throughput (*Apache Cassandra, HBase*).

> 4. **Graph Database:** Stores **Nodes** (entities) and **Edges** (relationships) for social networks & fraud detection (*Neo4j*).

> - 🔗 [[Advanced Database Management/Unit 4 - NoSQL and MongoDB|Full Theory: ADMS Unit 4]]



> [!question]- ❓ ADMS-Q6: State Inmon's 4 Characteristics of a Data Warehouse & ETL Stages. (4M)

> - **4 DW Characteristics:**

>   1. **Subject-Oriented:** Organized around business subjects (Sales, Customers), not daily ops.

>   2. **Integrated:** Standardized naming, formats, and units across heterogeneous sources.

>   3. **Time-Variant:** Multi-year historical data (5–10+ years) with explicit timestamps.

>   4. **Non-Volatile:** Read-only historical records; no `UPDATE`/`DELETE` anomalies.

> - **ETL Pipeline:** **E**xtraction (fetch from OLTP/CSV/APIs) $\rightarrow$ **T**ransformation (clean, deduplicate, convert formats) $\rightarrow$ **L**oading (bulk/incremental load into DW).

> - 🔗 [[Advanced Database Management/Unit 5 - Data Mining and Warehousing|Full Theory: ADMS Unit 5]]



---



> [!info] ⬆️ Mobile Footer Navigation

> ⬆️ [[#⚡ Mobile Quick Revision & Flashcards (OSY • SET • ADMS)|Back to Top]] • 🏠 [[00 - Mobile Study Hub (OSY, SET, ADMS)|Mobile Hub]] • 📅 [[Schedule for W26|Schedule]] • 🖥️ [[Operating System/00 - Operating System (315319) - Master MOC|OSY MOC]] • 🛠️ [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET MOC]] • 🗄️ [[Advanced Database Management/00 - Advanced Database Management (315324) - Master MOC|ADMS MOC]]

