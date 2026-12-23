---
title: "Software Engineering and Testing (315332) — PYQ & Current Syllabus Audit"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
total_marks: 70
tags:
 - msbte
 - pyq-audit
 - software-engineering
 - software-testing
 - 5th-sem
 - diploma
 - high-yield
---

# 🎯 Software Engineering and Testing (315332) — PYQ & Current Syllabus Audit

> [!abstract] Course Details & Ground Truth
> - **Course:** Software Engineering and Testing (SET)
> - **Course Code:** `315332` | **Semester:** Fifth | **Scheme:** K Scheme
> - **Connected Vault Units:**
> - [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC (Overview & Strategy)]]
> - [[Unit 1 - Basics of Software Engineering|Unit I: Basics of Software Engineering (12M)]]
> - [[Unit 2 - Software Requirement, Modeling and Design|Unit II: Software Requirement, Modeling and Design (16M)]]
> - [[Unit 3 - Software Project Management|Unit III: Software Project Management (16M)]]
> - [[Unit 4 - Basics of Software Testing|Unit IV: Basics of Software Testing (14M)]]
> - [[Unit 5 - Test and Defect Management|Unit V: Test and Defect Management (12M)]]
> - [[MSBTE Formula & Numerical Problem Solver|MSBTE Formula & Numerical Problem Solver]]
> - [[MSBTE Important Question Bank & Model Answers|MSBTE Important Question Bank & Model Answers]]

---

## 📌 Audit Basis and Methodology

I compared the current official syllabus against both supplied board question papers:
* **Current Official Syllabus:** Software Engineering and Testing, Course Code `315332` (K-Scheme).
* **PYQ 1:** **W25 SET Question Paper** (Winter Examination).
* **PYQ 2:** **S26 SET Question Paper** (Summer Examination).

> [!important] Core Revision Principle
> The current syllabus is the ground truth. A topic is considered **high-yield** when it appears repeatedly in the PYQs and/or belongs to a unit with significant official assessment weightage.

### Official Theory Assessment Weightage

| Unit | Unit Name | Official Marks | Weightage | Priority Level |
| :--- | :--- | :---: | :---: | :---: |
| **[[Unit 1 - Basics of Software Engineering\|Unit I]]** | Basics of Software Engineering | 12 | 17.14% | Foundational |
| **[[Unit 2 - Software Requirement, Modeling and Design\|Unit II]]** | Software Requirement, Modeling and Design | 16 | 22.86% | **Highest Priority (Tier 1 Core)** |
| **[[Unit 3 - Software Project Management\|Unit III]]** | Software Project Management | 16 | 22.86% | **Highest Priority (Tier 1 Core)** |
| **[[Unit 4 - Basics of Software Testing\|Unit IV]]** | Basics of Software Testing | 14 | 20.00% | **High Priority (Testing Core)** |
| **[[Unit 5 - Test and Defect Management\|Unit V]]** | Test and Defect Management | 12 | 17.14% | High Scoring |
| **TOTAL** | **Full Theory Paper** | **70** | **100%** | |

> [!tip] Strategic Insight
> **Units II and III have the highest official weightage (32 Marks = 45.72%)**, followed by **Unit IV (14 Marks = 20%)**. Therefore, they deserve substantial revision time even when some individual subtopics have appeared only once.
>
> **How frequency is counted:** Each sub-question is counted once. When a similar topic appears in two different questions, both appearances are counted. Frequency is evidence of past examination emphasis, not a guarantee of future questions.

---

# Section 1: Strict Syllabus Audit & Purged Out-of-Syllabus Topics Log

## 1.1 Out-of-Syllabus / Legacy Topics Purged from Core Notes

To maintain **100% strict adherence** to the official MSBTE K-Scheme syllabus (Course Code: 315332), all topics originating from older diploma schemes (such as the legacy I-Scheme subject 22518 "Software Testing") or unprescribed past-paper anomalies have been **strictly purged and removed from the core unit notes**:

| Exam Paper / Year / Source | Question Snippet | Identified Out-of-Syllabus Topic | Syllabus Status & Strict Enforcement Action |
| :--- | :--- | :--- | :--- |
| **W25 / S24 (VVI Q5)** | **Q3(a):** Adaptive Software Development (ASD) w.r.t. Speculation, Collaboration, Learning | Adaptive Software Development (ASD) | **Purged from Unit 1.** Current Unit I §1.5 explicitly prescribes: *Agile process and its importance, Extreme Programming (XP), Scrum*. ASD is an unprescribed legacy model. |
| **W25 (VVI Q24)** | **Q4(b):** Four principles of good planning | Planning principles misclassified under Unit 3 | **Relocated to Unit 1 §1.3.2.** In some legacy question banks, planning principles were erroneously mapped to Unit 3 (Project Planning). In the official K-Scheme 315332 curriculum, *Planning Practices* is explicitly prescribed under **Unit I §1.3 (Software Engineering Practices)**, and appeared in W25 Q4(b), S25 (22413) Q3(b), S24 (22413) Q3(b), and S22 (22413) Q1(b). |
| **Paper 22518 (VVI Q25)** | Need of software metrics & Product metrics placed in Unit 3 | Cross-unit duplicate metrics | **Purged from Unit 3.** Sizing metrics in Unit III §3.2 are strictly *LOC and Function Points (FP)*. General Software Metrics & Product vs Process Metrics belong strictly to Unit V §5.6. |
| **Paper 22518 (VVI Q38)** | Skills required for a good software tester | Skills of tester | **Purged from Unit 4.** Unit IV §4.1 is strictly: *Software testing, objective of testing, software testing life cycle (STLC)*. |
| **Paper 22518 (VVI Q34)** | Performance, Load, and Stress Testing (Non-functional testing) | Non-functional testing types | **Purged from Unit 4.** Unit IV §4.7 strictly covers the 4 structural testing levels: *Unit testing, integration testing, system testing, acceptance testing*. |
| **Paper 22518 (VVI Q36)** | Client-Server testing with shared network printer example | Specialized network testing | **Purged from Unit 4.** Belongs to legacy 22518 syllabus; not prescribed under K-Scheme 315332 Unit IV. |
| **Paper 22518 (VVI Q37)** | GUI Testing with Student registration example | GUI testing as a separate section | **Purged from Unit 4.** Belongs to legacy 22518; not in 315332 Unit IV. |
| **Paper 22518 (VVI Q40)** | Regression testing & triggers | Regression testing | **Purged from Unit 4.** Legacy 22518 topic; 315332 Unit IV §4.7 strictly covers Unit, Integration, System, and Acceptance testing. |
| **W25 / Paper 22518 (QB B20)** | **Q4(e):** Test Strategy vs Test Plan | Test Strategy as separate document | **Purged from Unit 5.** Unit V §5.1 explicitly prescribes: *Test planning: Preparing a test plan (IEEE 829)*, without requiring a separate test strategy comparison. |
| **Paper 22518 (VVI Q49)** | Entry and Exit criteria placed in Unit 5 | Duplicate entry/exit criteria | **Purged from Unit 5.** Entry and exit criteria belongs strictly to Unit IV §4.3: *when to start and stop testing*. |
| **Paper 22518 (VVI Q42)** | Defect Management Process (DMP 5 stages) | Formal DMP framework | **Purged from Unit 5.** Unit V §5.4 is strictly: *Definition and types of defect, defect life cycle, defect template*. DMP was an older 22518 chapter topic. |
| **Paper 22518 (VVI Q46, Q51)** | Selecting testing tool & Static vs Dynamic testing tools | Tool selection factors & static/dynamic tools in Unit 5 | **Purged from Unit 5.** Unit V §5.5 is strictly: *Comparison of manual testing and automation testing*. Static and dynamic testing belongs to Unit IV §4.5. |

