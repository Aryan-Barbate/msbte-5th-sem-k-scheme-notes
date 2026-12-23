---
title: "Unit II: Process Management"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 2
unit_name: "Process Management"
weightage_marks: 14
learning_hours: 10
mapped_co: "CO2 - Describe the different aspects of Process Management in an Operating System."
aliases:
  - "Unit 2"
  - "Process Management"
  - "Process Management & IPC"
  - "OS Unit 2"
tags:
  - msbte
  - os
  - unit2
  - semester5
  - diploma
  - process-management
  - pcb
  - schedulers
  - context-switch
  - ipc
  - threads
  - pyq-tier1
  - pyq-tier2
---

# ⚙️ Unit - II Process Management

> [!abstract] MSBTE Unit Overview (Course Code: 315319)
> - **Unit Weightage:** **14 Marks (20.00% of Board Theory Paper)**
> - **Cognitive Distribution:** R-Level: 2 Marks, U-Level: 6 Marks, A-Level: 6 Marks
> - **Learning Hours:** 10 Hours
> - **Course Outcome:** CO2 — Describe the different aspects of Process Management in an Operating System.
> - **MSBTE Syllabus Topics:**
>   - **2.1 Processes:** process state, process control block
>   - **2.2 Process Scheduling:** scheduling queues, types of schedulers, context switch
>   - **2.3 Inter Process Communication:** Shared memory system, Message passing system
>   - **2.4 Threads:** Benefits, User and Kernel level threads, Multithreading Models: One to One, Many to One, Many to Many
>   - **2.5 Execute process commands like:** top, ps, kill, wait, sleep, exit, nice

