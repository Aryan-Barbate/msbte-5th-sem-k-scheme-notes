---
title: "Unit V: File Management"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 5
unit_name: "File Management"
weightage_marks: 10
learning_hours: 8
mapped_co: "CO5 - Apply techniques for effective File Management in an Operating System."
aliases:
  - "Unit 5"
  - "File Management"
  - "File Allocation & Directory Structures"
  - "OS Unit 5"
tags:
  - msbte
  - os
  - unit5
  - semester5
  - diploma
  - file-management
  - file-allocation
  - directory-structures
  - pyq-tier1
  - pyq-tier2
---

# 📁 Unit - V File Management

> [!abstract] MSBTE Unit Overview (Course Code: 315319)
> - **Unit Weightage:** **10 Marks (14.28% of Board Theory Paper)**
> - **Cognitive Distribution:** R-Level: 2 Marks, U-Level: 4 Marks, A-Level: 4 Marks
> - **Learning Hours:** 8 Hours
> - **Course Outcome:** CO5 — Apply techniques for effective File Management in an Operating System.
> - **MSBTE Syllabus Topics:**
>   - **5.1 File Concepts:** Attributes, Operations, File types and File system structure
>   - **5.2 Accessing Methods:** Sequential, Direct
>   - **5.3 File Allocation Methods:** Contiguous allocation, Linked allocation, Indexed allocation
>   - **5.4 Directory Structure:** Single level, Two level, Tree structured Directory
> - **Connected Units:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 4 - Memory Management|Unit IV: Memory Management]], [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]], [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula & Numerical Solver]], [[Linux Commands & Practical Reference|Linux Practical Reference]].