---

### 1.2 Important Topics You Should NOT Exclude

Some topics might look like additional or old textbook material, but they are explicitly present in the current syllabus.

| Topic | Current Syllabus Coverage | Decision |
| :--- | :--- | :--- |
| **Waterfall Model** | Unit I – Prescriptive Process Models | **Study** |
| **Extreme Programming (XP)** | Unit I – Agile Software Development | **Study** |
| **Scrum** | Unit I – Agile Software Development | **Study** |
| **CMMI** | Unit IV – Quality Evaluation Standards | **Study** |
| **Six Sigma** | Unit IV – Quality Evaluation Standards | **Study** |
| **Verification and Validation (V&V)** | Unit IV – Quality Assurance and Quality Control | **Study** |
| **Software Layered Technology** | Unit I – Basics of Software Engineering | **Study** |
| **Test Summary Report (TSR)** | Unit V – Test Reporting | **Study** |

These subjects are directly supported by the official syllabus and have also appeared in the supplied papers.

> [!note] Final Decision on Exclusions
> There are no substantial obsolete technologies or major outdated syllabus units that need to be removed. The three entries above are specific details that are not explicitly prescribed, rather than proof that their broader subject areas are irrelevant.

---

# Section 2: High-Yield Topic Matrix (Current Syllabus Only)

## 2.1 Past Paper Distribution by Unit

After filtering the questions against the official syllabus, the distribution is:

| Unit | W25 Valid Questions | S26 Valid Questions | Combined Frequency | Weightage |
| :--- | :---: | :---: | :---: | :---: |
| **Unit I: Basics of SE** | 5 | 5 | **10** | 12 Marks |
| **Unit II: RE, Modeling & Design** | 4 | 6 | **10** | 16 Marks |
| **Unit III: Project Management** | 6 | 5 | **11** | 16 Marks |
| **Unit IV: Testing Basics** | 6 | 6 | **12** | 14 Marks |
| **Unit V: Test & Defect Mgmt** | 2 | 4 | **6** | 12 Marks |
| **TOTAL** | **23** | **26** | **49** | **70 Marks** |

*Three W25 sub-questions containing unlisted or only partially aligned details have been excluded from this frequency calculation.*

> [!important] Key Observation
> **Unit IV had the highest combined frequency (12 appearances)**, followed by **Unit III (11 appearances)**. However, **Unit II and Unit III carry the highest official weightage (16 Marks each)**, so both must remain major revision priorities.

---

## 2.2 Tier 1 — Must Master (Repeated Across Both Papers)

These topics have repeated across the supplied papers or have particularly strong examination value.

