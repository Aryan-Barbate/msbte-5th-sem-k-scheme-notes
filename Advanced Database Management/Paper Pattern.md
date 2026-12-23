---
title: "MSBTE Board Examination Paper Pattern — Advanced Database Management (315324)"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Advanced Database Management (ADMS)"
total_marks: 70
exam_duration: "3 Hours"
aliases:
  - "ADMS Paper Pattern"
  - "ADM Paper Pattern"
  - "Paper Pattern ADMS"
tags:
  - msbte
  - adms
  - paper-pattern
  - database-management
  - mongodb
  - nosql
  - 5th-sem
  - diploma
---

# 📄 MSBTE Board Examination Paper Pattern
## Advanced Database Management (Course Code: 315324) — K-Scheme

> [!abstract] Exam Blueprint Overview
> - **Subject:** Advanced Database Management (ADMS) | **Course Code:** `315324`
> - **Total Marks:** 70 Marks | **Passing Marks:** 28 Marks (40%)
> - **Time Duration:** 3 Hours
> - **Connected Vault Notes:** [[Advanced Database Management/00 - Advanced Database Management (315324) - Master MOC|ADMS Master MOC]], [[Advanced Database Management/MSBTE Important Question Bank & Model Answers|Important Question Bank]], [[Advanced Database Management/MSBTE Formula & Numerical Problem Solver|Formula & Numerical Solver]], [[Advanced Database Management/MongoDB Commands & Practical Reference|MongoDB Practical Reference]], [[Advanced Database Management/References/PYQ/MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|PYQ Master Blueprint]].

---

## 1. Official MSBTE Paper Structure & Marking Scheme

The MSBTE Theory Board Question Paper consists of **6 main questions** totaling **100 marks with options**, from which candidates must attempt **70 marks**:

```
TOTAL QUESTION PAPER (100 Marks with Internal Choice)
│
├── Q1: Short Answer Questions (Attempt 5 of 7) ──────────────► 10 Marks (2M each)
├── Q2: Architecture & Parallel/Distributed DB (Attempt 3 of 4)► 12 Marks (4M each)
├── Q3: Object-Based DB & XML Technologies (Attempt 3 of 4) ──► 12 Marks (4M each)
├── Q4: NoSQL Databases & MongoDB Queries (Attempt 3 of 4) ────► 12 Marks (4M each)
├── Q5: Data Mining & Data Warehousing (Attempt 3 of 4) ───────► 12 Marks (4M each)
└── Q6: Comprehensive Queries & Numericals (Attempt 2 of 3) ──► 12 Marks (6M each)
                                                    TOTAL = 70 Marks
```

### Detailed Section Breakdown

| Question | Type | Total Sub-questions | Attempt Required | Marks per Sub-Q | Total Marks | Units Covered |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **Q1** | Direct Definitions / Terminology Mapping | 7 | **Any 5** | 2 Marks | **10 M** | Units 1, 2, 3, 4, 5 (Balanced) |
| **Q2** | DB Architecture, Parallel & Distributed | 4 | **Any 3** | 4 Marks | **12 M** | Unit 1 (2PL, Client-Server) & Unit 2 (Parallel/Distributed, 2PC) |
| **Q3** | Object-Relational SQL & XML / XQuery | 4 | **Any 3** | 4 Marks | **12 M** | Unit 3 (Table Inheritance, Array/Multiset, DTD/XSD, FLWOR) |
| **Q4** | SQL vs NoSQL & MongoDB Practical Queries| 4 | **Any 3** | 4 Marks | **12 M** | Unit 4 (NoSQL Types, CRUD Queries, Projections, Pipeline) |
| **Q5** | Data Warehouse Architecture & Mining | 4 | **Any 3** | 4 Marks | **12 M** | Unit 5 (3-Tier DWH, Lakehouse, Classification/Clustering) |
| **Q6** | Comprehensive Code, Queries & Numericals | 3 | **Any 2** | 6 Marks | **12 M** | Unit 3 (FLWOR Joins), Unit 4 (Aggregation Pipeline), Unit 5 (Metrics) |
| **TOTAL** | | **26 Questions** | **19 Questions** | | **70 Marks** | Full Syllabus (70/70) |

---

## 2. Unit-Wise Marks Distribution & ROI Heatmap

```mermaid
pie title Unit-Wise Marks Distribution (70 Marks Total)
    "Unit 1: DB Architecture (10M)" : 10
    "Unit 2: Parallel & Distributed (12M)" : 12
    "Unit 3: Object-Based DB & XML (18M)" : 18
    "Unit 4: NoSQL & MongoDB (18M)" : 18
    "Unit 5: Data Mining & Warehousing (12M)" : 12
```

