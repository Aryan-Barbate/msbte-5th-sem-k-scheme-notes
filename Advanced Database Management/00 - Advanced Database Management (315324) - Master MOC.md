---
title: "MSBTE Advanced Database Management (315324) - Master Map of Content (MOC)"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Advanced Database Management (ADM)"
total_marks: 70
aliases:
  - "Master MOC"
  - "ADM MOC"
  - "Advanced Database Management MOC"
tags:
  - msbte
  - advanced-database-management
  - adm
  - 5th-sem
  - diploma
  - moc
  - computer-engineering
  - information-technology
---

# 🗄️ MSBTE Advanced Database Management (315324) — Master Map of Content (MOC)

> [!abstract] Course Overview
> Welcome to the comprehensive **MSBTE Diploma K-Scheme (5th Semester)** Obsidian Knowledge Base for **Advanced Database Management (Course Code: 315324)**. 
> This knowledge vault has been strictly aligned with the official board curriculum, providing professor-style explanations, structured difference tables, Mermaid and ASCII architecture diagrams, step-by-step numerical solutions, XML & MongoDB query cheatsheets, and official board model question banks.

> [!warning] 🎯 MSBTE Exam Blueprint (70 Marks Theory • 40 Hrs • CO1–CO5 • Course Code: 315324)
> - **Highest-Weightage Units (51% of Paper):** **[[Unit 3 - Object Based Database and XML|Unit III (18M)]]** + **[[Unit 4 - NoSQL and MongoDB|Unit IV (18M)]]** = **36 Marks** (ORDBMS Structured Types/Inheritance, XML/DTD/XSD/XPath/XQuery FLWOR, CAP Theorem, MongoDB CRUD & Aggregation Pipeline).
> - **Architecture & Distributed Systems (31% of Paper):** **[[Unit 1 - Database System Architecture|Unit I (10M)]]** + **[[Unit 2 - Parallel and Distributed Database System|Unit II (12M)]]** = **22 Marks** (Shared/Exclusive Locks, 2PL, Centralized/Client-Server, Speedup/Scaleup numericals, 2PC Protocol).
> - **Analytics & Warehousing (17% of Paper):** **[[Unit 5 - Data Mining and Warehousing|Unit V (12M)]]** (Data Warehouse Architecture, ETL, Decision Trees, Confusion Matrix & Apriori Association Rule numericals, Data Lakehouse).

---

## 📊 MSBTE Specification Table (Marks Distribution)

The Maharashtra State Board of Technical Education (MSBTE) allocates **70 Theory Marks** and **40 Total Learning Hours** across the 5 core units:

