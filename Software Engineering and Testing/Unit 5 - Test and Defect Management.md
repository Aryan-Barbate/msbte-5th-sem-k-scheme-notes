---
title: "Unit V: Test and Defect Management"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
unit_no: 5
weightage_marks: 12
learning_hours: 6
tags:
 - msbte
 - software-engineering
 - software-testing
 - unit5
 - test-management
 - defect-management
 - 5th-sem
 - diploma
---

# 🐛 Unit - V Test and Defect Management

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 12 Marks (R: 2, U: 4, A: 6)
> - **Learning Hours:** 06 Hours
> - **Course Outcome:** CO5 — Identify defect to improve the overall quality of the software using automated testing tools.
> - **MSBTE Syllabus Topics:**
> - **5.1 Test planning: Preparing a test plan**
> - **5.2 Test management: Test infrastructure management**
> - **5.3 Test reporting: Executing test cases, preparing test summary report**
> - **5.4 Definition and types of defect, defect life cycle, defect template**
> - **5.5 Comparison of manual testing and automation testing**
> - **5.6 Metrics and measurement: Types of metrics - product metrics and process metrics**
> - **Connected Units:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[SET - PYQ & Current Syllabus Audit|🎯 Master PYQ & Current Syllabus Audit]], [[Unit 4 - Basics of Software Testing]], [[MSBTE Formula & Numerical Problem Solver]], [[MSBTE Important Question Bank & Model Answers]].

