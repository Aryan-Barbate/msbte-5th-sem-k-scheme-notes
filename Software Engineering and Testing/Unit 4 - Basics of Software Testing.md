---
title: "Unit IV: Basics of Software Testing"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
unit_no: 4
weightage_marks: 14
learning_hours: 8
tags:
 - msbte
 - software-testing
 - unit4
 - stlc
 - v-model
 - white-box
 - black-box
 - cmmi
 - six-sigma
 - 5th-sem
 - diploma
---

# 🧪 Unit - IV Basics of Software Testing

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 14 Marks (R: 2, U: 4, A: 8)
> - **Learning Hours:** 08 Hours
> - **Course Outcome:** CO4 — Apply different software testing types to ensure the quality of software product.
> - **MSBTE Syllabus Topics:**
> - **4.1 Software testing, objective of testing, software testing life cycle (STLC)**
> - **4.2 Failure, fault, error, defect, bug terminology**
> - **4.3 Test case, when to start and stop testing**
> - **4.4 Quality assurance, quality control and verification - validation, Quality evaluation standards: Six sigma, CMMI levels**
> - **4.5 Static and dynamic testing**
> - **4.6 The box approaches: Compare white box testing, black box testing**
> - **4.7 Levels of testing: Unit testing, integration testing, system testing, acceptance testing**
> - **Primary Reference:** *Software Engineering: A Practitioner's Approach*, 7th Ed., Ch. 17–18.
> - **Connected Units:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[SET - PYQ & Current Syllabus Audit|🎯 Master PYQ & Current Syllabus Audit]], [[Unit 2 - Software Requirement, Modeling and Design]], [[Unit 5 - Test and Defect Management]], [[MSBTE Important Question Bank & Model Answers]].

