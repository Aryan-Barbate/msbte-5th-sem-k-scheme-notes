---
title: "MSBTE Important Question Bank & Model Answers: Software Engineering and Testing (315332)"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
tags:
 - msbte
 - question-bank
 - model-answers
 - software-engineering
 - software-testing
 - 5th-sem
 - diploma
---

# 📝 MSBTE Important Question Bank & Model Answers

> [!abstract] Exam Preparation & Model Answer Guide
> This master question bank compiles high-probability MSBTE board exam questions across all 5 units of **Software Engineering and Testing (Course Code: 315332, 5th Sem K-Scheme)**.
> - **Authoritative Audit Reference:** [[SET - PYQ & Current Syllabus Audit]]
> - **Tagging Taxonomy:**
> - 🌟 `[Tier 1 Must-Master]` — Frequent high-weightage appearances across W25 and S26.
> - ⚡ `[Tier 2 High-Yield]` — Moderate frequency standard repeaters.
> - 🚨 `[High-Risk Blindspot]` — Zero past exam appearances despite high official syllabus marks.
> - **Connected Vault Notes:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[Unit 1 - Basics of Software Engineering]], [[Unit 2 - Software Requirement, Modeling and Design]], [[Unit 3 - Software Project Management]], [[Unit 4 - Basics of Software Testing]], [[Unit 5 - Test and Defect Management]], [[MSBTE Formula & Numerical Problem Solver]].

---

## 📌 Section A: High-Yield 2-Mark Questions & Model Answers

### Q1. Define Software Engineering. (Unit 1 • CO1) (Tier 1 High-Yield 3x • W25 (315332) Q1(a), W24 (22413) Q1(a), S23 (22413) Q1(b) — 2M)
**Model Answer:**
> **Software Engineering** is defined by IEEE (Standard 610.12) as:
> *"The systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software; that is, the application of engineering to software."*
> In simple engineering terms:
> $$\mathbf{\text{Software Engineering}} = \mathbf{\text{Methods}} + \mathbf{\text{Tools}} + \mathbf{\text{Procedures for Quality Software}}$$

---

### Q2. Name the four layers of Software Engineering technology. (Unit 1 • CO1) (Tier 1 Must-Master 6x • S26 (315332) Q3(a), W25 (315332) Q2(a), S25 (22413) Q2(a), W23 (22413) Q2(a), S23 (22413) Q1(a), S22 (22413) Q4(a) — 4M)
**Model Answer:**
> Software engineering is structured as a 4-layered pyramid:
> 1. **Quality Focus (Bedrock Foundation):** Culture of Total Quality Management (CMMI, Six Sigma).
> 2. **Process Layer (The Glue):** Holds all layers together; defines framework activities and milestones.
> 3. **Methods Layer (Technical How-To):** Provides algorithms, requirements analysis, design models, and coding rules.
> 4. **Tools Layer (Automated Support):** Computer-Aided Software Engineering (**CASE**) automated tools (Git, Jira, VS Code, Selenium).
> *Architectural Progression:* $\text{Quality Focus} \longrightarrow \text{Process} \longrightarrow \text{Methods} \longrightarrow \text{Tools}$.

---

### Q3. State the Need of SRS. (Unit 2 • CO2) (Tier 1 Must-Master 7x • S26 (315332) Q1(d), W25 (315332) Q1(b), S25 (22413) Q1(c), W24 (22413) Q1(c), S24 (22413) Q1(c), W23 (22413) Q1(c), S22 (22413) Q4(b) — 2/4M)
**Model Answer:**
> An **SRS (Software Requirements Specification)** is the official foundation document for software development. Its primary needs are:
> 1. **Contractual Agreement:** Acts as a formal, unambiguous contract between client and developers defining *what* will be built.
> 2. **Basis for Design & Coding:** Provides software architects and programmers with clear functional, interface, and data specifications.
> 3. **Baseline for Verification & Validation:** Serves as the authoritative benchmark against which all test cases (System and Acceptance/UAT) are written.
> 4. **Cost & Schedule Estimation:** Enables realistic estimation of project effort, duration, staffing, and budget.
> *(Note: For Types of Software, see S26 Q1(a), S24 Q1(b), W24 Q1(b), S22 Q1(a) [2M]: System, Application, Engineering/Scientific, Embedded software).*

---

### Q4. Differentiate between Verification and Validation. (Unit 4 • CO4) (Tier 1 Must-Master 4x • S26 (315332) Q4(c), S25 (22413) Q2(b), W23 (22518) Q1(a), S22 (22518) Q1(a) — 4M)
**Model Answer:**

| Verification | Validation |
| :--- | :--- |
| 1. ***"Are we building the product right?"*** | 1. ***"Are we building the right product?"*** |
| 2. **Static technique**; source code is **NOT executed**. | 2. **Dynamic technique**; source code **IS compiled & executed**. |
| 3. Verifies conformance to written **SRS and design specifications**. | 3. Validates software against **actual customer business needs**. |
| 4. *Methods:* Reviews, Walkthroughs, Fagan Inspections. | 4. *Methods:* Black-box, White-box, System testing, and UAT. |

---

### Q5. Define Error, Fault, Defect, and Failure. (Unit 4 • CO4) (Tier 1 High-Yield 5x • W25 (315332) Q1(e), S25 (22518) Q1(a), W23 (22518) Q1(b), S23 (22518) Q1(g), S22 (22518) Q1(d) — 2/4M)
**Model Answer:**
> - **Error (Mistake):** A human mental mistake made by a programmer, analyst, or designer during development.
> - **Fault (Defect / Bug):** An incorrect step, command, or data representation residing statically in source code or documentation resulting from an error.
> - **Failure:** An observable, dynamic deviation where the executing software fails to perform its specified function at runtime.
> *Causality Chain:* $\text{Human } \textbf{Error} \longrightarrow \text{Static } \textbf{Fault/Defect in Code} \longrightarrow \text{Dynamic } \textbf{Failure at Runtime}$.

---

### Q6. List the five information domain characteristics of Function Point Analysis. (Unit 3 • CO3) (Tier 1 High-Yield 6x • S26 (315332) Q6(a), W25 (315332) Q2(d), S25 (22413) Q4(d), S24 (22413) Q3(d), W23 (22413) Q3(d), S22 (22413) Q3(c) — 4/6M)
**Model Answer:**
> 1. **External Inputs (EI):** User data inputs crossing system boundary to update internal databases.
> 2. **External Outputs (EO):** Processed reports, calculations, and receipts generated for users.
> 3. **External Inquiries (EQ):** Interactive user queries returning immediate on-screen data lookups.
> 4. **Internal Logical Files (ILF):** Master user data groups maintained entirely inside the application.
> 5. **External Interface Files (EIF):** Data files or APIs referenced by the application but maintained by external systems.

---

### Q7. State the basic COCOMO effort and development time equations. (Unit 3 • CO3) (Tier 1 Must-Master 7x • S26 (315332) Q5(b), W25 (315332) Q6(a), S25 (22413) Q5(c), W24 (22413) Q5(c), S24 (22413) Q5(c), S23 (22413) Q5(c), S22 (22413) Q6(c) — 6M)
**Model Answer:**
> - **Effort ($E$):** $E = a \times (\text{KLOC})^b \quad [\text{Person-Months (PM)}]$
> - **Development Time ($TDEV$):** $TDEV = c \times (E)^d \quad [\text{Months}]$
> - **Average Staff Size ($N$):** $N = \frac{E}{TDEV} \quad [\text{Persons}]$
> - **Productivity ($P$):** $P = \frac{\text{KLOC}}{E} \quad [\text{KLOC/PM}]$
> *(where $a, b, c, d$ are empirical model coefficients determined by project complexity mode: Organic, Semidetached, or Embedded).*

---

### Q8. What is the difference between Defect Severity and Defect Priority? (Unit 5 • CO5) (Tier 2 High-Yield • S24 (22518) Q2(c), S23 (22518) Q2(c) — 2/4M)
**Model Answer:**
> - **Defect Severity:** The degree of technical and operational impact that a defect inflicts on software functionality. Rated by **QA Testers** on a technical scale: *Critical, Major, Moderate, Minor*.
> - **Defect Priority:** The business urgency indicating how quickly a defect must be fixed and deployed. Rated by **Product Owners / Project Managers** on a business scale: *P1-Urgent, P2-High, P3-Medium, P4-Low*.

---

### Q9. What are Entry and Exit Criteria in software testing? (Unit 4 • CO4) (Tier 2 High-Yield • W24 (22518) Q2(a), W23 (22518) Q2(a) — 4M)
**Model Answer:**
> - **Entry Criteria (When to Start):** The set of prerequisite conditions that must be fulfilled before a specific testing phase can formally commence (e.g., approved SRS baseline, certified QA testbed, smoke test passed on deployed build).
> - **Exit Criteria (When to Stop):** The set of quantifiable quality targets that must be met before testing is formally closed (e.g., 100% test cases executed, 95%+ pass rate, zero Critical/Blocker defects open, TSR approved).

---

### Q10. What is meant by High Cohesion and Low Coupling? (Unit 2 • CO2) (Fundamental Design Concept • Syllabus 2.5)
**Model Answer:**
> - **High Cohesion (Desirable):** A measure of how strongly related and focused the internal responsibilities of a single software module are. All functions inside the module cooperate towards executing **one single well-defined task** (e.g., Functional Cohesion).
> - **Low Coupling (Desirable):** A measure of the degree of interdependence and connectivity between different modules. Modules should interact through minimal, clean interfaces without accessing internal data directly, allowing independent changes.

---