> [!tip] 🎯 Unit V: Authoritative PYQ Master Exam Mapping Grid (Current K-Scheme & Compatible Papers)
> **Syllabus Coverage:** MSBTE K-Scheme 315332 + Filtered Repeated PYQ Evidence (S26, W25, S25, W24, S24, W23, S23, S22).
> **Paper Codes:** `315332` = Current SET Subject | `22413` = Old Software Engineering | `22518` = Old Software Testing
> **Session Abbreviations:** `S26` = Summer 2026 | `W25` = Winter 2025 | `S25` = Summer 2025 | `W24` = Winter 2024 | `S24` = Summer 2024 | `W23` = Winter 2023 | `S23` = Summer 2023 | `S22` = Summer 2022
> **Unit Weightage:** 12 Marks (R: 2, U: 4, A: 6) | **Weightage Share:** 17.14% of Theory Paper
> 
> | # | Important Examination Question | Marks | Verified Exam Session Appearances & Paper Codes | Target Note Section | Priority Status |
> |:---:|---|:---:|---|---|:---:|
> | **1** | Define Test Plan and explain its benefits. | **2M / 4M** | S26 (315332) Q1(c), W24 (22518) Q1(c), S24 (22518) Q1(c), S23 (22518) Q1(b) | [Test Plan & Benefits](#51-test-planning-preparing-a-test-plan) | 🌟 **Highest Priority (4x)** |
> | **2** | Explain the steps involved in preparing a Test Plan. | **4M / 6M** | W24 (22518) Q4(c), W24 (22518) Q6(b), S24 (22518) Q6(b), S23 (22518) Q6(b), S22 (22518) Q6(b) | [Steps in Preparing Test Plan](#test-planning-activities--steps-to-prepare-a-test-plan) | 🌟 **Highest Priority (5x)** |
> | **3** | Explain Test Infrastructure Management with its components. | **4M / 6M** | W25 (315332) Q5(c), W24 (22518) Q4(b), S24 (22518) Q4(c), S23 (22518) Q3(b), S22 (22518) Q3(b) | [Test Infrastructure](#52-test-management-test-infrastructure-management) | 🌟 **Highest Priority (5x)** |
> | **4** | Explain Test Summary Report and its contents. | **4M / 6M** | S26 (315332) Q2(d), W24 (22518) Q2(c), S24 (22518) Q2(c), S22 (22518) Q4(b) | [Test Summary Report (TSR)](#53-test-reporting-executing-test-cases-preparing-test-summary-report) | 🌟 **Highest Priority (4x)** |
> | **5** | Explain Defect Life Cycle with a neat diagram. | **4M / 6M** | S26 (315332) Q3(d), S25 (22518) Q2(d), S25 (22518) Q4(d), W24 (22518) Q3(c), S24 (22518) Q3(c), W23 (22518) Q3(c), W23 (22518) Q6(c), S23 (22518) Q3(c), S22 (22518) Q3(c) | [Defect Life Cycle](#the-complete-defect-life-cycle-10-sequential-states) | 🌟 **Highest Priority (9x! #1 Most Repeated)** |
> | **6** | Prepare a Defect Report using a suitable Defect Template. | **4M / 6M** | W25 (315332) Q6(c), S25 (22518) Q6(b), W24 (22518) Q6(c), S24 (22518) Q6(c), W23 (22518) Q4(d) | [Defect Report Template](#standard-defect-report-template-winter-2025-q6c-6-marks-model-answer) | 🌟 **Highest Priority (5x)** |
> | **7** | Explain different types of defects. | **2M / 4M** | W25 (315332) Q1(e), S25 (22518) Q1(d), W24 (22518) Q1(e), S23 (22518) Q1(e) | [5 Core Categories of Defects](#the-5-core-categories-of-software-defects) | ⚡ High Yield (4x) |
> | **8** | Differentiate between Manual Testing and Automation Testing. | **4M / 6M** | W24 (22518) Q2(d), S24 (22518) Q3(d), S23 (22518) Q1(f), S23 (22518) Q4(d), S22 (22518) Q3(d) | [Manual vs Automation](#55-comparison-of-manual-testing-and-automation-testing) | 🌟 **Highest Priority (5x)** |
> | **9** | Explain the need and importance of Metrics and Measurement. | **4M** | S26 (315332) Q4(d), S23 (22518) Q5(c), S22 (22518) Q5(c) | [Need of Metrics](#56-metrics-and-measurement-types-of-metrics---product-metrics-and-process-metrics) | ⚡ High Yield (3x) |
> | **10** | Explain Product Metrics and Process Metrics with examples. | **4M / 6M** | S23 (22518) Q5(c) | [Product vs Process Metrics](#product-metrics-vs-process-metrics-master-comparison) | 🌟 **Highest Priority** |
> 
> > [!important] 🌟 Highest-Priority Unit V Questions (Must Prepare):
> > 1. **Test Plan and its benefits** (Clear scope, resource estimation, risk planning).
> > 2. **Steps for preparing a Test Plan** (6 activities / IEEE 829 structure).
> > 3. **Test Infrastructure Management** (Hardware, software, network, test beds).
> > 4. **Test Summary Report (TSR)** (Core sections, variance analysis, pass/fail metrics).
> > 5. **Defect Life Cycle with diagram** (New $\to$ Assigned $\to$ Open $\to$ Fixed $\to$ Retest $\to$ Closed).
> > 6. **Defect Report Template** (Standard 12-field tabular format with practical scenario).
> > 7. **Manual vs Automation Testing** (Differences, ROI, and when to automate).
> > 8. **Product Metrics and Process Metrics** (Internal attributes vs development process effectiveness).
> >
> > **#1 Most Repeated Topic:** **Defect Life Cycle** (Repeated in 9 distinct exam sessions across S26, S25, W24, S24, W23, S23, S22). It is mandatory to practice the state transition diagram, phase definitions, and defect logging template.

---

## 5.1 Test planning: Preparing a test plan

> [!tip] 🎯 PYQ Insight — Question 1 (🌟 Highest Priority • Repeated 4 Times!) | S26 (315332) Q1(c), W24 (22518) Q1(c), S24 (22518) Q1(c), S23 (22518) Q1(b) [2/4 Marks]
> **Examiner Angle:** Define Test Plan and explain its benefits.

> [!important] Definition: Test Plan 
> A **Test Plan** is a formal document (IEEE 829 standard) that outlines the scope, objective, strategy, schedule, resources (hardware/software/people), and test deliverables required to conduct testing for a software product.

#### Benefits of a Test Plan:
1. **Clear Scope & Roadmap:** Establishes boundaries of what features are to be tested and what features are excluded, avoiding scope creep.
2. **Resource & Budget Estimation:** Helps project managers estimate human effort, hardware servers, testing software, and project costs.
3. **Roles & Responsibilities:** Clearly assigns accountability to QA Leads, Test Engineers, and Environment Administrators.
4. **Risk Identification:** Uncovers technical and operational testing risks early and documents mitigation contingency plans.

#### Test Planning Activities & Steps to Prepare a Test Plan:

> [!tip] 🎯 PYQ Insight — Question 2 (🌟 Highest Priority • Repeated 5 Times!) | W24 (22518) Q4(c), W24 (22518) Q6(b), S24 (22518) Q6(b), S23 (22518) Q6(b), S22 (22518) Q6(b) [4/6 Marks]
> **Examiner Angle:** Explain the steps involved in preparing a Test Plan (IEEE 829).

1. **Analyze System & Scope:** Review SRS, architecture diagrams, and user stories.
2. **Define Test Strategy:** Decide test types (functional, load, security), test levels, and tools.
3. **Establish Objectives & Pass/Fail Criteria:** Quantify exit benchmarks (e.g. 100% Critical test cases passed).
4. **Plan Resource & Test Environment:** Identify required hardware, OS, browsers, and staging test servers.
5. **Estimate Effort & Prepare Schedule:** Break testing into phases and assign timelines to each milestone.
6. **Determine Test Deliverables:** Outline test plans, defect logs, test scripts, and test summary reports.

### Test Plan Components Tree Diagram

![IEEE 829 Standard Test Plan Architecture](assets/ieee-829-test-plan-structure.png)
*(Fig. 5.1: IEEE 829 Standard Test Plan Architecture — 16 Core Architectural Dimensions)*

### IEEE 829 Standard Test Plan Structure (Core Exam Sections)

| Section | Architectural Element         | Description & Practical Purpose                                    | Applied Example (Online Shopping System W25 Q6c)                                                              |
| :-----: | :---------------------------- | :----------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
|  **1**  | **Test Plan Identifier**      | Unique corporate document tracking ID and version number.          | `TP_ESHOP_V2.1`                                                                                               |
|  **2**  | **Introduction**              | Executive summary of software objectives and testing scope.        | Verification of e-commerce checkout and payment gateway integration.                                          |
|  **3**  | **Test Items**                | Explicit software modules, builds, or packages to be tested.       | Product Catalog v3.0, Shopping Cart v2.4, Razorpay Payment API.                                               |
|  **4**  | **Features to be Tested**     | Functional and non-functional requirements in testing scope.       | Add to Cart, Discount coupon application, OTP validation, PNR/receipt generation.                             |
|  **5**  | **Features Not to be Tested** | Excluded items (out of scope for current test release).            | Vendor Inventory Backend (Phase 2), Third-party Courier Logistics Sync.                                       |
|  **6**  | **Approach (Strategy)**       | Overall testing methodology, test levels, and tools.               | Automated API testing via Postman; Regression testing via Selenium; Security penetration.                     |
|  **7**  | **Item Pass/Fail Criteria**   | Clear quantitative threshold for accepting or rejecting a build.   | **Pass:** 100% Critical test cases pass, 0 blocker bugs. **Fail:** $>1$ High-severity bug open.               |
|  **8**  | **Suspension Criteria**       | Conditions under which testing must be temporarily halted.         | Testing halts if database connectivity fails or server crash rate $>10\%$.                                    |
|  **9**  | **Test Deliverables**         | Formal documents submitted before, during, and after testing.      | **Test Plan**, **Test Cases**, **Traceability Matrix (RTM)**, **Defect Logs**, **Test Summary Report (TSR)**. |
| **10**  | **Environmental Needs**       | Hardware, OS, browser matrix, test databases, and network configs. | AWS QA Cloud staging, Ubuntu Linux, Chrome/Firefox/Safari, Mock Payment Sandbox.                              |
| **11**  | **Responsibilities**          | Division of tasks across roles (QA Lead, Testers, Developers).     | QA Lead: Strategy & Approval; Test Engineer: Scripting & Execution; Dev: Bug fixing.                          |
| **12**  | **Schedule**                  | Milestones, task dependencies, and deadlines for each test phase.  | Test Design: Days 1–5; Execution Cycle 1: Days 6–10; Retesting: Days 11–14.                                   |

---

## 5.2 Test management: Test infrastructure management

> [!tip] 🎯 PYQ Insight — Question 3 (🌟 Highest Priority • Repeated 5 Times!) | W25 (315332) Q5(c), W24 (22518) Q4(b), S24 (22518) Q4(c), S23 (22518) Q3(b), S22 (22518) Q3(b) [4/6 Marks]
> **Examiner Angle:** Explain Test Infrastructure Management with its components and environments (Dev, QA, Staging, Production).

> [!important] Definition: Test Infrastructure Management
> **Test Infrastructure Management** is the setup and maintenance of hardware, test servers, operating systems, networks, and tools needed to run tests reliably.

### Test Management Lifecycle Flow

![Test Management Lifecycle Architecture](assets/test-management-lifecycle.png)
*(Fig. 5.2A: End-to-End Test Management Lifecycle: Strategy, Traceability, Execution, and Governance)*

### 4-Tier Test Infrastructure Environment Architecture

To ensure high quality, software builds must transition progressively through 4 strictly segregated runtime environments:

![4-Tier Enterprise Test Infrastructure Environment](assets/test-infrastructure-environments.png)
*(Fig. 5.2B: 4-Tier Enterprise Test Infrastructure Architecture — Dev, QA, Staging, and Production Isolation)*

| Environment Tier | Core Purpose & Scope | Verification Focus | Primary Users | Access Restrictions |
| :--- | :--- | :--- | :--- | :--- |
| **1. Development (Dev)** | Local or shared sandbox where developers write code and compile builds. | **Unit Testing**, Static code analysis, and component-level debugging. | Developers, Architects | Unrestricted developer read/write access. |
| **2. QA / Testing (Test)** | Dedicated staging environment configured to mirror production architecture. | **System Testing**, Functional, Integration, and Regression test execution. | QA Test Engineers, Automation SDETs | Testers have full execution; developers have read-only logs. |
| **3. Staging (Pre-Prod / UAT)** | Exact 1:1 hardware and software replica of the production system. | **User Acceptance Testing (UAT)**, Load/Stress testing, Alpha/Beta testing. | Clients, Business Analysts, UAT Testers | Locked-down; mirrors live production data (anonymized). |
| **4. Production (Live)** | Live corporate data center or cloud host where real end-users operate. | Real-world transactions, operational uptime, and telemetry monitoring. | Real End-Users, Customers, DevOps | Highly restricted access; changes require strict CAB approval. |

---

### The 6 Key Resources for Test Infrastructure Management

![Test Infrastructure Resource Management Hierarchy](assets/test-infrastructure-resources.png)
*(Fig. 5.2C: Resource Taxonomy for Enterprise Test Infrastructure Management)*

1. **Hardware Infrastructure:** Physical and virtual dedicated application servers, database instances, client workstations, and mobile device labs.
2. **Software & Operating System Platforms:** Multi-OS matrix (Windows 11, Ubuntu Linux, macOS, Android, iOS), cross-browser environments (Chrome, Firefox, Safari, Edge), and database engines (PostgreSQL, Oracle).
3. **Test Automation Tools & Frameworks:** Defect tracking systems (**Jira, Bugzilla**), automated UI test runners (**Selenium WebDriver, Playwright**), API testers (**Postman**), and performance simulators (**Apache JMeter**).
4. **Network Topologies:** Isolated QA subnets, secure VPN tunnels, firewalls, and bandwidth emulators (simulating 3G/4G/5G mobile latencies).
5. **Test Data & Seed Databases:** Sanitized, masked replicas of production databases with automated seeding scripts and rollback capabilities.
6. **Technical Support Personnel:** Dedicated DevOps and CI/CD engineers, system administrators, and database administrators (DBAs) responsible for environment health.

---

## 5.3 Test reporting: Executing test cases, preparing test summary report

> [!tip] 🎯 PYQ Insight — Question 4 (🌟 Highest Priority • Repeated 4 Times!) | S26 (315332) Q2(d), W24 (22518) Q2(c), S24 (22518) Q2(c), S22 (22518) Q4(b) [4/6 Marks]
> **Examiner Angle:** Explain Test Summary Report and its contents. State why TSR is essential for release decisions.
> *The Test Summary Report is the definitive deliverable of STLC Phase 6. Examiners test its 5 core structural sections in 4-mark questions.*
> [!important] Definition: Test Summary Report (TSR)
> A **Test Summary Report (TSR)** is a final document prepared at the end of testing that summarizes test results, bug counts, and gives a **Go / No-Go** release decision.

### Test Summary Report (TSR) 5 Core Sections

| Section No. | Report Section Name | Core Information Provided | Applied Example |
| :---: | :--- | :--- | :--- |
| **1** | **Executive Overview** | Summary of testing scope, objectives, test duration, and environment used. | Test cycle completed for Mobile Banking v4.2 on Android & iOS. |
| **2** | **Variance Analysis** | Explains any deviations or changes made from the original Test Plan. | Performance testing delayed by 2 days due to server downtime. |
| **3** | **Test Execution Summary** | Quantitative counts: Total planned, executed, passed, failed, and blocked cases. | Total: 200, Executed: 200, Passed: 190 (95%), Failed: 10, Blocked: 0. |
| **4** | **Defect Summary & Metrics** | Complete breakdown of discovered defects categorized by severity and status. | Critical: 0 Open, Major: 2 Open (workaround ready), Minor: 8 Open. |
| **5** | **Release Recommendation** | Formal QA verdict (**Go / No-Go / Conditional Go**) for production deployment. | **Recommendation: GO FOR RELEASE** — All Critical exit criteria met. |

> [!example] TSR Execution Scorecard Example
> Total Test Cases: **200** | Executed: **200 (100%)** | Passed: **190 (95.0%)** | Failed: **10 (5.0%)** | Blocked: **0** | **Verdict: PASS**

---

## 5.4 Definition and types of defect, defect life cycle, defect template

> [!tip] 🎯 PYQ Insight — Question 7 (Repeated 4 Times) | W25 (315332) Q1(e), S25 (22518) Q1(d), W24 (22518) Q1(e), S23 (22518) Q1(e) [2/4 Marks]
> **Examiner Angle:** Define defect and explain different types of software defects.

> [!important] Definition: Software Defect 
> A **Defect (Bug)** is any difference between the **actual result** seen on screen and the **expected result** specified in the requirements document.

### The 5 Core Categories of Software Defects

| Defect Classification | Failure Symptom & Cause | Concrete Real-World Example |
| :--- | :--- | :--- |
| **1. Functional Defects** | Software fails to perform a functional requirement correctly. | Clicking 'Pay Now' deducts wallet balance but does not issue an order receipt. |
| **2. GUI / Usability Defects** | Visual interface alignment errors, overlapping widgets, truncated text. | Login button is covered by the footer navbar on 1080p screens. |
| **3. Performance Defects** | Severe response latency, high CPU/RAM memory leaks under normal load. | Search query takes 18 seconds to return 10 results; memory leaks after 50 queries. |
| **4. Security Defects** | Flaws exposing sensitive data, missing authentication, injection vulnerabilities. | Passwords displayed as cleartext in URL parameters; SQL injection in search box. |
| **5. Compatibility Defects** | Application fails to render or function on specific browsers, OS, or viewports. | Checkout dropdown breaks on Safari iOS while working on Google Chrome. |

---

### The Complete Defect Life Cycle (10 Sequential States)

> [!tip] 🎯 PYQ Insight — Question 5 (🌟 Highest Priority • #1 Most Repeated • 9 Times!) | S26 (315332) Q3(d), S25 (22518) Q2(d), S25 (22518) Q4(d), W24 (22518) Q3(c), S24 (22518) Q3(c), W23 (22518) Q3(c), W23 (22518) Q6(c), S23 (22518) Q3(c), S22 (22518) Q3(c) [4/6 Marks]
> **Examiner Angle:** Explain Defect Life Cycle with a neat diagram and state the working of each phase.

> [!important] Definition: Defect Life Cycle (Bug Life Cycle)
> The **Defect Life Cycle** is the series of stages a bug goes through from initial discovery to final verification: **New $\rightarrow$ Assigned $\rightarrow$ Open $\rightarrow$ Fixed $\rightarrow$ Retest $\rightarrow$ Closed**.

The **Defect Life Cycle (Bug Life Cycle)** governs the exact sequence of states that a discovered defect transitions through from initial discovery to final closure:

![Complete Defect Life Cycle State Machine](assets/defect-life-cycle.png)
*(Fig. 5.4A: Comprehensive Defect Life Cycle — State Transitions, Triage Gates, and Resolution Workflows)*

#### Defect Life Cycle State Transition Table

| State Name | Current Owner | State Description & Trigger Condition | Transition Path |
| :--- | :--- | :--- | :--- |
| **1. New** | Tester | Defect is discovered and logged into the tracking tool (Jira) for the first time. | Moves to $\to$ **Assigned** |
| **2. Assigned** | QA Lead / PM | QA Lead or Triage Lead validates bug and assigns it to the responsible developer. | Moves to $\to$ **Open** |
| **3. Open** | Developer | Developer actively analyzes root cause, inspects code, and replicates the bug. | Moves to $\to$ **Fixed** or **Rejected** |
| **4. Fixed** | Developer | Developer modifies source code, passes local unit tests, and commits the fix. | Moves to $\to$ **Pending Retest** |
| **5. Pending Retest** | DevOps / QA | Code fix is deployed to the dedicated QA staging server for verification. | Moves to $\to$ **Retest** |
| **6. Retest** | Tester | Test Engineer re-runs the original failing test case in the QA environment. | Moves to $\to$ **Verified** (if passes) or **Reopened** (if fails) |
| **7. Verified** | Tester | Tester confirms the bug no longer occurs and functions as expected. | Moves to $\to$ **Closed** |
| **8. Closed** | Tester / Lead | Fix is formally approved and signed off; defect is officially closed. | Terminal State (Archived) |
| **9. Reopened** | Tester | Fix failed verification; defect still occurs or caused a regression. | Sent back to $\to$ **Open** (Developer) |
| **10. Rejected** | Developer | Developer demonstrates that system works as designed according to SRS (*"Not a Bug"*). | Resolved / Rejected State |

---

### Standard Defect Report Template (Winter 2025 Q6c 6 Marks Model Answer)

> [!tip] 🎯 PYQ Insight — Question 6 (🌟 Highest Priority • Repeated 5 Times!) | W25 (315332) Q6(c), S25 (22518) Q6(b), W24 (22518) Q6(c), S24 (22518) Q6(c), W23 (22518) Q4(d) [4M / 6M]
> **Examiner Angle:** Prepare a Defect Report using a suitable Defect Template (e.g., avatar upload error, ATM cash withdrawal failure, login password validation).

An industry-standard defect report must provide developers with all data required to reproduce the bug without ambiguity:

| Standard Field Name | Concrete Applied Field Value (Examiner Model Answer) |
| :--- | :--- |
| **Defect ID** | `BUG_CHK_2026_089` |
| **Defect Title / Summary** | System crashes with `NullPointerException` when uploading user avatar $> 5\text{MB}$ |
| **Reported By (Reporter)** | Rohit Sharma (QA Test Engineer) |
| **Date of Discovery** | 24-October-2026 |
| **Module / Subsystem** | User Profile Settings $\to$ Avatar Upload Handler |
| **Environment Details** | QA Staging Server, Windows 11 Enterprise, Chrome v128.0, PostgreSQL v16 |
| **Defect Severity** | **Major** (Functional crash on key feature; system recovers on refresh) |
| **Defect Priority** | **P2 — High** (Must be resolved before the upcoming sprint release) |
| **Preconditions** | User logged into account with valid credentials; navigated to Profile page |
| **Step-by-Step Reproduction Steps** | 1. Navigate to `https://qa.shop.com/profile`<br>2. Click 'Upload Profile Photo' button<br>3. Select file `high_res_photo.png` (File size: $6.2\text{ MB}$)<br>4. Click 'Save Profile' |
| **Expected Result** | System displays error modal: ***"File size exceeds 5MB limit. Please upload a smaller image."*** |
| **Actual Observed Result** | Page turns white; HTTP 500 error returned; Tomcat console logs `NullPointerException`. |
| **Defect Status** | **Assigned** (Assigned to Developer: Anand V.) |
| **Evidence Attachments** | `crash_stacktrace.log`, `screen_recording_089.mp4`, `sample_6mb_image.png` |

---

### Applied MSBTE Board Defect Report Scenarios (VVI Q48 Model Answers)

> [!tip] 🎯 PYQ Insight — VVI Q48 | QB A8, B18, C4, C5 | Paper 22518 (S24, W23, S23, S22), 315332 (S24, W23) [4M / 6M] • Repeated 4 Times!
> **Examiner Angle:** "Write a defect report for an ATM where money is deducted from account but cash is not dispensed." OR "Write a defect report for password field accepting invalid length."

#### Scenario 1: ATM Cash Withdrawal Failure (Question Bank C5)
**Problem Statement:** In an ATM application, the user inserts a valid debit card, enters the correct PIN, and requests a withdrawal of ₹2,000. The ATM screen displays "Transaction Successful" and the user immediately receives an SMS stating ₹2,000 has been debited. However, the cash dispenser shutter does not open and **no cash is dispensed**.

| Field Name | Applied Scenario Field Value |
| :--- | :--- |
| **Defect ID** | `DEF_ATM_2026_042` |
| **Defect Title** | Cash not dispensed from ATM dispenser although amount is debited from bank balance |
| **Reported By** | Senior QA Test Engineer (ATM Hardware/Software Integration Lab) |
| **Date of Discovery** | 12-November-2026 |
| **Module / Subsystem** | Cash Dispenser Module $\leftrightarrow$ Core Banking Gateway Service |
| **Defect Severity** | **Critical / Blocker** (Loss of customer funds; core financial transaction failure) |
| **Defect Priority** | **P1 — Urgent / Blocker** (Must be fixed immediately; production halt) |
| **Environment** | ATM Test Simulator v3.2, NCR Terminal Hardware, Windows 10 IoT, Staging Bank Switch |
| **Preconditions** | User card active with sufficient balance ($\ge ₹2,000$); ATM cash cassette contains currency |
| **Steps to Reproduce** | 1. Insert valid ATM chip card into card reader.<br>2. Enter correct 4-digit PIN (e.g., `4591`).<br>3. Select 'Fast Cash' or 'Withdrawal' $\to$ 'Savings Account'.<br>4. Enter amount ₹2,000 and press 'Confirm'.<br>5. Observe screen message, account balance deduction, and physical cash slot. |
| **Expected Result** | ATM hardware cash shutter opens, dispenses two ₹500 and one ₹1,000 notes (₹2,000 total), generates receipt, and deducts ₹2,000 from account. |
| **Actual Observed Result** | Screen displays *"Transaction Successful"* and SMS received confirming ₹2,000 debited, but **cash dispenser shutter remains closed and 0 cash is ejected**. No physical error beep. |
| **Defect Status** | **New / Assigned** (Assigned to Embedded Hardware/Software Lead) |
| **Attachments** | `atm_terminal_transaction.log`, `hardware_actuator_trace.pcap`, `cctv_timecode.mp4` |

#### Scenario 2: Login Password Length Validation Failure (Question Bank C4)
**Problem Statement:** In the user authentication module, the SRS specifies that a password must be between 8 and 16 characters. During testing, entering a 2-character password allows registration/login without throwing any validation error.

| Field Name | Applied Scenario Field Value |
| :--- | :--- |
| **Defect ID** | `DEF_AUTH_2026_015` |
| **Defect Title** | Password field accepts 2-character string violating SRS minimum 8-character length policy |
| **Reported By** | Test Engineer (Security & Functional QA Team) |
| **Date of Discovery** | 10-November-2026 |
| **Module / Subsystem** | User Registration & Authentication $\to$ Client/Server Form Validator |
| **Defect Severity** | **Major / High** (Severe security vulnerability; allows weak passwords) |
| **Defect Priority** | **P2 — High** (Must be resolved before security audit sign-off) |
| **Environment** | QA Web Staging, Chrome v128, Node.js v20 Express Backend |
| **Preconditions** | User is on the `/register` or `/login` page with unauthenticated session |
| **Steps to Reproduce** | 1. Open URL `https://portal.polytechnic.edu/register`.<br>2. Enter valid Email: `student@test.com`.<br>3. Enter 2-character Password: `ab`.<br>4. Click 'Create Account' button. |
| **Expected Result** | Form validation triggers; red error message displayed: *"Password must contain at least 8 characters."* Registration request rejected. |
| **Actual Observed Result** | No validation error shown; HTTP 201 Created returned; account created successfully with password `ab`. |
| **Defect Status** | **Open** (Assigned to Frontend & Backend Auth Developer) |
| **Attachments** | `password_bypass_screenshot.png`, `network_payload_har.json` |

---

### Defect Severity vs Defect Priority

> [!important] Definition: Defect Severity
> **Defect Severity** measures the technical impact of a bug on the software (e.g., Critical, Major, Minor), assessed by the **Tester**.

> [!important] Definition: Defect Priority
> **Defect Priority** measures how urgently a bug needs to be fixed (e.g., P1-Urgent, P2-High, P3-Low), decided by the **Project Manager / Product Owner**.

#### The 4-Quadrant Permutation Matrix (Severity vs Priority)

> [!danger] High-Risk Syllabus Blindspot: Severity vs Priority Matrix
> *Examiners frequently ask for examples of “High Severity, Low Priority” or “Low Severity, High Priority”.*

| Severity / Priority Quadrant | Strategic Engineering Description | Concrete Real-World Industry Example |
| :--- | :--- | :--- |
| **High Severity, High Priority** | Critical runtime defect crippling core business transactions immediately. | E-commerce payment checkout crashes upon clicking 'Submit Order'. |
| **Low Severity, High Priority** | Minor technical flaw with negligible system damage, but severe corporate or brand impact. | The company's brand logo or CEO's name is misspelled on the public homepage. |
| **High Severity, Low Priority** | Catastrophic system crash that only triggers under bizarre, negligible edge cases. | Complete server crash when exporting 100,000 PDF reports on obsolete Windows 98. |
| **Low Severity, Low Priority** | Minor cosmetic or styling imperfection that does not hinder user transactions. | A faint font discoloration or comma typo in the 'Terms of Service' footer text. |

---

## 5.5 Comparison of manual testing and automation testing

> [!important] Definition: Manual Testing
> **Manual Testing** is testing software by hand without using automated tools or scripts to find bugs and check user experience.

> [!important] Definition: Automation Testing
> **Automation Testing** is using automated testing tools (like Selenium or Postman) to run pre-scripted tests quickly and repeatedly without human effort.

> [!tip] 🎯 PYQ Insight — Question 8 (🌟 Highest Priority • Repeated 5 Times!) | W24 (22518) Q2(d), S24 (22518) Q3(d), S23 (22518) Q1(f), S23 (22518) Q4(d), S22 (22518) Q3(d) [4M / 6M]
> - **Examiner Angle:** Differentiate between Manual Testing and Automation Testing. State the benefits of Automation Testing and limitations of Manual Testing.

### Decision Diagram: When to Automate?

![Test Automation Feasibility and Decision Framework](assets/test-automation-decision-tree.png)
*(Fig. 5.5: Automation Feasibility Decision Framework — Stability, Repetition, and ROI Analysis)*

### Master Comparison Table: Manual Testing vs Automation Testing

| Manual Testing | Automation Testing |
| :--- | :--- |
| 1. **How it is performed:** Human testers run test cases step-by-step by clicking and typing without tools. | 1. **How it is performed:** Special software tools and written scripts run tests automatically. |
| 2. **Execution speed:** **Slow**; limited by human typing and reading speed. | 2. **Execution speed:** **Very fast**; tools can execute hundreds of test cases in seconds. |
| 3. **Initial setup cost:** **Low setup cost**; does not require costly tools or framework programming. | 3. **Initial setup cost:** **High setup cost**; requires purchasing tool licenses and writing test scripts. |
| 4. **Repeated test cost:** High cost over time because human testers must be paid for each testing cycle. | 4. **Repeated test cost:** Very low cost per run; the same automated scripts can be run endless times for free. |
| 5. **Accuracy & fatigue:** Prone to human tiredness, boredom, and careless mistakes during repeated runs. | 5. **Accuracy & fatigue:** **100% accurate and repeatable**; tools never get tired or miss steps. |
| 6. **Best suited for:** Usability testing, exploratory testing, and ad-hoc visual checks. | 6. **Best suited for:** Regression testing, load/performance testing, and repetitive batch tests. |
| 7. **Tool knowledge:** No programming or testing tool knowledge is needed. | 7. **Tool knowledge:** Requires skills in test tools like **Selenium, JMeter, or Postman**. |

---

### Benefits of Test Automation & Limitations of Manual Testing

> [!tip] 🎯 PYQ Insight — VVI Q45 | QB A9, B22, B23 | Paper 22518 (S24, W23, S23, S22, W22), 315332 (S24, W23) [4 Marks] • Repeated 5 Times!
> **Examiner Angle:** State 4 benefits of test automation. State 4 limitations of manual testing.

#### 1. Benefits of Test Automation:
1. **High Speed & Efficiency:** Automated scripts execute tests up to 10–15 times faster than human manual testers, allowing thousands of test cases to run overnight.
2. **High Reliability & Precision:** Eliminates human fatigue, monotony, and transcription errors; executes the exact same steps and asserts outcomes with 100% precision.
3. **Reusability & Regression Coverage:** Test scripts can be executed repeatedly across different builds, versions, and environments without extra marginal cost.
4. **Enables Performance & Load Simulation:** Can simulate 10,000+ simultaneous virtual users executing concurrent transactions, which is physically impossible with manual testing.

#### 2. Limitations of Manual Testing:
1. **Time-Consuming & Slow:** Step-by-step execution by humans requires significant time, delaying sprint releases.
2. **Prone to Human Error:** Testers can easily miss subtle UI bugs, overlook edge cases, or make typing mistakes due to boredom in repetitive testing.
3. **High Ongoing Labor Cost:** Requires hiring and paying a large team of manual testers for every regression test cycle.
4. **Impractical for Complex & High-Volume Tests:** Cannot manually execute stress, volume, concurrency, or load testing involving thousands of simultaneous hits.

---

## 5.6 Metrics and measurement: Types of metrics - product metrics and process metrics

> [!tip] 🎯 PYQ Insight — Question 9 (Repeated 3 Times) | S26 (315332) Q4(d), S23 (22518) Q5(c), S22 (22518) Q5(c) [4 Marks]
> **Examiner Angle:** Explain the need and importance of Metrics and Measurement in software testing.
> **MSBTE Model Answer (Need of Metrics and Measurement):**
> 1. **Quality Assessment:** Provides objective, quantitative data on software defect density, test coverage, and product reliability.
> 2. **Progress & Milestone Tracking:** Enables project managers to track test case execution velocity, defect discovery rates, and schedule adherence.
> 3. **Process Improvement:** Helps identify bottlenecks in the development process to improve developer productivity and testing effectiveness.
> 4. **Cost & Resource Estimation:** Provides empirical baseline historical data to accurately estimate effort, cost, and staffing for future projects.

> [!important] Definition: Software Metrics 
> A **Software Metric** is a numerical measurement of software size, quality, or development speed (e.g., LOC, Function Points, Defect Density).

> [!important] Definition: Product Metrics
> **Product Metrics** measure characteristics of the software product itself, such as its size (LOC/FP), complexity, and reliability (Defect Density).

> [!important] Definition: Process Metrics
> **Process Metrics** measure the performance of the development and testing process, such as testing speed, developer productivity, and Defect Removal Efficiency (DRE).

![Software Engineering Metrics: Product vs Process Architecture](assets/product-vs-process-metrics.png)
*(Fig. 5.6: Comprehensive Software Metrics Taxonomy — Differentiating Product Attributes and Process Capabilities)*

### Product Metrics vs Process Metrics Master Comparison

> [!tip] 🎯 PYQ Insight — Question 10 (🌟 Highest Priority) | S23 (22518) Q5(c) [4/6 Marks]
> **Examiner Angle:** Explain Product Metrics and Process Metrics with examples (or differentiate between them).

| Product Metrics | Process Metrics |
| :--- | :--- |
| 1. **What is measured:** Measures the size, quality, and complexity of the **software product itself**. | 1. **What is measured:** Measures the speed, efficiency, and effectiveness of the **development and testing process**. |
| 2. **When measured:** Calculated after creating software deliverables (such as SRS, code files, or builds). | 2. **When measured:** Tracked continuously throughout all stages of project development. |
| 3. **Main objective:** To assess software reliability, defect rate, and code quality. | 3. **Main objective:** To find bottlenecks, improve team speed, and make development better. |
| 4. **Key examples:** Lines of Code (LOC), Function Points (FP), Defect Density, and Cyclomatic Complexity. | 4. **Key examples:** Defect Removal Efficiency (DRE), Defect Leakage Rate, and Test Execution Speed. |

---

### Core Defect Metric Formulas & Solvers

> [!danger] High-Risk Syllabus Blindspot: Defect Metrics Solved Numericals
> *Students must know the exact formulas and relationships between Defect Density, DRE, and Leakage Rate.*

#### 1. Defect Density
Measures the number of defects discovered relative to the physical size of the software module:
$$\mathbf{\text{Defect Density}} = \frac{\mathbf{\text{Total Number of Known Defects}}}{\mathbf{\text{Software Size in KLOC (or Function Points)}}}$$

#### 2. Defect Removal Efficiency (DRE)
Measures the percentage efficacy of internal verification/validation activities at filtering out defects before release to clients:
$$\mathbf{\text{DRE (\%)} = \left[ \frac{E}{E + D} \right] \times 100}$$
*Where:*
- $E$ = Number of errors/defects discovered **internally** by development & QA before customer release.
- $D$ = Number of defects discovered **externally** by users or clients in production after delivery.

#### 3. Defect Leakage Rate
Measures the percentage of total software flaws that bypassed internal quality filters and escaped into production:
$$\mathbf{\text{Defect Leakage Rate (\%)} = \left[ \frac{D}{E + D} \right] \times 100 = 100\% - \text{DRE (\%)}}$$

---

### Solved MSBTE Board Numerical Problem (4 Marks / 6 Marks)

> [!example] Solved Numerical: Defect Density, DRE, and Defect Leakage Rate
> **Problem Statement:** In an enterprise banking project developed with a size of **40 KLOC**, the internal software testing team identified **160 defects** during development and system testing ($E = 160$). During the first 6 months of live production operations, the client and banking customers logged **40 defects** ($D = 40$).
> 
> **Calculate:**
> 1. Total Number of System Defects
> 2. Software Defect Density (defects/KLOC)
> 3. Defect Removal Efficiency (DRE)
> 4. Defect Leakage Rate
> 
> **Step-by-Step Solution:**
> 
> - **Step 1: Calculate Total Number of Defects:**
> $$\text{Total Defects} = E + D = 160 + 40 = \mathbf{200 \text{ defects}}$$
> 
> - **Step 2: Calculate Defect Density:**
> $$\text{Defect Density} = \frac{\text{Total Defects}}{\text{Size in KLOC}} = \frac{200}{40} = \mathbf{5.0 \text{ defects / KLOC}}$$
> 
> - **Step 3: Calculate Defect Removal Efficiency (DRE):**
> $$\text{DRE} = \left( \frac{E}{E + D} \right) \times 100 = \left( \frac{160}{200} \right) \times 100 = \mathbf{80.0\%}$$
> 
> - **Step 4: Calculate Defect Leakage Rate:**
> $$\text{Leakage Rate} = \left( \frac{D}{E + D} \right) \times 100 = \left( \frac{40}{200} \right) \times 100 = \mathbf{20.0\%}$$
> *(Cross-check validation: $\text{DRE} + \text{Leakage Rate} = 80\% + 20\% = 100.0\% \quad \checkmark$)*

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- ⬅️ **Previous Unit:** [[Software Engineering and Testing/Unit 4 - Basics of Software Testing|Unit 4: Basics of Software Testing]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver (DRE & Defect Density)]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
- 🧪 **UML & Testing Practical Manual:** [[Software Engineering and Testing/Software Testing & UML Practical Manual|Software Testing & UML Practical Manual]]
