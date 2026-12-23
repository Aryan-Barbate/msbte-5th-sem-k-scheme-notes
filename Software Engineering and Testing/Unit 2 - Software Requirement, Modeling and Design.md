---
title: "Unit II: Software Requirement, Modeling and Design"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
unit_no: 2
weightage_marks: 16
learning_hours: 10
tags:
 - msbte
 - software-engineering
 - unit2
 - requirement-engineering
 - software-design
 - 5th-sem
 - diploma
---

# 📐 Unit - II Software Requirement, Modeling and Design

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 16 Marks (R: 4, U: 4, A: 8) | **Weightage Share:** 22.86% of Theory Paper (Rank 2 Highest Weightage)
> - **Learning Hours:** 10 Hours
> - **Course Outcome:** CO2 — Use appropriate principles of software modeling to create data design.
> - **MSBTE Syllabus Topics:**
> - **2.1 Requirement engineering: Requirement engineering task, types of requirement, developing use-case**
> - **2.2 SRS (Software Requirements Specifications): Need of SRS, format and it's characteristics**
> - **2.3 Translating requirement model into design model**
> - **2.4 Design modelling: Fundamental design concepts - abstraction, information hiding, patterns, modularity, concurrency, verification, aesthetics**
> - **2.5 Design notations: Data flow diagram (DFD), structured flowcharts**
> - **Connected Units:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[SET - PYQ & Current Syllabus Audit|🎯 Master PYQ & Current Syllabus Audit]], [[Unit 1 - Basics of Software Engineering]], [[Unit 3 - Software Project Management]], [[Unit 4 - Basics of Software Testing]], [[MSBTE Important Question Bank & Model Answers]].