### Q11. Differentiate between Stubs and Drivers in Integration Testing. (Unit 4 • CO4) (Syllabus High-Yield: TLO 4.7)
**Model Answer:**
> - **Stub:** A dummy program that simulates a **called subordinate module** in **Top-Down Integration Testing**, returning fixed canned data to higher modules.
> - **Driver:** A dummy calling program that acts as a **temporary main module** in **Bottom-Up Integration Testing**, passing test input vectors to lower modules under test and displaying results.

---

### Q12. Differentiate between Product Metrics and Process Metrics. (Unit 5 • CO5) (Tier 1 Must-Master 5x • S26 (315332) Q3(d), S25 (22518) Q4(a), W24 (22518) Q4(b), S23 (22518) Q4(b), S22 (22518) Q4(b) — 4M)
**Model Answer:**
> - **Product Metrics:** Quantitative measures of the software deliverable itself (e.g., Size in LOC/FP, Defect Density, Cyclomatic Complexity $V(G)$).
> - **Process Metrics:** Quantitative measures of the efficiency and capability of the development and testing lifecycle (e.g., Defect Removal Efficiency (DRE), Defect Leakage Rate, Test Execution Velocity).

---

## 📌 Section B: High-Yield 4-Mark Comparative & Explanatory Questions

### Q13. Compare Traditional Waterfall Model with Agile Scrum Methodology. (Unit 1 • CO1) (Tier 1 Must-Master 5x • W25 (315332) Q4(a) 4M, S25 (22413) Q4(a), W23 (22413) Q3(a), W25 (315332) Q2(b) 4M, S26 (315332) Q1(f) 2M)
**Model Answer:**

| Traditional Waterfall Model | Agile Scrum Methodology |
| :--- | :--- |
| 1. **Step-by-step sequential:** Each stage must be 100% finished before the next stage begins. | 1. **Iterative and incremental:** Software is developed and delivered in short 2–4 week **Sprints**. |
| 2. **Fixed requirements:** Very difficult and expensive to change requirements once work starts. | 2. **Flexible requirements:** Welcomes changing requirements even late in development. |
| 3. **Single final delivery:** Complete software is delivered all at once at the very end. | 3. **Frequent working releases:** Working parts of the software are delivered at the end of every sprint. |
| 4. **Low customer involvement:** Customer is involved mainly at the beginning and the end. | 4. **Continuous customer collaboration:** Customer / Product Owner works with the team daily. |
| 5. **Testing at the end:** Testing is a separate stage that starts only after all coding is done. | 5. **Continuous testing:** Testing happens alongside coding in every sprint. |
| 6. **High risk of late failure:** Major bugs and design mistakes are discovered very late. | 6. **Low risk:** Problems and misunderstandings are found and fixed within days. |

---

### Q14. Differentiate between Quality Assurance (QA) and Quality Control (QC). (Unit 4 • CO4) (Tier 1 Must-Master 7x • W25 (315332) Q1(d) 2M, W25 (315332) Q6(b) 6M, W24 (22413) Q1(f), S23 (22413) Q1(f), S24 (22518) Q2(a), S23 (22518) Q1(a), S22 (22518) Q3(a))
**Model Answer:**

| Quality Assurance (QA) | Quality Control (QC) |
| :--- | :--- |
| 1. **Process-focused:** Focuses on improving development processes to prevent defects. | 1. **Product-focused:** Focuses on inspecting the actual software build to find defects. |
| 2. **Preventive:** Stops bugs before they are written into source code. | 2. **Detective:** Catches bugs that already exist in finished code or documents. |
| 3. **Full project duration:** Conducted throughout the whole project from start to finish. | 3. **Specific checkpoints:** Conducted after specific work products (documents, code) are created. |
| 4. **Main activities:** Quality audits, setting engineering guidelines, and team training. | 4. **Main activities:** Code reviews, document inspections, and running tests. |
| 5. **Who is responsible:** Dedicated software quality assurance (SQA) team and process leads. | 5. **Who is responsible:** Developers, testers, and peer code reviewers. |
| 6. **Ultimate goal:** Improve overall software development processes continuously. | 6. **Ultimate goal:** Prevent defective code and bugs from reaching the client. |

---

### Q15. Compare White-Box Testing and Black-Box Testing. (Unit 4 • CO4) (Tier 1 Must-Master 7x • W24 (22413) Q5(b), S24 (22413) Q5(b), W23 (22413) Q5(b), S23 (22413) Q5(b), S22 (22413) Q4(c), S25 (22518) Q5(a), S24 (22518) Q3(a) — 4/6M)
**Model Answer:**

| White-Box Testing (Glass-Box) | Black-Box Testing (Behavioral) |
| :--- | :--- |
| 1. **Code knowledge needed:** Tester **must see and understand** the internal source code and logic. | 1. **No code knowledge needed:** Tester treats software as a closed box; tests external behavior only. |
| 2. **Conducted by:** Software developers and white-box test engineers. | 2. **Conducted by:** Independent QA testers, test engineers, and end-users. |
| 3. **Based on:** Source code statements, branches, conditions, and loops. | 3. **Based on:** Requirements specification (SRS) and user expectations. |
| 4. **Techniques used:** Statement coverage, branch coverage, and path testing. | 4. **Techniques used:** Equivalence Partitioning (ECP) and Boundary Value Analysis (BVA). |
| 5. **Testing levels:** Used mainly during **Unit Testing** and **Integration Testing**. | 5. **Testing levels:** Used mainly during **System Testing** and **Acceptance Testing (UAT)**. |
| 6. **Defects found:** Finds internal logic errors, dead code, syntax mistakes, and memory leaks. | 6. **Defects found:** Finds missing requirements, wrong screen outputs, and interface errors. |

---

### Q16. Differentiate between Data Flow Diagram (DFD) and Flowchart. (Unit 2 • CO2) (Tier 2 Moderate Yield • Syllabus 2.4/2.6 / S26 (315332) Q2(a) DFD Related)

![Library Management System DFD (Level 0 & Level 1)](assets/dfd-library-management-system.png)
*(Fig: Authentic Data Flow Diagram (DFD) — Level 0 & Level 1 Notebook Model)*

![Structured Flowchart Constructs](assets/flowchart-constructs.png)
*(Fig: Structured Flowchart Constructs — Control Flow vs Data Flow)*

**Model Answer:**

| Data Flow Diagram (DFD) | Flowchart |
| :--- | :--- |
| 1. Shows how **data enters, moves through, and leaves** a system. | 1. Shows the **step-by-step order in which program instructions run**. |
| 2. Shows parallel data movement with **no time sequence or clock timing**. | 2. Shows strictly sequential, step-by-step instruction flow. |
| 3. Uses **4 standard shapes**: External Entities, Processes, Data Stores, Data Flows. | 3. Uses **flowchart shapes**: Start/Stop ovals, Input/Output, Process boxes, Decision diamonds. |
| 4. **Does not show loops or if-else jumps**. | 4. **Explicitly shows decisions, loops (`while/for`), and branches**. |
| 5. Best for explaining system flow to **users, clients, and business analysts**. | 5. Best for **programmers** to write, understand, and debug code logic. |

