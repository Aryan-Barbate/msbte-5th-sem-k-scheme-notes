---
title: "MSBTE Important Question Bank & Model Answers"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Operating System (OSY)"
total_marks: 70
aliases:
  - "Question Bank"
  - "OS Model Answers"
  - "Important Questions"
  - "OS Question Bank"
tags:
  - msbte
  - os
  - question-bank
  - model-answers
  - exam-prep
  - 5th-sem
---

# 📝 MSBTE Important Question Bank & Model Answers

> [!abstract] Overview
> This exam preparation repository compiles the most frequently asked **2-Mark, 4-Mark, and 6-Mark theory questions** from past MSBTE board examination papers, formatted with point-wise model answers, comparative tables, and memory pointers.
> - **Direct Links to Theory:** [[Unit 1 - Operating System Services and Components|Unit 1]], [[Unit 2 - Process Management|Unit 2]], [[Unit 3 - CPU Scheduling and Deadlocks|Unit 3]], [[Unit 4 - Memory Management|Unit 4]], [[Unit 5 - File Management|Unit 5]].
> - **Full Master Audit & Strategy Hub:** [[00 - Operating System (315319) - Master MOC|Master MOC]].
> - **Numerical Solver & Lab Manual:** [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula Solver]], [[Linux Commands & Practical Reference|Linux Practical Reference]].

> [!important] 🎯 MSBTE High-Yield PYQ Question Radar (Course Code: 315319)
> - **Tier 1 (Guaranteed 5/6 & 6/6 Recurrence):** OS Services (6/6), System Calls (6/6), 5-State Process Model (6/6), Scheduling Criteria (6/6), FCFS (6/6), SJF (6/6), 4 Deadlock Conditions (6/6), Page Replacement FIFO/LRU/Optimal (6/6), File Allocation (6/6), Directory Structures (6/6), IPC (5/6), Linux Commands (5/6), Paging vs Segmentation (5/6), Free Space Bitmap/Linked List (5/6), File Operations (5/6).
> - **Recent Paper Priorities (Summer 2026 & Winter 2025):** Multiprogramming vs Multitasking (S26), Linux vs Windows (W25), RTOS Applications (W25), PCB 7 Fields (W25), Priority Scheduling Numerical (W25), SRTN Numerical (W25), Fragmentation with Types (S26), Disadvantages of Contiguous File Allocation (S26), Direct Access Method (S26), Process-Control System Calls (W25), Bitmap Free Space (S26, W25).

---

## 🔷 UNIT I: Operating System Services and Components (14 Marks) — [[Unit 1 - Operating System Services and Components|Full Unit Notes]]

### 📌 Unit 1: 2-Mark Questions

#### Q1. Define Operating System. State its two primary objectives.
**Model Answer:**
- **Definition:** An Operating System (OS) is system software that acts as an intermediary interface between computer hardware and application programs/users.
- **Two Primary Objectives:**
  1. **User Convenience:** Makes the computer system user-friendly and easier to operate.
  2. **Resource Management & Efficiency:** Manages and allocates hardware resources (CPU, RAM, Disks, I/O) efficiently.