| Priority Tier | Unit / Chapter | High-Yield Subtopic | PYQ Frequency | Question Type | Primary Anchor File |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Tier 1** | **Unit III – 3.3** | **COCOMO Model: Effort & Dev Time** | **2 – Both papers** | Numerical | [[Unit 3 - Software Project Management#3.3 Project cost estimation using COCOMO (Constructive Cost Model), COCOMO II\|Unit 3 §3.3]] |
| **Tier 1** | **Unit III – 3.2** | **Software Size Estimation: LoC and Function Points** | **2 – Both papers** | Theory / Numerical | [[Unit 3 - Software Project Management#3.2 Metrics for size estimation: Line of code (LoC), function points(FP)\|Unit 3 §3.2]] |
| **Tier 1** | **Unit II – 2.1** | **Requirement Engineering & Module Requirements** | **3 – Both papers** | Theory / Scenario-based | [[Unit 2 - Software Requirement, Modeling and Design#2.1 Requirement engineering: Requirement engineering task, types of requirement, developing use-case\|Unit 2 §2.1]] |
| **Tier 1** | **Unit II – 2.2** | **Need and Importance of SRS** | **2 – Both papers** | Theory | [[Unit 2 - Software Requirement, Modeling and Design#2.2 SRS (Software Requirements Specifications): Need of SRS, format and it's characteristics\|Unit 2 §2.2]] |
| **Tier 1** | **Unit II – 2.1** | **Use Case Diagram** | **2 – Both papers** | Diagram / Scenario-based | [[Unit 2 - Software Requirement, Modeling and Design#Use Case Modeling\|Unit 2 §2.1 (Use Case)]] |
| **Tier 1** | **Unit III – 3.4** | **Risk Types and Classification** | **2 – Both papers** | Theory | [[Unit 3 - Software Project Management#3.4 Define risk, types of risk, RMMM strategy\|Unit 3 §3.4]] |
| **Tier 1** | **Unit III – 3.6** | **Timeline Chart / Gantt Chart** | **2 – Both papers** | Diagram / Application | [[Unit 3 - Software Project Management#3.6 Project tracking: Timeline charts, Gantt charts\|Unit 3 §3.6]] |
| **Tier 1** | **Unit IV – 4.3** | **Test Case Preparation** | **2 – S26 paper** | Practical / Scenario-based | [[Unit 4 - Basics of Software Testing#4.3 Test case, when to start and stop testing\|Unit 4 §4.3]] |
| **Tier 1** | **Unit IV – 4.4** | **Quality Assurance and Quality Control (QA vs QC)** | **2 – W25 paper** | Theory / Difference | [[Unit 4 - Basics of Software Testing#4.4 Quality assurance, quality control and verification - validation, Quality evaluation standards: Six sigma, CMMI levels\|Unit 4 §4.4]] |
| **Tier 1** | **Unit IV – 4.4** | **Six Sigma: DMAIC and DMADV** | **2 – Both papers** | Theory / Steps | [[Unit 4 - Basics of Software Testing#Quality Evaluation Standards: Six Sigma\|Unit 4 §4.4 (Six Sigma)]] |
| **Tier 1** | **Unit I – 1.2** | **Software Engineering Layered Technology** | **2 – Both papers** | Diagram / Theory | [[Unit 1 - Basics of Software Engineering#Software Engineering as a Layered Technology\|Unit 1 §1.1 / §1.2]] |

### What makes these Tier 1?
* **COCOMO and estimation:** Both papers contain direct questions on estimation. COCOMO is especially important because it can generate numerical questions with multiple sub-parts (Effort, TDEV, Staffing $N$, Productivity, and Total Cost).
* **Requirements and SRS:** Requirements-related questions appear in both papers, including scenario-based module requirements (e.g. Hospital/Library/Banking).
* **Use Case Diagrams:** The same diagram-based question pattern appears in both papers, with different systems (Hotel Management vs Library System).
* **Testing:** Test cases (Login window, Bus ticket booking), QA/QC, and Six Sigma have strong representation.
* **Project management:** Risk classification, size estimation (LOC vs FP), and timeline preparation have appeared repeatedly.

---

## 2.3 Tier 2 — Moderate Priority

These topics appeared in the papers but generally had fewer direct appearances. They are still important because they form part of the official syllabus.

| Priority Tier | Unit / Chapter | High-Yield Subtopic | PYQ Frequency | Question Type |
| :--- | :--- | :--- | :---: | :--- |
| **Tier 2** | Unit I – 1.4, 1.5 | Waterfall, Agile, XP and Scrum | 4 combined appearances | Theory / Diagram |
| **Tier 2** | Unit I – 1.2 | Software Process Framework Activities (5 activities) | 1 | Diagram / Theory |
| **Tier 2** | Unit I – 1.3 | Core Principles of Software Engineering (Hooker's 7) | 1 | Theory |
| **Tier 2** | Unit II – 2.5 | Data Flow Diagram (DFD: Level 0, Level 1) | 1 | Diagram |
| **Tier 2** | Unit II – 2.3 | Translation of Requirement Model into Design Model | 1 | Diagram / Theory |
| **Tier 2** | Unit II – 2.4 | Abstraction and Information Hiding | 1 | Definition |
| **Tier 2** | Unit III – 3.1 | Four P's of Management Spectrum (People, Product, Process, Project) | 1 | Theory |
| **Tier 2** | Unit III – 3.5 | Basic Principles of Project Scheduling (7 principles) | 1 | Theory |
| **Tier 2** | Unit IV – 4.1 | Software Testing Life Cycle (STLC - 6 phases) | 1 | Theory / Steps |
| **Tier 2** | Unit IV – 4.4 | Verification and Validation (V&V) | 1 | Difference |
| **Tier 2** | Unit IV – 4.4 | CMMI (5 Maturity Levels) | 1 | Theory / Diagram |
| **Tier 2** | Unit IV – 4.5 | Static and Dynamic Testing | 1 | Difference |
| **Tier 2** | Unit IV – 4.7 | System Testing | 1 | Definition |
| **Tier 2** | Unit V – 5.4 | Defect Life Cycle and Defect Reporting | 2 related appearances | Diagram / Practical |
| **Tier 2** | Unit V – 5.1 | Test Plan and Its Benefits (IEEE 829) | 1 | Theory |
| **Tier 2** | Unit V – 5.3 | Test Summary Report (TSR) | 1 | Theory |
| **Tier 2** | Unit V – 5.2 | Test Management and Infrastructure (4 environments) | 1 | Theory |
| **Tier 2** | Unit V – 5.6 | Metrics and Measurement (Product vs Process) | 1 | Theory |

---

## 2.4 Tier 3 — Low / Rare Priority

These topics have appeared less frequently or only as short-answer questions.

| Priority Tier | Unit / Chapter | High-Yield Subtopic | PYQ Frequency | Question Type |
| :--- | :--- | :--- | :---: | :--- |
| **Tier 3** | Unit I – 1.1 | Definition of Software Engineering (IEEE) | 1 | Definition |
| **Tier 3** | Unit I – 1.1 | Types of Software (8 types) | 1 | Short Theory |
| **Tier 3** | Unit I – 1.3 | Software Engineering Practice Principles (C-P-M-C-D) | 1 | Theory |
| **Tier 3** | Unit I – 1.4 | Waterfall Model | 1 | Diagram / Theory |
| **Tier 3** | Unit II – 2.1 | Requirement Analysis | 1 | Definition |
| **Tier 3** | Unit III – 3.1 | Project Planning Objective | 1 | Short Theory |
| **Tier 3** | Unit IV – 4.2 | Defect Terminology (Error vs Fault vs Bug vs Failure) | 1 | Definition |
| **Tier 3** | Unit IV – 4.4 | CMMI Features and Levels | 1 | Theory |
| **Tier 3** | Unit IV – 4.1 | Objective of Software Testing | 0 | Theory |

> [!warning] Tier 3 Guidance
> **Tier 3 does not mean skip.** It means these topics have comparatively weak PYQ evidence in the two supplied papers. They remain part of the current syllabus and can easily be asked as 2-mark definitions.

---

# Section 3: Core Recurring Question Archetypes

This section explains how the examiner tends to frame the recurring topics and what you should prepare to secure full marks.

```mermaid
graph TD
 A[Core Recurring Archetypes] --> B[1. COCOMO Model]
 A --> C[2. Software Size Estimation]
 A --> D[3. RE & SRS Formulation]
 A --> E[4. Use Case Diagram Modeling]
 A --> F[5. Test Case Preparation]
 A --> G[6. Layered Technology]
 A --> H[7. QA/QC & Six Sigma]
 A --> I[8. Timeline & Gantt Charts]
```

### 1. COCOMO Model
* **Examiner Angle:**
 * Given project size in KLOC.
 * Given project mode: **Organic**, **Semi-detached**, or **Embedded**.
 * Calculate effort ($E$) and development time ($TDEV$).
 * May additionally ask for average staff size ($N = E/TDEV$) and productivity ($P = \text{KLOC}/E$).
* **Must-Know Items:**
 * Definition and purpose of COCOMO (Barry Boehm).
 * Three development modes: Organic ($a=2.4, b=1.05$), Semi-detached ($a=3.0, b=1.12$), Embedded ($a=3.6, b=1.20$).
 * Effort equation: $E = a (\text{KLOC})^b$ in Person-Months.
 * Development time equation: $TDEV = c (E)^d$ in Months ($c=2.5$ for all modes).
 * Average staff size: $N = E / TDEV$ persons.
 * Productivity: $P = \frac{\text{LOC}}{E}$ or $\frac{\text{KLOC}}{E}$.
* **PYQ Evidence:** **S26 Q5(b)** and **W25 Q6(a)**. (The W25 question also included average staff size and productivity).

### 2. Software Size Estimation
* **Examiner Angle:**
 * State different software size estimation techniques.
 * Explain any one technique (LOC or FP).
 * May ask about estimating a software project's size or comparing LOC vs FP.
* **Must-Know Items:**
 * Lines of Code (LOC) direct metrics vs Function Point (FP) indirect metrics.
 * 5 FP Information Domain values: **EI, EO, EQ, ILF, EIF**.
 * Complexity weighting (Low, Average, High) and $14$ General System Characteristics ($\text{TDI} = \sum F_i$).
 * Formulas: $\text{VAF} = 0.65 + 0.01 \times \text{TDI}$; $\text{FP} = \text{UFP} \times \text{VAF}$.
 * Advantages and limitations of LOC and FP.
* **PYQ Evidence:** **S26 Q6(a)** and **W25 Q2(d)**.

### 3. Requirement Engineering and SRS
* **Examiner Angle:**
 * Explain the need for SRS.
 * Identify functional and non-functional requirements for modules of a given software application.
 * Ask about requirement analysis tasks (7 tasks).
 * Present a real-world system (e.g. Hospital/Library/Banking) and request its requirements.
* **Must-Know Items:**
 * Definition of requirement engineering.
 * 7 tasks: Inception, Elicitation, Elaboration, Negotiation, Specification, Validation, Management.
 * Functional requirements (what system does) vs Non-functional requirements (quality attributes).
 * Need and importance of SRS (contract, baseline, estimation, reduction of rework).
 * Format (IEEE Std 830-1998) and 8 characteristics of a good SRS.
* **PYQ Evidence:** Both papers include SRS-related questions and module-based requirement questions.

### 4. Use Case Diagram
* **Examiner Angle:**
 * Given a system such as a **Library Management System** or **Hotel Management System**.
 * Draw a use case diagram.
 * Specify a minimum number of actors and use cases.
* **Must-Know Items:**
 * Actor (stick figure).
 * Use case (ellipse).
 * System boundary (rectangle).
 * Relationships: Association (solid line), `<<include>>` (mandatory, dashed arrow), `<<extend>>` (optional/conditional, dashed arrow).
 * Correct diagram notation and ability to identify actors and use cases from a problem statement.
* **PYQ Evidence:** **S26 Q3(b)** asks for a Hotel Management System; **W25 Q3(b)** asks for a Library system.

### 5. Test Case Preparation
* **Examiner Angle:**
 * Given a **login window**, **railway reservation system**, or **bus seat booking system**.
 * Write valid test cases.
 * Test normal (positive) and abnormal (negative) conditions.
 * Specify expected results and test data.
* **Must-Know Items:**
 * Test Case ID, Test Scenario, Preconditions, Test Steps, Test Data, Expected Result, Actual Result, Pass/Fail status.
 * Positive test cases (valid inputs) and negative test cases (invalid/blank inputs, boundary values).
* **PYQ Evidence:** **S26 Q3(c)** asks for test cases for a railway reservation login window; **Q6(c)** asks for bus seat booking test cases.

### 6. Software Engineering Layered Technology
* **Examiner Angle:**
 * Explain software engineering as a layered technology approach.
 * Draw a suitable diagram.
 * Describe the different layers in sequence.
* **Must-Know Items:**
 * Bedrock: **A Quality Focus** (TQM, Six Sigma, continuous improvement).
 * Foundation: **Process** (glue holding layers, generic framework activities).
 * Technical How-To: **Methods** (requirements, design modeling, coding, testing).
 * Automated Support: **Tools** (CASE tools, IDEs, tracking systems).
* **PYQ Evidence:** **S26 Q3(a)** and **W25 Q2(a)**.

### 7. Quality Assurance, Quality Control and Six Sigma
* **Examiner Angle:**
 * Define QA and QC.
 * Differentiate QA and QC (Process-oriented vs Product-oriented).
 * Explain Six Sigma and its statistical target (3.4 DPMO).
 * State the phases of **DMAIC** (Define, Measure, Analyze, Improve, Control) and **DMADV** (Define, Measure, Analyze, Design, Verify).
* **Must-Know Items:**
 * Meaning of QA (preventive) and QC (detective).
 * Differences between QA and QC table.
 * Six Sigma definition ($3.4$ defects per million opportunities).
 * DMAIC phases (for existing broken processes).
 * DMADV phases (for developing new defect-free processes/products).
* **PYQ Evidence:** QA/QC appears twice in W25. Six Sigma appears in both papers.

### 8. Timeline and Gantt Chart
* **Examiner Angle:**
 * Given a project and a specified duration (e.g. 15 days or 5 weeks).
 * Prepare a timeline chart / Gantt chart.
 * Consider working days per week.
 * Include the phases of the Software Development Life Cycle (Requirements, Design, Coding, Testing, Deployment).
* **Must-Know Items:**
 * Project phases and activity breakdown.
 * Activity sequence and dependencies.
 * Start and end dates.
 * Bar chart / tabular representation of timeline.
 * Correct time and resource distribution.
* **PYQ Evidence:** **S26 Q2(b)** asks for a 15-day chart; **W25 Q5(b)** asks for a Library Management System timeline.

---

# Section 4: Untapped / Blindspot Syllabus Topics

These are topics explicitly present in the current syllabus but absent or underrepresented in the two PYQs.

> [!danger] High Examination Risk Alert
> These are not outdated topics — they are **current syllabus topics that the two supplied papers did not test sufficiently**. The examiner frequently targets untouched areas to create fresh question papers!

## Unit I — Basics of Software Engineering

| Topic | Risk Level | Action Note & What to Prepare |
| :--- | :---: | :--- |
| **Incremental Model** | **High** | Learn its working, phases, diagram, and advantages over Waterfall. |
| **RAD Model** | **High** | Prepare definition, 60–90 day cycle, component-based construction, parallel teams, and diagram. |
| **Prototyping Model** | **High** | Understand prototype development workflow (Quick Plan, Quick Design, Build, Evaluate) and when to use. |
| **Spiral Model** | **High** | Study its 4 quadrants (Planning, Risk Analysis, Engineering, Evaluation), risk-driven nature, and diagram. |
| **Process Model Selection Criteria** | **Medium** | Prepare decision factors: project size, risk, requirement volatility, customer involvement. |
| **Agile Process and Its Importance** | **Medium** | Understand 4 Agile values, 12 principles, and why Agile is preferred in dynamic markets. |
| **Scrum in Detail** | **Medium** | Go beyond definition: study 3 Roles (PO, SM, Dev), 3 Artifacts, and 4 Events/Ceremonies. |
| **Generic Process Framework & Umbrella Activities** | **Medium** | Memorise 5 framework activities (C-P-M-C-D) and 8 umbrella activities (SCM, SQA, Risk Mgmt, etc.). |
| **SE Core Practices** | **Medium** | Prepare brief explanation of Communication, Planning, Modeling, Construction, and Deployment practices. |

## Unit II — Software Requirement, Modeling and Design

| Topic | Risk Level | Action Note & What to Prepare |
| :--- | :---: | :--- |
| **Types of Requirements** | **High** | Prepare Functional vs Non-Functional requirements with concrete real-world examples. |
| **Requirement Engineering Tasks** | **High** | Learn the 7 tasks in sequence: Inception, Elicitation, Elaboration, Negotiation, Specification, Validation, Management. |
| **SRS Format (IEEE Std 830-1998)** | **High** | Prepare the standard 3-section structure and contents of an SRS document. |
| **Characteristics of Good SRS** | **High** | Learn the 8 quality attributes: Correct, Unambiguous, Complete, Consistent, Ranked, Verifiable, Modifiable, Traceable. |
| **Design Patterns** | **Medium** | Understand purpose and categories: Creational (Singleton, Factory), Structural (Adapter), Behavioral (Observer), Architectural (MVC). |
| **Modularity, Cohesion & Coupling** | **Medium** | Prepare definition, 7 Cohesion types (Coincidental to Functional), 6 Coupling types (Content to Data). |
| **Concurrency** | **Medium** | Understand simultaneous task execution, race conditions, synchronization mechanisms. |
| **Design Verification** | **Medium** | Learn its two checks before coding: conformance to SRS (reviews/RTM) and internal consistency/completeness of the design. |
| **Design Aesthetics** | **Low** | Prepare software design aesthetics (Fairley): simplicity, elegance, clarity, structural consistency, and avoiding unnecessary complexity. |
| **Structured Flowcharts** | **Medium** | Learn standard symbols and represent sequence, selection (`if-else`), and iteration (`while/for`). |

## Unit III — Software Project Management

| Topic | Risk Level | Action Note & What to Prepare |
| :--- | :---: | :--- |
| **COCOMO II** | **High** | Study its 3 stages: Application Composition, Early Design, and Post-Architecture models vs Basic COCOMO. |
| **Function Point Estimation in Detail** | **High** | Learn components (EI, EO, EQ, ILF, EIF), 14 GSC factors, and solve full numericals. |
| **RMMM Strategy** | **High** | Prepare Risk Mitigation (proactive), Risk Monitoring (tracking triggers), and Risk Management (reactive contingency). |
| **CPM (Critical Path Method)** | **High** | Practise network diagrams, Forward Pass ($ES, EF$), Backward Pass ($LS, LF$), Slack, and Critical Path calculation. |
| **PERT** | **High** | Study 3-time estimates ($t_o, t_m, t_p$), Expected Time ($t_e$), Standard Deviation ($\sigma$), and Variance ($\sigma^2$). |
| **Risk Management Plan** | **Medium** | Understand how software risks are identified, prioritized (Risk Table), and tracked via Risk Exposure ($RE = P \times C$). |
| **Project Scheduling Techniques** | **Medium** | Connect 7 scheduling principles with CPM task networks and milestone tracking. |

## Unit IV — Basics of Software Testing

| Topic | Risk Level | Action Note & What to Prepare |
| :--- | :---: | :--- |
| **Failure, Fault, Error & Bug Differences** | **High** | Prepare clear definitions, causality chain ($\text{Error} \rightarrow \text{Fault} \rightarrow \text{Failure}$), and comparison table. |
| **When to Start and Stop Testing** | **High** | Learn Entry Criteria (prerequisites to begin) and Exit Criteria (benchmarks to stop). |
| **White Box Testing Techniques** | **High** | Study statement, branch/decision, and basis path coverage using Cyclomatic Complexity ($V(G) = P + 1$). |
| **Black Box Testing Techniques** | **High** | Study Equivalence Class Partitioning (ECP), Boundary Value Analysis (BVA), and Decision Tables. |
| **Comparison of White Box & Black Box** | **High** | Prepare comprehensive 6-point comparison table. |
| **Testing Levels (Unit, Integration, System, Acceptance)** | **High** | Understand scope, objectives, testers, and tools for each level; Stubs & Drivers in Unit/Integration. |
| **V-Model** | **High** | Prepare labelled dual-arm diagram and map each development phase to its verification/validation test phase. |
| **CMMI Levels in Detail** | **Medium** | Learn all 5 levels (Initial, Managed, Defined, Quantitatively Managed, Optimizing) and process focus. |
| **Objective of Software Testing** | **Medium** | Prepare Dijkstra's principle and 5 core objectives of testing. |

## Unit V — Test and Defect Management

| Topic | Risk Level | Action Note & What to Prepare |
| :--- | :---: | :--- |
| **Manual Testing vs Automation Testing** | **High** | Prepare a detailed 6-point comparison table using execution speed, cost, precision, and tool examples. |
| **Product Metrics** | **High** | Learn definition, purpose, and examples (Software Size LOC/FP, Defect Density, MTTF, Cyclomatic Complexity). |
| **Process Metrics** | **High** | Learn definition, purpose, and examples (Defect Removal Efficiency DRE, Defect Leakage Rate, Test Progress). |
| **Product Metrics vs Process Metrics** | **Medium** | Prepare a side-by-side comparison table. |
| **Different Types of Defects** | **Medium** | Study functional, GUI, performance, security, and compatibility defect classifications with examples. |
| **Defect Template & Severity vs Priority** | **Medium** | Learn standard defect report fields and the 4-quadrant Severity vs Priority matrix. |
| **Detailed Test Plan Preparation** | **Medium** | Practise preparing an IEEE 829 test plan for an e-commerce or booking application. |
| **Test Execution and Reporting (TSR)** | **Medium** | Understand execution logs, pass/fail tracking, and compiling the Test Summary Report. |
| **Test Infrastructure Management** | **Medium** | Learn the 4 environments (Dev, QA, Staging, Prod) and hardware/software/test-data resource taxonomy. |

---

# Section 5: Step-by-Step High-ROI Study Plan

The recommended approach is to revise the subject in **three distinct phases**. This balances repeated PYQ topics, official unit weightage, and uncovered syllabus areas.

## Phase 1: Guaranteed Scoring — 80/20 Rule

**Objective:** Secure the strongest possible foundation by mastering repeated topics first. Start with the topics that appeared in both papers or have strong numerical and diagram-based examination value.

| Sequence | Unit | Topics to Master | Required Preparation & Output Checklist |
| :---: | :--- | :--- | :--- |
| **1** | Unit III | **COCOMO Model** | Practise numerical questions for Organic, Semi-detached, Embedded modes ($E, TDEV, N, P, \text{Cost}$). |
| **2** | Unit III | **LoC and Function Point** | Learn definitions, LOC vs FP differences, 5 FP components, and solve FP numericals. |
| **3** | Unit III | **Risk Classification** | Prepare definitions, Project/Technical/Business categories, and $RE = P \times C$. |
| **4** | Unit III | **Timeline / Gantt Chart** | Practise preparing a 15-day / 5-week SDLC timeline chart with parallel and sequential tasks. |
| **5** | Unit II | **Need & Characteristics of SRS** | Memorise the 6 needs of SRS and the 8 quality characteristics of a good SRS. |
| **6** | Unit II | **Requirement Engineering** | Learn 7 RE tasks, Functional vs Non-Functional requirements with module-based examples. |
| **7** | Unit II | **Use Case Diagram** | Practise drawing diagrams for Library, Hotel, and ATM systems with `<<include>>` and `<<extend>>`. |
| **8** | Unit I | **Layered Technology** | Draw the 4-layer pyramid (Quality, Process, Methods, Tools) and explain each layer in detail. |
| **9** | Unit IV | **Test Case Preparation** | Practise writing complete 8-column test cases for Login window and Bus/Train booking. |
| **10** | Unit IV | **QA and QC** | Memorise the 6-point comparison table (Process vs Product, Preventive vs Detective). |
| **11** | Unit IV | **Six Sigma** | Learn definition ($3.4$ DPMO), DMAIC phases (existing process), and DMADV phases (new process). |

---

## Phase 2: Reinforcement

**Objective:** Cover moderately frequent topics and strengthen your ability to answer theory, diagram, and practical-style questions.

| Unit | Topics to Revise | Preparation Method |
| :--- | :--- | :--- |
| **Unit I** | Waterfall, Incremental, RAD, Prototyping, Spiral | Learn definitions, diagrams, pros/cons, and selection criteria. |
| **Unit I** | Agile, XP and Scrum | Prepare 4 Agile values, 12 XP practices, Scrum roles, artifacts, and ceremonies. |
| **Unit I** | Process Framework and Core Principles | Learn 5 framework activities (C-P-M-C-D), 8 umbrella activities, and Hooker's 7 principles. |
| **Unit II** | DFD (Data Flow Diagram) | Practise drawing Context (Level 0) and Level 1 DFDs; DFD symbols and golden rules. |
| **Unit II** | Translating Req Model to Design Model | Prepare 4-layer translation diagram (Data, Architectural, Interface, Component). |
| **Unit II** | Design Concepts | Revise Abstraction, Information Hiding, Modularity, High Cohesion vs Low Coupling, and Patterns. |
| **Unit III** | Four P's of Management Spectrum | Prepare People, Product, Process, Project focus areas and manager responsibilities. |
| **Unit III** | RMMM Strategy | Learn Risk Mitigation, Risk Monitoring, and Risk Management with full table. |
| **Unit III** | Project Scheduling Principles | Revise 7 scheduling principles. |
| **Unit IV** | STLC (Software Testing Life Cycle) | Memorise all 6 phases in sequence with inputs, activities, and deliverables. |
| **Unit IV** | Static vs Dynamic Testing | Prepare comparison table; Walkthrough vs Inspection (FTR 6 steps). |
| **Unit IV** | Verification and Validation (V&V) | Prepare Boehm's definitions and 6-point comparison table. |
| **Unit IV** | Testing Levels | Understand Unit, Integration (Top-Down/Bottom-Up), System, and Acceptance (Alpha/Beta). |
| **Unit IV** | CMMI Maturity Levels | Study all 5 levels (Initial to Optimizing) with key process areas. |
| **Unit V** | Defect Life Cycle | Draw and explain the 10-state defect state transition machine. |
| **Unit V** | Test Plan & Test Summary Report | Learn IEEE 829 test plan structure and TSR contents. |
| **Unit V** | Test Infrastructure Management | Prepare 4 environments (Dev, QA, Staging, Prod) and 6 resource categories. |
| **Unit V** | Metrics and Measurement | Understand Product vs Process metrics, Defect Density, and DRE numericals. |

---

## Phase 3: Safety Net — Untapped Syllabus Coverage

**Objective:** Reduce the risk of unexpected questions from syllabus topics that did not appear in the two sample papers.

| Unit | Priority Blindspots | Revision Target |
| :--- | :--- | :--- |
| **Unit I** | Incremental, RAD, Prototyping, and Spiral Models | Clear definitions, diagrams, and operational workflows. |
| **Unit I** | Process Model Selection Criteria | Decision matrix based on project constraints. |
| **Unit I** | Umbrella Activities | Names and specific software engineering purposes. |
| **Unit II** | SRS Format and Characteristics | IEEE Std 830-1998 3-section format and 8 characteristics. |
| **Unit II** | Requirement Types and 7 RE Tasks | Inception through Management sequence and deliverables. |
| **Unit II** | Design Patterns, Concurrency and Aesthetics | GoF (Singleton/Factory/Observer/Adapter) + Architectural (MVC), concurrency/synchronization, and design aesthetics (simplicity, elegance, clarity). |
| **Unit III** | COCOMO II | 3-stage model (Application Composition, Early Design, Post-Architecture). |
| **Unit III** | RMMM Strategy | Full mitigation, monitoring, and contingency plan with examples. |
| **Unit III** | CPM and PERT | Network diagrams, Critical Path, Slack, and $t_e = (t_o + 4t_m + t_p)/6$. |
| **Unit IV** | White Box and Black Box Testing | Coverage techniques (Statement, Branch, Path) and ECP / BVA. |
| **Unit IV** | Testing Entry and Exit Criteria | Clear definitions and checklists per testing phase. |
| **Unit IV** | V-Model | Labelled dual-arm diagram and phase-by-phase mapping. |
| **Unit IV** | Unit, Integration, Acceptance Testing | Stubs vs Drivers; Top-Down vs Bottom-Up; Alpha vs Beta. |
| **Unit V** | Manual vs Automation Testing | Comprehensive comparison table and when to automate decision tree. |
| **Unit V** | Product and Process Metrics | Defect Density, DRE, Defect Leakage Rate formulas and solved problems. |
| **Unit V** | Defect Types and Template | BUG-ID, steps to reproduce, expected vs actual, severity vs priority. |

---

---

# Section 4: Authoritative Unit-Wise Repeated PYQ Master Mapping with Exam Sessions (S26 to S22)

> [!important] 🎯 Master Multi-Year Examination Session Legend
> - **S26:** Summer 2026 | **W25:** Winter 2025 | **S25:** Summer 2025 | **W24:** Winter 2024
> - **S24:** Summer 2024 | **W23:** Winter 2023 | **S23:** Summer 2023 | **S22:** Summer 2022
> - **315332:** Current MSBTE K-Scheme Software Engineering & Testing Subject.
> - **22413:** Legacy I-Scheme Software Engineering Subject (strictly syllabus-compatible topics).
> - **22518:** Legacy I-Scheme Software Testing Subject (strictly syllabus-compatible topics).

---

## 4.1 Unit I — Basics of Software Engineering (Suggested Weightage: 12 Marks)

| No. | Important Question | Marks | Verified Exam Sessions & Question IDs |
| :---: | :--- | :---: | :--- |
| **1** | Explain Software Engineering as a layered technology approach with a neat diagram. | 4 | **S26 (315332) Q3(a)**, **W25 (315332) Q2(a)**, **S25 (22413) Q2(a)**, **W23 (22413) Q2(a)**, **S23 (22413) Q1(a)**, **S22 (22413) Q4(a)** |
| **2** | Explain Generic Software Process Framework activities with a suitable diagram. | 4/6 | **S26 (315332) Q6(b)**, **S25 (22413) Q3(a)**, **S24 (22413) Q3(a)**, **S22 (22413) Q5(a)** |
| **3** | Explain Waterfall Model with a neat labelled diagram. | 4 | **W25 (315332) Q2(b)**, **W24 (22413) Q3(a)**, **S24 (22413) Q2(a)**, **S22 (22413) Q2(a)** |
| **4** | Explain any four core principles of Software Engineering practice. | 4 | **W25 (315332) Q2(c)**, **S25 (22413) Q4(b)**, **W23 (22413) Q4(b)**, **S23 (22413) Q4(b)**, **S22 (22413) Q2(b)** |
| **5** | Differentiate between Prescriptive Process Model and Agile Process Model. | 4 | **W25 (315332) Q4(a)**, **S25 (22413) Q4(a)**, **W23 (22413) Q3(a)** |
| **6** | Explain any four principles of good planning. | 4 | **W25 (315332) Q4(b)**, **S25 (22413) Q3(b)**, **S24 (22413) Q3(b)**, **S22 (22413) Q1(b)** |
| **7** | Explain communication practices of Software Engineering. | 4/6 | **W24 (22413) Q3(b)**, **W23 (22413) Q3(b)**, **S22 (22413) Q6(a)** |
| **8** | Describe Extreme Programming (XP) with a proper diagram. | 4 | **S26 (315332) Q4(a)**, **W23 (22413) Q4(a)** |
| **9** | Explain the characteristics of Agile Software Development. | 4 | **W24 (22413) Q4(a)** |
| **10** | Explain the importance and features of Scrum. | 2/4 | **S26 (315332) Q1(f)** |
| **11** | List any four types of software. | 2 | **S26 (315332) Q1(a)**, **S24 (22413) Q1(b)**, **W24 (22413) Q1(b)**, **S22 (22413) Q1(a)** |
| **12** | Explain the characteristics of software. | 2/4 | **S25 (22413) Q1(a)**, **S24 (22413) Q1(a)**, **W23 (22413) Q1(b)**, **S23 (22413) Q2(a)** |
| **13** | Define Software Engineering. | 2 | **W25 (315332) Q1(a)**, **W24 (22413) Q1(a)**, **S23 (22413) Q1(b)** |
| **14** | State the selection criteria for a Software Process Model. | 2/4 | **S22 (22413) Q1(f)** |

- **Highest-Priority Unit I Questions:** Q1, Q2, Q3, Q4, Q5, Q6, and Q8.
- **Additional Syllabus Topics to Prepare:** Umbrella Activities, Incremental Model, RAD Model, Prototyping Model, Spiral Model, Modelling Practices, Construction Practices, Software Deployment Practices.

---

## 4.2 Unit II — Software Requirement, Modeling and Design (Suggested Weightage: 16 Marks)

| No. | Important Question | Marks | Verified Exam Sessions & Question IDs |
| :---: | :--- | :---: | :--- |
| **1** | State the need and importance of Software Requirement Specification (SRS). | 2/4 | **S26 (315332) Q1(d)**, **W25 (315332) Q1(b)**, **S25 (22413) Q1(c)**, **W24 (22413) Q1(c)**, **S24 (22413) Q1(c)**, **W23 (22413) Q1(c)**, **S22 (22413) Q4(b)** |
| **2** | Explain the characteristics of a good SRS. | 2/4 | **S23 (22413) Q1(c)** |
| **3** | Explain different types of software requirements. | 4/6 | **S26 (315332) Q5(a)**, **W25 (315332) Q5(a)**, **S25 (22413) Q5(a)** |
| **4** | Draw a Use-Case Diagram for a given system with at least two actors and four use cases. | 4/6 | **S26 (315332) Q3(b)**, **W25 (315332) Q3(b)**, **W24 (22413) Q5(a)**, **W23 (22413) Q5(a)**, **S23 (22413) Q5(a)** |
| **5** | Draw DFD Level 0 and Level 1 for a given application. | 4/6 | **S26 (315332) Q2(a)**, **S25 (22413) Q3(c)**, **S25 (22413) Q6(a)**, **W24 (22413) Q3(c)**, **S24 (22413) Q3(c)**, **W23 (22413) Q3(c)**, **S22 (22413) Q3(b)** |
| **6** | Explain the translation of Requirement Model into Design Model with a neat diagram. | 4/6 | **S26 (315332) Q4(b)**, **S25 (22413) Q5(b)**, **S24 (22413) Q6(b)**, **W23 (22413) Q6(a)**, **S22 (22413) Q5(b)** |
| **7** | Define Abstraction and Information Hiding. | 2 | **S26 (315332) Q1(g)**, **S22 (22413) Q1(c)** |
| **8** | Explain fundamental design concepts such as Modularity, Patterns and Concurrency. | 4 | *Syllabus-based preparation; limited direct PYQ evidence* |
| **9** | Explain structured flowcharts and their symbols/notations. | 4 | *Syllabus-based preparation; limited direct PYQ evidence* |

- **Highest-Priority Unit II Questions:** Q1, Q3, Q4, Q5, Q6, and Q7.
- **Essential Unit II Diagram Checklist:** 1. Use-Case Diagram; 2. DFD Level 0 (Context Level); 3. DFD Level 1; 4. Requirement Model to Design Model translation.
- **Top 5 Scenario Applications to Practise:** Library Management System, Hotel Management System, Railway Reservation System, ATM System, Hospital Management System.

---

## 4.3 Unit III — Software Project Management (Suggested Weightage: 16 Marks)

| No. | Important Question | Marks | Verified Exam Sessions & Question IDs |
| :---: | :--- | :---: | :--- |
| **1** | Explain the 4 P's of Management Spectrum. | 4 | **W25 (315332) Q3(c)**, **S25 (22413) Q2(c)**, **W24 (22413) Q2(c)**, **S24 (22413) Q2(c)**, **W23 (22413) Q2(c)**, **S23 (22413) Q2(c)**, **S22 (22413) Q1(d)** |
| **2** | Explain project size estimation using LOC and Function Point metrics. | 4/6 | **S26 (315332) Q6(a)**, **W25 (315332) Q2(d)**, **S25 (22413) Q4(d)**, **S24 (22413) Q3(d)**, **W23 (22413) Q3(d)**, **S22 (22413) Q3(c)** |
| **3** | Solve COCOMO numerical: Calculate Effort, Development Time, Average Staff Size and Productivity. | 6 | **S26 (315332) Q5(b)**, **W25 (315332) Q6(a)**, **S25 (22413) Q5(c)**, **W24 (22413) Q5(c)**, **S24 (22413) Q5(c)**, **S23 (22413) Q5(c)**, **S22 (22413) Q6(c)** |
| **4** | Explain COCOMO and COCOMO II models. | 4/6 | **W23 (22413) Q5(c)** |
| **5** | Define Risk and explain types/classification of risks. | 2/4 | **S26 (315332) Q1(e)**, **W25 (315332) Q1(c)**, **W24 (22413) Q1(d)**, **W23 (22413) Q1(d)**, **S23 (22413) Q1(d)** |
| **6** | Explain RMMM Strategy with a suitable example. | 4 | **S25 (22413) Q4(c)**, **W24 (22413) Q4(c)**, **W23 (22413) Q4(c)**, **S23 (22413) Q4(c)**, **S22 (22413) Q4(d)** |
| **7** | Explain the basic principles of Project Scheduling. | 4 | **S26 (315332) Q4(e)**, **S25 (22413) Q4(e)**, **W23 (22413) Q2(d)**, **S22 (22413) Q4(e)** |
| **8** | Prepare a Timeline Chart / Gantt Chart for a given software project. | 4/6 | **S26 (315332) Q2(b)**, **W25 (315332) Q5(b)**, **W24 (22413) Q4(e)**, **S24 (22413) Q4(e)**, **W23 (22413) Q4(e)**, **S22 (22413) Q3(d)** |
| **9** | Define CPM and PERT and explain their importance in project scheduling. | 2/4 | **S25 (22413) Q1(g)** |

- **Highest-Priority Unit III Questions:** Q1, Q2, Q3, Q5, Q6, Q7, and Q8.
- **Mandatory Numerical Target:** COCOMO Model across all three modes: **Organic Mode**, **Semi-Detached Mode**, and **Embedded Mode** calculating:
  1. $\text{Effort } (E) = a \times (\text{KLOC})^b \text{ [Person-Months]}$
  2. $\text{Development Time } (TDEV) = c \times (E)^d \text{ [Months]}$
  3. $\text{Average Staff Size } (N) = \frac{E}{TDEV} \text{ [Persons]}$
  4. $\text{Productivity } (P) = \frac{\text{KLOC}}{E} \text{ or } \frac{\text{LOC}}{E} \text{ [LOC/PM]}$
- **Additional Syllabus Topics to Prepare:** COCOMO II application stages, CPM/PERT forward/backward pass & critical path calculation, Detailed RMMM tables, Function Point 14 Complexity Adjustment Value (VAF) calculations.

---

## 4.4 Unit IV — Basics of Software Testing (Suggested Weightage: 14 Marks)

| No. | Important Question | Marks | Verified Exam Sessions & Question IDs |
| :---: | :--- | :---: | :--- |
| **1** | Define Software Testing and explain its objectives. | 2/4 | **S24 (22518) Q1(a)**, **W23 (22518) Q1(c)** |
| **2** | Explain Software Testing Life Cycle (STLC) with its phases. | 4/6 | **S26 (315332) Q2(c)** |
| **3** | Define and differentiate Failure, Fault, Error, Defect and Bug. | 2/4 | **W25 (315332) Q1(e)**, **S25 (22518) Q1(a)**, **W23 (22518) Q1(b)**, **S23 (22518) Q1(g)**, **S22 (22518) Q1(d)** |
| **4** | Explain Test Case and prepare test cases for a given application. | 4/6 | **S26 (315332) Q3(c)**, **S26 (315332) Q6(c)**, **W24 (22518) Q5(a)**, **W24 (22518) Q6(a)**, **S23 (22518) Q5(a)**, **S23 (22518) Q5(b)**, **S23 (22518) Q6(a)**, **S22 (22518) Q5(a)**, **S22 (22518) Q6(a)** |
| **5** | Explain the entry and exit criteria for Software Testing. | 4 | **W24 (22518) Q2(a)**, **W23 (22518) Q2(a)** |
| **6** | Differentiate between Quality Assurance and Quality Control. | 4/6 | **W25 (315332) Q1(d)**, **W25 (315332) Q6(b)**, **W24 (22413) Q1(f)**, **S23 (22413) Q1(f)**, **S24 (22518) Q2(a)**, **S23 (22518) Q1(a)**, **S22 (22518) Q3(a)** |
| **7** | Differentiate between Verification and Validation. | 4 | **S26 (315332) Q4(c)**, **S25 (22413) Q2(b)**, **W23 (22518) Q1(a)**, **S22 (22518) Q1(a)** |
| **8** | Explain Six Sigma and phases of DMAIC and DMADV. | 4/6 | **S26 (315332) Q5(c)**, **W25 (315332) Q4(d)**, **W24 (22413) Q6(b)**, **S24 (22413) Q6(c)**, **S23 (22413) Q6(b)**, **S22 (22413) Q6(b)** |
| **9** | Explain CMMI model with a neat diagram and maturity levels. | 4/6 | **W25 (315332) Q3(d)**, **S24 (22413) Q2(d)**, **W23 (22413) Q6(b)**, **S22 (22413) Q2(d)** |
| **10** | Differentiate between Static Testing and Dynamic Testing. | 4 | **W25 (315332) Q4(c)** |
| **11** | Differentiate between Black Box Testing and White Box Testing. | 4/6 | **W24 (22413) Q5(b)**, **S24 (22413) Q5(b)**, **W23 (22413) Q5(b)**, **S23 (22413) Q5(b)**, **S22 (22413) Q4(c)**, **S25 (22518) Q5(a)**, **S24 (22518) Q3(a)** |
| **12** | Explain the V-Model with a neat labelled diagram. | 4/6 | **W24 (22518) Q3(a)**, **S23 (22518) Q5(a)** |
| **13** | Explain the four levels of testing: Unit, Integration, System and Acceptance Testing. | 4/6 | **S26 (315332) Q1(b)** (System Testing), **S24 (22518) Q4(e)** (Acceptance Testing) |

- **Highest-Priority Unit IV Questions:** Q2, Q3, Q4, Q6, Q7, Q8, Q9, Q10, Q11, and Q13.
- **V-Model Syllabus Link:** Explicitly present in the official K-Scheme 315332 curriculum under **Theory Learning Outcome 4.6 (TLO 4.6)**.
- **Top Practical Question:** Test Case Preparation (Q4) with 9 exam session appearances across standard scenarios (Login Dialog, Calculator, Registration, Booking).

---

## 4.5 Unit V — Test and Defect Management (Suggested Weightage: 12 Marks)

| No. | Important Question | Marks | Verified Exam Sessions & Question IDs |
| :---: | :--- | :---: | :--- |
| **1** | Define Test Plan and state its importance/benefits. | 2/4 | **S26 (315332) Q4(d)**, **W25 (315332) Q4(e)**, **S24 (22518) Q1(e)**, **W23 (22518) Q1(d)**, **S23 (22518) Q2(b)** |
| **2** | Explain the steps to prepare a Test Plan (IEEE 829). | 4/6 | **S24 (22518) Q3(b)**, **W23 (22518) Q4(a)** |
| **3** | Explain Test Infrastructure Management and its elements. | 4 | **S26 (315332) Q1(c)**, **S25 (22518) Q2(c)**, **W24 (22518) Q4(d)**, **S23 (22518) Q4(a)** |
| **4** | Explain Test Summary Report (TSR) and state its contents. | 2/4 | **W25 (315332) Q1(f)**, **W23 (22518) Q1(e)** |
| **5** | Describe Defect Life Cycle with a neat state-transition diagram. | 4/6 | **S26 (315332) Q2(d)**, **S25 (22518) Q3(b)**, **W24 (22518) Q3(b)**, **S24 (22518) Q5(a)**, **W23 (22518) Q3(a)**, **S23 (22518) Q3(a)**, **S22 (22518) Q2(a)**, **W24 (22518) Q1(a)**, **S23 (22518) Q1(b)** |
| **6** | Prepare a Defect Report Template with all essential fields. | 4 | **W24 (22518) Q4(a)**, **S24 (22518) Q4(a)**, **S22 (22518) Q4(a)** |
| **7** | Explain various types of defects. | 2/4 | **S24 (22518) Q2(c)**, **S23 (22518) Q2(c)** |
| **8** | Differentiate between Manual Testing and Automation Testing. | 4/6 | **S25 (22518) Q2(a)**, **W24 (22518) Q2(c)**, **S24 (22518) Q2(b)**, **S22 (22518) Q1(e)** |
| **9** | Explain the need for Software Metrics in defect management. | 2/4 | **S25 (22518) Q1(d)**, **W23 (22518) Q4(c)**, **S22 (22518) Q1(b)** |
| **10** | Differentiate between Product Metrics and Process Metrics. | 4 | **S26 (315332) Q3(d)**, **S25 (22518) Q4(a)**, **W24 (22518) Q4(b)**, **S23 (22518) Q4(b)**, **S22 (22518) Q4(b)** |

- **Highest-Priority Unit V Questions:** Q1, Q2, Q3, Q4, Q5, Q6, Q8, and Q10.
- **The #1 Most Repeated Question in Entire Subject:** **Defect Life Cycle (Q5)** with **9 confirmed examination appearances** across both current 315332 and legacy 22518 papers.
- **Core Formulae to Memorise:**
  - $\text{Defect Density} = \frac{\text{Total Defects}}{\text{Size (KLOC or Function Points)}}$
  - $\text{Defect Removal Efficiency (DRE)} = \frac{D}{D + E} \times 100\%$

---

# Final Strategic Recommendations

| Overall Rank | Unit | Official Marks | Reason for Prioritization |
| :---: | :--- | :---: | :--- |
| **🥇 1** | **[[Unit 3 - Software Project Management\|Unit III – Software Project Management]]** | **16 Marks** | Highest official weightage, repeated COCOMO and estimation questions, and important numerical topics. |
| **🥈 2** | **[[Unit 2 - Software Requirement, Modeling and Design\|Unit II – Requirement, Modeling and Design]]** | **16 Marks** | Highest official weightage, repeated SRS, requirements, and use case questions. |
| **🥉 3** | **[[Unit 4 - Basics of Software Testing\|Unit IV – Basics of Software Testing]]** | **14 Marks** | Highest combined PYQ frequency (12 appearances) and strong scope for theory and scenario questions. |
| **4** | **[[Unit 1 - Basics of Software Engineering\|Unit I – Basics of Software Engineering]]** | **12 Marks** | Repeated layered technology questions and several process model topics. |
| **5** | **[[Unit 5 - Test and Defect Management\|Unit V – Test and Defect Management]]** | **12 Marks** | High scoring opportunities through defect management, test plans, reporting, and metrics numericals. |

## Five Golden Rules for SET Exam Preparation

1. **Never skip COCOMO:** It appeared in both papers and can generate multiple numerical sub-questions ($E, TDEV, N, P, \text{Cost}$).
2. **Practise diagrams, not just theory:** Use Case Diagrams, DFDs, Layered Technology, Gantt Charts, V-Model, and Defect Life Cycle are high-scoring visual anchors.
3. **Prepare scenario-based questions:** Requirements identification and test case preparation can be asked using completely different applications (Hotel, Library, Railway, Bus).
4. **Do not rely only on repeated PYQs:** CPM, PERT, RMMM, COCOMO II, white-box/black-box testing, and testing levels remain in the current syllabus despite weak or absent PYQ coverage in these two papers.
5. **Use official unit weightage alongside PYQ frequency:** A topic appearing once in Unit II or III should not automatically receive less attention than a repeated short question from a lower-weightage unit.

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- 🧮 **Formula & Numerical Problem Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver]]
- 📝 **MSBTE Important Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
- 🧪 **UML & Testing Practical Manual:** [[Software Engineering and Testing/Software Testing & UML Practical Manual|Software Testing & UML Practical Manual]]