| Unit No. | Unit Title | Official Theory Marks | Weightage % | Core Focus Areas | Recommended Prep Hours | Priority Ranking |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **Unit 1** | Database System Architecture | **10 M** | 14.3% | 2PL, Lock Manager, Client-Server | 3 Hours | Tier 2 |
| **Unit 2** | Parallel and Distributed Database System | **12 M** | 17.1% | Shared Nothing, 2PC Protocol, Speedup | 4 Hours | Tier 1 |
| **Unit 3** | Object Based Database and XML | **18 M** | 25.7% | **Table Inheritance, XQuery FLWOR, XSD** | 6 Hours | **🥇 1st Priority (Highest Marks)** |
| **Unit 4** | NoSQL and MongoDB | **18 M** | 25.7% | **MQL CRUD Queries, Aggregation Pipeline** | 6 Hours | **🥇 1st Priority (Highest Marks)** |
| **Unit 5** | Data Mining and Warehousing | **12 M** | 17.1% | 3-Tier DWH, Confusion Matrix, Apriori | 4 Hours | Tier 1 |
| **TOTAL** | | **70 Marks** | **100%** | **~36 Marks Code & Queries** | **23 Hours** | |

> [!tip] 80/20 Strategy for ADMS
> **Units III and IV alone account for 36 Marks (51.43% of total theory paper)**. They are entirely hands-on: SQL:1999 syntax, XQuery FLWOR expressions, and MongoDB shell queries. Mastering these two units guarantees immediate passing!

---

## 3. Past Paper Analysis (Winter 2025 vs Summer 2026)

### 3.1 Recurring PYQ Patterns & Trend Analysis

| Examination Topic | Winter 2025 (W25) | Summer 2026 (S26) | Recurrence Probability |
| :--- | :---: | :---: | :--- |
| **Shared Lock ($S$) vs Exclusive Lock ($X$)** | Q1(a) [2M] | Q1(a) [2M] | **100% Guaranteed (Both papers)** |
| **Two-Phase Locking (2PL) Protocol** | Q2(a) [4M] | Q1(a) [2M] | **100% Guaranteed (Both papers)** |
| **Benefits & Drawbacks of Distributed DB** | Q1(b) [2M] | Q1(c) [2M] | **100% Guaranteed (Both papers)** |
| **Parallel DB vs Distributed DB Comparison** | Q2(c) [4M] | Q2(b) [4M] | **100% Guaranteed (Both papers)** |
| **Shared Nothing Architecture** | Q2(c) [4M] | — | High Probability in Q2 |
| **Array vs Multiset in SQL** | Q1(c) [2M] | Q3(a) [4M] | **100% Guaranteed (Both papers)** |
| **Table Inheritance (`INHERITS` / `UNDER`)** | Q3(a) [4M] | Q3(a) [4M] | **100% Guaranteed (Both papers)** |
| **FLWOR Expression in XQuery** | Q3(c) [4M] | Q3(c) [4M] | **100% Guaranteed (Both papers)** |
| **XPath vs XQuery Comparison** | — | Q3(b) [4M] | High Probability in Q3 |
| **DTD vs XML Schema (XSD)** | Q3(b) [4M] | — | High Probability in Q3 |
| **SQL vs NoSQL Comparison Table** | Q4(a) [4M] | Q4(a) [4M] | **100% Guaranteed (Both papers)** |
| **RDBMS vs MongoDB Terminology Mapping** | Q4(a) [4M] | Q4(a) [4M] | **100% Guaranteed (Both papers)** |
| **MongoDB Shell CRUD Queries** | Q4(b) [4M] | Q4(b) [4M] | **100% Guaranteed (Both papers)** |
| **MongoDB Aggregation Pipeline Stages** | Q4(c) [4M] | Q4(c) [4M] | **100% Guaranteed (Both papers)** |
| **3-Tier Data Warehouse Architecture** | Q5(a) [4M] | Q5(a) [4M] | **100% Guaranteed (Both papers)** |
| **Classification vs Clustering** | Q5(c) [4M] | Q5(c) [4M] | **100% Guaranteed (Both papers)** |
| **Data Lakehouse vs Data Warehouse** | — | Q5(b) [4M] | High Probability in Q5 |

---

## 4. High-Yield Topic Matrix: Tier 1 vs Tier 2 vs Blindspots

