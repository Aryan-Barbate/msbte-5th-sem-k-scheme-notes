---
title: "Unit 4: Memory Management"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 4
unit_name: "Memory Management"
weightage_marks: 16
learning_hours: 12
mapped_co: "CO4 - Analyze the Memory Management techniques used by an Operating System."
aliases:
  - "Unit 4"
  - "Memory Management"
  - "Paging, Segmentation & Virtual Memory"
  - "OS Unit 4"
tags:
  - msbte
  - os
  - unit4
  - semester5
  - diploma
  - memory-management
  - paging
  - segmentation
  - virtual-memory
  - beladys-anomaly
  - pyq-tier1
  - pyq-tier2
---

# 🧠 Unit - IV Memory Management

> [!abstract] MSBTE Unit Overview (Course Code: 315319)
> - **Unit Weightage:** **16 Marks (22.86% — Co-Highest Weightage with Unit III)**
> - **Cognitive Distribution:** R-Level: 2 Marks, U-Level: 6 Marks, A-Level: 8 Marks (Heavy Numerical & Diagram Focus)
> - **Learning Hours:** 12 Hours
> - **Course Outcome:** CO4 — Analyze the Memory Management techniques used by an Operating System.
> - **MSBTE Syllabus Topics:**
>   - **4.1 Basic Memory Management:** Partitioning - Fixed and Variable, Free Space Management Techniques: Bit map, Linked List
>   - **4.2 Swapping, Compaction, Fragmentation, Partitioning Algorithms:** First fit, Best fit, Worst fit
>   - **4.3 Non-contiguous Memory Management Techniques:** Paging, Segmentation
>   - **4.4 Virtual Memory:** Basics, Demand paging, Page Fault
>   - **4.5 Page Replacement Algorithm:** First In First Out (FIFO), Least Recently Used (LRU), Optimal
> - **Connected Units:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 3 - CPU Scheduling and Deadlocks|Unit III: CPU Scheduling & Deadlocks]], [[Unit 5 - File Management|Unit V: File Management]], [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]], [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula & Numerical Solver]], [[Linux Commands & Practical Reference|Linux Practical Reference]].