> [!tip] 🎯 Unit II: Authoritative PYQ Master Exam Mapping Grid (Current K-Scheme & Compatible Papers)
> **Syllabus Coverage:** MSBTE K-Scheme 315332 + Filtered Repeated PYQ Evidence (S26, W25, S25, W24, S24, W23, S23, S22).
> **Paper Codes:** `315332` = Current SET Subject | `22413` = Old Software Engineering | `22518` = Old Software Testing
> **Session Abbreviations:** `S26` = Summer 2026 | `W25` = Winter 2025 | `S25` = Summer 2025 | `W24` = Winter 2024 | `S24` = Summer 2024 | `W23` = Winter 2023 | `S23` = Summer 2023 | `S22` = Summer 2022
> **Unit Weightage:** 16 Marks (R: 4, U: 4, A: 8) | **Weightage Share:** 22.86% of Theory Paper (Rank 2 Highest Weightage)
> 
> | # | Important Examination Question | Marks | Verified Exam Session Appearances & Paper Codes | Target Note Section | Priority Status |
> |:---:|---|:---:|---|---|:---:|
> | **1** | State the need and importance of Software Requirement Specification (SRS). | **2M / 4M** | S26 (315332) Q1(d), W25 (315332) Q1(b), S25 (22413) Q1(c), W24 (22413) Q1(c), S24 (22413) Q1(c), W23 (22413) Q1(c), S22 (22413) Q4(b) | [Need of SRS](#need-of-srs-why-srs-is-essential) | 🌟 **Highest Priority (7x)** |
> | **2** | Explain the characteristics of a good SRS. | **2M / 4M** | S23 (22413) Q1(c) | [8 Characteristics of Good SRS](#8-quality-characteristics-of-a-good-srs) | ⚡ High Yield |
> | **3** | Explain different types of software requirements (Functional, Non-Functional, Domain, Module). | **4M / 6M** | S25 (22413) Q5(a), W25 (315332) Q5(a), S26 (315332) Q5(a) | [Functional vs Non-Functional](#functional-vs-non-functional-requirements) | 🌟 **Highest Priority (3x)** |
> | **4** | Draw a Use-Case Diagram for a given system with at least two actors and four use cases. | **4M / 6M** | W25 (315332) Q3(b), S26 (315332) Q3(b), W24 (22413) Q5(a), W23 (22413) Q5(a), S23 (22413) Q5(a) | [Use Case Modeling](#use-case-modeling) | 🌟 **Highest Priority (5x)** |
> | **5** | Draw DFD Level 0 and Level 1 for a given application. | **4M / 6M** | S26 (315332) Q2(a), S25 (22413) Q3(c), S25 (22413) Q6(a), W24 (22413) Q3(c), S24 (22413) Q3(c), W23 (22413) Q3(c), S22 (22413) Q3(b) | [Data Flow Diagram (DFD)](#1-data-flow-diagram-dfd) | 🌟 **Highest Priority (7x)** |
> | **6** | Explain the translation of Requirement Model into Design Model with a neat diagram. | **4M / 6M** | S26 (315332) Q4(b), S25 (22413) Q5(b), S24 (22413) Q6(b), W23 (22413) Q6(a), S22 (22413) Q5(b) | [Translating Req to Design](#23-translating-requirement-model-into-design-model) | 🌟 **Highest Priority (5x)** |
> | **7** | Define Abstraction and Information Hiding. | **2M** | S26 (315332) Q1(g), S22 (22413) Q1(c) | [Abstraction & Information Hiding](#1-abstraction) | 🌟 **Highest Priority (2x)** |
> | **8** | Explain fundamental design concepts such as Modularity, Patterns and Concurrency. | **4M** | Syllabus-based preparation; limited direct PYQ evidence | [Fundamental Design Concepts](#24-design-modelling-fundamental-design-concepts---abstraction-information-hiding-patterns-modularity-concurrency-verification-aesthetics) | ⚡ Syllabus Core |
> | **9** | Explain structured flowcharts and their symbols/notations. | **4M** | Syllabus-based preparation; limited direct PYQ evidence | [Structured Flowcharts](#2-structured-flowcharts) | ⚡ Syllabus Core |
> 
> > [!important] 🌟 Highest-Priority Unit II Questions: **1, 3, 4, 5, 6 and 7**
> > These core questions form the bedrock of Unit II marks and have appeared repeatedly across both K-Scheme and compatible past sessions.
> 
> > [!tip] 📊 Mandatory Board Exam Diagrams to Master for Unit II:
> > 1. **Use-Case Diagram** (Actors, boundary, use cases, include/extend relationships).
> > 2. **Context-Level DFD (Level 0)** (External entities, single central process, data flows).
> > 3. **Level 1 DFD** (Sub-processes, data stores, detailed inputs/outputs).
> > 4. **Requirement Model to Design Model Translation** (Data Design, Architectural Design, Interface Design, Component-Level Design).
> >
> > **Special Practical Preparation:** For Use-Case and DFD questions, practise **Library Management, Hotel Management, Railway Reservation, ATM, and Hospital Management** systems. The application scenario changes every semester, but the underlying diagram modeling rules remain identical!

---

## 2.1 Requirement engineering: Requirement engineering task, types of requirement, developing use-case

> [!tip] 🎯 PYQ Insight — Question 3 (🌟 Highest Priority • Repeated 3 Times!) | S25 (22413) Q5(a), W25 (315332) Q5(a), S26 (315332) Q5(a) [4/6 Marks]
> **Examiner Angle:** Explain different types of software requirements (functional vs non-functional) and identify/enlist requirements for specific modules of a software application (e.g., Employee Management modules in W25/S24, Online Shopping modules in S26/W23).

### Definition of Requirement Engineering & Requirement Analysis

> [!info] 📌 PYQ Insight — VVI Q16 | QB A1 | Paper 315332 (S24, W25 Q1(f)) [2M / 4M]
> **Examiner Angle:** Define the terms requirement engineering and requirement analysis. State their fundamental goals.

> [!important] Definition: Requirement Analysis
> **Requirement Analysis** is the process of studying and understanding user needs to find missing details, fix conflicts, and write clear, testable software requirements.

> [!important] Definition: Requirement Engineering
> **Requirement Engineering** is the step-by-step process of discovering, analyzing, documenting, and validating what the customer needs from a software system.

### 7 Core Tasks of Requirement Engineering

> [!info] 📌 PYQ Insight — QB B1 | Syllabus Core [4M / 6M]
> **Examiner Angle:** Explain the requirement engineering tasks in sequence (Inception to Management).

```mermaid
graph TD
 Inception --> Elicitation
 Elicitation --> Elaboration
 Elaboration --> Negotiation
 Negotiation --> Specification
 Specification --> Validation
 Validation --> Management

 Management -.->|Requirement Changes| Inception
 Validation -.->|Refinement| Elicitation
```
*Fig. 2.1 — Requirement Engineering Tasks*

| Task | Description | Key Focus Questions | Output / Deliverable |
|:---|:---|:---|:---|
| **1. Inception** | Establishes basic project scope, business necessity, and stakeholder community. | How did this project start? What is the business value? | Project charter, feasibility statement. |
| **2. Elicitation** | Proactively gathering requirements from users and domain experts. | What do stakeholders really need to accomplish? | Raw requirement list, user stories. |
| **3. Elaboration** | Expanding user needs into structured functional and behavioral models. | How do actors, classes, and use cases interact? | Analysis models, Use Cases, DFDs. |
| **4. Negotiation** | Reconciling conflicting priorities among stakeholders (cost, schedule, scope). | How do we prioritize core features within budget? | Prioritized requirement agreement. |
| **5. Specification** | Writing down all system details clearly in an official document. | What exactly is being built? | **System Requirements Specification (SRS)**. |
| **6. Validation** | Reviewing the SRS to guarantee it is complete, consistent, and error-free. | Are requirements testable? Any ambiguities? | Formal inspection report, signed baseline. |
| **7. Management** | Tracking, controlling, and auditing requirement changes throughout the SDLC. | How do we manage evolving customer requests? | Traceability Matrix (RTM), change logs. |

---

### Elicitation Techniques

| Technique | When to Use | Key Advantages | Key Limitations |
|:---|:---|:---|:---|
| **Interviews** | Early discovery with key stakeholders. | Direct feedback; builds personal rapport. | Time-consuming; interviewer bias. |
| **Questionnaires** | Broad audience / mass-market consumer software. | Fast data collection; statistical validation. | Low response rate; rigid pre-set questions. |
| **Observation** | Complex physical workflows hard to articulate. | Captures unspoken / implicit workflows. | Hawthorne effect (users act differently when watched). |
| **Workshops (JAD)** | Joint Application Development for conflict resolution. | Rapid consensus; high cross-team alignment. | Expensive; requires skilled neutral facilitator. |
| **Prototyping** | Unclear, fuzzy, or UI/UX-heavy requirements. | Tangible interactive feedback; clears ambiguity. | Users may mistake mock-up for finished system. |

---

### Functional vs Non-Functional Requirements

> [!tip] 🎯 PYQ Insight — VVI Q17 | QB A4, C1 | K-Scheme Syllabus Core [4 Marks]
> **Examiner Angle:** Describe functional and non-functional requirements with suitable examples (or differentiate between them).

> [!important] Definition: Functional Requirements (FR)
> **Functional Requirements** specify **WHAT** the software system must do. They define the functions, features, calculations, and services provided to the user.

> [!important] Definition: Non-Functional Requirements (NFR)
> **Non-Functional Requirements** specify **HOW WELL** the system works. They define quality standards and constraints like speed, security, reliability, and ease of use.

> [!danger] ⚠️ High-Risk Syllabus Blindspot: Types of Requirements (MSBTE 4M / 6M)
> **Risk Level: High.** Clearly differentiate between *what* the system does vs *how well* it does it:

| Functional Requirements (FR) | Non-Functional Requirements (NFR) |
| :--- | :--- |
| 1. Defines **WHAT the system must do** (features, calculations, and services). | 1. Defines **HOW WELL the system works** (speed, security, and usability). |
| 2. Measured simply as **Pass or Fail** (the feature either works or does not work). | 2. Measured with **numbers and units** (response time in seconds, uptime in %). |
| 3. Tested using **Functional testing, Black-box testing, and Unit testing**. | 3. Tested using **Performance testing, Load testing, and Security testing**. |
| 4. If it fails, users **cannot complete their task** (e.g., cannot send money). | 4. If it fails, the task still completes but is **slow, hard to use, or insecure**. |

> [!example] 🌟 Solved Board Exam Scenario 1: Module Requirements for Employee Management Software [Winter 2025 Q5(a) — 6 Marks]
> **Problem Statement:** Identify and enlist requirements for given modules of employee management software: (i) Employee detail, (ii) Employee salary, (iii) Employee performance.
> 
> **1. Employee Detail Module:**
> - **Capture Demographic & KYC Data:** System shall record employee ID, full name, address, contact numbers, email, date of birth, blood group, and emergency contact details.
> - **Job Profile & Department Assignment:** Store designation, department, reporting manager, joining date, employment type (permanent/contract), and work location.
> - **Document Upload & Archival:** Allow uploading scanned documents (identity proof, educational certificates, resume, tax forms) in PDF/JPEG format with encryption.
> - **Role-Based Access Control:** HR and Admin have full edit permissions; employees have read-only access to their own profile.
> 
> **2. Employee Salary Module:**
> - **Salary Structure & CTC Breakdown:** Calculate Basic Pay, HRA, DA, Special Allowances, and Gross Salary according to corporate pay bands.
> - **Statutory Deductions & Taxes:** Automatically compute Provident Fund (PF), Professional Tax (PT), Employee State Insurance (ESI), and Income Tax (TDS).
> - **Attendance & Leave Integration:** Deduct Loss of Pay (LOP) based on approved/unapproved leaves pulled directly from the biometric attendance system.
> - **Payslip Generation & Bank Transfer:** Generate tamper-proof digital payslips (PDF) on the last working day and export NEFT/RTGS salary disbursement files for bank upload.
> 
> **3. Employee Performance Module:**
> - **Goal Setting & KPI Definition:** Enable managers and employees to collaboratively define quarterly and annual Key Performance Indicators (KPIs) and SMART goals.
> - **Self-Appraisal & Manager Evaluation:** Multi-stage appraisal workflow supporting employee self-rating, line manager review, and normalization scoring.
> - **Performance Feedback & Historical Audit:** Maintain a continuous log of 1-on-1 performance feedback, rating history, warning notices, and commendation records.
> - **Promotion & Increment Eligibility:** Automatically flag high performers for annual increments, retention bonuses, and fast-track promotions.

> [!example] 🌟 Solved Board Exam Scenario 2: Module Requirements for Online Shopping System [Summer 2026 Q5(a) — 6 Marks]
> **Problem Statement:** State requirements for given modules of online shopping system: (i) Order module, (ii) Accountant module, (iii) Categories module.
> 
> **1. Order Module:**
> - **Shopping Cart & Checkout Workflow:** Allow customer to add/remove items, update quantities, view real-time totals (with tax and shipping), and initiate checkout.
> - **Order Tracking & Status Updates:** Maintain and display sequential order states: *Placed $\rightarrow$ Confirmed $\rightarrow$ Packed $\rightarrow$ Shipped $\rightarrow$ Out for Delivery $\rightarrow$ Delivered*.
> - **Payment Processing Integration:** Securely integrate multiple payment gateways (Credit/Debit Card, UPI, Net Banking, COD) with instantaneous order confirmation SMS/email.
> - **Order Cancellation & Returns:** Allow customers to cancel unshipped orders or raise return/replacement requests within 7 days of delivery.
> 
> **2. Accountant Module:**
> - **Revenue & Transaction Ledger:** Record every credit (completed sale) and debit (customer refund, payment gateway charge, shipping fee) in a double-entry ledger.
> - **GST & Tax Compliance:** Automatically generate GST-compliant invoices with CGST, SGST, and IGST breakdowns, and export monthly GSTR-1 sales manifests.
> - **Vendor Settlement & Commission:** Calculate multi-vendor commission cut, platform listing fee, and generate scheduled weekly vendor payout statements.
> - **Financial Reporting Dashboard:** Generate real-time daily, monthly, and annual profit/loss statements, gross merchandise value (GMV), and cash-flow reports.
> 
> **3. Categories Module:**
> - **Hierarchical Catalog Structure:** Support multi-level category taxonomy (e.g., *Electronics $\rightarrow$ Mobile Phones $\rightarrow$ 5G Smartphones*).
> - **Category-Specific Attribute Filtering:** Allow administrators to assign custom filter attributes per category (e.g., RAM/Storage for phones, Size/Color for apparel).
> - **Dynamic Banner & Promotional Linking:** Enable marketing admins to attach festive discount banners and promotional coupons to specific category pages.
> - **Catalog CRUD Operations:** Administrators can add, edit, hide, or delete product categories without disrupting active customer transactions.

---

### Use Case Modeling

> [!tip] 🎯 PYQ Insight — Question 4 (🌟 Highest Priority • Repeated 5 Times!) | W25 (315332) Q3(b), S26 (315332) Q3(b), W24 (22413) Q5(a), W23 (22413) Q5(a), S23 (22413) Q5(a) [4/6 Marks]
> - **Examiner Angle:** Draw a Use-Case Diagram for a given system with at least two actors and four use cases (Library Management, Hotel Management, Online Examination, Railway Reservation, ATM, Hospital Management).
> - *Winter 2025 Q3(b) / Paper 315332 [4M]:* Draw Use Case Diagram for **Library Management System** with minimum two actors and four use cases.
> - *Summer 2026 Q3(b) / Paper 315332 [4M]:* Sketch Use Case Diagram for **Hotel Management System** with minimum two actors and four use cases.

> [!important] Definition: Use Case
> A **Use Case** describes a step-by-step interaction between an **actor** (user or system) and the software that produces a clear, valuable result for the user.

#### Use Case Core Relationships

| Relationship | Formal Definition | UML / Mermaid Notation | Concrete Real-World Example |
|:---|:---|:---:|:---|
| **Association** | Normal communication path between an Actor and a Use Case. | Solid line (no arrow) | `Student ──── (Search Catalog)` |
| **«include»** | **Mandatory shared behavior** unconditionally required by base use case. | Dashed arrow pointing to included case: `-.->\|<<include>>\|` | `(Issue Book) -.->\|<<include>>\| (Verify Member ID)` |
| **«extend»** | **Optional / conditional behavior** executed only under specific trigger rules. | Dashed arrow pointing to base case: `-.->\|<<extend>>\|` | `(Calculate Fine) -.->\|<<extend>>\| (Return Book)` |

#### 1. Library Management System Use Case Diagram [Winter 2025 Q3(b) — 4 Marks]
- **Actors:** Student / Member (Primary Actor, left), Librarian / Staff (Secondary Actor, right).
- **Core Use Cases:** Search Catalog, Borrow Book, Return Book, View Borrow History, Manage Inventory, Generate Overdue Report, Process Membership.
- **Relationships:**
 - `<<include>>`: `(Borrow Book) -.->|<<include>>| (Verify Member ID)` (unconditionally mandatory step before issuing).
 - `<<extend>>`: `(Calculate Overdue Fine) -.->|<<extend>>| (Return Book)` (optional/conditional step executed only if return date is exceeded).

![UML Use Case Diagram - Library Management System](assets/use-case-library-management.png)
*(Fig 2.1: UML Use Case Diagram for Library Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 2. Hotel Management System Use Case Diagram [Summer 2026 Q3(b) — 4 Marks]
- **Actors (3 External Roles):**
  - **Customer / Guest** (Primary Actor, left): Searches room catalog, books rooms, cancels reservations, orders room service, and submits feedback.
  - **Receptionist (Front Desk)** (Secondary Actor, right): Checks room availability, manages check-in and check-out, and generates bills.
  - **Hotel Admin** (Secondary Actor, right): Manages room rates, manages hotel staff, and generates financial reports.
- **Core Use Cases:** `Login`, `Search Room Catalog`, `Book Room`, `Check Room Availability`, `Make Payment`, `Cancel Reservation`, `Check-In Guest`, `Check-Out Guest`, `Order Room Service`, `Submit Feedback`, `Generate Bill / Receipt`, `Manage Room Rates`, `Manage Hotel Staff`, `Generate Financial Reports`.
- **Relationships:**
  - `<<include>>`: 
    - `(Book Room) -.->|<<include>>| (Check Room Availability)` (unconditionally mandatory step during reservation).
    - `(Book Room) -.->|<<include>>| (Make Payment)` (mandatory step to confirm reservation).
    - `(Check-Out Guest) -.->|<<include>>| (Generate Bill / Receipt)` (unconditionally mandatory step upon checkout).
  - `<<extend>>`: `(Cancel Reservation) -.->|<<extend>>| (Book Room)` (conditional step executed only if guest decides to cancel a booked room).

![UML Use Case Diagram - Hotel Management System](assets/use-case-hotel-management.png)
*(Fig 2.2: UML Use Case Diagram for Hotel Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 3. Online Examination System Use Case Diagram [Question Bank C2 — 4 Marks]
- **Actors (2 Core Roles):**
  - **Student / Candidate** (Primary Actor, left): Logs in, selects subject exam, attempts questions, submits exam, and views score card.
  - **Examiner / Administrator** (Secondary Actor, right): Creates examination questions, sets time limits, validates student eligibility, and publishes final results.
- **Core Use Cases:** `Login`, `Select Examination Subject`, `Attempt Questions`, `Validate Registration / Hall Ticket`, `Request Extra Time`, `Submit Answers`, `Calculate Instant Score`, `Upload Questions & Answers`, `Set Exam Time Limits`, `Generate / View Result Card`.
- **Relationships:**
  - `<<include>>`: 
    - `(Attempt Questions) -.->|<<include>>| (Validate Registration / Hall Ticket)` (mandatory identity check before exam).
    - `(Submit Answers) -.->|<<include>>| (Calculate Instant Score)` (mandatory evaluation upon submission).
  - `<<extend>>`: `(Request Extra Time) -.->|<<extend>>| (Attempt Questions)` (conditional extend for special accommodations / server timeouts).

![UML Use Case Diagram - Online Examination System](assets/use-case-online-examination.png)
*(Fig 2.3: UML Use Case Diagram for Online Examination System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 4. Hospital Management System Use Case Diagram [MSBTE Repeated PYQ — 4 Marks]
- **Actors (3 External Roles):**
  - **Patient** (Primary Actor, left): Registers, requests appointments, views medical history, and pays medical bills.
  - **Doctor** (Secondary Actor, right): Conducts consultations, prescribes medications, and reviews patient medical history.
  - **Receptionist / Admin** (Secondary Actor, right): Checks doctor availability, verifies patient ID, admits in-patients, and generates hospital bills.
- **Core Use Cases:** `Register / Book Appointment`, `Check Doctor Availability`, `Verify Medical ID`, `Consultation & Diagnosis`, `Prescribe Medication`, `Admit Patient`, `Generate Bill`, `Process Payment`, `Emergency Admission`.
- **Relationships:**
  - `<<include>>`:
    - `(Register / Book Appointment) -.->|<<include>>| (Check Doctor Availability)` (mandatory schedule validation before slot allocation).
    - `(Register / Book Appointment) -.->|<<include>>| (Verify Medical ID)` (mandatory patient verification).
    - `(Generate Bill) -.->|<<include>>| (Process Payment)` (mandatory billing checkout step).
  - `<<extend>>`: `(Emergency Admission) -.->|<<extend>>| (Register / Book Appointment)` (conditional bypass/priority flow for critical casualties).

![UML Use Case Diagram - Hospital Management System](assets/use-case-hospital-management.png)
*(Fig 2.4: UML Use Case Diagram for Hospital Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 5. Railway Reservation System Use Case Diagram [MSBTE Repeated PYQ — 4 Marks]
- **Actors (3 External Roles):**
  - **Passenger** (Primary Actor, left): Searches trains, checks seat availability, books tickets, selects berth preference, cancels tickets, and checks PNR status.
  - **Booking Clerk** (Secondary Actor, right): Issues counter tickets, processes ticket cancellations, and manages quota allocations.
  - **Payment Gateway / Bank** (Secondary Actor, right): Authenticates payment transactions and executes fare refunds.
- **Core Use Cases:** `Search Trains`, `Check Seat Availability`, `Book Ticket`, `Select Berth Preference`, `Make Payment`, `Generate e-Ticket`, `Cancel Ticket`, `Process Refund`, `Check PNR Status`.
- **Relationships:**
  - `<<include>>`:
    - `(Book Ticket) -.->|<<include>>| (Check Seat Availability)` (mandatory vacancy verification prior to booking).
    - `(Book Ticket) -.->|<<include>>| (Make Payment)` (mandatory fare deduction before confirmation).
    - `(Book Ticket) -.->|<<include>>| (Generate e-Ticket)` (mandatory electronic ticket generation upon success).
  - `<<extend>>`:
    - `(Select Berth Preference) -.->|<<extend>>| (Book Ticket)` (optional choice during reservation).
    - `(Process Refund) -.->|<<extend>>| (Cancel Ticket)` (conditional reimbursement based on cancellation cancellation window).

![UML Use Case Diagram - Railway Reservation System](assets/use-case-railway-reservation.png)
*(Fig 2.5: UML Use Case Diagram for Railway Reservation System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 6. ATM Banking System Use Case Diagram [MSBTE Repeated PYQ — 4 Marks]
- **Actors (2 Core Roles):**
  - **Cardholder / Customer** (Primary Actor, left): Inserts card, enters PIN, withdraws cash, checks balance, deposits funds, and initiates fund transfers.
  - **Bank Server / Central Host** (Secondary Actor, right): Validates card PIN, verifies ledger balance, authorizes dispense, and logs electronic journal transactions.
- **Core Use Cases:** `Insert Card & PIN`, `Authenticate PIN`, `Withdraw Cash`, `Check Account Balance`, `Verify Sufficient Balance`, `Deposit Cash / Cheque`, `Print Receipt`, `Transfer Funds`.
- **Relationships:**
  - `<<include>>`:
    - `(Withdraw Cash) -.->|<<include>>| (Authenticate PIN)` (mandatory PIN check).
    - `(Withdraw Cash) -.->|<<include>>| (Verify Sufficient Balance)` (mandatory ledger funds verification).
    - `(Transfer Funds) -.->|<<include>>| (Authenticate PIN)` (mandatory credential validation).
  - `<<extend>>`: `(Print Receipt) -.->|<<extend>>| (Withdraw Cash)` (optional paper slip printed upon customer prompt).

![UML Use Case Diagram - ATM Banking System](assets/use-case-atm-banking.png)
*(Fig 2.6: UML Use Case Diagram for ATM Banking System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### 7. Online Shopping System Use Case Diagram [MSBTE Repeated PYQ — 4 Marks]
- **Actors (3 External Roles):**
  - **Customer / Shopper** (Primary Actor, left): Searches catalog, manages shopping cart, applies discount coupons, places orders, makes payment, and tracks shipments.
  - **Payment Gateway** (Secondary Actor, right): Authorizes credit/debit/UPI payments and returns transaction status codes.
  - **Warehouse / Logistics Staff** (Secondary Actor, right): Updates product catalog stock, packs parcels, and dispatches consignments.
- **Core Use Cases:** `Browse / Search Products`, `Add to Cart`, `Apply Discount Coupon`, `Place Order`, `Make Online Payment`, `Track Shipment`, `Cancel Order`, `Dispatch & Deliver Order`.
- **Relationships:**
  - `<<include>>`: `(Place Order) -.->|<<include>>| (Make Online Payment)` (mandatory gateway checkout).
  - `<<extend>>`:
    - `(Apply Discount Coupon) -.->|<<extend>>| (Place Order)` (optional promo code redemption).
    - `(Cancel Order) -.->|<<extend>>| (Place Order)` (conditional action prior to product dispatch).

![UML Use Case Diagram - Online Shopping System](assets/use-case-online-shopping.png)
*(Fig 2.7: UML Use Case Diagram for Online Shopping System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

#### Use Case Template Example

| Field | Description |
|:---|:---|
| **Use Case ID** | UC-02 |
| **Name** | Borrow/Issue Book |
| **Actor** | Student, Librarian |
| **Precondition** | Student must be registered and logged into the system. Book must be available. |
| **Main Flow** | 1. Student selects a book and requests to borrow it.<br>2. System validates student's membership (Include: Verify Member).<br>3. System checks book availability.<br>4. System marks book as 'Issued' and updates student record.<br>5. System generates issue receipt. |
| **Alternate Flow** | 3a. If book is currently issued, user is given an option to place a 'Hold/Reserve' request. |
| **Exception Flow** | 2a. If member is invalid or has maximum books issued, display error message and abort. |
| **Postcondition** | Book inventory is updated; transaction is recorded. |

---

## 2.2 SRS (Software Requirements Specifications): Need of SRS, format and it's characteristics

> [!important] Definition: Software Requirements Specification (SRS)
> An **SRS (Software Requirements Specification)** is an official document that completely describes what the software will do, its performance, and constraints before development begins.

### Need of SRS (Why SRS is Essential)

> [!tip] 🎯 PYQ Insight — Question 1 (🌟 Highest Priority • Repeated 7 Times!) | S26 (315332) Q1(d), W25 (315332) Q1(b), S25 (22413) Q1(c), W24 (22413) Q1(c), S24 (22413) Q1(c), W23 (22413) Q1(c), S22 (22413) Q4(b) [2/4 Marks]
> **Examiner Angle:** State the need and importance of Software Requirement Specification (SRS) document.

The SRS is the central, definitive work product of requirement engineering:

1. **1. Formal Agreement / Contract:** Acts as a binding contract between client and developers, setting mutual agreement on what the software will and will not do.
2. **2. Baseline for Verification and Validation (V&V):** Serves as the official benchmark against which the final executable software is verified (via reviews) and validated (via acceptance testing). Test cases cannot be constructed without an SRS.
3. **3. Foundation for Project Estimation:** Project managers rely directly on the SRS to estimate software size (LOC, FP), team staffing ($N$), effort ($E$), duration ($TDEV$), and budget.
4. **4. Reduces Rework and Development Cost:** Correcting an error during the SRS phase is **50 to 100 times cheaper** than correcting the same defect during QA testing or post-deployment maintenance.
5. **5. Basis for Software Design:** Provides software architects with functional, structural, and behavioral constraints needed to formulate data, interface, and component designs.
6. **6. Maintenance and Future Enhancements:** Serves as institutional technical documentation for maintenance engineers who must refactor or extend the system years later.

---

### IEEE Std 830-1998 Format of SRS (Standard Structure)

> [!tip] 🎯 PYQ Insight — VVI Q18 | QB B2 | K-Scheme Syllabus Core [4 Marks]
> **Examiner Angle:** Explain the structure and components of a standard SRS document according to IEEE standard (3-section structure).

1. **Section 1 — Introduction:**
 - `1.1 Purpose` (target audience and document objectives)
 - `1.2 Scope` (product name, benefits, business goals)
 - `1.3 Definitions, Acronyms & Abbreviations`
 - `1.4 References` (governing standards, related documents)
 - `1.5 Overview` (structure of the rest of the SRS)
2. **Section 2 — Overall Description:**
 - `2.1 Product Perspective` (system interfaces, hardware/software/memory constraints)
 - `2.2 Product Functions` (high-level functional summary)
 - `2.3 User Characteristics` (technical background of end-users)
 - `2.4 Constraints` (regulatory policies, hardware limitations, security rules)
 - `2.5 Assumptions & Dependencies`
3. **Section 3 — Specific Requirements (Core Technical Section):**
 - `3.1 External Interface Requirements` (GUI screens, hardware APIs, protocol standards)
 - `3.2 Functional Requirements` (Detailed input $\rightarrow$ processing $\rightarrow$ output per feature)
 - `3.3 Non-Functional / Performance Requirements` (Response times, throughput, 99.9% availability)
 - `3.4 Design Constraints & Database Requirements`

---

### 8 Quality Characteristics of a Good SRS

> [!tip] 🎯 PYQ Insight — Question 2 | S23 (22413) Q1(c) [2/4 Marks]
> **Examiner Angle:** Explain the characteristics of a good SRS (correct, unambiguous, complete, consistent, ranked, verifiable, modifiable, traceable).

| Characteristic | Formal Definition | How to Achieve in Practice |
|:---|:---|:---|
| **1. Correct** | Every requirement stated accurately reflects what the software shall satisfy. | Formal inspection reviews with stakeholders. |
| **2. Unambiguous** | Every requirement has **exactly one single logical interpretation**. | Avoid vague adverbs (*fast, user-friendly*); use measurable metrics. |
| **3. Complete** | Contains **all significant requirements** (functional, NFRs, constraints, error handling). | Use standardized templates (IEEE 830); thorough elicitation. |
| **4. Consistent** | No subset of requirements **contradicts or conflicts** with another subset. | Cross-referencing tables; automated requirement management. |
| **5. Ranked for Importance** | Requirements are prioritized by business criticality (Essential, Desirable, Optional). | Stakeholder negotiation; MoSCoW prioritization framework. |
| **6. Verifiable (Testable)** | There exists a finite, cost-effective process to check if the software meets the requirement. | Define concrete, pass/fail acceptance test criteria. |
| **7. Modifiable** | Structure and indexing style allow changes to be made easily and consistently. | Redundancy-free design; structured table of contents. |
| **8. Traceable** | The origin of each requirement is clear, and it can be tracked forward into design and test cases. | Maintain forward and backward **Requirement Traceability Matrices (RTM)**. |

---

## 2.3 Translating requirement model into design model

> [!tip] 🎯 PYQ Insight — Question 6 (🌟 Highest Priority • Repeated 5 Times!) | S26 (315332) Q4(b), S25 (22413) Q5(b), S24 (22413) Q6(b), W23 (22413) Q6(a), S22 (22413) Q5(b) [4/6 Marks]
> **Examiner Angle:** Explain the translation of Requirement Model into Design Model with a neat diagram.

The requirement model (scenario-based, class-based, flow-oriented, behavioral) provides the direct architectural blueprint for the design model:

![Translating the Analysis Model into the Design Model](assets/translating-req-to-design.png)
*(Fig 8.1: Translating the Analysis Model into the Design Model)*

| Requirement Model Dimension | Mapped Software Design Dimension | Purpose & Scope of Translation |
|:---|:---|:---|
| **Class-based Elements** (Classes, CRC cards, Collaboration diagrams) | **Data / Class Design** | Converts real-world conceptual entities into software data structures, database schemas, and object-oriented class definitions. |
| **Flow-oriented Elements** (Data Flow Diagrams - DFDs) | **Architectural Design** | Derives the major structural subsystems, module hierarchies, and communication paths from system data flow. |
| **Scenario-based / Behavioral Elements** (Use Cases, State Diagrams) | **Interface Design** | Maps human-computer interactions into graphical user interfaces (GUI), screen layouts, navigation flows, and external APIs. |
| **Class Operations & State Machine Transitions** | **Component-level Design** | Transforms high-level class methods and procedural logic into detailed internal algorithms and pseudocode. |

---

## 2.4 Design modelling: Fundamental design concepts - abstraction, information hiding, patterns, modularity, concurrency, verification, aesthetics

```mermaid
graph TD
 A[Fundamental Design Concepts]
 A --> B["**1. Abstraction**"]
 A --> C["**2. Information Hiding**"]
 A --> D["**3. Modularity**"]
 D --> E["**High Cohesion**"]
 D --> F["**Low Coupling**"]
 A --> G["**4. Design Patterns**"]
 A --> H["**5. Concurrency**"]
 A --> I["**6. Design Verification**"]
 A --> J["**7. Design Aesthetics**"]
```

> [!tip] 🎯 PYQ Insight — Question 7 (🌟 Highest Priority • Repeated 2 Times!) | S26 (315332) Q1(g), S22 (22413) Q1(c) [2 Marks]
> **Examiner Angle:** Define terms: Abstraction and Information Hiding.
>
> [!info] 📌 PYQ Insight — Question 8 | Syllabus-Based Core [4 Marks]
> **Examiner Angle:** Explain fundamental design concepts such as Modularity, Design Patterns, and Concurrency.

### 1. Abstraction
> [!note] Definition
> **Abstraction** means showing only the essential features of a system (**what** it does) and hiding unnecessary background details (**how** it works). It lets designers focus on one level of detail at a time, from high-level concepts down to actual code.

- **Data Abstraction:** Groups related data into one named unit without showing how it is stored (e.g., `Student` with roll no, name, and marks).
- **Procedural Abstraction:** Groups a sequence of steps under one function name while hiding its inner logic (e.g., `calculateSalary()`).
- **Control Abstraction:** Represents control flow (such as loops or synchronization) without showing low-level branching steps.

---

### 2. Information Hiding
> [!important] Definition (David Parnas)
> **Information Hiding** means keeping a module's internal data and logic **hidden** from other modules that do not need them. Other modules can interact with it only through a well-defined interface.

- **Vs. Encapsulation:** Information hiding is the *design principle* (deciding what to hide), while encapsulation is the *coding mechanism* (`private`/`public` access modifiers) used to apply it.
- **Main Benefit:** Changing the internal code of one module does not break other modules, reducing bugs and making maintenance easier.

---

### 3. Modularity

> [!important] Definition: Modularity
> **Modularity** is the technique of dividing a large software system into smaller, independent parts called **modules**. Each module can be designed, developed, and tested separately, then combined to form the complete system.

- **Right Balance:** Too few modules make each module complex and hard to manage; too many tiny modules increase integration effort. Good design aims for a balanced number of modules ($M$).

> [!important] Definition: Cohesion
> **Cohesion** measures how closely related the tasks are **inside a single module**. Good design always aims for **High Cohesion**.

> [!important] Definition: Coupling
> **Coupling** measures how much **different modules depend on each other**. Good design always aims for **Low (Loose) Coupling**.

> [!important] Golden Rule
> Good software design always aims for **HIGH Cohesion** and **LOW (Loose) Coupling**!

#### 7 Types of Cohesion (Inside One Module — Worst $\longrightarrow$ Best)

> [!tip] 🧠 Easy Memory Trick (`C - L - T - P - C - S - F`)
> **"Can Lazy Tigers Play Chess So Fast?"**
> **C**oincidental $\rightarrow$ **L**ogical $\rightarrow$ **T**emporal $\rightarrow$ **P**rocedural $\rightarrow$ **C**ommunicational $\rightarrow$ **S**equential $\rightarrow$ **F**unctional (**Best**)

| # | Cohesion Type | Keyword Hook | Simple Exam Explanation | Easy Example | Rank |
|:-:|:---|:---|:---|:---|:---:|
| **1** | **Coincidental** | **Random mix** | Unrelated tasks are dumped into one module by chance. | One file having `printBill()` and `findSquareRoot()`. | 🔴 Worst |
| **2** | **Logical** | **Same category** | Similar tasks are grouped and picked using a flag/switch. | One `handleInput()` function for mouse, keyboard, and touch. | 🟠 Low |
| **3** | **Temporal** | **Same time** | Tasks run at the **same time** (e.g., startup/shutdown), order doesn't matter. | `bootSystem()` loads fonts, resets timer, and clears memory. | 🟡 Low-Med |
| **4** | **Procedural** | **Fixed order** | Tasks must run in a **strict step-by-step order**. | `checkLogin()` $\rightarrow$ then `openDashboard()`. | 🟡 Medium |
| **5** | **Communicational** | **Same data** | Different tasks work on the **same input/output data**. | `calcSalary()` and `printPayslip()` both using `EmployeeData`. | 🟢 Med-High |
| **6** | **Sequential** | **Output $\rightarrow$ Input** | Output of one step becomes the **direct input** to the next step. | `readMarks()` $\rightarrow$ passes result to `calcGrade()`. | 🟢 High |
| **7** | **Functional** | **One single job** | Everything inside works together to do **one clear task**. | `calculateTax(income)` or `calculateArea(r)`. | 🌟 Best |

---

#### 6 Types of Coupling (Between Two Modules — Worst $\longrightarrow$ Best)

> [!tip] 🧠 Easy Memory Trick (`C - C - E - C - S - D`)
> **"Careful Coders Easily Create Simple Designs"**
> **C**ontent $\rightarrow$ **C**ommon $\rightarrow$ **E**xternal $\rightarrow$ **C**ontrol $\rightarrow$ **S**tamp $\rightarrow$ **D**ata (**Best**)

| # | Coupling Type | Keyword Hook | Simple Exam Explanation | Easy Example | Rank |
|:-:|:---|:---|:---|:---|:---:|
| **1** | **Content** | **Changes internal code** | Module A directly accesses or modifies **private code/data** of Module B. | Module A jumps into or edits Module B's private variable directly. | 🔴 Worst |
| **2** | **Common** | **Shared global data** | Multiple modules read and write the **same global variable**. | Modules A, B, and C all change a global `totalScore` variable. | 🟠 Tight |
| **3** | **External** | **Shared external format** | Modules depend on the same **external file, hardware, or protocol**. | Two modules bound to the same printer port or fixed CSV format. | 🟠 Tight-Med |
| **4** | **Control** | **Passes control flag** | Module A passes a **flag (`true/false`)** to control what Module B does. | Calling `sort(list, isAscending = true)`. | 🟡 Medium |
| **5** | **Stamp** | **Passes whole object** | Passes an **entire structure/object** when only 1–2 fields are needed. | Passing the full `Student` object just to read `student.age`. | 🟢 Loose |
| **6** | **Data** | **Passes simple values** | Modules pass **only the exact simple data** needed (no extras). | `calculateInterest(principal, rate, time)`. | 🌟 Best |

> [!note] ⚡ Quick Difference for Commonly Confused Pairs
> - **Temporal vs. Procedural:** *Temporal* = same **time** (any order) | *Procedural* = fixed **order** (Step 1 then Step 2).
> - **Communicational vs. Sequential:** *Communicational* = use the **same data** | *Sequential* = output of Step 1 feeds **into** Step 2.
> - **Stamp vs. Data Coupling:** *Stamp* = pass the **whole object** (`Student`) | *Data* = pass **only needed values** (`age`).
> - **Ideal State:** **No Direct Coupling** (zero interaction) is best when two modules don't need to talk at all.

#### Cohesion vs. Coupling Comparison Table (MSBTE 4M)

| Cohesion | Coupling |
| :--- | :--- |
| 1. Measures how **closely related the tasks inside a single module** are. | 1. Measures how **dependent different modules are on each other**. |
| 2. Focuses on the **inside** of a single module. | 2. Focuses on the **connections between** two or more modules. |
| 3. Software design goal: Always aim for **HIGH Cohesion**. | 3. Software design goal: Always aim for **LOW (Loose) Coupling**. |
| 4. Best type: **Functional Cohesion**; Worst type: **Coincidental Cohesion**. | 4. Best type: **Data Coupling**; Worst type: **Content Coupling**. |
| 5. High cohesion makes a module **easy to understand, test, and reuse** on its own. | 5. Low coupling ensures **changing one module does not break other modules**. |

---

### 4. Design Patterns

> [!danger] ⚠️ High-Risk Syllabus Blindspot: Design Patterns
> A **Design Pattern** is a proven, reusable solution to a common software design problem. Instead of solving recurring problems from scratch, developers reuse tested patterns to save time and improve design quality.

- **Gang of Four (GoF) Categories:** 23 standard patterns grouped into **Creational**, **Structural**, and **Behavioral**.
- **Architectural Patterns (non-GoF):** Organize the overall structure of an application (e.g., **MVC**).

| Design Pattern | Category | Simple Purpose | Example |
|:---|:---:|:---|:---|
| **Singleton** | Creational *(GoF)* | Allows a class to have **only one object/instance** globally. | Database connection manager, logger. |
| **Factory Method** | Creational *(GoF)* | Creates objects without exposing the exact creation logic/class. | Creating Windows vs. macOS UI buttons dynamically. |
| **Observer** | Behavioral *(GoF)* | Notifies all dependent objects automatically when one object changes. | Event listeners, app notification feeds. |
| **Adapter** | Structural *(GoF)* | Connects two incompatible interfaces so they can work together. | Integrating third-party payment gateways (Stripe/PayPal). |
| **MVC (Model-View-Controller)** | Architectural *(non-GoF)* | Separates data (**Model**), UI (**View**), and control logic (**Controller**). | Web apps in Django, Spring Boot, Express.js. |

---

### 5. Concurrency
> [!note] Definition
> **Concurrency** is the ability of a software system to run multiple tasks, processes, or threads **at the same time** (or in overlapping steps) instead of one after another. It improves speed and responsiveness.

- **Where Used:** Multi-user apps, web servers, and real-time systems where independent tasks can run in parallel.
- **Common Problems:** Race conditions (two tasks modifying shared data at once), deadlocks, and resource conflicts.
- **Solutions:** Use synchronization mechanisms like **locks (mutex)**, **semaphores**, and thread-safe code to manage shared resources safely.

---

### 6. Design Verification
> [!note] Definition
> **Design Verification** is the process of checking the software design **before coding starts** to ensure *"Are we building the product right?"*

- **Checks Requirements:** Confirms the design covers every requirement in the SRS (using **design reviews, walkthroughs**, and **RTM**).
- **Checks Design Quality:** Confirms that module interfaces match, data flows are balanced, and nothing is missing or contradictory.
- **Main Benefit:** Catching mistakes at the design stage is much easier and cheaper than fixing bugs after coding or release.

---

### 7. Design Aesthetics
> [!note] Definition
> **Aesthetics** in software design means making the software structure **simple, clean, clear, and well-organized** — not just making the UI look good.

- **Simplicity:** Solve problems cleanly without unnecessary complexity or confusing logic.
- **Clarity & Consistency:** Use clear module boundaries, consistent naming, and uniform structure so any developer can easily read and maintain the design.
- **Clean Interfaces:** Keep both internal module interfaces and user-facing screens neat, consistent, and easy to use.

---

## 2.5 Design notations: Data flow diagram (DFD), structured flowcharts

**Design notations** provide standardized visual representations for modeling software logic, system architectures, and data transformations.

> [!tip] 🎯 PYQ Insight — Question 5 (🌟 Highest Priority • Repeated 7 Times!) | S26 (315332) Q2(a), S25 (22413) Q3(c), S25 (22413) Q6(a), W24 (22413) Q3(c), S24 (22413) Q3(c), W23 (22413) Q3(c), S22 (22413) Q3(b) [4/6 Marks]
> **Examiner Angle:** Draw DFD Level 0 (Context Level) and Level 1 diagram for a given application (Library Management, College Admission, Online Shopping, Hotel Management). State standard DFD symbols and golden rules.

### 1. Data Flow Diagram (DFD)

> [!important] Definition: Data Flow Diagram (DFD)
> A **Data Flow Diagram (DFD)** is a visual diagram showing how data moves, changes, and is stored in a system. It shows entities, processes, data stores, and data flows without showing code logic.

#### DFD Symbols Reference Table

| Symbol Name | Gane-Sarson / Standard Shape | Formal Meaning | Concrete Example |
|:---|:---:|:---|:---|
| **External Entity** | Rectangle / Square | External source or destination of data outside system boundary. | `Student`, `Bank System`, `Admin` |
| **Process** | Circle or Rounded Rectangle | Transforms incoming data inputs into outgoing data outputs. | `Verify Credentials`, `Issue Book` |
| **Data Flow** | Directed Arrow ($\longrightarrow$) | Physical or logical path along which data moves. | `Book Details`, `Payment Receipt` |
| **Data Store** | Open Rectangle (two parallel lines) | Repository where data is held for future retrieval. | `Student_DB`, `Book_Catalog` |

#### DFD Golden Rules (MSBTE 4M)

| Rule | Architectural Requirement & Error Condition |
|:---|:---|
| **No direct Entity-to-Entity flow** | External entities cannot communicate directly; data must flow through a system process. |
| **No direct Entity-to-Store flow** | External entities cannot read or write directly to a data store without a process. |
| **No direct Store-to-Store flow** | Data cannot move between two data stores without an intermediate processing step. |
| **No "Black Holes"** | A process must produce at least one output data flow; it cannot just consume inputs. |
| **No "Miracles"** | A process must have at least one input data flow; it cannot generate outputs from nothing. |

#### DFD Hierarchical Levels

1. **Level 0 (Context Diagram):** Represents the entire software system as a single process bubble interacting with external entities. Defines project scope and external interfaces.
2. **Level 1 DFD:** Decomposes the single Level 0 bubble into major functional subsystems/processes, revealing internal data stores and communication paths.
3. **Level 2 DFD:** Explodes a single complex Level 1 process into micro-processes and internal sub-flows.

#### Authentic DFD Diagrams (MSBTE Syllabus & PYQ Core)

##### 1. Library Management System (Level 0 Context & Level 1 DFD) [MSBTE PYQ VVI 13]
![Library Management System DFD (Level 0 & Level 1)](assets/dfd-library-management-system.png)
*(Fig 7.1: Authentic DFD Level 0 (Context Diagram) & Level 1 DFD for Library Management System — Verified MSBTE PYQ VVI 13)*

##### 2. Hotel Management System (Level 0 Context & Level 1 DFD)
![Hotel Management System DFD (Level 0 & Level 1)](assets/dfd-hotel-management-system.png)
*(Fig 7.2: Authentic DFD Level 0 (Context Diagram) & Level 1 DFD for Hotel Management System — Classroom Verified Model)*

##### 3. ATM Banking System (Level 0 Context & Level 1 DFD)
![ATM Banking System DFD (Level 0 & Level 1)](assets/dfd-atm-banking-system.png)
*(Fig 7.3: Standard DFD Level 0 (Context Diagram) & Level 1 DFD for ATM Banking System)*

#### College Admission System DFD (Level 0 & Level 1) [Question Bank C3 — 4M / 6M]

##### 4. College Admission System (Level 0 Context & Level 1 DFD)
![College Admission System DFD (Level 0 & Level 1)](assets/dfd-college-admission-system.png)
*(Fig 7.4: Standard DFD Level 0 (Context Diagram) & Level 1 DFD for College Admission System)*

###### Level 0 Context DFD (College Admission System)
- **External Entities:** `Student / Applicant`, `Admission Office / Admin`, `Bank / Payment Gateway`.
- **Process 0.0:** `College Admission System`.
- **Data Flows:**
  - `Student` $\longrightarrow$ `[Personal Info, Academic Marks, Branch Choice]` $\longrightarrow$ `Process 0.0`
  - `Process 0.0` $\longrightarrow$ `[Application Form & Acknowledgment ID]` $\longrightarrow$ `Student`
  - `Student` $\longrightarrow$ `[Application / Seat Fee]` $\longrightarrow$ `Bank`
  - `Bank` $\longrightarrow$ `[Payment Confirmation & Txn ID]` $\longrightarrow$ `Process 0.0`
  - `Process 0.0` $\longrightarrow$ `[Applicant Profiles & Merit Rankings]` $\longrightarrow$ `Admission Office`
  - `Admission Office` $\longrightarrow$ `[Allotment List & Cutoffs]` $\longrightarrow$ `Process 0.0`
  - `Process 0.0` $\longrightarrow$ `[Allotment Letter & Confirmation Receipt]` $\longrightarrow$ `Student`

###### Level 1 Detailed DFD (Major Subsystems)
- **Processes:**
  - `1.0 Register & Submit Application:` Validates student inputs and writes record to `D1: Student_Applications_DB`.
  - `2.0 Document & Merit Verification:` Cross-checks marks against SSC/HSC rules and writes to `D2: Merit_List_DB`.
  - `3.0 Seat Allotment:` Matches candidate preferences against vacant college seats in `D3: Seat_Matrix_DB`.
  - `4.0 Fee Payment & Admission Confirmation:` Integrates payment gateway and updates `D4: Fee_Transactions_DB`.

##### 5. Hospital Management System (Level 0 Context & Level 1 DFD) [MSBTE Repeated PYQ — 4M / 6M]
![Hospital Management System DFD (Level 0 & Level 1)](assets/dfd-hospital-management-system.png)
*(Fig 7.5: Standard DFD Level 0 (Context Diagram) & Level 1 DFD for Hospital Management System)*

- **External Entities:** `Patient`, `Doctor`, `Admin`.
- **Level 0 (Context Diagram):** The central process `0 Hospital Management System` interacts with `Patient` (sends personal details/appointment requests; receives appointment slips/bills), `Doctor` (receives patient schedules/history; inputs prescriptions/treatment notes), and `Admin` (receives revenue/bed occupancy reports; manages hospital duty rosters).
- **Level 1 Functional Subsystems:**
  - `1.0 Patient Registration & Appointment Scheduling:` Captures patient demographics, logs appointments into `D1: Patient DB`.
  - `2.0 Doctor Consultation & Diagnosis:` Retrieves medical history from `D1`, records treatment plans in `D2: Medical Record DB`.
  - `3.0 In-Patient & Billing Checkout:` Tallies consultation/room charges, records payments in `D3: Billing DB`, and issues itemized discharge invoices.

##### 6. Railway Reservation System (Level 0 Context & Level 1 DFD) [MSBTE Repeated PYQ — 4M / 6M]
![Railway Reservation System DFD (Level 0 & Level 1)](assets/dfd-railway-reservation-system.png)
*(Fig 7.6: Standard DFD Level 0 (Context Diagram) & Level 1 DFD for Railway Reservation System)*

- **External Entities:** `Passenger`, `Bank / Payment Server`, `Railway Admin`.
- **Level 0 (Context Diagram):** Process `0 Railway Reservation System` takes trip parameters (dates, stations, quota) from `Passenger`, coordinates electronic debit with `Bank Server`, accepts train route/fare matrices from `Railway Admin`, and dispenses confirmed PNR e-tickets to `Passenger`.
- **Level 1 Functional Subsystems:**
  - `1.0 Check Availability & Train Timetable:` Queries `D1: Train & Schedule DB` to return open seat counts.
  - `2.0 Seat Booking & Fare Deduction:` Validates bank payment, deducts available seats, writes confirmed passenger records to `D2: Reservation DB`.
  - `3.0 Ticket Cancellation & Refund Processing:` Frees seat slots in `D2`, applies cancellation deduction rules, and logs refund vouchers in `D3: Passenger DB`.

##### 7. Online Shopping System (Level 0 Context & Level 1 DFD) [MSBTE Repeated PYQ — 4M / 6M]
![Online Shopping System DFD (Level 0 & Level 1)](assets/dfd-online-shopping-system.png)
*(Fig 7.7: Standard DFD Level 0 (Context Diagram) & Level 1 DFD for Online Shopping System)*

- **External Entities:** `Customer`, `Payment Gateway`, `Logistics Staff`.
- **Level 0 (Context Diagram):** Central process `0 Online Shopping System` receives orders/delivery addresses from `Customer`, routes card/UPI transactions to `Payment Gateway`, exchanges packing slips and tracking IDs with `Logistics Staff`, and outputs order invoices and dispatch confirmations to `Customer`.
- **Level 1 Functional Subsystems:**
  - `1.0 Manage Cart & Catalog Search:` Queries inventory records from `D1: Product Catalog DB`.
  - `2.0 Order Placement & Payment Verification:` Records confirmed purchase transactions in `D2: Orders DB` after payment authorization.
  - `3.0 Dispatch & Shipment Tracking:` Updates delivery milestones and consignment numbers in `D3: Shipment DB`.

---

### 2. Structured Flowcharts

> [!important] Definition: Structured Flowchart
> A **Structured Flowchart** is a diagram showing the step-by-step control logic of a program using three basic constructs: **Sequence** (straight order), **Selection** (if-else decisions), and **Iteration** (loops).

> [!info] 📌 PYQ Insight — Question 9 | Syllabus-Based Preparation [4 Marks]
> **Examiner Angle:** Explain structured flowcharts and their symbols/notations. Differentiate DFD vs Structured Flowcharts.

The three fundamental structured programming constructs are:
1. **Sequence:** Linear step-by-step instruction execution.
2. **Selection:** Conditional branching (`if-then-else`, `switch-case`) using diamond decision symbols.
3. **Iteration:** Repetitive looping (`while-do`, `repeat-until`, `for`).

![Structured Programming Constructs in Flowchart Form](assets/flowchart-constructs.png)
*(Fig 10.10: Structured Programming Constructs — Sequence, If-Then-Else, Selection (Case), While-Do, and Repeat-Until)*

#### DFD vs Flowchart Comparison Table (MSBTE 4M)

| Data Flow Diagram (DFD) | Structured Flowchart |
| :--- | :--- |
| 1. Shows how **data enters, moves through, and leaves** a system. | 1. Shows the **step-by-step order in which program instructions run**. |
| 2. Shows **WHAT happens to data**; does not show loops or timing. | 2. Shows **HOW code runs** step-by-step, including loops and if-else decisions. |
| 3. Uses **4 standard shapes**: External Entities, Processes, Data Stores, Data Flows. | 3. Uses **flowchart shapes**: Start/Stop ovals, Input/Output, Process boxes, Decision diamonds. |
| 4. Can be broken down into deeper detail levels (**Level 0, Level 1, Level 2**). | 4. Drawn as a single continuous chart for one specific logic or algorithm. |
| 5. Best for explaining system flow to **users, clients, and business analysts**. | 5. Best for **programmers** to write, understand, and debug code logic. |

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- ⬅️ **Previous Unit:** [[Software Engineering and Testing/Unit 1 - Basics of Software Engineering|Unit 1: Basics of Software Engineering]]
- ➡️ **Next Unit:** [[Software Engineering and Testing/Unit 3 - Software Project Management|Unit 3: Software Project Management]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