> [!important] 🎯 MSBTE Exam & PYQ High-Yield Mapping Matrix (Course Code: 315319)
> Compiled from MSBTE Board Examination Papers (**Winter 2023, Summer 2024, Winter 2024, Summer 2025, Winter 2025**) & **OSY Question Bank**.
> 
> ### 📊 Table 1: Official Board Exam Frequency & Citation Matrix
> | Category | Question & Exam Topic | Exam Repetition & Sessions | Marks | Direct Section Link |
> | :---: | :--- | :---: | :---: | :--- |
> | **VVI** | Draw and explain neat labelled Process State Diagram with all state transitions | **Repeated 4 Times**<br>`W-23, S-24, W-24, S-25` | 2M / 4M | [[#2.1.2 Process States (5-State Process Model)|§ 2.1.2 Process State Diagram]] |
> | **VVI** | Define PCB. Draw PCB diagram and explain its components/information fields | **Repeated 3 Times**<br>`S-24, W-24, S-25` | 2M / 4M | [[#2.1.3 Process Control Block (PCB)|§ 2.1.3 PCB Diagram & Fields]] |
> | **VVI** | Differentiate between User Level Threads (ULT) and Kernel Level Threads (KLT) | **Repeated 3 Times**<br>`W-23, S-24, W-24` | 4M | [[#2.4.3 User-Level Threads (ULT) vs Kernel-Level Threads (KLT)|§ 2.4.3 ULT vs KLT]] |
> | **IMP** | Explain Context Switching / CPU switch from process to process with neat diagram | **Repeated 2 Times**<br>`W-23, S-24` | 4M | [[#2.2.3 Context Switch|§ 2.2.3 Context Switch]] |
> | **IMP** | Define scheduler. Describe types of CPU schedulers: Long, Short, Medium Term | **Repeated 3 Times**<br>`S-24, S-25, W-25` | 2M / 4M | [[#2.2.2 Types of Schedulers|§ 2.2.2 Types of Schedulers]] |
> | **IMP** | Explain Inter-Process Communication (IPC): Shared Memory & Message Passing | **Repeated 3 Times**<br>`W-23, S-24, S-25` | 4M / 6M | [[#2.3 Inter Process Communication: Shared memory system, Message passing system|§ 2.3 IPC Models]] |
> | **IMP** | Explain Linux commands with syntax and output: ps, kill, sleep, wait, exit, nice, top | **Repeated 3 Times**<br>`W-23, S-24, W-24, W-25` | 2M / 4M / 6M | [[#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|§ 2.5 Linux Commands]] |
> | **ADD** | Describe Multithreading models: Many-to-One, One-to-One, Many-to-Many | `S-25, W-25` | 4M | [[#2.4.4 Multithreading Models|§ 2.4.4 Multithreading Models]] |
> 
> ### 📋 Table 2: Question Bank Mapping Checklist
> | Question Bank Q# | Question Text & Type | Marks | Target Section in Notes |
> | :---: | :--- | :---: | :--- |
> | **Q1, Q16** | Define process, process states / Draw state diagram and explain transitions `[Repeated PYQ]` | 2M / 4M | [[#2.1.1 Process Concept (Program vs Process)|§ 2.1.1]], [[#2.1.2 Process States (5-State Process Model)|§ 2.1.2 State Diagram]] |
> | **Q2, Q17** | Define PCB / Draw PCB and explain stored information fields `[Repeated PYQ]` | 2M / 4M | [[#2.1.3 Process Control Block (PCB)|§ 2.1.3 PCB Diagram & Fields]] |
> | **Q3, Q20** | What is context switch? / Information saved & restored during switch `[Repeated PYQ]` | 2M / 4M | [[#2.2.3 Context Switch|§ 2.2.3 Context Switch Flow]] |
> | **Q4, Q18** | Scheduling queues definition & types / Explain purpose with diagram `[PYQ Practice]` | 2M / 4M | [[#2.2.1 Scheduling Queues Flow|§ 2.2.1 Scheduling Queues]] |
> | **Q5, Q19** | Define scheduler / Functions of LTS, STS, MTS `[Repeated PYQ Theme]` | 2M / 4M | [[#2.2.2 Types of Schedulers|§ 2.2.2 Scheduler Types]] |
> | **Q6, Q21** | Define thread & multithreading / 4 benefits of multithreading `[Repeated PYQ Theme]` | 2M / 4M | [[#2.4.1 Benefits of Multithreading (MSBTE 4-Mark Question)|§ 2.4.1 Benefits of Threads]] |
> | **Q7** | Differentiate a process and a thread (4-6 points) | 4M | [[#2.4.2 Process vs Thread Comparison (MSBTE 4-Mark / 6-Mark Question)|§ 2.4.2 Process vs Thread]] |
> | **Q8, Q22** | Compare ULT vs KLT (4 points, management, blocking behavior) `[Repeated PYQ Theme]` | 4M | [[#2.4.3 User-Level Threads (ULT) vs Kernel-Level Threads (KLT)|§ 2.4.3 ULT vs KLT]] |
> | **Q9, Q23** | Name thread models / Explain 2 models with diagrams (Many-to-One prep) `[Repeated PYQ]` | 4M | [[#2.4.4 Multithreading Models|§ 2.4.4 Multithreading Models]] |
> | **Q10, Q11, Q12, Q24** | IPC definition, models, shared memory vs message passing, pros/cons `[Repeated PYQ]` | 2M / 4M / 6M | [[#2.3 Inter Process Communication: Shared memory system, Message passing system|§ 2.3 IPC Models]] |
> | **Q13, Q25** | Purpose, syntax & examples of `ps`, `top`, `kill`, `wait`, `sleep`, `exit`, `nice` `[Repeated PYQ]` | 2M / 4M | [[#Master Linux Process Commands Table (MSBTE 4-Mark Question)|§ 2.5 Linux Commands Table]] |
> | **Q26** | Process creation/termination vs ordinary process execution | 4M | [[#2.1.4 Operations on Processes: Creation, Termination, Zombie & Orphan|§ 2.1.4 Process Operations]] |

---

## 2.1 Processes: process state, process control block

### 2.1.1 Process Concept (Program vs Process)
> [!note] 🎯 Examiner Angle: Program vs Process
> - **Typical Question:** *"Differentiate between a Program and a Process."* (4 Marks)
> - **Must-Know Scoring Items:** Passive vs Active entity, secondary storage vs RAM residence, lifespan, resource consumption, PCB association.

- A **Program** is a **passive entity**, like an executable file containing compiled machine instructions stored permanently on disk (e.g., `app.exe`).
- A **Process** is an **active entity**. It is a **program in execution**, loaded into main memory (RAM) with a **Program Counter (PC)** specifying the next instruction to execute, a stack, data section, heap, and a dedicated **Process Control Block (PCB)**.

#### Program vs Process Comparison Table (MSBTE 4-Mark Question)

| Program (Passive Entity) | Process (Active Entity) |
| :--- | :--- |
| 1. A **program** is a **passive, static entity** containing compiled instructions. | 1. A **process** is an **active, dynamic entity**—a program currently in execution. |
| 2. Resides permanently on **secondary storage** (Hard Disk / SSD) as an executable file. | 2. Resides in **main memory (RAM)** while executing on the CPU core. |
| 3. Has an **unlimited lifespan** and remains on disk until manually deleted. | 3. Has a **limited lifespan**; it is created when launched and terminates after execution. |
| 4. Consumes only **secondary disk storage space**. | 4. Actively consumes **CPU time, main memory (RAM), registers, and I/O devices**. |
| 5. Represented on disk by source code or binary files (`.exe`, `.bin`). | 5. Represented in OS kernel by its **Program Counter (PC)** and **Process Control Block (PCB)**. |
| 6. Does not have any **execution state** or control block associated with it. | 6. Managed and tracked through a dedicated **Process Control Block (PCB)**. |

---

### 2.1.2 Process States (5-State Process Model)
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: PROCESS STATE DIAGRAM
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"List different states of a process."* (2 Marks)
>   - *"Draw and explain the 5-state process lifecycle diagram with transitions."* (4M/6M)
> - **Must-Know Scoring Items:**
>   - 1. Correct list of 5 states: `New`, `Ready`, `Running`, `Waiting/Blocked`, `Terminated`.
>   - 2. Neat labeled state transition diagram with correct directional arrowheads.
>   - 3. Explanation of the triggering event for all 6 transitions.

As a process executes, it transitions through different states.Standard **5-State Process Model**:

![5-State Process Model](assets/process-state-5state.png)

#### The Five Process States:
1. **New:** The process is currently being created and its program code is being prepared for memory admission.
2. **Ready:** The process is loaded into main memory (RAM) and is waiting to be allocated a CPU core by the short-term scheduler.
3. **Running:** Instructions are currently being executed by the CPU.
4. **Waiting (Blocked):** The process cannot execute until some external event occurs (such as I/O completion or signal reception).
5. **Terminated (Exit):** The process has finished execution and its OS resources are being deallocated.

#### 5-State Transition Table (MSBTE 4-Mark Question)

| Transition | Cause / Trigger Event | System Call / Event | Responsible Subsystem |
| :--- | :--- | :--- | :--- |
| **New $\to$ Ready** | Process memory allocated and admitted. | Job loading | **Long-Term Scheduler** |
| **Ready $\to$ Running** | Process selected to execute on CPU. | Context switch restore | **Short-Term Scheduler** |
| **Running $\to$ Ready** | Time slice quantum expires. | Timer interrupt / Preemption | **CPU Scheduler** |
| **Running $\to$ Waiting**| Process waits for I/O or an event. | `read()`, `write()`, wait | **System Call Handler** |
| **Waiting $\to$ Ready** | I/O operation completes. | I/O Device interrupt | **Interrupt Handler** |
| **Running $\to$ Terminated**| Execution completes or aborts. | `exit()`, `kill()` | **Process Management** |

---

### 2.1.3 Process Control Block (PCB)
> [!important] 🎯 MSBTE PYQ BADGE: PROCESS CONTROL BLOCK (PCB)
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (W25 Recent Paper Priority!)**
> - **Examiner Angle:**
>   - *"Define PCB. Draw its diagram and explain any four / six fields."* (4 Marks)
>   - **W25 Recent Paper Question:** Describe the contents of PCB with a neat diagram.
> - **Must-Know Scoring Items:**
>   - 1. Definition: Kernel data structure representing a process.
>   - 2. Diagram showing PCB block and sub-blocks.
>   - 3. Explanation of PID, State, PC, Registers, Memory info, Accounting, I/O info.

Every process is represented in the operating system kernel by a **Process Control Block (PCB)** (also called a **Task Control Block**). It is a vital kernel data structure that stores all metadata needed to manage, schedule, and context-switch the process.

![Process Control Block (PCB)](assets/pcb-structure.png)

#### Core Fields of the PCB:
1. **Pointer:** Links the PCB to other PCBs in operating system scheduling queues (e.g., Ready Queue, Device Queue).
2. **Process State:** Current state of the process (`New`, `Ready`, `Running`, `Waiting`, or `Terminated`).
3. **Process ID (PID):** A unique numerical identifier assigned by the kernel to distinguish this process from all others.
4. **Program Counter (PC):** Stores the memory address of the **next machine instruction** to be executed when this process regains the CPU.
5. **CPU Registers:** Saves accumulators, index registers, stack pointers, and condition code flags when an interrupt occurs so execution resumes identically.
6. **Memory Management Information:** Contains pointers to **page tables, segment tables, base and limit registers** describing process memory boundaries.
7. **CPU Scheduling Information:** Process priority number, scheduling queue pointers, and scheduling parameters.
8. **Accounting Information:** Cumulative CPU time consumed, time limits, account numbers, and execution statistics.
9. **I/O Status Information:** List of I/O devices currently allocated to the process and table of open file descriptors.

---

### 2.1.4 Operations on Processes: Creation, Termination, Zombie & Orphan
> [!tip] 🎯 Examiner Angle: Zombie vs Orphan Process
> - **Typical Question:** *"Differentiate between Zombie and Orphan process."* (4 Marks)
> - **Must-Know Scoring Items:** Dead child vs living child, parent status, init PID 1 adoption, process table slot.

- **Process Creation:** A parent process creates a new child process using the **`fork()` system call**. The child duplicates the parent's address space. The **`exec()` system call** replaces the child's image with a new program.
- **Process Termination:** A process terminates when it finishes execution and executes the **`exit()` system call**, returning its status to its parent.
- **Zombie Process (Definition):** A process that has finished execution (`exit()`), but still retains an entry in the OS Process Table because its parent has not yet collected its termination status via `wait()`.
- **Orphan Process (Definition):** An actively executing child process whose parent process has terminated or crashed, which is then adopted by the root system process (`init`, `PID = 1`).

#### Zombie vs Orphan Process Comparison (MSBTE 4-Mark Question)

| Zombie Process | Orphan Process |
| :--- | :--- |
| 1. The child process has already **terminated (dead)**, but its entry remains in the process table. | 1. The child process is still **running (alive)** after its parent process has terminated. |
| 2. Caused when parent fails to invoke the **`wait()` system call** to collect child's exit status. | 2. Caused when parent terminates or crashes before the child finishes execution. |
| 3. Releases all RAM and CPU resources, occupying only a **slot in the kernel Process Table**. | 3. Continues to occupy **full RAM, CPU, and I/O resources** until it completes. |
| 4. The parent process is **still alive and executing** in the system. | 4. The original parent process is **dead (terminated)**. |
| 5. Removed (reaped) once parent finally calls `wait()` or when parent terminates. | 5. Immediately adopted by the **`init` / `systemd` process (`PID = 1`)**, which reaps it on exit. |
| 6. Identified as **`<defunct>` or state `Z`** in `ps` / `top` command output. | 6. Identified by having its Parent Process ID updated to **`PPID = 1`**. |

---

## 2.2 Process Scheduling: scheduling queues, types of schedulers, context switch

### 2.2.1 Scheduling Queues Flow
> [!note] 🎯 MSBTE PYQ Badge: Scheduling Queues
> - **PYQ Frequency:** **1/6 Papers — Tier 2 (Moderate Priority / Blindspot)**
> - **Examiner Angle:** Draw and explain the scheduling queue migration diagram.

Processes migrate among various scheduling queues throughout their lifecycle:
1. **Job Queue:** Set of all processes submitted to the system residing on secondary storage.
2. **Ready Queue:** Set of all processes residing in main memory (RAM), ready and waiting for CPU execution.
3. **Device Queue (I/O Queue):** Set of processes waiting for a specific hardware I/O device (e.g., disk controller, printer).

![Scheduling Queues — Job Queue → Ready Queue → CPU → Exit (with I/O loop)](assets/scheduling-queues.png)

---

### 2.2.2 Types of Schedulers
> [!important] 🎯 MSBTE PYQ BADGE: TYPES OF SCHEDULERS
> - **PYQ Frequency:** **4/6 Papers — Tier 2 (High Recurring Topic)**
> - **Examiner Angle:**
>   - *"List three types of schedulers and explain their functions."* (4 Marks)
>   - *"Differentiate between Long-Term Scheduler and Short-Term Scheduler."* (4 Marks)
>   - *"Compare Long-Term, Short-Term, and Medium-Term Schedulers."* (6 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Long-Term Scheduler: Job scheduler, secondary disk to RAM, controls degree of multiprogramming.
>   - 2. Short-Term Scheduler: CPU scheduler, ready queue to CPU, executes in milliseconds.
>   - 3. Medium-Term Scheduler: Swapper, handles overcommitted memory via Swap In / Swap Out.

1. **Long-Term Scheduler (Job Scheduler):**
   - Selects jobs from the disk job pool and loads them into main memory RAM (**New $\to$ Ready**).
   - Executes infrequently (every few seconds or minutes).
   - Directly controls the **degree of multiprogramming** (number of processes in memory).
   - Strives to maintain a balanced mix of **CPU-bound and I/O-bound processes**.
2. **Short-Term Scheduler (CPU Scheduler):**
   - Selects a process from the Ready Queue in RAM and allocates the CPU to it (**Ready $\to$ Running**).
   - Executes very frequently (every **$10\text{ ms} - 100\text{ ms}$**).
   - Must be extremely fast to minimize scheduling overhead.
3. **Medium-Term Scheduler (Swapper):**
   - Temporarily removes processes from RAM to secondary disk storage (**Swap Out**) and re-introduces them later (**Swap In**).
   - Reduces the **degree of multiprogramming** when physical memory is overcommitted.

#### Long-Term Scheduler vs Short-Term Scheduler (MSBTE 4-Mark Question)

| Long-Term Scheduler (LTS) | Short-Term Scheduler (STS) |
| :--- | :--- |
| 1. Also known as the **Job Scheduler**. | 1. Also known as the **CPU Scheduler**. |
| 2. Selects jobs from disk and loads them into **main memory (RAM)**. | 2. Selects a process from the **Ready Queue in RAM** and allocates CPU. |
| 3. Executes **infrequently** (once every few seconds or minutes). | 3. Executes **very frequently** (once every few milliseconds). |
| 4. Directly controls and increases the **degree of multiprogramming**. | 4. Does not alter the degree of multiprogramming. |
| 5. Performs the state transition from **New $\to$ Ready**. | 5. Performs the state transition from **Ready $\to$ Running**. |
| 6. Balances the mix of I/O-bound and CPU-bound processes. | 6. Maximizes immediate CPU utilization and interactive response. |

#### Master Schedulers Comparison Table (MSBTE 6-Mark Question)

| Parameter | Long-Term Scheduler (LTS) | Short-Term Scheduler (STS) | Medium-Term Scheduler (MTS) |
| :--- | :--- | :--- | :--- |
| **Primary Alias** | **Job Scheduler** | **CPU Scheduler** | **Process Swapper** |
| **Transition** | **New $\to$ Ready** | **Ready $\to$ Running** | **Suspended $\leftrightarrow$ Ready** |
| **Speed / Frequency** | Slow / Infrequent | Extremely Fast / Milliseconds | Moderate / On Memory Demand |
| **Multiprogramming** | Controls & increases degree | Does not modify degree | **Reduces degree of multiprogramming** |
| **Modern Status** | Minimal in desktop OS | Mandatory in all systems | Essential in Virtual Memory |

---

### 2.2.3 Context Switch
> [!important] 🎯 MSBTE BOARD EXAM BADGE: CONTEXT SWITCHING (W-23, S-24 | 4M)
> - **Board Exam Citation:** **Repeated 2 Times: Winter 2023, Summer 2024** (4 Marks)
> - **Question Bank Q3 & Q20:** *"What is a context switch? Describe context switching and explain the information saved and restored during a switch."* [Repeated PYQ Theme]
> - **Examiner Angle:** Define Context Switch, explain why it is pure system overhead, list the exact state information saved & restored, and draw the process-to-process switch flow.

A **Context Switch** is the mechanism of **saving the state (context) of a currently executing process** into its PCB and **restoring the saved state of the next selected process** from its PCB into CPU hardware registers so it can resume execution seamlessly.

![Context Switch Mechanism — CPU Switch from Process to Process](assets/context-switch.png)

#### Specific State Information Saved and Restored During Context Switch:
1. **Program Counter (PC):** Points to the exact memory address of the next instruction to execute upon resumption.
2. **CPU General-Purpose Registers:** Accumulator, index registers, stack pointer (SP), and status/flags register (condition codes).
3. **Memory Management Information:** Page tables, segment tables, base and limit registers defining process virtual memory space.
4. **Process Scheduling State & Priority:** Priority level, accounting statistics, and scheduling queue pointers.
5. **I/O Status Information:** List of open file descriptors, allocated I/O devices, and outstanding pending requests.

- **Why it is Pure System Overhead:** The CPU performs **zero useful user computation** while context switching is taking place; execution cycles are consumed purely by kernel data movement and register saving/restoration (typically taking $1\text{ to }1000\text{ microseconds}$).
- **Triggers for Context Switch:**
  1. **Clock / Timer Interrupt:** Time quantum expired in Round-Robin scheduling.
  2. **I/O Request / System Call:** Process voluntarily surrenders CPU to await disk or network I/O.
  3. **Preemption:** Higher priority process arrives in the Ready Queue.

---

## 2.3 Inter Process Communication: Shared memory system, Message passing system
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: IPC
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Examiner Angle:**
>   - *"What is IPC? Explain Shared Memory IPC and Message Passing IPC with neat diagrams."* (4M/6M)
>   - *"Differentiate between Shared Memory and Message Passing systems."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Shared Memory diagram showing shared region in RAM + user-space data access.
>   - 2. Message Passing diagram showing communication mailboxes via OS Kernel.
>   - 3. 4-6 point comparison table (speed, kernel intervention, synchronization, suitability).

Processes executing concurrently can be independent or cooperating. Cooperating processes require an **Inter-Process Communication (IPC)** mechanism to exchange data and synchronize actions.

### 2.3.1 Shared Memory System
- **Concept:** Communicating processes establish a **common region of shared physical RAM** that both processes can read and write directly.
- **Working:**
  - Process A creates the shared segment via OS system calls (`shmget`, `shmat`).
  - Process B attaches the identical shared segment to its own address space.
  - Data transfer occurs at normal **memory read/write speed** without kernel intervention.
  - **Synchronization:** Programmers must explicitly handle concurrency and race conditions using **semaphores or mutexes** (e.g., Producer-Consumer Bounded Buffer problem).

![Shared Memory IPC — Process A and Process B share a common memory region above the Kernel](assets/ipc-shared-memory.png)

---

### 2.3.2 Message Passing System
- **Concept:** Communicating processes exchange data without sharing memory by **sending and receiving explicit messages** routed through the operating system kernel.
- **Working:**
  - Provides two fundamental primitives: **`send(message)`** and **`receive(message)`**.
  - Communication link can be direct (naming specific process) or indirect (via mailboxes/ports).
  - Can be **blocking (synchronous)** or **non-blocking (asynchronous)**.
  - Ideal for **distributed network systems** where processes run on physically separate computers.

![Message Passing IPC — Process A and Process B communicate via message mailboxes through the Kernel](assets/ipc-message-passing.png)

---

### 2.3.3 Shared Memory vs Message Passing IPC Comparison Table (MSBTE 4-Mark Question)

| Shared Memory System | Message Passing System |
| :--- | :--- |
| 1. Processes establish and access a **common shared region in physical RAM**. | 1. Processes exchange information by **sending and receiving messages** via kernel. |
| 2. **Very fast communication** because data transfers at memory bus speed. | 2. **Comparatively slower** because every message requires a kernel software trap. |
| 3. Kernel intervention required **only once** during initial shared segment setup. | 3. Kernel intervention required for **every single message transmitted**. |
| 4. Ideal for exchanging **large volumes of data** on single or multiprocessor PCs. | 4. Ideal for exchanging **smaller amounts of data** and works across distributed networks. |
| 5. Programmers must **explicitly manage synchronization** using semaphores/mutexes. | 5. Synchronization is **handled automatically by the OS kernel** primitives. |
| 6. **Example:** POSIX Shared Memory (`shmget`, `shmat`), Windows Shared Memory. | 6. **Example:** Unix Pipes, Named Pipes (FIFOs), Message Queues, Network Sockets. |

---

## 2.4 Threads: Benefits, User and Kernel level threads, Multithreading Models: One to One, Many to One, Many to Many

> [!important] Definition: Thread (MSBTE Model Answer — 2 Marks)
> A **Thread** is a **lightweight process (LWP)** and the smallest sequence of execution within a process that can be scheduled independently by the Operating System.
> - **Private to each thread:** Program Counter (PC), Register set, and a private Stack.
> - **Shared with peer threads:** Code section, Data section (global variables), Heap, and OS resources (such as open files).
> - **Multithreading:** The capability of an operating system to execute multiple threads of a single process concurrently or in parallel.

![Single Threaded vs Multi Threaded Process](assets/single-multi-thread.png)

### 2.4.1 Benefits of Multithreading (MSBTE 4-Mark Question)
> [!important] 🎯 MSBTE PYQ Badge: Thread Benefits
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (Moderate Priority)**
> - **Examiner Angle:** Explain any four benefits of multithreading.

1. **Responsiveness:** Allows an interactive application to continue executing even if a part of it is blocked on I/O or performing a lengthy background operation (e.g., typing in a text editor while auto-save runs).
2. **Resource Sharing:** Threads share the code, memory address space, and open files of their process by default, allowing efficient data sharing without IPC overhead.
3. **Economy:** Allocating memory and resources for process creation (`fork()`) is costly. Thread creation is **much cheaper and faster**; context switching between peer threads incurs minimal overhead.
4. **Scalability (Multiprocessor Utilization):** Threads can execute in **true parallel across multiple CPU cores**, whereas a single-threaded process can only run on one CPU core regardless of how many cores exist.

---

### 2.4.2 Process vs Thread Comparison (MSBTE 4-Mark / 6-Mark Question)
> [!note] 🎯 MSBTE PYQ Badge: Process vs Thread
> - **PYQ Frequency:** **1/6 Papers — Tier 3 (Moderate Frequency)**
> - **Examiner Angle:** Compare Process and Thread across 4 to 6 distinguishing points.

| Process (Heavyweight Process) | Thread (Lightweight Process) |
| :--- | :--- |
| 1. An independent program in execution with **its own isolated virtual address space**. | 1. The smallest schedulable execution unit **running inside a parent process**. |
| 2. Has separate **Code, Data, Heap, and Stack** memory segments. | 2. Shares **Code, Data, Heap, and open files**; maintains only private Stack and Registers. |
| 3. Creation (`fork()`) is **slow and resource-heavy** due to memory duplication. | 3. Creation (`pthread_create()`) is **fast and economical** since memory is shared. |
| 4. Context switching is **slower** because page tables and TLBs must be flushed. | 4. Context switching is **very fast** because the virtual address space is unchanged. |
| 5. Inter-process communication requires **explicit IPC** (shared memory, pipes). | 5. Threads communicate **directly and effortlessly** via shared variables. |
| 6. Failure isolated: one crashed process **does not crash other processes**. | 6. Failure shared: an unhandled crash in one thread **terminates the entire process**. |

---

### 2.4.3 User-Level Threads (ULT) vs Kernel-Level Threads (KLT)
> [!important] 🎯 MSBTE VVI REPEATED BOARD EXAM QUESTION (W-23, S-24, W-24 | 4M)
> - **Board Exam Citation:** **Repeated 3 Times: Winter 2023, Summer 2024, Winter 2024** (4 Marks)
> - **Question Bank Q8 & Q22:** *"Differentiate user-level threads and kernel-level threads using at least four points, including management and blocking behaviour. State advantages of each."* [Repeated PYQ Theme]
> - **Must-Know Scoring Items:** Management layer, kernel awareness, context-switch speed, blocking call behavior, multicore parallelism, advantages of ULT and KLT.

![ULT vs KLT — User-level threads share a single CPU, kernel-level threads map to individual CPU cores](assets/ult-vs-klt.png)

| Comparison Parameter | User-Level Thread (ULT) | Kernel-Level Thread (KLT) |
| :--- | :--- | :--- |
| **1. Management & Creation** | Created and managed entirely by a **user-space thread library** without kernel intervention. | Created, scheduled, and managed **directly by the operating system kernel**. |
| **2. Kernel Awareness** | The OS kernel is **completely unaware** of ULTs and schedules the parent process as single-threaded. | The OS kernel is **fully aware** and maintains a **Thread Control Block (TCB)** for each thread. |
| **3. Context Switch Overhead** | **Extremely fast and lightweight**; requires no CPU mode switch to Kernel Mode. | **Slower overhead**; switching threads requires a mode transition into Kernel Mode. |
| **4. Blocking System Call Behavior** | If **one ULT executes a blocking system call (I/O)**, the **entire process and all peer threads block**. | If **one KLT blocks on I/O**, the kernel can schedule another ready thread of the same process. |
| **5. Multiprocessor Exploitation** | **Cannot utilize multiple CPU cores** in parallel; entire process executes on a single core. | Threads can be scheduled in **true parallel across multiple CPU cores**. |
| **6. Implementation Cost** | Can be implemented on any OS, even one that does not natively support threads. | OS-specific; requires kernel system calls (`clone()`, `CreateThread()`) to create. |
| **7. Real-World Examples** | Java Green Threads, POSIX `pthreads` (user mode), GNU Portable Threads. | Linux NPTL (`pthreads` kernel mode), Windows Threads, macOS Threads. |

#### Advantages of ULT and KLT (Explicit MSBTE Sub-question Requirement):
- **Advantages of User-Level Threads (ULT):**
  1. *Speed:* Thread creation, synchronization, and context switching are extremely fast because no trap to kernel mode is required.
  2. *Portability:* Thread library runs on any OS without kernel-level code modifications.
  3. *Custom Scheduling:* Each application can implement its own custom scheduling algorithm tailored to its specific workload.
- **Advantages of Kernel-Level Threads (KLT):**
  1. *Non-Blocking Concurrency:* If one thread makes a blocking system call (e.g., waiting for disk I/O), other threads in the same process continue executing smoothly.
  2. *True Multiprocessor Parallelism:* The kernel can schedule different threads of the same process onto multiple physical CPU cores simultaneously.
  3. *Kernel Routine Multithreading:* Kernel procedures and drivers themselves can be multithreaded for higher responsiveness.

---

### 2.4.4 Multithreading Models
> [!important] 🎯 S26 RECENT PAPER PRIORITY TOPIC: MULTITHREADING MODELS
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (S26 Priority!)**
> - **Recent Paper Question (S26):** Explain the **Many-to-One Multithreading Model** with a diagram.
> - **Untapped Blindspot:** **Many-to-Many Model** (High Risk).
> - *Audit Note:* Comparing advantages of One-to-One over Many-to-One appeared in older papers, but models themselves are the current core syllabus requirement.

Operating systems implement relationships between user-level threads and kernel-level threads using three models:

#### 1. Many-to-One Model (S26 Recent Board Paper Question)
- **Concept:** Maps **many user-level threads to a single kernel thread**.
- **Working:** Thread management is handled by the user-space thread library, making it very efficient.
- **Critical Limitation:** If a user thread makes a **blocking system call, the entire process blocks**. Multiple threads cannot run in parallel on multiprocessor systems because only one thread can access the kernel at a time.
- **Example:** Solaris Green Threads, GNU Portable Threads.

![Many-to-One Model — Multiple user threads fan into one kernel thread](assets/threading-many-to-one.png)

#### 2. One-to-One Model
- **Concept:** Maps **each user-level thread to its own dedicated kernel thread**.
- **Advantages:** Provides **high concurrency**; if one thread performs a blocking call, another thread can continue executing. Supports **true parallel execution** across multiple CPU cores.
- **Disadvantage:** Creating a user thread requires creating the corresponding kernel thread, which adds overhead and can restrict the total number of threads.
- **Example:** Linux (NPTL), Microsoft Windows, macOS.

![One-to-One Model — U1→K1, U2→K2, U3→K3](assets/threading-one-to-one.png)

#### 3. Many-to-Many Model (Untapped High-Risk Blindspot)
- **Concept:** Multiplexes **many user-level threads to a smaller or equal number of kernel threads**.
- **Advantages:** Developers can create as many user threads as needed. If a thread blocks, the kernel can schedule another kernel thread. Provides optimal concurrency without thread bloat.
- **Example:** Older Solaris versions, Windows ThreadPool / Fibers.

![Many-to-Many Model — Multiple user threads map to multiple kernel threads in an X-pattern](assets/threading-many-to-many.png)

#### Multithreading Models Master Comparison Table (MSBTE 4-Mark / 6-Mark Question)

| Many-to-One Model (S26 Focus) | One-to-One Model | Many-to-Many Model (Blindspot) |
| :--- | :--- | :--- |
| 1. Maps **many user threads to 1 kernel thread**. | 1. Maps **each user thread to 1 kernel thread**. | 1. Multiplexes **many user threads to $\le$ kernel threads**. |
| 2. If one thread blocks, **entire process blocks**. | 2. If one thread blocks, **other threads continue**. | 2. If one thread blocks, **kernel schedules another**. |
| 3. **No true parallelism** on multi-core CPUs. | 3. Supports **full multi-core parallelism**. | 3. Supports **true multi-core parallelism**. |
| 4. Incurs **very low kernel overhead**. | 4. Incurs **high kernel thread creation overhead**. | 4. Balances **high concurrency with low overhead**. |

---

## 2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: LINUX PROCESS COMMANDS
> - **Syllabus Scope:** **2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice**
> - **Board Exam Citation:** **Repeated 3 Times: Winter 2023, Summer 2024, Winter 2024, Winter 2025** (2M / 4M / 6M)
> - **Question Bank Q13 & Q25:** *"State the purpose, syntax, and examples of Linux process commands: `ps`, `top`, `kill`, `wait`, `sleep`, `exit`, `nice`."*
> - **Examiner Angle:** Provide exact syntax, description, options, and live output example for each command.

### Master Linux Process Commands Table (MSBTE 4-Mark Question)

| Command | Syntax | Description & Primary Function | Real-World Example |
| :--- | :--- | :--- | :--- |
| **`top`** | `top` | Displays **real-time dynamic monitor** of running processes, CPU usage, RAM, and load average. | `top` |
| **`ps`** | `ps [options]` | Reports a **static snapshot** of currently running processes in the system. | `ps aux` / `ps -ef` / `ps -u student` |
| **`kill`** | `kill [-signal] <PID>` | Sends a termination signal to a process identified by its **Process ID (PID)**. | `kill -9 2048` |
| **`wait`** | `wait [PID]` | Causes shell script or parent process to **pause execution until child process completes**. | `wait 1050` |
| **`sleep`** | `sleep <N>[unit]` | Suspends script or terminal execution for a **specified duration of time (seconds/mins)**. | `sleep 5` / `sleep 2m` |
| **`exit`** | `exit [status]` | **Terminates the current shell session** or script and returns an exit code. | `exit 0` |
| **`nice`** | `nice -n <val> <cmd>` | Starts a program with a **modified scheduling priority (niceness)** (`-20` to `+19`). | `nice -n 10 ./task.sh` |

---

### 2.5.1 `ps` Command — Live Output & Column Breakdown
> [!note] 🎯 Examiner Angle: `ps` Output Fields & Identifiers
> - **PID (Process Identifier):** A unique non-negative integer assigned by the kernel to every active process upon creation. Used by system calls and commands (`kill`, `wait`) to reference the process.
> - **UID (User Identifier):** The numeric identifier of the user account owning the process (`UID 0 = root`).
> - **TTY (Teletype / Terminal):** The terminal controlling the process (`pts/0`, `tty1`, or `?` for background daemons).
> - **TIME:** Total cumulative CPU execution time consumed by the process (`HH:MM:SS`).
> - **CMD:** The exact command name and arguments that launched the process.

Common `ps` command variations:
- `ps`: Shows processes running in the current terminal session.
- `ps -e` or `ps -A`: Shows **all processes** executing across the entire operating system.
- `ps aux`: Displays complete BSD-style detailed list with CPU% and Memory% utilization.
- `ps -u <username>`: Shows processes belonging to a specific user.

---

### 2.5.2 `top` Command — Dynamic Real-Time Monitor
- **Purpose:** An interactive, real-time diagnostic monitor that refreshes every 3 seconds to show top CPU and RAM consuming processes.
- **Header Statistics:** Displays system uptime, load averages ($1, 5, 15\text{ mins}$), total tasks, CPU states (`%us` user, `%sy` system, `%id` idle), physical RAM, and swap memory usage.

---

### 2.5.3 `kill`, `wait`, `sleep`, and `nice` Commands (MSBTE 2M / 4M Focus)
1. **`kill` Command:**
   - Sends kernel signals to processes using their PID.
   - **`kill -15 <PID>` (SIGTERM):** Default signal; requests polite, graceful shutdown allowing cleanup.
   - **`kill -9 <PID>` (SIGKILL):** Forceful immediate kernel termination; cannot be caught or ignored.
2. **`wait` Command:**
   - Shell built-in command that pauses script execution until the child process with specified `$PID` exits.
   - Returns the child process exit status code (`./backup.sh & wait $!`).
3. **`sleep` Command:**
   - Introduces a calibrated time delay in execution.
   - Supports seconds (`s`), minutes (`m`), hours (`h`), days (`d`): `sleep 10s`, `sleep 5m`.
4. **`nice` Command:**
   - Adjusts the CPU scheduling priority of a process before execution.
   - Niceness scale ranges from **`-20` (Highest priority, requires `sudo`)** to **`+19` (Lowest priority / extremely nice to other processes)**. Default is `0`.
   - *Example:* `nice -n 10 ./heavy_simulation` runs the job with low CPU priority to prevent slowing down interactive tasks.

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 1 - Operating System Services and Components|Unit I: OS Services & Components]]
- ➡️ **Next Unit:** [[Unit 3 - CPU Scheduling and Deadlocks|Unit III: CPU Scheduling & Deadlocks]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula Solver]]
- 🐧 **Linux Commands & Practical Reference:** [[Linux Commands & Practical Reference]]