> [!tip] 🎯 Unit IV: Authoritative PYQ Master Exam Mapping Grid (Current K-Scheme & Compatible Papers)
> **Syllabus Coverage:** MSBTE K-Scheme 315332 + Filtered Repeated PYQ Evidence (S26, W25, S25, W24, S24, W23, S23, S22).
> **Paper Codes:** `315332` = Current SET Subject | `22413` = Old Software Engineering | `22518` = Old Software Testing
> **Session Abbreviations:** `S26` = Summer 2026 | `W25` = Winter 2025 | `S25` = Summer 2025 | `W24` = Winter 2024 | `S24` = Summer 2024 | `W23` = Winter 2023 | `S23` = Summer 2023 | `S22` = Summer 2022
> **Unit Weightage:** 14 Marks (R: 2, U: 4, A: 8) | **Weightage Share:** 20.00% of Theory Paper
> 
> | # | Important Examination Question | Marks | Verified Exam Session Appearances & Paper Codes | Target Note Section | Priority Status |
> |:---:|---|:---:|---|---|:---:|
> | **1** | Define Software Testing and explain its objectives. | **2M / 4M** | S24 (22518) Q1(a), W23 (22518) Q1(c) | [Definition & Objectives](#41-software-testing-objective-of-testing-software-testing-life-cycle-stlc) | ⚡ High Yield (2x) |
> | **2** | Explain Software Testing Life Cycle (STLC) with its phases. | **4M / 6M** | S26 (315332) Q2(c) | [STLC 6 Phases](#software-testing-life-cycle-stlc) | 🌟 **Highest Priority** |
> | **3** | Define and differentiate Failure, Fault, Error, Defect and Bug. | **2M / 4M** | W25 (315332) Q1(e), S25 (22518) Q1(a), W23 (22518) Q1(b), S23 (22518) Q1(g), S22 (22518) Q1(d) | [Defect Terminology](#42-failure-fault-error-defect-bug-terminology) | 🌟 **Highest Priority (5x)** |
> | **4** | Explain Test Case and prepare test cases for a given application. | **4M / 6M** | S26 (315332) Q3(c), S26 (315332) Q6(c), W24 (22518) Q5(a), W24 (22518) Q6(a), S23 (22518) Q5(a), S23 (22518) Q5(b), S23 (22518) Q6(a), S22 (22518) Q5(a), S22 (22518) Q6(a) | [Test Case Design & Preparation](#43-test-case-when-to-start-and-stop-testing) | 🌟 **Highest Priority (9x!)** |
> | **5** | Explain the entry and exit criteria for Software Testing. | **4M** | W24 (22518) Q2(a), W23 (22518) Q2(a) | [Entry & Exit Criteria](#when-to-start-and-stop-testing-entry-criteria-vs-exit-criteria) | ⚡ High Yield (2x) |
> | **6** | Differentiate between Quality Assurance and Quality Control. | **4M / 6M** | W25 (315332) Q1(d), W25 (315332) Q6(b), W24 (22413) Q1(f), S23 (22413) Q1(f), S24 (22518) Q2(a), S23 (22518) Q1(a), S22 (22518) Q3(a) | [QA vs QC](#quality-assurance-qa-vs-quality-control-qc) | 🌟 **Highest Priority (7x!)** |
> | **7** | Differentiate between Verification and Validation. | **4M** | S26 (315332) Q4(c), S25 (22413) Q2(b), W23 (22518) Q1(a), S22 (22518) Q1(a) | [Verification vs Validation](#verification-vs-validation-vv) | 🌟 **Highest Priority (4x)** |
> | **8** | Explain Six Sigma and phases of DMAIC and DMADV. | **4M / 6M** | W25 (315332) Q4(d), S26 (315332) Q5(c), W24 (22413) Q6(b), S24 (22413) Q6(c), S23 (22413) Q6(b), S22 (22413) Q6(b) | [Six Sigma DMAIC & DMADV](#quality-evaluation-standards-six-sigma) | 🌟 **Highest Priority (6x!)** |
> | **9** | Explain CMMI model with a neat diagram and maturity levels. | **4M / 6M** | W25 (315332) Q3(d), S24 (22413) Q2(d), W23 (22413) Q6(b), S22 (22413) Q2(d) | [CMMI Levels](#quality-evaluation-standards-cmmi-levels) | 🌟 **Highest Priority (4x)** |
> | **10** | Differentiate between Static Testing and Dynamic Testing. | **4M** | W25 (315332) Q4(c) | [Static vs Dynamic](#static-testing-vs-dynamic-testing-comparison) | 🌟 **Highest Priority** |
> | **11** | Differentiate between Black Box Testing and White Box Testing. | **4M / 6M** | W24 (22413) Q5(b), S24 (22413) Q5(b), W23 (22413) Q5(b), S23 (22413) Q5(b), S22 (22413) Q4(c), S25 (22518) Q5(a), S24 (22518) Q3(a) | [White Box vs Black Box](#comparison-white-box-vs-black-box-testing) | 🌟 **Highest Priority (7x!)** |
> | **12** | Explain the V-Model with a neat labelled diagram. | **4M / 6M** | W24 (22518) Q3(a), S23 (22518) Q5(a) | [The V-Model](#the-v-model-verification-and-validation-model) | ⚡ Syllabus Linked (TLO 4.6) |
> | **13** | Explain the four levels of testing: Unit, Integration, System and Acceptance Testing. | **4M / 6M** | S26 (315332) Q1(b) – System Testing; S24 (22518) Q4(e) – Acceptance Testing | [4 Testing Levels](#47-levels-of-testing-unit-testing-integration-testing-system-testing-acceptance-testing) | 🌟 **Highest Priority** |
> 
> > [!important] 🌟 Highest-Priority Unit IV Questions (Must Prepare):
> > 1. **STLC with phases** (Requirements $\to$ Planning $\to$ Test Case Dev $\to$ Env Setup $\to$ Execution $\to$ Closure).
> > 2. **Failure, Fault, Error, Defect and Bug** (Causality chain & clear definitions).
> > 3. **QA vs QC** (Process-oriented prevention vs Product-oriented detection).
> > 4. **Verification vs Validation** ("Are we building the product right?" vs "Are we building the right product?").
> > 5. **Six Sigma – DMAIC and DMADV** ($3.4$ defects per million opportunities).
> > 6. **CMMI 5 Maturity Levels with Diagram** (Initial, Managed, Defined, Quantitatively Managed, Optimizing).
> > 7. **Static vs Dynamic Testing** (Reviews/Inspection without execution vs Execution of code).
> > 8. **Black Box vs White Box Testing** (Functional/external vs Structural/internal).
> > 9. **Test Case Writing** (Standard 8-column tabular format for Login, Admission, Booking, etc.).
> > 10. **Four Testing Levels** (Unit, Integration, System, Acceptance).
> >
> > **Important Clarification on the V-Model:** It appears in the current syllabus's Theory Learning Outcome **TLO 4.6**, even though it is not separately listed in the brief subtopic title. It is a critical syllabus-linked question and must be prepared!

---

## 4.1 Software testing, objective of testing, software testing life cycle (STLC)

> [!tip] 🎯 PYQ Insight — Question 1 | S24 (22518) Q1(a), W23 (22518) Q1(c) [2/4 Marks • Repeated 2 Times]
> **Examiner Angle:** Define Software Testing and explain its primary objectives.

### Definition of Software Testing
> [!important] Definition: Software Testing
> **Software Testing** is the process of executing a program with the intent of finding defects and verifying that it satisfies all specified requirements.

### Objectives of Testing 

1. **To find defects** — Testing executes software with the deliberate intent of discovering hidden bugs before users encounter them.
2. **To demonstrate correct operation** — Shows that software matches its documented requirements and performs as expected.
3. **To demonstrate software functions** — Validates that all user stories, menus, buttons, and transactions are delivered.
4. **To validate compliance with SRS** — Ensures that every functional and non-functional requirement in the SRS is satisfied.
5. **To build stakeholder confidence** — Establishes empirical trust that the product is reliable, secure, and ready for deployment.

> [!important] Dijkstra's Principle of Testing
> *"Testing can demonstrate the **presence of defects**, but can never prove their **absence**."*
> No matter how exhaustively software is tested, it is mathematically impossible to guarantee 100% defect-free code because the total number of possible test input permutations approaches infinity.

---

> [!tip] 🎯 PYQ Insight — Question 2 (🌟 Highest Priority) | S26 (315332) Q2(c) [4/6 Marks]
> **Examiner Angle:** Explain Software Testing Life Cycle (STLC) with its 6 phases and neat diagram. State key activities and deliverables for each phase.

### Software Testing Life Cycle (STLC)

> [!important] Definition: Software Testing Life Cycle (STLC)
> **STLC** is the step-by-step sequence of 6 testing phases: **Requirement Analysis $\rightarrow$ Test Planning $\rightarrow$ Test Case Design $\rightarrow$ Environment Setup $\rightarrow$ Test Execution $\rightarrow$ Test Closure**.

![Software Testing Life Cycle (STLC) — 6-Phase Flow](assets/stlc-software-testing-life-cycle.png)
*(Fig. 4.1: Software Testing Life Cycle (STLC) — 6-Phase Sequential Quality Pipeline)*

### STLC Phase Descriptions

| Phase | Core Activities | Tangible Deliverables |
| :--- | :--- | :--- |
| **1. Requirement Analysis** | Study **SRS**, Architecture docs, and Use Cases; identify testable conditions; determine testing focus; prepare **RTM (Requirements Traceability Matrix)**. | Feasibility report, **RTM draft**, Automation feasibility report. |
| **2. Test Planning** | Define scope, objectives, testing strategy, resource allocation, tool selection, effort estimate, risks, and milestones. | **Master Test Plan (IEEE 829)**, Effort estimation matrix. |
| **3. Test Case Design** | Write detailed test cases (positive, negative, boundary); specify pre-conditions, steps, test data, and expected results; prepare test datasets. | **Test Case Repository**, **Test Data sets**, Updated RTM. |
| **4. Test Environment Setup** | Configure test servers, databases, operating systems, browsers, network topologies, and automated testing frameworks (e.g., Selenium, JUnit). | **Ready QA Test Environment**, Smoke test execution results. |
| **5. Test Execution & Defect Logging** | Execute test cases manually or via scripts; record actual vs expected outputs; assign **Pass / Fail / Blocked** status; log defects in bug tracking tools (Jira, Bugzilla); verify fixes via **Re-testing & Regression Testing**. | **Execution Logs**, **Defect Reports (Bug Logs)**, RTM execution metrics. |
| **6. Test Closure** | Evaluate exit criteria (test coverage, defect density); compile **Test Summary Report (TSR)**; conduct post-mortem review; archive all test artifacts. | **Test Summary Report (TSR)**, Quality metrics dashboard, Archived test suite. |

> [!tip] High-Yield Examiner Distinction: SDLC vs STLC
> - **SDLC (Software Development Life Cycle)** focuses on the complete end-to-end development of software (Requirement $\to$ Design $\to$ Coding $\to$ Testing $\to$ Deployment $\to$ Maintenance).
> - **STLC (Software Testing Life Cycle)** is a dedicated sub-cycle nested within SDLC focusing exclusively on software verification and defect discovery (Requirement Analysis $\to$ Test Planning $\to$ Test Design $\to$ Environment Setup $\to$ Test Execution $\to$ Test Closure).

---

## 4.2 Failure, fault, error, defect, bug terminology

> [!tip] 🎯 PYQ Insight — Question 3 (🌟 Highest Priority • Repeated 5 Times!) | W25 (315332) Q1(e), S25 (22518) Q1(a), W23 (22518) Q1(b), S23 (22518) Q1(g), S22 (22518) Q1(d) [2M / 4M]
> **Examiner Angle:** Define and differentiate Failure, Fault, Error, Defect and Bug with examples and causal chain.

### Exam-Oriented Definitions (2 Marks Each — IEEE / ISTQB Standard)

> [!important] 1. Error (Mistake)
> An **Error** is a **human mistake** made by a programmer, designer, or analyst during development (such as misunderstanding a requirement, using wrong logic, or making a typing mistake) that produces an incorrect result.
> - *Example:* A developer mistakenly thinks passing marks are *strictly greater than 40* instead of *40 or more*.

> [!important] 2. Fault
> A **Fault** is an **incorrect step, instruction, or data definition** present inside the source code or document, caused by a human error. A fault remains hidden in the code until that line is executed.
> - *Example:* The wrong statement `if (marks > 40)` written inside the program file instead of `if (marks >= 40)`.

> [!important] 3. Defect
> A **Defect** is a **flaw or deviation** in a software product where the **actual output does not match the expected output** defined in the SRS/requirements (commonly reported when software fails to meet user/business expectations).
> - *Example:* The result module violates the SRS rule *"Students scoring 40 must pass"*.

> [!important] 4. Bug
> A **Bug** is the **informal name for a fault/defect** found by the **testing team during testing** (before release) and accepted by the developer to be fixed.
> - *Example:* A tester logs a bug ticket: *"Student with 40 marks is shown as FAIL"*.

> [!important] 5. Failure
> A **Failure** is the **inability of a software system to perform its required function** during execution. It is the **visible incorrect output or crash** observed by the tester or end-user at runtime when a fault is executed.
> - *Example:* When running the app, a student enters `40` marks and the screen displays **"Result: FAIL"**.

### Causal Chain (How One Causes the Next)
$$\textbf{Error (Human Mistake)} \longrightarrow \textbf{Fault (Flaw in Code)} \longrightarrow \textbf{Bug / Defect (Found in Testing)} \longrightarrow \textbf{Failure (Wrong Output at Runtime)}$$

### Quick Revision Table (1-Line Exam Summary)

| Term | 1-Line Keyword | Caused / Found By | Where / When? | Same Easy Example (`pass >= 40`) |
| :--- | :--- | :--- | :--- | :--- |
| **Error** | **Human mistake** | Developer / Analyst | In mind, during coding/design | Developer thinks rule is `> 40`. |
| **Fault** | **Wrong code line** | Caused by an Error | Static source code / document | Code says `if (marks > 40)`. |
| **Defect** | **Actual $\neq$ Expected** | Deviation from SRS | Software product / release | Output breaks SRS requirement. |
| **Bug** | **Defect found in testing** | Logged by Tester | During testing (pre-release) | Tester logs bug in Jira/tracker. |
| **Failure** | **Visible crash / wrong output** | Executing a Fault | Runtime (seen by end-user) | Screen shows **"FAIL"** for `40` marks. |

---

## 4.3 Test case, when to start and stop testing

> [!tip] 🎯 PYQ Insight — Question 4 (🌟 Highest Priority • Repeated 9 Times!) | S26 (315332) Q3(c), S26 (315332) Q6(c), W24 (22518) Q5(a), W24 (22518) Q6(a), S23 (22518) Q5(a), S23 (22518) Q5(b), S23 (22518) Q6(a), S22 (22518) Q5(a), S22 (22518) Q6(a) [4M / 6M]
> **Examiner Angle:** Explain Test Case and prepare test cases for a given application (Railway Reservation login, Bus ticket booking, Student admission, Online shopping). Always use the standard 8-column tabular format.

### Definition of Test Case
> [!important] Definition: Test Case
> A **Test Case** is a formal document with a set of **inputs**, **preconditions**, **steps**, and **expected results** written to verify if a specific software feature works correctly.

### Standard MSBTE Test Case Template (Mandatory 8 Columns)

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data (Inputs) | Expected Result | Actual Result | Status (Pass/Fail) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_MOD_001` | Verify feature function | System ready state | 1. Step 1<br>2. Step 2 | Input values | Specified behavior | Observed behavior | **PASS / FAIL** |

---

### Solved MSBTE Past Paper Test Case Scenarios

#### Scenario A: Railway Reservation Login Window [Summer 2026 Q3(c) — 4 Marks]
*Design 4 comprehensive test cases covering positive, negative, empty, and security boundaries:*

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_RLY_01` | **Verify valid login** | User account `rajesh99` is active and registered | 1. Enter valid User ID<br>2. Enter valid Password<br>3. Enter Captcha<br>4. Click 'Login' | User: `rajesh99`<br>Pass: `Rail@2026`<br>Captcha: `K9B2` | System logs in user and redirects to **Booking Dashboard** | Redirected to Dashboard | **PASS** |
| `TC_RLY_02` | **Verify invalid password** | User exists in IRCTC database | 1. Enter valid User ID<br>2. Enter wrong Password<br>3. Click 'Login' | User: `rajesh99`<br>Pass: `WrongPass123` | Error displayed: ***"Invalid User ID or Password"***; access denied | Error shown correctly | **PASS** |
| `TC_RLY_03` | **Verify blank field validation** | Login page loaded | 1. Leave User ID blank<br>2. Leave Password blank<br>3. Click 'Login' | User: `""`<br>Pass: `""` | Warning displayed: ***"Please enter User ID and Password"***; fields highlighted red | Validation warning shown | **PASS** |
| `TC_RLY_04` | **Verify SQL injection attack** | Login page loaded | 1. Enter SQL injection payload in User ID<br>2. Enter any Password<br>3. Click 'Login' | User: `' OR '1'='1`<br>Pass: `hack123` | Input sanitized; login rejected with ***"Invalid Characters Detected"*** | Login rejected safely | **PASS** |

---

#### Scenario B: Online Bus Seat Booking System [Summer 2026 Q6(c) — 6 Marks]
*Design 6 end-to-end test cases covering selection, concurrency, date validation, quota limits, and payment:*

| Test Case ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_BUS_01` | **Select vacant seat** | Bus layout loaded; Seat 12 is available (Green) | 1. Click on Seat 12<br>2. Click 'Proceed' | Seat No: `12` | Seat 12 turns **Yellow (Selected)**; fare added to total | Seat turns Yellow; fare updated | **PASS** |
| `TC_BUS_02` | **Attempt booking already booked seat** | Seat 15 is booked (Red) | 1. Try to click on Seat 15 | Seat No: `15` | Seat is **unclickable / disabled**; tooltip: *"Seat Already Booked"* | Seat unclickable | **PASS** |
| `TC_BUS_03` | **Attempt booking for past travel date** | Booking calendar open | 1. Select travel date earlier than today's date | Date: `Yesterday` | Past dates **disabled / grayed out**; cannot be selected | Past dates grayed out | **PASS** |
| `TC_BUS_04` | **Exceed max passenger booking quota** | Bus layout active; Max allowed seats = 6 | 1. Select 6 seats<br>2. Attempt selecting a 7th seat | Selected: 7 seats | Alert displayed: ***"Maximum 6 seats allowed per booking transaction"*** | Alert displayed; 7th seat rejected | **PASS** |
| `TC_BUS_05` | **Successful payment & ticket confirmation** | Seats 12 & 13 selected; NetBanking page open | 1. Enter valid payment OTP<br>2. Submit transaction | Payment: Success OTP | Booking confirmed; **PNR generated**; SMS and email sent with PDF ticket | PNR generated; ticket downloaded | **PASS** |
| `TC_BUS_06` | **Payment failure / gateway timeout seat release** | Seat 12 locked for 10 min during payment | 1. Cancel payment or let timer expire | Payment: Timeout | Booking cancelled; Seat 12 **released back to Green (Available)** for other passengers | Seat released back to Available | **PASS** |

---

### Test Scenario vs Test Case

> [!important] Definition: Test Scenario
> A **Test Scenario** is a broad statement of **WHAT to test** (e.g., "Verify User Login"), from which multiple detailed positive and negative test cases are derived.

| Test Scenario | Test Case |
| :--- | :--- |
| 1. High-level description of **WHAT** functionality needs to be tested. | 1. Detailed specification of **HOW** to test a specific condition step-by-step. |
| 2. Provides a broad, one-line overview of a user action. | 2. Provides concrete preconditions, exact test data, and expected outcomes. |
| 3. Represents **one broad functional area**. | 3. Derived in **multiple detailed instances** (Positive, Negative, Boundary). |
| 4. Example: *"Verify User Login Functionality"*. | 4. Example: `TC-01`: Valid credentials; `TC-02`: Wrong password; `TC-03`: Empty inputs. |
| 5. Authored by **Business Analysts / QA Leads**. | 5. Authored and executed by **Test Engineers**. |

---

### When to Start and Stop Testing (Entry Criteria vs Exit Criteria)

> [!important] Definition: Entry Criteria
> **Entry Criteria** is the checklist of conditions that must be completed **before testing can start** (e.g., approved SRS and a stable test environment).

> [!important] Definition: Exit Criteria
> **Exit Criteria** is the set of quality conditions that must be fulfilled **before testing can be stopped** (e.g., 100% test cases executed and zero critical bugs open).

> [!tip] 🎯 PYQ Insight — Question 5 | W24 (22518) Q2(a), W23 (22518) Q2(a) [4 Marks • Repeated 2 Times]
> **Examiner Angle:** Explain the entry and exit criteria for Software Testing (When to start and when to stop testing).

- **Entry Criteria (When to Start Testing):** The set of prerequisite conditions that must be fulfilled before a specific testing phase or activity is formally allowed to begin. Testing cannot start on unstable, incomplete deliverables.
- **Exit Criteria (When to Stop Testing):** The set of quantifiable quality conditions and thresholds that must be satisfied before testing can be declared officially complete and software can be signed off for release.

#### Comprehensive Entry & Exit Criteria Per STLC Phase

| STLC Phase | Entry Criteria (When to Start) | Exit Criteria (When to Stop) |
| :--- | :--- | :--- |
| **1. Requirement Analysis** | • Signed-off **SRS document** is published.<br>• Client requirement baseline approved. | • All requirements marked as testable.<br>• **RTM (Traceability Matrix)** draft completed. |
| **2. Test Planning** | • SRS reviewed and requirements baseline stable.<br>• Testing budget, scope, and timeline approved. | • **Master Test Plan (IEEE 829)** approved by QA Lead & Client.<br>• Resource and tool allocations finalized. |
| **3. Test Case Design** | • Approved Test Plan available.<br>• Requirement clarifications resolved. | • 100% test cases written, reviewed, and approved.<br>• Valid and invalid test datasets loaded. |
| **4. Environment Setup** | • Test architecture design ready.<br>• Hardware and test software licenses procured. | • QA servers, databases, and network configured.<br>• **Smoke / Sanity test passed** on test environment. |
| **5. Test Execution** | • Environment certified ready.<br>• Stable build deployed with release notes. | • 100% critical and high-priority test cases executed.<br>• **Zero Critical / Blocker defects open**; fixes retested. |
| **6. Test Closure** | • Test execution cycle completed.<br>• All bug verification loops resolved. | • **Test Summary Report (TSR)** signed off by stakeholders.<br>• Defect density within acceptable threshold; artifacts archived. |

---

---

## 4.4 Quality assurance, quality control and verification - validation, Quality evaluation standards: Six sigma, CMMI levels

> [!tip] 🎯 PYQ Insight — Question 6 (🌟 Highest Priority • Repeated 7 Times!) | W25 (315332) Q1(d), W25 (315332) Q6(b), W24 (22413) Q1(f), S23 (22413) Q1(f), S24 (22518) Q2(a), S23 (22518) Q1(a), S22 (22518) Q3(a) [4/6 Marks]
> - **Examiner Angle:** Differentiate between Quality Assurance and Quality Control (and define each).
> - **Core Axiom:** **QA = Process-Oriented & Preventive** (Stops defects before they are coded); **QC = Product-Oriented & Detective** (Catches defects in created deliverables).

### Quality Assurance (QA) vs Quality Control (QC)

> [!important] Definition: Software Quality Assurance (SQA)
> **SQA** is a **process-focused, preventive** activity that defines standards and audits engineering methods to prevent bugs from occurring during development.

> [!important] Definition: Software Quality Control (SQC)
> **SQC** is a **product-focused, detective** activity (like code reviews and testing) that inspects the software deliverable to detect and fix existing bugs before release.

| Quality Assurance (QA) | Quality Control (QC) |
| :--- | :--- |
| 1. **Process-focused:** Focuses on improving the development process to prevent defects. | 1. **Product-focused:** Focuses on inspecting the final software deliverable to find defects. |
| 2. **Preventive:** Stops bugs before they are written into source code. | 2. **Detective:** Catches bugs that already exist in finished code or documents. |
| 3. **Full project duration:** Conducted throughout the entire SDLC from the very start. | 3. **Specific checkpoints:** Conducted after specific work products (documents, code) are completed. |
| 4. **Main activities:** Quality audits, team training, and setting coding standards. | 4. **Main activities:** Code reviews, document inspections, and running tests. |
| 5. **Who is responsible:** SQA team, managers, and process engineers. | 5. **Who is responsible:** Developers, testers, and peer code reviewers. |
| 6. **Core goal:** Ensure the team follows the right development methods. | 6. **Core goal:** Ensure the finished software product works properly and meets user needs. |

---

### Verification vs Validation (V&V)

> [!important] Definition: Verification
> **Verification** checks documents, designs, and code **without executing the program** to answer: *"Are we building the product right?"* (Static Testing).

> [!important] Definition: Validation
> **Validation** checks the software **by running the executable program** to answer: *"Are we building the right product?"* and verify it satisfies user needs (Dynamic Testing).

> [!tip] 🎯 PYQ Insight — Question 7 (🌟 Highest Priority • Repeated 4 Times!) | S26 (315332) Q4(c), S25 (22413) Q2(b), W23 (22518) Q1(a), S22 (22518) Q1(a) [4 Marks]
> - **Examiner Angle:** Differentiate between Verification and Validation (Any four points).
> - *Barry Boehm's classic question must be written first in any MSBTE answer to secure full 4 marks.*

> [!important] Boehm's Golden Rule 
> - **Verification:** *"Are we building the product **right**?"* — Ensures that the software matches its technical design and specifications.
> - **Validation:** *"Are we building the **right product**?"* — Ensures that the software satisfies the actual real-world needs of the end user.

#### Detailed Comparison: Verification vs Validation

| Verification | Validation |
| :--- | :--- |
| 1. Checks: ***"Are we building the product right?"*** | 1. Checks: ***"Are we building the right product?"*** |
| 2. **Static technique:** Code is **NOT executed**; documents and code are checked visually. | 2. **Dynamic technique:** Code **IS compiled and run** with test inputs. |
| 3. **What is checked:** Requirements (SRS), architecture models, design diagrams, and code text. | 3. **What is checked:** Running software programs, UI screens, APIs, and databases. |
| 4. **Methods used:** Document reviews, structured walkthroughs, and formal inspections. | 4. **Methods used:** Black-box testing, white-box testing, system testing, and user acceptance (UAT). |
| 5. **Who does it:** Developers, analysts, and internal review team members. | 5. **Who does it:** Dedicated test engineers, QA testers, and real end users. |
| 6. **Bugs found:** Catches missing requirements, logic errors in design, and bad coding style. | 6. **Bugs found:** Catches runtime crashes, calculation mistakes, slow performance, and UI flaws. |
| 7. **When done:** Done early in the project during requirements and design. | 7. **When done:** Done later in the project once runnable software is compiled. |

---

### Quality Evaluation Standards: Six Sigma

> [!tip] 🎯 PYQ Insight — Question 8 (🌟 Highest Priority • Repeated 6 Times!) | W25 (315332) Q4(d), S26 (315332) Q5(c), W24 (22413) Q6(b), S24 (22413) Q6(c), S23 (22413) Q6(b), S22 (22413) Q6(b) [4/6 Marks]
> - **Examiner Angle:** Explain Six Sigma and state the phases of DMAIC and DMADV.
> - **Key Target Benchmark:** $\le 3.4$ Defects Per Million Opportunities (**DPMO**) / **99.99966%** defect-free accuracy.

> [!important] Definition: Six Sigma
> **Six Sigma** is a quality standard that aims for near-perfection: no more than **3.4 defects per million opportunities (DPMO)** (representing 99.99966% defect-free quality).

#### What is Six Sigma?
- **Six Sigma ($6\sigma$)** is a **data-driven, statistical quality improvement methodology** developed by **Motorola (1986)** to eliminate defects and reduce variation in software and business processes.
- Here, **Sigma ($\sigma$)** stands for **Standard Deviation** (how much a process deviates from perfection).
- **Quality Target:** Achieve at most **3.4 Defects Per Million Opportunities (DPMO)** — meaning **99.99966% defect-free** output.
- **Core Idea:** Instead of only finding bugs at the end during testing, fix the **root cause** in the process so defects never happen again.

![Six Sigma Quality Improvement: DMAIC Continuous Cycle](assets/six-sigma-dmaic-cycle.png)
*(Fig 4.4: Six Sigma Continuous Quality Improvement Cycle — DMAIC Methodology)*

#### 1. DMAIC Methodology (For Improving Existing Software Processes)

DMAIC is applied when an existing software product or engineering process is failing to meet quality standards and requires iterative optimization:

| Phase | Phase Name | Core Engineering Activities | Tangible Deliverables |
| :---: | :--- | :--- | :--- |
| **D** | **Define** | Identify the problem statement, business goals, project scope, and customer **CTQ (Critical-to-Quality)** requirements. | Project Charter, High-level Process Flow Map. |
| **M** | **Measure** | Collect baseline process performance data, measure current defect rates, cycle times, and calculate current DPMO. | Data Collection Plan, Baseline Metrics, Current DPMO. |
| **A** | **Analyze** | Perform **Root Cause Analysis (RCA)** using Ishikawa (Fishbone) diagrams, 5-Whys, and Pareto analysis to identify core drivers of defects. | Identified Root Causes, Validated Hypothesis. |
| **I** | **Improve** | Formulate, develop, test, and pilot creative solutions to eliminate root causes; optimize the code or process. | Solution Pilot Results, Improved Process Workflow. |
| **C** | **Control** | Standardize the new process, document SOPs, create monitoring dashboards and statistical process control (SPC) charts to sustain gains. | Control Plan, Standard Operating Procedures (SOP), Training. |

#### 2. DMADV Methodology (For Designing Brand-New Products / Processes)
*Also known as DFSS (Design for Six Sigma). Applied when creating a brand-new software module or redesigning a fundamentally broken process from scratch:*

- **D — Define:** State project goals, customer requirements, and product roadmap.
- **M — Measure:** Measure customer needs and translate them into quantifiable engineering specifications (CTQ).
- **A — Analyze:** Analyze high-level design alternatives, evaluate architectural trade-offs, and synthesize optimal system concepts.
- **D — Design:** Detail the selected software design, write high-fidelity code, and prepare rigorous unit and integration test suites.
- **V — Verify:** Verify design performance through acceptance testing, pilot deployments, and confirm compliance with CTQs before handoff.

#### DMAIC vs DMADV Quick Reference Matrix [Summer 2026 Q3(d)]

| DMAIC | DMADV (DFSS) |
| :--- | :--- |
| 1. Used for **existing software processes** or current products. | 1. Used for **brand-new products**, architectures, or services. |
| 2. Focuses on **fixing and improving** existing flawed workflows. | 2. Focuses on **designing a defect-free product** from the start. |
| 3. Last two steps: **I**mprove and **C**ontrol. | 3. Last two steps: **D**esign and **V**erify. |
| 4. Goal: Reduce defects and improve performance in active systems. | 4. Goal: Build new software that meets customer needs on release. |

#### Advantages of Six Sigma 
- **Drastically lowers defects** and reduces expensive post-release bug fixes.
- **Improves customer satisfaction** by delivering reliable, predictable software.
- **Reduces development cost and cycle time** by removing wasted rework.
- **Builds a disciplined, metric-driven engineering culture.**

---

### Quality Evaluation Standards: CMMI Levels

> [!tip] 🎯 PYQ Insight — Question 9 (🌟 Highest Priority • Repeated 4 Times!) | W25 (315332) Q3(d), S24 (22413) Q2(d), W23 (22413) Q6(b), S22 (22413) Q2(d) [4/6 Marks]
> - **Examiner Angle:** Explain CMMI model with a neat diagram and maturity levels.
> - *Students must memorize the exact names and characteristics of the 5 staged maturity levels (Initial, Managed, Defined, Quantitatively Managed, Optimizing).*

> [!important] Definition: CMMI (Capability Maturity Model Integration)
> **CMMI** is a process improvement model that measures software development quality across **5 levels**: **1. Initial, 2. Managed, 3. Defined, 4. Quantitatively Managed, and 5. Optimizing**.

![CMMI 5-Level Maturity Staircase](assets/cmmi-5-maturity-levels.png)
*(Fig 4.5: CMMI 5-Level Capability Maturity Staircase — Initial to Optimizing)*

#### CMMI 5 Staged Maturity Levels — Complete MSBTE Exam Table

| Level | Level Name | Key Process Characteristics | Primary Process Focus | Typical Organizational Outcome |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Initial** | Processes are **ad-hoc, chaotic, and reactive**. Success depends strictly on individual heroism and effort. No formal quality procedures exist. | Individual heroics, firefighting, uncoordinated efforts. | Severe budget overruns, chronic schedule slippage, unpredictable quality. |
| **2** | **Managed** | Basic project management disciplines established at the **project level**. Projects are planned, documented, monitored, and controlled. | Project-level planning, requirements tracking, configuration control, basic QA. | Predictable and repeatable success for similar individual projects. |
| **3** | **Defined** | Processes are standard, documented, and established across the **entire organization**. Projects tailor standard engineering guidelines. | Organization-wide standard engineering processes, procedures, training programs. | Consistent quality and operational discipline across all corporate projects. |
| **4** | **Quantitatively Managed** | Software processes and product quality are measured and controlled using **statistical and quantitative techniques**. | Quantitative quality objectives, Statistical Process Control (SPC), predictive modeling. | Highly predictable performance, statistical defect reduction, measurable quality. |
| **5** | **Optimizing** | Focus on **continuous process improvement** driven by quantitative feedback, innovative technologies, and proactive defect prevention. | Incremental & radical technology pilots, automated continuous feedback, defect prevention. | World-class engineering excellence, proactive innovation, and agile evolution. |

---

---

## 4.5 Static and dynamic testing

> [!important] Definition: Static Testing
> **Static Testing** is checking software documents, designs, and code **without running the program** (using reviews, walkthroughs, and inspections).

> [!important] Definition: Dynamic Testing
> **Dynamic Testing** is testing software **by running the executable code with test inputs** to verify runtime behavior, outputs, and performance.

> [!tip] 🎯 PYQ Insight — Question 10 (🌟 Highest Priority) | W25 (315332) Q4(c) [4 Marks]
> - **Examiner Angle:** Differentiate between Static Testing and Dynamic Testing.
> - *Note: Walkthrough vs Inspection is a High-Yield syllabus review comparison.*

### Static Testing vs Dynamic Testing Comparison

| Static Testing | Dynamic Testing |
| :--- | :--- |
| 1. **No code execution:** Code is **NOT run**; documents and code text are examined directly. | 1. **Code execution:** Code **IS compiled and executed** using real test inputs. |
| 2. **Done early:** Performed early in the project during requirements, design, and coding. | 2. **Done later:** Performed later after executable builds and programs are created. |
| 3. **Low fixing cost:** Very cheap to fix bugs because they are caught before software is built. | 3. **Higher fixing cost:** More expensive to fix bugs because it requires debugging and re-testing. |
| 4. **Items tested:** Requirements (SRS), design diagrams, flowcharts, and source code text. | 4. **Items tested:** Running software applications, web pages, APIs, and databases. |
| 5. **Methods used:** Reviews, walkthroughs, formal inspections, and static analysis tools. | 5. **Methods used:** Unit testing, integration testing, system testing, and user testing. |
| 6. **Bugs found:** Ambiguities in SRS, design flaws, syntax errors, and dead code. | 6. **Bugs found:** Runtime crashes, wrong calculations, memory leaks, and interface errors. |

---

### Static Testing Techniques

Static testing relies on manual peer examinations and automated static analysis tools to discover defects without running the software:

#### 1. Informal Review
- Simple, unrecorded peer-to-peer discussion with no formal protocol, moderator, or checklist.
- Developer shares code or design with a colleague sitting nearby ("buddy checking").
- Fast and inexpensive, but lacks formal tracking and verification rigor.

#### 2. Walkthrough

> [!important] Definition: Walkthrough
> A **Walkthrough** is an informal static review led by the **author of the work** to explain code or documents to teammates and gather constructive feedback.

- **Led by the Author:** The author of the document or code leads the presentation, guiding peers and stakeholders step-by-step through the artifact.
- **Primary Purpose:** Knowledge transfer, gathering constructive feedback, brainstorming alternative designs, and building team consensus.
- **Formality:** Moderately informal; meeting notes and action items are recorded, but formal defect tracking checklists and quantitative metrics are omitted.

#### 3. Formal Technical Review (FTR) & Inspection (Fagan Inspection)

> [!important] Definition: Inspection (Formal Technical Review)
> An **Inspection** is a strict, formal 6-step review led by a neutral **trained moderator** using checklists to find and log defects in code or documents.

- **Led by a Trained Moderator:** The author does **NOT** chair the meeting. An independent, trained moderator leads to maintain objectivity and prevent defensive bias.


- **Formal 6-Stage Process (Michael Fagan Inspection Model):**
 1. **Planning:** Moderator selects the inspection team, assigns roles, and verifies entry criteria.
 2. **Overview:** Author provides a brief background orientation of the work product.
 3. **Preparation:** Inspectors independently study the artifact against formal standardized checklists before the meeting.
 4. **Inspection Meeting:** Reader reads the artifact line-by-line; inspectors identify and record defects on a formal defect log.
 5. **Rework:** Author fixes all identified defects in the source artifact.
 6. **Follow-up:** Moderator verifies all corrections were completed accurately before signing the exit gate.

- **Mandatory Roles in Formal Inspection:**
 - **Moderator:** Chairs the inspection, ensures focus, manages pacing, signs off closure.
 - **Author:** Creator of work product; answers queries; executes rework.
 - **Reader:** Paraphrases the artifact step-by-step during the meeting.
 - **Recorder (Scribe):** Logs each discovered defect, file location, severity, and description.
 - **Inspectors:** Technical peers examining the work for errors and deviations from standards.

#### 4. Static Code Analysis
- Automated examination of source code using static analysis tools (e.g., SonarQube, ESLint, Checkstyle).
- Detects security vulnerabilities (SQL injection, buffer overflows), memory leaks, dead code, and high cyclomatic complexity.

---

### Comparison: Walkthrough vs Inspection (S26 Q2a)

| Walkthrough | Inspection (Formal Technical Review) |
| :--- | :--- |
| 1. **Led by the author:** The author of the code or document leads the walkthrough meeting. | 1. **Led by a trained moderator:** A neutral, trained moderator leads the inspection. |
| 2. **Medium formality:** Semi-formal team meeting to discuss code and find obvious errors. | 2. **Strictly formal:** Highly formal, structured 6-phase review process (Planning to Follow-up). |
| 3. **Preparation is optional:** Reviewers skim the document; no heavy preparation is required. | 3. **Mandatory preparation:** Reviewers must read and analyze the work using checklists beforehand. |
| 4. **Rarely uses checklists:** Focuses on general discussion rather than standard checklists. | 4. **Checklists are mandatory:** Uses standard checklists to search for known defect patterns. |
| 5. **Casual defect logging:** Suggestions and notes are written down in meeting minutes. | 5. **Formal defect logging:** Every defect is recorded in an official defect list with severity. |
| 6. **Basic metrics only:** Only tracks simple meeting time and duration. | 6. **Measures metrics:** Tracks defect density, inspection speed (LOC/hr), and defect removal efficiency. |

---

## 4.6 The box approaches: Compare white box testing, black box testing

> [!tip] 🎯 PYQ Insight — Question 11 (🌟 Highest Priority • Repeated 7 Times!) | W24 (22413) Q5(b), S24 (22413) Q5(b), W23 (22413) Q5(b), S23 (22413) Q5(b), S22 (22413) Q4(c), S25 (22518) Q5(a), S24 (22518) Q3(a) [4/6 Marks]
> **Examiner Angle:** Differentiate between White Box Testing and Black Box Testing (Any 4 to 6 points). State techniques, testing levels, and types of defects found by each.

### 1. White-Box Testing (Structural / Glass-Box)

> [!important] Definition: White-Box Testing
> **White-Box Testing** (Glass-Box Testing) is a testing technique where the tester knows and verifies the **internal source code, logic, and structure** of the program.

#### Core White-Box Coverage Techniques

| Coverage Technique | Verification Focus | Minimum Test Cases Required |
| :--- | :--- | :--- |
| **Statement Coverage** | Ensures every single **executable statement** in source code executes at least once. | Sufficient cases to traverse all non-branching sequences. |
| **Branch / Decision Coverage** | Ensures every **Boolean branch (True AND False)** of every conditional statement (`if/else`, `switch`) is tested. | Minimum 2 test cases per decision point. |
| **Condition Coverage** | Ensures every individual Boolean condition in a compound predicate is evaluated to both True and False. | Dependent on Boolean combinations ($2^n$ exhaustive). |
| **Path Coverage (Basis Path)** | Ensures all linearly independent execution paths through the program are exercised. | Calculated via **McCabe's Cyclomatic Complexity**: $V(G) = E - N + 2 = P + 1$. |
| **Loop Testing** | Validates loop constructs at boundaries: 0 iterations, 1 iteration, typical iterations ($k$), and maximum iterations ($n$). | Minimum 4 to 5 test cases per loop. |

---

### 2. Black-Box Testing (Functional / Behavioural)

> [!important] Definition: Black-Box Testing
> **Black-Box Testing** (Functional Testing) is a testing technique where the tester tests **inputs and outputs** against specifications without knowing internal code implementation.

#### Core Black-Box Testing Techniques

| Technique Name | Core Concept | Practical Application Rule |
| :--- | :--- | :--- |
| **Equivalence Class Partitioning (ECP)** | Divides the input domain of a program into equivalence partitions from which test cases can be derived. | Divide input into 1 **Valid Partition** and 2+ **Invalid Partitions**; test 1 representative from each. |
| **Boundary Value Analysis (BVA)** | Focuses on testing values at the extreme boundary limits where programming errors cluster most frequently. | Test 6 values for a range $[A, B]$: $A-1, A, A+1, B-1, B, B+1$. |
| **Decision Table Testing** | Tabular representation of complex business rules mapping combinations of inputs (conditions) to actions. | Create truth table of Boolean conditions and expected actions. |
| **State Transition Testing** | Validates software transitions between finite system states based on input events. | Test state changes (e.g., ATM card inserted $\to$ PIN prompt $\to$ Authenticated). |

---

#### Solved BVA Numerical Example: Valid Age Input Range $[18, 60]$ [MSBTE Model Numerical]

> [!example] Worked Problem: Equivalence Partitioning & Boundary Value Analysis
> **Problem:** A software form accepts an applicant's age between **18 and 60 years inclusive**. Design test inputs using ECP and BVA.
> 
> **1. Equivalence Class Partitioning (ECP):**
> - **Invalid Low Partition ($< 18$):** Test value = `15` $\to$ **Expected: Error / Rejected**
> - **Valid Partition ($18 \le \text{Age} \le 60$):** Test value = `35` $\to$ **Expected: Accepted**
> - **Invalid High Partition ($> 60$):** Test value = `68` $\to$ **Expected: Error / Rejected**
> 
> **2. Boundary Value Analysis (BVA) — 6 Test Cases:**
> | Test Case ID | Boundary Point Tested | Test Input Value | Expected Result |
> | :---: | :--- | :---: | :--- |
> | `TC_BVA_01` | Just below lower boundary ($\text{Min} - 1$) | **17** | **Reject (Error)** |
> | `TC_BVA_02` | Lower boundary ($\text{Min}$) | **18** | **Accept (Valid)** |
> | `TC_BVA_03` | Just above lower boundary ($\text{Min} + 1$) | **19** | **Accept (Valid)** |
> | `TC_BVA_04` | Just below upper boundary ($\text{Max} - 1$) | **59** | **Accept (Valid)** |
> | `TC_BVA_05` | Upper boundary ($\text{Max}$) | **60** | **Accept (Valid)** |
> | `TC_BVA_06` | Just above upper boundary ($\text{Max} + 1$) | **61** | **Reject (Error)** |

---

### Comparison: White-Box vs Black-Box Testing

| White-Box Testing | Black-Box Testing |
| :--- | :--- |
| 1. **Also known as:** Glass-box, Clear-box, or Structural testing. | 1. **Also known as:** Behavioral, Functional, or Opaque-box testing. |
| 2. **Code knowledge:** Tester **must know programming and internal code logic**. | 2. **Code knowledge:** Tester **does not need to know programming or code structure**. |
| 3. **Based on:** Source code statements, branches, conditions, and loops. | 3. **Based on:** Requirements specification (SRS) and user expectations. |
| 4. **Conducted by:** Software developers and white-box test engineers. | 4. **Conducted by:** Independent QA testers, test engineers, and end-users. |
| 5. **Techniques used:** Statement coverage, branch coverage, and path testing. | 5. **Techniques used:** Boundary Value Analysis (BVA) and Equivalence Class Partitioning (ECP). |
| 6. **Testing levels:** Mainly used during **Unit Testing** and **Integration Testing**. | 6. **Testing levels:** Mainly used during **System Testing** and **Acceptance Testing (UAT)**. |
| 7. **Types of defects found:** Finds internal logic mistakes, dead code, and syntax errors. | 7. **Types of defects found:** Finds missing features, wrong screen outputs, and interface errors. |

---

## 4.7 Levels of testing: Unit testing, integration testing, system testing, acceptance testing

> [!tip] 🎯 PYQ Insight — Question 13 (🌟 Highest Priority) | S26 (315332) Q1(b) (System Testing), S24 (22518) Q4(e) (Acceptance Testing) [4/6 Marks]
> **Examiner Angle:** Explain the four levels of testing: Unit, Integration, System and Acceptance Testing. State scope, primary objective, and tester for each level.

> [!important] Definition: Unit Testing
> **Unit Testing** is the testing of individual functions, methods, or single modules in isolation by developers to verify internal logic.

> [!important] Definition: Integration Testing
> **Integration Testing** is testing combined modules together to uncover data transfer errors and interface mismatches between them.

> [!important] Definition: System Testing
> **System Testing** is testing the complete, fully integrated software application to verify that it meets all requirements specified in the SRS.

> [!important] Definition: Acceptance Testing
> **Acceptance Testing (UAT)** is the final testing performed by clients or end-users to confirm that the software is ready for deployment and business use.

> [!danger] High-Risk Syllabus Blindspot: Integration Testing Strategies (MSBTE 4M / 6M)
> *Top-Down with Stubs vs Bottom-Up with Drivers is a classic MSBTE testing archetype.*

> [!info] 📌 PYQ Insight — Tier 3 | Summer 2026 Q1(b) [2 Marks]
> **Examiner Angle:** Define system testing.
> **MSBTE Model Answer:** **System Testing** is the level of software testing where a completely integrated software system is evaluated against its functional and non-functional requirements (SRS) to verify that end-to-end user workflows execute correctly.

### The 4 Testing Levels — Master Comparison Table

| Testing Level | Scope of Verification | Primary Testing Objective | Primary Tester | Primary Techniques | Industry Tools |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Unit Testing** | Individual functions, methods, classes. | Verify internal logic and isolated algorithms. | **Developers** | White-box (Statement, Branch, Path). | JUnit, NUnit, PyTest |
| **2. Integration Testing** | Combined modules, APIs, database links. | Uncover communication faults & interface mismatches. | **Developers / QA** | Top-Down, Bottom-Up, Sandwich. | Postman, TestNG |
| **3. System Testing** | Complete integrated application. | Validate end-to-end functional and non-functional requirements. | **Independent QA** | Black-box (Functional, Performance, Security). | Selenium, JMeter |
| **4. Acceptance Testing** | Complete system in production staging. | Confirm software satisfies business needs for client sign-off. | **Client / Users** | **Alpha Testing** (lab) & **Beta Testing** (wild). | TestRail, Jira |

---

### Detailed Integration Testing Strategies

When individual modules are integrated, communication errors emerge at interfaces. Integration strategies define the order of assembly:

```
 [ Module M1 (Main Controller) ]
 / \
 / \
 [ Module M2 ] [ Module M3 ]
 / \ \
 [ M4 ] [ M5 ] [ M6 ]
```

#### 1. Top-Down Integration Strategy
- Assembly proceeds downwards from the top control hierarchy (root) to lowest worker modules.
- **Role of Stubs:** Subordinate modules not yet developed are replaced by **Stubs** (dummy programs that simulate called subroutines by returning fixed canned responses).
- **Advantages:** Validates major architectural decisions early; early working skeleton visible.
- **Disadvantages:** Complex to write realistic stubs; low-level algorithmic testing delayed.

#### 2. Bottom-Up Integration Strategy
- Assembly proceeds upwards from the lowest atomic modules (leaves) towards the main control module.
- **Role of Drivers:** Calling modules not yet developed are replaced by **Drivers** (dummy test harness programs that pass parameters and trigger the module under test).
- **Advantages:** Low-level utility and computational code tested thoroughly first; stubs not required.
- **Disadvantages:** System-level architecture validated late; no working skeleton until the end.

#### Summary Comparison: Stubs vs Drivers

> [!important] Definition: Stub
> A **Stub** is a temporary dummy program used in **Top-Down integration** that simulates a called (child) module that is not yet ready.

> [!important] Definition: Driver
> A **Driver** is a temporary dummy program used in **Bottom-Up integration** that simulates a calling (parent) module to pass test data to lower modules.

> [!tip] 🎯 PYQ Insight — VVI Q33 (Tier 1 Must-Master) | QB B8 | Paper 22518 (S24, W23, S22, W22) [2M / 4M / 6M] • Repeated 4 Times!
> **Examiner Angle:** Define Driver and Stub. Explain their importance in integration testing with diagram.

| Stub | Driver |
| :--- | :--- |
| 1. Used in **Top-Down integration testing**. | 1. Used in **Bottom-Up integration testing**. |
| 2. Replaces a **called (child / lower-level) module** that is not ready yet. | 2. Replaces a **calling (parent / main) module** that is not ready yet. |
| 3. Supplies dummy outputs or simple return values back to the higher module. | 3. Passes test inputs to the lower module and displays its test results. |
| 4. Acts like a dummy helper answering calls from above. | 4. Acts like a temporary controller calling a subordinate function. |

---

### The V-Model (Verification and Validation Model)

> [!tip] 🎯 PYQ Insight — Question 12 (Syllabus-Linked TLO 4.6 • Repeated 2 Times) | W24 (22518) Q3(a), S23 (22518) Q5(a) [4/6 Marks]
> **Examiner Angle:** With neat labelled diagram explain 'V' model of software development and testing. Show mapping between development phases and test levels.

![The V-Model](assets/v-model.png)
*(Fig 2.4: The Authentic V-Model — Verification and Validation Mapping across SDLC)*

> [!important] Definition: The V-Model (Verification and Validation Model)
> The **V-Model** is an SDLC model where development on the left (**Verification**) pairs directly with a matching testing phase on the right (**Validation**), joined by coding at the vertex. It is explicitly linked to **Theory Learning Outcome TLO 4.6** of the 315332 curriculum.

#### Dual Verification vs Validation Mapping Table

| Left Arm: Development (Verification) | Right Arm: Testing (Validation) | Verification & Validation Objective |
| :--- | :--- | :--- |
| **1. Business Requirements Analysis** | **Acceptance Testing (UAT)** | Validates whether the complete system delivers expected business value to end-users. |
| **2. System Specification Design** | **System Testing** | Validates compliance with complete SRS (functional, security, load, and performance). |
| **3. High-Level Architectural Design** | **Integration Testing** | Verifies communication protocols, data exchanges, and API interfaces between modules. |
| **4. Low-Level Component Design** | **Unit Testing** | Verifies internal logic, algorithms, loops, and isolated data structures in code. |
| **5. Coding / Implementation (Vertex)** | **Static Code Review & Unit Tests** | Source code construction conforming to language syntax and architectural standards. |

---

### Acceptance Testing: Alpha Testing vs Beta Testing

> [!tip] 🎯 PYQ Insight — VVI Q32 (Tier 1) | QB B9 | Paper 22518 (S24, W23, S22, W22) [2M / 4M] • Repeated 4 Times!
> **Examiner Angle:** Differentiate between Alpha Testing and Beta Testing (Any 4 to 6 points).

| Parameter / Feature | Alpha Testing | Beta Testing |
| :--- | :--- | :--- |
| **1. Location of Testing** | Conducted at the **developer's site / lab environment**. | Conducted at the **client's real operational site / end-user environment**. |
| **2. Who Tests?** | Tested by **internal employees, in-house QA testers, or invited end-users** in the presence of developers. | Tested by **real end-users or public customers** independently without developers present. |
| **3. Developer Presence** | Developers are **present** to monitor usage, observe issues, and record errors in real-time. | Developers are **NOT present**; users record and report bugs remotely. |
| **4. Testing Environment** | **Controlled testing environment** with known hardware and network parameters. | **Uncontrolled live environment** with diverse hardware, OS versions, and network speeds. |
| **5. Timing in SDLC** | Performed **before Beta Testing**, towards the end of system testing. | Performed **after Alpha Testing**, just prior to commercial general release. |
| **6. Goal & Focus** | Uncovers critical functional flaws, usability glitches, and major crashes before public trial. | Validates real-world software readiness, usability, and customer acceptance across diverse setups. |

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- ⬅️ **Previous Unit:** [[Software Engineering and Testing/Unit 3 - Software Project Management|Unit 3: Software Project Management]]
- ➡️ **Next Unit:** [[Software Engineering and Testing/Unit 5 - Test and Defect Management|Unit 5: Test and Defect Management]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver (Cyclomatic Complexity)]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
- 🧪 **UML & Testing Practical Manual:** [[Software Engineering and Testing/Software Testing & UML Practical Manual|Software Testing & UML Practical Manual]]
