---
title: "MSBTE Operating System - Formula & Numerical Problem Solver"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Operating System (OSY)"
aliases:
  - "Formula Solver"
  - "OS Numerical Solver"
  - "Formulas & Numericals"
  - "OS Problem Solver"
tags:
  - msbte
  - os
  - numericals
  - formulas
  - cpu-scheduling
  - bankers-algorithm
  - page-replacement
  - memory-allocation
---

# 🧮 MSBTE Formula & Numerical Problem Solver

> [!abstract] Overview
> This master numerical solver provides comprehensive mathematical formulas, step-by-step calculation procedures, ASCII Gantt chart templates, and fully worked MSBTE board exam problems for:
> 1. **[[Unit 3 - CPU Scheduling and Deadlocks|CPU Scheduling (FCFS, SJF, SRTN, Round Robin, Priority)]]** *(100% MSBTE Core Syllabus 3.3)*
> 2. **[[Unit 3 - CPU Scheduling and Deadlocks#3.4.5 Banker's Algorithm (Deadlock Avoidance)|Deadlock Avoidance (Banker's Algorithm)]]** *(100% MSBTE Core Syllabus 3.4)*
> 3. **[[Unit 4 - Memory Management#4.2.3 Partitioning Algorithms: First Fit, Best Fit, Worst Fit|Memory Allocation (First Fit, Best Fit, Worst Fit)]]** *(100% MSBTE Core Syllabus 4.2)*
> 4. **[[Unit 4 - Memory Management#4.5 Page Replacement Algorithm: First In First Out (FIFO), Least Recently Used (LRU), Optimal|Page Replacement (FIFO, LRU, Optimal)]]** *(100% MSBTE Core Syllabus 4.5)*
> 5. **[[Unit 5 - File Management#📝 Problem 5.3: Linux File Permission Octal & Symbolic Calculations *(Syllabus Blindspot)*|File Permission Octal Calculations]]** *(100% MSBTE Core Syllabus Topic 5.1 / Practical 1)*
> 
> - **Connected Vault Notes:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 3 - CPU Scheduling and Deadlocks|Unit 3 (Scheduling & Banker's)]], [[Unit 4 - Memory Management|Unit 4 (Paging & Page Replacement)]], [[Unit 5 - File Management|Unit 5 (File Allocation)]], [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]], [[Linux Commands & Practical Reference|Linux Practical Reference]].

> [!important] 🎯 45.71% Theory Weightage Guarantee: Numerical PYQ Analysis
> - **Guaranteed 6-Mark Board Numericals (Tier 1):**
>   - **FCFS Scheduling** `[PYQ: 6/6]` — $TAT = CT - AT$, $WT = TAT - BT$, Convoy Effect.
>   - **SJF Scheduling** `[PYQ: 6/6]` — Non-preemptive shortest burst first, minimal average waiting time.
>   - **Page Replacement** `[PYQ: 6/6]` — FIFO, LRU, Optimal fault count on 3 & 4 frames; Belady's Anomaly.
> - **Recent Paper Numerical Priorities (Winter 2025 Focus):**
>   - **Priority Scheduling Numerical** `[Tested in W25]` — Smaller integer = Higher priority; Starvation & Aging.
>   - **SRTN Preemptive Numerical** `[Tested in W25]` — Remaining burst time preemption.
>   - **Banker's Algorithm** `[PYQ: 2/6]` — $\text{Need} = \text{Max} - \text{Alloc}$; Safe State validation.

---

## 1. Master Formula Cheatsheet

### 🔹 1. CPU Scheduling Performance Metrics (MSBTE Syllabus 3.2 & 3.3)
$$\boxed{TAT = CT - AT}$$
$$\boxed{WT = TAT - BT = (CT - AT) - BT}$$
$$\boxed{RT = \text{First CPU Start Time} - AT}$$
$$\boxed{\text{Average } WT = \frac{\sum_{i=1}^n WT_i}{n}}$$
$$\boxed{\text{Average } TAT = \frac{\sum_{i=1}^n TAT_i}{n}}$$
$$\boxed{\text{CPU Utilization \%} = \frac{\text{Total Busy Time}}{\text{Total Elapsed Time}} \times 100}$$
$$\boxed{\text{Throughput} = \frac{\text{Total Processes Completed}}{\text{Total Time Elapsed}}}$$

---

### 🔹 2. Deadlock Avoidance (Banker's Algorithm) (MSBTE Syllabus 3.4)
$$\boxed{\text{Need}[i][j] = \text{Max}[i][j] - \text{Allocation}[i][j]}$$
$$\boxed{\text{Condition to Grant: } \text{Request}_i \le \text{Need}_i \quad \text{and} \quad \text{Request}_i \le \text{Available}}$$
$$\boxed{\text{Work Update (Safety): } \text{New Work} = \text{Current Work} + \text{Allocation}[i] \quad (\text{when } \text{Need}[i] \le \text{Work})}$$

---

### 🔹 3. Paging & Memory Management (MSBTE Syllabus 4.1 – 4.5)
$$\boxed{\text{Physical Address} = (\text{Frame Number } f \times \text{Page Size}) + \text{Offset } d}$$
$$\boxed{\text{Total References } (N) = \text{Total Hits } (H) + \text{Total Page Faults } (F)}$$
$$\boxed{\text{Hit Ratio} = \frac{H}{N} \times 100\% \quad \Big| \quad \text{Page Fault Ratio} = \frac{F}{N} \times 100\%}$$

---

### 🔹 4. Linux File Permissions & Umask (MSBTE Syllabus Topic 5.1 / Practical 1)
$$\boxed{\text{Linux Octal Mode} = \text{Read}(4) + \text{Write}(2) + \text{Execute}(1)}$$
$$\boxed{\text{Effective Permission} = \text{Base Mode} - \text{Umask} \quad (\text{File Base: } 666, \; \text{Directory Base: } 777)}$$

---

## 2. Standard 6-Step Scheduling Solution Framework

1. **Step 1 (Parse Table):** Write down the given process table: Process ID ($PID$), Arrival Time ($AT$), Burst Time ($BT$), and Priority.
2. **Step 2 (Track Ready Queue):** Maintain a running list of processes that have arrived at each time tick $t$.
3. **Step 3 (Construct Gantt Chart):** Build the horizontal execution timeline showing exact start and end times for each process block.
4. **Step 4 (Extract Completion Time $CT$):** Read the final completion time directly from the right-hand boundary of each process block in the Gantt chart.
5. **Step 5 (Compute $TAT$ and $WT$):**
   - Calculate Turnaround Time: $TAT = CT - AT$
   - Calculate Waiting Time: $WT = TAT - BT$
6. **Step 6 (Compute Final Averages):** Sum $TAT$ and $WT$ values and divide by total process count $n$.

---

## 3. High-Yield Solved Exam Numericals

---

### 📝 Problem 0a: First-Come, First-Served (FCFS) Scheduling

**Given Dataset (Different Arrival Times with CPU Idle State):**

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 2 | **2** | $2 - 0 = \mathbf{2}$ | $2 - 2 = \mathbf{0}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 2 | **4** | $4 - 1 = \mathbf{3}$ | $3 - 2 = \mathbf{1}$ | $2 - 1 = \mathbf{1}$ |
| **P3** | 5 | 3 | **8** | $8 - 5 = \mathbf{3}$ | $3 - 3 = \mathbf{0}$ | $5 - 5 = \mathbf{0}$ |
| **P4** | 6 | 4 | **12** | $12 - 6 = \mathbf{6}$ | $6 - 4 = \mathbf{2}$ | $8 - 6 = \mathbf{2}$ |

**Gantt Chart:** *(CPU is Idle from $t = 4$ to $t = 5$ since $P_3$ arrives at $t = 5$)*
```text
+-----+-----+------+-----+-----+
| P1  | P2  | Idle | P3  | P4  |
+-----+-----+------+-----+-----+
0     2     4      5     8    12
```
- **Average Turnaround Time ($ATAT$):** $\frac{2 + 3 + 3 + 6}{4} = \frac{14}{4} = \mathbf{3.50\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{0 + 1 + 0 + 2}{4} = \frac{3}{4} = \mathbf{0.75\text{ ms}}$

---

### 📝 Problem 0b: Shortest-Job-First (SJF Non-Preemptive) Scheduling

**Given Dataset (Different Arrival Times with Tie-Breaking):**

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 1 | 3 | **6** | $6 - 1 = \mathbf{5}$ | $5 - 3 = \mathbf{2}$ | $3 - 1 = \mathbf{2}$ |
| **P2** | 2 | 4 | **10** | $10 - 2 = \mathbf{8}$ | $8 - 4 = \mathbf{4}$ | $6 - 2 = \mathbf{4}$ |
| **P3** | 1 | 2 | **3** | $3 - 1 = \mathbf{2}$ | $2 - 2 = \mathbf{0}$ | $1 - 1 = \mathbf{0}$ |
| **P4** | 4 | 4 | **14** | $14 - 4 = \mathbf{10}$ | $10 - 4 = \mathbf{6}$ | $10 - 4 = \mathbf{6}$ |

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

### 📝 Problem 1: Preemptive SRTN Scheduling

**Given Dataset (Comprehensive MSBTE Board Numerical):**

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 8 | **11** | $11 - 0 = \mathbf{11}$ | $11 - 8 = \mathbf{3}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 10 | **25** | $25 - 1 = \mathbf{24}$ | $24 - 10 = \mathbf{14}$ | $15 - 1 = \mathbf{14}$ |
| **P3** | 4 | 3 | **7** | $7 - 4 = \mathbf{3}$ | $3 - 3 = \mathbf{0}$ | $4 - 4 = \mathbf{0}$ |
| **P4** | 10 | 4 | **15** | $15 - 10 = \mathbf{5}$ | $5 - 4 = \mathbf{1}$ | $11 - 10 = \mathbf{1}$ |

**Gantt Chart:** *(At $t=1$, $P_1(\text{rem}=7) < P_2(BT=10)$ so $P_1$ continues; at $t=4$, $P_3(BT=3) < P_1(\text{rem}=4)$ so $P_3$ preempts $P_1$)*
```text
+-----+-----+-----+-----+------+
| P1  | P3  | P1  | P4  |  P2  |
+-----+-----+-----+-----+------+
0     4     7    11    15     25
```
- **Average Turnaround Time ($ATAT$):** $\frac{11 + 24 + 3 + 5}{4} = \frac{43}{4} = \mathbf{10.75\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{3 + 14 + 0 + 1}{4} = \frac{18}{4} = \mathbf{4.50\text{ ms}}$
- **Average Response Time ($ART$):** $\frac{0 + 14 + 0 + 1}{4} = \frac{15}{4} = \mathbf{3.75\text{ ms}}$

---

### 📝 Problem 1b: Round-Robin (RR) Scheduling

**Given Dataset ($TQ = 2\text{ ms}$, Different Arrival Times):**
> [!important] Queue Rule
> At quantum expiration tick $t$, newly arrived processes enter the Ready Queue BEFORE the preempted process is re-appended.

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 5 | **12** | $12 - 0 = \mathbf{12}$ | $12 - 5 = \mathbf{7}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 4 | **11** | $11 - 1 = \mathbf{10}$ | $10 - 4 = \mathbf{6}$ | $2 - 1 = \mathbf{1}$ |
| **P3** | 2 | 2 | **6** | $6 - 2 = \mathbf{4}$ | $4 - 2 = \mathbf{2}$ | $4 - 2 = \mathbf{2}$ |
| **P4** | 4 | 1 | **9** | $9 - 4 = \mathbf{5}$ | $5 - 1 = \mathbf{4}$ | $8 - 4 = \mathbf{4}$ |

**Gantt Chart:**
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

### 📝 Problem 1c: Non-Preemptive Priority Scheduling
*(Convention: Smaller number indicates higher priority; $1$ is highest priority)*

| Process | Priority | $AT$ | $BT$ | Completion Time ($CT$) | Turnaround Time ($TAT = CT - AT$) | Waiting Time ($WT = TAT - BT$) | Response Time ($RT = \text{Start} - AT$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 2 | 0 | 4 | **4** | $4 - 0 = \mathbf{4}$ | $4 - 4 = \mathbf{0}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 (Highest) | 1 | 3 | **7** | $7 - 1 = \mathbf{6}$ | $6 - 3 = \mathbf{3}$ | $4 - 1 = \mathbf{3}$ |
| **P3** | 4 (Lowest) | 2 | 1 | **13** | $13 - 2 = \mathbf{11}$ | $11 - 1 = \mathbf{10}$ | $12 - 2 = \mathbf{10}$ |
| **P4** | 3 | 3 | 5 | **12** | $12 - 3 = \mathbf{9}$ | $9 - 5 = \mathbf{4}$ | $7 - 3 = \mathbf{4}$ |

**Gantt Chart:**
```text
+-----------+---------+-------------+------+
|    P1     |   P2    |     P4      |  P3  |
+-----------+---------+-------------+------+
0           4         7            12     13
```
- **Average Turnaround Time ($ATAT$):** $\frac{4 + 6 + 11 + 9}{4} = \frac{30}{4} = \mathbf{7.50\text{ ms}}$
- **Average Waiting Time ($AWT$):** $\frac{0 + 3 + 10 + 4}{4} = \frac{17}{4} = \mathbf{4.25\text{ ms}}$

---

### 📝 Problem 2: Banker's Algorithm Deadlock Avoidance
**Given Snapshot:**
- 5 Processes: $P_0, P_1, P_2, P_3, P_4$
- 3 Resource Types: $A, B, C$
- Initial $\text{Available} = [3, 3, 2]$

| Process | Allocation ($A, B, C$) | Max ($A, B, C$) | Computed Need = Max - Allocation |
| :---: | :---: | :---: | :---: |
| **P0** | 0 1 0 | 7 5 3 | $[7-0, 5-1, 3-0] = \mathbf{[7, 4, 3]}$ |
| **P1** | 2 0 0 | 3 2 2 | $[3-2, 2-0, 2-0] = \mathbf{[1, 2, 2]}$ |
| **P2** | 3 0 2 | 9 0 2 | $[9-3, 0-0, 2-2] = \mathbf{[6, 0, 0]}$ |
| **P3** | 2 1 1 | 2 2 2 | $[2-2, 2-1, 2-1] = \mathbf{[0, 1, 1]}$ |
| **P4** | 0 0 2 | 4 3 3 | $[4-0, 3-0, 3-2] = \mathbf{[4, 3, 1]}$ |

#### Step-by-Step Safety Evaluation:
1. Initialize $\text{Work} = [3, 3, 2]$.
2. **Evaluate $P_1$:** $\text{Need}(P_1) = [1, 2, 2] \le [3, 3, 2]$ $\implies$ **Can execute**.
   - New $\text{Work} = [3, 3, 2] + [2, 0, 0] = \mathbf{[5, 3, 2]}$.
3. **Evaluate $P_3$:** $\text{Need}(P_3) = [0, 1, 1] \le [5, 3, 2]$ $\implies$ **Can execute**.
   - New $\text{Work} = [5, 3, 2] + [2, 1, 1] = \mathbf{[7, 4, 3]}$.
4. **Evaluate $P_4$:** $\text{Need}(P_4) = [4, 3, 1] \le [7, 4, 3]$ $\implies$ **Can execute**.
   - New $\text{Work} = [7, 4, 3] + [0, 0, 2] = \mathbf{[7, 4, 5]}$.
5. **Evaluate $P_2$:** $\text{Need}(P_2) = [6, 0, 0] \le [7, 4, 5]$ $\implies$ **Can execute**.
   - New $\text{Work} = [7, 4, 5] + [3, 0, 2] = \mathbf{[10, 4, 7]}$.
6. **Evaluate $P_0$:** $\text{Need}(P_0) = [7, 4, 3] \le [10, 4, 7]$ $\implies$ **Can execute**.
   - New $\text{Work} = [10, 4, 7] + [0, 1, 0] = \mathbf{[10, 5, 7]}$.

$$\text{System is in a SAFE STATE with Safe Sequence: } \mathbf{\langle P_1, P_3, P_4, P_2, P_0 \rangle}$$

---

### 📝 Problem 3: Dynamic Memory Allocation (First Fit, Best Fit, Worst Fit)

**Given Memory Holes (in order):** $H_1 = 100\text{ KB}, \; H_2 = 500\text{ KB}, \; H_3 = 200\text{ KB}, \; H_4 = 300\text{ KB}, \; H_5 = 600\text{ KB}$  
**Incoming Process Requests (in order):** $P_1 = 212\text{ KB}, \; P_2 = 417\text{ KB}, \; P_3 = 112\text{ KB}, \; P_4 = 426\text{ KB}$

1. **First Fit (First hole $\ge$ process size):**
   - $P_1(212) \to H_2(500\text{ KB})$, leaves $288\text{ KB}$ • $P_2(417) \to H_5(600\text{ KB})$, leaves $183\text{ KB}$ • $P_3(112) \to H_2(288\text{ KB})$, leaves $176\text{ KB}$ • $P_4(426) \to \textbf{WAIT}$ (External Fragmentation $= 100+176+200+300+183 = \mathbf{959\text{ KB}}$).
2. **Best Fit (Smallest hole $\ge$ process size):**
   - $P_1(212) \to H_4(300\text{ KB})$, leaves $88\text{ KB}$ • $P_2(417) \to H_2(500\text{ KB})$, leaves $83\text{ KB}$ • $P_3(112) \to H_3(200\text{ KB})$, leaves $88\text{ KB}$ • $P_4(426) \to H_5(600\text{ KB})$, leaves $174\text{ KB}$. **All 4 processes allocated!** (Remaining free $= \mathbf{533\text{ KB}}$).
3. **Worst Fit (Largest hole $\ge$ process size):**
   - $P_1(212) \to H_5(600\text{ KB})$, leaves $388\text{ KB}$ • $P_2(417) \to H_2(500\text{ KB})$, leaves $83\text{ KB}$ • $P_3(112) \to H_5(388\text{ KB})$, leaves $276\text{ KB}$ • $P_4(426) \to \textbf{WAIT}$ (External Fragmentation $= 100+83+200+300+276 = \mathbf{959\text{ KB}}$).

| Algorithm | $P_1 (212\text{ KB})$ | $P_2 (417\text{ KB})$ | $P_3 (112\text{ KB})$ | $P_4 (426\text{ KB})$ | Unallocated | Best Performer? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **First Fit** | $H_2 (500\text{ KB})$ | $H_5 (600\text{ KB})$ | $H_2 (288\text{ KB})$ | **WAIT** | $P_4$ | No |
| **Best Fit** | $H_4 (300\text{ KB})$ | $H_2 (500\text{ KB})$ | $H_3 (200\text{ KB})$ | **$H_5 (600\text{ KB})$** | **None** | **YES (Winner)** |
| **Worst Fit** | $H_5 (600\text{ KB})$ | $H_2 (500\text{ KB})$ | $H_5 (388\text{ KB})$ | **WAIT** | $P_4$ | No |

---

### 📝 Problem 4: MSBTE Syllabus Assignment Standard Page Replacement Problem
**Reference String:** `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1`  
**Frame Configurations:** Evaluated on **3 Frames** and **4 Frames** (initially empty).

#### 1. FIFO (First-In, First-Out) 3-Frame Trace (15 Faults, 5 Hits)
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
| **F1** | **7** | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 | **0** | 0 | 0 | 0 | 0 | 0 | 0 | **7** | 7 | 7 |
| **F2** | | **0** | 0 | 0 | 0 | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 | **1** | 1 | 1 | 1 | 1 | **0** | 0 |
| **F3** | | | **1** | 1 | 1 | 1 | **0** | 0 | 0 | **3** | 3 | 3 | 3 | 3 | **2** | 2 | 2 | 2 | 2 | **1** |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **F** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **H** | **H** | **F** | **F** | **F** |
| **Evict**| - | - | - | 7 | - | 0 | 1 | 2 | 3 | 0 | 4 | - | - | 2 | 3 | - | - | 0 | 1 | 2 |

- **Total Page Faults:** $\mathbf{15}$ | **Total Hits:** $\mathbf{5}$ | **Hit Ratio:** $\frac{5}{20} = \mathbf{25.0\%}$ | **Fault Ratio:** $\frac{15}{20} = \mathbf{75.0\%}$

#### 2. LRU (Least Recently Used) 3-Frame Trace (12 Faults, 8 Hits)
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
| **F1** | **7** | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 | **0** | 0 | 0 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | 3 | 3 | 3 | 3 | 3 | **0** | 0 | 0 | 0 | 0 |
| **F3** | | | **1** | 1 | 1 | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **7** | 7 | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **H** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **H** | **F** | **H** | **F** | **H** | **H** |
| **Evict**| - | - | - | 7 | - | 1 | - | 2 | 3 | 0 | 4 | - | - | 0 | - | 3 | - | 2 | - | - |

- **Total Page Faults:** $\mathbf{12}$ | **Total Hits:** $\mathbf{8}$ | **Hit Ratio:** $\frac{8}{20} = \mathbf{40.0\%}$ | **Fault Ratio:** $\frac{12}{20} = \mathbf{60.0\%}$

#### 3. Optimal Page Replacement 3-Frame Trace (9 Faults, 11 Hits)
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
| **F1** | **7** | 7 | 7 | **2** | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **7** | 7 | 7 |
| **F2** | | **0** | 0 | 0 | 0 | 0 | 0 | **4** | 4 | 4 | **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **F3** | | | **1** | 1 | 1 | **3** | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **H** | **F** | **H** | **H** | **F** | **H** | **H** | **F** | **H** | **H** | **H** | **F** | **H** | **H** |
| **Evict**| - | - | - | 7 | - | 1 | - | 0 | - | - | 4 | - | - | 3 | - | - | - | 2 | - | - |

- **Total Page Faults:** $\mathbf{9}$ | **Total Hits:** $\mathbf{11}$ | **Hit Ratio:** $\frac{11}{20} = \mathbf{55.0\%}$ | **Fault Ratio:** $\frac{9}{20} = \mathbf{45.0\%}$

#### 4. Summary Comparison: 3 Frames vs 4 Frames
| Algorithm | Faults (3 Frames) | Hits (3 Frames) | Faults (4 Frames) | Hits (4 Frames) | 4-Frame Hit Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Optimal (OPT)** | **9** | 11 | **8** | 12 | **60.0%** (Benchmark) |
| **LRU** | **12** | 8 | **8** | 12 | **60.0%** (Matches OPT on 4 frames!) |
| **FIFO** | **15** | 5 | **10** | 10 | **50.0%** |

> [!tip] Alternate Reference String (Mr. V.N. Kukre Handout, Page 12)
> String: `1, 2, 3, 4, 2, 1, 5, 6, 2, 1, 2, 3, 7, 6, 3, 2, 1, 2, 3, 6` (Length 20):
> - **3 Frames:** FIFO $= 16\text{ Faults}$, LRU $= 15\text{ Faults}$, Optimal $= 11\text{ Faults}$.
> - **4 Frames:** FIFO $= 14\text{ Faults}$, LRU $= 10\text{ Faults}$, Optimal $= 8\text{ Faults}$.

---

### 📝 Problem 4b: MSBTE Board 3-Algorithm Solved Comparison (Reference Problem)
**Reference String:** `4, 7, 6, 1, 7, 6, 1, 2, 7, 2` (10 references)  
**Number of Frames:** `3` (initially empty)

#### 1. Optimal Page Replacement (5 Faults, 5 Hits)
![Optimal Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 5 page faults](assets/optimal-replacement-solved-example.png)

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | 7 | 7 | 7 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | **2** | 2 | 2 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **H** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **6** | - | - |

- **Fault Rationale:** Steps 0–2 compulsory faults. Step 3 (ref 1): look ahead $\implies$ 4 is never used again, so evict 4. Steps 4–6 hits. Step 7 (ref 2): look ahead $\implies$ 7 used at step 8, while 6 and 1 never used; evict 6. Steps 8–9 hits.
- **Totals:** **5 Faults**, **5 Hits** (Hit Ratio = $50.0\%$, Fault Ratio = $50.0\%$).

#### 2. LRU Page Replacement (6 Faults, 4 Hits)
![LRU Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 6 page faults](assets/lru-replacement-solved-example.png)

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | **2** | 2 | 2 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | 6 | **7** | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **F** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **7** | **6** | - |

- **Fault Rationale:** Steps 0–2 compulsory faults. Step 3 (ref 1): look back $\implies$ 4 was used furthest back ($t=0$), evict 4. Steps 4–6 hits (recency updated). Step 7 (ref 2): look back $\implies$ recency order is 1 ($t=6$), 6 ($t=5$), 7 ($t=4$); evict 7. Step 8 (ref 7): look back $\implies$ recency is 2 ($t=7$), 1 ($t=6$), 6 ($t=5$); evict 6. Step 9 hit.
- **Totals:** **6 Faults**, **4 Hits** (Hit Ratio = $40.0\%$, Fault Ratio = $60.0\%$).

#### 3. FIFO Page Replacement (6 Faults, 4 Hits)
![FIFO Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 6 page faults](assets/fifo-replacement-solved-example.png)

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | **2** | 2 | 2 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | 6 | **7** | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **F** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **7** | **6** | - |

- **Fault Rationale:** Steps 0–2 compulsory faults. Step 3 (ref 1): arrival order is 4 ($t=0$), 7 ($t=1$), 6 ($t=2$); oldest is 4 $\implies$ evict 4. Steps 4–6 hits (arrival order unchanged). Step 7 (ref 2): resident arrival times are 7 ($t=1$), 6 ($t=2$), 1 ($t=3$); oldest is 7 $\implies$ evict 7. Step 8 (ref 7): resident arrival times are 6 ($t=2$), 1 ($t=3$), 2 ($t=7$); oldest is 6 $\implies$ evict 6. Step 9 hit.
- **Totals:** **6 Faults**, **4 Hits** (Hit Ratio = $40.0\%$, Fault Ratio = $60.0\%$).

| Algorithm | Hits | Page Faults | Hit Ratio | Fault Ratio |
| :--- | :---: | :---: | :---: | :---: |
| **Optimal** | **5** | **5 Faults** | **50.0%** | **50.0%** |
| **LRU** | 4 | **6 Faults** | 40.0% | 60.0% |
| **FIFO** | 4 | **6 Faults** | 40.0% | 60.0% |

---

### 📝 Problem 4c: Belady's Anomaly Numerical Proof (FIFO 3 Frames vs 4 Frames)
**Reference String:** `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`

#### Case 1: FIFO with 3 Frames (9 Page Faults)
| Ref | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | **1** | 1 | 1 | **4** | 4 | 4 | **5** | 5 | 5 | 5 | 5 | 5 |
| **F2** | | **2** | 2 | 2 | **1** | 1 | 1 | 1 | 1 | **3** | 3 | 3 |
| **F3** | | | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 | **4** | 4 |
| **Result** | **F** | **F** | **F** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **H** |
$$\text{Total Faults (3 Frames)} = \mathbf{9}$$

#### Case 2: FIFO with 4 Frames (10 Page Faults — Anomaly Occurs!)
| Ref | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | **1** | 1 | 1 | 1 | 1 | 1 | **5** | 5 | 5 | 5 | **4** | 4 |
| **F2** | | **2** | 2 | 2 | 2 | 2 | 2 | **1** | 1 | 1 | 1 | **5** |
| **F3** | | | **3** | 3 | 3 | 3 | 3 | 3 | **2** | 2 | 2 | 2 |
| **F4** | | | | **4** | 4 | 4 | 4 | 4 | 4 | **3** | 3 | 3 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **F** | **F** | **F** | **F** |
$$\text{Total Faults (4 Frames)} = \mathbf{10}$$

$$\boxed{\text{Increasing frames from } 3 \to 4 \text{ increased page faults from } 9 \to 10 \implies \text{\textbf{Belady's Anomaly}}}$$

### 📝 Problem 5: Linux File Permissions & Umask Calculations
**Problem Statement:**
Calculate the effective symbolic notation and octal permission mode for newly created regular files and directories when `umask` is set to `022`, `027`, and `077`.

- **Formulas:**
  $$\text{Effective File Permission} = 666 - \text{Umask}$$
  $$\text{Effective Directory Permission} = 777 - \text{Umask}$$

| Umask | File Permission (Octal) | File Symbolic Notation | Directory Permission (Octal) | Directory Symbolic Notation | Intended Security Level |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`022`** | $666 - 022 = \mathbf{644}$ | `-rw-r--r--` | $777 - 022 = \mathbf{755}$ | `drwxr-xr-x` | Default user environment |
| **`027`** | $666 - 027 = \mathbf{640}$ | `-rw-r-----` | $777 - 027 = \mathbf{750}$ | `drwxr-x---` | Group-collaborative, secure from others |
| **`077`** | $666 - 077 = \mathbf{600}$ | `-rw-------` | $777 - 077 = \mathbf{700}$ | `drwx------` | High-security, confidential to owner only |

---

## 4. Quick Debugging & Exam Pitfalls Checklist

> [!caution] Avoid These Common Exam Mistakes!
> 1. **Assuming $AT = 0$ for all processes:** Always verify the arrival time column in the problem statement.
> 2. **Calculating $WT$ directly without $CT$:** Always compute $CT \to TAT \to WT$ step by step to avoid arithmetic slips.
> 3. **SRTN Preemption Check:** Remember that SRTN checks remaining burst time at every new arrival tick.
> 4. **Banker's Algorithm Work Vector:** Remember that after process $P_i$ executes, its **Allocation** is added to $\text{Work}$, NOT its Max.
> 5. **LRU vs FIFO:** In LRU, a page hit updates its recency timestamp; in FIFO, a page hit does not alter its queue entry order.

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- ⚡ **Unit 3 (CPU Scheduling & Deadlocks):** [[Unit 3 - CPU Scheduling and Deadlocks]]
- 🧠 **Unit 4 (Memory Management & Paging):** [[Unit 4 - Memory Management]]
- 📁 **Unit 5 (File Allocation & Permissions):** [[Unit 5 - File Management]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🐧 **Linux Practical Reference:** [[Linux Commands & Practical Reference]]