```
                            ╔═══════════════════════════════════════╗
                            ║     ADMS TOPIC PRIORITY PYRAMID       ║
                            ╠═══════════════════════════════════════╣
                            ║                TIER 1                 ║
                            ║       (Guaranteed in 2/2 Papers)      ║
                            ║  Shared/Exclusive Lock, 2PL, Parallel ║
                            ║  vs Distributed, Array/Multiset,      ║
                            ║  Table Inheritance, FLWOR, SQL vs     ║
                            ║  NoSQL, MongoDB CRUD, Aggregation     ║
                            ║  Pipeline, 3-Tier DWH, Class vs Clust ║
                            ╠═══════════════════════════════════════╣
                            ║                TIER 2                 ║
                            ║       (High-Yield Regulars)           ║
                            ║  Shared Nothing Architecture, DTD vs  ║
                            ║  XSD, XPath vs XQuery, Data Lakehouse,║
                            ║  Client-Server 2-Tier vs 3-Tier       ║
                            ╠═══════════════════════════════════════╣
                            ║         HIGH-RISK BLINDSPOTS          ║
                            ║  2PC Protocol, OID & REF Pointer ->,  ║
                            ║  Speedup/Scaleup, Confusion Matrix,   ║
                            ║  Apriori Support/Confidence, ETL      ║
                            ╚═══════════════════════════════════════╝
```

### 4.1 High-Risk Syllabus Blindspots (Potential Surprise Questions in W26)
- **Two-Phase Commit (2PC) Protocol:** Distributed transaction consensus protocol. Phase 1: Prepare/Voting (`VOTE_COMMIT` or `VOTE_ABORT`); Phase 2: Global Decision (`GLOBAL_COMMIT` or `GLOBAL_ABORT`).
- **Object Identity (OID) and `REF` Operator:** Navigating references using the arrow operator `dept_ref->dept_name` without relational `JOIN`.
- **Speedup & Scaleup Formulas & Bottlenecks:** $\text{Speedup} = \frac{T_1}{T_p}$; $\text{Scaleup} = \frac{T_1}{T_p}$; 3 limiting factors: Startup costs, Interference/Contention, Data Skew.
- **Confusion Matrix Numerical:** Accuracy $= \frac{TP + TN}{N} \times 100\%$, Precision $= \frac{TP}{TP + FP}$, Recall $= \frac{TP}{TP + FN}$.
- **Association Rule Mining (Apriori):** $\text{Support}(A \implies B) = \frac{\text{Count}(A \cup B)}{N}$, $\text{Confidence}(A \implies B) = \frac{\text{Count}(A \cup B)}{\text{Count}(A)}$.
- **ETL Process (Extract, Transform, Load):** 3-stage data ingestion pipeline into Data Warehouses.

---

## 5. Predicted Winter 2026 (W26) Question Paper Blueprint

```text
========================================================================================
                      MAHARASHTRA STATE BOARD OF TECHNICAL EDUCATION
                               MODEL QUESTION PAPER (W26)
Course: Diploma in Computer / IT Engineering                     Course Code: 315324
Subject: ADVANCED DATABASE MANAGEMENT (ADMS)                    Time: 3 Hours
Semester: Fifth (K-Scheme)                                       Max. Marks: 70
========================================================================================

Q1. Attempt any FIVE of the following:                                   [5 x 2 = 10 Marks]
    (a) State the difference between Shared Lock (S) and Exclusive Lock (X).     (Unit 1)
    (b) State any two benefits and two drawbacks of a Distributed Database.     (Unit 2)
    (c) Differentiate between Array and Multiset types in SQL.                  (Unit 3)
    (d) State the meaning of each letter in the acronym FLWOR of XQuery.       (Unit 3)
    (e) Map any four Relational Database terms to MongoDB equivalent terms.     (Unit 4)
    (f) Differentiate between Semi-Structured Data and Unstructured Data.       (Unit 4)
    (g) State the four characteristics of a Data Warehouse.                     (Unit 5)

Q2. Attempt any THREE of the following:                                  [3 x 4 = 12 Marks]
    (a) Explain Two-Phase Locking (2PL) Protocol with a neat locking curve.      (Unit 1)
    (b) Differentiate between Transaction Server and Data Server Architecture.  (Unit 1)
    (c) Differentiate between Parallel Database and Distributed Database.       (Unit 2)
    (d) Explain Shared Nothing, Shared Memory, and Shared Disk Architectures    (Unit 2)
        with neat block diagrams.

Q3. Attempt any THREE of the following:                                  [3 x 4 = 12 Marks]
    (a) Explain Table Inheritance in Object-Relational Database with an SQL      (Unit 3)
        code example using INHERITS. Explain the use of the ONLY keyword.
    (b) Differentiate between DTD and XML Schema (XSD) (any four points).       (Unit 3)
    (c) Differentiate between XPath and XQuery with suitable code examples.    (Unit 3)
    (d) Write an XQuery FLWOR expression to extract student names with marks    (Unit 3)
        >= 75 from students.xml, sorted alphabetically.

Q4. Attempt any THREE of the following:                                  [3 x 4 = 12 Marks]
    (a) Differentiate between SQL and NoSQL Databases (any four points).         (Unit 4)
    (b) Consider a 'students' collection: { rollNo, name, branch, marks, city }. (Unit 4)
        Write MongoDB queries to:
        (i) Find students belonging to "Computer" branch.
        (ii) Display only name and marks of all students (suppress _id).
        (iii) Find students having marks > 80 residing in "Pune".
        (iv) Update marks of student named "Rahul" to 95.
    (c) Explain the MongoDB Aggregation Pipeline with a diagram. Explain the     (Unit 4)
        purpose of $match, $group, $sort, and $project stages.
    (d) Explain Projection in MongoDB. State the strict rule regarding mixing   (Unit 4)
        inclusion (1) and exclusion (0) specifications.

Q5. Attempt any THREE of the following:                                  [3 x 4 = 12 Marks]
    (a) Explain 3-Tier Data Warehouse Architecture with a neat diagram.         (Unit 5)
    (b) Explain Data Lakehouse Architecture. Differentiate between Data         (Unit 5)
        Warehouse, Data Lake, and Data Lakehouse.
    (c) Differentiate between Classification and Clustering (any four points).  (Unit 5)
    (d) A classifier tested on 200 samples yielded: TP=80, TN=90, FP=10, FN=20. (Unit 5)
        Calculate: (i) Classification Accuracy, (ii) Error Rate,
        (iii) Precision, (iv) Recall.

Q6. Attempt any TWO of the following:                                    [2 x 6 = 12 Marks]
    (a) Explain the Two-Phase Commit (2PC) Protocol in Distributed Databases    (Unit 2)
        with Phase 1 (Prepare) and Phase 2 (Commit/Abort) flow diagrams.
    (b) Consider an 'orders' collection: { orderId, customer, amount, status }. (Unit 4)
        Write complete MongoDB aggregation pipelines to:
        (i) Calculate total order revenue across all orders (_id: null).
        (ii) Find total order count and total amount grouped by status.
        (iii) Display top 3 highest revenue customers sorted in descending order.
    (c) Explain the ETL (Extraction, Transformation, Loading) Pipeline in Data  (Unit 5)
        Warehousing with a neat diagram. In 1,000 transactions, 200 contain Milk,
        300 contain Bread, and 150 contain both. Calculate Support & Confidence
        for the rule Milk ==> Bread.
========================================================================================
```