> [!tip] 📚 Full MSBTE DFD Master Bank (Level 0 Context & Level 1 Cards)
> For detailed diagrams across all MSBTE board scenarios, see [[Unit 2 - Software Requirement, Modeling and Design#Authentic DFD Diagrams (MSBTE Syllabus & PYQ Core)|Unit 2 Section 2.5]]:
> - [x] **Library Management System** (`assets/dfd-library-management-system.png`)
> - [x] **Hotel Management System** (`assets/dfd-hotel-management-system.png`)
> - [x] **ATM Banking System** (`assets/dfd-atm-banking-system.png`)
> - [x] **College Admission System** (`assets/dfd-college-admission-system.png`)
> - [x] **Hospital Management System** (`assets/dfd-hospital-management-system.png`)
> - [x] **Railway Reservation System** (`assets/dfd-railway-reservation-system.png`)
> - [x] **Online Shopping System** (`assets/dfd-online-shopping-system.png`)

---

### Q17. Explain the RMMM (Risk Mitigation, Monitoring, and Management) Strategy. (Unit 3 • CO3) (Tier 1 Must-Master 5x • S25 (22413) Q4(c), W24 (22413) Q4(c), W23 (22413) Q4(c), S23 (22413) Q4(c), S22 (22413) Q4(d) — 4M)

![RMMM Strategy Workflow](assets/rmmm-strategy-workflow.png)
*(Fig: RMMM Closed-Loop Strategy — Risk Mitigation, Monitoring, and Management)*

**Model Answer:**
> An **RMMM Strategy** is a 3-step plan used to handle project risks:
> 
> 1. **Risk Mitigation (Preventing the Risk):** Steps taken *before* a risk happens to stop it or reduce its damage.
> - *Simple Example (Server Crash / Data Loss):* Take automatic daily backups and keep a secondary backup server ready.
> 2. **Risk Monitoring (Watching for Warning Signs):** Regularly checking for early warning signs that a risk is about to happen.
> - *Simple Example (Server Crash / Data Loss):* Regularly check server storage space, CPU load, and error logs for warning signs.
> 3. **Risk Management / Contingency (Handling the Crisis):** The backup plan put into action *after* the risk actually happens to control the damage.
> - *Simple Example (Server Crash / Data Loss):* If the main server crashes, immediately switch to the backup server and restore the latest saved data.

---

### Q18. Compare Walkthrough and Inspection (Static Testing). (Unit 4 • CO4) (Tier 2 Moderate Yield • Syllabus High-Yield Static Testing)
**Model Answer:**

| Walkthrough | Inspection (Formal Technical Review) |
| :--- | :--- |
| 1. **Led by the author:** The creator of the code or document leads the meeting. | 1. **Led by a trained moderator:** A neutral, trained third party leads the inspection. |
| 2. **Semi-formal review:** Informal team review aimed at learning and finding obvious issues. | 2. **Strictly formal:** Follows a formal 6-phase process (Planning to Follow-up). |
| 3. **Advance reading optional:** Participants usually skim the document beforehand. | 3. **Mandatory preparation:** Reviewers must read and analyze the work using checklists before the meeting. |
| 4. **Checklists rarely used:** Uses informal notes rather than standard checklists. | 4. **Standard checklists required:** Uses standardized defect checklists for each document type. |
| 5. **Casual defect logging:** Suggestions and action items are recorded in meeting minutes. | 5. **Formal defect logging:** Every bug is logged in an official defect list with severity and tracking. |
| 6. **Tracks meeting time only:** Collects simple meeting duration notes. | 6. **Measures metrics:** Tracks defect density, inspection speed (LOC/hour), and defect efficiency. |

---

### Q19. Describe Six Sigma DMAIC and DMADV Methodologies. (Unit 4 • CO4) (Tier 1 Must-Master 6x • S26 (315332) Q5(c), W25 (315332) Q4(d), W24 (22413) Q6(b), S24 (22413) Q6(c), S23 (22413) Q6(b), S22 (22413) Q6(b) — 4/6M)
**Model Answer:**

![Six Sigma DMAIC Process Cycle](assets/six-sigma-dmaic-cycle.png)
*(Fig: Six Sigma DMAIC Closed-Loop Continuous Improvement Cycle)*

> **Six Sigma** targets near-perfection: **no more than 3.4 Defects Per Million Opportunities (DPMO)** (99.99966% defect-free rate).
> 
> - **DMAIC (For Existing Process Optimization):**
> - **D (Define):** State the problem, project scope, and customer Critical-to-Quality (CTQ) parameters.
> - **M (Measure):** Collect baseline data, defect rates, and calculate initial DPMO.
> - **A (Analyze):** Perform Root Cause Analysis (RCA) via Ishikawa Fishbone diagrams and Pareto charts.
> - **I (Improve):** Design, pilot, and deploy targeted engineering solutions to eliminate root causes.
> - **C (Control):** Establish Standard Operating Procedures (SOP) and control charts to sustain gains.
> - **DMADV (For Brand-New Products / Architectures):**
> - **D (Define):** Define project goals and user requirements.
> - **M (Measure):** Measure and identify customer needs and product CTQs.
> - **A (Analyze):** Analyze innovative design alternatives and trade-offs.
> - **D (Design):** Produce detailed high-level and low-level software designs.
> - **V (Verify):** Verify design performance and compliance with CTQs via prototype testing.

---

### Q20. Explain Test Infrastructure Management (Environments & Resources). (Unit 5 • CO5) (Tier 1 Must-Master 4x • S26 (315332) Q1(c), W25 (315332) Q5(c), S25 (22518) Q2(c), W24 (22518) Q4(d), S23 (22518) Q4(a) — 4/6M)
**Model Answer:**

![Test Infrastructure Runtime Environments](assets/test-infrastructure-environments.png)
*(Fig: Enterprise Test Infrastructure — Dev, QA, Staging, and Production Segregation)*

> **Test Infrastructure Management** covers the physical and virtual assets required to execute software testing:
> 
> **A. 4 Segregated Runtime Environments:**
> 1. **Development (Dev):** Developer sandbox for writing code and running unit tests.
> 2. **QA / Test:** Dedicated environment mirroring production for system, functional, and integration testing.
> 3. **Staging (Pre-Prod / UAT):** Exact 1:1 hardware/software clone of live system for client User Acceptance Testing.
> 4. **Production (Live):** Real-world environment hosting live transactions for actual end-users.
> 
> **B. Core Infrastructure Resources:**
> 1. *Hardware:* Servers, workstations, mobile device testing farms.
> 2. *Software/OS Platforms:* Multi-OS matrix (Windows, Linux, macOS, Android, iOS) and cross-browser matrix.
> 3. *Testing Tools:* Jira, Selenium, Postman, JMeter.
> 4. *Network:* Isolated VLANs, VPN tunnels, and bandwidth throttlers.
> 5. *Test Data:* Anonymized, masked copies of production databases.

---

### Q21. Explain Defect Reporting with a Standard Defect Report Template. (Unit 5 • CO5) (Tier 1 Must-Master 4x • W25 (315332) Q6(c), W24 (22518) Q4(a), S24 (22518) Q4(a), S22 (22518) Q4(a) — 4/6M)
**Model Answer:**
> **Defect Reporting** is the formal process of logging observed software failures into a tracking system with comprehensive reproduction data.
> 
> **Standard Defect Report Template (Examiner Model Answer):**
> | Field Name | Example Value |
> | :--- | :--- |
> | **Defect ID** | `BUG_AUTH_2026_014` |
> | **Defect Title** | Application crashes when password contains special character `@` |
> | **Reported By** | Priya Patil (QA Tester) |
> | **Date Reported** | 15-October-2026 |
> | **Module / Feature** | User Authentication $\to$ Login Screen |
> | **Severity / Priority** | Severity: **Critical** (System crash) \| Priority: **P1-High** (Blocks user access) |
> | **Environment** | QA Staging Server, Windows 11, Chrome v128 |
> | **Steps to Reproduce** | 1. Open `/login`<br>2. Enter username `user1`<br>3. Enter password `Pass@123`<br>4. Click 'Submit' |
> | **Expected Result** | User successfully authenticated and redirected to Dashboard. |
> | **Actual Result** | System crashes with HTTP 500 Internal Server Error. |
> | **Status** | **Assigned** (Assigned to Developer: Rahul M.) |

---

### Q22. Compare Manual Testing and Automation Testing. (Unit 5 • CO5) (Tier 1 Must-Master 4x • S25 (22518) Q2(a), W24 (22518) Q2(c), S24 (22518) Q2(b), S22 (22518) Q1(e) — 4/6M)
**Model Answer:**

| Manual Testing | Automation Testing |
| :--- | :--- |
| 1. **How it runs:** Human tester manually clicks, types, and checks software screens step-by-step. | 1. **How it runs:** Programmed scripts and software tools execute tests automatically. |
| 2. **Execution speed:** **Slow**; strictly limited by human typing and reading speed. | 2. **Execution speed:** **Extremely fast**; tools execute hundreds of tests in seconds. |
| 3. **Initial setup cost:** **Low setup cost**; does not require costly tools or framework coding. | 3. **Initial setup cost:** **High setup cost**; requires purchasing tool licenses and writing scripts. |
| 4. **Cost of repeated runs:** High recurring cost because human testers must be paid for every test cycle. | 4. **Cost of repeated runs:** Near-zero cost per run; existing scripts can be reused endless times. |
| 5. **Accuracy & fatigue:** Prone to human tiredness, boredom, and missed bugs on repeated checks. | 5. **Accuracy & fatigue:** **100% accurate and repeatable**; tools never tire or skip steps. |
| 6. **Best suited for:** Usability testing, exploratory testing, and ad-hoc visual checks. | 6. **Best suited for:** Regression testing, performance/load testing, and high-volume batch tests. |

---

## 📌 Section C: High-Yield 6-Mark Long-Form Questions & Practical Archetypes

### Q23. Explain Software Engineering as a Layered Technology with a neat diagram. (Unit 1 • CO1) (Tier 1 Must-Master 6x • S26 (315332) Q3(a), W25 (315332) Q2(a), S25 (22413) Q2(a), W23 (22413) Q2(a), S23 (22413) Q1(a), S22 (22413) Q4(a) — 4M)
**Model Answer:**

![Software Engineering - A Layered Technology](assets/software-engineering-layers.png)
*(Fig 1.3: Software Engineering — A Layered Technology)*

> Software engineering is structured as a 4-layered pyramid:
> 
> 1. **Quality Focus (The Bedrock Foundation):**
> - The organizational commitment to continuous quality culture (Total Quality Management, CMMI, Six Sigma).
> - Fosters engineering discipline and process compliance.
> 
> 2. **Process Layer (The Glue):**
> - Holds all technology layers together; defines the framework of activities, milestones, deliverables, and quality checkpoints across the SDLC.
> - Encompasses generic activities: Communication, Planning, Modeling, Construction, and Deployment.
> 
> 3. **Methods Layer (The Technical How-To):**
> - Provides technical algorithmic and engineering practices for building software work products.
> - Includes requirements engineering, architectural modeling, structured design, coding syntax, and testing strategies.
> 
> 4. **Tools Layer (Automated Support):**
> - Provides Computer-Aided Software Engineering (CASE) tools that automate and assist processes and methods (e.g., Git, Jira, Selenium, VS Code).

---

### Q24. Model a Use Case Diagram for Hotel Management System. (Unit 2 • CO2) (Tier 1 Practical Archetype 5x • S26 (315332) Q3(b), W25 (315332) Q3(b), W24 (22413) Q5(a), W23 (22413) Q5(a), S23 (22413) Q5(a) — 4/6M)
**Model Answer:**

![UML Use Case Diagram - Hotel Management System](assets/use-case-hotel-management.png)
*(UML Use Case Diagram for Hotel Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

> **Use Case Architectural Components (MSBTE 4-Mark Marking Scheme Breakdown):**
> 1. **System Boundary:** A labeled rectangular box isolating internal system functionality from external environment.
> 2. **Actors (3 External Entities):**
>    - **Customer / Guest (Primary Actor, left):** Interacts with room discovery, booking, cancellation, room service, and feedback.
>    - **Receptionist / Front Desk (Secondary Actor, right):** Manages front-desk check-in, check-out, room availability, and billing.
>    - **Hotel Admin (Secondary Actor, right):** Manages room pricing/rates, hotel staff records, and generates financial/occupancy reports.
> 3. **Core Use Cases (Horizontal Ellipses):**
>    - `Login`, `Search Room Catalog`, `Book Room`, `Check Room Availability`, `Make Payment`, `Cancel Reservation`, `Check-In Guest`, `Check-Out Guest`, `Order Room Service`, `Submit Feedback`, `Generate Bill / Receipt`, `Manage Room Rates`, `Manage Hotel Staff`, `Generate Financial Reports`.
> 4. **Stereotyped Relationships (Dashed Directed Arrows):**
>    - **`<<include>>` (Mandatory Dependency):**
>      - `(Book Room) -.->|<<include>>| (Check Room Availability)` — Room reservation unconditionally requires verifying room availability.
>      - `(Book Room) -.->|<<include>>| (Make Payment)` — Room reservation unconditionally requires payment to confirm booking.
>      - `(Check-Out Guest) -.->|<<include>>| (Generate Bill / Receipt)` — Checking out guest unconditionally generates final invoice.
>    - **`<<extend>>` (Optional / Conditional Behavior):**
>      - `(Cancel Reservation) -.->|<<extend>>| (Book Room)` — Cancelling extends the base booking use case only when a guest requests cancellation.

#### Frequently Repeated PYQ Use Case Variants (Master Visual Bank)

> [!tip] 🎯 MSBTE High-Frequency Use Case Variants
> While Hotel Management is the most repeated archetype (5x), examiners frequently ask for one of the following 5 standard systems. The architectural rules (Actors on left/right, System boundary rectangle, `<<include>>` for mandatory dependencies, `<<extend>>` for optional hooks) remain identical:

<details>
<summary><b>Variant 1: Hospital Management System [MSBTE Repeated PYQ — 4M]</b></summary>

![UML Use Case Diagram - Hospital Management System](assets/use-case-hospital-management.png)
*(UML Use Case Diagram for Hospital Management System — Patient, Doctor, Receptionist/Admin, with `<<include>>` Check Doctor Availability & Verify Medical ID, and `<<extend>>` Emergency Admission)*
</details>

<details>
<summary><b>Variant 2: Railway Reservation System [MSBTE Repeated PYQ — 4M]</b></summary>

![UML Use Case Diagram - Railway Reservation System](assets/use-case-railway-reservation.png)
*(UML Use Case Diagram for Railway Reservation System — Passenger, Booking Clerk, Payment Gateway, with `<<include>>` Check Availability & Make Payment, and `<<extend>>` Berth Preference & Refund)*
</details>

<details>
<summary><b>Variant 3: ATM Banking System [MSBTE Repeated PYQ — 4M]</b></summary>

![UML Use Case Diagram - ATM Banking System](assets/use-case-atm-banking.png)
*(UML Use Case Diagram for ATM Banking System — Cardholder, Bank Server, with `<<include>>` Authenticate PIN & Verify Balance, and `<<extend>>` Print Receipt)*
</details>

<details>
<summary><b>Variant 4: Online Shopping System [MSBTE Repeated PYQ — 4M]</b></summary>

![UML Use Case Diagram - Online Shopping System](assets/use-case-online-shopping.png)
*(UML Use Case Diagram for Online Shopping System — Customer, Payment Gateway, Warehouse Staff, with `<<include>>` Make Online Payment, and `<<extend>>` Apply Coupon & Cancel Order)*
</details>

<details>
<summary><b>Variant 5: Library Management System [Winter 2025 Q3(b) — 4M]</b></summary>

![UML Use Case Diagram - Library Management System](assets/use-case-library-management.png)
*(UML Use Case Diagram for Library Management System — Student, Librarian, with `<<include>>` Verify Member ID, and `<<extend>>` Calculate Overdue Fine)*
</details>

---

### Q25. Design Test Cases for Online Bus Seat Booking System. (Unit 4 • CO4) (Tier 1 Practical Archetype 9x • S26 (315332) Q3(c), S26 (315332) Q6(c), W24 (22518) Q5(a)/Q6(a), S23 (22518) Q5(a)/Q5(b)/Q6(a), S22 (22518) Q5(a)/Q6(a) — 4/6M)
**Model Answer:**

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_BUS_01` | **Select vacant seat** | Bus layout loaded; Seat 12 is Green (Vacant) | 1. Click on Seat 12<br>2. Click 'Proceed' | Seat No: `12` | Seat turns **Yellow (Selected)**; fare added to total | Seat turns Yellow; fare updated | **PASS** |
| `TC_BUS_02` | **Attempt booking occupied seat** | Seat 15 is Red (Booked) | 1. Click on Seat 15 | Seat No: `15` | Seat is **unclickable / disabled**; tooltip: *"Seat Already Booked"* | Seat unclickable | **PASS** |
| `TC_BUS_03` | **Past date travel selection** | Booking calendar open | 1. Select yesterday's date | Date: `Yesterday` | Past travel dates are **disabled / grayed out** | Past dates disabled | **PASS** |
| `TC_BUS_04` | **Exceed max passenger limit** | Max allowed seats = 6 | 1. Select 6 seats<br>2. Click 7th seat | Selected: 7 seats | Alert shown: ***"Maximum 6 seats allowed per booking"*** | Alert shown; 7th seat rejected | **PASS** |
| `TC_BUS_05` | **Payment success & ticket generation** | Seat 12 selected; NetBanking loaded | 1. Enter valid OTP<br>2. Submit payment | Payment: Valid OTP | Booking confirmed; **PNR generated**; SMS and email sent with PDF | PNR generated; ticket downloaded | **PASS** |
| `TC_BUS_06` | **Payment timeout seat release** | Seat 12 locked for 10 min | 1. Cancel payment / let timer expire | Payment: Timeout | Booking cancelled; Seat 12 **released back to Green (Vacant)** | Seat released back to Vacant | **PASS** |

---

### Q26. Solve Basic COCOMO Estimation Problem. (Unit 3 • CO3) (Tier 1 Must-Master 7x • S26 (315332) Q5(b), W25 (315332) Q6(a), S25 (22413) Q5(c), W24 (22413) Q5(c), S24 (22413) Q5(c), S23 (22413) Q5(c), S22 (22413) Q6(c) — 6M)
> [!example] Real MSBTE Board Numerical (Winter 2025 Q6(a) — 6 Marks):
> **Problem Statement:** Assume estimated size of software is **800 KLOC**. Use basic COCOMO to calculate: (i) Effort, (ii) Development time, (iii) Average staff size, (iv) Productivity. Consider project is developed under **Embedded system**.
> 
> **Step-by-Step Solution:**
> - **Coefficients for Embedded Mode:** $a = 3.6,\; b = 1.20,\; c = 2.5,\; d = 0.32$
> 1. **Effort ($E$):**
> $$E = a \times (\text{KLOC})^b = 3.6 \times (800)^{1.20} = 3.6 \times 3045.85 = \mathbf{10,965.05 \text{ Person-Months (PM)}}$$
> 2. **Development Time ($TDEV$):**
> $$TDEV = c \times (E)^d = 2.5 \times (10965.05)^{0.32} = 2.5 \times 19.624 = \mathbf{49.06 \text{ Months}}$$
> 3. **Average Staff Size ($N$):**
> $$N = \frac{E}{TDEV} = \frac{10965.05}{49.06} = \mathbf{223.50 \approx 224 \text{ Persons}}$$
> 4. **Productivity ($P$):**
> $$P = \frac{\text{KLOC}}{E} = \frac{800}{10965.05} = \mathbf{0.0730 \text{ KLOC/PM}} \quad (\text{or } \mathbf{72.96 \text{ LOC/PM}})$$
> 
> ---
> 
> [!example] Real MSBTE Board Numerical (Summer 2026 Q5(b) — 6 Marks):
> **Problem Statement:** Use COCOMO model to calculate: (i) Effort, (ii) Development time. If estimated size of project is **500 KLOC** using **Organic** and **Semi-detached mode**.
> 
> **Step-by-Step Solution:**
> - **Case A: Organic Mode ($a = 2.4,\; b = 1.05,\; c = 2.5,\; d = 0.38$):**
> - **Effort ($E$):** $E = 2.4 \times (500)^{1.05} = 2.4 \times 682.21 = \mathbf{1,637.31 \text{ Person-Months (PM)}}$
> - **Development Time ($TDEV$):** $TDEV = 2.5 \times (1637.31)^{0.38} = 2.5 \times 16.649 = \mathbf{41.62 \text{ Months}}$
> - **Case B: Semi-Detached Mode ($a = 3.0,\; b = 1.12,\; c = 2.5,\; d = 0.35$):**
> - **Effort ($E$):** $E = 3.0 \times (500)^{1.12} = 3.0 \times 1054.01 = \mathbf{3,162.04 \text{ Person-Months (PM)}}$
> - **Development Time ($TDEV$):** $TDEV = 2.5 \times (3162.04)^{0.35} = 2.5 \times 16.787 = \mathbf{41.97 \text{ Months}}$

---

### Q27. Solve Function Point (FP) Problem. (Unit 3 • CO3) (Tier 1 Must-Master 6x • S26 (315332) Q6(a), W25 (315332) Q2(d), S25 (22413) Q4(d), S24 (22413) Q3(d), W23 (22413) Q3(d), S22 (22413) Q3(c) — 4/6M)
> [!example] Solved Problem (Function Point Calculation):
> **Problem Statement:** An application has: $\text{EI} = 40$ (Weight 4), $\text{EO} = 25$ (Weight 5), $\text{EQ} = 20$ (Weight 4), $\text{ILF} = 10$ (Weight 10), $\text{EIF} = 5$ (Weight 7). The 14 General System Characteristics (GSCs) sum to $\sum F_i = 42$.
> **Calculate:** (a) Unadjusted Function Points (UFP), (b) Value Adjustment Factor (VAF), and (c) Adjusted Function Points (FP).
> 
> **Step-by-Step Solution:**
> 1. **Unadjusted Function Points (UFP):**
> $$\text{UFP} = (40 \times 4) + (25 \times 5) + (20 \times 4) + (10 \times 10) + (5 \times 7) = 160 + 125 + 80 + 100 + 35 = \mathbf{500}$$
> 2. **Value Adjustment Factor (VAF):**
> $$\text{VAF} = 0.65 + \left( 0.01 \times \sum F_i \right) = 0.65 + (0.01 \times 42) = 0.65 + 0.42 = \mathbf{1.07}$$
> 3. **Adjusted Function Points (FP):**
> $$\text{FP} = \text{UFP} \times \text{VAF} = 500 \times 1.07 = \mathbf{535 \text{ FP}}$$

---

### Q28. Draw a 15-Day SDLC Timeline Chart (Gantt Chart). (Unit 3 • CO3) (Tier 1 Must-Master 6x • S26 (315332) Q2(b), W25 (315332) Q5(b), W24 (22413) Q4(e), S24 (22413) Q4(e), W23 (22413) Q4(e), S22 (22413) Q3(d) — 4/6M)
**Model Answer:**

![SDLC Timeline / Gantt Chart](assets/timeline-gantt-chart.png)
*(Fig: Software Project Timeline Gantt Chart showing Task Progression, Dependencies, and Milestones)*

```
TASK / ACTIVITY       | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10| D11| D12| D13| D14| D15| MILESTONE
---------------------+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+-----------------
1. Requirement Gath. | == | == |    |    |    |    |    |    |    |    |    |    |    |    |    | M1: SRS Sign-off
2. System Design     |    |    | == | == | == |    |    |    |    |    |    |    |    |    |    | M2: Design Spec
3. Coding / Const.   |    |    |    |    |    | == | == | == | == | == |    |    |    |    |    | M3: Code Freeze
4. Testing & QA      |    |    |    |    |    |    |    |    |    |    | == | == | == |    |    | M4: QA TSR Sign
5. Deployment & Demo |    |    |    |    |    |    |    |    |    |    |    |    |    | == | == | M5: Client Acceptance
```

---

### Q29. Explain the Software Testing Life Cycle (STLC) with a neat flowchart. (Unit 4 • CO4) (Tier 1 High-Yield • S26 (315332) Q2(c) — 4/6M)

![Software Testing Life Cycle (STLC) — 6-Phase Flow](assets/stlc-software-testing-life-cycle.png)
*(Fig 4.1: Software Testing Life Cycle (STLC) — 6-Phase Sequential Quality Pipeline)*

**Model Answer:**
> **The 6 Phases of STLC:**
> 1. **Requirement Analysis:** Testers analyze SRS to identify testable features and prepare the Requirements Traceability Matrix (RTM).
> 2. **Test Planning:** QA Lead authors the IEEE 829 Test Plan defining scope, strategy, tools, schedule, and resource allocations.
> 3. **Test Case Design:** QA engineers write detailed test cases (Positive, Negative, Boundary) with inputs and expected results.
> 4. **Test Environment Setup:** QA hardware, test servers, databases, and automated testing tools are provisioned and verified with smoke tests.
> 5. **Test Execution & Defect Logging:** Testers run test cases, record Pass/Fail status, log defects in Jira/Bugzilla, and re-test fixes.
> 6. **Test Closure:** Exit criteria evaluated; defect density and DRE calculated; final Test Summary Report (TSR) published.

---

### Q30. Explain Defect Life Cycle with a State Machine Diagram. (Unit 5 • CO5) (Tier 1 #1 Most Repeated Question • 9x Exam Repeater: S26 (315332) Q2(d), S25 (22518) Q3(b), W24 (22518) Q3(b), S24 (22518) Q5(a), W23 (22518) Q3(a), S23 (22518) Q3(a), S22 (22518) Q2(a), W24 Q1(a), S23 Q1(b) — 4/6M)

![Complete Defect Life Cycle State Machine](assets/defect-life-cycle.png)
*(Fig 5.4A: Comprehensive Defect Life Cycle — State Transitions and Triage Gates)*

**Model Answer:**
> **The 10 States of Defect Life Cycle:**
> 1. **New:** Defect is logged for the first time by the tester in Jira.
> 2. **Assigned:** QA Lead validates bug and assigns it to the responsible developer.
> 3. **Open:** Developer investigates root cause and analyzes code.
> 4. **Fixed:** Developer makes code changes, passes local tests, and commits fix.
> 5. **Pending Retest:** Build deployed to QA staging server.
> 6. **Retest:** Tester re-runs original test case on the updated build.
> 7. **Verified:** Tester confirms bug is resolved and feature works as expected.
> 8. **Closed:** Fix verified successfully; defect officially closed.
> 9. **Reopened:** Defect still recurs or caused a regression; sent back to Open.
> 10. **Rejected:** Developer demonstrates bug is invalid according to SRS (*"Not a Bug"*).

---

### Q31. Prepare a Test Plan for an Online Shopping Application. (Unit 5 • CO5) (Tier 1 Must-Master 5x • S26 (315332) Q4(d), W25 (315332) Q4(e), S24 (22518) Q1(e)/Q3(b), W23 (22518) Q1(d)/Q4(a), S23 (22518) Q2(b) — 4/6M)
**Model Answer:**
> **IEEE 829 Test Plan for Online Shopping System:**
> - **Test Plan Identifier:** `TP_ESHOP_2026_V1`
> - **Introduction:** Test plan to verify functional accuracy of e-commerce checkout and payment gateway.
> - **Test Items:** Shopping Cart v2.4, Discount Engine v1.1, Razorpay Payment Gateway API v3.0.
> - **Features to be Tested:** Add to cart, Remove item, Apply promo code, OTP authentication, Order placement.
> - **Features Not to be Tested:** Warehouse inventory backend sync (Phase 2), Third-party courier tracking.
> - **Approach:** Automated API testing via Postman + Automated UI regression via Selenium WebDriver.
> - **Pass / Fail Criteria:** Pass: 100% Critical test cases pass, zero blocker bugs. Fail: $>1$ High severity bug open.
> - **Suspension Criteria:** Database connectivity failure or server downtime $>15$ minutes.
> - **Deliverables:** Test Plan, Test Cases, Defect Reports, Test Summary Report (TSR).
> - **Environmental Needs:** Windows 11 / Ubuntu QA servers, Chrome / Safari browsers, MySQL test database.

---

### Q32. Explain the V-Model of Testing with a neat diagram. (Unit 4 • CO4) (Tier 1 High-Yield • W24 (22518) Q3(a), S23 (22518) Q5(a), TLO 4.6 — 4/6M)

![The V-Model](assets/v-model.png)
*(Fig 2.4: The V-Model — Verification and Validation Mapping)*

**Model Answer:**
> The **V-Model (Verification and Validation Model)** pairs every development activity on the **left arm** with a corresponding testing activity on the **right arm**:
> 
> | Left Arm: Development (Verification) | Right Arm: Testing (Validation) | Core Verification Focus |
> | :--- | :--- | :--- |
> | **Requirements Analysis** | **Acceptance Testing (UAT)** | Validates compliance with user business expectations. |
> | **System Design** | **System Testing** | Validates complete functional and non-functional SRS. |
> | **High-Level Architecture Design** | **Integration Testing** | Verifies module interfaces, APIs, and communication. |
> | **Low-Level Module Design** | **Unit Testing** | Verifies internal algorithms, loops, and logic branches. |
> | **Coding (Vertex of the 'V')** | **Code Review / Static Analysis** | Verifies language syntax standards and code health. |

---

### Q33. Describe the 8 Quality Characteristics of a Good SRS. (Unit 2 • CO2) (Tier 1 High-Yield • S23 (22413) Q1(c), TLO 2.2 — 2/4M)
**Model Answer:**
> 1. **Correct:** Accurately represents the real-world operational needs of stakeholders.
> 2. **Unambiguous:** Every requirement statement has **exactly one single logical interpretation**.
> 3. **Complete:** Specifies all functional, non-functional, interface, and error-handling requirements.
> 4. **Consistent:** No two requirement statements contradict each other.
> 5. **Verifiable (Testable):** Every requirement can be verified by a concrete test case or quantified metric.
> 6. **Modifiable:** Well-indexed and structured so changes do not corrupt document consistency.
> 7. **Traceable:** Requirements uniquely tagged (`REQ-01`) with backward and forward traceability.
> 8. **Ranked for Importance / Stability:** Classified by priority (High, Medium, Low) to enable phased releases.

---

### Q34. Describe the 5 CMMI Maturity Levels with a neat diagram. (Unit 4 • CO4) (Tier 1 Must-Master 4x • W25 (315332) Q3(d), S24 (22413) Q2(d), W23 (22413) Q6(b), S22 (22413) Q2(d) — 4/6M)

![The Five Levels of CMMI Maturity](assets/cmmi-5-maturity-levels.png)

**Model Answer:**
> 1. **Level 1 (Initial):** Processes are ad-hoc, chaotic, and reactive. Success depends strictly on individual heroism. No formal engineering procedures exist.
> 2. **Level 2 (Managed):** Basic project management disciplines established at project level: planning, requirements tracking, and configuration control.
> 3. **Level 3 (Defined):** Processes are standardized, documented, and consistently practiced across the entire organization.
> 4. **Level 4 (Quantitatively Managed):** Software processes and product quality are measured and controlled using statistical and quantitative methods.
> 5. **Level 5 (Optimizing):** Focus on continuous process improvement and proactive defect prevention using quantitative feedback and innovative technologies.

---

### Q35. Explain Generic Software Process Framework Activities with a suitable diagram. (Unit 1 • CO1) (Tier 1 Must-Master 4x • S26 (315332) Q6(b), S25 (22413) Q3(a), S24 (22413) Q3(a), S22 (22413) Q5(a) — 4/6M)
**Model Answer:**

![Generic Process Framework Activities](assets/generic-process-framework.png)
*(Fig: Generic Process Framework — 5 Framework Activities & Surrounding Umbrella Activities)*

> A generic process framework establishes the foundation for a complete software engineering process by identifying a small number of framework activities that are applicable to all software projects:
>
> 1. **Communication:** Heavy collaboration and requirements gathering with customer and stakeholders to understand system objectives and define features.
> 2. **Planning:** Establishes the engineering work plan; describes technical risks, resource needs, work tasks, work products, and project schedule.
> 3. **Modeling:** Creation of models (requirements analysis models and software designs) that allow developer and customer to understand requirements and architecture.
> 4. **Construction:** Combines code generation (either manual or automated) and testing (unit, integration) required to uncover errors.
> 5. **Deployment:** The software (as a complete entity or partially completed increment) is delivered to the customer who evaluates it and provides feedback.
>
> *Linear / Iterative Progression:* $\text{Communication} \longrightarrow \text{Planning} \longrightarrow \text{Modeling} \longrightarrow \text{Construction} \longrightarrow \text{Deployment}$.
>
> *Umbrella Activities:* Run concurrently across all five framework activities: Software Project Tracking & Control, Risk Management, Software Quality Assurance (SQA), Formal Technical Reviews (FTR), Measurement, Software Configuration Management (SCM), Reusability Management, Work Product Preparation.

---

### Q36. Explain the 4 P's of Management Spectrum. (Unit 3 • CO3) (Tier 1 Must-Master 7x • W25 (315332) Q3(c), S25 (22413) Q2(c), W24 (22413) Q2(c), S24 (22413) Q2(c), W23 (22413) Q2(c), S23 (22413) Q2(c), S22 (22413) Q1(d) — 4M)
**Model Answer:**
> Effective software project management focuses on the **4 P's of the Management Spectrum** in order of priority:
>
> 1. **People (The Most Critical Asset):**
>    - Software development is an intensely human activity.
>    - Stakeholders include: Senior Managers, Project (Technical) Managers, Developers/Practitioners, Customers, and End Users.
>    - Requires effective team structure (e.g., Democratic decentralized, Controlled centralized, Controlled decentralized).
> 2. **Product (The Deliverable):**
>    - Before a project can be planned, product objectives and scope must be established.
>    - Scope identifies data, functions, behavior, performance, and constraints bounding the product.
> 3. **Process (The Framework):**
>    - Provides the comprehensive framework from which a comprehensive plan for software development can be established.
>    - Selected process model (Waterfall, Incremental, Agile/Scrum) must be populated with specific work tasks, milestones, and deliverables.
> 4. **Project (The Execution):**
>    - Involves managing the complexity of planning, monitoring, and controlling work tasks.
>    - Common reasons for project failure: unrealistic deadlines, scope creep, lack of user involvement, poor risk management.

---

### Q37. Explain the Translation of Requirement Model into Design Model with a neat diagram. (Unit 2 • CO2) (Tier 1 Must-Master 5x • S26 (315332) Q4(b), S25 (22413) Q5(b), S24 (22413) Q6(b), W23 (22413) Q6(a), S22 (22413) Q5(b) — 4/6M)
**Model Answer:**

![Translating Requirement Model into Design Model](assets/translating-req-to-design.png)
*(Fig: Translation of Analysis/Requirement Model into Software Design Model — Pressman Architecture)*

> The requirement model (analysis model) serves as the direct technical foundation for creating the design model. Each analysis element maps directly into an architectural design dimension:
>
> 1. **Data / Class Design (from Class-based Elements & ERDs):**
>    - Transforms analysis classes and data dictionaries into database schemas, data structures, and software class definitions.
> 2. **Architectural Design (from Flow-Oriented Elements - DFDs & Use Cases):**
>    - Defines the major structural relationships among software subsystem components and design patterns (e.g., Layered, Client-Server, MVC).
> 3. **Interface Design (from Scenario-based Elements - Use Cases & Swimlane Diagrams):**
>    - Describes how software communicates within itself, with external systems, and with human users (UI layout, API signatures, navigation trees).
> 4. **Component-Level Design (from Behavioral Elements - State Diagrams & Sequence Diagrams):**
>    - Transforms analysis structural elements into procedural, algorithmic descriptions of operational software components.

---

### Q38. Explain any four core principles of good planning. (Unit 1 • CO1) (Tier 1 High-Yield 4x • W25 (315332) Q4(b), S25 (22413) Q3(b), S24 (22413) Q3(b), S22 (22413) Q1(b) — 4M)
**Model Answer:**
> Software planning provides a roadmap for the technical journey. Four essential principles of effective planning are:
>
> 1. **Understand project scope before planning:** You cannot plan a project unless you understand *what* is to be built, the functional requirements, constraints, and project boundaries.
> 2. **Involve stakeholders in planning:** Customers, end users, developers, and managers must collaborate; customer expectations regarding schedule and features must be aligned with developer capabilities.
> 3. **Recognize that planning is iterative:** A software plan is not set in stone; as the project progresses, requirements evolve, unexpected risks arise, and the plan must be refined and updated accordingly.
> 4. **Estimate based on what you know:** Sizing and effort estimates (LOC, FP, COCOMO) must be rooted in realistic historical data and technical understanding rather than wishful thinking.

---

### Q39. Define Risk and explain the classification and types of Software Risks. (Unit 3 • CO3) (Tier 1 High-Yield 5x • S26 (315332) Q1(e), W25 (315332) Q1(c), W24 (22413) Q1(d), W23 (22413) Q1(d), S23 (22413) Q1(d) — 2/4M)
**Model Answer:**
> **Definition:** A **Software Risk** is an uncertain future event or condition that, if it occurs, has a negative impact on project objectives (schedule, budget, quality, or scope).
> Quantitative Risk Exposure: $\mathbf{RE = P \times C}$ (where $P$ = probability, $C$ = impact/cost of loss).
>
> **Major Classification Categories:**
> 1. **Project Risks:** Threaten the project timeline or budget (e.g., staff turnover, loss of experienced developers, unrealistic deadlines).
> 2. **Technical Risks:** Threaten the quality and timeliness of the software product (e.g., using unproven bleeding-edge technology, ambiguous requirements, hardware interface constraints).
> 3. **Business Risks:** Threaten the commercial viability of the software (e.g., building a product nobody wants, competitor releasing a better product first, budget cuts from upper management).
> 4. **Known vs Predictable vs Unpredictable Risks:**
>    - *Known Risks:* Uncovered after careful evaluation of project plan and technical environment (e.g., unrealistic delivery date).
>    - *Predictable Risks:* Extrapolated from past project experience (e.g., staff turnover, poor communication).
>    - *Unpredictable Risks:* True "joker" events that cannot be anticipated in advance (e.g., sudden vendor bankruptcy, legal regulatory change).

---

### Q40. Explain Test Summary Report (TSR) and state its standard contents. (Unit 5 • CO5) (Tier 1 High-Yield 2x • W25 (315332) Q1(f), W23 (22518) Q1(e) — 2/4M)
**Model Answer:**
> **Definition:** A **Test Summary Report (TSR)** is the final formal deliverable produced at the conclusion of the Software Testing Life Cycle (STLC). It synthesizes test execution activities, evaluates overall product quality against exit criteria, and provides the formal sign-off recommendation for deployment.
>
> **Essential Contents of a Standard TSR (IEEE 829 Format):**
> 1. **Test Report Identifier:** Unique ID and release version (e.g., `TSR_ESHOP_V2.4`).
> 2. **Summary of Testing Activities:** Total duration, number of testing cycles executed, scope covered vs omitted.
> 3. **Variances / Deviations:** Any deviations from the original Test Plan with technical justification.
> 4. **Test Execution Statistics:**
>    - Total Test Cases Planned vs Executed vs Passed vs Failed vs Blocked.
>    - Execution Percentage and Pass Rate ($\ge 95\%$).
> 5. **Defect Summary & Metrics:**
>    - Total defects logged categorized by Severity (Critical, Major, Minor) and Status (Closed, Deferred).
>    - Calculated Defect Density ($\text{Defects/KLOC}$) and Defect Removal Efficiency ($\text{DRE } \ge 90\%$).
> 6. **Assessment of Exit Criteria & Release Recommendation:** Formal statement indicating whether the software is **Fit for Release** to Production/Client.

---

### Q41. Explain the four levels of testing: Unit, Integration, System, and Acceptance Testing. (Unit 4 • CO4) (Tier 1 Must-Master 2x • S26 (315332) Q1(b), S24 (22518) Q4(e) — 4/6M)
**Model Answer:**
> Testing is conducted hierarchically across four ascending structural levels:
>
> 1. **Unit Testing:**
>    - Tests the smallest testable units of software (individual functions, methods, subroutines, or classes) in isolation.
>    - Conducted primarily by **developers** using White-Box testing techniques and testing frameworks (JUnit, NUnit, PyTest).
> 2. **Integration Testing:**
>    - Tests the interfaces and data communication between integrated modules or subsystems.
>    - Uncovers interface errors, parameter mismatches, and data corruption.
>    - Approaches: **Top-Down** (uses Stubs) and **Bottom-Up** (uses Drivers), or Big-Bang.
> 3. **System Testing:**
>    - Tests the completely integrated software application as a whole to verify compliance with written SRS requirements.
>    - Conducted by **independent QA teams** in a dedicated QA environment.
>    - Covers both functional and non-functional requirements (security, performance, recovery).
> 4. **Acceptance Testing (UAT):**
>    - Conducted by the **client, end-users, or business stakeholders** to verify that the software satisfies actual business workflows.
>    - Types: **Alpha Testing** (conducted at developer site with controlled users) and **Beta Testing** (conducted at client's real operational site with actual end-users).

---

### Q42. Describe the characteristics of Software that distinguish it from Hardware. (Unit 1 • CO1) (Tier 1 High-Yield 4x • S25 (22413) Q1(a), S24 (22413) Q1(a), W23 (22413) Q1(b), S23 (22413) Q2(a) — 2/4M)
**Model Answer:**
> Software possesses unique intrinsic characteristics that fundamentally differentiate it from physical hardware products:
>
> 1. **Software is engineered or developed, it is not manufactured in the classical sense:** Although both activities require quality, software manufacturing problems do not exist. Software costs are concentrated in engineering/design, not in physical reproduction (duplicating software is near-zero cost).
> 2. **Software doesn't "wear out":** Hardware exhibits a bathtub curve where failure rates increase over time due to physical friction, dust, and environmental wear. Software failure rates, however, spike due to changes/patches introducing regressions, not physical deterioration.
> 3. **Most software continues to be custom built, rather than assembled from existing components:** Hardware engineering uses standard off-the-shelf IC chips and connectors; software engineering has historically struggled with component reusability, though modern component libraries are improving this.
> 4. **Software is malleable and intangible:** Software has no physical weight, volume, or physical form. It is easy to change, which makes it flexible but also introduces unexpected side effects and instability if not strictly controlled.

---

### Q43. Explain the basic principles of Project Scheduling. (Unit 3 • CO3) (Tier 1 Must-Master 4x • S26 (315332) Q4(e), S25 (22413) Q4(e), W23 (22413) Q2(d), S22 (22413) Q4(e) — 4M)
**Model Answer:**
> Software project scheduling allocates estimated effort across planned SDLC framework activities. Seven core principles of project scheduling are:
>
> 1. **Compartmentalization:** Decompose the project into discrete, manageable activities, work tasks, and actions with distinct boundaries.
> 2. **Interdependency:** Identify sequential relationships and dependencies among compartmentalized tasks (which tasks must precede, succeed, or run in parallel).
> 3. **Time Allocation:** Assign realistic start and end dates, working days, and effort (person-months) to each specific task.
> 4. **Effort Validation:** Ensure that allocated resources (staff size $\times$ duration) match the total project size estimation (LOC/FP/COCOMO).
> 5. **Defined Responsibilities:** Every scheduled task must be explicitly assigned to a specific team member or role.
> 6. **Defined Outcomes:** Every scheduled task must produce a tangible work product or deliverable (e.g., SRS, architectural diagram, test suite).
> 7. **Defined Milestones:** Establish review checkpoints where work product quality is formally evaluated before moving forward (e.g., Code Freeze, Milestone sign-off).

---

### Q44. Design Test Cases for User Login Window / Authentication Screen. (Unit 4 • CO4) (Tier 1 Practical Archetype • 4/6 Marks)
**Model Answer:**

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_LOG_01` | **Valid login credentials** | User account exists; Login screen open | 1. Enter valid username<br>2. Enter valid password<br>3. Click 'Login' | User: `student12`<br>Pass: `Pass@2026` | Successfully authenticated; redirected to User Dashboard | Authenticated; Dashboard loaded | **PASS** |
| `TC_LOG_02` | **Invalid password with valid user** | User account exists | 1. Enter valid username<br>2. Enter wrong password<br>3. Click 'Login' | User: `student12`<br>Pass: `WrongPass` | Access denied; error displayed: *"Invalid username or password"* | Error shown; fields cleared | **PASS** |
| `TC_LOG_03` | **Blank username and password** | Login screen open | 1. Leave fields empty<br>2. Click 'Login' | User: `""`<br>Pass: `""` | Form validation triggers; warning: *"Username and password are required"* | Validation alert displayed | **PASS** |
| `TC_LOG_04` | **Password masking / hidden text** | Login screen open | 1. Type password in field | Pass: `Secret123` | Characters masked with dots (`••••••••`) with toggle icon | Characters masked properly | **PASS** |
| `TC_LOG_05` | **SQL Injection input validation** | Login screen open | 1. Enter SQL payload in username<br>2. Click 'Login' | User: `' OR '1'='1`<br>Pass: `' OR '1'='1` | Input sanitized; login rejected; no database leak | Rejected; invalid syntax warning | **PASS** |
| `TC_LOG_06` | **Account lockout after 3 failures** | User account active | 1. Enter wrong password 3 consecutive times | User: `student12`<br>Pass: `BadPass` (x3) | Account locked for 15 minutes; warning: *"Too many failed attempts"* | Account locked; alert shown | **PASS** |

---

### Q45. Design Test Cases for ATM Cash Withdrawal System. (Unit 4 • CO4) (Tier 1 Practical Archetype • 4/6 Marks)
**Model Answer:**

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_ATM_01` | **Successful withdrawal** | Card inserted; Balance = ₹10,000 | 1. Enter PIN `1234`<br>2. Select 'Withdrawal'<br>3. Enter ₹2,000<br>4. Confirm | PIN: `1234`<br>Amount: `₹2,000` | Cash dispensed (₹2000); receipt printed; balance updated to ₹8,000 | Cash dispensed; balance ₹8,000 | **PASS** |
| `TC_ATM_02` | **Incorrect PIN entry (Lockout)** | Card inserted; valid card | 1. Enter wrong PIN 3 times | PIN: `9999` (3x) | Card retained or blocked for 24 hours; screen: *"PIN limit exceeded"* | Card blocked; alert shown | **PASS** |
| `TC_ATM_03` | **Non-multiple amount withdrawal** | Valid PIN; Balance = ₹10,000 | 1. Enter amount not multiple of ₹100/₹500 | Amount: `₹1,275` | Transaction rejected; error: *"Please enter amount in multiples of ₹100 or ₹500"* | Error displayed; re-prompted | **PASS** |
| `TC_ATM_04` | **Insufficient account balance** | Valid PIN; Balance = ₹1,500 | 1. Request withdrawal of ₹5,000 | Amount: `₹5,000` | Transaction declined; error: *"Insufficient funds in your account"* | Declined; no cash dispensed | **PASS** |
| `TC_ATM_05` | **Exceed daily withdrawal limit** | Valid PIN; Daily limit = ₹25,000 | 1. Request withdrawal of ₹30,000 | Amount: `₹30,000` | Transaction declined; error: *"Daily withdrawal limit of ₹25,000 exceeded"* | Declined; error shown | **PASS** |
| `TC_ATM_06` | **ATM Cash Vault empty** | Valid PIN; Balance = ₹20,000; ATM Cash = ₹500 | 1. Request withdrawal of ₹2,000 | Amount: `₹2,000` | Transaction cancelled; message: *"Unable to dispense cash, please visit nearby ATM"* | Cancelled; card ejected safely | **PASS** |

---

### Q46. Design Test Cases for Hospital Patient Appointment Booking System. (Unit 4 • CO4) (Tier 1 Practical Archetype • 4/6 Marks)
**Model Answer:**

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_HOSP_01` | **Book available doctor appointment** | Patient registered; Doctor Dr. Mehta available | 1. Select Dr. Mehta<br>2. Select tomorrow 10:00 AM<br>3. Confirm | Date: `Tomorrow`<br>Slot: `10:00 AM` | Appointment confirmed; unique `APT-ID` generated; SMS sent | Confirmed; APT-ID displayed | **PASS** |
| `TC_HOSP_02` | **Attempt selecting past date** | Booking calendar open | 1. Select yesterday's date | Date: `Yesterday` | Past dates are disabled / grayed out; cannot be selected | Past dates disabled | **PASS** |
| `TC_HOSP_03` | **Duplicate booking on same slot** | Dr. Mehta 10:00 AM is already booked | 1. Attempt selecting 10:00 AM slot | Slot: `10:00 AM (Red)` | Slot is marked disabled/occupied; tooltip: *"Slot Already Booked"* | Slot disabled | **PASS** |
| `TC_HOSP_04` | **Emergency appointment walk-in** | Doctor schedule full | 1. Receptionist flags 'Emergency'<br>2. Assign to Duty Doctor | Flag: `Emergency`<br>Dept: `ICU/ER` | Emergency ticket assigned with highest queue priority | Emergency token issued | **PASS** |
| `TC_HOSP_05` | **Invalid contact phone number** | Appointment form open | 1. Enter 7-digit mobile number<br>2. Click 'Submit' | Mobile: `9876543` | Validation error: *"Please enter a valid 10-digit mobile number"* | Validation error displayed | **PASS** |
| `TC_HOSP_06` | **Appointment cancellation & slot release** | Active appointment exists | 1. Click 'Cancel Appointment'<br>2. Confirm cancellation | APT: `APT-1042` | Appointment cancelled; refund initiated; slot becomes Green (Available) | Cancelled; slot released | **PASS** |

---

### Q47. Model a UML Use Case Diagram for Library Management System. (Unit 2 • CO2) (Tier 1 Practical Archetype 5x • 4/6 Marks)
**Model Answer:**

![UML Use Case Diagram - Library Management System](assets/use-case-library-management.png)
*(Fig: Authentic UML Use Case Diagram for Library Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

```text
               +--------------------------------------------------------------+
               |                LIBRARY MANAGEMENT SYSTEM                     |
               |                                                              |
               |        ( Search Book Catalog )                               |
               |              ^                                               |
  +---------+  |              | <<include>>                                   |
  |         |--+-----> ( Issue Book ) -------------------> ( Check Due Date ) |
  | Student |--+              |                                               |
  | (Member)|  |              v <<extend>>                                    |  +-----------+
  +---------+  |         ( Calculate Fine ) <---------------+                 |  |           |
               |              |                             |                 |--| Librarian |
               |              v <<include>>                 |                 |  +-----------+
               |         ( Pay Fine & Issue Receipt )       |                 |
               |                                            |                 |
  +---------+  |                                            |                 |
  | Faculty |--+-----> ( Reserve Book )                     |                 |
  | (Member)|  |                                            |                 |
  +---------+  |                                            |                 |
               |       ( Return Book ) ---------------------+                 |
               |                                                              |
               |       ( Manage Book Catalog ) <------------------------------+
               |       ( Manage Member Accounts ) <---------------------------+
               +--------------------------------------------------------------+
```

> **Detailed Architectural Breakdown (MSBTE 4/6 Mark Marking Scheme):**
> 1. **System Boundary:** A rectangular boundary enclosing internal automated library processes.
> 2. **Actors (3 External Roles):**
>    - **Student (Primary Actor):** Searches books, borrows books, returns books, pays late fines.
>    - **Faculty (Primary Actor):** Borrows books with extended loan period, requests journal acquisition.
>    - **Librarian (Secondary Actor):** Validates book issue/return, updates catalog, registers new members, generates library usage reports.
> 3. **Core Use Cases:**
>    - `Search Book Catalog`, `Issue Book`, `Return Book`, `Reserve Book`, `Calculate Fine`, `Pay Fine`, `Update Book Records`, `Manage Members`.
> 4. **Stereotyped Relationships:**
>    - **`<<include>>` (Mandatory):**
>      - `(Issue Book) -.->|<<include>>| (Check Member Due Limit)` — An issue unconditionally verifies if the student owes past books or fines.
>      - `(Pay Fine) -.->|<<include>>| (Issue Payment Receipt)` — Fine collection unconditionally generates an invoice.
>    - **`<<extend>>` (Conditional):**
>      - `(Calculate Fine) -.->|<<extend>>| (Return Book)` — Calculating a fine extends returning a book only when the book is returned past the 14-day deadline!

---

### Q48. Draw Context Level (Level 0) DFD and Level 1 DFD for Hospital Management System. (Unit 2 • CO2) (Tier 1 Practical Archetype 7x • 4/6 Marks)
**Model Answer:**

![Hospital Management System DFD (Level 0 & Level 1)](assets/dfd-hospital-management-system.png)
*(Fig: Authentic Data Flow Diagram (DFD) — Level 0 Context & Level 1 Detailed Architecture for Hospital Management System)*

#### A. Context Level (Level 0) DFD — System Boundary Overview:
```text
  +---------+            Patient Details & Symptoms             +--------------------+
  |         | ------------------------------------------------> |                    |
  | Patient | <------------------------------------------------ |                    |
  |         |            Appointment Token & Bill               |                    |
  +---------+                                                   |        0.0         |
                                                                |      HOSPITAL      |
  +---------+            Doctor Consultation & Rx               |     MANAGEMENT     |
  |         | <------------------------------------------------ |       SYSTEM       |
  | Doctor  | ------------------------------------------------> |                    |
  |         |            Diagnosis & Medical Orders             |                    |
  +---------+                                                   |                    |
                                                                |                    |
  +---------+            Prescription & Medicine Request        |                    |
  | Pharmacy| <------------------------------------------------ |                    |
  | Staff   | ------------------------------------------------> |                    |
  +---------+            Medicine Dispense & Stock Update       +--------------------+
```

#### B. Level 1 DFD — Detailed Sub-Processes & Data Stores:
```text
                        +----------------------------+
                        | 1.0 Patient Registration   | <--- Patient Details
                        |     & Triage Management    | ---> Token / Patient ID
                        +----------------------------+
                                     |
                                     v
                        [ D1: Patient Records Database ]
                                     |
                                     v
                        +----------------------------+
     Doctor Schedule -> | 2.0 Appointment Booking    | ---> Appointment Slip
                        |     & Doctor Consultation  |
                        +----------------------------+
                                     |
                       Diagnosis & Prescription
                                     |
                                     v
                        [ D2: Medical Records / Rx Store ]
                                     |
                   +-----------------+-----------------+
                   |                                   |
                   v                                   v
    +------------------------------+    +------------------------------+
    | 3.0 Pharmacy & Medicine      |    | 4.0 Patient Billing &        |
    |     Dispensing Management    |    |     Invoicing Processing     |
    +------------------------------+    +------------------------------+
                   |                                   |
                   v                                   v
    [ D3: Pharmacy Inventory Store ]     [ D4: Billing & Accounts Ledger]
                   |                                   |
                   v                                   v
             Medicine Stock                      Final Receipt to Patient
```

- **Symbols Used:**
  - **Process Circles / Rounded Boxes:** `1.0, 2.0, 3.0, 4.0`
  - **External Entities (Rectangles):** Patient, Doctor, Pharmacy Staff.
  - **Data Stores (Open-ended parallel lines):** `D1, D2, D3, D4`.
  - **Data Flows (Directed Arrows):** Labeled information streams.

---

### Q49. Explain the Defect Severity vs Priority Matrix with Real-World Examples. (Unit 5 • CO5) (Tier 1 Must-Master • 4/6 Marks)
**Model Answer:**

```text
                     HIGH PRIORITY                          LOW PRIORITY
           +--------------------------------------+--------------------------------------+
           | QUADRANT 1:                          | QUADRANT 2:                          |
           | HIGH SEVERITY + HIGH PRIORITY        | HIGH SEVERITY + LOW PRIORITY         |
    H      |                                      |                                      |
    I      | - System completely crashed.         | - Severe data corruption or crash,   |
    G      | - Critical core function blocked.    |   but occurs in extremely rare,      |
    H      | - Must be fixed IMMEDIATELY!         |   unsupported edge configurations.   |
           |                                      |                                      |
   SEV     | Example: Payment Gateway throws 500  | Example: Application crashes only if |
           | error on clicking 'Pay Now'. Users   | a user runs Windows 98 with Arabic   |
           | cannot make purchases!               | language pack active.                |
           +--------------------------------------+--------------------------------------+
           | QUADRANT 3:                          | QUADRANT 4:                          |
           | LOW SEVERITY + HIGH PRIORITY         | LOW SEVERITY + LOW PRIORITY          |
    L      |                                      |                                      |
    O      | - Software functions properly.       | - Minor cosmetic, aesthetic, or      |
    W      | - But causes brand damage, legal,    |   formatting blemish.                |
           |   or massive public embarrassment!   | - Can be fixed in future updates.    |
   SEV     |                                      |                                      |
           | Example: Company Name misspelled as  | Example: A 2-pixel button alignment  |
           | "Mocrosoft" on the main corporate    | shift on the deep 'About Us' legal   |
           | homepage!                            | copyright page.                      |
           +--------------------------------------+--------------------------------------+
```

- **Examiner Scoring Summary:**
  1. **Severity** = Technical & operational damage inflicted on the application (Evaluated by **Tester**).
  2. **Priority** = Urgency of fixing the defect from a commercial business standpoint (Evaluated by **Product Owner / Manager**).

---

### Q50. Draw Context Level (Level 0) DFD and Level 1 DFD for ATM Banking System. (Unit 2 • CO2) (Tier 1 Practical Archetype 7x • 4/6 Marks)
**Model Answer:**

![ATM Banking System DFD (Level 0 & Level 1)](assets/dfd-atm-banking-system.png)
*(Fig: Authentic Data Flow Diagram (DFD) — Level 0 Context & Level 1 Detailed Architecture for ATM Banking System)*

#### A. Context Level (Level 0) DFD:
```text
  +----------+               Card Details & PIN Entry            +--------------------+
  |          | ------------------------------------------------> |                    |
  | Customer | <------------------------------------------------ |                    |
  |          |              Cash & Transaction Receipt           |        0.0         |
  +----------+                                                   |    ATM BANKING     |
                                                                 |       SYSTEM       |
  +----------+               Account Validation & Auth           |                    |
  | Bank     | <------------------------------------------------ |                    |
  | Core DB  | ------------------------------------------------> |                    |
  +----------+               Account Balance & Approval          +--------------------+
```

#### B. Level 1 DFD:
```text
   Card & PIN Entry
          |
          v
  +--------------------------------+
  | 1.0 Verify Card & PIN Security | <---> [ D1: Customer Account & PIN Store ]
  +--------------------------------+
          |
     Auth Success
          |
          +-------------------------------+-------------------------------+
          |                               |                               |
          v                               v                               v
  +-----------------------+   +-----------------------+   +-----------------------+
  | 2.0 Balance Inquiry   |   | 3.0 Cash Withdrawal   |   | 4.0 Mini-Statement    |
  |     Processing        |   |     Processing        |   |     Generation        |
  +-----------------------+   +-----------------------+   +-----------------------+
          |                               |                               |
          |                  Verify Bal. & Deduct Amount                  |
          |                               |                               |
          +----------------------> [ D1: Account Store ] <----------------+
                                          |
                              Deduct Dispensed Currency
                                          |
                                          v
                               [ D2: Cash Vault Inventory ]
                                          |
                                          v
                             +--------------------------+
                             | 5.0 Dispense Currency    | ---> Cash to Customer
                             |     & Print Receipt      | ---> Printed Receipt
                             +--------------------------+
```

- **Data Stores:**
  - `D1: Customer Account & Card Authentication Database`
  - `D2: ATM Physical Cash Vault Inventory & Dispenser Status`
  - `D3: Central Banking Audit & Transaction Journal`

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver]]
- 📊 **PYQ Audit:** [[Software Engineering and Testing/SET - PYQ & Current Syllabus Audit|SET PYQ & Syllabus Audit]]