- *Reference:* [[Unit 1 - Operating System Services and Components#1.1 Operating System: concept, functions|Unit 1, Section 1.1]]

#### Q2. What is a System Call? Give two examples.
**Model Answer:**
- **Definition:** A System Call is a programmatic interface through which a user application requests privileged services from the operating system kernel via a CPU software trap.
- **Examples:**
  1. `fork()` — Creates a new child process.
  2. `open()` / `read()` — File input/output operations.
- *Reference:* [[Unit 1 - Operating System Services and Components#1.4.2 System Calls: Concept and Types|Unit 1, Section 1.4.2]]

---

### 📌 Unit 1: 4-Mark & 6-Mark Questions

#### Q3. Compare Command-Line Interface (CLI) and Graphical User Interface (GUI).
**Model Answer:**

| CLI (Command-Line Interface) | GUI (Graphical User Interface) |
| :--- | :--- |
| 1. User interacts by typing text commands using the **keyboard**. | 1. User interacts by pointing and clicking on **Windows, Icons, Menus, and Pointers (WIMP)** using a mouse or touchscreen. |
| 2. Has a **steep learning curve** because exact command syntax and flags must be memorized. | 2. Has a **gentle learning curve** with intuitive visual menus suitable for beginners. |
| 3. Consumes **very low RAM and CPU** system resources. | 3. Consumes **high RAM, CPU, and GPU** resources to render graphics. |
| 4. Easily automated using shell scripts (`.sh`) or batch files (`.bat`). | 4. Difficult to automate repetitive tasks without external UI macro tools. |
| 5. **Examples:** MS-DOS, UNIX Shell, Linux Bash. | 5. **Examples:** Microsoft Windows 11, Apple macOS, Ubuntu GNOME Desktop. |
- *Reference:* [[Unit 1 - Operating System Services and Components#1.3 Command line based Operating System: DOS, UNIX GUI based Operating System: WINDOWS, LINUX, Mac OS|Unit 1, Section 1.3]]

#### Q4. Explain the Dual-Mode Operation of Operating Systems.
**Model Answer:**
- To protect hardware and ensure system stability, CPUs provide two execution modes:
  1. **User Mode (`Mode Bit = 1`):** Applications execute with restricted instructions. Direct hardware access is prevented.
  2. **Kernel Mode (`Mode Bit = 0`):** The OS kernel executes with full privileges and unrestricted hardware access.
- When an application needs hardware access, it issues a **System Call**, generating a software trap that switches the CPU from User Mode to Kernel Mode. Once the kernel routine finishes, the mode bit is reset to 1.

- *Reference:* [[Unit 1 - Operating System Services and Components#B. Dual-Mode Operation & Hardware Protection (MSBTE 4-Mark Question)|Unit 1, Section 1.4.2 B]]

#### Q4b. Describe the Different Types of Operating Systems with suitable examples.
**Model Answer:**
An Operating System is classified based on resource allocation and execution style into 7 major types:

1. **Batch Operating System:** Jobs with similar requirements are batched together by an operator and run sequentially without interactive user intervention (e.g., payroll processing).
2. **Multi-Programmed Operating System:** Multiple jobs are loaded into RAM simultaneously. When the executing job blocks on I/O, the CPU switches to another ready job, maximizing CPU utilization.
3. **Time-Shared Operating System (Multitasking):** CPU rapidly switches among multiple interactive users using a fixed time quantum ($10-100\text{ ms}$), providing immediate response times.
4. **Multiprocessor System (Parallel):** Two or more physical CPU cores sharing memory, system bus, and peripherals (Symmetric SMP or Asymmetric AMP).
5. **Distributed Operating System:** Loosely coupled autonomous computers connected over a network communicating via message passing with no shared memory.
6. **Real-Time Operating System (RTOS):** Guarantees strict completion within rigid time constraints (**Hard RTOS:** zero deadline miss tolerated, e.g., missile control; **Soft RTOS:** quality degrades gracefully, e.g., video streaming).
7. **Mobile Operating System:** Lightweight OS engineered for handheld touchscreens with integrated wireless sensors and aggressive battery power management (e.g., Android, iOS).
- *Reference:* [[Unit 1 - Operating System Services and Components#1.2 Different types of Operating System: Batch Operating System, Multi-programmed, Time Shared Operating System, Multiprocessor System, Distributed System, Real Time System, Mobile OS (Android OS)|Unit 1, Section 1.2]]

#### Q4c. Explain the Different Services Provided by an Operating System.
**Model Answer:**
Operating systems provide services organized into two broad functional groups:

- *Reference:* [[Unit 1 - Operating System Services and Components#1.4.1 Services of an Operating System (MSBTE 4-Mark / 6-Mark Question)|Unit 1, Section 1.4.1]]

#### Q4d. List and explain the six categories of System Calls with examples.
**Model Answer:**

1. **Process Control:** Handles process creation, termination, address space allocation, and synchronization (`fork()`, `exec()`, `wait()`, `exit()`).
2. **File Management:** Manages creation, opening, reading, writing, seeking, and closing files (`open()`, `read()`, `write()`, `close()`).
3. **Device Management:** Requests, configures, and releases physical I/O devices and terminals (`ioctl()`, `read()`, `write()`).
4. **Information Maintenance:** Transmits configuration data, system time, and process attributes between user space and kernel (`getpid()`, `time()`, `alarm()`).
5. **Communication:** Establishes inter-process communication channels across processes or networks (`pipe()`, `shmget()`, `socket()`).
6. **Protection:** Controls and audits access permissions for files, memory, and devices (`chmod()`, `chown()`, `umask()`).
- *Reference:* [[Unit 1 - Operating System Services and Components#D. Types / Categories of System Calls Table (MSBTE 4-Mark / 6-Mark Question)|Unit 1, Section 1.4.2 D]]

---

## 🔷 UNIT II: Process Management (14 Marks) — [[Unit 2 - Process Management|Full Unit Notes]]

### 📌 Unit 2: 2-Mark Questions

#### Q5. What is a Process Control Block (PCB)? List any four of its components.
**Model Answer:**
- **Definition:** A PCB is a data structure maintained by the OS for every process containing its complete execution state.
- **Components:**
  1. Process ID (PID)
  2. Process State (`Ready`, `Running`, etc.)
  3. Program Counter (PC)
  4. CPU Registers & Stack Pointer
- *Reference:* [[Unit 2 - Process Management#2.1.3 Process Control Block (PCB)|Unit 2, Section 3]]

#### Q6. What is a Context Switch?
**Model Answer:**
- A **Context Switch** is the procedure of saving the execution state of the currently running process in its PCB and loading the saved state of another ready process from its PCB into CPU registers.
- The time spent during a context switch is considered **pure system overhead**.
- *Reference:* [[Unit 2 - Process Management#2.2.3 Context Switch|Unit 2, Section 2.2.3]]

---

### 📌 Unit 2: 4-Mark & 6-Mark Questions

#### Q7. Explain the 5-State Process Lifecycle Model with a neat diagram and state transition table.
**Model Answer:**
- **Definition:** As a process executes, it changes state according to its current activity.
- **State Diagram:**
  ```
  [ NEW ]
     │ admitted
     ▼
  [ READY ] ◄─────────┐
     │                │
     │ dispatch       │ timer interrupt
     ▼                │ or I/O completion
  [ RUNNING ] ────────┼──► [ WAITING ]
     │                │    (I/O wait)
     │ exit           └────────┘
     ▼
  [ TERMINATED ]
  ```
- **Explanation of 5 States:**
  1. **New:** Process is being created by the OS and PCB initialized.
  2. **Ready:** Process resides in RAM, waiting to be allocated the CPU.
  3. **Running:** Instructions are actively executing on the CPU core.
  4. **Waiting (Blocked):** Process is waiting for an external event or I/O completion.
  5. **Terminated:** Process has finished execution; resources are deallocated.
- **State Transitions Table:**

| Transition | Trigger Event | Responsible Module |
| :--- | :--- | :--- |
| **New $\to$ Ready** | Process admitted to ready queue in RAM | Long-Term Scheduler (Job Scheduler) |
| **Ready $\to$ Running** | Dispatched to CPU for execution | Short-Term Scheduler & Dispatcher |
| **Running $\to$ Ready** | Time slice expires / hardware interrupt | Hardware Timer / Interrupt Handler |
| **Running $\to$ Waiting** | Blocking I/O or system call issued | System Call Trap (`read`, `wait`) |
| **Waiting $\to$ Ready** | I/O completes or awaited event occurs | I/O Device Controller Interrupt |
| **Running $\to$ Terminated**| Program completes or killed | `exit()` / Process Subsystem |
- *Reference:* [[Unit 2 - Process Management#2.1.2 Process States (5-State Process Model)|Unit 2, Section 2]]

#### Q7b. Explain Process Creation and Termination. Differentiate between Zombie and Orphan processes.
**Model Answer:**
- **Process Creation:**
  - In UNIX/Linux, a parent process creates a child process via `fork()`.
  - `fork()` returns `< 0` on failure, `0` inside the child process, and `PID > 0` (child's PID) inside the parent process.
  - `exec()` family overlays a new executable binary over the process memory image.
  - `wait()` suspends the parent until the child finishes and reaps its exit status.
- **Process Termination:**
  - Normal termination via `exit(status)` or abnormal termination via signals (`kill -9`).
  - **Cascading Termination:** When a parent terminates, the OS may terminate all its children.
- **Zombie Process vs Orphan Process (Master Comparison):**

| Zombie Process | Orphan Process |
| :--- | :--- |
| 1. The child process has already **terminated / is dead** (executed `exit()`), but its entry remains in the process table. | 1. The child process is still **alive and actively executing** after its parent has terminated. |
| 2. Occurs when the parent process is alive but **fails to call `wait()`** to read the child's exit status. | 2. Occurs when the **parent process terminates or crashes before the child process** finishes execution. |
| 3. Consumes zero RAM or CPU resources, holding only a slot in the kernel **Process Table**. | 3. Consumes active RAM, CPU time, stack, and open file resources until completion. |
| 4. The parent process is still running in the system. | 4. The original parent process is dead (terminated). |
| 5. Reaped and removed when the parent eventually calls `wait()` or terminates. | 5. Immediately **adopted by `init` / `systemd` (`PID = 1`)**, which automatically reaps it upon exit. |
- *Reference:* [[Unit 2 - Process Management#2.1.4 Operations on Processes: Creation, Termination, Zombie & Orphan|Unit 2, Section 2.1.4]]

#### Q7c. Compare Long-Term, Short-Term, and Medium-Term Schedulers.
**Model Answer:**

| Long-Term Scheduler (LTS) | Short-Term Scheduler (STS) | Medium-Term Scheduler (MTS) |
| :--- | :--- | :--- |
| 1. Also known as the **Job Scheduler**. | 1. Also known as the **CPU Scheduler**. | 1. Also known as the **Process Swapper**. |
| 2. Selects jobs from the disk job pool and loads them into RAM (`New` $\to$ `Ready`). | 2. Selects a ready process from RAM and allocates the CPU core (`Ready` $\to$ `Running`). | 2. Swaps processes out of and back into RAM to manage memory pressure. |
| 3. Executes **infrequently** (once every few seconds or minutes). | 3. Executes **extremely frequently** (every $10$ to $100\text{ ms}$). | 3. Executes at **moderate frequency** whenever RAM becomes overcommitted. |
| 4. Execution speed is the slowest among the three schedulers. | 4. Execution speed is the **fastest** (microsecond level) to minimize overhead. | 4. Execution speed is intermediate (governed by disk swap I/O). |
| 5. Directly **controls and increases** the degree of multiprogramming. | 5. Does not alter the degree of multiprogramming. | 5. **Reduces** the degree of multiprogramming by swapping processes out. |
| 6. Minimal or absent in modern time-sharing OSs. | 6. **Mandatory** in all multitasking operating systems. | 6. Forms a core part of virtual memory and swapping subsystems. |
- *Reference:* [[Unit 2 - Process Management#2.2.2 Types of Schedulers|Unit 2, Section 2.2.2]]

#### Q7d. Explain any four Linux Process Management Commands with syntax and examples.
**Model Answer:**
1. **`ps` (Process Status Snapshot):**
   - *Syntax:* `ps -ef` or `ps aux`
   - *Function:* Displays static snapshot of all active processes, including PID, PPID, CPU%, Memory%, TTY, and CMD.
   - *Example:* `ps -ef | grep bash`
2. **`top` (Real-Time Dynamic Process Monitor):**
   - *Syntax:* `top`
   - *Function:* Live interactive dashboard showing real-time CPU utilization, load averages, memory consumption, and running processes. Press `q` to quit, `k` to kill a PID.
3. **`kill` (Signal Transmission Utility):**
   - *Syntax:* `kill -<signal> <PID>`
   - *Function:* Sends a signal to terminate or pause a process. Default is `SIGTERM (15)`; forced kill is `SIGKILL (9)`.
   - *Example:* `kill -9 2048`
4. **`nice` & `renice` (Priority Tuning):**
   - *Syntax:* `nice -n <val> <command>` and `renice <val> -p <PID>`
   - *Function:* `nice` launches a new command with adjusted priority; `renice` alters priority of a running process (Scale: `-20` highest to `19` lowest).
   - *Example:* `nice -n 10 ./script.sh`
- *Reference:* [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2, Section 8]]

#### Q8. Differentiate between Process and Thread.
**Model Answer:**

| Process | Thread |
| :--- | :--- |
| 1. A **Process** is a heavyweight executing program with its own independent address space. | 1. A **Thread** is a lightweight dispatchable unit of execution within a process. |
| 2. Each process has a **dedicated, isolated virtual memory space** (Code, Data, Heap, Stack). | 2. Peer threads **share the Code, Data, Heap, and open files** of their parent process. |
| 3. Process creation incurs **high OS overhead** (duplicating page tables and PCB). | 3. Thread creation incurs **very low overhead** (economical and ~30x faster than process creation). |
| 4. Context switching between processes is **slower** because TLB and page tables must be switched. | 4. Context switching between peer threads is **much faster** since the address space remains unchanged. |
| 5. Inter-process communication requires explicit **IPC mechanisms** (pipes, message queues, shared memory). | 5. Threads communicate **directly and easily** by reading and writing shared global variables. |
- *Reference:* [[Unit 2 - Process Management#2.4.2 Process vs Thread Comparison (MSBTE 4-Mark / 6-Mark Question)|Unit 2, Section 2.4.2]]

---

## 🔷 UNIT III: CPU Scheduling & Deadlocks (16 Marks) — [[Unit 3 - CPU Scheduling and Deadlocks|Full Unit Notes]]

### 📌 Unit 3: 4-Mark & 6-Mark Questions

#### Q9. Explain the 4 necessary conditions for Deadlock.
**Model Answer:**
Deadlock can occur if and only if all four Coffman conditions hold simultaneously:
1. **Mutual Exclusion:** At least one resource is held in a non-shareable mode.
2. **Hold and Wait:** A process is currently holding $\ge 1$ resource while waiting for additional resources.
3. **No Preemption:** Resources cannot be forcibly seized; only voluntarily released.
4. **Circular Wait:** A closed loop of processes exists where each process waits for a resource held by the next process in the cycle.
- *Reference:* [[Unit 3 - CPU Scheduling and Deadlocks#3.4.2 Necessary Conditions for Deadlock (Coffman Conditions)|Unit 3, Section 8]]

#### Q10. Explain The Four CPU Scheduling Decision Points. Compare Preemptive and Non-Preemptive Scheduling.
**Model Answer:**
- **The Four CPU Scheduling Decision Points:**
  1. **Running $\to$ Waiting:** (e.g., process issues blocking I/O or `wait()`) $\rightarrow$ **Non-Preemptive (No Choice)**.
  2. **Running $\to$ Ready:** (e.g., hardware timer interrupt occurs or time slice expires) $\rightarrow$ **Preemptive (Choice Exists)**.
  3. **Waiting $\to$ Ready:** (e.g., I/O completion or event occurrence) $\rightarrow$ **Preemptive (Choice Exists)**.
  4. **Running $\to$ Terminated:** (e.g., program executes `exit()` or aborts) $\rightarrow$ **Non-Preemptive (No Choice)**.
- **Classification:**
  - **Non-Preemptive Scheduling:** Occurs **only under circumstances 1 and 4**. The process keeps the CPU until it voluntarily yields or exits.
  - **Preemptive Scheduling:** Occurs under **circumstances 2 and 3** (as well as 1 and 4). The OS can forcibly preempt the CPU at any instant.
- **Master Comparison Table:**

| Preemptive Scheduling | Non-Preemptive Scheduling |
| :--- | :--- |
| 1. Scheduling decisions occur under **all 4 circumstances** (1, 2, 3, and 4). | 1. Scheduling decisions occur **strictly under circumstances 1 and 4** only. |
| 2. The OS can **forcibly preempt (seize) the CPU** from a running process mid-execution. | 2. A running process **keeps the CPU voluntarily** until it finishes its CPU burst or terminates. |
| 3. Strictly requires **hardware timer interrupts** to enforce time slices. | 3. Does not require hardware timer interrupts for preemption. |
| 4. Incurs **higher context-switch overhead** due to frequent state saving and restoration. | 4. Incurs **low context-switch overhead** because switches happen only at natural completion/wait points. |
| 5. Provides **fast response times**, making it ideal for interactive time-sharing systems. | 5. Provides **poor interactive response times** because long jobs block shorter jobs behind them. |
| 6. **Examples:** Round Robin (RR), SRTN (Preemptive SJF), Preemptive Priority. | 6. **Examples:** FCFS, Non-Preemptive SJF, Non-Preemptive Priority. |
- *Reference:* [[Unit 3 - CPU Scheduling and Deadlocks#3.2.1 Preemptive and Non-Preemptive Scheduling|Unit 3, Section 3.2.1]]

#### Q10a. Define CPU Scheduling Terminologies with Formulas: AT, BT, CT, TAT, WT, and RT.
**Model Answer:**
1. **Arrival Time ($AT$):** The exact time instant at which a process enters the ready queue.
2. **Burst Time ($BT$):** The total CPU execution time required by a process to complete.
3. **Completion Time ($CT$):** The time instant at which a process finishes its final instruction.
4. **Turnaround Time ($TAT$):** Total elapsed time from arrival to termination.
   $$\mathbf{TAT = CT - AT}$$
5. **Waiting Time ($WT$):** Total time spent by a process waiting inside the ready queue.
   $$\mathbf{WT = TAT - BT = (CT - AT) - BT}$$
6. **Response Time ($RT$):** Time elapsed from process arrival until it is allocated the CPU for the first time.
   $$\mathbf{RT = \text{First CPU Start Time} - AT}$$
*(Note: For non-preemptive algorithms without initial idle delay, $RT = WT$; for preemptive algorithms, $RT \le WT$)*.
- *Reference:* [[Unit 3 - CPU Scheduling and Deadlocks#3.2.2 Scheduling Criteria & Core Terminologies|Unit 3, Section 3.2.2]]

#### Q10b. Numerical: Solve FCFS CPU Scheduling with Different Arrival Times & CPU Idle State.
**Given:** $P_1(AT=0, BT=2), P_2(AT=1, BT=2), P_3(AT=5, BT=3), P_4(AT=6, BT=4)$.
```
+-------+-------+--------+---------+-----------+
|  P1   |  P2   |  IDLE  |   P3    |    P4     |
+-------+-------+--------+---------+-----------+
0       2       4        5         8          12
```
- **Results:** $CT = [2, 4, 8, 12]$ • $TAT = CT - AT = [2, 3, 3, 6] \implies \mathbf{\text{Avg } TAT = 3.50\text{ ms}}$ • $WT = TAT - BT = [0, 1, 0, 2] \implies \mathbf{\text{Avg } WT = 0.75\text{ ms}}$.
- **Full Trace:** [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 0a: First-Come, First-Served (FCFS) Scheduling|Formula Solver — Problem 0a]]

#### Q10c. Numerical: Solve Shortest-Job-First (SJF Non-Preemptive) with Tie-Breaking & Idle State.
**Problem:** Given the following processes, draw the Gantt chart and calculate Average Turnaround Time ($ATAT$) and Average Waiting Time ($AWT$):
$P_1 (AT=1, BT=3), P_2 (AT=2, BT=4), P_3 (AT=1, BT=2), P_4 (AT=4, BT=4)$

**Model Answer:**
- **Gantt Chart:**
  ```text
  +------+-----+-----+-----+-----+
  | Idle | P3  | P1  | P2  | P4  |
  +------+-----+-----+-----+-----+
  0      1     3     6    10    14
  ```

- **How the Gantt Chart is Built (Step-by-Step):**
  - **$0 \to 1$ (Idle):** No process has arrived yet; CPU is Idle.
  - **$1 \to 3$ ($P_3$ runs):** At $t = 1$, $P_1(BT=3)$ and $P_3(BT=2)$ are ready. Shortest is $P_3$ ($2 < 3$) $\implies P_3$ runs to finish at $t = 3$.
  - **$3 \to 6$ ($P_1$ runs):** At $t = 3$, ready jobs are $P_1(3)$ and $P_2(4)$. Shortest is $P_1$ ($3 < 4$) $\implies P_1$ runs to finish at $t = 6$.
  - **$6 \to 10$ ($P_2$ runs — Tie-Breaker!):** At $t = 6$, $P_2(4)$ and $P_4(4)$ are ready (Tie!). FCFS tie-breaker: $P_2$ arrived earlier ($t=2 < t=4$) $\implies P_2$ runs to finish at $t = 10$.
  - **$10 \to 14$ ($P_4$ runs):** Only $P_4$ remains $\implies P_4$ runs to finish at $t = 14$.

- **Calculation Table:**

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT = \text{Start} - AT$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 1 | 3 | **6** | $6 - 1 = \mathbf{5}$ | $5 - 3 = \mathbf{2}$ | $3 - 1 = \mathbf{2}$ |
| **P2** | 2 | 4 | **10** | $10 - 2 = \mathbf{8}$ | $8 - 4 = \mathbf{4}$ | $6 - 2 = \mathbf{4}$ |
| **P3** | 1 | 2 | **3** | $3 - 1 = \mathbf{2}$ | $2 - 2 = \mathbf{0}$ | $1 - 1 = \mathbf{0}$ |
| **P4** | 4 | 4 | **14** | $14 - 4 = \mathbf{10}$ | $10 - 4 = \mathbf{6}$ | $10 - 4 = \mathbf{6}$ |

- **Final Averages:**
  $$\text{Average Turnaround Time } (ATAT) = \frac{5 + 8 + 2 + 10}{4} = \frac{25}{4} = \mathbf{6.25\text{ ms}}$$
  $$\text{Average Waiting Time } (AWT) = \frac{2 + 4 + 0 + 6}{4} = \frac{12}{4} = \mathbf{3.00\text{ ms}}$$
- *Reference:* [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 0b: Shortest-Job-First (SJF Non-Preemptive) Scheduling|Problem Solver, Problem 0b]]

#### Q10d. Numerical: Solve Shortest Remaining Time Next (SRTN / Preemptive SJF) CPU Scheduling.
**Problem:** Given the following processes, draw the Gantt chart and calculate Average Turnaround Time ($ATAT$) and Average Waiting Time ($AWT$):
$P_1 (AT=0, BT=5), P_2 (AT=1, BT=3), P_3 (AT=2, BT=4), P_4 (AT=4, BT=1)$

**Model Answer:**
- **Ready Queue & Preemption Decisions:**
  - $t = 0$: $P_1$ begins executing ($BT = 5$).
  - $t = 1$: $P_2$ arrives ($BT = 3$). Remaining $P_1 = 4$. Since $3 < 4$, **$P_2$ preempts $P_1$** and executes from $1 \to 4$.
  - $t = 4$: $P_2$ finishes ($CT = 4$). $P_4(1)$ arrives. Remaining jobs: $P_4(1), P_1(4), P_3(4)$. Shortest is $P_4 \implies P_4$ executes from $4 \to 5$ ($CT = 5$).
  - $t = 5$: Tie between $P_1(4)$ and $P_3(4)$. FCFS tie-breaker ($AT_1=0 < AT_3=2$) $\implies P_1$ resumes from $5 \to 9$ ($CT = 9$).
  - $t = 9$: $P_3$ executes from $9 \to 13$ ($CT = 13$).

- **Gantt Chart:**
  ```text
  +-----+-----+-----+-----+-----+
  | P1  | P2  | P4  | P1  | P3  |
  +-----+-----+-----+-----+-----+
  0     1     4     5     9    13
  ```

- **Calculation Table:**

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT = \text{Start} - AT$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0 | 5 | **9** | $9 - 0 = \mathbf{9}$ | $9 - 5 = \mathbf{4}$ | $0 - 0 = \mathbf{0}$ |
| **P2** | 1 | 3 | **4** | $4 - 1 = \mathbf{3}$ | $3 - 3 = \mathbf{0}$ | $1 - 1 = \mathbf{0}$ |
| **P3** | 2 | 4 | **13** | $13 - 2 = \mathbf{11}$ | $11 - 4 = \mathbf{7}$ | $9 - 2 = \mathbf{7}$ |
| **P4** | 4 | 1 | **5** | $5 - 4 = \mathbf{1}$ | $1 - 1 = \mathbf{0}$ | $4 - 4 = \mathbf{0}$ |

- **Final Averages:**
  $$\text{Average } TAT = \frac{9 + 3 + 11 + 1}{4} = \frac{24}{4} = \mathbf{6.00 \text{ ms}}$$
  $$\text{Average } WT = \frac{4 + 0 + 7 + 0}{4} = \frac{11}{4} = \mathbf{2.75 \text{ ms}}$$
  $$\text{Average } RT = \frac{0 + 0 + 7 + 0}{4} = \frac{7}{4} = \mathbf{1.75 \text{ ms}}$$
- *Reference:* [[Unit 3 - CPU Scheduling and Deadlocks#6.3 Shortest Remaining Time Next (SRTN / Preemptive SJF)|Unit 3, Section 6.3]]

#### Q10e. Numerical: Solve Round-Robin (RR) CPU Scheduling with Time Quantum $TQ = 2\text{ ms}$.
**Given ($TQ=2\text{ ms}$):** $P_1(AT=0, BT=5), P_2(AT=1, BT=4), P_3(AT=2, BT=2), P_4(AT=4, BT=1)$.
```
+----+----+----+----+----+----+----+
| P1 | P2 | P3 | P1 | P4 | P2 | P1 |
+----+----+----+----+----+----+----+
0    2    4    6    8    9    11   12
```
- **Results:** $CT = [12, 11, 6, 9]$ • $TAT = [12, 10, 4, 5] \implies \mathbf{\text{Avg } TAT = 7.75\text{ ms}}$ • $WT = [7, 6, 2, 4] \implies \mathbf{\text{Avg } WT = 4.75\text{ ms}}$.
- **Full Trace:** [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 1b: Round-Robin (RR) Scheduling|Formula Solver — Problem 1b]]

#### Q10f. Explain Priority Scheduling with a neat numerical. How does Aging prevent Starvation?
- **Priority Scheduling:** Assigns CPU to the ready process with the highest priority (lowest Priority Number).
- **Starvation & Aging:** Low-priority processes may wait indefinitely (**Starvation**). **Aging** solves this by gradually increasing the priority of waiting processes over time (e.g., $+1$ priority every $15\text{ mins}$).
- **Solved Numerical ($AT=0$):** $P_1(BT=10, Pr=3), P_2(BT=1, Pr=1), P_3(BT=2, Pr=4), P_4(BT=1, Pr=5), P_5(BT=5, Pr=2)$.
  - **Gantt Order:** $P_2(0\to 1) \to P_5(1\to 6) \to P_1(6\to 16) \to P_3(16\to 18) \to P_4(18\to 19)$.
  - **Results:** $\mathbf{\text{Avg } TAT = 12.00\text{ ms}}$ • $\mathbf{\text{Avg } WT = 8.20\text{ ms}}$ ([[Unit 3 - CPU Scheduling and Deadlocks#6.5 Priority Scheduling (Non-Preemptive)|Full Table in Unit 3]]).

## 🔷 UNIT IV: Memory Management (16 Marks) — [[Unit 4 - Memory Management|Full Unit Notes]]

### 📌 Unit 4: 4-Mark & 6-Mark Questions

#### Q11. Compare Paging and Segmentation.
**Model Answer:**

| Paging | Segmentation |
| :--- | :--- |
| 1. Divides memory into **fixed-size blocks** called **Pages** (logical) and **Frames** (physical). | 1. Divides a program into **variable-size logical units** called **Segments** (Code, Data, Stack). |
| 2. Page size is **fixed by hardware/OS architecture** (e.g., $4\text{ KB}$) and is invisible to the user. | 2. Segment size is **determined by the programmer/compiler** based on logical module boundaries. |
| 3. Uses a **Page Table** to map Page Number ($p$) $\rightarrow$ Frame Number ($f$). | 3. Uses a **Segment Table** to store the physical **Base address** and **Limit (length)** of each segment. |
| 4. Eliminates External Fragmentation, but causes **Internal Fragmentation** on the last page. | 4. Eliminates Internal Fragmentation, but causes **External Fragmentation** between segments in RAM. |
| 5. Logical address is **one-dimensional**, split into Page Number ($p$) and Offset ($d$). | 5. Logical address is **two-dimensional**, specified as Segment Number ($s$) and Offset ($d$). |
| 6. Hardware protection uses access bits (`rwx`) inside the Page Table Entry. | 6. Hardware protection verifies that the offset satisfies $d < \text{Limit}$ before adding Base. |

![Frames in Main Memory vs Pages in Secondary Memory — fixed-size partition mapping eliminating contiguous allocation constraints](assets/paging-frames-pages.png)

![Segmentation Hardware Address Translation — CPU logical address (s,d) verified against Limit register, Base added to offset d, or error trap](assets/segmentation-hardware-translation.png)

- *Reference:* [[Unit 4 - Memory Management#4.3.3 Paging vs Segmentation Comprehensive Comparison Table (MSBTE 6-Mark Question)|Unit 4, Section 4.3.3]]

#### Q11b. Compare Fixed Partitioning and Variable Partitioning with neat diagrams.
**Model Answer:**

| Fixed Partitioning (MFT) | Variable Partitioning (MVT) |
| :--- | :--- |
| 1. Main memory is divided into **fixed-size static partitions** at system boot/configuration time. | 1. Partitions are **created dynamically at runtime** to match the exact size requested by each process. |
| 2. The **number of partitions remains constant** throughout execution. | 2. The **number and sizes of partitions change dynamically** as processes load and terminate. |
| 3. Suffers heavily from **Internal Fragmentation** inside allocated partitions. | 3. Has **zero Internal Fragmentation**, but suffers from **External Fragmentation** between partitions. |
| 4. The **degree of multiprogramming is fixed** and bounded by the number of partitions. | 4. The **degree of multiprogramming varies dynamically**, bounded only by total available RAM. |
| 5. Memory compaction is not required because partition boundaries are static. | 5. Requires periodic **Compaction** to merge scattered free holes into a contiguous block. |

![Fixed Size Partitioning with Internal Fragmentation — Block sizes (4MB, 8MB, 8MB, 16MB) showing P1 (1MB) leaving 3MB internal fragmentation](assets/fixed-partitioning.png)

![Dynamic Variable Partitioning — OS, P1 (2MB), P2 (7MB), P3 (1MB), P4 (5MB) allocated dynamically with partition size = process size, zero internal fragmentation](assets/variable-partitioning.png)

- *Reference:* [[Unit 4 - Memory Management#2.3 Fixed vs Variable Partitioning Comparison Table (MSBTE 4-Mark Question)|Unit 4, Section 2.3]]

#### Q12. Explain Demand Paging and Page Fault Handling steps.
**Model Answer:**
- **Demand Paging:** Pages are brought into physical RAM only when referenced by the CPU during execution (using a lazy swapper).
- **Page Fault:** An MMU trap generated when a requested page is not in RAM (Valid bit = 0).
- **Handling Steps:**
  1. MMU detects invalid page bit $\rightarrow$ generates Page Fault Trap.
  2. OS pauses process and saves context.
  3. OS locates missing page on secondary swap storage.
  4. OS finds a free physical frame (or executes page replacement).
  5. Disk transfers page data into the selected RAM frame.
  6. OS updates page table (sets valid bit = 1).
  7. Process context is restored and faulting instruction is restarted.

![Demand Paging Flow — CPU requests page; if in RAM execute, if not trigger Page Fault and load from Disk to free frame](assets/demand-paging.png)

![Page Fault Handling 6-Step Procedure — from CPU reference through MMU trap, OS checks, free frame allocation, disk I/O, and page table update](assets/page-fault-handling.png)

#### Q12b. Compare Contiguous and Non-Contiguous Memory Allocation.
**Model Answer:**

| Contiguous Memory Allocation | Non-Contiguous Memory Allocation |
| :--- | :--- |
| 1. Each process must occupy a **single continuous block** of physical RAM. | 1. A process is divided into blocks (pages/segments) placed in **scattered non-adjacent physical frames**. |
| 2. The **entire process** must reside in RAM before execution begins. | 2. Only **currently referenced pages/segments** need to reside in RAM (supports Virtual Memory). |
| 3. Requires simple hardware support (Base/Relocation and Limit registers). | 3. Requires MMU hardware support with Page Tables or Segment Tables. |
| 4. Suffers from both Internal Fragmentation (Fixed) and External Fragmentation (Variable). | 4. Paging completely eliminates External Fragmentation, leaving only minor Internal Fragmentation. |
| 5. Memory utilization is lower because small scattered holes cannot fit a whole process. | 5. Memory utilization is very high because any free physical frame can hold any page. |
| 6. **Examples:** Single Contiguous, Fixed Partitioning (MFT), Variable Partitioning (MVT). | 6. **Examples:** Paging, Segmentation, Demand Paging. |
- *Reference:* [[Unit 4 - Memory Management#1.3 Contiguous vs Non-Contiguous Memory Allocation (MSBTE 4-Mark Question)|Unit 4, Section 1.3]]

#### Q12c. Compare Internal Fragmentation and External Fragmentation.
**Model Answer:**

| Internal Fragmentation | External Fragmentation |
| :--- | :--- |
| 1. Unused memory wasted **inside** an allocated partition or fixed-size block. | 1. Unused memory wasted **outside** allocated blocks as scattered non-contiguous free holes. |
| 2. Caused by allocating memory in fixed-size blocks larger than what the process requested. | 2. Caused by dynamic loading and unloading of variable-sized processes leaving small gaps. |
| 3. Occurs in **Fixed Partitioning (MFT)** and **Paging** (on the last page of a process). | 3. Occurs in **Variable Partitioning (MVT)** and **Segmentation**. |
| 4. Wasted space is locked inside the partition until the owning process terminates. | 4. Total free space is sufficient for a request, but unusable because it is not contiguous. |
| 5. **Solution:** Use variable partitioning or smaller fixed page sizes. | 5. **Solution:** Perform memory **Compaction** or switch to non-contiguous **Paging**. |
- *Reference:* [[Unit 4 - Memory Management#2.4 Internal vs External Fragmentation (S26 Recent Paper Priority!)|Unit 4, Section 2.4]]

#### Q12d. Differentiate between a Page and a Frame.
**Model Answer:**

| Page | Frame |
| :--- | :--- |
| 1. A **Page** is a fixed-size block of **Logical (Virtual) Address Space**. | 1. A **Frame** is a fixed-size block of **Physical Main Memory (RAM)**. |
| 2. Generated logically by the **CPU / Compiler** from the program's address space. | 2. Partitioned physically on **RAM hardware** by the operating system. |
| 3. Addressed using a **Page Number ($p$)** and Page Offset ($d$). | 3. Addressed using a **Frame Number ($f$)** and Frame Offset ($d$). |
| 4. Stored on secondary disk (backing store) and loaded into RAM frames as needed. | 4. Resides strictly inside physical RAM silicon chips. |
| 5. Mapped per process via the **Process Page Table** ($p \to f$). | 5. Tracked system-wide via the OS **Frame Table** (Free Frame List). |
- *Reference:* [[Unit 4 - Memory Management#4.3.1 Paging|Unit 4, Section 4.3.1]]

#### Q12e. Compare Bitmap (Bit Vector) and Linked List Free Space Management.
**Model Answer:**

| Bitmap (Bit Vector) | Linked List Method |
| :--- | :--- |
| 1. Uses a compact array of bits where each block is 1 bit (`0` = Allocated, `1` = Free). | 1. Chains all free blocks together using pointers stored inside the free blocks themselves. |
| 2. Fast bitwise hardware search, scanning words sequentially in RAM. | 2. Fast for allocating a single block from the head, but slow when scanning for specific sizes. |
| 3. Requires dedicated memory space proportional to total storage capacity. | 3. Requires **zero extra table space** because pointers reside inside unused free holes. |
| 4. Easy to locate $n$ **contiguous free blocks** at once. | 4. Difficult to locate contiguous blocks because pointers must be chased across blocks. |
- *Reference:* [[Unit 4 - Memory Management#4.1.3 Free Space Management Techniques: Bitmap and Linked List|Unit 4, Section 4.1.3]]

#### Q12f. Numerical: Solve Dynamic Memory Partitioning using First Fit, Best Fit, and Worst Fit.
**Problem:** Memory holes in order: $100\text{ KB}, 500\text{ KB}, 200\text{ KB}, 300\text{ KB}, 600\text{ KB}$.  
Processes arrive in order: $P_1 = 212\text{ KB}, P_2 = 417\text{ KB}, P_3 = 112\text{ KB}, P_4 = 426\text{ KB}$.  
Show allocation for each algorithm and state which processes wait.

**Model Answer:**
- **First Fit:**
  - $P_1 (212\text{ KB}) \to$ Hole 2 ($500\text{ KB}$), leaves $288\text{ KB}$.
  - $P_2 (417\text{ KB}) \to$ Hole 5 ($600\text{ KB}$), leaves $183\text{ KB}$.
  - $P_3 (112\text{ KB}) \to$ Hole 2 ($288\text{ KB}$), leaves $176\text{ KB}$.
  - $P_4 (426\text{ KB}) \to$ **Must wait** (no remaining hole $\ge 426\text{ KB}$).
- **Best Fit:**
  - $P_1 (212\text{ KB}) \to$ Hole 4 ($300\text{ KB}$), leaves $88\text{ KB}$.
  - $P_2 (417\text{ KB}) \to$ Hole 2 ($500\text{ KB}$), leaves $83\text{ KB}$.
  - $P_3 (112\text{ KB}) \to$ Hole 3 ($200\text{ KB}$), leaves $88\text{ KB}$.
  - $P_4 (426\text{ KB}) \to$ Hole 5 ($600\text{ KB}$), leaves $174\text{ KB}$.
  - **Result: All processes successfully allocated!**
- **Worst Fit:**
  - $P_1 (212\text{ KB}) \to$ Hole 5 ($600\text{ KB}$), leaves $388\text{ KB}$.
  - $P_2 (417\text{ KB}) \to$ Hole 2 ($500\text{ KB}$), leaves $83\text{ KB}$.
  - $P_3 (112\text{ KB}) \to$ Hole 5 ($388\text{ KB}$), leaves $276\text{ KB}$.
  - $P_4 (426\text{ KB}) \to$ **Must wait** (largest remaining is $300\text{ KB} < 426\text{ KB}$).
- *Reference:* [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 3: Dynamic Memory Allocation (First Fit, Best Fit, Worst Fit)|Problem Solver, Problem 3]]

#### Q12g. Numerical: Solve Page Replacement for Reference String `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1` with 3 Frames and 4 Frames.
**Model Answer:**
- **3-Frame Solved Summary:**

| Algorithm | Hits | Page Faults | Hit Ratio | Fault Ratio | Eviction Policy |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **FIFO (First In First Out)** | 5 | **15 Faults** | $5/20 = 25.0\%$ | $15/20 = 75.0\%$ | Replaces oldest loaded page |
| **LRU (Least Recently Used)** | 8 | **12 Faults** | $8/20 = 40.0\%$ | $12/20 = 60.0\%$ | Replaces page unused for longest time |
| **Optimal Replacement (OPT)**| 11 | **9 Faults** | $11/20 = 55.0\%$ | $9/20 = 45.0\%$ | Replaces page not needed for longest future time |

- **3 Frames vs 4 Frames Comparison Table:**

| Algorithm | Faults (3 Frames) | Hits (3 Frames) | Faults (4 Frames) | Hits (4 Frames) | 4-Frame Hit Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Optimal (OPT)** | **9** | 11 | **8** | 12 | **60.0%** (Benchmark) |
| **LRU** | **12** | 8 | **8** | 12 | **60.0%** (Matches OPT!) |
| **FIFO** | **15** | 5 | **10** | 10 | **50.0%** |

- **Step-by-Step Reason for Winner:** Optimal is theoretically best because it utilizes future knowledge, yielding the theoretical minimum number of page faults (9 faults on 3 frames, 8 faults on 4 frames). LRU approximates Optimal well and reaches Optimal performance (8 faults) when given 4 frames.
- *Alternate String (Mr. V.N. Kukre Handout, Page 12):* `1, 2, 3, 4, 2, 1, 5, 6, 2, 1, 2, 3, 7, 6, 3, 2, 1, 2, 3, 6` results in FIFO = 16 / LRU = 15 / OPT = 11 faults (3 frames) and FIFO = 14 / LRU = 10 / OPT = 8 faults (4 frames).
- *Reference:* [[Unit 4 - Memory Management#📝 Problem 10.3: MSBTE Syllabus Assignment 20-Step Reference String (3 vs 4 Frames)|Unit 4, Problem 10.3]]

#### Q12h. Compare Swapping and Paging.
**Model Answer:**

| Swapping | Paging |
| :--- | :--- |
| 1. Moves an **entire process address space** between main memory (RAM) and secondary disk backing store. | 1. Divides logical memory into **fixed-size pages** and loads individual pages into physical frames. |
| 2. Transfers the **entire process** (code, data, heap, stack) as a single coarse unit. | 2. Transfers a **single fixed-size page** (typically $4\text{ KB}$) at a time. |
| 3. Suffers from **External Fragmentation** in variable-partition memory systems. | 3. **Eliminates External Fragmentation** completely; only minor Internal Fragmentation on the last page. |
| 4. Incurs **high disk I/O transfer overhead** because multi-megabyte processes are moved. | 4. Incurs **low disk transfer overhead** because only small $4\text{ KB}$ pages are moved on demand. |
| 5. Traditionally requires **contiguous physical RAM** to reload a swapped-in process. | 5. Completely **non-contiguous**; pages can be placed in any available physical frames. |
| 6. Requires simple Base and Limit relocation registers. | 6. Requires MMU hardware and a Page Table Base Register (PTBR). |
- *Reference:* [[Unit 4 - Memory Management#4.2.1 Swapping *(Medium Risk — Tier 3)*|Unit 4, Section 4.2.1]]

#### Q12i. Compare Pure Paging and Demand Paging.
**Model Answer:**

| Pure Paging (Traditional Paging) | Demand Paging (Virtual Memory) |
| :--- | :--- |
| 1. **All pages of a process** are pre-loaded into physical RAM before execution starts. | 1. Pages are **loaded lazily on demand** only when referenced by the CPU during execution. |
| 2. Physical RAM must hold the **entire process footprint** at once. | 2. Process can execute with **only a few active pages** resident in physical RAM. |
| 3. **Zero page faults** occur during runtime because all pages are pre-loaded. | 3. **Page faults occur routinely** whenever an unmapped valid page is accessed for the first time. |
| 4. Logical address space **cannot exceed physical RAM** capacity. | 4. Logical address space **can be much larger than physical RAM** capacity. |
| 5. High initial startup latency while all pages are read from disk into RAM. | 5. Near-instant startup because execution begins as soon as the first entry page is loaded. |
| 6. Uses a basic Page Table without needing page replacement algorithms. | 6. Requires a Valid/Invalid bit in each PTE, Page Fault trap handler, and Page Replacement algorithms. |
- *Reference:* [[Unit 4 - Memory Management#4.4.2 Demand Paging *(High-Risk Syllabus Blindspot)*|Unit 4, Section 4.4.2]]

---

## 🔷 UNIT V: File Management (10 Marks) — [[Unit 5 - File Management|Full Unit Notes]]

### 📌 Unit 5: 4-Mark & 6-Mark Questions

#### Q13. Compare Contiguous, Linked, and Indexed File Allocation Methods.
**Model Answer:**

| Contiguous Allocation | Linked Allocation | Indexed Allocation |
| :--- | :--- | :--- |
| 1. Each file occupies a set of **consecutive physical blocks** on disk. | 1. Each file is a **linked chain of scattered disk blocks** connected by pointers. | 1. All block pointers of a file are stored in a **single dedicated Index Block**. |
| 2. Supports **fast direct (random) access** as well as sequential access. | 2. Supports **sequential access only**; direct access requires slow linear pointer traversal. | 2. Supports **fast direct (random) access** without external fragmentation. |
| 3. Suffers from **severe External Fragmentation** as files are deleted. | 3. Has **zero External Fragmentation**; any free block can be used. | 3. Has **zero External Fragmentation**; any free block can be used. |
| 4. Directory entry stores `[Start Block, Length]`. | 4. Directory entry stores `[Start Block, End Block]`. | 4. Directory entry stores `[Index Block Number]`. |
| 5. **Examples:** CD-ROMs, DVDs. | 5. **Examples:** MS-DOS FAT File System. | 5. **Examples:** UNIX/Linux inode (`ext4`). |
- *Reference:* [[Unit 5 - File Management#5.3 File Allocation Methods: Contiguous allocation, Linked allocation, Indexed allocation|Unit 5, Section 4]]

#### Q14. Explain the Linux File Permission Model and `chmod` command.
**Model Answer:**
- Permissions are split into 3 user categories with 3 permission bits (`rwx`):
  - **User (u), Group (g), Others (o)**
  - `Read (r) = 4`, `Write (w) = 2`, `Execute (x) = 1`.
- **`chmod` Syntax:** `chmod <octal_mode> <filename>`
  - *Example:* `chmod 755 script.sh`
    - Owner: $4 + 2 + 1 = 7$ (`rwx`)
    - Group: $4 + 0 + 1 = 5$ (`r-x`)
    - Others: $4 + 0 + 1 = 5$ (`r-x`)
#### Q13b. Explain the Layered Architecture of File System Structure with a neat diagram.
**Model Answer:**
- **Overview:** Operating systems implement file systems using a modular **6-Layer Architecture** (Silberschatz / MSBTE standard):

![File System Structure: Layered Architecture — Application Programs → Logical File System → File-Organization Module → Basic File System → I/O Control → Devices](assets/file-system-layers.png)

- **Explanation of 6 Layers:**
  1. **Application Programs:** User applications making high-level I/O calls (`fopen()`, `read()`, `write()`).
  2. **Logical File System:** Manages directory hierarchy, metadata, File Control Blocks (FCB), and security access rights.
  3. **File-Organization Module:** Translates logical block addresses ($0, 1, 2 \dots$) to physical disk block addresses based on file allocation scheme; manages free disk blocks.
  4. **Basic File System:** Issues device-independent generic read/write block commands; manages memory buffer caches to minimize disk operations.
  5. **I/O Control:** Contains Device Drivers and Interrupt Handlers that translate generic block commands into hardware-specific controller instructions.
  6. **Devices:** Physical non-volatile storage media (Hard disks, SSDs, magnetic tapes).
- *Reference:* [[Unit 5 - File Management#5.1.2 File System Structure (Layered Architecture)|Unit 5, Section 2]]

#### Q13c. Compare Sequential Access and Direct Access Methods.
**Model Answer:**

| Sequential Access | Direct Access (Relative Access) |
| :--- | :--- |
| 1. Information in the file is processed **strictly in linear order**, one record after another. | 1. Any logical block in the file can be **accessed directly in arbitrary order** without scanning prior records. |
| 2. The file pointer advances **automatically** to the next record on every `read next` or `write next`. | 2. The file pointer is positioned **explicitly** to target block $n$ using `seek(n)`. |
| 3. Access is **slow for random lookups**; reaching record $n$ requires reading $1 \dots (n-1)$ first. | 3. Access is **very fast for random lookups** via direct block-address calculation. |
| 4. Based on a **magnetic tape model** of files. | 4. Based on a **magnetic/solid-state disk model** of files. |
| 5. **Examples:** Compilers reading source code, sequential log files, audio/video streams. | 5. **Examples:** Relational database management systems (SQL), airline reservation systems. |
- *Reference:* [[Unit 5 - File Management#5.2 Accessing Methods: Sequential, Direct|Unit 5, Section 5.2]]

#### Q13d. Compare Single-Level, Two-Level, and Tree-Structured Directory Structures.
**Model Answer:**

| Single-Level Directory | Two-Level Directory | Tree-Structured Directory |
| :--- | :--- | :--- |
| 1. All files reside in **one single flat root directory**. | 1. A **Master File Directory (MFD)** points to separate **User File Directories (UFDs)** for each user. | 1. A hierarchical root directory contains **arbitrarily nested subdirectories and files**. |
| 2. Suffers from **naming collisions**; all files must have globally unique names. | 2. Solves naming collisions **between different users**, as each user has an isolated UFD. | 2. Completely **eliminates naming collisions** across different directory paths. |
| 3. Does not use pathnames (only a flat file name). | 3. Uses a two-part path: `User_Name/File_Name`. | 3. Supports full **Absolute** and **Relative pathnames**. |
| 4. Cannot group files logically by topic or user. | 4. Groups files by owner user only; no subdirectories allowed inside a UFD. | 4. Allows users to create **unlimited subdirectories** to group files by project or topic. |
| 5. **Example:** Early microcomputer systems (CP/M). | 5. **Example:** Early multi-user mainframe batch systems. | 5. **Example:** Modern Windows, Linux, UNIX, macOS. |
- *Reference:* [[Unit 5 - File Management#5.4 Directory Structure: Single level, Two level, Tree structured Directory|Unit 5, Section 5.4]]

#### Q13e. Compare Logical File System and Physical File System.
**Model Answer:**

| Logical File System | Physical File System |
| :--- | :--- |
| 1. High-level abstraction layer (Layer 2) of the file system architecture. | 1. Low-level hardware interface layer (Layers 5 & 6) of the file system architecture. |
| 2. Manages **file names, directory trees, permissions, and File Control Blocks (FCBs / inodes)**. | 2. Manages **device drivers, physical disk sectors, cylinders, tracks, and DMA buffers**. |
| 3. Presents a file to users as an **abstract byte stream or logical records**. | 3. Handles storage as **fixed-size physical disk blocks/sectors** (512 B or 4 KB). |
| 4. Completely **device-independent** across HDDs, SSDs, and flash drives. | 4. Highly **device-dependent**, customized for specific storage controller hardware. |
- *Reference:* [[Unit 5 - File Management#5.1.2 File System Structure (Layered Architecture)|Unit 5, Section 5.1.2]]

#### Q13f. Compare Hard Link and Soft Link (Symbolic Link).
**Model Answer:**

| Hard Link | Soft Link (Symbolic Link) |
| :--- | :--- |
| 1. Shares the **exact same inode number** and physical data blocks as the original file. | 1. Has its **own distinct inode number** and stores only the text pathname of the target file. |
| 2. Points **directly to the underlying file inode** on disk. | 2. Acts as a **shortcut pointer** to the target file's path name. |
| 3. If the original file name is deleted, the **file data remains accessible** via the hard link. | 3. If the original file is deleted, the soft link becomes a **broken (dangling) link**. |
| 4. **Cannot cross across different file systems** or disk partitions. | 4. **Can link across different file systems**, disk partitions, and network mounts. |
| 5. **Cannot link to directories** (prohibited to prevent cyclic directory loops). | 5. **Can link to both files and directories** freely. |
| 6. Created using: `ln file.txt hardlink.txt`. | 6. Created using: `ln -s file.txt symlink.txt`. |
- *Reference:* [[Unit 5 - File Management#7.2 Hard Link vs Soft Link (Symbolic Link)|Unit 5, Section 7.2]]

#### Q13g. Compare Absolute Pathname and Relative Pathname.
**Model Answer:**

| Absolute Pathname | Relative Pathname |
| :--- | :--- |
| 1. Always starts from the **Root Directory** (`/` in Linux, `C:\` in Windows). | 1. Always starts from the **Current Working Directory (CWD)**. |
| 2. Begins with a leading root slash `/` or drive letter. | 2. Does **not** begin with a leading root slash; starts with a folder/file name, `.`, or `..`. |
| 3. Resolves to the **exact same file regardless** of the user's current working directory. | 3. Meaning **depends on the current working directory** and changes if the user runs `cd`. |
| 4. **Example:** `/var/log/syslog` | 4. **Example:** `notes/os.md` or `../images/diagram.png` |
- *Reference:* [[Unit 5 - File Management#7.3 Absolute Pathname vs Relative Pathname|Unit 5, Section 7.3]]

#### Q13h. Compare File and Directory.
**Model Answer:**

| File | Directory |
| :--- | :--- |
| 1. A **File** is a named collection of related user data, source code, or program instructions on disk. | 1. A **Directory** is a system structure that catalogs file names and maps them to their FCBs/inodes. |
| 2. Contains actual **application payload bytes** (text, binary executables, media). | 2. Contains a table of **`(File Name, Inode Number)` directory entries**. |
| 3.Directly edited, read, and written by user applications (`open()`, `read()`, `write()`). | 3. Managed via directory system calls (`mkdir()`, `rmdir()`, `opendir()`, `readdir()`). |
| 4. Identified by a leading `-` in Linux `ls -l` output (e.g., `-rw-r--r--`). | 4. Identified by a leading `d` in Linux `ls -l` output (e.g., `drwxr-xr-x`). |
- *Reference:* [[Unit 5 - File Management#7.1 File vs Directory Comparison Table (MSBTE 4-Mark Core Distinction)|Unit 5, Section 7.1]]

#### Q14b. Numerical: Compute Effective Permissions from Linux Umask (`022`, `027`, `077`).
**Problem:** In Linux, what will be the effective octal permission and symbolic string for newly created regular files and directories if the `umask` is set to `022`, `027`, and `077`?
**Model Answer:**
- **Base Permissions:**
  - Regular File Base: `666` (`rw-rw-rw-`) — execute bit is disabled by default for security.
  - Directory Base: `777` (`rwxrwxrwx`) — execute bit is required to enter/search directories.
- **Formulas:**
  $$\text{Effective File Permission} = 666 - \text{Umask}$$
  $$\text{Effective Directory Permission} = 777 - \text{Umask}$$

| Umask | File Permission (Octal) | File Symbolic String | Directory Permission (Octal) | Directory Symbolic String | Security Use Case |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`022`** | $666 - 022 = \mathbf{644}$ | `-rw-r--r--` | $777 - 022 = \mathbf{755}$ | `drwxr-xr-x` | Standard user default environment |
| **`027`** | $666 - 027 = \mathbf{640}$ | `-rw-r-----` | $777 - 027 = \mathbf{750}$ | `drwxr-x---` | Group collaborative work; blocked from others |
| **`077`** | $666 - 077 = \mathbf{600}$ | `-rw-------` | $777 - 077 = \mathbf{700}$ | `drwx------` | High-security, strictly confidential to owner |

- *Reference:* [[Unit 5 - File Management#📝 Problem 5.3: Linux File Permission Octal & Symbolic Calculations *(Syllabus Blindspot)*|Unit 5, Problem 5.3]]

---

## 🔷 High-Frequency Board Questions from Reference Papers

> [!NOTE] 💡 Theoretical Extension / Beyond Explicit MSBTE Heading
> The 50-Percent Rule is a statistical theorem by Donald Knuth modeling external fragmentation in dynamic variable partitioning; included for theoretical depth.

#### Q15. What is the Convoy Effect in the FCFS scheduling algorithm? Explain with an example.
**Model Answer:**
- **Definition:** The Convoy Effect occurs when a CPU-intensive (CPU-bound) process holds the CPU for an extended duration, causing many I/O-intensive processes to wait behind it in the ready queue.
- **Phenomenon:**
  1. While the CPU-bound process runs, I/O devices sit idle.
  2. When it finally moves to I/O, all short I/O-bound jobs quickly pass through the CPU and return to I/O queues.
  3. The CPU then sits completely idle waiting for I/O to finish.
- **Result:** Drastic drop in both CPU and device utilization.
- *Reference:* [[Unit 3 - CPU Scheduling and Deadlocks#6.1 First-Come, First-Served (FCFS) Scheduling|Unit 3, Section 6.1]]

#### Q16. What is Belady's Anomaly? Illustrate with an example.
**Model Answer:**
- **Definition:** Belady's Anomaly is the unexpected phenomenon in certain page replacement algorithms (specifically FIFO) where **increasing the number of allocated physical frames results in an INCREASE in the number of page faults** for a given reference string.
- **Algorithms Affected:**
  - **Suffers from Belady's Anomaly:** First-In, First-Out (**FIFO**).
  - **Immune (Never Suffer):** Stack algorithms such as **LRU (Least Recently Used)** and **Optimal Page Replacement** because $M(n) \subseteq M(n+1)$.
- **Mathematical Proof Example:**
  - **Reference String:** `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`
  - **With 3 Frames (FIFO):** Yields **9 Page Faults**.
  - **With 4 Frames (FIFO):** Yields **10 Page Faults**.
  - *Conclusion:* Increasing frames from 3 to 4 increased faults from 9 to 10, proving Belady's Anomaly.
- *Reference:* [[Unit 4 - Memory Management#9.1 Belady's Anomaly Proof (High-Yield MSBTE Question)|Unit 4, Section 9.1]] and [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 4c: Belady's Anomaly Numerical Proof (FIFO 3 Frames vs 4 Frames)|Formula Solver Problem 4c]]

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- 🖥️ **Unit 1 Notes:** [[Unit 1 - Operating System Services and Components]]
- ⚙️ **Unit 2 Notes:** [[Unit 2 - Process Management]]
- ⚡ **Unit 3 Notes:** [[Unit 3 - CPU Scheduling and Deadlocks]]
- 🧠 **Unit 4 Notes:** [[Unit 4 - Memory Management]]
- 📁 **Unit 5 Notes:** [[Unit 5 - File Management]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver|MSBTE Formula & Numerical Problem Solver]]
- 🐧 **Linux Commands & Practical Reference:** [[Linux Commands & Practical Reference]]
