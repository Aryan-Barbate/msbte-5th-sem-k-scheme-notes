---
title: "Unit III: CPU Scheduling & Deadlocks"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 3
unit_name: "CPU Scheduling & Deadlocks"
weightage_marks: 16
learning_hours: 10
mapped_co: "CO3 - Implement various CPU Scheduling algorithms and evaluate their effectiveness."
aliases:
  - "Unit 3"
  - "CPU Scheduling and Deadlocks"
  - "CPU Scheduling & Deadlocks"
  - "OS Unit 3"
tags:
  - msbte
  - os
  - unit3
  - semester5
  - diploma
  - cpu-scheduling
  - deadlocks
  - bankers-algorithm
  - gantt-chart
  - pyq-tier1
  - pyq-tier2
---

# ⚡ Unit - III CPU Scheduling & Deadlocks

> [!abstract] MSBTE Unit Overview (Course Code: 315319)
> - **Unit Weightage:** **16 Marks (22.86% — Highest Scoring Unit in Theory Paper)**
> - **Cognitive Distribution:** R-Level: 2 Marks, U-Level: 6 Marks, A-Level: 8 Marks (Heavy Numerical Focus)
> - **Learning Hours:** 10 Hours
> - **Course Outcome:** CO3 — Implement various CPU Scheduling algorithms and evaluate their effectiveness.
> - **MSBTE Syllabus Topics:**
>   - **3.1 Scheduling:** Basic concept, CPU and I/O burst cycle
>   - **3.2 Preemptive and Non-preemptive scheduling, scheduling criteria**
>   - **3.3 Types of Scheduling algorithms:** First Come First Serve (FCFS), Shortest Job First (SJF), Shortest Remaining Time Next (SRTN), Round Robin (RR), Priority Scheduling, Multilevel Queue Scheduling
>   - **3.4 Deadlock:** System Models, Necessary conditions Leading to Deadlock, Deadlock Handling: Deadlock prevention, Deadlock avoidance - Banker’s Algorithm
> - **Connected Units:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 2 - Process Management|Unit II: Process Management]], [[Unit 4 - Memory Management|Unit IV: Memory Management]], [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]], [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula & Numerical Solver]].