---

## 6. Examiner Presentation & Marking Scheme Secrets

| Question Archetype | Examiner Expectations for Full Marks (6/6 or 4/4) | Common Mistakes to Avoid |
| :--- | :--- | :--- |
| **MongoDB Queries (4M)** | Valid shell syntax: `db.collection.find({ filter }, { projection })`. Use proper operators (`$gt`, `$in`, `$set`). | Omitting quotes around strings; confusing `{ marks: { $gt: 80 } }` syntax; omitting `$set` in updates. |
| **Aggregation Pipelines (4M/6M)** | Proper array pipeline: `db.col.aggregate([ { $stage: { ... } }, { $stage: { ... } } ])`. Use `$sum`, `$avg` under `$group`. | Using `find()` syntax inside `aggregate()`; forgetting `$` prefix before field names (e.g., `"$marks"`). |
| **XQuery FLWOR (4M)** | All 5 clauses in order: `for $var in doc(...)`, `where ...`, `order by ...`, `return <tag>{ $var/text() }</tag>`. | Missing closing braces `{ }` around XQuery expressions; lowercase `order by` syntax errors. |
| **Table Inheritance (4M)** | Parent `CREATE TABLE`, Child `CREATE TABLE ... INHERITS (Parent)`. Mention `SELECT * FROM ONLY Parent`. | Writing standard relational Foreign Keys instead of `INHERITS`. |
| **Data Warehouse 3-Tier (4M/6M)**| Neat 3-tier diagram: Bottom (EDW/DBMS), Middle (OLAP Server: ROLAP/MOLAP), Top (Front-End BI/Mining). | Inverting the tiers; forgetting the OLAP middle tier. |
| **Confusion Matrix (4M)** | 1. State formula: $\text{Accuracy} = \frac{TP + TN}{N} \times 100\%$.<br>2. Substitute values clearly.<br>3. Box final percentage answer ($\%$). | Arithmetic errors; confusing Precision ($\frac{TP}{TP+FP}$) with Recall ($\frac{TP}{TP+FN}$). |

---

## 🔗 Quick Navigation Links
- 🧮 **Solve All Numericals:** [[Advanced Database Management/MSBTE Formula & Numerical Problem Solver|ADMS Formula Solver]]
- 📝 **Master Model Answers:** [[Advanced Database Management/MSBTE Important Question Bank & Model Answers|ADMS Question Bank]]
- 🍃 **MongoDB Practical Reference:** [[Advanced Database Management/MongoDB Commands & Practical Reference|MongoDB Practical Reference]]
- 🏠 **Mobile Study Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
