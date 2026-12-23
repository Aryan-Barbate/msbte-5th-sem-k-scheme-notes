---
title: "Linux Commands & MSBTE Practical Reference"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315319"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Operating System (OSY)"
aliases:
  - "Linux Practical Reference"
  - "Linux Commands"
  - "OS Practical Reference"
  - "Linux Practical Manual"
tags:
  - msbte
  - os
  - linux
  - terminal-commands
  - lab-manual
  - practicals
---

# 🐧 Linux Commands & MSBTE Practical Reference

> [!abstract] Overview
> This reference manual consolidates all Linux terminal commands, system calls, IPC utilities, memory diagnostic tools, and file permission commands required by the **MSBTE 315319 Operating System Laboratory Manual**.
> 
> - **Connected Units:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 1 - Operating System Services and Components|Unit I (System Calls)]], [[Unit 2 - Process Management|Unit II (Process Commands)]], [[Unit 4 - Memory Management|Unit IV (Memory Diagnostics)]], [[Unit 5 - File Management|Unit V (File Permissions & Allocation)]], [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]].
> - **Cross-linked with:** [[00 - Operating System (315319) - Master MOC|Master MOC]], [[Unit 1 - Operating System Services and Components]], [[Unit 2 - Process Management]], [[Unit 4 - Memory Management]], [[Unit 5 - File Management]].

> [!important] 🎯 MSBTE Practical & PYQ Command Radar
> - **Tier 1 Process Commands (5/6 Papers):** `ps` (`ps aux`, PID, TTY, TIME, CMD), `kill` (`kill -9`, SIGKILL/SIGTERM), `sleep`, `wait`, `exit`.
> - **High-Priority Practical Blindspots:**
>   - **Process & Priority:** `top` (dynamic CPU/RAM monitor), `nice` (priority adjustment `-20` to `+19`), `renice`, `bg`, `fg`.
>   - **Terminal Broadcast & IPC:** `who`, `wall`, `write`, `mesg`, `ipcs` (IPC facilities inspection).
>   - **Memory Inspection:** `free -m`, `df -h`, `vmstat`, `/proc/meminfo`, `htop`.
>   - **File Access Security:** `chmod` (octal math $r=4, w=2, x=1$), `chown`, `umask`.

---

## 1. Process Management & Job Control Commands

Linux provides powerful terminal utilities for monitoring, prioritizing, and controlling processes.

### Detailed Process Command Cheatsheet