> [!important] 🎯 MSBTE Exam & PYQ High-Yield Mapping Matrix (Course Code: 315319)
> Compiled from MSBTE Board Examination Papers (**Winter 2023, Summer 2024, Winter 2024, Summer 2025, Winter 2025**) & **OSY Question Bank**.
> 
> ### 📊 Table 1: Official Board Exam Frequency & Citation Matrix
> | Category | Question & Exam Topic | Exam Repetition & Sessions | Marks | Direct Section Link |
> | :---: | :--- | :---: | :---: | :--- |
> | **VVI** | Numerical: Solve CPU Scheduling problem (FCFS, SJF, SRTN, Priority, RR) with Gantt chart, Avg WT & Avg TAT | **Repeated 5 Times**<br>`W-23, S-24, W-24, S-25, W-25` | 6M | [[#3.3 Types of Scheduling algorithms: First Come First Serve (FCFS), Shortest Job First (SJF), Shortest Remaining Time Next (SRTN), Round Robin (RR), Priority Scheduling, Multilevel Queue Scheduling|§ 3.3 Scheduling Algorithms & Numericals]] |
> | **VVI** | Define Deadlock. Describe 4 necessary conditions leading to deadlock occurrence | **Repeated 4 Times**<br>`S-24, W-24, S-25, W-25` | 2M / 4M | [[#3.4.2 Necessary Conditions for Deadlock (Coffman Conditions)|§ 3.4.2 4 Deadlock Conditions]] |
> | **VVI** | Explain Deadlock Avoidance and describe Banker's Algorithm with procedural steps | **Repeated 3 Times**<br>`W-24, S-25, W-25` | 4M / 6M | [[#3.4.5 Banker's Algorithm (Deadlock Avoidance)|§ 3.4.5 Banker's Algorithm]] |
> | **IMP** | Define Deadlock Prevention. Explain any two techniques to prevent deadlock | **Repeated 2 Times**<br>`W-23, S-25` | 4M / 6M | [[#4 Deadlock Conditions & How Prevention Negates Each (MSBTE 4-Mark Question)|§ 3.4.4 Deadlock Prevention]] |
> | **ADD** | Define CPU scheduling criteria: CPU Utilization, Throughput, TAT, WT, Response Time | `W-23, W-24, S-25` | 2M / 4M | [[#3.2.2 Scheduling Criteria & Core Terminologies|§ 3.2.2 Scheduling Criteria]] |
> 
> ### 📋 Table 2: Question Bank Mapping Checklist
> | Question Bank Q# | Question Text & Type | Marks | Target Section in Notes |
> | :---: | :--- | :---: | :--- |
> | **Q1** | Define CPU burst and I/O burst / CPU-I/O burst cycle `[PYQ Practice]` | 2M | [[#3.1.2 CPU and I/O Burst Cycle|§ 3.1.2 CPU & I/O Burst]] |
> | **Q2** | Define Preemptive and Non-preemptive scheduling `[Repeated PYQ Theme]` | 2M / 4M | [[#3.2.1 Preemptive and Non-Preemptive Scheduling|§ 3.2.1 Preemption]] |
> | **Q3, Q4, Q14** | List 4 criteria / Define WT, TAT, RT, Throughput / How each is evaluated `[Repeated PYQ]` | 2M / 4M | [[#3.2.2 Scheduling Criteria & Core Terminologies|§ 3.2.2 Scheduling Criteria]] |
> | **Q5** | What is the role of the CPU scheduler? | 2M | [[#3.1.1 CPU Scheduling — Basic Concept|§ 3.1.1 CPU Scheduler Role]] |
> | **Q6, Q20** | Define FCFS, SJF, SRTN, RR, Priority / Compare on rules, preemption & drawbacks | 4M / 6M | [[#Master Comparison Table of Scheduling Algorithms|§ 3.3 Algorithms Comparison]] |
> | **Q7** | What is a time quantum in Round Robin scheduling? | 2M | [[#6.4 Round-Robin (RR) Scheduling Algorithm|§ 6.4 Round Robin]] |
> | **Q8** | Define starvation and aging in scheduling | 2M | [[#6.5 Priority Scheduling (Non-Preemptive)|§ 6.5 Starvation & Aging]] |
> | **Q9, Q10, Q22** | Define Deadlock / 4 necessary conditions with examples `[Repeated PYQ Theme]` | 2M / 4M | [[#3.4.2 Necessary Conditions for Deadlock (Coffman Conditions)|§ 3.4.2 Deadlock Conditions]] |
> | **Q11, Q24** | Differentiate Deadlock Prevention vs Avoidance / Explain Safe Sequence `[PYQ Practice]` | 4M | [[#3.4.4 Deadlock Handling Strategies & W25 Special Distinction|§ 3.4.4 Prevention vs Avoidance]] |
> | **Q12, Q13, Q25** | Safe state / Banker's Algorithm purpose & steps to test safety `[Repeated PYQ]` | 2M / 4M / 6M | [[#3.4.5 Banker's Algorithm (Deadlock Avoidance)|§ 3.4.5 Banker's Algorithm]] |
> | **Q15** | Explain FCFS scheduling with worked example & Gantt chart `[Repeated PYQ]` | 6M | [[#6.1 First-Come, First-Served (FCFS) Scheduling|§ 6.1 FCFS Model Numerical]] |
> | **Q16, Q17** | SJF worked example / Non-preemptive SJF vs SRTN with Gantt chart `[Repeated PYQ]` | 6M | [[#6.2 Shortest-Job-First (SJF) Scheduling (Non-Preemptive)|§ 6.2 SJF]], [[#6.3 Shortest Remaining Time Next (SRTN / Preemptive SJF)|§ 6.3 SRTN]] |
> | **Q18** | Round Robin with time quantum, Gantt chart, and waiting time `[Repeated PYQ]` | 6M | [[#6.4 Round-Robin (RR) Scheduling Algorithm|§ 6.4 Round Robin]] |
> | **Q19** | Priority scheduling demonstration (higher/lower number convention) `[PYQ Practice]` | 4M / 6M | [[#6.5 Priority Scheduling (Non-Preemptive)|§ 6.5 Priority Scheduling]] |
> | **Q21** | Explain Multilevel Queue scheduling with a diagram | 4M | [[#6.6 Multilevel Queue Scheduling *(Syllabus Blindspot — Prepare Diagram)*|§ 6.6 Multilevel Queue]] |
> | **Q26–Q30** | Board Exam Scheduling Numerical Practice Bank (SJF, FCFS, Priority, SRTN, RR) | 6M | [[#3.6 MSBTE Past-Paper Scheduling Numerical Practice Bank|§ 3.6 Numerical Practice Bank]] |

---

## 3.1 Scheduling: Basic concept, CPU and I/O burst cycle

### 3.1.1 CPU Scheduling — Basic Concept
> [!tip] 📝 Standard Definition: CPU Scheduling
> **CPU Scheduling:** The method by which the operating system decides which ready process in main memory will be allocated the CPU for execution when the CPU becomes idle.

In a multiprogramming operating system, several processes reside simultaneously in main memory (RAM) in the Ready state. However, a single CPU execution core can process only one instruction stream at any given instant. 
**CPU Scheduling** is the operating system mechanism that selects one process from the Ready Queue in memory and allocates the CPU core to it for execution.

---

### 3.1.2 CPU and I/O Burst Cycle
> [!note] 🎯 Examiner Angle: CPU & I/O Burst Cycle
> - *Audit Note:* The syllabus officially prescribes the **CPU and I/O Burst Cycle**. Process execution alternates between CPU computational activity and waiting for I/O operations.

Process execution consists of a continuing alternating cycle of **CPU execution (CPU burst)** and **I/O wait (I/O burst)**:
- **CPU Burst:** The time duration during which a process actively executes arithmetic, logical, and computational instructions on the processor.
- **I/O Burst:** The time duration during which a process pauses computation to wait for an I/O data transfer (e.g., reading disk blocks, waiting for network packets or keyboard input).

![CPU and I/O Burst Cycle — alternating CPU bursts and I/O waits until process terminates](assets/cpu-io-burst-cycle.png)

#### CPU-Bound vs I/O-Bound Processes Comparison (MSBTE 4-Mark Question)

| CPU-Bound Process | I/O-Bound Process |
| :--- | :--- |
| 1. Spends the majority of its execution time performing **CPU computations** rather than I/O operations. | 1. Spends the majority of its execution time waiting for **I/O operations** rather than CPU computations. |
| 2. Characterized by **very few, extremely long CPU bursts**. | 2. Characterized by **many, very short CPU bursts** interrupted by frequent I/O requests. |
| 3. **Examples:** Scientific simulations, 3D video rendering, matrix multiplication, cryptography. | 3. **Examples:** Text editors, interactive web browsers, file copying utilities, DBMS querying. |
| 4. Typically assigned lower interactive priority to prevent starving short interactive tasks. | 4. Typically assigned higher scheduling priority to keep interactive response times fast. |
| 5. Keeps the CPU heavily utilized for long stretches at a time. | 5. Can leave the CPU idle frequently if sufficient processes are not multiprogrammed. |

---

## 3.2 Preemptive and Non-preemptive scheduling, scheduling criteria

### 3.2.1 Preemptive and Non-Preemptive Scheduling
> [!important] 🎯 MSBTE PYQ BADGE: PREEMPTIVE VS NON-PREEMPTIVE
> - **PYQ Frequency:** **5/6 Papers — Tier 2 (High Recurring Topic)**
> - **Examiner Angle:**
>   - *"Differentiate between Preemptive and Non-Preemptive CPU Scheduling."* (4 Marks)
>   - *"State the four circumstances under which CPU scheduling decisions occur."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Circumstance 1 & 4 are strictly Non-Preemptive.
>   - 2. Circumstance 2 & 3 are Preemptive.
>   - 3. Context switch overhead comparison.
>   - 4. Starvation vs Convoy Effect distinction.

> [!tip] 📝 Standard Definitions: Preemptive vs Non-Preemptive Scheduling
> - **Preemptive Scheduling:** A scheduling scheme where the OS can forcibly interrupt a currently running process to allocate the CPU to another process (e.g., due to a time quantum expiry or higher-priority arrival).
> - **Non-Preemptive Scheduling:** A scheduling scheme where an executing process retains control of the CPU until it finishes execution or voluntarily yields the CPU to perform an I/O operation.

Operating system CPU scheduling decisions occur under four fundamental circumstances:

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                      THE 4 SCHEDULING CIRCUMSTANCES                       │
├───────────────────────────────────────────────────────────────────────────┤
│ 1. Process switches from Running to Waiting state (e.g., I/O request).    │
│    ──► NON-PREEMPTIVE (Voluntary surrender of CPU)                        │
│ 2. Process switches from Running to Ready state (e.g., timer interrupt).  │
│    ──► PREEMPTIVE (Forcible eviction from CPU)                            │
│ 3. Process switches from Waiting to Ready state (e.g., I/O completion).   │
│    ──► PREEMPTIVE (Higher-priority arrival preempts current process)      │
│ 4. Process terminates (e.g., exit() call).                                │
│    ──► NON-PREEMPTIVE (Voluntary exit)                                    │
└───────────────────────────────────────────────────────────────────────────┘
```

![The 4 CPU Scheduling Circumstances — Non-Preemptive (1,4) vs Preemptive (2,3)](assets/preemptive-nonpreemptive.png)

#### Preemptive vs Non-Preemptive Scheduling Comparison Table (MSBTE 4-Mark Question)

| Preemptive Scheduling | Non-Preemptive Scheduling |
| :--- | :--- |
| 1. The OS can **forcibly deallocate the CPU** from a running process mid-execution via timer interrupts or higher-priority arrivals. | 1. Once the CPU is allocated to a process, it **retains the CPU voluntarily** until it terminates or blocks for I/O. |
| 2. Incurs **higher context-switch overhead** due to frequent saving and restoring of PCB states. | 2. Incurs **minimal context-switch overhead** because processes run to completion without forced interruption. |
| 3. Low-priority or long processes may suffer from **starvation** if high-priority/short processes arrive continuously. | 3. Short processes suffer from the **Convoy Effect** (long waiting times) if a long process is already executing. |
| 4. Provides **very fast and predictable response times**, making it ideal for interactive systems. | 4. Provides **poor and unpredictable response times**, making it unsuitable for interactive time-sharing. |
| 5. **Examples:** Round Robin (RR), Shortest Remaining Time Next (SRTN), Preemptive Priority. | 5. **Examples:** First-Come First-Served (FCFS), Non-Preemptive SJF. |
| 6. Used in all **modern general-purpose operating systems** (Linux, Windows, macOS). | 6. Used in **simple batch processing systems** and dedicated embedded controllers. |

---

### 3.2.2 Scheduling Criteria & Core Terminologies
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: SCHEDULING CRITERIA
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"Define: (i) Turnaround Time, (ii) Waiting Time, (iii) Throughput, (iv) CPU Utilization."* (4 Marks)
>   - *"Explain any four scheduling criteria used for evaluating CPU scheduling algorithms."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Turnaround Time formula: $\boxed{TAT = CT - AT}$
>   - 2. Waiting Time formula: $\boxed{WT = TAT - BT}$
>   - 3. Response Time formula: $\boxed{RT = \text{First CPU Start Time} - AT}$
>   - 4. Optimization direction: Maximize Utilization & Throughput; Minimize TAT, WT, RT.

#### Master CPU Scheduling Terminologies & Formulas
1. **Arrival Time (AT):** The exact point in time at which a process enters the **ready queue**.
2. **Burst Time (BT):** The total duration of CPU execution time required by a process to complete its computational work.
3. **Completion Time (CT):** The exact point in time at which a process **finishes its final instruction** and terminates.
4. **Turnaround Time (TAT):** The total elapsed time taken by a process from its submission/arrival until its complete termination:
   $$\boxed{TAT = CT - AT}$$
5. **Waiting Time (WT):** The total cumulative time a process spends waiting in the ready queue before and between execution bursts:
   $$\boxed{WT = TAT - BT = (CT - AT) - BT}$$
6. **Response Time (RT):** The time elapsed from process arrival in the ready queue until it **obtains the CPU core for the very first time**:
   $$\boxed{RT = \text{First CPU Start Time} - AT}$$

#### Table of Scheduling Optimization Goals (MSBTE 4-Mark Question)

| Criterion | Optimization Goal | Definition & Formula |
| :--- | :---: | :--- |
| **CPU Utilization** | **Maximize** | Percentage of time the CPU remains actively busy executing instructions ($40\% \text{ to } 90\%$). |
| **Throughput** | **Maximize** | Number of completed processes executed per unit time ($\text{Processes} / \text{Time Unit}$). |
| **Turnaround Time ($TAT$)** | **Minimize** | Total elapsed time from arrival to completion: $\boxed{TAT = CT - AT}$. |
| **Waiting Time ($WT$)** | **Minimize** | Total time spent idling inside the ready queue: $\boxed{WT = TAT - BT}$. |
| **Response Time ($RT$)** | **Minimize** | Time taken from arrival until first CPU execution output: $\boxed{RT = \text{1st Start} - AT}$. |

---

### 3.2.3 Dispatcher and Dispatch Latency
- The **Dispatcher** is the kernel module that physically gives control of the CPU to the process selected by the short-term scheduler.
  - Tasks: (1) Context switching, (2) Switching to User Mode (`Mode Bit = 1`), (3) Jumping to the saved Program Counter (PC).
- **Dispatch Latency:** The exact time duration required for the dispatcher to stop one process and start another running. It represents pure system latency overhead.

---

## 3.3 Types of Scheduling algorithms: First Come First Serve (FCFS), Shortest Job First (SJF), Shortest Remaining Time Next (SRTN), Round Robin (RR), Priority Scheduling, Multilevel Queue Scheduling

### Master Comparison Table of Scheduling Algorithms

> [!tip] 💡 How to Solve Any Scheduling Problem (The 3-Step Simple Exam Recipe)
> 1. **Check the Clock ($t$):** Look at time $t = 0$. Which processes have actually arrived?
>    - If nobody has arrived yet $\implies$ Write **`Idle`** on your Gantt chart until the first arrival.
> 2. **Pick the Winner using the Algorithm's Rule:**
>    - 🎟️ **FCFS:** The person who stood in line earliest.
>    - ⏱️ **SJF:** The person with the smallest total burst time.
>    - ⚡ **SRTN:** The person with the smallest *remaining* time right now (can interrupt running job!).
>    - 🔄 **Round Robin:** The person at the front of the queue gets up to $TQ$ milliseconds, then goes to the back.
>    - 🎖️ **Priority:** The person with the highest priority rank (in MSBTE: smaller number = higher VIP).
> 3. **Advance the Clock:**
>    - In **Non-Preemptive** (FCFS, SJF, Priority): Run the process until it completely finishes.
>    - In **Preemptive** (SRTN, Round Robin): Stop when a shorter job arrives OR when the time quantum expires!

| Algorithm | Selection Criterion | Preemptive? | Starvation? | Overhead | Best Suited For |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **FCFS** | Arrival Time (FIFO) | **No** | **No** (Convoy Effect) | Low | Simple batch systems |
| **SJF** | Shortest Burst Time | **No** | **Yes** (Long jobs) | Low | Minimizing average wait time |
| **SRTN** | Least Remaining Burst | **Yes** | **Yes** (Long jobs) | High | Short interactive jobs |
| **Round Robin** | Time Quantum ($TQ$) | **Yes** | **No** | High | Interactive time-sharing systems |
| **Priority** | Priority Integer Number | Both | **Yes** (Low priority) | Moderate | Urgent / mission-critical jobs |
| **Multilevel Q** | Process Category/Type | **Yes** | **Yes** (Low queues) | High | Systems with varied job classes |

---

### 3.3.1 First-Come, First-Served (FCFS) Scheduling
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: FCFS NUMERICAL
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:** Given process IDs, Arrival Times, and Burst Times; draw the Gantt chart; calculate CT, TAT, WT; find Average Turnaround Time and Average Waiting Time; explain Convoy Effect.
> - **Must-Know Scoring Items:** Complete step-by-step table + neat horizontal Gantt chart + average calculations with units ($\text{ms}$).

- **Definition:** FCFS is a **non-preemptive scheduling algorithm** in which the process that arrives **first in the ready queue is executed first**. Once a process starts execution, it continues uninterrupted until its execution is completely finished. It is implemented using a standard **FIFO (First-In, First-Out) queue**.
- **Advantage:** Simple and straightforward to implement; fair in terms of arrival order; zero starvation.
- **Disadvantage:** Non-preemptive nature causes the **Convoy Effect**, where short processes are forced to wait behind long CPU-bound processes, resulting in very high average waiting times.

#### 📝 Solved Model Numerical: FCFS with Different Arrival Times & CPU Idle State
| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 2 | **2** | $2 - 0 = \mathbf{2}$ | $2 - 2 = \mathbf{0}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 2 | **4** | $4 - 1 = \mathbf{3}$ | $3 - 2 = \mathbf{1}$ | $2 - 1 = \mathbf{1}$ |
| **P3** | 5 | 3 | **8** | $8 - 5 = \mathbf{3}$ | $3 - 3 = \mathbf{0}$ | $5 - 5 = \mathbf{0}$ |
| **P4** | 6 | 4 | **12** | $12 - 6 = \mathbf{6}$ | $6 - 4 = \mathbf{2}$ | $8 - 6 = \mathbf{2}$ |

##### 👣 Step-by-Step Execution Walkthrough:
- **At $t = 0$:** $P_1$ arrives ($AT=0, BT=2$). It is the only process ready, so it takes the CPU and runs from $0 \to 2$.
- **At $t = 1$:** $P_2$ arrives ($AT=1, BT=2$) and waits at the tail of the Ready Queue while $P_1$ finishes.
- **At $t = 2$:** $P_1$ completes ($CT=2$). CPU is given to $P_2$, which runs from $2 \to 4$.
- **At $t = 4$:** $P_2$ completes ($CT=4$). The Ready Queue is completely empty because $P_3$ does not arrive until $t=5$. The **CPU enters an IDLE state** from $4 \to 5$.
- **At $t = 5$:** $P_3$ arrives ($AT=5, BT=3$). CPU leaves the Idle state and runs $P_3$ from $5 \to 8$.
- **At $t = 6$:** $P_4$ arrives ($AT=6, BT=4$) and waits in the Ready Queue.
- **At $t = 8$:** $P_3$ completes ($CT=8$). CPU is given to $P_4$, which runs from $8 \to 12$.
- **At $t = 12$:** $P_4$ completes ($CT=12$). All jobs are finished!

**Gantt Chart:**
```text
+-----+-----+------+-----+-----+
| P1  | P2  | Idle | P3  | P4  |
+-----+-----+------+-----+-----+
0     2     4      5     8    12
```
- **Average Turnaround Time ($ATAT$):** $\frac{2 + 3 + 3 + 6}{4} = \frac{14}{4} = \mathbf{3.50\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{0 + 1 + 0 + 2}{4} = \frac{3}{4} = \mathbf{0.75\text{ ms}}$

---

### 3.3.2 Shortest-Job-First (SJF) Scheduling (Non-Preemptive)
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: SJF NUMERICAL
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:** Given arrival and burst times; select shortest ready job; resolve ties via arrival order; draw Gantt chart; calculate Avg $TAT$ and Avg $WT$.
> - **Key Property:** Provably optimal — yields the **mathematically minimal average waiting time**.

- **Definition:** SJF selects and executes the process having the **smallest CPU burst time** among all currently arrived processes. In non-preemptive SJF, once a process begins execution, it runs to complete termination without interruption.
- **Tie-Breaking Rule:** If two ready processes have identical burst times, **FCFS (earlier arrival time)** breaks the tie.

#### 📝 Solved Model Numerical: Non-Preemptive SJF
| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 1 | 3 | **6** | $6 - 1 = \mathbf{5}$ | $5 - 3 = \mathbf{2}$ | $3 - 1 = \mathbf{2}$ |
| **P2** | 2 | 4 | **10** | $10 - 2 = \mathbf{8}$ | $8 - 4 = \mathbf{4}$ | $6 - 2 = \mathbf{4}$ |
| **P3** | 1 | 2 | **3** | $3 - 1 = \mathbf{2}$ | $2 - 2 = \mathbf{0}$ | $1 - 1 = \mathbf{0}$ |
| **P4** | 4 | 4 | **14** | $14 - 4 = \mathbf{10}$ | $10 - 4 = \mathbf{6}$ | $10 - 4 = \mathbf{6}$ |

##### 👣 Step-by-Step Execution Walkthrough:
- **From $t = 0 \to 1$:** No process has arrived yet ($AT=1$ for first jobs). The **CPU sits IDLE**.
- **At $t = 1$:** Both $P_1(BT=3)$ and $P_3(BT=2)$ arrive. Since $BT(P_3) = 2 < BT(P_1) = 3$, shortest job $P_3$ wins and runs non-preemptively from $1 \to 3$.
- **At $t = 2$:** $P_2(BT=4)$ arrives and waits in the ready pool. $P_3$ continues running without interruption.
- **At $t = 3$:** $P_3$ completes ($CT=3$). Waiting jobs are $\{P_1(3), P_2(4)\}$. Smallest is $P_1(3)$, so $P_1$ runs from $3 \to 6$.
- **At $t = 4$:** $P_4(BT=4)$ arrives and waits in the ready pool.
- **At $t = 6$:** $P_1$ completes ($CT=6$). Ready jobs are $\{P_2(4), P_4(4)\}$. Both have identical $BT=4$! By FCFS tie-breaker, $P_2$ arrived earlier ($AT=2 < 4$), so $P_2$ runs from $6 \to 10$.
- **At $t = 10$:** $P_2$ completes ($CT=10$). Only $P_4(BT=4)$ remains. $P_4$ runs from $10 \to 14$.
- **At $t = 14$:** $P_4$ completes ($CT=14$). All jobs are finished!

**Gantt Chart:** *(At $t=1$, $P_3(BT=2) < P_1(BT=3)$; at $t=6$, $P_2$ and $P_4$ tie on $BT=4$, so earlier arrival $P_2$ runs first)*
```text
+------+-----+-----+-----+-----+
| Idle | P3  | P1  | P2  | P4  |
+------+-----+-----+-----+-----+
0      1     3     6    10    14
```
- **Average Turnaround Time ($ATAT$):** $\frac{5 + 8 + 2 + 10}{4} = \frac{25}{4} = \mathbf{6.25\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{2 + 4 + 0 + 6}{4} = \frac{12}{4} = \mathbf{3.00\text{ ms}}$

---

### 3.3.3 Shortest Remaining Time Next (SRTN / Preemptive SJF)
> [!important] 🎯 W25 RECENT PAPER PRIORITY NUMERICAL
> - **PYQ Frequency:** **1/6 Papers — Tier 3 (W25 Priority Topic!)**
> - **Exam Paper:** **Winter 2025 (W25)**
> - **Examiner Angle:** Solve preemptive SRTN numerical; re-evaluate remaining burst times at each new process arrival time.

- **Definition:** **SRTN** is the **preemptive version of SJF**. The CPU is always allocated to the ready process with the **least remaining burst time**.
- **Preemption Rule:** Whenever a new process arrives, its burst time is compared with the *remaining execution time* of the currently executing process. If the new process requires strictly less time, the currently running process is **forcibly preempted back to the ready queue**.

#### 📝 Solved Model Numerical: Preemptive SRTN (Winter 2025 Focus)
| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 5 | **9** | $9 - 0 = \mathbf{9}$ | $9 - 5 = \mathbf{4}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 3 | **4** | $4 - 1 = \mathbf{3}$ | $3 - 3 = \mathbf{0}$ | $1 - 1 = \mathbf{0}$ |
| **P3** | 2 | 4 | **13** | $13 - 2 = \mathbf{11}$ | $11 - 4 = \mathbf{7}$ | $9 - 2 = \mathbf{7}$ |
| **P4** | 4 | 1 | **5** | $5 - 4 = \mathbf{1}$ | $1 - 1 = \mathbf{0}$ | $4 - 4 = \mathbf{0}$ |

##### 👣 Step-by-Step Execution Walkthrough:
- **At $t = 0$:** $P_1$ arrives ($BT=5$) and starts running.
- **At $t = 1$:** $P_1$ has run for $1\text{ ms}$ (remaining = $4\text{ ms}$). $P_2$ arrives with $BT=3$. Since $BT(P_2) = 3 < \text{Remaining } BT(P_1) = 4$, **$P_1$ is PREEMPTED!** $P_2$ takes the CPU and starts running.
- **At $t = 2$:** $P_2$ has run for $1\text{ ms}$ (remaining = $2\text{ ms}$). $P_3$ arrives with $BT=4$. Since running $P_2$ still has the shortest remaining time ($2 < 4$), **no preemption occurs**; $P_2$ continues until it finishes at $t=4$ ($CT=4$).
- **At $t = 4$:** $P_2$ completes. $P_4$ arrives with $BT=1$. Between $\{P_4(1), P_1(\text{rem }4), P_3(4)\}$, $P_4$ has the shortest burst ($1\text{ ms}$). $P_4$ runs from $4 \to 5$ ($CT=5$).
- **At $t = 5$:** $P_4$ completes. Ready jobs are $P_1$ and $P_3$ (both have remaining $4\text{ ms}$). By arrival time tie-breaker, earlier arrival $P_1(AT=0)$ resumes and runs from $5 \to 9$ ($CT=9$).
- **At $t = 9$:** $P_1$ completes. Only $P_3$ remains with $4\text{ ms}$. $P_3$ runs from $9 \to 13$ ($CT=13$).
- **At $t = 13$:** All jobs are finished!

**Gantt Chart:** *(At $t=1$, $P_2(BT=3)$ preempts $P_1(\text{rem}=4)$; at $t=4$, $P_4(BT=1)$ executes before $P_1(\text{rem}=4)$ and $P_3(BT=4)$)*
```text
+-----+-----+-----+-----+-----+
| P1  | P2  | P4  | P1  | P3  |
+-----+-----+-----+-----+-----+
0     1     4     5     9    13
```
- **Average Turnaround Time ($ATAT$):** $\frac{9 + 3 + 11 + 1}{4} = \frac{24}{4} = \mathbf{6.00\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{4 + 0 + 7 + 0}{4} = \frac{11}{4} = \mathbf{2.75\text{ ms}}$
- **Average Response Time ($ART$):** $\frac{0 + 0 + 7 + 0}{4} = \frac{7}{4} = \mathbf{1.75\text{ ms}}$

---

### 3.3.4 Round-Robin (RR) Scheduling Algorithm
> [!important] 🎯 MSBTE PYQ BADGE: ROUND ROBIN SCHEDULING
> - **PYQ Frequency:** **4/6 Papers — Tier 2 (High Recurring Topic)**
> - **Examiner Angle:** Solve Round Robin with Time Quantum ($TQ$); maintain the ready queue trace step-by-step; draw Gantt chart; compute Avg $TAT$ and Avg $WT$.
> - **Golden Rule:** Newly arriving processes at instant $t$ enter the ready queue **BEFORE** a preempted process from the same instant is re-appended.

- **Definition:** A preemptive algorithm engineered specifically for **time-sharing and interactive multi-user systems**. The ready queue is structured as a **circular FIFO queue**.
- **Mechanism:** Each process executes for at most **1 Time Quantum ($TQ$)**. If it finishes within the quantum, it releases CPU voluntarily; otherwise, a timer interrupt preempts it and appends it to the tail of the ready queue.

#### 📝 Solved Model Numerical: Round Robin with Different Arrival Times ($TQ = 2\text{ ms}$)
| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 5 | **12** | $12 - 0 = \mathbf{12}$ | $12 - 5 = \mathbf{7}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 4 | **11** | $11 - 1 = \mathbf{10}$ | $10 - 4 = \mathbf{6}$ | $2 - 1 = \mathbf{1}$ |
| **P3** | 2 | 2 | **6** | $6 - 2 = \mathbf{4}$ | $4 - 2 = \mathbf{2}$ | $4 - 2 = \mathbf{2}$ |
| **P4** | 4 | 1 | **9** | $9 - 4 = \mathbf{5}$ | $5 - 1 = \mathbf{4}$ | $8 - 4 = \mathbf{4}$ |

##### 👣 Step-by-Step Execution Walkthrough ($TQ = 2\text{ ms}$):
> [!tip] 💡 MSBTE Queue Rule: When time quantum expires at time $t$ exactly when a new process arrives, **the new arrival enters the queue FIRST**, and then the preempted running process is appended at the tail.

- **From $t = 0 \to 2$ ($P_1$ runs):** $P_1$ executes for $2\text{ ms}$ (remaining = $3\text{ ms}$). During this time, $P_2$ arrives at $t=1$ and $P_3$ arrives at $t=2$. At $t=2$, $P_1$'s quantum expires; $P_2, P_3$ enter first, then $P_1$ is appended to the tail. Ready queue becomes `[P2, P3, P1]`.
- **From $t = 2 \to 4$ ($P_2$ runs):** $P_2$ executes for $2\text{ ms}$ (remaining = $2\text{ ms}$). $P_4$ arrives at $t=4$. $P_2$ is appended behind $P_4$. Ready queue becomes `[P3, P1, P4, P2]`.
- **From $t = 4 \to 6$ ($P_3$ runs):** $P_3$ needs only $2\text{ ms}$. It executes and **COMPLETES at $t=6$** ($CT=6$). It leaves the system! Ready queue becomes `[P1, P4, P2]`.
- **From $t = 6 \to 8$ ($P_1$ runs):** $P_1$ executes for $2\text{ ms}$ (remaining = $1\text{ ms}$). Appended to tail. Ready queue becomes `[P4, P2, P1]`.
- **From $t = 8 \to 9$ ($P_4$ runs):** $P_4$ needs only $1\text{ ms}$ ($< TQ$). It executes for $1\text{ ms}$ and **COMPLETES at $t=9$** ($CT=9$). Ready queue becomes `[P2, P1]`.
- **From $t = 9 \to 11$ ($P_2$ runs):** $P_2$ executes its remaining $2\text{ ms}$ and **COMPLETES at $t=11$** ($CT=11$). Ready queue becomes `[P1]`.
- **From $t = 11 \to 12$ ($P_1$ runs):** $P_1$ executes its final $1\text{ ms}$ and **COMPLETES at $t=12$** ($CT=12$). Ready queue is empty!

**Gantt Chart ($TQ = 2\text{ ms}$):** *(Queue trace: $[P_1] \to [P_2, P_3, P_1] \to [P_3, P_1, P_4, P_2] \to [P_1, P_4, P_2] \to [P_4, P_2, P_1]$)*
```text
+----+----+----+----+----+----+----+
| P1 | P2 | P3 | P1 | P4 | P2 | P1 |
+----+----+----+----+----+----+----+
0    2    4    6    8    9   11   12
```
- **Average Turnaround Time ($ATAT$):** $\frac{12 + 10 + 4 + 5}{4} = \frac{31}{4} = \mathbf{7.75\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{7 + 6 + 2 + 4}{4} = \frac{19}{4} = \mathbf{4.75\text{ ms}}$
- **Average Response Time ($ART$):** $\frac{0 + 1 + 2 + 4}{4} = \frac{7}{4} = \mathbf{1.75\text{ ms}}$

---

### 3.3.5 Priority Scheduling (Non-Preemptive)
> [!important] 🎯 W25 RECENT PAPER PRIORITY NUMERICAL
> - **PYQ Frequency:** **1/6 Papers — Tier 3 (W25 Priority Topic!)**
> - **Exam Paper:** **Winter 2025 (W25)**
> - **Examiner Angle:** Solve Priority Scheduling numerical; explain Starvation and how Aging solves it.
> - **MSBTE Priority Convention:** **Smaller integer = Higher priority** (e.g., $1$ is highest priority).

- **Definition:** In **Priority Scheduling**, each process is assigned an integer priority level and the CPU is allocated to the ready process with the **highest priority**.
- **Starvation (Indefinite Blocking):** Low-priority processes may wait indefinitely in memory if a steady stream of higher-priority processes keeps arriving.
- **Solution — Aging:** Gradually increasing the priority of processes that wait in the ready queue for prolonged periods (e.g., boosting priority by $+1$ level every 10 minutes).

#### 📝 Solved Model Numerical: Non-Preemptive Priority Scheduling (Winter 2025 Focus)
*(Priority convention: Smaller integer = Higher priority; $1$ is highest priority)*

| Process | Priority | $AT$ | $BT$ | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 2 | 0 | 4 | **4** | $4 - 0 = \mathbf{4}$ | $4 - 4 = \mathbf{0}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 (Highest) | 1 | 3 | **7** | $7 - 1 = \mathbf{6}$ | $6 - 3 = \mathbf{3}$ | $4 - 1 = \mathbf{3}$ |
| **P3** | 4 (Lowest) | 2 | 1 | **13** | $13 - 2 = \mathbf{11}$ | $11 - 1 = \mathbf{10}$ | $12 - 2 = \mathbf{10}$ |
| **P4** | 3 | 3 | 5 | **12** | $12 - 3 = \mathbf{9}$ | $9 - 5 = \mathbf{4}$ | $7 - 3 = \mathbf{4}$ |

##### 👣 Step-by-Step Execution Walkthrough:
- **At $t = 0$:** $P_1$ arrives ($Priority=2$). It is the only job present, so it starts running non-preemptively from $0 \to 4$.
- **At $t = 1, 2, 3$:** While $P_1$ is running, $P_2(\text{Priority } 1)$, $P_3(\text{Priority } 4)$, and $P_4(\text{Priority } 3)$ arrive. Since the algorithm is non-preemptive, $P_1$ continues without interruption.
- **At $t = 4$:** $P_1$ completes ($CT=4$). Among waiting jobs $\{P_2(1), P_4(3), P_3(4)\}$, $P_2$ has the highest priority (lowest integer 1). $P_2$ runs non-preemptively from $4 \to 7$.
- **At $t = 7$:** $P_2$ completes ($CT=7$). Between $\{P_4(3), P_3(4)\}$, $P_4$ has higher priority ($3 < 4$). $P_4$ runs from $7 \to 12$.
- **At $t = 12$:** $P_4$ completes ($CT=12$). Only lowest priority job $P_3(4)$ remains. $P_3$ runs from $12 \to 13$.
- **At $t = 13$:** $P_3$ completes ($CT=13$). All jobs are finished!

**Gantt Chart:** *(At $t=0$, only $P_1$ is ready; at $t=4$, among $\{P_2, P_3, P_4\}$ priority order is $P_2(1) \to P_4(3) \to P_3(4)$)*
```text
+-----------+---------+-------------+------+
|    P1     |   P2    |     P4      |  P3  |
+-----------+---------+-------------+------+
0           4         7            12     13
```
- **Average Turnaround Time ($ATAT$):** $\frac{4 + 6 + 11 + 9}{4} = \frac{30}{4} = \mathbf{7.50\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{0 + 3 + 10 + 4}{4} = \frac{17}{4} = \mathbf{4.25\text{ ms}}$

---

### 3.3.6 Multilevel Queue Scheduling *(Syllabus Blindspot — Prepare Diagram)*
> [!warning] ⚠️ Syllabus Blindspot Alert
> - **PYQ Frequency:** **1/6 Papers — Tier 3 (Medium Risk)**
> - **Examiner Angle:** Explain Multilevel Queue scheduling with a neat labeled diagram.

- **Description:** Partitions the ready queue into multiple separate queues based on process characteristics (e.g., **System processes, Interactive processes, Batch processes**). Each queue has its own independent scheduling algorithm (e.g., Priority for System, Round Robin for Interactive, FCFS for Batch).
- **Queue Priority:** The system serves high-priority queues first; lower-priority queues execute only when higher queues are completely empty.

![Multilevel Queue Scheduling — System Processes (Priority), Interactive Processes (RR), Batch Processes (FCFS) feeding into CPU](assets/multilevel-queue-scheduling.png)

---

## 3.4 Deadlock: System Models, Necessary conditions Leading to Deadlock, Deadlock Handling: Deadlock prevention, Deadlock avoidance- Banker’s Algorithm

### 3.4.1 Deadlock — System Model *(Syllabus Blindspot)*
> [!warning] ⚠️ HIGH-RISK SYLLABUS BLINDSPOT: DEADLOCK SYSTEM MODEL
> - **PYQ Frequency:** **0/6 Papers (Untapped Syllabus Topic — High Priority Risk!)**
> - **Examiner Angle:** Explain the Deadlock System Model with resource request-use-release sequence.

> [!tip] 📝 Standard Definition: Deadlock
> **Deadlock:** A permanent blocked state where two or more processes are unable to proceed because each process is holding a resource and waiting for another resource held by another process in the same group.

A **Deadlock** is a state where a set of concurrent processes are permanently blocked because each process holds a resource and is waiting to acquire another resource held by another process in the same set.

Under the standard OS system model, a process utilizes a resource in only three consecutive steps:
1. **Request:** The process requests the resource. If the request cannot be granted immediately (resource is busy), the requesting process must wait.
2. **Use:** The process operates on the allocated resource (e.g., writes to disk, prints document).
3. **Release:** The process relinquishes the resource back to the OS pool so others can use it.

---

### 3.4.2 Necessary Conditions for Deadlock (Coffman Conditions)
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: 4 DEADLOCK CONDITIONS
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"Define deadlock. State and explain the four necessary conditions leading to deadlock."* (4M/6M)
> - **Must-Know Scoring Items:**
>   - 1. Mutual Exclusion: At least 1 non-shareable resource.
>   - 2. Hold and Wait: Process holding $\ge 1$ resource, waiting for another.
>   - 3. No Preemption: Resources cannot be forcibly seized.
>   - 4. Circular Wait: Closed loop $P_0 \to P_1 \to \dots \to P_n \to P_0$.
>   - All four must hold simultaneously for a deadlock to exist.

A deadlock can occur **if and only if** all four Coffman conditions hold simultaneously:

![4 Necessary Conditions for Deadlock — Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait (all must hold simultaneously)](assets/deadlock-four-conditions.png)

#### 4 Deadlock Conditions & How Prevention Negates Each (MSBTE 4-Mark Question)

| Condition | Formal Definition | Real-World Example | How Deadlock Prevention Negates It |
| :--- | :--- | :--- | :--- |
| **1. Mutual Exclusion** | At least one resource must be held in a **non-shareable mode** (only one process at a time). | A printer or tape drive being used by P1. | Make resources shareable (e.g., read-only files). Inherently impossible for hardware like printers. |
| **2. Hold and Wait** | A process must be **holding at least one resource** and waiting to acquire additional resources held by others. | P1 holds Disk Block, waits for Printer. | **Protocol:** Process must request and be allocated **all resources before starting**, or release held resources before requesting more. |
| **3. No Preemption** | Resources **cannot be forcibly confiscated**; they can only be released voluntarily by the holding process. | OS cannot yank printer midway through a print job. | **Protocol:** If a process holding resources is denied an additional request, **all held resources are forcibly preempted**. |
| **4. Circular Wait** | A closed circular chain of processes $\{P_0, P_1, \dots, P_n\}$ exists where $P_0$ waits for $P_1$, $P_1$ waits for $P_2$, and $P_n$ waits for $P_0$. | P1 waits for R2 held by P2; P2 waits for R1 held by P1. | **Protocol:** Impose a **strict global numerical ordering** on all resource types ($F: R \to \mathbb{N}$) and require ascending requests. |

---

### 3.4.3 Resource Allocation Graph (RAG)
- A directed graph describing system resource allocation with **Process vertices (Circles)** and **Resource vertices (Squares with dots for instances)**.
  - **Request Edge ($P_i \to R_j$):** Directed edge from process to resource indicating a pending request.
  - **Assignment Edge ($R_j \to P_i$):** Directed edge from resource instance to process indicating allocation.
- **Cycle Rules for Deadlock:**
  1. If graph contains **NO cycle $\implies$ System has NO deadlock**.
  2. If graph contains a **cycle with single-instance resources $\implies$ GUARANTEED Deadlock**.
  3. If graph contains a **cycle with multi-instance resources $\implies$ Deadlock is POSSIBLE but not guaranteed**.

![Resource Allocation Graph (RAG) — P1 and P2 are deadlocked via circular wait; P3 is waiting for R2](assets/resource-allocation-graph.png)

---

### 3.4.4 Deadlock Handling Strategies & W25 Special Distinction
> [!important] 🎯 W25 RECENT PAPER SPECIAL EMPHASIS: DEADLOCK DISTINCTIONS
> - **Exam Paper:** **Winter 2025 (W25)**
> - **Examiner Angle:** *"Differentiate between Deadlock, Deadlock Prevention, and Deadlock Avoidance."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. **Deadlock:** The unhandled permanent blocked state.
>   - 2. **Deadlock Prevention:** Static design-time constraints preventing at least 1 of the 4 Coffman conditions.
>   - 3. **Deadlock Avoidance:** Dynamic runtime inspection using Banker's Algorithm ensuring system stays in a Safe State.

| Deadlock Concept | Mechanism | Timing | Main Advantage & Tradeoff |
| :--- | :--- | :--- | :--- |
| **Deadlock State** | Processes permanently stalled waiting for resources held by each other. | Runtime occurrence | Unwanted error condition; requires detection and recovery. |
| **Deadlock Prevention** | Eliminates at least one of the 4 necessary Coffman conditions by design. | Static / System Design time | Zero deadlocks possible; causes low resource utilization and throughput. |
| **Deadlock Avoidance** | Dynamically checks whether granting a request keeps the system in a **Safe State**. | Dynamic / Runtime per request | High resource utilization; requires prior knowledge of maximum resource demands. |

---

### 3.4.5 Banker's Algorithm (Deadlock Avoidance)
> [!important] 🎯 MSBTE PYQ BADGE: BANKER'S ALGORITHM
> - **PYQ Frequency:** **2/6 Papers — Tier 2 (Moderate Priority)**
> - **Examiner Angle:**
>   - *"What is a Safe State in Banker's Algorithm?"* (2 Marks)
>   - *"Given Allocation, Max, and Available matrices: Compute Need Matrix, verify Safe State, and find Safe Sequence."* (6 Marks)
> - **Core Formula:**
>   $$\boxed{\text{Need}[i][j] = \text{Max}[i][j] - \text{Allocation}[i][j]}$$

#### 1. Definition of Banker's Algorithm:
**Banker's Algorithm** is a **Deadlock Avoidance** algorithm proposed by Dijkstra that dynamically checks whether granting a resource request will keep the system in a **Safe State**. If the resulting state is safe, the request is granted; otherwise, the requesting process must wait.

**Decision Rule:**
- Whenever a process requests resources, the OS **simulates** (pretends to) the allocation.
- It then runs the **Safety Algorithm** to test the resulting state:

| Result of Safety Check | Action Taken |
| :--- | :--- |
| **Safe State** — a valid safe sequence exists | Resource request is **Granted** ✓ |
| **Unsafe State** — no safe sequence exists | Request is **Denied**; process must wait ✗ |

#### 2. Safe State vs Unsafe State (MSBTE 2-Mark Essentials):
- **Safe State:** A system state where there exists at least one valid execution order (**Safe Sequence**) in which all processes can get their required resources, complete execution, and release their held resources **without causing a deadlock**.
- **Unsafe State:** A state where no safe sequence exists. *(An unsafe state is NOT automatically a deadlock, but it is vulnerable and can lead to a deadlock if processes request their maximum resources).*
- **Core Formula for Numericals:**
  $$\boxed{\text{Need}[i][j] = \text{Max}[i][j] - \text{Allocation}[i][j]}$$

![Banker's Algorithm Flowchart — Request → Check Available → Pretend Allocate → Safety Check → Grant or Restore](assets/bankers-algorithm-flowchart.png)

#### 📝 Master Worked Example: Banker's Algorithm Safety Trace (MSBTE 6-Mark Numerical)

**System Snapshot:**
- 5 Processes ($P_0$ to $P_4$)
- 3 Resource Types: A, B, C (Total Instances: A=10, B=5, C=7)
- Current **Available** = [3, 3, 2]

| **Process** | **Allocation (A, B, C)** | **Max (A, B, C)** | **Need (A, B, C) = Max - Alloc** |
| :---: | :---: | :---: | :---: |
| **P0** | 0 1 0 | 7 5 3 | **7 4 3** |
| **P1** | 2 0 0 | 3 2 2 | **1 2 2** |
| **P2** | 3 0 2 | 9 0 2 | **6 0 0** |
| **P3** | 2 1 1 | 2 2 2 | **0 1 1** |
| **P4** | 0 0 2 | 4 3 3 | **4 3 1** |

**Safety Check Execution Trace:**
1. Initial $\text{Work} = \text{Available} = [3, 3, 2]$, $\text{Finish}[0..4] = [\text{False}, \dots, \text{False}]$.
2. **Check P1:** $\text{Need} [1, 2, 2] \le \text{Work} [3, 3, 2]$ (**True**).
   - $P_1$ finishes and releases resources: $\text{New Work} = [3, 3, 2] + [2, 0, 0] = \mathbf{[5, 3, 2]}$. $\text{Finish}[1] = \text{True}$.
3. **Check P3:** $\text{Need} [0, 1, 1] \le \text{Work} [5, 3, 2]$ (**True**).
   - $P_3$ finishes and releases resources: $\text{New Work} = [5, 3, 2] + [2, 1, 1] = \mathbf{[7, 4, 3]}$. $\text{Finish}[3] = \text{True}$.
4. **Check P4:** $\text{Need} [4, 3, 1] \le \text{Work} [7, 4, 3]$ (**True**).
   - $P_4$ finishes and releases resources: $\text{New Work} = [7, 4, 3] + [0, 0, 2] = \mathbf{[7, 4, 5]}$. $\text{Finish}[4] = \text{True}$.
5. **Check P2:** $\text{Need} [6, 0, 0] \le \text{Work} [7, 4, 5]$ (**True**).
   - $P_2$ finishes and releases resources: $\text{New Work} = [7, 4, 5] + [3, 0, 2] = \mathbf{[10, 4, 7]}$. $\text{Finish}[2] = \text{True}$.
6. **Check P0:** $\text{Need} [7, 4, 3] \le \text{Work} [10, 4, 7]$ (**True**).
   - $P_0$ finishes and releases resources: $\text{New Work} = [10, 4, 7] + [0, 1, 0] = \mathbf{[10, 5, 7]}$. $\text{Finish}[0] = \text{True}$.

**Conclusion:**
- Since all $\text{Finish}[i] = \text{True}$, the system is in a **Safe State**.
- **Safe Execution Sequence:** $\mathbf{\langle P_1, P_3, P_4, P_2, P_0 \rangle}$

---

## 3.5 MSBTE Past-Paper Scheduling Numerical Practice Bank
> [!exam] 🎯 Dedicated Scheduling Numerical Practice (Question Bank Q26–Q30 & Past Papers)
> - **Master Formulas:**
>   - $\text{Turnaround Time (TAT)} = \text{Completion Time (CT)} - \text{Arrival Time (AT)}$
>   - $\text{Waiting Time (WT)} = \text{Turnaround Time (TAT)} - \text{Burst Time (BT)}$
>   - $\text{Response Time (RT)} = \text{First CPU Start Time} - \text{Arrival Time (AT)}$
>   - $\text{Average Time} = \frac{\sum \text{Individual Times}}{N}$

### Problem 1 (Question Bank Q26): SJF, FCFS & Priority with Equal Arrival Time ($AT = 0$)
**Given:** Processes $P_1$ to $P_4$ with burst times $8, 5, 5, 13$ and priorities $1, 0, 2, 1$ (Lower number = Higher priority; tie-breaker: lower PID first).
- **FCFS Gantt Chart:** $| P_1 (0-8) | P_2 (8-13) | P_3 (13-18) | P_4 (18-31) |$
  - $\text{WT}: P_1=0, P_2=8, P_3=13, P_4=18 \implies \mathbf{\text{Avg WT} = \frac{39}{4} = 9.75\text{ ms}}$.
- **SJF Gantt Chart:** $| P_2 (0-5) | P_3 (5-10) | P_1 (10-18) | P_4 (18-31) |$
  - $\text{WT}: P_2=0, P_3=5, P_1=10, P_4=18 \implies \mathbf{\text{Avg WT} = \frac{33}{4} = 8.25\text{ ms}}$.
- **Priority Gantt Chart:** Priority order: $P_2 (0) \to P_1 (1) \to P_4 (1) \to P_3 (2)$.
  - Gantt Chart: $| P_2 (0-5) | P_1 (5-13) | P_4 (13-26) | P_3 (26-31) |$
  - $\text{WT}: P_2=0, P_1=5, P_4=13, P_3=26 \implies \mathbf{\text{Avg WT} = \frac{44}{4} = 11.0\text{ ms}}$.

### Problem 2 (Question Bank Q27): FCFS & Non-Preemptive SJF with Staggered Arrival Times
**Given:** $P_1(AT=0, BT=6), P_2(AT=1, BT=8), P_3(AT=2, BT=7), P_4(AT=3, BT=3)$.
- **FCFS Gantt Chart:** $| P_1(0-6) | P_2(6-14) | P_3(14-21) | P_4(21-24) |$
  - $\text{CT}: P_1=6, P_2=14, P_3=21, P_4=24$.
  - $\text{TAT}: P_1=6-0=6, P_2=14-1=13, P_3=21-2=19, P_4=24-3=21$.
  - $\mathbf{\text{Avg TAT} = \frac{6 + 13 + 19 + 21}{4} = \frac{59}{4} = 14.75\text{ ms}}$.
- **Non-Preemptive SJF:** At $t=0$, only $P_1$ is present, so $P_1$ runs $0-6$. At $t=6$, $P_2, P_3, P_4$ are all ready. Shortest is $P_4(3)$, then $P_3(7)$, then $P_2(8)$.
  - Gantt Chart: $| P_1(0-6) | P_4(6-9) | P_3(9-16) | P_2(16-24) |$
  - $\text{CT}: P_1=6, P_4=9, P_3=16, P_2=24$.
  - $\text{TAT}: P_1=6-0=6, P_2=24-1=23, P_3=16-2=14, P_4=9-3=6$.
  - $\mathbf{\text{Avg TAT} = \frac{6 + 23 + 14 + 6}{4} = \frac{49}{4} = 12.25\text{ ms}}$.

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 2 - Process Management|Unit II: Process Management]]
- ➡️ **Next Unit:** [[Unit 4 - Memory Management|Unit IV: Memory Management]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver#1. Master Formula Cheatsheet|Unit III Scheduling & Banker's Formulas]]
- 🐧 **Linux Practical Reference:** [[Linux Commands & Practical Reference]]
