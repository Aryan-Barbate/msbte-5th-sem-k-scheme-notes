---
title: "Unit I: Basics of Software Engineering"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
unit_no: 1
weightage_marks: 12
learning_hours: 6
tags:
 - msbte
 - software-engineering
 - unit1
 - 5th-sem
 - diploma
---

# 🛠️ Unit - I Basics of Software Engineering

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 12 Marks (R: 2, U: 6, A: 4) | **Weightage Share:** 17.14% of Theory Paper
> - **Learning Hours:** 06 Hours
> - **Course Outcome:** CO1 — Identify relevant software process model for software development.
> - **MSBTE Syllabus Topics:**
> - **1.1 Software, software engineering as layered approach, characteristics of software, types of software**
> - **1.2 Software development framework: Software generic process framework activities and umbrella activities**
> - **1.3 Software engineering core principles, communication practices, planning practices, modelling practices, construction practices, software deployment practices**
> - **1.4 Prescriptive process models: Waterfall model, incremental model, RAD model, prototyping model, spiral model**
> - **1.5 Agile software development: Agile process, and its importance, extreme programming, scrum**
> - **1.6 Selection criteria for software process model**
> - **Connected Units:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[SET - PYQ & Current Syllabus Audit|🎯 Master PYQ & Current Syllabus Audit]], [[Unit 2 - Software Requirement, Modeling and Design]], [[MSBTE Important Question Bank & Model Answers|MSBTE Important Question Bank & Model Answers]], [[MSBTE Formula & Numerical Problem Solver|MSBTE Formula & Numerical Problem Solver]].