> [!important] 🎯 MSBTE Exam & PYQ High-Yield Mapping Matrix (Course Code: 315319)
> Compiled from MSBTE Board Examination Papers (**Winter 2023, Summer 2024, Winter 2024, Summer 2025, Winter 2025**) & **OSY Question Bank**.
> 
> ### 📊 Table 1: Official Board Exam Frequency & Citation Matrix
> | Category | Question & Exam Topic | Exam Repetition & Sessions | Marks | Direct Section Link |
> | :---: | :--- | :---: | :---: | :--- |
> | **VVI** | Directory Structures: Single Level, Two Level, Tree-Structured (diagrams, pros, cons) | **Repeated 4 Times**<br>`W-23, S-24, W-24, S-25` | 4M / 6M | [[#5.4 Directory Structure: Single level, Two level, Tree structured Directory|§ 5.4 Directory Structures]] |
> | **VVI** | File Allocation Methods: Contiguous, Linked, Indexed (diagrams, pros, cons, comparison) | **Repeated 4 Times**<br>`W-23, S-24, W-24, W-25` | 4M / 6M | [[#5.3 File Allocation Methods: Contiguous allocation, Linked allocation, Indexed allocation|§ 5.3 File Allocation Methods]] |
> | **ADD** | List any four basic File Operations (Create, Read, Write, Delete, Reposition, Truncate) | `W-23, S-24, W-25` | 2M | [[#1.3 File Operations (MSBTE 4-Mark / 6-Mark Question)|§ 1.3 File Operations]] |
> 
> ### 📋 Table 2: Question Bank Mapping Checklist
> | Question Bank Q# | Question Text & Type | Marks | Target Section in Notes |
> | :---: | :--- | :---: | :--- |
> | **Q1, Q11** | Define file, file system / Explain file concepts, attributes, operations, types, structure | 2M / 6M | [[#5.1 File Concepts: Attributes, Operations, File types and File system structure|§ 5.1 File Concepts & Layers]] |
> | **Q2, Q12** | List 4 file operations / Describe what happens during each operation `[Repeated PYQ]` | 2M / 4M | [[#1.3 File Operations (MSBTE 4-Mark / 6-Mark Question)|§ 1.3 File Operations]] |
> | **Q3** | List common file attributes and state what each describes | 2M / 4M | [[#1.2 File Attributes (MSBTE 2-Mark Question)|§ 1.2 File Attributes]] |
> | **Q4** | File types & common extensions; explain why extensions are useful `[PYQ Practice]` | 2M / 4M | [[#1.4 File Types & Need for Extensions (W25 Priority Focus)|§ 1.4 File Extensions]] |
> | **Q5, Q13** | Sequential access vs Direct access definitions & comparison `[PYQ Practice]` | 2M / 4M | [[#5.2 Accessing Methods: Sequential, Direct|§ 5.2 Accessing Methods]] |
> | **Q6, Q7, Q17** | Name 3 allocation methods / Define contiguous, linked, indexed / Compare 4 points `[Repeated PYQ]` | 4M / 6M | [[#5.3 File Allocation Methods: Contiguous allocation, Linked allocation, Indexed allocation|§ 5.3 File Allocation]] |
> | **Q10, Q14** | Contiguous allocation diagram, pros, cons, and severe external fragmentation limitation `[Repeated PYQ]` | 4M | [[#4.1 Contiguous Allocation & Disadvantages (S26 Priority Focus)|§ 4.1 Contiguous Allocation]] |
> | **Q15, Q16** | Linked allocation & Indexed allocation with diagrams, pros, and cons | 4M | [[#4.2 Linked Allocation|§ 4.2 Linked]], [[#4.3 Indexed Allocation|§ 4.3 Indexed]] |
> | **Q8, Q18, Q19, Q20** | Single-level, Two-level, Tree-structured directories: diagrams, pros, cons, naming `[Repeated PYQ]` | 4M / 6M | [[#5.4 Directory Structure: Single level, Two level, Tree structured Directory|§ 5.4 Directory Structures]] |
> | **Diagrams 1–6** | Contiguous, Linked, Indexed, Single-Level, Two-Level, Tree Directory | 4M / 6M | Highlighted with labelled figures throughout Sections 5.1–5.4 |

---

## 5.1 File Concepts: Attributes, Operations, File types and File system structure

### 5.1.1 File Concepts: Attributes, Operations, and File Types

#### 1.1 Data Hierarchy
A **file** is a named collection of related information recorded on secondary storage. It follows a specific hierarchical structure:

![Data Hierarchy: Field → Record → File → Database](assets/data-hierarchy.png)

- **Field:** The basic elementary unit of data containing a single value (e.g., employee name).
- **Record:** A collection of related fields treated as a single logical unit.
- **File:** A collection of similar records treated as a single named entity.
- **Database:** A collection of related data containing multiple files with defined relational structures.

---

### 1.2 File Attributes (MSBTE 2-Mark Question)
> [!note] 🎯 MSBTE PYQ Badge: File Attributes
> - **PYQ Frequency:** **1/6 Papers — Tier 2 (Moderate Priority)**
> - **Examiner Angle:** State and explain any four attributes of a file.

A file possesses metadata attributes maintained by the file system:

| Attribute | Meaning & Purpose | Concrete Example |
| :--- | :--- | :--- |
| **Name** | The symbolic file name in human-readable form. | `report.txt` |
| **Identifier** | A unique non-human-readable numeric tag for the file system. | `inode #1024` |
| **Type** | Determines the format and which program interprets/executes it. | `.txt, .exe, .c, .sh` |
| **Location** | A pointer to the physical device and disk block address. | Cylinder 10, Sector 5 |
| **Size** | Current size of the file in bytes, words, or disk blocks. | `1024 Bytes` (2 blocks) |
| **Protection** | Access control flags specifying read, write, or execute rights. | `rwxr-xr--` (754) |
| **Time & Date** | Timestamps for creation, last modification, and last access. | `2026-10-30 14:00` |
| **User ID (UID)** | The unique user ID of the file owner. | `UID 1001 (student)` |

---

### 1.3 File Operations (MSBTE 4-Mark / 6-Mark Question)
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: FILE OPERATIONS
> - **PYQ Frequency:** **5/6 Papers — Tier 1 (Must Master)**
> - **Examiner Angle:**
>   - *"List any four / six operations performed on a file."* (4 Marks)
>   - *"Describe file operations: Create, Read, Write, Reposition, Delete, Close."* (6 Marks)
> - **Must-Know Scoring Items:** Name operation, state if file pointer is modified, provide exact POSIX system call (`create()`, `open()`, `read()`, `write()`, `lseek()`, `close()`).

The operating system provides system calls to manipulate files:

| Operation | Description & Mechanism | Pointer Updated? | System Call |
| :--- | :--- | :---: | :--- |
| **1. Create** | Allocates disk space and creates a new directory entry for the file. | No | `creat()` / `open(O_CREAT)` |
| **2. Write** | Writes data bytes into the file at the current write pointer position. | **Yes** (Write Pointer) | `write()` |
| **3. Read** | Reads data bytes from the current read pointer into memory buffers. | **Yes** (Read Pointer) | `read()` |
| **4. Reposition (Seek)** | Moves the file position pointer to a specified byte offset. | **Yes** (Position Pointer) | `lseek()` |
| **5. Delete** | Erases directory entry and returns physical disk blocks to free pool. | N/A | `unlink()` |
| **6. Truncate** | Erases file contents (resets size to 0) but retains metadata and entry. | **Yes** (Reset to 0) | `truncate()` |
| **7. Open** | Loads file attributes and block index into memory for fast access. | No | `open()` |
| **8. Close** | Flushes memory buffers to disk and frees active file descriptor table slot. | No | `close()` |

---

### 1.4 File Types & Need for Extensions (W25 Priority Focus)
> [!important] 🎯 W25 RECENT PAPER PRIORITY TOPIC: FILE TYPES & EXTENSIONS
> - **PYQ Frequency:** **2/6 Papers — Tier 2 (W25 Priority!)**
> - **Exam Paper:** **Winter 2025 (W25)**
> - **Examiner Angle:**
>   - *"State any four file types with their extensions and applications."* (4 Marks)
>   - *"Explain the need for file extensions in an operating system."* (2 Marks)
> - **Need for File Extensions:**
>   - File extensions indicate the **format and internal structure** of file contents.
>   - Allows the OS to **bind the file to its corresponding application software or interpreter** (e.g., launching Python for `.py` or a media player for `.mp4`).

| File Type | Standard Extensions | Interpreting Application / Purpose |
| :--- | :--- | :--- |
| **Executable File** | `.exe, .bin, .com` | Ready-to-run compiled machine-language programs. |
| **Source Code File** | `.c, .cpp, .java, .py` | High-level programming source code for compilers/interpreters. |
| **Text / Document File**| `.txt, .doc, .docx, .md` | Human-readable textual information and documentation. |
| **Batch / Script File** | `.bat, .sh` | Commands interpreted sequentially by a command shell. |
| **Object File** | `.obj, .o` | Compiled machine instructions, not yet linked. |
| **Archive File** | `.zip, .tar, .rar, .gz` | Multiple files compressed into one container. |
| **Multimedia File** | `.mp3, .mp4, .png, .jpg`| Audio, video, and digital image data. |

---

### 5.1.2 File System Structure (Layered Architecture)
> [!warning] ⚠️ HIGH-RISK SYLLABUS BLINDSPOT: LAYERED FILE SYSTEM
> - **PYQ Frequency:** **0/6 Papers (Untapped Syllabus Topic — High Priority Risk!)**
> - **Examiner Angle:** Explain the Layered Architecture of File System with a neat diagram; explain responsibilities of each layer.
> - **Must-Know Scoring Items:** 6 layers from Application Programs down to Physical Devices.

Operating systems organize file management into a modular **6-Layer Architecture**:

![File System Structure: Layered Architecture — Application Programs → Logical File System → File-Organization Module → Basic File System → I/O Control → Devices](assets/file-system-layers.png)

1. **Layer 1: Application Programs (User Space):**
   - User programs and processes that initiate file I/O operations by issuing system calls (`open()`, `read()`, `write()`, `close()`).
2. **Layer 2: Logical File System:**
   - Manages **metadata** (file names, directory trees, ownership, timestamps).
   - Maintains the **File Control Block (FCB) / inode** containing permissions and allocation pointers.
   - Enforces **access control security**.
3. **Layer 3: File-Organization Module:**
   - Knows about both the logical and physical views of files.
   - Performs **Logical-to-Physical Block Address Translation** (maps logical block $0, 1, 2$ to physical sector addresses based on allocation method).
   - Manages **disk free space** (bitmaps / linked free lists).
4. **Layer 4: Basic File System:**
   - Issues generic, device-independent block commands (e.g., `"Read Block 2048 from Drive 1"`).
   - Manages **buffer caches** holding frequently accessed disk blocks to minimize slow physical I/O.
5. **Layer 5: I/O Control (Device Drivers & Interrupt Handlers):**
   - Translates high-level block commands into controller-specific hardware instructions (e.g., Cylinder 12, Head 3, Sector 8).
   - Handles hardware interrupts when DMA disk transfers complete.
6. **Layer 6: Physical Devices:**
   - The physical hardware media non-volatilly storing data bits (HDDs, SSDs, NVMe drives, optical media).

---

## 5.2 Accessing Methods: Sequential, Direct

### 5.2.1 Sequential Access *(High-Risk Syllabus Blindspot)*
> [!warning] ⚠️ HIGH-RISK SYLLABUS BLINDSPOT: SEQUENTIAL ACCESS
> - **PYQ Frequency:** **0/6 Papers (Untapped Syllabus Topic — High Priority Risk!)**
> - **Examiner Angle:** Define Sequential Access; explain how the file pointer advances; state real-world examples.

> [!tip] 📝 Standard Definition: Sequential Access
> **Sequential Access:** A file access method where information is processed strictly in linear order, one record after another from the beginning of the file to the end.

- **Concept:** Information is processed **strictly in linear order, one record after another** from the beginning of the file.
- **How it Works:**
  - Reads are executed as `read_next()`, which automatically advances the internal file pointer by 1 record.
  - To read record $n$, the OS must read and skip all prior $n-1$ records.
  - Resetting to the beginning requires a `rewind()` operation.
- **Best Suited For:** Compilers scanning source code, audio/video streaming, text files, and magnetic tape drives.

![Sequential Access Method — Linear block access from Start to End](assets/sequential-access.png)

---

### 5.2.2 Direct Access (Relative Access) (S26 Priority Focus)
> [!important] 🎯 S26 RECENT PAPER PRIORITY TOPIC: DIRECT FILE ACCESS
> - **PYQ Frequency:** **1/6 Papers — Tier 2 (S26 Priority!)**
> - **Exam Paper:** **Summer 2026 (S26)**
> - **Examiner Angle:** *"Define Direct Access method. Explain how random records are accessed with an example."* (4 Marks)

> [!tip] 📝 Standard Definition: Direct Access (Relative Access)
> **Direct Access (Relative Access):** A file access method where programs can read or write any logical block immediately in arbitrary order using relative block numbers, without scanning preceding blocks.

- **Concept:** A file is viewed as a numbered sequence of logical blocks. Programs can **read or write any logical block directly in arbitrary order** without scanning prior blocks.
- **How it Works:**
  - Uses relative block numbers ($0, 1, 2, \dots, N$).
  - The application issues a **`seek(n)` or `lseek()` operation** to jump the file pointer directly to relative block $n$, followed by `read()` or `write()`.
- **Best Suited For:** **Large relational databases, airline reservation systems, index lookups, hard disk drives (HDDs), and Solid-State Drives (SSDs)**.

![Direct Access Method — Random jump to any relative block number](assets/direct-access.png)

#### Sequential vs Direct Access Comparison Table (MSBTE 4-Mark Question)

| Sequential Access | Direct Access (Relative Access) |
| :--- | :--- |
| 1. Reads or writes records **strictly in linear order** from start to end. | 1. Reads or writes **any logical block directly** in arbitrary order. |
| 2. Access speed is **slow for random lookups** (must scan prior records). | 2. Access speed is **very fast for random lookups** via calculated block offset. |
| 3. File pointer advances **automatically** after each read/write. | 3. File pointer is positioned **explicitly** using `seek(n)`. |
| 4. Best suited for **text files, compilers, log streams, magnetic tapes**. | 4. Best suited for **relational databases, index tables, HDDs, SSDs**. |
| 5. Simple implementation; minimal OS bookkeeping. | 5. Requires relative block calculations and random-access media. |

---

## 5.3 File Allocation Methods: Contiguous allocation, Linked allocation, Indexed allocation
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: FILE ALLOCATION METHODS
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"Explain Contiguous, Linked, and Indexed file allocation methods with neat sketches."* (6 Marks)
>   - *"Differentiate between Linked Allocation and Indexed Allocation."* (4 Marks)
>   - **S26 Recent Board Question:** *"Describe the disadvantages of Contiguous File Allocation."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Neat sketches showing directory entry and disk block connections for all 3 methods.
>   - 2. Disadvantages of Contiguous Allocation (External Fragmentation, unknown file size, compaction).
>   - 3. Comprehensive comparison table across 6 parameters.

### 4.1 Contiguous Allocation & Disadvantages (S26 Priority Focus)
- **Concept:** Each file occupies a set of **physically consecutive blocks on the disk** (like parking train carriages in a single unbroken row).
- **Directory Entry:** Stores only two items: the **Starting Block Number** and the **Length (number of blocks)**.
- **Advantage:** Maximum read/write speed (minimal disk head movement); supports instant direct access ($\text{Block} = \text{Start} + k$).

![Contiguous File Allocation — Consecutive disk blocks allocated to files](assets/contiguous-allocation.png)

> [!danger] Disadvantages of Contiguous Allocation (Summer 2026 Board Exam Focus)
> 1. **Severe External Fragmentation:** As files are created and deleted, free disk space gets broken into tiny scattered gaps. A new file cannot be saved if no single gap is large enough, even if total free space exceeds requirements.
> 2. **File Cannot Grow Dynamically:** A file cannot expand if the next adjacent block is already occupied by another file.
> 3. **Difficult Pre-allocation Estimation:** The user must know the exact file size beforehand at creation time. Overestimating wastes storage; underestimating causes file write aborts.
> 4. **Compaction Overhead:** Resolving external fragmentation requires expensive disk defragmentation (compaction), which locks the disk and moves gigabytes of data.

---

### 4.2 Linked Allocation
- **Concept:** A file is stored as a **linked list of scattered disk blocks** (like a treasure hunt where each block contains data and a pointer pointing to the next block).
- **Directory Entry:** Stores only pointers to the **First Block** and the **Last Block**.
- **Advantages:**
  - **Zero External Fragmentation:** Any scattered free disk block can be allocated immediately.
  - **Dynamic File Growth:** Files can grow as long as any free block exists on disk (no size pre-estimation needed).
- **Disadvantages:**
  - **No Direct / Random Access:** To reach block $k$, the OS must read all prior $k-1$ blocks sequentially via pointers.
  - **Pointer Overhead:** Wastes space in every block just to store the pointer (typically 4 bytes).
  - **Poor Reliability:** If a single pointer in the chain is corrupted, the rest of the file is lost.

![Linked File Allocation — Scattered disk blocks connected via pointers](assets/linked-allocation.png)

---

### 4.3 Indexed Allocation
- **Concept:** Brings all block pointers together into a single dedicated block called the **Index Block** (like a book's "Table of Contents" that lists the page number of every chapter).
- **Directory Entry:** Stores only the physical pointer to the **Index Block**.
- **Mechanism:** The $i$-th entry in the Index Block points directly to the physical address of the $i$-th data block of the file.
- **Advantages:**
  - **Fast Direct / Random Access:** Any block address can be looked up instantly inside the Index Block without traversing data blocks.
  - **Zero External Fragmentation:** Data blocks can be scattered anywhere across the disk.
- **Disadvantages:**
  - **Index Block Overhead:** An entire dedicated Index Block is consumed for every file, even very small 1-line files.
  - **Maximum File Size Limitation:** A single index block can hold only a limited number of pointers (e.g., a $4\text{ KB}$ block holding 4-byte pointers can index at most $1024\text{ blocks} = 4\text{ MB}$). Solution: Multilevel Indexing or Combined Scheme (UNIX inodes).

![Indexed File Allocation — Index block containing pointers to data blocks](assets/indexed-allocation.png)

---

### 4.4 Master Comparison Table of File Allocation Methods (MSBTE 6-Mark Question)

| Parameter | Contiguous Allocation (S26 Focus) | Linked Allocation | Indexed Allocation |
| :--- | :--- | :--- | :--- |
| **Disk Block Placement** | **Physically consecutive** blocks | **Scattered blocks** linked via pointers | **Scattered blocks** indexed in central block |
| **External Fragmentation** | **Severe** (requires defrag) | **Zero** (any free block usable) | **Zero** (any free block usable) |
| **Direct (Random) Access** | **Instant ($\text{Start} + k$)** | **Impossible / Very Slow** | **Fast** (via Index Block lookup) |
| **Sequential Access Speed**| **Fastest** (minimal seek time) | Slower (seek per block pointer) | Fast (reads addresses from index block) |
| **File Growth** | Difficult (must pre-allocate) | **Dynamic & Unlimited** | Limited by Index Block pointer capacity |
| **Storage Overhead** | **Zero extra pointers** | Wastes 4–8 bytes per block | Wastes **1 full Index Block per file** |
| **Real-World Examples** | CD-ROM, DVD-ROM media | MS-DOS FAT filesystem | UNIX / Linux inodes (`ext2/ext3/ext4`) |

---

## 5.4 Directory Structure: Single level, Two level, Tree structured Directory
> [!important] 🎯 MSBTE PYQ TIER 1 MUST MASTER: DIRECTORY STRUCTURES
> - **PYQ Frequency:** **6/6 Papers (100% Repetition Guarantee) — Tier 1**
> - **Examiner Angle:**
>   - *"Explain Single-Level, Two-Level, and Tree-Structured directories with neat labeled sketches."* (6 Marks)
>   - *"Compare Two-Level Directory and Tree-Structured Directory."* (4 Marks)
> - **Must-Know Scoring Items:**
>   - 1. Sketches: Flat table (Single), MFD $\to$ UFD (Two), Root $\to$ Subdirectories (Tree).
>   - 2. Name collision resolution.
>   - 3. Absolute vs Relative pathnames.

A **Directory** is a container that records file names and maps them to their physical file control blocks (FCBs / inodes).

### 5.4.1 Single-Level Directory
- **Concept:** All files belonging to all users are placed in **one single flat directory**.
- **Limitations:**
  - **Severe Naming Collisions:** Two users cannot use the same file name (e.g., both cannot have `test.c`).
  - **Grouping Impossible:** Cannot organize files by subject, project, or user.

![Single-Level Directory Structure — Single root directory containing all files](assets/single-level-directory.png)

---

### 5.4.2 Two-Level Directory
- **Concept:** Divides directory structure into two tiers:
  1. **Master File Directory (MFD):** Root directory indexed by user name/account.
  2. **User File Directory (UFD):** A private personal directory for each registered user.
- **Advantages:** Resolves name collisions between different users (User 1 and User 2 can both have `test.c` in their respective UFDs).
- **Limitations:** Users are strictly isolated; sharing files is difficult; cannot nest subdirectories within a UFD.

![Two-Level Directory Structure — Master File Directory (MFD) pointing to User File Directories (UFD)](assets/two-level-directory.png)

---

### 5.4.3 Tree-Structured Directory
- **Concept:** A multi-level hierarchical tree structure rooted at **Root (`/` in Linux, `C:\` in Windows)** where directories can contain files and **subdirectories of arbitrary depth**.
- **Pathnames:**
  - **Absolute Pathname:** Starts from the Root Directory (`/home/student/os/unit5.md`).
  - **Relative Pathname:** Starts from the Current Working Directory (`os/unit5.md`).
- **Advantages:** Completely resolves naming collisions; provides logical project/topic grouping; highly organized searching.

![Tree-Structured Directory — Hierarchical tree with root directory and nested subdirectories](assets/tree-directory.png)

#### Master Directory Structures Comparison Table (MSBTE 4-Mark / 6-Mark Question)

| Parameter | Single-Level Directory | Two-Level Directory | Tree-Structured Directory |
| :--- | :--- | :--- | :--- |
| **Structure** | Single flat directory for all files | Master (MFD) $\to$ User (UFD) | Multi-level hierarchical tree |
| **Naming Collisions** | **Severe collisions** across users | Resolved between different users | **Completely resolved** (nested paths) |
| **User Isolation** | No isolation (all files shared) | Strict isolation between users | Configurable isolation & sharing |
| **Subdirectories** | **Not supported** | **Not supported** (fixed 2 tiers) | **Supported to arbitrary depth** |
| **Pathnames** | Simple file name only | Two-part (`/user/file`) | **Absolute & Relative Pathnames** |
| **Modern Usage** | Embedded micro-controllers | Early mainframe systems | **All modern OSs (Linux, Windows, macOS)** |

---

## 📝 Problem 5.3: Linux File Permission Octal & Symbolic Calculations *(Syllabus Blindspot)*
> [!warning] ⚠️ HIGH-RISK SYLLABUS BLINDSPOT: LINUX PERMISSION MATH
> - **PYQ Frequency:** **0/6 Papers (High Priority Practical Blindspot!)**
> - **Examiner Angle:** Convert symbolic permissions (`rwxr-xr--`) to octal; compute effective permissions with `umask`.
> - **Formula:** $\text{Read } (r) = 4, \quad \text{Write } (w) = 2, \quad \text{Execute } (x) = 1, \quad \text{None } (-) = 0$

1. **Symbolic to Octal Conversion:**
   - **User / Owner (`rwx`):** $4 + 2 + 1 = \mathbf{7}$
   - **Group (`r-x`):** $4 + 0 + 1 = \mathbf{5}$
   - **Others (`r--`):** $4 + 0 + 0 = \mathbf{4}$
   - **Octal Value:** $\mathbf{754}$
2. **`chmod` Linux Command:**
   ```bash
   chmod 754 report.txt
   ```
3. **Umask Calculation ($\text{Base Mode} - \text{Umask}$):**
   - For regular files (Base `666`) with `umask 022`: $\mathbf{666 - 022 = 644}$ (`-rw-r--r--`).
   - For directories (Base `777`) with `umask 022`: $\mathbf{777 - 022 = 755}$ (`drwxr-xr-x`).

---

## 7. Key Differences & Comparison Tables

### 7.1 File vs Directory Comparison Table (MSBTE 4-Mark Core Distinction)
> [!note] 🎯 Examiner Angle: File vs Directory
> - **Typical Question:** *"Differentiate between a File and a Directory."* (4 Marks)

> [!tip] 📝 Standard Definitions: File vs Directory
> - **File:** A named, logically contiguous collection of related data, records, or instructions recorded permanently on secondary storage.
> - **Directory:** A specialized symbol table maintained by the OS that maps human-readable file names to their physical disk block locations and metadata.

| File | Directory (Folder) |
| :--- | :--- |
| 1. A **File** is a named collection of related data, instructions, or records stored on disk. | 1. A **Directory** is a special system container storing file names and FCB/inode pointers. |
| 2. Purpose is to **store actual user payload content** (text, source code, media, binaries). | 2. Purpose is to **organize, group, and index files** hierarchically on storage media. |
| 3. Contains raw data bytes read and written by user applications. | 3. Contains a table of directory entries: `[File Name, Inode / FCB Number]`. |
| 4. Manipulated using file system calls: `open()`, `read()`, `write()`, `close()`, `lseek()`. | 4. Manipulated using directory system calls: `mkdir()`, `rmdir()`, `opendir()`, `readdir()`. |
| 5. Identified by a leading `-` in Linux `ls -l` output (e.g., `-rw-r--r--`). | 5. Identified by a leading `d` in Linux `ls -l` output (e.g., `drwxr-xr-x`). |
| 6. Users directly edit file contents using editors or user code. | 6. Directory entries modified only through OS kernel system calls. |

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 4 - Memory Management|Unit IV: Memory Management]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver#📝 Problem 5: Linux File Permissions & Umask Calculations|Linux File Permissions & Umask Solver]]
- 🐧 **Linux Practical Reference:** [[Linux Commands & Practical Reference]]