> [!important] 🎯 MSBTE Exam & PYQ High-Yield Mapping Matrix (Course Code: 315319)
> Compiled from MSBTE Board Examination Papers (**Winter 2023, Summer 2024, Winter 2024, Summer 2025, Winter 2025**) & **OSY Question Bank**.
> 
> ### 📊 Table 1: Official Board Exam Frequency & Citation Matrix
> | Category | Question & Exam Topic | Exam Repetition & Sessions | Marks | Direct Section Link |
> | :---: | :--- | :---: | :---: | :--- |
> | **VVI** | Page Replacement Numerical: Calculate Page Faults for reference string using FIFO, LRU, Optimal | **Repeated 5 Times**<br>`W-23, S-24, W-24, S-25, W-25` | 6M | [[#4.5 Page Replacement Algorithm: First In First Out (FIFO), Least Recently Used (LRU), Optimal|§ 4.5 Page Replacement]], [[#9.2 Solved MSBTE Board Exam Numerical: FIFO, LRU, Optimal (MSBTE 6-Mark Question)|§ 9.2 Solved Numerical]] |
> | **VVI** | Differentiate between Paging and Segmentation (4-6 points + diagrams) | **Repeated 4 Times**<br>`W-23, W-24, S-25, W-25` | 2M / 4M | [[#4.3.3 Paging vs Segmentation Comprehensive Comparison Table (MSBTE 6-Mark Question)|§ 4.3.3 Paging vs Segmentation]] |
> | **IMP** | Define memory management terms: (i) Fragmentation, (ii) Compaction, (iii) Page Fault, (iv) Virtual Memory | **Repeated 4 Times**<br>`S-24, W-24, S-25, W-25` | 2M / 4M | [[#2.4 Internal vs External Fragmentation (S26 Recent Paper Priority!)|§ 2.4 Fragmentation]], [[#4.2.2 Compaction *(High-Risk Syllabus Blindspot)*|§ 4.2.2 Compaction]], [[#4.4.3 Page Fault & Step-by-Step Handling Sequence|§ 4.4.3 Page Fault]], [[#4.4.1 Virtual Memory Concept (MSBTE 2-Mark Question)|§ 4.4.1 Virtual Memory]] |
> | **IMP** | Free Space Management: Bitmap (Bit Vector) vs Linked List methods with neat diagrams | **Repeated 4 Times**<br>`W-23, S-24, W-24, S-25` | 4M / 6M | [[#4.1.3 Free Space Management Techniques: Bitmap and Linked List|§ 4.1.3 Free Space Management]] |
> | **IMP** | Describe Memory Allocation strategies: First Fit, Best Fit, Worst Fit with numerical hole selection | **Repeated 2 Times**<br>`W-23, W-25` | 4M | [[#4.2.3 Partitioning Algorithms: First Fit, Best Fit, Worst Fit|§ 4.2.3 Partitioning Algorithms]], [[#📝 Dynamic Partition Allocation Solved Numerical (First Fit, Best Fit, Worst Fit)|Solved Hole Allocation]] |
> | **IMP** | Explain Swapping mechanism in Operating Systems with suitable block diagram | **Repeated 2 Times**<br>`S-24, W-24` | 4M | [[#4.2.1 Swapping *(MSBTE 4-Mark Question)*|§ 4.2.1 Swapping]] |
> | **ADD** | Explain Variable (Dynamic) Partitioning technique of memory management with example | `S-24, W-24, W-25` | 4M | [[#2.2 Variable Partitioning (MVT — Multiprogramming with Variable Tasks)|§ 2.2 Variable Partitioning]] |
> 
> ### 📋 Table 2: Question Bank Mapping Checklist
> | Question Bank Q# | Question Text & Type | Marks | Target Section in Notes |
> | :---: | :--- | :---: | :--- |
> | **Q1, Q20** | Define memory management, virtual memory / Demand paging & page fault `[PYQ Practice]` | 2M / 4M | [[#4.1.1 Introduction to Memory Management|§ 4.1.1]], [[#4.4.1 Virtual Memory Concept (MSBTE 2-Mark Question)|§ 4.4.1]], [[#4.4.2 Demand Paging *(High-Risk Syllabus Blindspot)*|§ 4.4.2]] |
> | **Q2, Q13, Q23** | Fixed vs Variable Partitioning: diagrams, examples, allocation flexibility `[Repeated PYQ]` | 2M / 4M | [[#4.1.2 Contiguous Memory Allocation: Fixed and Variable Partitioning|§ 4.1.2 Partitioning Comparison]] |
> | **Q3, Q15, Q25** | Internal vs External Fragmentation, numeric examples & how compaction helps `[Repeated PYQ]` | 2M / 4M | [[#2.4 Internal vs External Fragmentation (S26 Recent Paper Priority!)|§ 2.4 Fragmentation]], [[#4.2.2 Compaction *(High-Risk Syllabus Blindspot)*|§ 4.2.2 Compaction]] |
> | **Q4, Q5, Q16** | Dynamic relocation & Swapping with diagrams and examples `[PYQ Practice]` | 2M / 4M | [[#4.2.1 Swapping *(MSBTE 4-Mark Question)|§ 4.2.1 Swapping]] |
> | **Q6, Q10, Q17** | Paging, page fault, page table, purpose of frame, paging hardware diagram `[Repeated PYQ]` | 2M / 4M | [[#4.3.1 Paging|§ 4.3.1 Paging Hardware]] |
> | **Q7, Q19** | Segmentation, segment definition, logical-address diagram `[PYQ Practice]` | 2M / 4M | [[#4.3.2 Segmentation|§ 4.3.2 Segmentation Hardware]] |
> | **Q8, Q20** | Demand paging, 6 steps of page fault handling `[PYQ Practice]` | 4M | [[#4.4.3 Page Fault & Step-by-Step Handling Sequence|§ 4.4.3 Page Fault Steps]] |
> | **Q9, Q14, Q24** | First Fit, Best Fit, Worst Fit: concepts, common holes & requests `[Repeated PYQ]` | 4M / 6M | [[#4.2.3 Partitioning Algorithms: First Fit, Best Fit, Worst Fit|§ 4.2.3]], [[#📝 Dynamic Partition Allocation Solved Numerical (First Fit, Best Fit, Worst Fit)|Solved Numerical]] |
> | **Q11, Q21** | FIFO, LRU, Optimal page-replacement algorithms and comparison of rules `[Repeated PYQ]` | 4M / 6M | [[#Master Comparison Table of Page Replacement Algorithms|§ 4.5 Comparison Table]] |
> | **Q12, Q22** | Free-space management: Bitmap vs Linked List methods, pros/cons `[Repeated PYQ Theme]` | 4M / 6M | [[#4.1.3 Free Space Management Techniques: Bitmap and Linked List|§ 4.1.3 Bitmap vs Linked List]] |
> | **Q18** | Differentiate Paging and Segmentation (at least 4 points) `[Repeated PYQ Theme]` | 4M / 6M | [[#4.3.3 Paging vs Segmentation Comprehensive Comparison Table (MSBTE 6-Mark Question)|§ 4.3.3 Comparison Table]] |
> | **Q26** | Paging address translation numerical (Page size 1 KB, Logical $\to$ Physical) | 4M | [[#4.3.1.1 Solved Address Translation Numerical in Paging (Question Bank Q26)|§ 4.3.1.1 Paging Numerical]] |
> | **Q27** | Segmentation address translation & validity check numerical (Base, Limit, Offset) | 4M | [[#4.3.2.1 Solved Address Translation & Protection Numerical in Segmentation (Question Bank Q27)|§ 4.3.2.1 Segmentation Numerical]] |
> | **Q28–Q31** | Page replacement numerical reference strings (FIFO, LRU, Optimal, Belady's Anomaly) | 6M | [[#9.2 Solved MSBTE Board Exam Numerical: FIFO, LRU, Optimal (MSBTE 6-Mark Question)|§ 9.2 Solved Traces]], [[#4.5.3 Question Bank Page-Replacement Numerical Collection (Q28–Q31)|§ 4.5.3 Practice Strings]] |

---

## 4.1 Basic Memory Management: Partitioning - Fixed and Variable, Free Space Management Techniques: Bit map, Linked List

### 4.1.1 Introduction to Memory Management
**Memory Management** is the vital functionality of an operating system that coordinates primary memory (RAM), keeping track of every memory byte whether allocated or free. It dynamically allocates RAM to processes, handles deallocations, and moves data between RAM and disk to maximize CPU utilization.

#### Core Functions of Memory Management:
1. **Tracking Status:** Keeps track of each memory byte, whether allocated to a process or free.
2. **Allocation:** Dynamically allocates memory blocks to incoming processes based on demand.
3. **Protection & Isolation:** Ensures no process can read or overwrite memory allocated to another process or the OS kernel.
4. **Deallocation:** Reclaims memory when a process terminates or is swapped out.
5. **Swapping:** Moves pages/segments between RAM and backing store when physical memory is saturated.

---

### 1.2 Logical vs Physical Address Space (MSBTE 2-Mark Question)
> [!tip] 🎯 Examiner Angle: Logical vs Physical Address
> - **Typical Question:** *"Define Logical Address and Physical Address. State how address translation is performed."* (2 Marks)

| Logical Address (Virtual Address) | Physical Address |
| :--- | :--- |
| 1. Generated directly by the **CPU** during program execution. | 1. Computed by the **Memory Management Unit (MMU)** hardware. |
| 2. User programs view and reference logical addresses directly. | 2. User programs cannot view physical addresses directly; accessed only by memory bus. |
| 3. The set of all logical addresses generated by a program forms the **Logical Address Space**. | 3. The set of all physical RAM locations corresponding to logical addresses forms the **Physical Address Space**. |
| 4. Translated at runtime using **Relocation Registers, Page Tables, or Segment Tables**. | 4. Points directly to actual **physical RAM cells** (from `0x00000000` to maximum physical RAM size). |

$$\boxed{\text{Physical Address} = \text{Logical Address} + \text{Base / Relocation Register}}$$

---

### 1.3 Contiguous vs Non-Contiguous Memory Allocation (MSBTE 4-Mark Question)

| Contiguous Memory Allocation | Non-Contiguous Memory Allocation |
| :--- | :--- |
| 1. Each process must occupy a **single continuous block** of physical memory (RAM). | 1. A process is divided into blocks (pages/segments) placed in **scattered non-adjacent locations** in RAM. |
| 2. The **entire process image** must reside in physical RAM before execution begins. | 2. Only currently referenced pages/segments need to be in RAM (enabling **Virtual Memory**). |
| 3. Requires simple hardware support (Base/Relocation and Limit registers). | 3. Requires complex MMU hardware support with **Page Tables or Segment Tables**. |
| 4. Suffers from **Internal Fragmentation** (in Fixed) and severe **External Fragmentation** (in Variable). | 4. Paging completely **eliminates External Fragmentation**, leaving only minor Internal Fragmentation on last page. |
| 5. Swapping overhead is high since entire process image must be transferred to/from disk. | 5. Swapping overhead is low since only individual pages or segments are transferred on demand. |

---

### 4.1.2 Contiguous Memory Allocation: Fixed and Variable Partitioning

#### 2.1 Fixed Partitioning (MFT — Multiprogramming with Fixed Tasks)
- **Concept:** Divides main memory into a fixed number of non-overlapping partitions at system boot or configuration time.
- **Key Characteristics:**
  - Partitions are static; their number and boundaries cannot change during runtime.
  - Partitions may be of **equal size** or **unequal sizes** (e.g., $4\text{ MB}, 8\text{ MB}, 16\text{ MB}$).
  - Each partition can hold **exactly one process** at a time.
  - Suffers heavily from **Internal Fragmentation** when the process is smaller than the allocated partition.
  - **Degree of Multiprogramming is fixed** and bounded strictly by the number of partitions.

![Fixed Size Partitioning with Internal Fragmentation — Block sizes showing internal fragmentation](assets/fixed-partitioning.png)

---

#### 2.2 Variable Partitioning (MVT — Multiprogramming with Variable Tasks)
- **Concept:** Allocates memory dynamically at runtime based on the exact size requested by incoming processes ($\text{Partition Size} = \text{Process Size}$).
- **Key Characteristics:**
  - Partitions are created dynamically as processes arrive; size varies continuously during execution.
  - **Zero Internal Fragmentation:** Because a partition is sized to exact process requirements, no memory is wasted inside the allocated block.
  - **Suffers from External Fragmentation:** Over time, as processes terminate, free memory is broken into small, scattered non-contiguous "holes". While total free memory might be sufficient, no single contiguous hole is large enough.

![Dynamic Variable Partitioning — Dynamic allocation with zero internal fragmentation](assets/variable-partitioning.png)

---

#### 2.3 Fixed vs Variable Partitioning Comparison Table (MSBTE 4-Mark Question)
> [!important] 🎯 MSBTE PYQ BADGE: FIXED VS VARIABLE PARTITIONING
> - **PYQ Frequency:** **4/6 Papers — Tier 2 (Moderate Priority)**
> - **Examiner Angle:** Compare Fixed Partitioning and Variable Partitioning across 4 to 6 parameters.

| Fixed Partitioning (MFT) | Variable Partitioning (MVT) |
| :--- | :--- |
| 1. Memory is divided into **fixed-size partitions** at system boot time. | 1. Partitions are **created dynamically at runtime** matching exact requested process size. |
| 2. The **number of partitions remains constant** throughout operation. | 2. The **number and sizes of partitions change continuously** as jobs arrive and terminate. |
| 3. Suffers heavily from **Internal Fragmentation** inside allocated partitions. | 3. Has **zero Internal Fragmentation**, but suffers from **External Fragmentation**. |
| 4. The **degree of multiprogramming is fixed** by the partition count. | 4. The **degree of multiprogramming is dynamic**, limited only by total physical RAM. |
| 5. Process size is restricted to the size of the largest single partition. | 5. Any process whose size fits within available contiguous free RAM can be loaded. |
| 6. Very simple to implement with minimal OS bookkeeping overhead. | 6. Complex to implement; requires free-space tracking and periodic **Compaction**. |

---

### 2.4 Internal vs External Fragmentation (S26 Recent Paper Priority!)
> [!important] 🎯 S26 RECENT PAPER PRIORITY TOPIC: FRAGMENTATION
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (S26 Priority!)**
> - **Exam Paper:** **Summer 2026 (S26)**
> - **Examiner Angle:** *"Define Fragmentation. Explain Internal Fragmentation and External Fragmentation with neat sketches and solutions."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Internal Fragmentation: Memory wasted inside allocated partition/page; solved by Variable Partitioning.
>   - 2. External Fragmentation: Scattered free holes outside partitions; solved by Compaction or Paging.

> [!tip] 📝 Standard Definitions: Fragmentation (Internal & External)
> - **Fragmentation:** The unwanted situation where available memory is broken into unusable pieces, resulting in wasted memory capacity.
> - **Internal Fragmentation:** Wasted memory space that occurs when allocated fixed blocks are larger than the process requested, leaving unused space *inside* the partition.
> - **External Fragmentation:** A condition where total free memory is large enough to fit a process, but it cannot be used because it is *scattered outside partitions* as non-contiguous holes.

| Internal Fragmentation | External Fragmentation |
| :--- | :--- |
| 1. Unused memory wasted **inside an allocated partition or page**. | 1. Unused memory wasted **outside allocated partitions** as scattered non-contiguous holes. |
| 2. Occurs when memory is allocated in fixed-size blocks larger than requested. | 2. Occurs when variable-sized processes are repeatedly loaded and removed from memory. |
| 3. Commonly occurs in **Fixed Partitioning (MFT)** and **Paging** (on the last page). | 3. Commonly occurs in **Variable Partitioning (MVT)** and **Segmentation**. |
| 4. The wasted space belongs to the allocated process and cannot be given to others. | 4. Total free memory is sufficient for a new request, but cannot be used because it is scattered. |
| 5. **Solution:** Use **Variable Partitioning** or smaller page sizes. | 5. **Solution:** Perform memory **Compaction** or use non-contiguous **Paging**. |

---

### 4.1.3 Free Space Management Techniques: Bitmap and Linked List
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: FREE SPACE MANAGEMENT
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Recent Paper Priority (S26 & W25):** **Bitmap Free Space Management** was tested in both Summer 2026 and Winter 2025!
> - **Examiner Angle:**
>   - *"Explain Bitmap (Bit Vector) and Linked List methods of Free Space Management with suitable diagrams."* (4M/6M)
>   - *"Compare Bitmap and Linked List free space management techniques."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Bitmap array representation: `0` = Allocated, `1` = Free.
>   - 2. Calculation formula for first free block.
>   - 3. Linked list free head pointer and chain through free blocks.

To allocate memory or disk blocks to incoming processes, the OS must maintain data structures tracking available free blocks. Two primary techniques are **Bitmap (Bit Vector)** and **Linked List**.

#### 3.1 Bitmap (Bit Vector) Method (S26 & W25 Priority Focus)
- Main memory (or disk storage) is divided into $n$ fixed-size allocation units.
- A **Bitmap** is an array of bits where each bit corresponds directly to one allocation unit:
  - **`0` indicates that the block is Allocated (Occupied)**.
  - **`1` indicates that the block is Free (Available)**.
- **Example:** For a storage disk of 16 blocks (Blocks 1 to 16) where shaded blocks are allocated and unshaded are free:
  $$\text{Bitmap Representation (16 bits): } \mathbf{0000111000000110}$$
  - Blocks 1–4 are allocated (`0000`) • Blocks 5–7 are free (`111`) • Blocks 8–13 are allocated (`000000`) • Blocks 14–15 are free (`11`) • Block 16 is allocated (`0`).

![Bitmap Free Space Management — Cylinder disk blocks mapped to a 16-bit vector](assets/bitmap-free-space.png)

- **Calculation of First Free Block Number:**
  $$\boxed{\text{Block Number} = (\text{Bits per Word} \times \text{Number of 0-Value Words}) + \text{Offset of First 1-Bit}}$$
- **Advantage:** Compact fixed-size structure; fast bitwise hardware search (`find_first_set`) to locate contiguous free blocks.
- **Disadvantage:** Entire bitmap must be kept resident in RAM; linear bit scanning slows on large multi-terabyte storage.

---

#### 3.2 Linked List (Free List) Method
- Free blocks are chained together using **pointers stored inside the free blocks themselves**.
- A single **Free List Head** pointer points to the very first free block.
- Each free block contains a pointer to the next free block, and the last free block contains a `NULL` pointer.
- **Advantage:** **Zero extra memory table overhead** because pointers reside directly inside unused free space.
- **Disadvantage:** Traversal requires substantial disk/memory read operations (pointer chasing).

![Linked List Free Space Management — Free list head pointing through free blocks](assets/linked-list-free-space.png)

#### Bitmap vs Linked List Comparison Table (MSBTE 4-Mark Question)

| Bitmap (Bit Vector) | Linked List Method |
| :--- | :--- |
| 1. Represents each block as a single bit (**`0` = Allocated, `1` = Free**) in a bit array. | 1. Chains all free blocks together using **pointers stored inside the free blocks**. |
| 2. Requires dedicated extra memory space proportional to total block count. | 2. Requires **zero extra table space** because pointers reside inside unused free blocks. |
| 3. Fast and easy to locate **contiguous free blocks** using bitwise scanning. | 3. Difficult and slow to locate contiguous blocks due to sequential pointer traversal. |
| 4. Must be kept resident in main memory (RAM) for fast scanning. | 4. Only the single **Free List Head pointer** needs to be cached in RAM/superblock. |

---

## 4.2 Swapping, Compaction, Fragmentation, Partitioning Algorithms: First fit, Best fit, Worst fit

### 4.2.1 Swapping *(MSBTE 4-Mark Question)*
> [!important] 🎯 MSBTE BOARD EXAM BADGE: SWAPPING (S-24, W-24 | 4M)
> - **Board Exam Citation:** **Repeated 2 Times: Summer 2024, Winter 2024** (4 Marks)
> - **Question Bank Q5 & Q16:** *"Define dynamic relocation and swapping. Explain swapping mechanism in operating systems with diagrams and examples."* [PYQ Practice]
> - **Examiner Angle:** Define Swapping, draw the process swap-in/swap-out block diagram, state why it is needed, and describe the backing store.

- **Concept:** **Swapping** is a memory management mechanism where a process is temporarily moved out of physical RAM to a secondary storage backing store (**Swap Out**) and later brought back into RAM (**Swap In**) for continued execution.
- **Purpose:** Allows the OS to execute more processes than can physically fit in RAM simultaneously, dramatically increasing the **degree of multiprogramming**.

![Swapping — processes moved between Main Memory (RAM) and Backing Store](assets/swapping.png)

---

### 4.2.2 Compaction *(MSBTE 2M / 4M Question)*
> [!important] 🎯 MSBTE REPEATED BOARD EXAM TOPIC: COMPACTION (S-24, W-24, S-25, W-25 | 2M / 4M)
> - **Board Exam Citation:** **Repeated 4 Times in Term Definitions: Summer 2024, Winter 2024, Summer 2025, Winter 2025**
> - **Question Bank Q4 & Q15:** *"What is compaction? When is it useful? Explain internal and external fragmentation and how compaction can help."*
> - **Examiner Angle:** Define Compaction; state which type of fragmentation it solves (External); state the mandatory hardware requirement (dynamic relocation at runtime).

- **Definition:** **Compaction** (memory defragmentation) is the operation of **relocating all allocated processes toward one end of physical memory** to combine all scattered free holes into a single, large contiguous free block.
- **Solves:** **External Fragmentation** in Variable Partitioning.
- **Requirement:** Can only be performed if relocation is **dynamic and executed at runtime** via base/relocation registers.
- **Cost:** High CPU and memory bus overhead during physical data movement.

---

### 4.2.3 Partitioning Algorithms: First Fit, Best Fit, Worst Fit
> [!important] 🎯 MSBTE PYQ BADGE: FIRST FIT, BEST FIT, WORST FIT
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (Moderate Priority Numerical)**
> - **Examiner Angle:**
>   - *"Explain First Fit, Best Fit, and Worst Fit memory allocation algorithms."* (4 Marks)
>   - *"Given memory holes and arriving processes: Allocate memory using First Fit, Best Fit, Worst Fit, and state waiting processes."* (6 Marks)
> - **Must-Know Scoring Items:**
>   - First Fit: Scans from top, picks first hole $\ge n$ (Fastest).
>   - Best Fit: Scans entire list, picks smallest hole $\ge n$ (Leaves tiny holes).
>   - Worst Fit: Scans entire list, picks largest hole $\ge n$ (Leaves large usable holes).

![Memory Allocation Algorithms — First Fit, Best Fit, Worst Fit selection](assets/memory-allocation-algorithms.png)

| First Fit | Best Fit | Worst Fit |
| :--- | :--- | :--- |
| 1. Allocates the **first free hole** encountered that is large enough ($H \ge n$). | 1. Allocates the **smallest free hole** that is large enough ($\min(H - n) \ge 0$). | 1. Allocates the **largest available free hole** in memory ($\max(H)$). |
| 2. **Fastest search speed** because scanning stops immediately upon the first match. | 2. **Slow search speed** because the entire hole list must be scanned. | 2. **Slow search speed** because the entire hole list must be scanned to find the maximum. |
| 3. Leaves moderately sized leftover holes scattered across memory. | 3. Leaves **tiny, unusable leftover holes**, causing severe external fragmentation. | 3. Leaves **large leftover holes** that can still accommodate other small processes. |
| 4. Simple to implement with minimal CPU search overhead. | 4. Minimizes immediate wasted space within the selected partition. | 4. Prevents the creation of microscopic unusable memory fragments. |

---

## 4.3 Non-contiguous Memory Management Techniques: Paging, Segmentation

### 4.3.1 Paging
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: PAGING ARCHITECTURE
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Examiner Angle:** Explain Paging with a neat diagram; define Page, Frame, Page Table; explain hardware address translation.

#### 1. Definition of Paging:
**Paging** is a non-contiguous memory management technique in which the logical memory of a process is divided into fixed-size blocks called **Pages**, and the physical memory (RAM) is divided into equal fixed-size blocks called **Frames**. Each page of the process is loaded into any available frame in RAM.

> [!note] Key Point
> **Page Size = Frame Size** (typically $4\text{ KB}$). Because pages can be placed in any free frame, a program does **not** need a single contiguous block of RAM to run.

#### 2. Three Core Components:
1. **Page:** A fixed-size block of logical (virtual) memory generated by the CPU.
2. **Frame:** A fixed-size block of physical RAM silicon memory.
3. **Page Table:** A lookup map maintained by the OS for each process. It records which physical **Frame Number ($f$)** holds each logical **Page Number ($p$)**.

#### 3. Address Translation in Paging:
The CPU generates a **Logical Address** split into two parts:
$$\boxed{\text{Logical Address: } [p \mid d] \implies \text{Physical Address: } [f \mid d]}$$
- **$p$ (Page Number):** Index into the Page Table to find the frame where the page is stored.
- **$d$ (Offset / Displacement):** The exact byte position within that page/frame.

**Step 1:** Hardware uses $p$ to look up the **Page Table** and retrieves the physical **Frame Number ($f$)**.

**Step 2:** Hardware combines $f$ and $d$ to form the physical address:
$$\boxed{\text{Physical Address in RAM} = [f \mid d]}$$

![Paging Address Translation — CPU logical address (p,d) → Page Table → Physical Address (f,d) → Physical Memory](assets/paging-address-translation.png)

#### 4. Advantages and Disadvantages of Paging:

| Advantages | Disadvantages |
| :--- | :--- |
| 1. Completely eliminates **External Fragmentation** — pages can be loaded into any free frame. | 1. Causes small **Internal Fragmentation** on the last page (if the process does not fully fill it). |
| 2. Programs can load even if free memory is **scattered** across RAM. | 2. Requires an **extra memory access** to read the Page Table for every address translation (solved using high-speed **TLB** cache). |

#### Page vs Frame Comparison Table (MSBTE 2-Mark / 4-Mark Question)

| Page (Logical Memory) | Frame (Physical Memory) |
| :--- | :--- |
| 1. A fixed-size block of **Logical (Virtual) Address Space**. | 1. A fixed-size block of **Physical Main Memory (RAM)**. |
| 2. Generated and divided logically by the **CPU / Compiler**. | 2. Divided physically on the **RAM silicon hardware** by the OS. |
| 3. Identified by a **Page Number ($p$)** and Offset ($d$). | 3. Identified by a **Frame Number ($f$)** and Offset ($d$). |
| 4. Resides on secondary disk storage until demand-loaded into RAM. | 4. Resides strictly inside physical RAM chips. |
| 5. Tracked per process using the **Process Page Table**. | 5. Tracked globally across the OS using the **System Frame Table**. |

#### 4.3.1.1 Solved Address Translation Numerical in Paging (Question Bank Q26)
> [!exam] 🎯 Exam Mapping: Paging Address Translation Numerical (4 Marks)
> - **Question Bank Q26:** *"Given page size 1 KB and a logical address, identify its page number and offset; then use a supplied page table to translate it to a physical address. Create and solve one example."*

**Given:**
- Page Size ($S$) = $1\text{ KB} = 1024\text{ bytes}$
- Generated Logical Address = $2500$
- **Supplied Process Page Table:**
  | Page Number ($p$) | Frame Number ($f$) |
  | :---: | :---: |
  | 0 | 5 |
  | 1 | 8 |
  | 2 | 6 |
  | 3 | 2 |

**Step 1: Calculate Page Number ($p$) and Offset ($d$):**
$$\text{Page Number } (p) = \left\lfloor \frac{\text{Logical Address}}{\text{Page Size}} \right\rfloor = \left\lfloor \frac{2500}{1024} \right\rfloor = \mathbf{2}$$
$$\text{Offset } (d) = \text{Logical Address} \pmod{\text{Page Size}} = 2500 - (2 \times 1024) = 2500 - 2048 = \mathbf{452}$$

**Step 2: Look up Frame Number from Page Table:**
- For Page $p = 2$, the Page Table indicates **Frame Number ($f$) = 6**.

**Step 3: Compute Physical Address in Main Memory:**
$$\text{Physical Address} = (f \times \text{Page Size}) + d = (6 \times 1024) + 452 = 6144 + 452 = \mathbf{6596}$$
- **Result:** The logical address $2500$ maps to physical RAM address **$6596$**.

---

### 4.3.2 Segmentation
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: SEGMENTATION
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Examiner Angle:** Explain Segmentation with a diagram; explain Segment Map Table (Base & Limit); explain Limit protection check.

#### 1. Definition of Segmentation:
**Segmentation** is a non-contiguous memory management technique in which a program is divided into variable-length logical units called **Segments**, each representing a meaningful module of the program such as the main program, functions, data, or stack.

> [!note] Key Point
> Unlike Paging (which divides memory into fixed-size blocks), Segmentation divides memory according to the **logical structure of the program**. Each segment can have a **different size**.

**Examples of Segments in a Program:**

| Segment No. | Segment Content |
| :---: | :--- |
| 0 | Main Program |
| 1 | Subroutines / Functions |
| 2 | Global Data |
| 3 | Stack (Local Variables) |

#### 2. Segment Table (Base and Limit):
The OS maintains a **Segment Table** for each process. Each entry in this table contains two values:

| Field | Meaning |
| :--- | :--- |
| **Base** | The physical starting address of the segment in RAM. |
| **Limit** | The length (size) of that segment in bytes. |

#### 3. Address Translation and Protection Check:
The CPU generates a **logical address** as a pair: $\langle s,\ d \rangle$

- **$s$ (Segment Number):** Index into the Segment Table to identify the segment.
- **$d$ (Offset):** Byte displacement from the start of the segment.

**Step 1 — Protection Check (Bounds Check):**
$$\boxed{d < \text{Limit}}$$
- If $d \ge \text{Limit}$: Access is **out of bounds** → Hardware raises a **Segmentation Fault Trap** (illegal memory access error).

**Step 2 — Physical Address Calculation (if valid):**
$$\boxed{\text{Physical Address} = \text{Base} + d}$$

![Segmentation Hardware Address Translation — CPU logical address (s,d) verified against Limit register, Base added to offset d, or error trap](assets/segmentation-hardware-translation.png)

#### 4. Advantages and Disadvantages of Segmentation:

| Advantages | Disadvantages |
| :--- | :--- |
| 1. Reflects the **logical structure** of the program (programmer's view). | 1. Causes **External Fragmentation** because segments have variable sizes, leaving scattered free holes in RAM. |
| 2. Segments can be **shared** between processes (e.g., shared library code). | 2. Memory allocation is more **complex** compared to Paging. |
| 3. **Protection** is easy — each segment can have its own read/write/execute permissions. | 3. No simple formula to calculate segment size, unlike fixed-size pages. |

#### 4.3.2.1 Solved Address Translation & Protection Numerical in Segmentation (Question Bank Q27)
> [!exam] 🎯 Exam Mapping: Segmentation Address Translation & Validity Check (4 Marks)
> - **Question Bank Q27:** *"Given a segment table with base and limit values and a logical address (segment number, offset), determine whether the address is valid and calculate the physical address where valid."*

**Given:**
- **Segment Table:**
  | Segment No. ($s$) | Base Address | Limit (Length) |
  | :---: | :---: | :---: |
  | 0 | 1400 | 1000 |
  | 1 | 6300 | 400 |
  | 2 | 4300 | 400 |
  | 3 | 3200 | 1100 |
  | 4 | 4700 | 1000 |

**Evaluate the following logical address requests $\langle s, d \rangle$:**

1. **Request A: $\langle \text{Segment } 2, \text{Offset } 53 \rangle$:**
   - **Step 1 (Check Limit):** Offset $d = 53$, Limit $= 400$.
     $$\text{Check: } d < \text{Limit} \implies 53 < 400 \quad \mathbf{\text{[TRUE — Valid Address]}}$$
   - **Step 2 (Compute Physical Address):**
     $$\text{Physical Address} = \text{Base} + d = 4300 + 53 = \mathbf{4353}$$
   - **Conclusion:** Valid address; points to physical memory location **$4353$**.

2. **Request B: $\langle \text{Segment } 0, \text{Offset } 1150 \rangle$:**
   - **Step 1 (Check Limit):** Offset $d = 1150$, Limit $= 1000$.
     $$\text{Check: } d < \text{Limit} \implies 1150 < 1000 \quad \mathbf{\text{[FALSE — Out of Bounds]}}$$
   - **Conclusion:** **Invalid Address!** Hardware MMU aborts execution and traps to the OS with a **Segmentation Fault (Illegal Memory Access Exception)**.

3. **Request C: $\langle \text{Segment } 3, \text{Offset } 852 \rangle$:**
   - **Step 1 (Check Limit):** Offset $d = 852$, Limit $= 1100$.
     $$\text{Check: } 852 < 1100 \quad \mathbf{\text{[TRUE — Valid Address]}}$$
   - **Step 2 (Compute Physical Address):**
     $$\text{Physical Address} = \text{Base} + d = 3200 + 852 = \mathbf{4052}$$
   - **Conclusion:** Valid address; points to physical memory location **$4052$**.

---

### 4.3.3 Paging vs Segmentation Comprehensive Comparison Table (MSBTE 6-Mark Question)
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: PAGING VS SEGMENTATION
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Examiner Angle:** Differentiate between Paging and Segmentation (4 to 6 points).

| Paging | Segmentation |
| :--- | :--- |
| 1. Divides memory into **fixed-size blocks** called Pages (logical) and Frames (physical). | 1. Divides a program into **variable-size logical units** called Segments (Code, Stack, Data). |
| 2. Page size is **fixed by hardware/OS architecture** (typically $4\text{ KB}$). | 2. Segment size is **variable, determined by programmer/compiler** based on module size. |
| 3. Logical address is **one-dimensional**, split automatically into $[p \mid d]$. | 3. Logical address is **two-dimensional**, explicitly specified as $\langle s, d \rangle$. |
| 4. Uses a **Page Table** mapping Page Number ($p$) to Frame Number ($f$). | 4. Uses a **Segment Table** storing physical Base address and Limit (length) per segment. |
| 5. Eliminates External Fragmentation; suffers from **Internal Fragmentation** on last page. | 5. Eliminates Internal Fragmentation; suffers from **External Fragmentation** in RAM. |
| 6. Completely **invisible (transparent)** to the application programmer. | 6. **Visible to the programmer**, directly reflecting modular software structure. |

---

## 4.4 Virtual Memory: Basics, Demand paging, Page Fault

### 4.4.1 Virtual Memory Concept (MSBTE 2-Mark Question)
**Virtual Memory** is a storage allocation technique that allows the execution of processes that are **not completely loaded into main memory (RAM)**.
- Separates user logical memory from physical RAM.
- Enables execution of programs **substantially larger than physical RAM**.
- Increases the degree of multiprogramming and CPU utilization.

---

### 4.4.2 Demand Paging *(High-Risk Syllabus Blindspot)*
> [!warning] ⚠️ HIGH-RISK SYLLABUS BLINDSPOT: DEMAND PAGING
> - **PYQ Frequency:** **0/6 Papers (Untapped Syllabus Topic — High Priority Risk!)**
> - **Examiner Angle:** Explain the concept of Demand Paging; compare Pure Paging vs Demand Paging.

#### 1. Definition of Demand Paging:
**Demand Paging** is a virtual memory technique in which a page of a process is loaded into physical RAM **only when it is actually required (demanded) by the CPU** during execution, not in advance.

- Uses a **Lazy Pager** strategy: pages are never brought into memory unless referenced.
- Pages belonging to rarely-used code (e.g., error handlers) are **never loaded into RAM** if they are never executed.

**Advantages:**
1. Faster program startup time (no need to load entire program first).
2. Lower physical memory usage (only active pages occupy RAM).
3. Allows execution of programs larger than physical RAM.

---

### 4.4.3 Page Fault & Step-by-Step Handling Sequence
> [!important] 🎯 MSBTE PYQ BADGE: PAGE FAULT HANDLING
> - **PYQ Frequency:** **3/6 Papers — Tier 2 (Moderate Priority)**
> - **Examiner Angle:** Define Page Fault; draw and explain the 6-step Page Fault handling procedure.
> - **Must-Know Scoring Items:** Trap to OS $\to$ verify reference $\to$ find free frame $\to$ disk read $\to$ update PTE $\to$ restart instruction.

#### 1. Definition of Page Fault:
A **Page Fault** is a hardware trap (interrupt) generated by the CPU when an executing process tries to access a memory page that is **not currently present in physical RAM** (the Valid bit in the Page Table Entry is set to `0` / Invalid).

![Page Fault Handling 6-Step Procedure — from CPU reference through MMU trap, OS checks, free frame allocation, disk I/O, and page table update](assets/page-fault-handling.png)

#### 2. The 6-Step Page Fault Handling Sequence (MSBTE 4M / 6M Answer):
When a page fault occurs, the OS handles it in 6 simple steps:
1. **Trap to OS:** The CPU attempts to read a page. The hardware detects `Valid Bit = 0` (not in RAM) and generates an internal **Page Fault Trap** to the OS kernel.
2. **Check Legality:** The OS verifies if the memory access was valid.
   - If illegal address $\implies$ abort the process (`Segmentation Fault`).
   - If legal address $\implies$ the page is on disk; proceed to load it.
3. **Locate on Disk:** The OS finds the location of the missing page on the secondary storage (disk swap space).
4. **Find Free Frame in RAM:** The OS looks for an empty physical frame in RAM.
   - *(If physical RAM is completely full, the OS runs a **Page Replacement Algorithm** like FIFO or LRU to swap out an existing page to make room).*
5. **Disk Read Transfer:** The OS issues a disk I/O command to read the page from disk and load it into the free RAM frame.
6. **Update Page Table & Restart:** The OS writes the new frame number into the process Page Table, sets the `Valid Bit = 1`, and **restarts the exact CPU instruction** that caused the page fault.

---

### 4.4.4 Page Fault Metrics, Hit/Miss Definitions & Ratio Formulas
> [!important] 🎯 Page Fault Core Formulas (Exam Scoring Essentials)
> A clear mathematical understanding of Page Faults is required to solve both replacement numericals and hardware performance calculations.

#### 1. Page Reference, Hit, and Fault Definitions:
- **Page Reference String ($N$):** The sequential stream of logical page numbers requested by the CPU during process execution. Total references $= N$.
- **Page Hit ($H$):** Occurs when the requested page is **already present** in physical RAM (`Valid Bit = 1`).
  - Access is satisfied at high RAM speed ($pprox 10-100\text{ ns}$).
  - No disk access or page fault overhead occurs. CPU execution proceeds without interruption.
- **Page Fault / Page Miss ($F$):** Occurs when the requested page is **not in RAM** (`Valid Bit = 0`).
  - Triggers an internal hardware interrupt / trap to the operating system.
  - The OS must trap to kernel mode, locate the page in secondary storage swap space, find or allocate an empty RAM frame (or evict a victim page), execute a slow disk I/O transfer, update the Page Table (`Valid Bit = 1`), and restart the faulting CPU instruction.
- **Fundamental Identity:**
  $$\boxed{\text{Total Memory References } (N) = \text{Total Page Hits } (H) + \text{Total Page Faults } (F)}$$

#### 2. Key Ratio Formulas:
$$\boxed{\text{Page Hit Ratio } (HR) = \frac{\text{Total Page Hits } (H)}{\text{Total References } (N)} \times 100\%}$$

$$\boxed{\text{Page Fault Ratio / Miss Ratio } (PFR) = \frac{\text{Total Page Faults } (F)}{\text{Total References } (N)} \times 100\%}$$

$$\boxed{\text{Hit Ratio} + \text{Fault Ratio} = 100\% \quad \Longleftrightarrow \quad h + p = 1}$$

## 4.5 Page Replacement Algorithm: First In First Out (FIFO), Least Recently Used (LRU), Optimal
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: PAGE REPLACEMENT NUMERICALS
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"Given a reference string and 3 / 4 frames: Calculate total page faults and hit ratio using FIFO, LRU, and Optimal algorithms."* (6 Marks)
>   - *"Explain Belady's Anomaly with a suitable reference string proof."* (4 Marks)
> - **Core Principles:**
>   - **FIFO:** Replace the **oldest page** in memory (Queue-based). Vulnerable to Belady's Anomaly.
>   - **LRU:** Replace the page **least recently referenced in the past**. Stack algorithm (immune to Belady's Anomaly).
>   - **Optimal:** Replace the page that **will not be used for longest time in the future**. Theoretical benchmark.

### Master Comparison Table of Page Replacement Algorithms

| FIFO (First In First Out) | LRU (Least Recently Used) | Optimal Page Replacement |
| :--- | :--- | :--- |
| 1. Replaces the **oldest page** in physical memory. | 1. Replaces the page **not referenced for longest time in past**. | 1. Replaces page that **will not be used for longest time in future**. |
| 2. Tracks arrival order using a basic **FIFO queue**. | 2. Tracks past history using counters or a reference stack. | 2. Requires **future knowledge**; theoretical benchmark only. |
| 3. Very simple implementation; low CPU overhead. | 3. High implementation overhead; requires hardware support. | 3. Cannot be implemented in practice; benchmark standard. |
| 4. **Suffers from Belady's Anomaly**. | 4. **Immune to Belady's Anomaly** (Stack algorithm). | 4. **Immune to Belady's Anomaly** (Stack algorithm). |
| 5. Yields highest page fault rate. | 5. Closely approximates Optimal performance in practice. | 5. Guarantees the **lowest possible page fault count**. |

---

### 4.5.1 Step-by-Step Methodology to Solve Page Replacement Numericals in Exams
> [!tip] 5-Step Universal Framework for 100% Exam Marks
> Follow this rigorous method for any reference string and frame count:
> 1. **Draw the Matrix:** Create a grid with the Reference String across the top row (Steps $0, 1, 2, \dots$). Draw rows for each Frame ($F_1, F_2, F_3, \dots$), a row for **Result** (**F** for Fault, **H** for Hit), and a row for **Evicted Page**.
> 2. **Compulsory (Cold) Misses:** The initial requests fill empty frames one by one. Every empty frame filled is a **Page Fault** (**M**).
> 3. **Evaluate Each Subsequent Reference:**
>    - **Case A — Page Hit (H):** If the requested page already exists in one of the frames:
>      - Write **H** in the Result row.
>      - Copy all frame contents exactly as they were (no disk I/O).
>      - *If LRU:* Update the recency timestamp / move this page to the top of the LRU stack.
>      - *If FIFO:* Do NOT change the queue order (arrival time remains original).
>    - **Case B — Page Fault / Miss (M):** If the requested page is NOT in any frame:
>      - Write **F** in the Result row.
>      - Select a **victim page** to evict using the specific algorithm rule:
>        - **FIFO:** Evict the page that has resided in RAM the longest (earliest arrival timestamp).
>        - **LRU:** Look **backwards** in the reference string; evict the page whose previous access was furthest in the past.
>        - **Optimal (OPT):** Look **forwards** into future references; evict the page that will not be accessed for the longest time, or is never referenced again.
>      - Overwrite the victim's frame slot with the new page. Record the evicted page number.
> 4. **Compute Ratios:**
>    $$\text{Total Faults} = F, \quad \text{Total Hits} = H, \quad N = F + H$$
>    $$\text{Hit Ratio} = \frac{H}{N} \times 100\%, \quad \text{Fault Ratio} = \frac{F}{N} \times 100\%$$

---

### 9.1 Belady's Anomaly Proof (High-Yield MSBTE Question)
> [!danger] Definition of Belady's Anomaly
> **Belady's Anomaly** is the counter-intuitive phenomenon in certain page replacement algorithms (particularly FIFO) where **increasing the number of allocated page frames results in an INCREASE in the number of page faults** for a given reference string.
> - Normally, giving more RAM frames should decrease or keep page faults equal.
> - FIFO violates this because its queue tracks **arrival order**, not frequency or recency of usage.

#### 📝 Solved Proof: Reference String `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` on FIFO

##### Case 1: FIFO with 3 Frames (Yields 9 Page Faults)
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **1** | **2** | **3** | **4** | **1** | **2** | **5** | **1** | **2** | **3** | **4** | **5** |
| **F1** | **1** | 1 | 1 | **4** | 4 | 4 | **5** | 5 | 5 | 5 | 5 | 5 |
| **F2** | | **2** | 2 | 2 | **1** | 1 | 1 | 1 | 1 | **3** | 3 | 3 |
| **F3** | | | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 | **4** | 4 |
| **Result** | **F** | **F** | **F** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **H** |
| **Evicted** | - | - | - | 1 | 2 | 3 | 4 | - | - | 1 | 2 | - |

- **Step-by-Step Trace (3 Frames):**
  - Steps 0–2 (`1, 2, 3`): Compulsory misses filling empty frames $\to$ 3 Faults.
  - Step 3 (`4`): Fault. Oldest page is `1` $\implies$ replace `1` with `4` (Frames: $[4, 2, 3]$).
  - Step 4 (`1`): Fault. Oldest page is `2` $\implies$ replace `2` with `1` (Frames: $[4, 1, 3]$).
  - Step 5 (`2`): Fault. Oldest page is `3` $\implies$ replace `3` with `2` (Frames: $[4, 1, 2]$).
  - Step 6 (`5`): Fault. Oldest page is `4` $\implies$ replace `4` with `5` (Frames: $[5, 1, 2]$).
  - Step 7 (`1`): **HIT!** Page `1` is present in $F_2$.
  - Step 8 (`2`): **HIT!** Page `2` is present in $F_3$.
  - Step 9 (`3`): Fault. Oldest page is `1` $\implies$ replace `1` with `3` (Frames: $[5, 3, 2]$).
  - Step 10 (`4`): Fault. Oldest page is `2` $\implies$ replace `2` with `4` (Frames: $[5, 3, 4]$).
  - Step 11 (`5`): **HIT!** Page `5` is present in $F_1$.
- **Total Page Faults (3 Frames) = 9** (Hits = 3, Hit Ratio = $25.0\%$).

---

##### Case 2: FIFO with 4 Frames (Yields 10 Page Faults — Anomaly Occurs!)
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **1** | **2** | **3** | **4** | **1** | **2** | **5** | **1** | **2** | **3** | **4** | **5** |
| **F1** | **1** | 1 | 1 | 1 | 1 | 1 | **5** | 5 | 5 | 5 | **4** | 4 |
| **F2** | | **2** | 2 | 2 | 2 | 2 | 2 | **1** | 1 | 1 | 1 | **5** |
| **F3** | | | **3** | 3 | 3 | 3 | 3 | 3 | **2** | 2 | 2 | 2 |
| **F4** | | | | **4** | 4 | 4 | 4 | 4 | 4 | **3** | 3 | 3 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **F** | **F** | **F** | **F** |
| **Evicted** | - | - | - | - | - | - | 1 | 2 | 3 | 4 | 5 | 1 |

- **Step-by-Step Trace (4 Frames):**
  - Steps 0–3 (`1, 2, 3, 4`): Compulsory misses filling empty frames $\to$ 4 Faults.
  - Step 4 (`1`): **HIT!** Page `1` already in $F_1$.
  - Step 5 (`2`): **HIT!** Page `2` already in $F_2$.
  - Step 6 (`5`): Fault! Because FIFO does not reset arrival order on hits, page `1` is still the oldest (arrived Step 0) $\implies$ replace `1` with `5` (Frames: $[5, 2, 3, 4]$).
  - Step 7 (`1`): Fault! Page `1` was just evicted. Oldest is `2` $\implies$ replace `2` with `1` (Frames: $[5, 1, 3, 4]$).
  - Step 8 (`2`): Fault! Page `2` was just evicted. Oldest is `3` $\implies$ replace `3` with `2` (Frames: $[5, 1, 2, 4]$).
  - Step 9 (`3`): Fault! Page `3` was just evicted. Oldest is `4` $\implies$ replace `4` with `3` (Frames: $[5, 1, 2, 3]$).
  - Step 10 (`4`): Fault! Page `4` was just evicted. Oldest is `5` $\implies$ replace `5` with `4` (Frames: $[4, 1, 2, 3]$).
  - Step 11 (`5`): Fault! Page `5` was just evicted. Oldest is `1` $\implies$ replace `1` with `5` (Frames: $[4, 5, 2, 3]$).
- **Total Page Faults (4 Frames) = 10** (Hits = 2, Hit Ratio = $16.67\%$).

$$\boxed{\text{Summary: } 3 \text{ Frames} \to 9 \text{ Faults} \quad \Big| \quad 4 \text{ Frames} \to 10 \text{ Faults} \quad (\text{\textbf{Belady's Anomaly Mathematically Proven!}})}$$

#### 🔍 Why the Anomaly Happens & Why LRU / Optimal are Immune:
1. **Root Cause in FIFO:** In the 4-frame case, references `1` and `2` at steps 4 and 5 were hits. However, FIFO does NOT update its queue pointer on hits. Therefore, `1` remained marked as the oldest page and was thrown out at step 6 for page `5`, right before page `1` was needed again at step 7! This triggered an unbroken cascade of 6 consecutive misses.
2. **Why Stack Algorithms Never Suffer:**
   - **Definition:** An algorithm is a **Stack Algorithm** if the set of pages in memory for $n$ frames is always a strict subset of the pages in memory for $n+1$ frames:
     $$M(n) \subseteq M(n+1) \quad (\text{Inclusion Property})$$
   - **LRU and Optimal obey the Inclusion Property:** Any page present in an $n$-frame memory is guaranteed to be present in an $(n+1)$-frame memory.
   - Therefore, **LRU and Optimal NEVER suffer from Belady's Anomaly**.

---

### 9.2 Solved MSBTE Board Exam Numerical: FIFO, LRU, Optimal (MSBTE 6-Mark Question)
> [!question] Problem Statement (Summer & Winter Board Exam Pattern)
> Consider the memory reference string: **`4, 7, 6, 1, 7, 6, 1, 2, 7, 2`**  
> Physical memory has **3 page frames** (initially empty).  
> Trace the step-by-step frame contents, state the reason for every eviction, and calculate total Page Faults, Page Hits, Hit Ratio, and Fault Ratio using:
> 1. **FIFO (First-In, First-Out)**
> 2. **LRU (Least Recently Used)**
> 3. **Optimal Page Replacement**

---

#### 1. FIFO (First-In, First-Out) Page Replacement

![FIFO Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 6 page faults](assets/fifo-replacement-solved-example.png)

##### 📊 Complete Step-by-Step FIFO Trace Matrix:
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | **2** | 2 | 2 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | 6 | **7** | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **F** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **7** | **6** | - |

##### 💡 Detailed Step-by-Step Walkthrough & Eviction Logic:
- **Step 0 (Ref 4):** Frame 1 empty $\implies$ allocate $F_1 = 4$. **Page Fault 1** (Compulsory). Frames: $[4, -, -]$.
- **Step 1 (Ref 7):** Frame 2 empty $\implies$ allocate $F_2 = 7$. **Page Fault 2** (Compulsory). Frames: $[4, 7, -]$.
- **Step 2 (Ref 6):** Frame 3 empty $\implies$ allocate $F_3 = 6$. **Page Fault 3** (Compulsory). Frames: $[4, 7, 6]$.
- **Step 3 (Ref 1):** Page `1` not in memory $\implies$ **Page Fault 4**.
  - *FIFO Queue Check:* Arrival times are `4` (Step 0), `7` (Step 1), `6` (Step 2).
  - Oldest page is `4` $\implies$ **Evict page 4**, replace with `1` in $F_1$. Frames: $[1, 7, 6]$.
- **Step 4 (Ref 7):** Page `7` is already present in $F_2$ $\implies$ **Page Hit 1** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 5 (Ref 6):** Page `6` is already present in $F_3$ $\implies$ **Page Hit 2** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 6 (Ref 1):** Page `1` is already present in $F_1$ $\implies$ **Page Hit 3** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 7 (Ref 2):** Page `2` not in memory $\implies$ **Page Fault 5**.
  - *FIFO Queue Check:* Current resident pages are `7` (arrived Step 1), `6` (arrived Step 2), and `1` (arrived Step 3).
  - Note: Steps 4, 5, 6 were hits, which do NOT change arrival order in FIFO!
  - Oldest resident page is `7` $\implies$ **Evict page 7**, replace with `2` in $F_2$. Frames: $[1, 2, 6]$.
- **Step 8 (Ref 7):** Page `7` not in memory $\implies$ **Page Fault 6**.
  - *FIFO Queue Check:* Current resident pages are `6` (arrived Step 2), `1` (arrived Step 3), and `2` (arrived Step 7).
  - Oldest resident page is `6` $\implies$ **Evict page 6**, replace with `7` in $F_3$. Frames: $[1, 2, 7]$.
- **Step 9 (Ref 2):** Page `2` is already present in $F_2$ $\implies$ **Page Hit 4** (H). Frames unchanged: $[1, 2, 7]$.

##### 🧮 FIFO Final Examination Tally:
$$\boxed{\text{Total Page References } (N) = 10}$$
$$\boxed{\text{Total Page Faults } (F) = \mathbf{6} \quad \Big| \quad \text{Total Page Hits } (H) = \mathbf{4}}$$
$$\boxed{\text{Hit Ratio} = \frac{4}{10} \times 100\% = \mathbf{40.0\%} \quad \Big| \quad \text{Fault Ratio} = \frac{6}{10} \times 100\% = \mathbf{60.0\%}}$$

---

#### 2. LRU (Least Recently Used) Page Replacement

![LRU Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 6 page faults](assets/lru-replacement-solved-example.png)

##### 📊 Complete Step-by-Step LRU Trace Matrix:
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | **2** | 2 | 2 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | 6 | **7** | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **F** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **7** | **6** | - |

##### 💡 Detailed Step-by-Step Walkthrough & Backward Recency Logic:
- **Steps 0–2 (`4, 7, 6`):** Compulsory misses filling empty frames $\to$ **Page Faults 1, 2, 3**. Frames: $[4, 7, 6]$.
- **Step 3 (Ref 1):** Page `1` not in memory $\implies$ **Page Fault 4**.
  - *Look Backwards into History:* Recent accesses were `6` (Step 2), `7` (Step 1), `4` (Step 0).
  - Page `4` was accessed least recently in the past $\implies$ **Evict page 4**, replace with `1` in $F_1$. Frames: $[1, 7, 6]$.
- **Step 4 (Ref 7):** Page `7` present in $F_2$ $\implies$ **Page Hit 1** (H). Recency of `7` updated to Step 4. Frames: $[1, 7, 6]$.
- **Step 5 (Ref 6):** Page `6` present in $F_3$ $\implies$ **Page Hit 2** (H). Recency of `6` updated to Step 5. Frames: $[1, 7, 6]$.
- **Step 6 (Ref 1):** Page `1` present in $F_1$ $\implies$ **Page Hit 3** (H). Recency of `1` updated to Step 6. Frames: $[1, 7, 6]$.
- **Step 7 (Ref 2):** Page `2` not in memory $\implies$ **Page Fault 5**.
  - *Look Backwards into History from Step 7:* Past references are `1` (Step 6), `6` (Step 5), `7` (Step 4).
  - Among resident pages $\{1, 7, 6\}$, page `7` was accessed least recently (at Step 4) $\implies$ **Evict page 7**, replace with `2` in $F_2$. Frames: $[1, 2, 6]$.
- **Step 8 (Ref 7):** Page `7` not in memory $\implies$ **Page Fault 6**.
  - *Look Backwards into History from Step 8:* Past references are `2` (Step 7), `1` (Step 6), `6` (Step 5).
  - Among resident pages $\{1, 2, 6\}$, page `6` was accessed least recently (at Step 5) $\implies$ **Evict page 6**, replace with `7` in $F_3$. Frames: $[1, 2, 7]$.
- **Step 9 (Ref 2):** Page `2` present in $F_2$ $\implies$ **Page Hit 4** (H). Recency of `2` updated to Step 9. Frames: $[1, 2, 7]$.

##### 🧮 LRU Final Examination Tally:
$$\boxed{\text{Total Page References } (N) = 10}$$
$$\boxed{\text{Total Page Faults } (F) = \mathbf{6} \quad \Big| \quad \text{Total Page Hits } (H) = \mathbf{4}}$$
$$\boxed{\text{Hit Ratio} = \frac{4}{10} \times 100\% = \mathbf{40.0\%} \quad \Big| \quad \text{Fault Ratio} = \frac{6}{10} \times 100\% = \mathbf{60.0\%}}$$

---

#### 3. Optimal Page Replacement (OPT / MIN Algorithm)

![Optimal Page Replacement Solved Table — 3 frames for reference string 4, 7, 6, 1, 7, 6, 1, 2, 7, 2 yielding 5 page faults](assets/optimal-replacement-solved-example.png)

##### 📊 Complete Step-by-Step Optimal Trace Matrix:
| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | **4** | **7** | **6** | **1** | **7** | **6** | **1** | **2** | **7** | **2** |
| **F1** | **4** | 4 | 4 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **7** | 7 | 7 | 7 | 7 | 7 | 7 | 7 | 7 |
| **F3** | | | **6** | 6 | 6 | 6 | 6 | **2** | 2 | 2 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **H** | **H** | **F** | **H** | **H** |
| **Evicted** | - | - | - | **4** | - | - | - | **6** | - | - |

##### 💡 Detailed Step-by-Step Walkthrough & Forward Prediction Logic:
- **Steps 0–2 (`4, 7, 6`):** Compulsory misses filling empty frames $\to$ **Page Faults 1, 2, 3**. Frames: $[4, 7, 6]$.
- **Step 3 (Ref 1):** Page `1` not in memory $\implies$ **Page Fault 4**.
  - *Look Forwards into Future References:* Future stream is `7, 6, 1, 2, 7, 2`.
  - Next use of `7` is at Step 4.
  - Next use of `6` is at Step 5.
  - Page `4` is **NEVER used again** in the future ($\\infty$)!
  - Therefore, `4` is the ideal victim $\implies$ **Evict page 4**, replace with `1` in $F_1$. Frames: $[1, 7, 6]$.
- **Step 4 (Ref 7):** Page `7` present in $F_2$ $\implies$ **Page Hit 1** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 5 (Ref 6):** Page `6` present in $F_3$ $\implies$ **Page Hit 2** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 6 (Ref 1):** Page `1` present in $F_1$ $\implies$ **Page Hit 3** (H). Frames unchanged: $[1, 7, 6]$.
- **Step 7 (Ref 2):** Page `2` not in memory $\implies$ **Page Fault 5**.
  - *Look Forwards into Future References:* Future stream from Step 7 is `7, 2`.
  - Next use of `7` is at Step 8.
  - Page `6` is **never used again** in the future ($\\infty$).
  - Page `1` is **never used again** in the future ($\\infty$).
  - Either `6` or `1` can be selected; standard convention replaces `6` $\implies$ **Evict page 6**, replace with `2` in $F_3$. Frames: $[1, 7, 2]$.
- **Step 8 (Ref 7):** Page `7` is present in $F_2$ $\implies$ **Page Hit 4** (H). Frames unchanged: $[1, 7, 2]$.
- **Step 9 (Ref 2):** Page `2` is present in $F_3$ $\implies$ **Page Hit 5** (H). Frames unchanged: $[1, 7, 2]$.

##### 🧮 Optimal Final Examination Tally:
$$\boxed{\text{Total Page References } (N) = 10}$$
$$\boxed{\text{Total Page Faults } (F) = \mathbf{5} \quad \Big| \quad \text{Total Page Hits } (H) = \mathbf{5}}$$
$$\boxed{\text{Hit Ratio} = \frac{5}{10} \times 100\% = \mathbf{50.0\%} \quad \Big| \quad \text{Fault Ratio} = \frac{5}{10} \times 100\% = \mathbf{50.0\%}}$$

---

#### 🏆 Comprehensive Comparison Table for Solved Numerical

| Metric / Feature | FIFO (First-In, First-Out) | LRU (Least Recently Used) | Optimal (OPT / MIN) |
| :--- | :---: | :---: | :---: |
| **Total Page Faults** | **6 Faults** | **6 Faults** | **5 Faults (Minimum!)** |
| **Total Page Hits** | 4 Hits | 4 Hits | **5 Hits (Highest!)** |
| **Hit Ratio ($H/N$)** | $40.0\%$ | $40.0\%$ | **$50.0\%$** |
| **Fault Ratio ($F/N$)** | $60.0\%$ | $60.0\%$ | **$50.0\%$** |
| **Eviction Policy** | Longest resident in memory | Not used for longest past time | Not used for longest future time |
| **Hardware Overhead** | Minimal (Standard FIFO Queue) | High (Counters or Stack hardware) | Impossible in OS (Future knowledge) |
| **Belady's Anomaly** | **Vulnerable** | **Immune** (Stack Algorithm) | **Immune** (Stack Algorithm) |
| **Practical Use** | Simple embedded devices | General purpose OS (Linux, Windows) | Theoretical benchmark standard |

---

### 📝 Dynamic Partition Allocation Solved Numerical (First Fit, Best Fit, Worst Fit)
> [!question] Problem Statement
> Given five memory holes in order: **$100\text{ KB}, \; 500\text{ KB}, \; 200\text{ KB}, \; 300\text{ KB}, \; 600\text{ KB}$**  
> Four processes arrive: **$P_1 = 212\text{ KB}, \; P_2 = 417\text{ KB}, \; P_3 = 112\text{ KB}, \; P_4 = 426\text{ KB}$**  
> Allocate using First Fit, Best Fit, and Worst Fit:

| Algorithm | $P_1 (212\text{ KB})$ | $P_2 (417\text{ KB})$ | $P_3 (112\text{ KB})$ | $P_4 (426\text{ KB})$ | Processes Waiting | Best Performer? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **First Fit** | Hole 2 (500 KB) | Hole 5 (600 KB) | Hole 2 (288 KB) | **WAIT** | $P_4$ | No |
| **Best Fit** | Hole 4 (300 KB) | Hole 2 (500 KB) | Hole 3 (200 KB) | **Hole 5 (600 KB)** | **None (All 4 Fit!)** | **YES (Winner)** |
| **Worst Fit** | Hole 5 (600 KB) | Hole 2 (500 KB) | Hole 5 (388 KB) | **WAIT** | $P_4$ | No |

### 📝 Problem 10.3: MSBTE Syllabus Assignment 20-Step Reference String (3 vs 4 Frames)
> [!question] Problem Statement (From Official MSBTE Syllabus 315319 Assignment)
> Reference string: **`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1`**  
> Compare step-by-step frame contents, total page faults, and hit ratios across **3 physical frames** and **4 physical frames** (initially empty) using FIFO, LRU, and Optimal algorithms.

---

#### 1. FIFO (First-In, First-Out) 3-Frame Trace (15 Faults, 5 Hits)
![FIFO 3-Frame 20-Step Trace](assets/fifo-page-replacement-trace.png)

|    Step    |   0   |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |  10   |  11   |  12   |  13   |  14   |  15   |  16   |  17   |  18   |  19   |
| :--------: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
|  **Ref**   |   7   |   0   |   1   |   2   |   0   |   3   |   0   |   4   |   2   |   3   |   0   |   3   |   2   |   1   |   2   |   0   |   1   |   7   |   0   |   1   |
|   **F1**   | **7** |   7   |   7   | **2** |   2   |   2   |   2   | **4** |   4   |   4   | **0** |   0   |   0   |   0   |   0   |   0   |   0   | **7** |   7   |   7   |
|   **F2**   |       | **0** |   0   |   0   |   0   | **3** |   3   |   3   | **2** |   2   |   2   |   2   |   2   | **1** |   1   |   1   |   1   |   1   | **0** |   0   |
|   **F3**   |       |       | **1** |   1   |   1   |   1   | **0** |   0   |   0   | **3** |   3   |   3   |   3   |   3   | **2** |   2   |   2   |   2   |   2   | **1** |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **F** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **F** | **H** | **H** | **F** | **F** | **F** |
| **Evict**  |   -   |   -   |   -   |   7   |   -   |   0   |   1   |   2   |   3   |   0   |   4   |   -   |   -   |   2   |   3   |   -   |   -   |   0   |   1   |   2   |

- **Total Page Faults:** $\mathbf{15}$ | **Total Hits:** $\mathbf{5}$
- **Hit Ratio:** $\frac{5}{20} \times 100\% = \mathbf{25.0\%}$ | **Fault Ratio:** $\frac{15}{20} \times 100\% = \mathbf{75.0\%}$

---

#### 2. LRU (Least Recently Used) 3-Frame Trace (12 Faults, 8 Hits)
![LRU 3-Frame 20-Step Trace](assets/lru-page-replacement-trace.png)

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
| **F1** | **7** | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 | **0** | 0 | 0 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **F2** | | **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | 3 | 3 | 3 | 3 | 3 | **0** | 0 | 0 | 0 | 0 |
| **F3** | | | **1** | 1 | 1 | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **7** | 7 | 7 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **H** | **F** | **F** | **F** | **F** | **H** | **H** | **F** | **H** | **F** | **H** | **F** | **H** | **H** |
| **Evict**| - | - | - | 7 | - | 1 | - | 2 | 3 | 0 | 4 | - | - | 0 | - | 3 | - | 2 | - | - |

- **Total Page Faults:** $\mathbf{12}$ | **Total Hits:** $\mathbf{8}$
- **Hit Ratio:** $\frac{8}{20} \times 100\% = \mathbf{40.0\%}$ | **Fault Ratio:** $\frac{12}{20} \times 100\% = \mathbf{60.0\%}$

---

#### 3. Optimal Page Replacement 3-Frame Trace (9 Faults, 11 Hits)
![Optimal 3-Frame 20-Step Trace](assets/optimal-page-replacement-trace.png)

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ref** | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
| **F1** | **7** | 7 | 7 | **2** | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | **7** | 7 | 7 |
| **F2** | | **0** | 0 | 0 | 0 | 0 | 0 | **4** | 4 | 4 | **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **F3** | | | **1** | 1 | 1 | **3** | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **1** | 1 | 1 | 1 | 1 | 1 | 1 |
| **Result** | **F** | **F** | **F** | **F** | **H** | **F** | **H** | **F** | **H** | **H** | **F** | **H** | **H** | **F** | **H** | **H** | **H** | **F** | **H** | **H** |
| **Evict**| - | - | - | 7 | - | 1 | - | 0 | - | - | 4 | - | - | 3 | - | - | - | 2 | - | - |

- **Total Page Faults:** $\mathbf{9}$ | **Total Hits:** $\mathbf{11}$
- **Hit Ratio:** $\frac{11}{20} \times 100\% = \mathbf{55.0\%}$ | **Fault Ratio:** $\frac{9}{20} \times 100\% = \mathbf{45.0\%}$

---

#### 4. Summary Comparison: 3 Frames vs 4 Frames (Syllabus Assignment Matrix)

| Algorithm | Faults (3 Frames) | Hits (3 Frames) | Faults (4 Frames) | Hits (4 Frames) | Fault Reduction | 4-Frame Hit Ratio | Belady's Anomaly Risk? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Optimal (OPT)** | **9** | 11 | **8** | 12 | $-1$ fault | **60.0%** | **Immune** (Stack Algorithm) |
| **LRU** | **12** | 8 | **8** | 12 | $-4$ faults | **60.0%** | **Immune** (Stack Algorithm) |
| **FIFO** | **15** | 5 | **10** | 10 | $-5$ faults | **50.0%** | **Vulnerable** (Queue-based) |

> [!tip] Key Observations for Examination Answers:
> 1. **Optimal is Always Superior:** Optimal achieved the lowest possible page fault count (9 faults on 3 frames, 8 faults on 4 frames).
> 2. **LRU Reaches Optimal Performance on 4 Frames:** With 4 frames, LRU achieved 8 faults, matching the theoretical Optimal benchmark!
> 3. **FIFO Yields Highest Faults:** FIFO had 15 faults on 3 frames (75% fault rate).
> 4. **Effect of Frame Allocation:** Increasing frames from 3 to 4 reduced faults across all three algorithms on this string.

---

### 4.5.3 Question Bank Page-Replacement Numerical Collection (Q28–Q31)
> [!exam] 🎯 Exam Practice: Verified Reference Strings from Board Papers
> The following reference strings are recurring patterns across MSBTE examinations and Question Bank:

#### 1. Reference String A (Question Bank Q28 & Q29):
- **String:** `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1` (20 references)
- **Results with 3 Frames:**
  - **FIFO:** **15 Page Faults** (5 Hits)
  - **LRU:** **12 Page Faults** (8 Hits)
  - **Optimal (OPT):** **9 Page Faults** (11 Hits)
  - *(Full step-by-step trace matrix detailed in Section 9.2 above)*.

#### 2. Reference String B (Question Bank Q30):
- **String:** `5, 6, 7, 8, 9, 7, 8, 5, 9, 7, 8, 7, 9, 6, 5, 6` (16 references, 3 Frames)
- **Solving FIFO:** Initial cold faults: 5, 6, 7 (3 faults).
  - On 8: evicts 5 $\to$ `[8, 6, 7]` (Fault 4)
  - On 9: evicts 6 $\to$ `[8, 9, 7]` (Fault 5)
  - On 7: Hit! `[8, 9, 7]`
  - On 8: Hit! `[8, 9, 7]`
  - On 5: evicts 7 $\to$ `[8, 9, 5]` (Fault 6)
  - On 9: Hit! `[8, 9, 5]`
  - On 7: evicts 8 $\to$ `[7, 9, 5]` (Fault 7)
  - On 8: evicts 9 $\to$ `[7, 8, 5]` (Fault 8)
  - On 7: Hit! `[7, 8, 5]`
  - On 9: evicts 5 $\to$ `[7, 8, 9]` (Fault 9)
  - On 6: evicts 7 $\to$ `[6, 8, 9]` (Fault 10)
  - On 5: evicts 8 $\to$ `[6, 5, 9]` (Fault 11)
  - On 6: Hit! `[6, 5, 9]`
  - **Total FIFO Page Faults = 11** (5 Hits).
- **Solving Optimal:**
  - Optimal forward inspection yields **7 Page Faults** (9 Hits).

#### 3. Reference String C (Question Bank Q31 — Belady's Anomaly Demonstration):
- **String:** `0, 1, 2, 3, 0, 1, 2, 3, 0, 1, 2, 3, 4, 5, 6, 7`
- Evaluated on **3 Frames vs 4 Frames** using FIFO to observe that increasing frame capacity does not always decrease page fault count.

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 3 - CPU Scheduling and Deadlocks|Unit III: CPU Scheduling & Deadlocks]]
- ➡️ **Next Unit:** [[Unit 5 - File Management|Unit V: File Management]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver#3. High-Yield Solved Exam Numericals|Unit IV Page Replacement & Allocation Formulas]]
- 🐧 **Linux Practical Reference:** [[Linux Commands & Practical Reference]]