> [!tip] 🎯 Unit I: Authoritative PYQ Master Exam Mapping Grid (Current K-Scheme & Compatible Papers)
> **Syllabus Coverage:** MSBTE K-Scheme 315332 + Filtered Repeated PYQ Evidence (S26, W25, S25, W24, S24, W23, S23, S22).
> **Paper Codes:** `315332` = Current SET Subject | `22413` = Old Software Engineering | `22518` = Old Software Testing
> **Session Abbreviations:** `S26` = Summer 2026 | `W25` = Winter 2025 | `S25` = Summer 2025 | `W24` = Winter 2024 | `S24` = Summer 2024 | `W23` = Winter 2023 | `S23` = Summer 2023 | `S22` = Summer 2022
> **Unit Weightage:** 12 Marks | **Weightage Share:** 17.14% of Theory Paper
> 
> | # | Important Examination Question | Marks | Verified Exam Session Appearances & Paper Codes | Target Note Section | Priority Status |
> |:---:|---|:---:|---|---|:---:|
> | **1** | Explain Software Engineering as a layered technology approach with a neat diagram. | **4M** | S26 (315332) Q3(a), W25 (315332) Q2(a), S25 (22413) Q2(a), W23 (22413) Q2(a), S23 (22413) Q1(a), S22 (22413) Q4(a) | [Layered Technology](#software-engineering-as-a-layered-technology) | 🌟 **Highest Priority (6x)** |
> | **2** | Explain Generic Software Process Framework activities with a suitable diagram. | **4M / 6M** | S26 (315332) Q6(b), S25 (22413) Q3(a), S24 (22413) Q3(a), S22 (22413) Q5(a) | [5 Generic Framework Activities](#5-generic-framework-activities) | 🌟 **Highest Priority (4x)** |
> | **3** | Explain Waterfall Model with a neat labelled diagram. | **4M** | W25 (315332) Q2(b), W24 (22413) Q3(a), S24 (22413) Q2(a), S22 (22413) Q2(a) | [1. The Waterfall Model](#1-the-waterfall-model) | 🌟 **Highest Priority (4x)** |
> | **4** | Explain any four core principles of Software Engineering practice. | **4M** | W25 (315332) Q2(c), S25 (22413) Q4(b), W23 (22413) Q4(b), S23 (22413) Q4(b), S22 (22413) Q2(b) | [David Hooker's 7 Core Principles](#david-hookers-7-core-principles) | 🌟 **Highest Priority (5x)** |
> | **5** | Differentiate between Prescriptive Process Model and Agile Process Model. | **4M** | W25 (315332) Q4(a), S25 (22413) Q4(a), W23 (22413) Q3(a) | [Prescriptive vs Agile](#prescriptive-process-models-vs-agile-process-models) | 🌟 **Highest Priority (3x)** |
> | **6** | Explain any four principles of good planning. | **4M** | W25 (315332) Q4(b), S25 (22413) Q3(b), S24 (22413) Q3(b), S22 (22413) Q1(b) | [Planning Principles](#2-planning-principles) | 🌟 **Highest Priority (4x)** |
> | **7** | Explain communication practices of Software Engineering. | **4M / 6M** | W24 (22413) Q3(b), W23 (22413) Q3(b), S22 (22413) Q6(a) | [Communication Principles](#1-communication-principles) | ⚡ High Yield (3x) |
> | **8** | Describe Extreme Programming (XP) with a proper diagram. | **4M** | S26 (315332) Q4(a), W23 (22413) Q4(a) | [Extreme Programming (XP)](#extreme-programming-xp) | 🌟 **Highest Priority (2x)** |
> | **9** | Explain the characteristics of Agile Software Development. | **4M** | W24 (22413) Q4(a) | [Agile Process & Importance](#15-agile-software-development-agile-process-and-its-importance-extreme-programming-scrum) | ⚡ High Yield |
> | **10** | Explain the importance and features of Scrum. | **2M / 4M** | S26 (315332) Q1(f) | [Scrum Structure](#scrum) | ⚡ Current K-Scheme PYQ |
> | **11** | List any four types of software. | **2M** | S26 (315332) Q1(a), S24 (22413) Q1(b), W24 (22413) Q1(b), S22 (22413) Q1(a) | [8 Types of Software](#8-types-of-software) | ⚡ Frequent 2M (4x) |
> | **12** | Explain the characteristics of software. | **2M / 4M** | S25 (22413) Q1(a), S24 (22413) Q1(a), W23 (22413) Q1(b), S23 (22413) Q2(a) | [Characteristics of Software](#characteristics-of-software-software-vs-hardware) | ⚡ Frequent 2M/4M (4x) |
> | **13** | Define Software Engineering. | **2M** | W25 (315332) Q1(a), W24 (22413) Q1(a), S23 (22413) Q1(b) | [Definition of SE](#definition-of-software-engineering) | ⚡ Frequent 2M (3x) |
> | **14** | State the selection criteria for a Software Process Model. | **2M / 4M** | S22 (22413) Q1(f) | [Selection Criteria](#16-selection-criteria-for-software-process-model) | ⚡ Syllabus Core |
> 
> > [!important] 🌟 Highest-Priority Unit I Questions: **1, 2, 3, 4, 5, 6 and 8**
> > These core topics have appeared repeatedly in both current (315332) and compatible (22413) examination sessions.
> 
> > [!warning] 📌 Additional Unit I Current Syllabus Topics (Prepare Even With Fewer Direct PYQ Appearances)
> > The official 315332 syllabus prescribes these topics which must be prepared thoroughly:
> > - **Umbrella Activities** (§1.2) • [[#umbrella-activities|Jump to Section]]
> > - **Incremental Model** (§1.4) • [[#2-the-incremental-model|Jump to Section]]
> > - **RAD Model** (§1.4) • [[#4-rad-rapid-application-development-model|Jump to Section]]
> > - **Prototyping Model** (§1.4) • [[#3-the-prototyping-model|Jump to Section]]
> > - **Spiral Model** (§1.4) • [[#5-the-spiral-model|Jump to Section]]
> > - **Modelling Practices** (§1.3) • [[#3-modeling-principles|Jump to Section]]
> > - **Construction Practices** (§1.3) • [[#4-construction-principles|Jump to Section]]
> > - **Software Deployment Practices** (§1.3) • [[#5-deployment-principles|Jump to Section]]

---

## 1.1 Software, software engineering as layered approach, characteristics of software, types of software

### Definition of Software
> [!important] Software Definition 
> **Software** is:
> 1. **Instructions (computer programs)** that when executed provide desired features, function, and performance;
> 2. **Data structures** that enable the programs to adequately manipulate information; and
> 3. **Descriptive information (documentation)** in both hard copy and virtual forms that describes the operation and use of the programs.

```mermaid
flowchart TD
 A[Software] --> B[Computer Programs]
 A --> C[Data Structures]
 A --> D[Documentation]
```

### Definition of Software Engineering
> [!info] 📌 PYQ Insight — Question 13 | W25 (315332) Q1(a), W24 (22413) Q1(a), S23 (22413) Q1(b) [2 Marks • Repeated 3 Times]
> **Examiner Angle:** Define software engineering as per IEEE standard (or define SE and list types).

> [!important] Software Engineering (IEEE Standard)
> **Software engineering** is the application of a **systematic, disciplined, quantifiable approach** to the development, operation, and maintenance of software; that is, the application of engineering to software.

---

### Software Engineering as a Layered Technology

> [!tip] 🎯 PYQ Insight — Question 1 (🌟 Highest Priority • Repeated 6 Times!) | S26 (315332) Q3(a), W25 (315332) Q2(a), S25 (22413) Q2(a), W23 (22413) Q2(a), S23 (22413) Q1(a), S22 (22413) Q4(a) [4 Marks]
> **Examiner Angle:** Explain software engineering as a layered technology approach with a neat diagram and describe the four layers in sequence.

Software engineering is a **layered technology**. Any engineering approach must rest on an organizational commitment to quality:

![Software Engineering - A Layered Technology](assets/software-engineering-layers.png)
*(Fig 1.3: Software Engineering — A Layered Technology: Quality Focus, Process, Methods, and Tools)*

1. **A Quality Focus (The Bedrock):** The base that supports software engineering. It fosters a culture of continuous process improvement (TQM, Six Sigma, CMMI).
2. **Process (The Foundation / Glue):** The foundational glue that holds the technology layers together and enables rational and timely development. It defines framework activities, actions, milestones, and deliverables.
3. **Methods (Technical How-To):** Provide the technical "how-to's" for building software. Includes communication, requirements analysis, design modeling, program construction, testing, and maintenance.
4. **Tools (Automated CASE Support):** Provide automated or semi-automated support for the process and methods (e.g., CASE tools, version control, automated testing suites).

### Characteristics of Software (Software vs. Hardware)

> [!info] 📌 PYQ Insight — Question 12 | S25 (22413) Q1(a), S24 (22413) Q1(a), W23 (22413) Q1(b), S23 (22413) Q2(a) [2/4 Marks • Repeated 4 Times!]
> **Examiner Angle:** Explain the characteristics of software (or compare software vs hardware).

Software is a **logical rather than a physical** system element. Therefore, software has characteristics that are fundamentally different from hardware:

1. **Software is developed or engineered; it is not manufactured in the classical sense.** Although both require design, software manufacturing introduces no physical assembly defects; quality is determined during design and construction.
2. **Software doesn't "wear out."** Hardware suffers from physical wear-and-tear, friction, dust, and thermal stress. Software is immune to environmental stress.
3. **Most software continues to be custom-built.** Unlike hardware (built from standardized off-the-shelf IC chips and discrete components), software components are rarely fully interchangeable, though reuse is growing.

#### Failure Curves: Hardware vs. Software 
Hardware exhibits a classic **bathtub curve** (high initial failure rate during infant mortality / burn-in, drops to a low steady state, and then rises sharply in the wear-out phase due to physical aging). In contrast, software does not wear out; however, recurring changes and bug fixes introduce side-effects, creating a **jagged failure curve** where failure rates spike after each change until the software deteriorates.

![Failure Curve for Hardware](assets/failure-curve-hardware.png)
*(Fig 1.1: Failure Curve for Hardware — Classic Bathtub Curve with Burn-in and Wear-out Phases)*

![Failure Curves for Software — Idealized vs Actual](assets/failure-curve-software.png)
*(Fig 1.2: Failure Curves for Software — Idealized Curve vs Actual Curve with Change Spikes)*

#### Table: Software vs Hardware Comparison

| Software | Hardware |
| :--- | :--- |
| 1. **Logical product** (cannot be touched physically). | 1. **Physical product** (can be seen and touched). |
| 2. **Developed and designed** by programmers, not made in a factory. | 2. **Manufactured on factory assembly lines** using physical parts. |
| 3. **Does not wear out physically**; gets worse over time due to repeated code changes and bug fixes. | 3. **Wears out physically** over time due to heat, friction, and environmental damage. |
| 4. Follows a **jagged curve** (failure rates spike whenever code is modified). | 4. Follows a **bathtub curve** (high failure at start, low during middle, rises at end of life). |
| 5. Mostly **custom-built** based on specific user requirements. | 5. Built using **standard market components** (chips, capacitors, screws). |
| 6. Easy to update code, but changes can create **hidden side-effect bugs**. | 6. Very hard and expensive to change once physical hardware is manufactured. |

---

### 8 Types of Software

> [!info] 📌 PYQ Insight — Question 11 | S26 (315332) Q1(a), S24 (22413) Q1(b), W24 (22413) Q1(b), S22 (22413) Q1(a) [2 Marks • Repeated 4 Times!]
> **Examiner Angle:** List any four types of software with one example each.

| Software Type | Description | Examples |
|---------------|-------------|----------|
| **1. System Software** | Programs written to service other programs and control computer hardware directly. | **Operating systems (Windows, Linux), Compilers, Device Drivers**. |
| **2. Application Software** | Stand-alone programs that solve a specific real-world business need. | **Word processors (MS Word), Point-of-Sale billing systems**. |
| **3. Engineering/Scientific Software** | Characterized by intensive "number crunching" algorithms and data processing. | **CAD software, molecular simulators, weather forecasting**. |
| **4. Embedded Software** | Resides within a physical product/system to control hardware functions. | **Microwave oven controllers, automotive braking systems (ABS)**. |
| **5. Product-Line Software** | Commercial off-the-shelf software designed for use by multiple different clients. | **Inventory control software, database engines (Oracle, MySQL)**. |
| **6. Web/Mobile Applications** | Network-centric applications spanning cloud and mobile interfaces. | **E-commerce (Amazon), online banking, mobile social apps**. |
| **7. Artificial Intelligence Software** | Non-numerical algorithms solving complex pattern recognition and reasoning problems. | **Expert systems, neural networks, robotics, voice assistants**. |
| **8. Legacy Software** | Older legacy programs that must be maintained because they support critical business logic. | **Mainframe banking systems, legacy ERP engines**. |

---

## 1.2 Software development framework: Software generic process framework activities and umbrella activities

> [!important] Definition: Software Process Framework
> A **Software Process Framework** is the basic foundation for building software. It defines **5 core activities** (Communication, Planning, Modeling, Construction, and Deployment) and **umbrella activities** that apply to all software projects.

A **process framework** establishes the foundation for a complete software engineering process by identifying a small number of framework activities that are applicable to all software projects, regardless of their size or complexity.

> [!tip] 🎯 PYQ Insight — Question 2 (🌟 Highest Priority • Repeated 4 Times!) | S26 (315332) Q6(b), S25 (22413) Q3(a), S24 (22413) Q3(a), S22 (22413) Q5(a) [4/6 Marks]
> **Examiner Angle:** Explain Generic Software Process Framework activities with a suitable diagram and describe each activity in detail. Include umbrella activities.

### 5 Generic Framework Activities

![A Software Process Framework](assets/generic-process-framework.png)
*(Fig 2.1: A Generic Software Process Framework — Framework Activities, Actions, Task Sets, and Umbrella Activities)*

#### 📝 Exam Drawing: Pressman's Hierarchical Box Diagram
```text
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ SOFTWARE PROCESS                                                                        │
│ ┌─────────────────────────────────────────────────────────────────────────────────────┐ │
│ │ PROCESS FRAMEWORK                                                                   │ │
│ │ ┌─────────────────────────────────────────────────────────────────────────────────┐ │ │
│ │ │ UMBRELLA ACTIVITIES (Tracking, Risk, SQA, Reviews, SCM, Measurement)            │ │ │
│ │ │ ┌─────────────────────────────────────────────────────────────────────────────┐ │ │ │
│ │ │ │ Framework Activity (e.g., Communication / Modeling / Construction)           │ │ │ │
│ │ │ │   ┌───────────────────────────────────────────────────────────────────────┐ │ │ │ │
│ │ │ │   │ Software Engineering Action (e.g., Requirements Elicitation / Design) │ │ │ │ │
│ │ │ │   │   ┌─────────────────────────────────────────────────────────────────┐ │ │ │ │ │
│ │ │ │   │   │ TASK SET:                                                       │ │ │ │ │ │
│ │ │ │   │   │   • Work Tasks (individual steps to perform)                    │ │ │ │ │ │
│ │ │ │   │   │   • Work Products (deliverables, models, code, test cases)      │ │ │ │ │ │
│ │ │ │   │   │   • Quality Assurance Points (reviews, checkpoints, gates)      │ │ │ │ │ │
│ │ │ │   │   │   • Project Milestones (completion dates, sign-offs)            │ │ │ │ │ │
│ │ │ │   │   └─────────────────────────────────────────────────────────────────┘ │ │ │ │ │
│ │ │ │   └───────────────────────────────────────────────────────────────────────┘ │ │ │ │
│ │ │ └─────────────────────────────────────────────────────────────────────────────┘ │ │ │ │
│ │ └─────────────────────────────────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

| Activity | Description | Key Tasks & Deliverables |
|----------|-------------|--------------------------|
| **1. Communication** | Heavy collaboration with customers and stakeholders to understand system objectives. | **Requirements gathering, customer interviews, project scope definition**. |
| **2. Planning** | Establishes a roadmap for engineering work: resources, schedules, and risk bounds. | **Estimating resources (LOC/FP), scheduling (Gantt/CPM), risk assessment (RMMM)**. |
| **3. Modeling** | Creation of architectural, data, and behavioral models to understand requirements. | **Analysis modeling (Use Cases, DFDs), design modeling (Architectures)**. |
| **4. Construction** | Combines source code generation and software testing to uncover coding errors. | **Coding, unit testing, integration testing, code reviews (Walkthrough/Inspection)**. |
| **5. Deployment** | Software is delivered to the customer for operational evaluation and feedback. | **Software delivery, user training, customer evaluation feedback collection**. |

---

### Umbrella Activities

> [!important] Definition: Umbrella Activities
> **Umbrella Activities** are support tasks that run throughout the entire project to manage **progress, quality, changes, and risks** (e.g., Software Quality Assurance, Project Tracking, and Risk Management).

> [!info] 📌 PYQ Insight — QB A5, B2 | Syllabus Core [2M / 4M]
> **Examiner Angle:** Define an umbrella activity and list examples, or explain generic process framework activities along with umbrella activities.

Umbrella activities are applied throughout the software project lifecycle to manage and control **progress, quality, change, and risk**:

| Umbrella Activity | Description & Operational Purpose |
|:---|:---|
| **1. Software Project Tracking & Control** | Assesses progress against the project schedule and budget, initiating corrective actions when deadlines slip. |
| **2. Risk Management** | Identifies, evaluates, and mitigates risks that threaten project success (**RMMM strategy**). |
| **3. Software Quality Assurance (SQA)** | Defines and conducts process audits to ensure software development standards and procedures are met. |
| **4. Technical Reviews (FTR)** | Inspects software engineering work products (SRS, designs, code) to uncover and remove defects early. |
| **5. Measurement (Metrics)** | Collects process, project, and product metrics (**LOC, FP, Defect Density, DRE**) to guide management. |
| **6. Software Configuration Management (SCM)** | Tracks and manages changes to software work products across versions (version control, baselines). |
| **7. Reusability Management** | Defines criteria for work product reuse and establishes component repository mechanisms. |
| **8. Work Product Preparation & Production** | Activities required to create, format, and deliver artifacts (models, documents, test logs, user manuals). |

---

## 1.3 Software engineering core principles, communication practices, planning practices, modelling practices, construction practices, software deployment practices

Software engineering is guided by **fundamental core principles** that direct both overall philosophy and individual **framework activities (Communication, Planning, Modeling, Construction, Deployment)**.

### David Hooker's 7 Core Principles 

> [!tip] 🎯 PYQ Insight — Question 4 (🌟 Highest Priority • Repeated 5 Times!) | W25 (315332) Q2(c), S25 (22413) Q4(b), W23 (22413) Q4(b), S23 (22413) Q4(b), S22 (22413) Q2(b) [4 Marks]
> **Examiner Angle:** Explain any four core principles of software engineering practice (David Hooker's 7 principles).

David Hooker proposed seven general principles that establish a philosophical foundation for software engineering practice:

1. **1. The Reason It All Exists (Provide Value):** A software system exists for one primary purpose: to provide value to its users. All technical decisions must deliver tangible business or operational value.
2. **2. KISS (Keep It Simple, Stupid!):** Software design is not an exercise in showing intellectual cleverness. Simple, elegant, and modular designs are easier to understand, test, debug, and maintain.
3. **3. Maintain the Vision:** A clear, unified architectural vision is essential. Without a unifying vision, a system degrades into a messy patchwork of conflicting designs.
4. **4. What You Produce, Others Will Consume:** Always design, code, and document with the realization that someone else will have to read, debug, and extend your software later.
5. **5. Be Open to the Future:** Design systems that are extensible, scalable, and adaptable. Never design software into a corner that impedes future operating system, database, or cloud migration.
6. **6. Plan Ahead for Reuse:** Reusable components dramatically reduce development cost, compress delivery schedules, and improve software reliability.
7. **7. Think!:** Placing clear, disciplined thought before taking action prevents expensive rework and structural blunders.

---

### Principles Guiding Generic Framework Activities (C-P-M-C-D)

> [!info] 📌 PYQ Insight — Generic Framework Practices (C-P-M-C-D Overview)
> **Examiner Angle:** Explain software engineering practices guiding generic framework activities (**Communication, Planning, Modeling, Construction, Deployment**).

#### 1. Communication Principles
> [!tip] 🎯 PYQ Insight — Question 7 (Repeated 3 Times) | W24 (22413) Q3(b), W23 (22413) Q3(b), S22 (22413) Q6(a) [4/6 Marks]
> **Examiner Angle:** Explain communication practices of software engineering.

- **Listen actively** and prepare before interacting with stakeholders.
- Appoint a **meeting facilitator** to lead discussions.
- Prefer **face-to-face communication** for maximum bandwidth.
- Take structured notes and foster **collaborative consensus**.
- Maintain focus and **draw pictures/sketches** when ambiguity arises.

#### 2. Planning Principles
> [!tip] 🎯 PYQ Insight — Question 6 (🌟 Highest Priority • Repeated 4 Times!) | W25 (315332) Q4(b), S25 (22413) Q3(b), S24 (22413) Q3(b), S22 (22413) Q1(b) [4 Marks]
> **Examiner Angle:** Explain any four principles of good planning in software engineering.

- Understand and define the exact **project scope** with stakeholders.
- Acknowledge that **planning is iterative** and accommodates changes.
- Estimate schedules and costs based on **verifiable historical metrics**.
- Factor **software risks** into realistic delivery schedules.
- Define explicit **quality criteria** and tracking milestones.

#### 3. Modeling Principles
- The primary goal is to **deliver working software**, not just create abstract models.
- **Travel light** — do not build more models than necessary.
- Build the **simplest model** that accurately captures data and behavior.
- Design models so they are **easy to modify** as requirements evolve.

#### 4. Construction Principles
- Understand the problem and **architectural design** before writing source code.
- Select an appropriate programming language and robust **development tools (IDEs)**.
- Write **self-documenting, clean code** that follows team coding standards.
- Enforce **automated unit testing** (TDD) alongside coding.

#### 5. Deployment Principles
- Manage **customer expectations** realistically prior to software handover.
- Assemble, package, and verify a complete **delivery bundle**.
- Establish an ongoing **customer support and maintenance regime**.
- Provide comprehensive **user documentation and operational manuals**.
- **Never deliver known critical defects** — fix critical bugs before shipment.

**Mnemonic:** **C-P-M-C-D** — *"Communication, Planning, Modeling, Construction, Deployment"*

---

## 1.4 Prescriptive process models: Waterfall model, incremental model, RAD model, prototyping model, spiral model

**Prescriptive process models** define a predetermined set of process elements and an orderly framework for software engineering activities.

> [!tip] 🎯 PYQ Insight — Question 5 (🌟 Highest Priority • Repeated 3 Times!) | W25 (315332) Q4(a), S25 (22413) Q4(a), W23 (22413) Q3(a) [4 Marks]
> **Examiner Angle:** Differentiate between Prescriptive Process Model and Agile Process Model.
> 
> [!danger] ⚠️ Syllabus Blindspots — High-Risk Untapped Models
> **Risk Level: High.** While Waterfall appeared frequently, **Incremental, RAD, Prototyping, and Spiral models** are core syllabus requirements. Be prepared to draw diagrams and explain phases for all four!

### 1. The Waterfall Model

> [!important] Definition: Waterfall Model
> The **Waterfall Model** (Linear Sequential Model) is a step-by-step development model where each phase must finish completely before the next phase begins. Phases follow a linear path: **Communication $\rightarrow$ Planning $\rightarrow$ Modeling $\rightarrow$ Construction $\rightarrow$ Deployment**.

> [!tip] 🎯 PYQ Insight — Question 3 (🌟 Highest Priority • Repeated 4 Times!) | W25 (315332) Q2(b), W24 (22413) Q3(a), S24 (22413) Q2(a), S22 (22413) Q2(a) [4 Marks]
> **Examiner Angle:** Explain Waterfall Model with a neat labelled diagram. State its advantages and limitations.

Also known as the **classic life cycle** or **linear sequential model**. It suggests a systematic, sequential approach to software development — each framework phase must complete and be reviewed before the next begins.

![The Waterfall Model](assets/waterfall-model.png)
*(Fig 2.3: The Waterfall Model — Classic Life Cycle / Linear Sequential Model)*

- **Phases:** **Communication $\rightarrow$ Planning $\rightarrow$ Modeling $\rightarrow$ Construction $\rightarrow$ Deployment**.
- **Key Advantages:** Simple to understand and implement; disciplined phase-wise milestones and deliverables.
- **Key Limitation:** Rigid (fixed) and inflexible; working software is delivered very late; cannot easily handle changes in requirements.

---

### 2. The Incremental Model

> [!important] Definition: Incremental Model
> The **Incremental Model** delivers software in small, usable parts called **increments**. The main working product is delivered early, and extra features are added step-by-step in later releases.

> [!danger] ⚠️ High-Risk Syllabus Blindspot: Incremental Model
> Delivers software in small, usable pieces called **increments** (parts). Each part is built one after another in steps to make a working part of the system.

![The Incremental Model](assets/incremental-model.png)
*(Fig 2.5: The Incremental Model — Step-by-Step Delivery of Increments)*

- **Core Advantage:** The **main working part** is given to the customer early. The customer can give feedback on it and that helps in making the next part.

---

### 3. The Prototyping Model

> [!important] Definition: Prototyping Model
> The **Prototyping Model** is a method where a quick sample model (a **prototype**) is built and demonstrated to users. It helps understand and clarify customer requirements when requirements are unclear or incomplete.

> [!danger] ⚠️ High-Risk Syllabus Blindspot: Prototyping Model
> Best used when customers define general objectives but have **unclear, ambiguous, or incomplete requirements**.

![The Prototyping Paradigm](assets/prototyping-model.png)
*(Fig 2.6: The Prototyping Paradigm — Quick Plan, Quick Design, Prototype Construction & Evaluation)*

- **Iterative Workflow:** **Quick Plan $\longrightarrow$ Quick Design $\longrightarrow$ Construct Prototype $\longrightarrow$ Customer Evaluation $\longrightarrow$ Refine Requirements**.
- **Key Risk:** The customer may mistake the temporary mock-up for the final robust software and demand immediate deployment.

---

### 4. RAD (Rapid Application Development) Model

> [!important] Definition: RAD Model
> The **RAD (Rapid Application Development) Model** is a fast development method that completes software in just **60 to 90 days**. It uses pre-built reusable components and multiple parallel teams working at the same time.

> [!danger] ⚠️ High-Risk Syllabus Blindspot: RAD Model
> An adaptation of the linear sequential model that emphasizes an extremely short development cycle (**60 to 90 days**) using a **component-based construction** approach.

![The RAD (Rapid Application Development) Model](assets/rad-model.png)
*(Fig 2.6: The RAD Model — Component-Based Construction with Multiple Parallel Teams in a 60–90 Day Cycle)*

- **Key Characteristics:** Employs multiple **parallel development teams** working simultaneously on modularized subsystems; heavily relies on reusable COTS (commercial off-the-shelf) components and 4GL tools.

---

### 5. The Spiral Model

> [!important] Definition: Spiral Model
> The **Spiral Model** is a risk-driven software development model designed by Barry Boehm. It works in repeated loops (spirals) through **4 phases** (Planning, Risk Analysis, Engineering, Evaluation) to detect and reduce risks early.

> [!danger] ⚠️ High-Risk Syllabus Blindspot: Spiral Model
> An **step-by-step (evolutionary) process that focuses on reducing risks**, developed by Barry Boehm. It combines the repeated testing of a sample (prototyping) with the organized control of the waterfall model.

![A Typical Spiral Model](assets/spiral-model.png)
*(Fig 2.7: A Typical Spiral Model — Evolutionary, Risk-Driven Process Generator)*

The Spiral model is organized into **4 core framework quadrants / sectors**:
1. **Planning:** Defining project objectives, identifying alternatives, and establishing project constraints.
2. **Risk Analysis (Core Differentiator):** Detailed technical and managerial risk evaluation; prototyping risky modules to eliminate uncertainty.
3. **Engineering:** Detailed design, source code construction, and verification testing of the release increment.
4. **Evaluation:** Customer evaluation of the delivered increment and formulation of corrective feedback.

---

### 5 Prescriptive Models — Comparison Table

| Model | Core Characteristics | Major Advantages | Major Disadvantages | Best Used When |
|-------|----------------------|------------------|---------------------|----------------|
| **Waterfall** | Linear, sequential, rigid. | Simple, easy to manage, clear documentation milestones. | Inflexible to change, working software delivered very late. | Requirements are **well understood and stable**. |
| **Incremental** | Staggered delivery of functional releases. | Delivers working software early, high adaptability to feedback. | Demands careful architectural planning and modular design. | **Core features needed quickly**; large projects. |
| **Prototyping** | Iterative creation of a mock-up. | Clarifies user requirements, high customer involvement. | Users may mistake prototype for final product; developer shortcuts. | Requirements are **unclear, ambiguous, or dynamic**. |
| **RAD** | Parallel teams, component reuse, 60–90 days. | Extremely rapid time-to-market. | Demands highly skilled developers; project must be modularizable. | Project is split into modules; **urgent 2–3 month deadline**. |
| **Spiral** | Evolutionary, risk-driven, 4 quadrants. | **Superior risk management**; accommodates changes easily. | Highly complex to manage; costly; relies heavily on risk expertise. | **Large, complex, mission-critical, high-risk projects**. |

#### Waterfall vs Incremental Comparison (MSBTE 4M)

| Waterfall Model | Incremental Model |
| :--- | :--- |
| 1. **All-at-once delivery:** Delivers the complete software only at the very end of the project. | 1. **Step-by-step delivery:** Delivers the software in smaller working parts (increments) over time. |
| 2. **Rigid:** Very difficult and expensive to change requirements in the middle of development. | 2. **Flexible:** Changes are easily added into subsequent increments/future releases. |
| 3. **Long wait time:** Customer cannot see or test the software until development finishes. | 3. **Early working software:** Main features are ready early so customers can start using them. |
| 4. **Higher risk:** If requirements are wrong at the start, fixing them at the end is very costly. | 4. **Lower risk:** Customer gives feedback on each release and guides development. |

#### Incremental vs Evolutionary Process Models (MSBTE 4M)

> [!tip] 🎯 PYQ Insight — VVI Q10 | K-Scheme Syllabus Alignment [4 Marks]
> **Examiner Angle:** Differentiate between Incremental Process Model and Evolutionary Process Model.

| Feature / Dimension | Incremental Process Model | Evolutionary Process Model (Spiral / Prototyping) |
| :--- | :--- | :--- |
| **1. Underlying Philosophy** | Linear progression delivering discrete, planned functional subsets of known scope. | Iterative evolution where system matures through successive loops as understanding deepens. |
| **2. Requirements State** | Requirements are **well-defined and known upfront**; system is partitioned into releases. | Requirements are **incomplete, vague, or rapidly changing** and emerge through use. |
| **3. Nature of Deliverables** | Each increment delivers a **fully tested, operational subset** of the finished product. | Early iterations produce exploratory prototypes or rough evolutionary versions. |
| **4. Risk Management** | Focuses on delivery sequencing; no explicit risk analysis quadrant in each cycle. | **Explicit risk analysis** is conducted at every iteration cycle (Boehm's Spiral). |
| **5. Change Handling** | Incorporates changes into subsequent planned increments. | Welcomes fundamental scope and architectural change in each spiral loop. |
| **6. Typical Examples** | Staged software releases (e.g., Release 1 = Core Word Processor, Release 2 = Spell Checker). | Barry Boehm's Spiral Model, Concurrent Development Model, WinWin Spiral. |

---

### Prescriptive Process Models vs Agile Process Models

> [!tip] 🎯 PYQ Insight — Question 5 (🌟 Highest Priority • Repeated 3 Times!) | W25 (315332) Q4(a), S25 (22413) Q4(a), W23 (22413) Q3(a) [4 Marks]
> **Examiner Angle:** Differentiate between Prescriptive Process Model and Agile Process Model (Any 4 to 6 points).

| Prescriptive Models (Waterfall, Spiral) | Agile Models (Scrum, XP) |
| :--- | :--- |
| 1. **Follows a strict plan:** Works in a fixed, step-by-step order from start to finish. | 1. **Flexible and adaptive:** Welcomes changes based on user feedback at any stage. |
| 2. **Fixed requirements:** Requirements must be completely frozen before coding starts. | 2. **Evolving requirements:** Requirements can change easily throughout the project. |
| 3. **Late delivery:** Working software is delivered only at the very end of the project. | 3. **Early and frequent delivery:** Working parts of software are released every 2 to 4 weeks. |
| 4. **Low customer involvement:** Customer is involved mainly at the start and at the end. | 4. **High customer involvement:** Customer or product owner works with the team every day. |
| 5. **Heavy documentation:** Focuses on detailed reports, plans, and sign-offs at every step. | 5. **Working code over paperwork:** Focuses on building working software rather than thick documents. |
| 6. **Fixed specialist roles:** Traditional team structure with separate analysts, coders, and testers. | 6. **Self-organizing teams:** Cross-functional teams work together using daily standup meetings. |

---

## 1.5 Agile software development: Agile process, and its importance, extreme programming, scrum

> [!important] Definition: Agile Software Development
> **Agile Development** is a flexible development approach that delivers working software in short cycles (2–4 weeks). It welcomes requirement changes and focuses on customer collaboration over heavy documentation.

> [!tip] 🎯 PYQ Insight — Question 9 | W24 (22413) Q4(a) [4 Marks]
> **Examiner Angle:** Explain the characteristics of Agile Software Development (and why it is important for modern software development).

**Agile software engineering** balances a flexible development philosophy with disciplined, time-boxed delivery guidelines:

```mermaid
flowchart TD
 A[Listen to Customer] --> B[Quick Design]
 B --> C[Code & Pair Program]
 C --> D[Continuous Automated Test]
 D --> A
```

### The Agile Manifesto

> [!important] 4 Core Values of the Agile Manifesto
> 1. **Individuals and interactions** over processes and tools.
> 2. **Working software** over comprehensive documentation.
> 3. **Customer collaboration** over contract negotiation.
> 4. **Responding to change** over following a plan.

#### Key Agile Principles & Characteristics
1. Satisfy the customer through **early and continuous delivery** of valuable software.
2. **Welcome changing requirements**, even late in development.
3. Deliver **working software frequently** (every 2–4 weeks).
4. Business stakeholders and developers must **work together daily** via **face-to-face conversation**.
5. **Working software** is the primary measure of project progress.
6. Teams maintain a **sustainable pace** and conduct regular **Sprint Retrospectives**.

---

### Extreme Programming (XP)

> [!important] Definition: Extreme Programming (XP)
> **Extreme Programming (XP)** is an agile method that improves software quality through short release cycles and disciplined practices like **pair programming**, **test-driven development (TDD)**, and **continuous refactoring**.

> [!tip] 🎯 PYQ Insight — Question 8 (🌟 Highest Priority • Repeated 2 Times!) | S26 (315332) Q4(a), W23 (22413) Q4(a) [4 Marks]
> **Examiner Angle:** Describe Extreme Programming (XP) with a proper diagram. Explain core engineering practices.

**Extreme Programming (XP)** is the most widely used **agile methodology**, emphasizing **customer satisfaction, small releases, test-driven development (TDD), and rigorous codecraft**.

![The Extreme Programming (XP) Process](assets/extreme-programming-xp.png)
*(Fig 3.2: The Extreme Programming (XP) Process — Planning, Design, Coding, Testing)*

#### XP 12 Core Practices

| Practice | Description & Engineering Rule |
|:---|:---|
| **1. The Planning Game** | Customers create User Stories; developers estimate effort and schedule releases. |
| **2. Small Releases** | Deliver small, working releases frequently into production (1–2 weeks). |
| **3. System Metaphor** | Establish a shared, intuitive story/vision describing how the entire system works. |
| **4. Simple Design** | Design strictly for current stories; avoid anticipatory over-engineering (KISS). |
| **5. Testing (TDD)** | **Test-Driven Development**: Automated unit tests are written *before* source code. |
| **6. Refactoring** | Continuously improve code internal structure without altering external behavior. |
| **7. Pair Programming** | **Two programmers at one workstation**: Driver writes code, Navigator reviews logic real-time. |
| **8. Collective Code Ownership** | Any programmer can change or refactor any line of code anywhere in the project. |
| **9. Continuous Integration** | Code is merged, compiled, and regression-tested multiple times every single day. |
| **10. 40-Hour Week** | Work at a sustainable pace; avoid chronic developer overtime and burnout. |
| **11. On-Site Customer** | A real customer or product proxy sits with the development team continuously. |
| **12. Coding Standards** | All developers follow identical formatting, naming, and architectural conventions. |

---

### Scrum

> [!important] Definition: Scrum
> **Scrum** is an agile framework where small, self-organizing teams deliver working software in short, fixed time periods called **Sprints** (usually 2 to 4 weeks) using daily standup meetings.

> [!tip] 🎯 PYQ Insight — Question 10 | S26 (315332) Q1(f) [2/4 Marks]
> **Examiner Angle:** Explain the importance and features of Scrum (roles, artifacts, sprint ceremonies).

**Scrum** is an agile project management framework emphasizing **self-organizing teams, iterative Sprints (2–4 weeks), and empirical process control (transparency, inspection, adaptation)**.

![Scrum Framework](assets/scrum-process-flow.png)
*(Fig 3.4: The Scrum Framework — Backlog, Sprint, Daily Scrum, Working Product Increment)*

#### Scrum 3-3-4 Structure (3 Roles, 3 Artifacts, 4 Events)

##### 1. Scrum 3 Core Roles
| Role | Primary Responsibilities |
|:---|:---|
| **Product Owner (PO)** | Represents customer and business interests; owns and prioritizes the Product Backlog. |
| **Scrum Master (SM)** | Servant leader and agile coach; removes impediments; ensures Scrum rules are followed. |
| **Development Team** | Cross-functional, self-organizing group of 5–9 engineers who build and test the increment. |

##### 2. Scrum 3 Core Artifacts
| Artifact | Description |
|:---|:---|
| **Product Backlog** | A dynamic, prioritized master list of all features, enhancements, and bug fixes for the product. |
| **Sprint Backlog** | The subset of Product Backlog items chosen for the current Sprint, plus its delivery plan. |
| **Increment** | The sum of all completed, "Done", and potentially shippable work items produced during a Sprint. |

##### 3. Scrum 4 Core Events (Ceremonies)
| Event | Duration / Timing | Purpose |
|:---|:---:|:---|
| **Sprint** | 2–4 Weeks (Time-boxed) | The fundamental iteration container during which a shippable increment is created. |
| **Daily Scrum** | 15 Minutes (Daily) | Fast stand-up meeting to sync work: *What did I do? What will I do? Any blockers?* |
| **Sprint Review** | End of Sprint | Live demo of the working Increment to stakeholders; backlog is adapted based on feedback. |
| **Sprint Retrospective** | After Sprint Review | Internal team meeting to inspect performance and identify process improvements for next Sprint. |

---

## 1.6 Selection criteria for software process model

> [!tip] 🎯 PYQ Insight — Question 14 | S22 (22413) Q1(f) [2/4 Marks]
> **Examiner Angle:** State the selection criteria for a Software Process Model (factors considered to choose a suitable SDLC model).

Choosing the right process model depends on **project characteristics, requirement stability, team capability, and customer involvement**:

```mermaid
flowchart TD
 A[Are Requirements Clear & Stable?]
 A -- Yes --> B["**Waterfall Model**"]
 A -- No --> C[Are Core Features Needed Urgently?]
 C -- Yes --> D["**Incremental / RAD Model**"]
 C -- No --> E[Is the Project High Risk / Complex?]
 E -- Yes --> F["**Spiral Model**"]
 E -- No --> G[Is it highly visual / UI dependent?]
 G -- Yes --> H["**Prototyping Model**"]
 G -- No --> I["**Agile Scrum / XP**"]
```

#### Process Model Selection Decision Matrix

| Project Characteristic | Recommended Model | Architectural Rationale |
|:---|:---:|:---|
| **Requirements are well-defined and stable** | **Waterfall** | Linear, predictable lifecycle with minimal risk of mid-flight scope churn. |
| **Requirements are fuzzy, unclear, or dynamic** | **Prototyping** | Building a visual mock-up clarifies implicit customer expectations early. |
| **Urgent market deadline (60–90 days)** | **RAD** | Modularized component-based construction across parallel teams enables rapid delivery. |
| **Core features needed early; full system later** | **Incremental** | Working subset reaches users quickly, providing cash-flow and operational value. |
| **High technical complexity and significant risks** | **Spiral** | Built-in risk analysis quadrants eliminate technical uncertainties iteratively. |
| **Rapidly evolving business logic with close client contact** | **Agile (Scrum / XP)** | Time-boxed 2–4 week Sprints welcome evolving requirements and deliver continuous value. |

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- ➡️ **Next Unit:** [[Software Engineering and Testing/Unit 2 - Software Requirement, Modeling and Design|Unit 2: Software Requirement, Modeling and Design]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
- 📊 **PYQ Audit:** [[Software Engineering and Testing/SET - PYQ & Current Syllabus Audit|SET PYQ & Syllabus Audit]]