| Unit No. | Unit Title | Hours | Marks | Mapped CO | Core Syllabus Topics (100% Exam Aligned) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **[[Unit 1 - Database System Architecture|Unit I]]** | **Database System Architecture** | 06 | **10 Marks** | CO1 | Concurrency Control Need, Shared vs. Exclusive Locks, Lock Compatibility Matrix, Granting of Locks & Lock Table, Two-Phase Locking (2PL Protocol, Growing/Shrinking, Lock Point, Serializability), Centralized Database Systems, Server System Architecture (Transaction Server vs. Data Server). |
| **[[Unit 2 - Parallel and Distributed Database System|Unit II]]** | **Parallel & Distributed Database System** | 08 | **12 Marks** | CO2 | Parallel DB Architectures (Shared Memory, Shared Disk, Shared Nothing), Performance Measures (Throughput, Response Time, Speedup, Scaleup), Distributed DBs (Homogeneous vs. Heterogeneous, Benefits, Advantages/Disadvantages), Parallel vs. Distributed DB Comparison, Transaction Processing & Two-Phase Commit (2PC Protocol). |
| **[[Unit 3 - Object Based Database and XML|Unit III]]** | **Object Based Database & XML** | 10 | **18 Marks** | CO3 | Complex Data Types, Structured Types in SQL (`CREATE TYPE`), Object Identity & Reference Types (`REF`, `SCOPE`, `->` Dereferencing), Type & Table Inheritance (`INHERITS`), Array and Multiset Types in SQL, Object-Oriented DB vs. Object-Relational DB, XML Structure & Tree, XML Document Schema (XSD), XPath Navigation, XQuery FLWOR Expressions, Joins, Nested Queries, Sorting & Functions. |
| **[[Unit 4 - NoSQL and MongoDB|Unit IV]]** | **NoSQL & MongoDB** | 10 | **18 Marks** | CO4 | Structured vs. Semi-Structured vs. Unstructured Data (3-Way Comparison), NoSQL Concepts & Benefits, 4 NoSQL Types (Key-Value, Document, Column-Family, Graph), NoSQL Data Modeling (Embedding vs. Referencing), SQL vs. NoSQL Comparison, MongoDB Shell (`mongosh`), Basic Data Types, Arrays & Embedded Documents (Dot Notation), Querying with `find()`, Projections, Criteria, OR Queries (`$or`), Type Querying (`$type`), MSBTE `Inventory` Practical (LLO 9.2), Aggregation Pipeline (LLO 9.1: `$match`, `$group`, `$project`, `$sort`, `$limit`, `$skip`, `$count`, `$unwind`, Accumulators `$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`, `$cond`). |
| **[[Unit 5 - Data Mining and Warehousing|Unit V]]** | **Data Mining & Warehousing** | 06 | **12 Marks** | CO5 | Data Warehouse Characteristics (Subject-Oriented, Integrated, Time-Variant, Non-Volatile), 3-Tier DW Architecture, Virtual Warehouse, ETL Process (Extraction, Transformation, Loading), Redundancy & Correlation Analysis (Pearson's $r$), Data Mining Tasks, Classification & Decision Trees, Regression ($y=a+bx$), Confusion Matrix & Accuracy, Association Rules (Support & Confidence), Clustering, Data Lakehouse Architecture. |
| **TOTAL** | **Complete Syllabus** | **40 Hrs** | **70 Marks** | **All COs** | **High-Yield Theory + Diagrams + Comparisons + Query Manuals** |

---

## 📚 Vault Directory & Interconnected Notes

### 1. Core Theory Units
- 🔹 **[[Unit 1 - Database System Architecture]]** *(10 Marks | CO1)*
  - Concurrency control & ACID properties, 4 concurrency anomalies, Shared ($S$) vs Exclusive ($X$) locks & Compatibility Matrix, Two-Phase Locking (2PL) growing/shrinking phases & Lock Point, Centralized DBs, Two-Tier vs Three-Tier Client-Server, and Transaction Server vs Data Server architectures.
- 🔹 **[[Unit 2 - Parallel and Distributed Database System]]** *(12 Marks | CO2)*
  - Parallel database architectures (Shared Memory, Shared Disk, Shared Nothing), quantitative performance metrics (Throughput, Response Time, Speedup, Scaleup & bottlenecks), Homogeneous vs Heterogeneous DDBMS, Parallel vs Distributed DB comparison, and Two-Phase Commit (2PC) protocol.
- 🔹 **[[Unit 3 - Object Based Database and XML]]** *(18 Marks | CO3 | High Weightage)*
  - User-Defined Structured Types (`CREATE TYPE`), Object Identity (`REF`, `SCOPE`, `->` dereferencing), Type & Table Inheritance (`UNDER`, `INHERITS`), SQL `ARRAY` vs `MULTISET`, OODBMS vs ORDBMS, XML vs HTML, Elements vs Attributes, DTD vs XML Schema (XSD), XPath predicates, and XQuery FLWOR expressions, joins, & functions.
- 🔹 **[[Unit 4 - NoSQL and MongoDB]]** *(18 Marks | CO4 | High Weightage)*
  - Structured vs Semi-Structured vs Unstructured data, 4 NoSQL types (Key-Value, Document, Column-Family, Graph), Embedded vs Referenced data modeling, SQL vs NoSQL comparison, `mongosh` CRUD & BSON types, `find()` projections/criteria (`$gt`, `$lt`, `$in`, `$or`, `$type`), `Inventory` collection lab, and MongoDB Aggregation Pipeline (`$match`, `$group`, `$project`, `$sort`, `$unwind`).
- 🔹 **[[Unit 5 - Data Mining and Warehousing]]** *(12 Marks | CO5)*
  - Inmon's 4 Data Warehouse characteristics, 3-Tier DW Architecture, Virtual Warehouse, ETL process (Extraction, Transformation, Loading), Classification & Decision Trees, Linear Regression ($y = a + bx$), Confusion Matrix & Accuracy numericals, Market Basket Association Rules (Support & Confidence), Clustering, and Data Lakehouse architecture.

---

### 2. High-Yield Utility & Exam Preparation Hubs
- 🧮 **[[MSBTE Formula & Numerical Problem Solver]]**
  - Master formula reference and solved step-by-step board numericals for Parallel System Performance (Speedup, Scaleup, Throughput) and Data Mining Analytics (Confusion Matrix Accuracy, Association Rules Support/Confidence).
- 🍃 **[[MongoDB Commands & Practical Reference]]**
  - Interactive shell command reference covering all laboratory experiments: `mongosh` setup, CRUD operations, query operators, projections, array querying, embedded documents, and XML scripts.
- 📝 **[[MSBTE Important Question Bank & Model Answers]]**
  - Categorized compilation of high-probability 2-Mark definitions, 4-Mark comparative explanations, and 6-Mark long-form architectural answers formatted strictly according to MSBTE board marking schemes.

---

## 🧭 Cross-Unit Conceptual Connections

```mermaid
graph TD
    U1["Unit 1: DB Architecture and Concurrency"] -->|Locks and Concurrency Foundation| U2["Unit 2: Parallel and Distributed DB"]
    U1 -->|Relational Foundations| U3["Unit 3: Object-Based DB and XML"]
    U3 -->|Semi-Structured XML to JSON| U4["Unit 4: NoSQL and MongoDB"]
    U4 -->|Big Data Storage| U5["Unit 5: Data Mining and Warehousing"]
    U2 -->|Distributed Query Execution| U5
    U5 -.->|Data Lakehouse Analytics| U4
```

---

## 🌐 Cross-Subject Connections (DBMS ↔ SE ↔ OS)

### DBMS ↔ Software Engineering

- **SRS & Use Cases ↔ Database Schema Design:** Functional requirements and Use Case scenarios from [[Unit 2 - Software Requirement, Modeling and Design]] directly specify what data must be stored and how it flows. This drives database schema design in [[Unit 1 - Database System Architecture]] and NoSQL document modeling in [[Unit 4 - NoSQL and MongoDB]]. Non-functional requirements (performance, scalability) determine whether SQL or NoSQL is appropriate.
- **Design Patterns ↔ Data Modeling:** SE design patterns (Singleton, Factory, Observer, MVC) in [[Unit 2 - Software Requirement, Modeling and Design]] provide architectural solutions that applications use to interact with databases. Object-Relational mapping and UDTs in [[Unit 3 - Object Based Database and XML]] address the impedance mismatch between OOP objects and relational tables.
- **Software Testing ↔ Data Quality:** White-Box and Black-Box testing techniques in [[Unit 4 - Basics of Software Testing]] verify that software correctly stores and retrieves data. ETL data cleaning and quality processes in [[Unit 5 - Data Mining and Warehousing]] perform analogous validation on the data itself — both catch defects, just at different layers.
- **Defect Metrics ↔ Data Mining Validation:** Defect Density and DRE metrics in [[Unit 5 - Test and Defect Management]] use the same statistical validation approach as Data Mining's Confusion Matrix, Accuracy, Precision, and Recall in [[Unit 5 - Data Mining and Warehousing]]. Both measure quality through quantitative analysis.
- **V-Model ↔ Database Architecture Testing:** The V-Model's dual-arm mapping (Requirements ↔ Acceptance Testing, Design ↔ Integration Testing) in [[Unit 4 - Basics of Software Testing]] provides the testing framework for verifying database systems. Each level validates requirements that specify how DBMS features should behave.

### DBMS ↔ Operating System

- **Concurrency Control ↔ Process Synchronization:** Two-Phase Locking (2PL) and Shared/Exclusive locks in [[Unit 1 - Database System Architecture]] use the same mutual exclusion principles as OS process synchronization (semaphores, monitors) in [[Unit 2 - Process Management]].
- **Parallel DB Architectures ↔ Multiprocessor OS:** Shared Memory, Shared Disk, and Shared Nothing architectures in [[Unit 2 - Parallel and Distributed Database System]] correspond to multiprocessor OS scheduling and memory management in [[Unit 4 - Memory Management]].
- **Database Buffer Management ↔ Virtual Memory:** Database buffer pool management and disk I/O in [[Unit 1 - Database System Architecture]] use the same demand paging and replacement algorithms (LRU, FIFO) as virtual memory in [[Unit 4 - Memory Management]].
- **Distributed Transactions ↔ Distributed OS:** Two-Phase Commit (2PC) protocol in [[Unit 2 - Parallel and Distributed Database System]] handles distributed transaction consistency, analogous to distributed OS process coordination and resource allocation.
- **XML/NoSQL Storage ↔ File Systems:** XML document storage and MongoDB file-based storage in [[Unit 3 - Object Based Database and XML]] and [[Unit 4 - NoSQL and MongoDB]] rely on the file allocation methods (contiguous, linked, indexed) and directory structures explained in [[Unit 5 - File Management]].

---

## 🎯 MSBTE PYQ Analysis & High-ROI Exam Strategy (Winter 2025 & Summer 2026)

> [!important] 📜 Ground Truth & Board Exam Scope
> - **Curriculum Authority:** Official **MSBTE K-Scheme Syllabus** for Advance Database Management (Course Code: **315324**), approved **24 February 2025**.
> - **Analyzed PYQ Papers:** **Winter 2025 (W25)** and **Summer 2026 (S26)**.
> - **Exam Paper Pattern:** Primarily theory, comparisons, architecture diagrams, and query writing (SQL, XQuery FLWOR, MongoDB shell). No pure mathematical derivations.

---

### 1. Unit Weightage & High-Priority Strategy

| Unit | Subject Title | Official Weightage | Preparation Priority |
| :--- | :--- | :---: | :---: |
| **[[Unit 1 - Database System Architecture|Unit I]]** | Database System Architecture | 10 Marks | Tier 1/2 Core Architecture |
| **[[Unit 2 - Parallel and Distributed Database System|Unit II]]** | Parallel & Distributed Database System | 12 Marks | Tier 1/2 Systems & Performance |
| **[[Unit 3 - Object Based Database and XML|Unit III]]** | Object Based Database & XML | **18 Marks** | 🔥 **Highest Priority (26%)** |
| **[[Unit 4 - NoSQL and MongoDB|Unit IV]]** | NoSQL & MongoDB | **18 Marks** | 🔥 **Highest Priority (26%)** |
| **[[Unit 5 - Data Mining and Warehousing|Unit V]]** | Data Mining & Warehousing | 12 Marks | Tier 1/2 Analytics & DW |
| **TOTAL** | Complete MSBTE Theory Paper | **70 Marks** | **Units III + IV = 36 Marks (51%)** |

> [!tip] 💡 80/20 High-ROI Rule
> Master **Unit III (Object-Based & XML)** and **Unit IV (NoSQL & MongoDB)** first. Together they represent **36 out of 70 marks (51.4%)**. Table Inheritance, Array/Multiset, FLWOR, SQL vs NoSQL, and MongoDB CRUD recur across every board paper.

---

### 2. Excluded / Outdated Topics Log (Guardrails)

Do not waste precious study time preparing material beyond the official K-Scheme syllabus scope:

| Exam Paper / Year | Question Snippet | Identified Scope / Outdated Distinction | Revision Directive & Reason |
| :--- | :--- | :--- | :--- |
| **W25 – Q1(a)** | *Enlist different types of concurrency control protocol.* | General CC approaches beyond lock-based protocols (e.g., validation-based, timestamp-based). | **Skip external protocols.** Current Unit I specifically restricts scope to **Lock-Based Protocols, Granting of Locks, and Two-Phase Locking (2PL)**. |
| **W25 – Q1(f)** | *Give syntax for Nested Query.* | Generic SQL nested-query syntax. | **Focus on XQuery nested queries.** The K-Scheme syllabus specifically tests nested queries under **Unit III XQuery** (`for ... where ... in ... return`), not generic relational SQL subqueries. |
| **W25 – Q4(d)** | `"Welcome MSBTE".replace(...)` | Standalone JavaScript string manipulation methods. | **Low Priority.** Standalone JS string methods are not listed in the course content. However, **MongoDB Shell BSON/basic data types & Date operations** (`ISODate()`, `new Date()`) are strictly in scope. |

---

### 3. High-Yield Topic Matrix (Current K-Scheme Syllabus)

#### 🌟 Tier 1 – Must Master (Recurrence: 2/2 Papers — W25 & S26)
These topics appeared in **both** Winter 2025 and Summer 2026. They are absolute guaranteed scoring targets:

| Unit | High-Yield Subtopic | PYQ Frequency | Expected Question Format | Reference Link |
| :--- | :--- | :---: | :--- | :--- |
| **Unit I** | **Lock-Based Concurrency Control & Two-Phase Locking (2PL)** | **2/2** | Definition, Growing/Shrinking Phases, Lock Point, Schedule Validation | [[Unit 1 - Database System Architecture#1.1.6 Two-Phase Locking (2PL) Protocol|Unit 1 - 2PL]] |
| **Unit II** | **Benefits, Advantages & Disadvantages of Distributed DB** | **2/2** | Theory, 4 Benefits, 4 Advantages & 4 Disadvantages | [[Unit 2 - Parallel and Distributed Database System#2.2.3 Benefits of Distributed Database Systems|Unit 2 - Distributed DB]] |
| **Unit II** | **Parallel Database vs. Distributed Database** | **2/2** | Core 6-Point Comparison Table | [[Unit 2 - Parallel and Distributed Database System#2.2.5 Parallel Database vs. Distributed Database (Core MSBTE Difference)|Unit 2 - Parallel vs Distributed]] |
| **Unit III** | **Table Inheritance in SQL** | **2/2** | Syntax (`INHERITS`), Parent-Child Tables, Practical Queries | [[Unit 3 - Object Based Database and XML#3.2 Table inheritance|Unit 3 - Table Inheritance]] |
| **Unit III** | **Array and Multiset Types in SQL** | **2/2** | Definitions, Differences, SQL DDL Syntax & Query Examples | [[Unit 3 - Object Based Database and XML#3.3 Array and multiset types in SQL|Unit 3 - Array & Multiset]] |
| **Unit III** | **FLWOR Expressions in XQuery** | **2/2** | Definition of 5 Clauses (`for`, `let`, `where`, `order by`, `return`), Syntax, XML Query | [[Unit 3 - Object Based Database and XML#3.5.4 XQuery & FLWOR Expressions|Unit 3 - FLWOR Expressions]] |
| **Unit IV** | **SQL vs. NoSQL Database Comparison** | **2/2** | Comprehensive 6 to 8-Point Difference Table | [[Unit 4 - NoSQL and MongoDB#4.2.4 SQL (Relational) vs. NoSQL (MongoDB) Comparison|Unit 4 - SQL vs NoSQL]] |
| **Unit IV** | **MongoDB Basic Operations & `find()` Function** | **2/2** | Shell CRUD, Projections (`_id: 0`), `$or`, `$gt`/`$lt`, `$type` | [[Unit 4 - NoSQL and MongoDB#4.4 Querying with MongoDB: find() function, specifying which keys to return, query criteria, OR queries, Types specific query|Unit 4 - MongoDB find()]] |
| **Unit V** | **Data Warehouse Architecture & Components** | **2/2** | 3-Tier Architecture Diagram, Warehouse Components, ETL | [[Unit 5 - Data Mining and Warehousing#5.1.2 Components of a Data Warehouse|Unit 5 - DW Architecture]] |

---

#### ⚡ Tier 2 – Moderate Priority (Recurring Topic Families / 1/2 Papers)

| Unit | Subtopic | PYQ Frequency | Focus Area | Reference Link |
| :--- | :--- | :---: | :--- | :--- |
| **Unit I** | Centralized Database Architecture & Client-Server Model | 2/2 (Varied formats) | Diagram, Components, SPOF drawback | [[Unit 1 - Database System Architecture#1.2.1 Centralized Database Systems|Unit 1 - Centralized DB]] |
| **Unit I** | Transaction Server vs. Data Server | 1/2 | Query Shipping vs. Page Shipping (6 points) | [[Unit 1 - Database System Architecture#1.2.6 Transaction Server vs. Data Server (Core MSBTE Comparison)|Unit 1 - Server Architecture]] |
| **Unit II** | Parallel Database Architectures (Shared Memory, Disk, Nothing) | 1/2 | Shared Nothing as best scaleup model, Diagrams | [[Unit 2 - Parallel and Distributed Database System#2.1.2 Parallel Database System Architectures|Unit 2 - Parallel Architectures]] |
| **Unit II** | Transaction Processing in Parallel Databases | 1/2 | Inter-query vs. Intra-query parallelism | [[Unit 2 - Parallel and Distributed Database System#2.3 Transaction Processing in Parallel and Distributed Database Systems|Unit 2 - Transaction Processing]] |
| **Unit II** | Performance Measures: Throughput and Response Time | 1/2 | Definitions, Impact of parallelism, formulas | [[Unit 2 - Parallel and Distributed Database System#2.1.3 Quantitative Measures of Performance (Throughput, Response Time, Speedup, Scaleup)|Unit 2 - Performance Measures]] |
| **Unit III** | XML Document Schema (XSD) | 1/2 | Simple vs. Complex types, validation, sample schema | [[Unit 3 - Object Based Database and XML#3.5.2 XML Document Schema (XSD) & Validation|Unit 3 - XML Schema]] |
| **Unit III** | XPath vs. XQuery | 1/2 | Path navigation vs. full query language | [[Unit 3 - Object Based Database and XML#3.5.3 XPath (XML Path Language)|Unit 3 - XPath vs XQuery]] |
| **Unit III** | XQuery Joins and Nested Queries | 1/2 | Joining two XML docs via FLWOR `where` | [[Unit 3 - Object Based Database and XML#3.5.5 Advanced XQuery: Joins, Nested Queries, Sorting & Functions|Unit 3 - XQuery Joins]] |
| **Unit IV** | Types & Benefits of NoSQL | 2/2 (Varied formats) | 4 Types (Key-Value, Document, Column, Graph) | [[Unit 4 - NoSQL and MongoDB#4.2.2 Four Major Types of NoSQL Databases|Unit 4 - NoSQL Types]] |
| **Unit IV** | Structured vs. Unstructured Data | 1/2 | 3-way or 2-way comparison with examples | [[Unit 4 - NoSQL and MongoDB#4.1 Structured versus Unstructured Data|Unit 4 - Structured vs Unstructured]] |
| **Unit V** | Data Mining: Classification and Clustering | 1/2 | Supervised (Classification) vs. Unsupervised (Clustering) | [[Unit 5 - Data Mining and Warehousing#5.3.1 Data Mining Concepts & Tasks|Unit 5 - Classification vs Clustering]] |
| **Unit V** | Applications of Data Mining | 1/2 | Banking, E-commerce, Healthcare, Fraud Detection | [[Unit 5 - Data Mining and Warehousing#5.3.1 Data Mining Concepts & Tasks|Unit 5 - Mining Applications]] |
| **Unit V** | Data Warehouse Functions & Characteristics | 2/2 (Varied formats) | Inmon's 4 traits: Subject-Oriented, Integrated, Time-Variant, Non-Volatile | [[Unit 5 - Data Mining and Warehousing#5.1.1 What is Data Warehousing?|Unit 5 - DW Characteristics]] |

---

#### 🛡️ Tier 3 – Rare / Single Appearance (Do Not Skip!)

| Unit | Subtopic | PYQ Frequency | Exam Context | Reference Link |
| :--- | :--- | :---: | :--- | :--- |
| **Unit II** | Specific Measures of Performance in Parallel DB | 1/2 | Numerical / Formula definitions | [[Unit 2 - Parallel and Distributed Database System#2.1.3 Quantitative Measures of Performance (Throughput, Response Time, Speedup, Scaleup)|Unit 2 - Metrics]] |
| **Unit III** | XML Schema and XPath Comparison | 1/2 | Definition vs. Navigation comparison | [[Unit 3 - Object Based Database and XML#3.5.3 XPath (XML Path Language)|Unit 3 - XPath vs Schema]] |
| **Unit IV** | MongoDB Date and String Operation Output | 1/2 | Code snippet evaluation in shell | [[Unit 4 - NoSQL and MongoDB#6.6 Basic MongoDB Data Types (BSON Types) & Arrays|Unit 4 - BSON Types]] |
| **Unit V** | Data Lakehouse Components & Advantages | 1/2 (Tested in S26) | DW reliability + Data Lake flexibility; ACID support | [[Unit 5 - Data Mining and Warehousing#5.5 Introduction to Data Lake House|Unit 5 - Data Lakehouse]] |
| **Unit V** | Data Mining vs. Data Warehousing | 1/2 | Storage vs. Discovery difference table | [[Unit 5 - Data Mining and Warehousing#5.3.1 Data Mining Concepts & Tasks|Unit 5 - Mining vs DW]] |

---

### 4. Core Recurring Question Archetypes (Examiner Angles & Must-Know Items)

```mermaid
mindmap
  root((MSBTE Core Archetypes))
    Unit 1: Concurrency
      2PL Protocol & Lock Point
      Shared vs Exclusive Compatibility
      Transaction Server vs Data Server
    Unit 2: Architecture
      Distributed DB Benefits & Drawbacks
      Parallel vs Distributed Comparison
      Shared-Nothing Architecture
    Unit 3: Object & XML
      Table Inheritance Parent-Child
      Array vs Multiset in SQL
      FLWOR 5-Clause Queries
    Unit 4: NoSQL & Mongo
      SQL vs NoSQL 6-Point Matrix
      MongoDB find Projection and or
      4 NoSQL Types with Examples
    Unit 5: DW & Mining
      3-Tier DW Architecture Diagram
      ETL Detailed Pipeline Steps
      Classification vs Clustering
```

#### Archetype 1: Lock-Based Concurrency Control & Two-Phase Locking (Unit I)
- **Examiner Angles:**
  - Define Two-Phase Locking Protocol. State its golden rule.
  - Define Lock and differentiate between Shared ($S$) and Exclusive ($X$) locks.
  - Draw and explain 2PL phases with a Lock Point diagram and schedule example.
  - State the advantages of concurrency control and explain 4 concurrency anomalies.
- **Must-Know Items:**
  - ACID properties, definition of Lock and Lock Manager.
  - Lock Compatibility Matrix ($S+S=\text{OK}$, all others $\text{WAIT}$).
  - Growing Phase (acquire only), Lock Point (peak locks), Shrinking Phase (release only, no new locks).
  - Validation of schedules for 2PL compliance.

#### Archetype 2: Distributed Database System (Unit II)
- **Examiner Angles:**
  - State benefits of a distributed database system.
  - Explain advantages and disadvantages of DDBMS.
  - Draw and explain Distributed Database Architecture (Homogeneous vs. Heterogeneous).
  - Compare Parallel Database and Distributed Database (6 points).
- **Must-Know Items:**
  - Definition of Distributed DB (multiple autonomous sites connected via network).
  - 4 Key Benefits: Local Autonomy, High Availability, Modularity/Scalability, Fast Response.
  - Disadvantages: Software complexity, communication overhead, distributed deadlocks.
  - Differences: Parallel uses high-speed bus/tight coupling for raw speed; Distributed uses network/loose coupling for site autonomy.

#### Archetype 3: Table Inheritance in SQL (Unit III)
- **Examiner Angles:**
  - Explain Table Inheritance in SQL with syntax and example.
  - Differentiate between Type Inheritance and Table Inheritance.
  - Write SQL queries to retrieve records from parent table including/excluding child tables.
- **Must-Know Items:**
  - Syntax: `CREATE TABLE child_table (...) INHERITS (parent_table);`.
  - Schema relationship: Child table inherits all columns + constraints of the parent table and can add specialized columns.
  - Data retrieval: Querying `parent_table` automatically returns child rows; using `ONLY parent_table` restricts to parent rows only.

#### Archetype 4: Array and Multiset Types in SQL (Unit III)
- **Examiner Angles:**
  - Explain Array and Multiset collection types in SQL with examples.
  - Write SQL syntax to create an Array type attribute.
  - Compare Array vs. Multiset.
- **Must-Know Items:**
  - **Array Type:** Ordered collection of elements with fixed/variable length; elements accessed via integer index (`phones[1]`); allows duplicates.
  - **Multiset Type:** Unordered collection of elements (`MULTISET`); no index access; allows duplicates (unlike a mathematical set).
  - Syntax: `CREATE TABLE Employee (emp_id INT, phone_numbers VARCHAR(15) ARRAY[3]);`.

#### Archetype 5: FLWOR Expressions in XQuery (Unit III)
- **Examiner Angles:**
  - What does FLWOR stand for? Explain each clause with syntax.
  - Write an XQuery FLWOR expression to extract data meeting criteria from a given XML file.
  - Demonstrate a join or nested query using FLWOR.
- **Must-Know Items:**
  - **F**or (`for $x in doc("...")//element`), **L**et (`let $y := ...`), **W**here (`where $x/price > 500`), **O**rder by (`order by $x/title`), **R**eturn (`return <result>{$x/title}</result>`).
  - Distinction: `for` binds variable to each node individually (iteration); `let` binds variable to the whole sequence.

#### Archetype 6: SQL vs. NoSQL Database (Unit IV)
- **Examiner Angles:**
  - Differentiate between SQL and NoSQL databases (6–8 points).
  - State the benefits of NoSQL over traditional RDBMS.
  - Enlist and explain the 4 types of NoSQL databases with examples.
- **Must-Know Items:**
  - Differences: Relational tables vs. Documents/Key-Values; Fixed schema vs. Dynamic/Schema-less; Vertical scaling vs. Horizontal scaling (sharding); ACID vs. BASE (CAP theorem); SQL vs. APIs.
  - 4 Types: Key-Value (Redis), Document (MongoDB), Column-Family (Cassandra), Graph (Neo4j).

#### Archetype 7: MongoDB Basic Operations & find() Function (Unit IV)
- **Examiner Angles:**
  - Explain basic operations in MongoDB Shell (`insertOne`, `insertMany`, `find`, `updateOne`, `deleteOne`).
  - Write MongoDB `find()` queries with projection to display specific fields.
  - Write queries using `$or`, `$and`, comparison operators (`$gt`, `$lt`), and `$type`.
- **Must-Know Items:**
  - Shell commands: `show dbs`, `use dbName`, `show collections`.
  - `find({criteria}, {projection})`:
    ```javascript
    db.inventory.find(
        { status: "A" },                // Filter criteria
        { item: 1, qty: 1, _id: 0 }     // Projection (1 = Show, 0 = Hide)
    );
    ```
  - `$or` syntax (array of condition objects):
    ```javascript
    db.inventory.find({
        $or: [
            { qty: { $lt: 20 } },
            { price: 50 }
        ]
    });
    ```
  - BSON data types & `$type`: `db.inventory.find({ qty: { $type: "int" } });`

#### Archetype 8: Data Warehouse Architecture (Unit V)
- **Examiner Angles:**
  - Draw and explain the 3-Tier Architecture of a Data Warehouse.
  - State Bill Inmon's 4 characteristics of a Data Warehouse.
  - Explain the functions of ETL tools (Extraction, Transformation, Loading).
  - What is a Virtual Warehouse? State its concept.
- **Must-Know Items:**
  - Diagram: Bottom Tier (Warehouse DB Server / Data Feeds) $\rightarrow$ Middle Tier (OLAP Server) $\rightarrow$ Top Tier (Front-end BI Tools / Query Tools).
  - Inmon's 4 Traits: Subject-Oriented, Integrated, Time-Variant, Non-Volatile.
  - ETL: Extraction from disparate sources; Transformation (cleansing, converting formats, removing duplicates); Loading into DW storage.
  - Virtual Warehouse: Logical view created directly over operational databases using views without physical centralized storage.

---

### 5. Untapped / Blindspot Syllabus Topics (High-Risk Future Questions)

> [!warning] ⚠️ Critical MSBTE Blindspot Alert
> The older papers (W25, S26) covered recurring patterns, but left several explicitly prescribed K-Scheme topics untested. **Units III and IV carry 36 marks combined**; skipping untested topics in these units creates huge exam risk!

| Unit | Syllabus Topic | Exam Risk Level | What You Must Prepare |
| :--- | :--- | :---: | :--- |
| **Unit I** | **Granting of Locks & Lock Table** | **Medium** | Explain the step-by-step lock-granting algorithm and draw the in-memory Lock Table structure. |
| **Unit I** | Detailed Lock-Based Protocols | **Medium** | Revise strict 2PL vs. rigorous 2PL and lock upgrade/downgrade rules. |
| **Unit II** | **Scaleup and Speedup** | 🔥 **HIGH** | Learn formulas ($S = T_1/T_p$, Scaleup $= T_1 / T_m$), linear vs. sublinear curves, and 3 bottlenecks (Startup, Interference, Skew). |
| **Unit II** | Types of Distributed DB Systems | 🔥 **HIGH** | Definitions of Homogeneous (same DBMS, schema-aware) vs. Heterogeneous (different DBMS, gateway/translation layer). |
| **Unit II** | Distributed Transaction Processing | 🔥 **HIGH** | Explain local vs. global transactions and the Two-Phase Commit (2PC) protocol with Prepare and Commit phases. |
| **Unit III** | **Object Identity (OID) in SQL** | 🔥 **HIGH** | Write SQL queries using `REF`, `SCOPE`, and dereferencing operator `->` to traverse object references. |
| **Unit III** | Structured Types in SQL (`CREATE TYPE`) | **Medium** | Syntax and table attribute definition using UDTs. |
| **Unit III** | XQuery Sorting (`order by`) | 🔥 **HIGH** | Practice writing FLWOR queries using `order by $x/name ascending/descending`. |
| **Unit III** | XQuery Built-in Functions & Types | 🔥 **HIGH** | `doc()`, `data()`, `count()`, `string()`, `distinct-values()`. |
| **Unit IV** | **NoSQL Data Modeling (Embedding vs. Referencing)** | 🔥 **HIGH** | Explain when to use Denormalized Embedded Documents (1:Few, fast reads) vs. Normalized References (1:Many, unbounded growth). |
| **Unit IV** | Specifying Keys to Return in `find()` (Projections) | 🔥 **HIGH** | Explicitly master suppression of `_id` (`{_id: 0}`) and inclusion of selective fields (`{item: 1, price: 1}`). |
| **Unit IV** | Arrays & Embedded Documents in MongoDB | **Medium** | Dot notation queries (`"address.city": "Mumbai"`) and array operator `$elemMatch`. |
| **Unit IV** | Type-Specific Querying (`$type`) | 🔥 **HIGH** | Querying documents based on BSON types (`double`, `string`, `int`, `date`, `bool`). |
| **Unit V** | **Detailed ETL Process Steps** | 🔥 **HIGH** | Step-by-step breakdown: Data Extraction $\rightarrow$ Transformation (cleaning, deduplication, standardizing) $\rightarrow$ Loading. |
| **Unit V** | Decision-Tree Classifiers | 🔥 **HIGH** | Concept of root node, internal decision nodes, leaf class nodes; splitting logic. |
| **Unit V** | Association Rules (Market Basket Analysis) | 🔥 **HIGH** | Support formula $\frac{\text{count}(A \cup B)}{N}$, Confidence formula $\frac{\text{count}(A \cup B)}{\text{count}(A)}$, and solved numerical. |
| **Unit V** | Linear Regression & Classifier Validation | **Medium** | Formula $y = a + bx$ for numerical prediction; Confusion Matrix (Accuracy, Precision, Recall). |
| **Unit V** | Redundancy and Correlation Analysis | **Medium** | Chi-square test for categorical attributes; Pearson's correlation coefficient $r$ for numeric data. |

---

### 6. Step-by-Step High-ROI Study Plan

```
┌────────────────────────────────────────────────────────┐
│ Phase 1: Guaranteed Scoring (80/20 Rule — Master Tier 1)│
└────────────────────────────────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 2: Reinforcement (Tier 2 & Common Question Types) │
└────────────────────────────────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 3: Safety Net (Untested High-Risk Blindspots)    │
└────────────────────────────────────────────────────────┘
```

#### Phase 1: Guaranteed Scoring – 80/20 Rule (Complete These First)
*Goal: Secure 40–45 marks from high-recurrence patterns.*
- [ ] **Unit IV:** SQL vs. NoSQL Comparison (6 points) + MongoDB CRUD & `find()` queries.
- [ ] **Unit III:** Table Inheritance (`INHERITS`) + Array and Multiset SQL syntax and examples.
- [ ] **Unit III:** FLWOR Expression definition + 5 clauses + sample XQuery code.
- [ ] **Unit II:** Distributed DB Benefits/Advantages/Disadvantages + Parallel vs. Distributed DB comparison.
- [ ] **Unit I:** Lock Compatibility Matrix + Two-Phase Locking (2PL) phases, Lock Point, and schedule validation.
- [ ] **Unit V:** 3-Tier Data Warehouse Architecture diagram and 4 Bill Inmon characteristics.

#### Phase 2: Reinforcement – Strengthen Coverage & Formats
*Goal: Secure another 15–20 marks across diagrams, comparisons, and query variations.*
- [ ] **Unit I:** Centralized DB architecture diagram + Transaction Server vs. Data Server 6-point comparison.
- [ ] **Unit II:** Shared Nothing vs. Shared Disk vs. Shared Memory diagrams + Throughput & Response Time.
- [ ] **Unit III:** XML Schema (XSD) structure vs. DTD + XPath vs. XQuery comparison + FLWOR Joins.
- [ ] **Unit IV:** 4 Types of NoSQL (Key-Value, Document, Column, Graph) + Structured vs. Unstructured data.
- [ ] **Unit V:** Classification (Supervised) vs. Clustering (Unsupervised) + Data Mining applications.

#### Phase 3: Safety Net – Untested Syllabus Blindspots
*Goal: Guard against unexpected paper setters and secure 70/70.*
- [ ] **Unit I:** Lock Table in-memory structure + Granting of locks mechanism.
- [ ] **Unit II:** Speedup and Scaleup definitions, formulas, and bottlenecks (Startup, Interference, Skew) + 2PC Protocol.
- [ ] **Unit III:** Object Identity (`REF`, `SCOPE`, `->`) queries + XQuery Sorting (`order by`) & Functions.
- [ ] **Unit IV:** NoSQL Data Modeling (Embedding vs. Referencing) + Projection `{_id: 0}` + `$type` queries.
- [ ] **Unit V:** ETL detailed phases + Decision Tree classifier + Association Rules Support & Confidence + Data Lakehouse.

---

### 7. Final Academic Strategy & Priority Ranking

| Priority Rank | Topic Family | Unit | Why It Ranks Here |
| :---: | :--- | :---: | :--- |
| **1** | **MongoDB CRUD & `find()` Querying** | Unit IV (18M) | Direct practical query writing; heavy mark yield. |
| **2** | **Table Inheritance, Array & Multiset in SQL** | Unit III (18M) | Tested in 2/2 papers; high-weightage unit. |
| **3** | **FLWOR Expressions & XQuery** | Unit III (18M) | Tested in 2/2 papers; recurring query writing. |
| **4** | **SQL vs. NoSQL Comparison** | Unit IV (18M) | Tested in 2/2 papers; classic 4/6-mark question. |
| **5** | **Distributed DB Benefits & Parallel vs. Distributed** | Unit II (12M) | Tested in 2/2 papers; straightforward theory & comparison. |
| **6** | **Two-Phase Locking (2PL) & Lock Compatibility** | Unit I (10M) | Tested in 2/2 papers; the backbone of Unit I concurrency. |
| **7** | **Data Warehouse 3-Tier Architecture & ETL** | Unit V (12M) | Tested in 2/2 papers; guaranteed architectural diagram. |
| **8** | **Parallel DB Architectures & Performance (Speedup/Scaleup)** | Unit II (12M) | High-risk syllabus blindspot with solid historical weight. |
| **9** | **Object Identity (`REF`/`->`) & XML Schema (XSD)** | Unit III (18M) | Untested high-yield territory in an 18-mark unit. |
| **10** | **Data Mining (Trees/Apriori) & Data Lakehouse** | Unit V (12M) | Modern syllabus additions tested in S26. |

---

### 8. My Final Academic Recommendation

> [!important] 🎯 The Golden Rules for MSBTE ADM Success
> 1. **Master Tier 1 First, Then Tier 2, Use Blindspots as Safety Net:**
>    - Secure the guaranteed 40–45 marks from Tier 1 (Table Inheritance, Array/Multiset, FLWOR, SQL vs NoSQL, 2PL, Distributed DB benefits, 3-Tier DW).
>    - Reinforce with Tier 2 diagrams and comparisons.
>    - Never leave the high-risk syllabus blindspots unread (Speedup/Scaleup bottlenecks, NoSQL data modeling, Decision Trees, Association Rules, Object Identity `REF`/`->`).
> 2. **Never Ignore Untested Topics in Units III and IV:**
>    - Together, **Units III and IV carry 36 of 70 marks (51.4%)**.
>    - The biggest mistake would be preparing only the repeated questions from Units III and IV while ignoring their untested syllabus topics. Complete syllabus coverage of these two units is essential.
> 3. **Focus on Query Writing & Diagram Accuracy:**
>    - MSBTE examiners award full marks for working query syntax (SQL DDL/DML, XQuery FLWOR, `mongosh` queries) and clearly labeled architecture diagrams with component flows.
> 4. **Patterns Over Predictions:**
>    - W25 and S26 reveal recurring examination patterns and examiner archetypes, not guaranteed future questions. Use them to allocate revision effort rationally.

---

## 🔗 Vault Navigation
- 🏛️ **Unit 1 — Database System Architecture:** [[Unit 1 - Database System Architecture]]
- ⚡ **Unit 2 — Parallel & Distributed DB:** [[Unit 2 - Parallel and Distributed Database System]]
- 📦 **Unit 3 — Object Based DB & XML:** [[Unit 3 - Object Based Database and XML]]
- 🍃 **Unit 4 — NoSQL & MongoDB:** [[Unit 4 - NoSQL and MongoDB]]
- 🧠 **Unit 5 — Data Mining & Warehousing:** [[Unit 5 - Data Mining and Warehousing]]
- 📝 **MSBTE Important Question Bank:** [[MSBTE Important Question Bank & Model Answers]]
- 🧮 **Formula & Numerical Problem Solver:** [[MSBTE Formula & Numerical Problem Solver]]
- 🍃 **MongoDB & Query Reference Manual:** [[MongoDB Commands & Practical Reference]]
- 📑 **PYQ Analysis & Master Mapping:** [[Advanced Database Management/References/PYQ/MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|PYQ Master Blueprint]]
- 📅 **End-Semester Study Schedule:** [[Schedule for W26]]