| Command | Full Syntax Example | Description & Practical Usage | Mapped Unit |
| :--- | :--- | :--- | :--- |
| `ps` | `ps -ef` or `ps aux` | Reports process snapshots with PID, PPID, CPU%, Memory%, and execution state. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `top` | `top` | Dynamic, real-time CPU core utilization, load average, and memory consumer list. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `kill` | `kill -9 2048` | Sends signals (`SIGTERM = 15`, `SIGKILL = 9`) to terminate target process by PID. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `nice` | `nice -n -10 ./app` | Starts a program with high CPU scheduling priority (niceness range: `-20` to `19`). | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `renice` | `renice +5 -p 1042` | Dynamically alters the scheduling priority of an already running process. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `sleep` | `sleep 10` | Pauses execution in shell scripts for the specified duration in seconds. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `wait` | `wait 1042` | Blocks shell script until background child process with specified PID completes. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `bg` | `bg %1` | Resumes a suspended job (`Ctrl+Z`) to execute in the background. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `fg` | `fg %1` | Brings a background job into active foreground interaction. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |
| `exit` | `exit 0` | Terminates active shell session with return status code. | [[Unit 1 - Operating System Services and Components#1.4.2 System Calls: Concept and Types|Unit 1]] |

---

## 2. Memory & Storage Diagnostic Commands

| Command | Syntax Example | Practical Purpose & Output Explanation | Mapped Unit |
| :--- | :--- | :--- | :--- |
| `free` | `free -m -h` | Displays total, used, free, shared, buff/cache, and available RAM & Swap space. | [[Unit 4 - Memory Management#4.2.1 Swapping *(Medium Risk — Tier 3)*|Unit 4]] |
| `df` | `df -h` | Reports disk space availability on mounted filesystems in human-readable gigabytes (`-h`). | [[Unit 5 - File Management#5.1.2 File System Structure (Layered Architecture)|Unit 5]] |
| `vmstat` | `vmstat 2 5` | Displays virtual memory statistics, page-in/out counts, block I/O, and CPU interrupts. | [[Unit 4 - Memory Management#4.4.2 Demand Paging *(High-Risk Syllabus Blindspot)*|Unit 4]] |
| `/proc/meminfo` | `cat /proc/meminfo`| Kernel virtual interface providing detailed RAM allocation metrics. | [[Unit 4 - Memory Management#4.1.1 Introduction to Memory Management|Unit 4]] |
| `htop` | `htop` | Colorful interactive system and process monitor with multi-core graphs. | [[Unit 2 - Process Management#2.5 Execute process commands like: top, ps, kill, wait, sleep, exit, nice|Unit 2]] |

---

## 3. Linux System Calls (C Programming Interface)

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork(); // Creates a child process

    if (pid < 0) {
        printf("Fork Failed!\n");
        return 1;
    } else if (pid == 0) {
        // Child Process
        printf("Child Process: PID = %d, Parent PID = %d\n", getpid(), getppid());
        execlp("/bin/ls", "ls", "-l", NULL); // Replaces child memory image
    } else {
        // Parent Process
        wait(NULL); // Waits for child termination
        printf("Parent Process: Child completed.\n");
    }
    return 0;
}
```

| System Call | Header Files | Detailed Description |
| :--- | :--- | :--- |
| `fork()` | `<unistd.h>, <sys/types.h>` | Clones calling process, creating a child process with duplicate address space. |
| `exec()` / `execlp()` | `<unistd.h>` | Replaces current process memory image with a new binary program. |
| `getpid()` | `<unistd.h>` | Returns the unique Process ID (PID) of the calling process. |
| `getppid()` | `<unistd.h>` | Returns the Parent Process ID (PPID) of the calling process. |
| `pipe()` | `<unistd.h>` | Creates a unidirectional IPC byte stream between related processes. |
| `exit()` | `<stdlib.h>` | Terminates calling process and returns exit status code to parent. |
| `open()` | `<fcntl.h>, <sys/stat.h>` | Opens a file descriptor for reading or writing. |
| `read()` / `write()` | `<unistd.h>` | Reads or writes byte buffers to an open file descriptor. |
| `stat()` | `<sys/stat.h>` | Retrieves file status and metadata (size, permissions, i-node number). |
| `uname()` | `<sys/utsname.h>` | Returns OS name, kernel release version, and hardware architecture. |

---

## 4. File Management & Permission Commands

Permissions are computed using the octal formula:
$$\text{Octal Digit} = \text{Read (4)} + \text{Write (2)} + \text{Execute (1)}$$

| Command | Example Syntax | Purpose |
| :--- | :--- | :--- |
| `chmod` | `chmod 755 script.sh` or `chmod u+x file` | Sets read (`4`), write (`2`), execute (`1`) permissions for User, Group, and Others. |
| `chown` | `chown aryan:developers data.csv` | Reassigns file owner user and primary group. |
| `chgrp` | `chgrp staff doc.pdf` | Changes group ownership. |
| `touch` | `touch lab1.txt` | Creates an empty regular file or updates access timestamps. |
| `cat` | `cat file1.txt file2.txt > combined.txt` | Concatenates and displays file contents on terminal. |
| `mkdir` | `mkdir -p /home/user/project/src` | Creates nested directory hierarchies. |
| `rm` | `rm -rf test_dir` | Forcefully and recursively removes directories and files. |
| `cp` / `mv` | `cp a.txt b.txt` / `mv old.txt new.txt` | Copies files / Renames or moves files between paths. |

---

## 5. Linux Inter-Process Communication (IPC) Commands

| Command | Example Syntax | Purpose in MSBTE Lab |
| :--- | :--- | :--- |
| `ipcs` | `ipcs -m` or `ipcs -q` | Displays active IPC facilities: Shared Memory Segments (`-m`), Message Queues (`-q`), Semaphores (`-s`). |
| `ipcrm` | `ipcrm -m 32768` | Removes a shared memory segment or message queue by ID. |
| `who` | `who` | Displays a list of all currently logged-in users and their terminal devices. |
| `write` | `write student1 tty2` | Sends an interactive line-by-line text message to another logged-in user. |
| `wall` | `wall "System maintenance in 5 mins"` | Broadcasts a high-priority banner message to **all logged-in terminals**. |
| `mesg` | `mesg y` or `mesg n` | Enables (`y`) or blocks (`n`) incoming messages from other users via `write`. |

---

## 6. Experiment 8: Sequential File Allocation Program
> [!important] 🎯 Mandatory Practical Syllabus Implementation
> Simulates contiguous (sequential) disk block allocation in C. Checks if requested contiguous disk blocks are free; if so, allocates them; otherwise reports an allocation collision conflict.

```c
#include <stdio.h>
#define MAX_BLOCKS 50

int main() {
    int disk[MAX_BLOCKS] = {0};
    int start_block, length, i, allocated;
    char choice;

    printf("=== MSBTE Experiment: Sequential (Contiguous) File Allocation ===\n");
    do {
        printf("\nEnter starting block number (0-%d): ", MAX_BLOCKS - 1);
        scanf("%d", &start_block);
        printf("Enter number of contiguous blocks required: ");
        scanf("%d", &length);

        allocated = 1;
        if (start_block + length > MAX_BLOCKS) {
            printf("Error: Requested file exceeds physical disk capacity!\n");
            allocated = 0;
        } else {
            for (i = start_block; i < start_block + length; i++) {
                if (disk[i] == 1) {
                    printf("Collision: Block %d is already allocated!\n", i);
                    allocated = 0;
                    break;
                }
            }
        }

        if (allocated) {
            for (i = start_block; i < start_block + length; i++) {
                disk[i] = 1;
            }
            printf("Success: Blocks %d to %d allocated sequentially.\n", start_block, start_block + length - 1);
        } else {
            printf("Failure: File cannot be allocated contiguously.\n");
        }

        printf("Do you want to allocate another file? (y/n): ");
        scanf(" %c", &choice);
    } while (choice == 'y' || choice == 'Y');

    return 0;
}
```

---

## 🔗 Vault Navigation & Related Notes
- 🗄️ **Master Map of Content:** [[00 - Operating System (315319) - Master MOC|Master MOC]]
- 🖥️ **Unit 1 (System Calls):** [[Unit 1 - Operating System Services and Components]]
- ⚙️ **Unit 2 (Process Management & `ps`/`top`):** [[Unit 2 - Process Management]]
- 🧠 **Unit 4 (Memory Diagnostics & `free`/`vmstat`):** [[Unit 4 - Memory Management]]
- 📁 **Unit 5 (File Permissions & `chmod`):** [[Unit 5 - File Management]]
- 📝 **Exam Question Bank:** [[Operating System/MSBTE Important Question Bank & Model Answers|Exam Question Bank]]
- 🧮 **Formula & Numerical Problem Solver:** [[Operating System/MSBTE Formula & Numerical Problem Solver|Formula Solver]]
