---
title: "Unit IV: NoSQL and MongoDB"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 4
unit_name: "NoSQL & MongoDB"
weightage_marks: 18
learning_hours: 10
mapped_co: "CO4 - Manipulate data using NoSQL commands."
aliases:
  - "Unit 4"
  - "NoSQL and MongoDB"
  - "NoSQL & Mongo"
tags:
  - msbte
  - adm
  - unit4
  - semester5
  - diploma
  - nosql
  - mongodb
  - document-database
  - sql-vs-nosql
  - mongosh
  - find-queries
  - or-query
  - type-query
  - aggregation-pipeline
  - group-match-project
  - unwind
  - inventory-practical
---

# 🍃 Unit - IV NoSQL & MongoDB

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 18 Marks (Highest Theory Weightage in Course Code 315324)
> - **Learning Hours:** 10 Hours
> - **Course Outcome:** CO4 — Manipulate data using NoSQL commands.
> - **MSBTE Syllabus Topics:**
>   - **4.1 Structured versus Unstructured Data**
>   - **4.2 NoSQL database concepts:** Types of NoSQL database, NoSQL data modeling, Benefits of NoSQL, comparison between SQL and NoSQL database system
>   - **4.3 NoSQL using MongoDB:** Introduction to MongoDB Shell, Running the MongoDB shell, MongoDB client, Basic operations with MongoDB shell, Basic Data Types ,Arrays, Embedded Documents
>   - **4.4 Querying with MongoDB:** find() function, specifying which keys to return, query criteria, OR queries, Types specific query
> - **Connected Units:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 3 - Object Based Database and XML]], [[MongoDB Commands & Practical Reference]], [[MSBTE Important Question Bank & Model Answers|MSBTE Important Question Bank & Model Answers]], [[MSBTE Formula & Numerical Problem Solver|Formula & Aggregation Solver]].

> [!warning] 🎯 MSBTE Exam Blueprint (18 Marks: Highest Weightage • 10 Hrs • CO4)
> - **2-Mark Targets:** List 4 NoSQL Types with examples, RDBMS vs MongoDB terms, Projection `_id: 0` rule, `$or` and `$type` syntax, `_id: null` in `$group`, `$push` vs `$addToSet`.
> - **4-Mark Targets:** Structured vs Semi-Structured vs Unstructured Data, 4 Types of NoSQL Databases, Embedding vs Referencing, SQL Clauses vs MongoDB Aggregation mapping, `Inventory` collection queries.
> - **6-Mark Targets:** **SQL vs NoSQL (6–8 points)**; **MongoDB CRUD & `find()` Queries** (`$gt`, `$lt`, `$in`, `$or`, Projections); **Aggregation Pipeline Architecture & Stages** (`$match`, `$group`, `$project`, `$sort`, `$unwind`).

> [!tip] 🎯 MSBTE PYQ High-Yield Insights (W25 & S26 Ground Truth)
> - **Unit Weightage:** 🔥 **18 Marks out of 70 (26% of Paper)** — Joint highest weightage unit alongside Unit III!
> - **🌟 Tier 1 (Must Master | Recurrence: 2/2 Papers):**
>   - **SQL vs. NoSQL Database Systems Comparison**: Comprehensive 6–8 point difference table (Tables vs Documents, Fixed schema vs Dynamic, Vertical vs Horizontal scaling, ACID vs BASE). Tested in both W25 and S26.
>   - **MongoDB Basic Operations & `find()` Function**: CRUD commands (`insertOne`, `insertMany`, `find`, `updateOne`, `deleteOne`), comparison criteria, projections, and `$or` queries. Tested in both W25 and S26.
> - **⚡ Tier 2 (Moderate Priority | Recurrence: 1/2 Papers):**
>   - **Types & Benefits of NoSQL**: 4 Types (Key-Value, Document, Column-Family, Graph) with real examples; benefits (horizontal scaling, schema flexibility).
>   - **Structured vs. Unstructured Data**: 3-way or 2-way difference tables with concrete examples (tested in W25).
> - **🛡️ Tier 3 (Rare / Single Appearance):**
>   - **MongoDB Date and BSON Data Type Operation Output**: Tracing output in shell (`new Date()`, `ISODate()`).
> - **⚠️ Major Untapped Syllabus Blindspots (HIGH RISK Exam Targets):**
>   - **NoSQL Data Modeling (Embedding vs. Referencing) — HIGH RISK**: Explicitly listed in syllabus outcome, yet unasked in recent papers. Master when to embed (1:1, 1:Few) vs when to reference (1:N, Many:Many, 16 MB limit).
>   - **Specifying Keys to Return in `find()` (Projections) — HIGH RISK**: Field inclusion (`{name: 1}`), default suppression of `_id` (`{_id: 0}`), prohibition of mixing 1 and 0.
>   - **Type-Specific Querying (`$type`) — HIGH RISK**: Querying documents by BSON data type (string, int, date, array).
> - **🚫 Scope Guardrail (Excluded Outdated Topic):**
>   - W25 Q4(d) tested `"Welcome MSBTE".replace(...)`. Standalone JavaScript string manipulation methods are not explicitly in the course syllabus. However, **MongoDB Shell BSON/basic data types & Date operations** (`ISODate()`, `new Date()`) are strictly in scope.


---

## 4.1 Structured versus Unstructured Data

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Summer 2026 Q2(d) [4 Marks]:** *Explain the concepts of structured Vs Unstructured Data with examples.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q2(d) [4 Marks]
> **Concepts of Structured vs. Unstructured Data with Examples (4 Marks):**
> 
> *(Marking Scheme: Structured Data Concept & Examples = 2 Marks | Unstructured Data Concept & Examples = 2 Marks | Comparison Table ensures full marks)*
> 
> ---
> 
> ### Part 1: Structured Data (2 Marks)
> - **Concept & Characteristics:**
>   - **Predefined Rigid Schema:** Structured data is highly organized and conforms strictly to a predetermined data model organized into tables with rows and columns.
>   - **Atomic Data Types:** Each attribute has an explicit data type (e.g., `INT`, `VARCHAR`, `DATE`) and integrity constraints (Primary Key, Foreign Key, Not Null).
>   - **Query & Storage:** Stored in traditional **Relational Database Management Systems (RDBMS)** and queried using declarative **SQL** (Structured Query Language).
>   - **Transaction Safety:** Guarantees strict **ACID** (Atomicity, Consistency, Isolation, Durability) transaction properties.
> - **Real-World Examples:**
>   - Relational DBMS tables in **Oracle, MySQL, PostgreSQL, and MS SQL Server**.
>   - Core banking transaction ledgers, ATM balance logs, employee payroll records, airline seat reservation systems.
> 
> ---
> 
> ### Part 2: Unstructured Data (2 Marks)
> - **Concept & Characteristics:**
>   - **Absence of Predefined Schema:** Unstructured data has no predefined format, tabular rows/columns, or self-describing tags.
>   - **Enterprise Volume:** Accounts for **~70% to 80%** of all modern enterprise data generated globally.
>   - **Storage:** Cannot be stored in standard relational tables; stored in **Cloud Object Stores** (Amazon S3, Azure Blob), **Data Lakes**, or distributed file systems (**HDFS**).
>   - **Query & Retrieval:** Cannot be queried with SQL; requires specialized AI/ML techniques such as **Natural Language Processing (NLP)**, **Computer Vision**, OCR, and full-text search engines.
> - **Real-World Examples:**
>   - Multimedia files: **Digital images** (JPEG/PNG), **video recordings** (MP4, YouTube streams), **audio podcasts** (MP3).
>   - Raw text & documents: **PDF manuals**, Microsoft Word docs, scanned handwritten documents, CCTV camera feeds, customer review comments, tweets.
> 
> ---
> 
> ### Part 3: Comparison Matrix (Structured vs. Unstructured Data)
> 
> | Feature / Parameter | Structured Data | Unstructured Data |
> | :--- | :--- | :--- |
> | **1. Schema Definition** | **Predefined, rigid schema** (Schema-on-Write). | **No schema** or data model (non-tabular). |
> | **2. Storage Mechanism** | Relational Database tables (Rows & Columns). | Cloud Object Storage (AWS S3), Data Lakes, Filesystems. |
> | **3. Database Systems** | RDBMS (Oracle, MySQL, PostgreSQL, SQL Server). | Object Stores, NoSQL document/blob engines, HDFS. |
> | **4. Query Language** | Declarative **SQL** (Standard Query Language). | NLP, Machine Learning, Full-text search, OCR. |
> | **5. Schema Flexibility** | Low (requires costly `ALTER TABLE` DDL changes). | Extremely High (stores any raw binary or media format). |
> | **6. Share of Total Data**| Approximately **15% to 20%** of total data. | Dominates **70% to 80%** of total global data. |
> | **7. Transaction Support**| Strong **ACID** transactional guarantees. | No transactional ACID guarantees. |

In relational database systems (such as MySQL, Oracle, and Microsoft SQL Server), data is organized strictly into tabular structures with rows and columns. However, modern applications (social media platforms like Facebook and Instagram, streaming services like YouTube, e-commerce stores, real-time tracking, and IoT sensor networks) generate huge amounts of varied data at very high speeds. To handle these different types of data, we classify data into three main categories: Structured, Semi-Structured, and Unstructured.

### 1.1 What is Data?
**Data** is a collection of facts, values, observations, or raw figures that can be processed, interpreted, and stored by a computer system.

**Concrete Example:**
Consider information representing a polytechnic student:
- `Student Name`: Rahul Patil
- `Roll No`: 25
- `Age`: 18
- `Course`: Computer Engineering

This collection of facts forms a student record. Depending on how this information is formatted and constrained, it falls into one of three classifications.

---

### 1.2 The Three Fundamental Classifications of Data
1. **Structured Data:** Highly organized data conforming to a rigid, predefined relational schema (rows & columns). Queried using **SQL**.
   - *Examples:* RDBMS tables (MySQL, Oracle, PostgreSQL), bank ledgers, ERP inventory tables.
2. **Semi-Structured Data:** Self-describing data that uses tags, hierarchies, or key-value pairs (`JSON`, `BSON`, `XML`) without a rigid relational table schema.
   - *Examples:* MongoDB JSON/BSON documents, XML files, server log files, CSV/YAML feeds.
3. **Unstructured Data:** Raw data with no predefined data model or internal tag structure (~80% of enterprise data).
   - *Examples:* MP4 videos, JPEG images, MP3 audio, PDFs, CCTV footage, free-text social media posts.

### 1.3 Comprehensive 3-Way Comparison Table

> [!important] High-Yield MSBTE Board Exam Comparison (Topic 4.1)
> Frequently asked in MSBTE ADM exams to differentiate between Structured, Semi-Structured, and Unstructured Data.

| Structured Data | Semi-Structured Data | Unstructured Data |
| :--- | :--- | :--- |
| 1. Structure is fixed and rigid. | 1. Structure is flexible and self-describing. | 1. Structure is completely absent / non-tabular. |
| 2. Stored in relational tables (Rows & Columns). | 2. Stored as key-value pairs, JSON, BSON, or XML trees. | 2. Stored as raw text, images, audio, video files, or PDFs. |
| 3. **Predefined schema** (tables and rules must be created first). | 3. **Flexible schema** (labels and keys are kept inside each record). | 3. **No schema** (raw files without tables or tags). |
| 4. Stored in Relational DBMS (Oracle, MySQL, SQL Server). | 4. Stored in NoSQL Document DBs (MongoDB, CouchDB) or XML DBs. | 4. Stored in Object Storage (AWS S3), Data Lakes, File Systems, or HDFS. |
| 5. Very easy to query via declarative **SQL**. | 5. Queried via NoSQL APIs (`find()`), XPath, or XQuery. | 5. Difficult to query; requires NLP, ML, or full-text search indexing. |
| 6. Low schema flexibility (changing columns requires altering the whole table). | 6. High schema flexibility (fields can be added per document on the fly). | 6. Very high flexibility (can store any file format directly). |

---

### 1.4 Structured vs. Unstructured Data: 2-Way Board Comparison

> [!tip] 4-Mark Short-Form Board Answer
> If the exam specifically asks for a 2-way comparison between **Structured** and **Unstructured** data (Topic 4.1), provide this focused 6-point matrix:

| Structured Data | Unstructured Data |
| :--- | :--- |
| 1. Uses a relational model with rigid tables, rows, and columns. | 1. Has no tabular model; stored as raw files, media, or text. |
| 2. Enforces a predefined Schema-on-Write with DBMS constraints. | 2. Schema-less or Schema-on-Read with no structural constraints. |
| 3. Queried using standardized Structured Query Language (**SQL**). | 3. Queried using NoSQL query APIs, full-text search, or map-reduce scripts. |
| 4. Scales via Vertical Scaling (Scale-Up: larger CPU, RAM, expensive servers). | 4. Scales via Horizontal Scaling (Scale-Out: clusters of commodity hardware). |
| 5. Easily indexed with B-Trees, filtered, and joined. | 5. Difficult to search directly; requires text search, AI processing, or tags. |
| 6. Examples: Relational student tables, bank account records, payroll. | 6. Examples: Social media videos, voice recordings, scanned PDF reports. |

---

## 4.2 NoSQL database concepts: Types of NoSQL database, NoSQL data modeling, Benefits of NoSQL, comparison between SQL and NoSQL database system

### 4.2.1 NoSQL Database Concepts & Benefits

> [!note] 🎯 MSBTE PYQ Reference — High Yield Target
> - **Winter 2025 Q1(d) [2 Marks]:** *Write any four benefits of NoSQL.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q1(d) [2 Marks]
> **Four Benefits of NoSQL Databases (2 Marks):**
> 
> *Write any four benefits (0.5 Mark each):*
> 1. **High Scalability (Scale-Out):** Easily scales horizontally across clusters of commodity hardware using automated sharding.
> 2. **Flexible & Dynamic Schema:** Handles unstructured, semi-structured, and rapidly evolving data without rigid DDL table constraints.
> 3. **High Performance & Low Latency:** Optimized for high-speed read/write operations, in-memory caching, and document indexing.
> 4. **Cost-Effective:** Most leading NoSQL databases are open-source and run on standard commodity servers without expensive licenses.
> 5. *(Extra Backup Point)* **High Availability:** Built-in automatic replica sets and fault tolerance ensure continuous uptime.

### 2.1 What is NoSQL?
**NoSQL** stands for **"Not Only SQL"**. It refers to non-relational database systems that do not store data in traditional tables with fixed rows and columns. NoSQL databases were developed to solve the rigid schema limits, slow scaling, and high hardware costs of traditional relational databases (RDBMS) when handling huge volumes of modern web and enterprise data.

NoSQL databases are engineered natively to support:
- **Large Volumes of Data (Big Data):** Massive datasets that exceed the storage capacity of single enterprise servers.
- **High-Speed Operations:** Low-latency reads and writes required by real-time applications.
- **Distributed Architectures:** Multi-node clusters spanning geographic regions.
- **Flexible Data Structures:** Schemas that adapt dynamically to evolving application requirements.
- **Rapid Application Development:** Fast deployment without database migration downtime.

**Prominent NoSQL Databases:** **MongoDB** (Document), **Cassandra** (Column-Family), **Redis** (Key-Value), **Neo4j** (Graph), CouchDB, Amazon DynamoDB, HBase.

---

### 2.2 Five Foundational Architectural Features of NoSQL

1. **Horizontal Scalability (Scale-Out):**
   - Spreads data and processing workload across multiple standard, affordable computers (nodes).
   - You can easily expand capacity by adding more normal computers to the group instead of buying one extremely expensive super-server.
2. **Distributed Data Storage:**
   - Data is stored and coordinated across multiple connected machines working together.
   - This improves read/write speed and prevents any single machine from getting overwhelmed.
3. **Multiple Data Models:**
   - Provides different models to store data (Document, Key-Value, Column-Family, and Graph), so developers can pick the exact right model for their application needs.
4. **High Availability (Always Running):**
   - Keeps backup copies of data across multiple servers (called replicas).
   - If the main server crashes, a backup server automatically takes over instantly, giving users zero downtime.
5. **Fault Tolerance:**
   - The system keeps running normally even when individual computers fail physically.
   - User requests are immediately directed to backup copies without losing any data.

---

### 2.3 Seven Key Benefits of NoSQL Databases

1. **Flexible / Dynamic Schema:** Documents in the same collection can contain different fields. Attributes can be added or updated without executing `ALTER TABLE` statements.
2. **Horizontal Scalability:** Clusters scale out smoothly across standard computers using sharding.
3. **High Performance & Speed:** Very fast read and write operations; fetching a document gets all nested data in a single read without slow joins.
4. **Handles Massive Big Data:** Built natively to ingest high-velocity data generated by social media, web clickstreams, and IoT sensors.
5. **Flexible Data Model:** Easily stores nested sub-documents, arrays (lists), and flexible records with varying fields.
6. **Distributed Architecture:** Native multi-datacenter replication, auto-partitioning, and global distribution.
7. **Suitable for Rapid Development:** Application developers can modify data objects directly in code without waiting for database schema migration windows.

---

### 2.4 Real-World Applications of NoSQL

- **Content Management Systems (CMS):** Stores and retrieves blog posts, articles, multimedia catalogs, and variable user comments without rigid relational tables.
- **Internet of Things (IoT):** Manages high-frequency time-series telemetry streams from thousands of connected sensors and smart devices.
- **Caching and Session Management:** Provides sub-millisecond in-memory lookups for user authentication tokens, active shopping carts, and leaderboard rankings.
- **Big Data Analytics & Real-Time Dashboards:** Aggregates and analyzes high-velocity clickstream logs, e-commerce transactions, and recommendation data.

---

### 4.2.2 Four Major Types of NoSQL Databases

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Summer 2026 Q1(d) [2 Marks]:** *List any two types of NoSQL Databases.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(d) [2 Marks]
> **Types of NoSQL Databases with Examples (2 Marks):**
> 
> *List any two types with an example each (1 Mark each):*
> 1. **Document Store:** Stores semi-structured data as JSON/BSON documents. *Example:* **MongoDB**, CouchDB.
> 2. **Key-Value Store:** Stores data as unique keys mapped to values. *Example:* **Redis**, Amazon DynamoDB.
> 3. **Column-Oriented (Wide-Column) Store:** Stores data tables in flexible column families rather than rows. *Example:* **Apache Cassandra**, HBase.
> 4. **Graph Database:** Stores data entities as nodes and relationships as edges. *Example:* **Neo4j**, Amazon Neptune.

NoSQL database systems are divided into four primary categories based on their underlying data storage model:

### 3.1 Key-Value Databases
- **Concept:** The simplest NoSQL data architecture. Data is stored as a collection of unique **Keys** paired with corresponding **Values**.
- **Data Structure:**
  $$\text{Key} \longrightarrow \text{Value}$$
  - Example: `101 -> "Amit"`, `102 -> "Priya"`, `"user101" -> { "name": "Amit", "role": "admin" }`
- **Query Mechanism:** Extremely fast lookups by key: `get(key)`, `put(key, value)`, `delete(key)`.
- **Representative Systems:** Redis, Amazon DynamoDB, Riak, Memcached.
- **Applications:** User session tokens, shopping cart management, real-time leaderboard caching, user preference storage.

---

### 3.2 Document-Oriented Databases
- **Concept:** Stores semi-structured, self-describing **Documents**. Each document stores its own field names, data values, nested sub-documents, and lists (arrays).
- **Formats Used:** JSON (JavaScript Object Notation), BSON (Binary JSON), and XML.
- **Working:** Documents are grouped into **Collections** (the equivalent of relational tables). Unlike relational tables, documents within the same collection do not require identical fields.
- **Example Document:**
  ```json
  {
    "rollNo": 101,
    "name": "Amit",
    "age": 18,
    "course": "Computer"
  }
  ```
- **Representative Systems:** **MongoDB**, Apache CouchDB, Couchbase.
- **Applications:** Content management systems, e-commerce catalogs, mobile application backends, customer profiles.

---

### 3.3 Column-Family (Wide-Column) Databases
- **Concept:** Data is organized into dynamic **Column Families** (flexible groups of columns) rather than standard table rows.
- **Working:** Each row has a unique row key, but different rows within the same column family can contain completely different sets of columns. Instead of storing data row-by-row, it groups columns together on disk. This makes saving data very fast and allows speedy calculations across millions of rows.
- **Representative Systems:** Apache Cassandra, HBase, Google Bigtable, ScyllaDB.
- **Applications:** Time-series telemetry, financial transaction logging, IoT sensor data ingestion, large-scale web analytics.

---

### 3.4 Graph Databases
- **Concept:** Designed around graph theory, representing entities and their interconnections explicitly using:
  - **Nodes (Vertices):** Represent entities (e.g., Person, Product, Place).
  - **Relationships (Edges):** Directed connections between nodes with defined semantic types.
  - **Properties:** Key-value attributes associated with nodes or relationships.
- **Visual Example (Social Network Graph):** `Amit --[FRIEND_OF]--> Rahul --[FOLLOWS]--> Priya`
  - `Amit`, `Rahul`, `Priya` = **Nodes**
  - `FRIEND_OF`, `FOLLOWS` = **Relationships**
- **Query Mechanism:** Follows pointer connections directly between related items at high speed, completely eliminating slow relational joins.
- **Representative Systems:** Neo4j, Amazon Neptune, ArangoDB.
- **Applications:** Social networking connections (friends, followers), fraud detection, recommendation algorithms, supply chain mapping.

---

### 3.5 Summary Comparison Matrix of the Four NoSQL Types

| Key-Value Store | Document Database | Column-Family Store | Graph Database |
| :--- | :--- | :--- | :--- |
| 1. Data model: Key $\rightarrow$ Value. | 1. Data model: Key $\rightarrow$ Document (JSON/BSON). | 1. Data model: Row Key $\rightarrow$ Dynamic Columns. | 1. Data model: Nodes + Edges + Properties. |
| 2. Schema-less (stores raw opaque values). | 2. Flexible, self-describing document schema. | 2. Semi-structured, dynamic column schema. | 2. Graph schema (vertices and edges). |
| 3. Queried via hash key lookup (`get/set`). | 3. Queried via rich document queries (`find`). | 3. Queried via row key and column qualifiers. | 3. Queried via graph traversal (Cypher). |
| 4. Primary strength is sub-millisecond lookup. | 4. Primary strength is developer agility & nesting. | 4. Primary strength is massive write throughput. | 4. Primary strength is deep relationship traversal. |
| 5. Weakness: complex queries are impossible. | 5. Weakness: large document size overhead. | 5. Weakness: complex setup & modeling. | 5. Weakness: difficult to shard across nodes. |
| 6. Examples: Redis, DynamoDB. | 6. Examples: **MongoDB**, CouchDB. | 6. Examples: Apache Cassandra, HBase. | 6. Examples: Neo4j, Amazon Neptune. |

---

### 4.2.3 NoSQL Data Modeling: Embedding vs. Referencing

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (NoSQL Data Modeling — HIGH RISK Exam Target)
> - **Examiner Angles:** Explain NoSQL Data Modeling concepts; compare Embedded vs Referenced data models (Denormalization vs Normalization); explain when to embed vs when to reference; state the MongoDB 16 MB document size limit rule (4 Marks).
> - **Must-Know Items:** **Embedded Model (Denormalization)**: 1:1 and 1:Few bounded relations, zero joins, fast single read, 16 MB limit; **Referenced Model (Normalization)**: 1:Many unbounded relations, separate collections, linked via `_id` pointers, requires `$lookup`.

### 4.1 What is NoSQL Data Modeling?
**NoSQL Data Modeling** is the process of designing the database structure around the application's specific **query access patterns** rather than normalizing data across multiple relational tables connected by joins.

#### Foundational Principles of NoSQL Modeling:
1. **Query-First Design:** First determine what data the application needs to read and write most frequently, then structure the storage documents to satisfy those exact queries in the fewest operations.
2. **Denormalization:** Store related data together inside the same document, accepting controlled data duplication in exchange for high-speed single-read performance.
3. **Embedding vs. Referencing:** Choose whether to nest child objects directly inside the parent document (Embedding) or keep them in separate collections linked by ID pointers (Referencing).

---

### 4.2 Embedded Data Model (Denormalization)
Stores related sub-data directly **inside a single parent document** as nested sub-documents (`{}`) or arrays (`[]`). Best for **1:1** and **bounded 1:Few** relationships read together.
```json
{
    "_id": 101,
    "name": "Rahul Patil",
    "branch": "CO",
    "address": {
        "street": "MG Road",
        "city": "Pune",
        "pin": "411001"
    }
}
```
- **Advantages:** Single-query retrieval (**zero joins**), high read speed, atomic single-document updates.
- **Disadvantages:** Data duplication if shared across documents; subject to MongoDB **16 MB document limit**.

### 4.3 Referenced Data Model (Normalization)
Stores related entities in **separate collections** and links them using document `_id` references (foreign-key style). Best for **1:Many (unbounded)** and **Many:Many** relationships.
```json
// departments collection:
{
    "_id": "D10",
    "deptName": "Computer Engg"
}

// students collection:
{
    "_id": 101,
    "name": "Rahul Patil",
    "dept_id": "D10"
}
```
- **Advantages:** Zero data duplication, avoids 16 MB document growth limit, independent updates.
- **Disadvantages:** Requires two queries or a **`$lookup` aggregation stage** to join data.

### 4.4 Embedding vs. Referencing Comparison Matrix

| Embedded Data Model (Denormalization) | Referenced Data Model (Normalization) |
| :--- | :--- |
| 1. Related data is stored as **sub-documents inside the parent**. | 1. Related data is stored as **separate documents in distinct collections**. |
| 2. Best suited for **One-to-One ($1:1$) and One-to-Few ($1:\text{Few}$)**. | 2. Best suited for **One-to-Many ($1:N$) and Many-to-Many ($M:N$)**. |
| 3. **Blazing fast read speed; single disk read**. | 3. Slower read speed; requires multiple reads or `$lookup`. |
| 4. Can lead to potential data duplication across documents. | 4. **Zero data duplication; normalized**. |
| 5. Entire document must fit within the **16 MB BSON document limit**. | 5. **Unlimited growth**; child documents live separately. |
| 6. **Never requires joins** to fetch nested child data. | 6. Uses the **`$lookup` aggregation pipeline stage** for joins. |

---

### 4.2.4 SQL (Relational) vs. NoSQL (MongoDB) Comparison

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q4(d) [4 Marks]:** *Compare SQL and NO SQL Databases. (Any four points)*
> - **Winter 2025 Q3(b) [4 Marks]:** *Compare between SQL and NoSQL database system. (Any four points)*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q4(d) / Winter 2025 Q3(b) [4 Marks]
> **Difference between SQL and NoSQL Databases (4 Marks):**
> 
> *Write any 4 to 6 points in the exam:*
> 
> | SQL (Relational Database) | NoSQL (Non-Relational Database) |
> | :--- | :--- |
> | 1. **Relational Model:** Data organized in tables with fixed rows and columns. | 1. **Non-Relational Model:** Document, Key-Value, Columnar, or Graph models. |
> | 2. **Predefined, rigid schema** created using DDL statements. | 2. **Dynamic / Flexible schema** (schema-less / self-describing). |
> | 3. **Vertically Scalable** (scale-up: adding faster CPU/RAM to a single server). | 3. **Horizontally Scalable** (scale-out: sharding across commodity servers). |
> | 4. Enforces strict **ACID** properties (Atomicity, Consistency, Isolation, Durability). | 4. Follows **BASE** properties (Basically Available, Soft-state, Eventual consistency). |
> | 5. Fully supports and optimizes complex **`JOIN`** operations. | 5. Discourages joins; uses embedded documents or application-level joins. |
> | 6. Standardized Structured Query Language (**SQL**). | 6. Database-specific query API (e.g., MongoDB Query Language / MQL). |
> | 7. Best for Online Banking, Accounting, ERP, highly consistent transactional apps. | 7. Best for Big Data, real-time social feeds, IoT sensor logs, mobile apps. |
> | 8. Products: Oracle, MySQL, PostgreSQL, Microsoft SQL Server. | 8. Products: MongoDB, Redis, Apache Cassandra, Neo4j. |

### 5.1 SQL (Relational) vs. NoSQL (MongoDB) Comparison Table

| SQL Database (Relational / RDBMS) | NoSQL Database (MongoDB / Document) |
| :--- | :--- |
| 1. Stores data in structured two-dimensional **Tables** (rows and columns). | 1. Stores data in flexible **Collections of JSON/BSON Documents**, Key-Value pairs, Wide-Columns, or Graphs. |
| 2. **Rigid, predefined static schema** (`CREATE TABLE`); schema modifications are costly. | 2. **Dynamic, schema-less structure**; documents in the same collection can hold different fields. |
| 3. Normalized across multiple tables and reassembled via **expensive `JOIN` operations**. | 3. Denormalized via **Embedded Documents and arrays** (or linked via `$lookup` references). |
| 4. Declarative **Structured Query Language (SQL)** (`SELECT ... FROM ... WHERE`). | 4. Object-oriented **MongoDB Query API (MQL)** (`db.col.find()`, `db.col.aggregate()`). |
| 5. **Vertical Scaling (Scale-Up)** by adding more CPU/RAM to a single server. | 5. **Horizontal Scaling (Scale-Out)** via automatic **Sharding** across commodity clusters. |
| 6. Enforces strict **ACID** properties (Atomicity, Consistency, Isolation, Durability). | 6. Follows **BASE** (Basically Available, Soft-state, Eventual consistency). |
| 7. Complex multi-row transactions (Banking, ERP, Accounting). **Examples:** Oracle, MySQL, PostgreSQL. | 7. High-velocity Big Data, real-time analytics, IoT, catalogs. **Examples:** **MongoDB**, Cassandra, Redis. |


### 5.2 Relational vs. MongoDB Terminology Mapping

| Relational (SQL) Term | MongoDB Equivalent Term | Practical Meaning |
| :--- | :--- | :--- |
| **Database** | **Database** | Container of application data. |
| **Table** | **Collection** | Grouping of related records. |
| **Row / Tuple / Record** | **Document** | Single self-contained data object (BSON). |
| **Column / Attribute** | **Field / Key** | Key-value attribute within a document. |
| **Primary Key** | **`_id` Field (ObjectId)** | Unique indexed document identifier. |
| **SQL Query (`SELECT`)** | **MongoDB Query (`find`)** | Read retrieval operation. |

---

## 4.3 NoSQL using MongoDB: Introduction to MongoDB Shell, Running the MongoDB shell, MongoDB client, Basic operations with MongoDB shell, Basic Data Types ,Arrays, Embedded Documents

### 6.1 Introduction to MongoDB and MongoDB Shell (mongosh)
MongoDB is a popular open-source, high-performance NoSQL database that stores data as JSON-like documents. Internally, MongoDB saves documents in a format called **BSON (Binary JSON)**. BSON is a fast, compact binary version of JSON that supports additional data types (such as Date and raw binary data) and allows quick searching.

The **MongoDB Shell (`mongosh`)** is an interactive command-line tool (terminal) used to connect to MongoDB, insert records, run queries, and manage the database server.

---

### 6.2 MongoDB Client-Server Architecture

![MongoDB Client-Server Architecture](assets/mongodb_client_server_architecture.png)
*Figure 4.2: MongoDB Client-Server Architecture (Client Layer, TCP/IP Port 27017, and mongod Server Daemon)*

- **`mongod` (Database Server Daemon):** Core background server process managing data requests, indexing, concurrency, and disk storage on default port **`27017`**.
- **`mongosh` (MongoDB Shell):** Interactive JavaScript CLI client used to run administrative commands, CRUD queries, and aggregation pipelines.
- **WiredTiger Storage Engine:** Default storage engine providing document-level concurrency locks, compression, and write-ahead journaling.

### 6.3 Running the MongoDB Shell

> [!important] 🎯 MSBTE PYQ Reference — Shell JavaScript Execution
> - **Winter 2025 Q4(d) [4 Marks]:** *Write output for the following executed on MongoDB shell:*
>   1. `> New Date("2025/7/8");`
>   2. `> "Welcome MSBTE".replace("MSBTE", "MongoDB");`

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q4(d) [4 Marks]
> **MongoDB Shell Command Output Execution (4 Marks):**
> 
> **1. Command i: `> New date ("2025/7/8");` (2 Marks):**
> - **Explanation:** In the MongoDB shell (`mongosh`), dates are created using the JavaScript constructor `new Date(...)` (case-sensitive).
> - **Execution Output:**
>   ```javascript
>   ISODate("2025-07-08T00:00:00.000Z")
>   ```
> - *Note:* Returns an ISODate object set to July 8, 2025 UTC.
> 
> **2. Command ii: `> "Welcome MSBTE".replace("MSBTE", "MongoDB");` (2 Marks):**
> - **Explanation:** The string method `.replace(searchValue, newValue)` searches for the specified substring and replaces it with the new value.
> - **Execution Output:**
>   ```javascript
>   "Welcome MongoDB"
>   ```
> 
> **3. Relational vs MongoDB Terminology Mapping (Extra Safety Points):**
> 
> | Relational Database (RDBMS) | MongoDB Equivalent | Brief Role |
> | :--- | :--- | :--- |
> | **Database** | **Database** | Container for collections / tables |
> | **Table** | **Collection** | Group of related BSON documents |
> | **Row / Record** | **Document** | Single BSON data record |
> | **Column** | **Field** | Key-value pair inside document |
> | **Primary Key** | **`_id` Field** | Unique 12-byte ObjectId |
> | **Table Join** | **Embedded Document / `$lookup`** | Linking or embedding records |

1. Ensure the MongoDB server service (`mongod`) is running on your machine.
2. Open Command Prompt or PowerShell in Windows.
3. Type `mongosh` and press Enter:
   ```bash
   mongosh
   ```
4. Output will display connection details:
   ```text
   Connecting to: mongodb://127.0.0.1:27017/
   Using MongoDB: 7.0.x
   Using Mongosh: 2.x.x
   test>
   ```
5. The prompt `test>` indicates that you are connected and currently in the default database named `test`.

---

### 6.4 Step-by-Step Practical Operations on CollegeDB

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q4(e) [4 Marks]:** *Write a MongoDB query to insert multiple records into a collection and display them using the find() function.*
> - **Summer 2026 Q5(c) [6 Marks]:** *Explain the basic operation performed in MongoDB Shell with Syntax and example.*
> - **Winter 2025 Q2(c) [4 Marks]:** *Explain with example basic operations of MongoDB.*
> - **Winter 2025 Q3(c) [4 Marks]:** *Explain any two basic operations with MongoDB shell.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q4(e) [4 Marks]
> **MongoDB Insert Operations (`insertOne()`, `insertMany()`) and `.pretty()` (4 Marks):**
> 
> **1. `insertOne()` Method (1.5 Marks):**
> - Inserts a **single document** into the collection.
> - **Syntax:** `db.collection.insertOne({ <field1>: <val1>, ... })`
> - **Example:**
>   ```javascript
>   db.students.insertOne({
>       roll_no: 101,
>       name: "Aryan",
>       branch: "CO"
>   });
>   ```
> 
> **2. `insertMany()` Method (1.5 Marks):**
> - Inserts an **array of multiple documents** in a single network operation.
> - **Syntax:** `db.collection.insertMany([ { <doc1> }, { <doc2> } ])`
> - **Example:**
>   ```javascript
>   db.students.insertMany([
>       {
>           roll_no: 102,
>           name: "Pooja",
>           branch: "IT"
>       },
>       {
>           roll_no: 103,
>           name: "Rohan",
>           branch: "AIML"
>       }
>   ]);
>   ```
> 
> **3. Purpose of `.pretty()` (1 Mark):**
> - In mongosh, `.pretty()` displays query results formatted with proper indentation and line breaks, making JSON documents easy for humans to read.
> - **Example:**
>   ```javascript
>   db.students.find().pretty();
>   ```
> 
> **4. Extra Backup Points:**
> - If `_id` is not supplied, MongoDB automatically creates an `ObjectId("...")` for each document.
> - `insertMany(docs, { ordered: false })` allows valid documents to insert even if some fail due to duplicate key errors.

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q5(c) [6M] / Winter 2025 Q2(c) & Q3(c) [4M]
> **CRUD Operations in MongoDB with Syntax & Examples (4M / 6M):**
> 
> **1. Create (Insert) Operation:**
> - **Syntax:** `db.collection.insertOne({ ... })` / `insertMany([ ... ])`
> - **Example:**
>   ```javascript
>   db.student.insertOne({
>       roll_no: 1,
>       name: "Raj",
>       dept: "CO",
>       marks: 82
>   });
>   ```
> 
> **2. Read (Query) Operation:**
> - **Syntax:** `db.collection.find({ criteria })` / `findOne({ criteria })`
> - **Example:**
>   ```javascript
>   // Find all students in CO department with marks >= 80
>   db.student.find({
>       dept: "CO",
>       marks: { $gte: 80 }
>   }).pretty();
>   ```
> 
> **3. Update (Modify) Operation:**
> - **Syntax:** `db.collection.updateOne({ filter }, { $set: { update_fields } })`
> - **Example:**
>   ```javascript
>   // Update marks of roll_no 1 to 90
>   db.student.updateOne(
>       { roll_no: 1 },
>       {
>           $set: { marks: 90 }
>       }
>   );
> 
>   // Increment all CO students marks by 5
>   db.student.updateMany(
>       { dept: "CO" },
>       {
>           $inc: { marks: 5 }
>       }
>   );
>   ```
> 
> **4. Delete (Remove) Operation:**
> - **Syntax:** `db.collection.deleteOne({ filter })` / `deleteMany({ filter })`
> - **Example:**
>   ```javascript
>   // Delete student with roll_no 1
>   db.student.deleteOne({
>       roll_no: 1
>   });
> 
>   // Delete all failing students
>   db.student.deleteMany({
>       marks: { $lt: 40 }
>   });
>   ```
> 
> **5. Extra Backup Points (Safety Buffer):**
> - `$unset` operator removes a specific field: `db.student.updateOne({ roll_no: 1 }, { $unset: { temp_note: "" } })`
> - `upsert: true` option: Inserts a new document if no matching record is found during an update.

```javascript
// 1. Create / Switch to Database & Collection
use CollegeDB
db.createCollection("students")

// 2. CREATE: Insert Single Document
db.students.insertOne({
    rollNo: 101,
    name: "Amit",
    branch: "CO",
    marks: 85
})

// 3. CREATE: Insert Multiple Documents
db.students.insertMany([
    {
        rollNo: 102,
        name: "Priya",
        branch: "IT",
        marks: 92
    },
    {
        rollNo: 103,
        name: "Rahul",
        branch: "CO",
        marks: 76
    }
])

// 4. READ: Fetch All Documents
db.students.find()

// 5. READ: Filter by Criteria (branch = "CO")
db.students.find({
    branch: "CO"
})

// 6. UPDATE: Modify marks of rollNo 101 using $set
db.students.updateOne(
    { rollNo: 101 },        // filter: which document
    { $set: { marks: 89 } } // update: what to change
)

// 7. DELETE: Remove Document with rollNo 103
db.students.deleteOne({
    rollNo: 103
})
```

### 6.5 CRUD Operations Summary Table

> [!important] High-Yield Board Exam Table (Topic 4.3: CRUD Operations)

| CRUD Operation | MongoDB Method | Purpose |
| :--- | :--- | :--- |
| **Create** | `insertOne()`, `insertMany()` | Inserts a single document or an array of documents. |
| **Read** | `find()`, `findOne()` | Queries and retrieves matching documents. |
| **Update** | `updateOne()`, `updateMany()` | Modifies existing documents using atomic operators like `$set`. |
| **Delete** | `deleteOne()`, `deleteMany()` | Removes matching documents from the collection. |

---

### 6.6 Basic MongoDB Data Types (BSON Types) & Arrays

> [!warning] ⚠️ MSBTE Syllabus Blindspot (Basic Data Types & Arrays in MongoDB — Medium Risk Exam Target)
> - **Examiner Angles:** List basic data types supported in MongoDB; explain how arrays and dates are stored; evaluate shell operations on basic types (2–4 Marks).
> - **Must-Know Items:** BSON types (String, Int32, Double, Boolean, Date `ISODate`, Array, Embedded Document, ObjectId, Null); `$type` numerical and string aliases; zero-indexing of arrays.

MongoDB stores data as BSON, supporting a rich set of data types:

| BSON Type | Description | Practical Example |
| :--- | :--- | :--- |
| **String** | UTF-8 encoded text characters. | `{ name: "Amit" }` |
| **Integer** | 32-bit signed integer. | `{ age: 18 }` |
| **Double** | 64-bit floating point number. | `{ percentage: 85.50 }` |
| **Boolean** | Logical `true` or `false`. | `{ passed: true }` |
| **Array** | Ordered list of values or sub-documents. | `{ skills: ["C", "Java", "Python"] }` |
| **Embedded Document**| Nested child document inside a field. | `{ address: { city: "Pune", state: "MH" } }` |
| **Date** | 64-bit UNIX epoch timestamp. | `{ admissionDate: ISODate("2026-07-15") }` |
| **ObjectId** | 12-byte unique identifier generated for `_id`. | `{ _id: ObjectId("6508f7b... ") }` |
| **Null** | Represents a null or missing value. | `{ middleName: null }` |

---

### 6.7 Arrays in MongoDB
An array stores multiple values or documents inside a single field.

1. **Array of Strings:**
   ```javascript
   { name: "Amit", skills: ["C", "C++", "Java", "Python"] }
   ```
2. **Array of Numbers:**
   ```javascript
   { name: "Priya", marks: [75, 82, 90, 88] }
   ```
3. **Array of Embedded Documents:**
   ```javascript
   {
       name: "Amit",
       subjects: [
           { name: "DBMS", marks: 85 },
           { name: "OS", marks: 78 }
       ]
   }
   ```

---

### 6.8 Embedded Documents & Dot Notation

> [!warning] ⚠️ MSBTE Syllabus Blindspot (Embedded Documents & Dot Notation — Medium Risk Exam Target)
> - **Examiner Angles:** Explain embedded documents in MongoDB with an example; explain how to query fields inside embedded documents using dot notation (2–4 Marks).
> - **Must-Know Items:** Nested objects (`{ address: { city: "Pune" } }`); single atomic read without joins; Dot notation in quotes (`"address.city": "Pune"`).

An embedded document is a document nested inside another parent document.

```javascript
{
    name: "Amit",
    age: 18,
    address: {
        city: "Pune",
        state: "Maharashtra",
        pincode: 411001
    }
}
```

#### Four Key Advantages of Embedded Documents:
1. **Related Data Stored Together:** All related attributes are located in a contiguous memory block.
2. **Simple and Fast Retrieval:** Fetching a student retrieves their address in a single operation.
3. **Reduces Need for Joins:** Completely avoids foreign keys and join operations.
4. **Natural Hierarchical Representation:** Directly models real-world entities that have component parts.

#### Dot Notation for Querying Embedded Documents:
To access fields inside embedded documents or arrays, use **Dot Notation** enclosed in quotes:
```javascript
// Find students living in the city of Pune:
db.students.find({
    "address.city": "Pune"
});
```

---

## 4.4 Querying with MongoDB: find() function, specifying which keys to return, query criteria, OR queries, Types specific query

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Examiner Angles:** Explain basic operations of MongoDB Shell; write a query using `find()` to retrieve documents satisfying criteria; display records with specific fields; write OR queries using `$or`; insert multiple documents and display them (4–6 Marks).
> - **Must-Know Items:** `find({criteria}, {projection})`; Comparison operators (`$gt`, `$lt`, `$in`); `$or: [{cond1}, {cond2}]`; Projection: suppression of `_id: 0` and inclusion: `1`.

### 7.1 Syntax of find() and findOne()
$$\text{db.collection.find}(\langle \text{**Query Criteria**} \rangle, \langle \text{**Projection**} \rangle)$$

1. **`db.collection.find()`:** Returns a cursor pointing to all matching documents in the collection.
2. **`db.collection.find({ condition })`:** Filters documents matching the condition.
3. **`db.collection.findOne({ condition })`:** Returns only the first matching document directly as a BSON object.

```javascript
// Retrieve all documents:
db.students.find()

// Retrieve students aged 18:
db.students.find({
    age: 18
})

// Retrieve student with rollNo 101:
db.students.findOne({
    rollNo: 101
})
```

---

### 7.2 Projections: Specifying Which Keys to Return

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (Specifying Keys to Return / Projections — HIGH RISK Exam Target)
> - **Examiner Angles:** Write a MongoDB `find()` query to display only name and marks of students while suppressing the `_id` field; explain projection syntax.
> - **Must-Know Items:** `{ name: 1, marks: 1, _id: 0 }`; Rule: cannot mix inclusion (`1`) and exclusion (`0`) except for `_id`.

By default, `find()` returns all keys of matching documents. **Projection** allows you to specify exactly which fields to include or exclude:
- **`fieldName: 1` $\implies$ Include** field in output.
- **`fieldName: 0` $\implies$ Exclude** field from output.
- **`_id: 0` $\implies$ Suppress** the default `_id` field.

```javascript
// Inclusion: Return ONLY name and age (and default _id):
db.students.find(
    {},                  // filter: all documents
    { name: 1, age: 1 }  // projection: include only name, age
)


// Exclusion: Return all fields EXCEPT age:
db.students.find(
    {},
    { age: 0 }           // projection: exclude age
)

// Clean Output: Return ONLY name and marks, suppressing _id:
db.students.find(
    {},
    {
        name: 1,
        marks: 1,
        _id: 0           // suppress default _id
    }
)
```

> [!warning] Strict MSBTE Projection Restriction Rule
> In MongoDB projections, you **cannot arbitrarily mix inclusion (`1`) and exclusion (`0`) in the same projection object**, except for the `_id` field.
> - `Valid:` `{ name: 1, marks: 1, _id: 0 }` (Inclusion list with `_id` suppressed).
> - `Invalid:` `{ name: 1, age: 0 }` (Throws a projection specification error).

---

### 7.3 Query Criteria: Comparison Operators

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Summer 2026 Q3(b) [4 Marks]:** *Write a MongoDB query using find() function with query Criteria.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q3(b) [4 Marks]
> **Write a MongoDB query using `find()` function with query Criteria (4 Marks):**
> 
> **1. General Syntax of `find()` with Criteria (1 Mark):**
> The `find()` method queries documents from a collection that match specified filter criteria:
> ```javascript
> db.collection.find(
>     { <field>: { <operator>: <value> } },
>     { <field1>: 1, <field2>: 1, _id: 0 }
> ).pretty();
> ```
> 
> **2. Comparison Query Criteria (1.5 Marks):**
> Used to compare document field values against specified target values:
> - **Greater Than or Equal to (`$gte`):**
>   ```javascript
>   // Find employees with salary greater than or equal to 50000:
>   db.emp.find({
>       salary: {
>           $gte: 50000
>       }
>   }).pretty();
>   ```
> - **Matches Any Value in Array (`$in`):**
>   ```javascript
>   // Find employees located in Pune, Mumbai, or Nagpur:
>   db.emp.find({
>       city: {
>           $in: ["Pune", "Mumbai", "Nagpur"]
>       }
>   }).pretty();
>   ```
> - **Not Equal to (`$ne`):**
>   ```javascript
>   // Find employees whose department is NOT "Sales":
>   db.emp.find({
>       dept: {
>           $ne: "Sales"
>       }
>   }).pretty();
>   ```
> 
> **3. Logical Query Criteria (1.5 Marks):**
> Combines multiple query clauses using Boolean logic:
> - **Logical AND (`$and`):** Matches documents satisfying ALL clauses:
>   ```javascript
>   // Find employees in "CO" department AND salary > 60000:
>   db.emp.find({
>       $and: [
>           { dept: "CO" },
>           { salary: { $gt: 60000 } }
>       ]
>   }).pretty();
>   ```
> - **Logical OR (`$or`):** Matches documents satisfying AT LEAST ONE clause:
>   ```javascript
>   // Find employees in "IT" department OR experience >= 5 years:
>   db.emp.find({
>       $or: [
>           { dept: "IT" },
>           { experience: { $gte: 5 } }
>       ]
>   }).pretty();
>   ```
> - **Logical NOR (`$nor`):** Matches documents failing ALL clauses:
>   ```javascript
>   // Find employees who are NOT in "Sales" NOR status is "Resigned":
>   db.emp.find({
>       $nor: [
>           { dept: "Sales" },
>           { status: "Resigned" }
>       ]
>   }).pretty();
>   ```
> 
> **4. Element Query Criteria (Extra Safety Points):**
> - **Field Existence (`$exists`):**
>   ```javascript
>   // Find employees where the 'bonus' field exists:
>   db.emp.find({
>       bonus: {
>           $exists: true
>       }
>   }).pretty();
>   ```
> - **BSON Data Type Matching (`$type`):**
>   ```javascript
>   // Find documents where 'age' is stored as a 32-bit integer:
>   db.emp.find({
>       age: {
>           $type: "int"
>       }
>   }).pretty();
>   ```

| Operator | Meaning | Example Query | SQL Equivalent |
| :--- | :--- | :--- | :--- |
| **`$eq`** | Equal to | `db.students.find({ age: { $eq: 18 } })` | `WHERE age = 18` |
| **`$ne`** | Not equal to | `db.students.find({ age: { $ne: 18 } })` | `WHERE age <> 18` |
| **`$gt`** | Greater than | `db.students.find({ age: { $gt: 18 } })` | `WHERE age > 18` |
| **`$gte`** | Greater than or equal to | `db.students.find({ marks: { $gte: 75 } })` | `WHERE marks >= 75` |
| **`$lt`** | Less than | `db.students.find({ age: { $lt: 19 } })` | `WHERE age < 19` |
| **`$lte`** | Less than or equal to | `db.students.find({ marks: { $lte: 90 } })` | `WHERE marks <= 90` |
| **`$in`** | Matches any value in array | `db.students.find({ course: { $in: ["IT", "Computer"] } })` | `WHERE course IN ('IT','Computer')` |
| **`$nin`** | Matches none in array | `db.students.find({ course: { $nin: ["IT"] } })` | `WHERE course NOT IN ('IT')` |

#### Combining Conditions (Implicit AND):
Specifying multiple field criteria separated by commas creates an implicit logical AND:
```javascript
// Students whose age is 18 AND course is "Computer":
db.students.find({
    age: 18,
    course: "Computer"
})
```

---

### 7.4 Logical OR Queries (OR Operator)
> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Logical OR Queries with `$or` | Recurrence: 2/2 Papers [W25, S26])
> - **Examiner Angles:** Write MongoDB queries using `$or` to filter documents matching at least one condition; combine `$or` with comparison operators (4 Marks).
> - **Must-Know Items:** Syntax: `db.collection.find({ $or: [{ condition1 }, { condition2 }] })`; array of condition objects; evaluates to true if ANY condition matches.

The **`$or`** operator evaluates an array of filter conditions and returns documents matching **at least one** condition:
```javascript
// Syntax:
// db.collection.find({
//     $or: [
//         { <condition1> },
//         { <condition2> }
//     ]
// })

// Example 1: Students from "CO" OR "IT" branch
db.students.find({
    $or: [
        { branch: "CO" },
        { branch: "IT" }
    ]
})

// Example 2: Students with marks > 90 OR city = "Pune"
db.students.find({
    $or: [
        { marks: { $gt: 90 } },
        { "address.city": "Pune" }
    ]
})
```

### 7.5 Type-Specific Querying (type Operator)

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (Type-Specific Querying with $type — HIGH RISK Exam Target)
> - **Examiner Angles:** Write a MongoDB query using `$type` to find documents where a field matches a specific BSON data type (e.g., int, string, array, date).
> - **Must-Know Items:** Syntax: `{ field: { $type: "string" } }` or `{ field: { $type: 2 } }`; BSON type alias strings and numeric type codes.

The **`$type`** operator selects documents where the value of a field is of a specified **BSON data type** (by alias string or numeric code):
```javascript
// Matches 32-bit integers (Code 16)
db.students.find({
    marks: { $type: "int" }
})


// Matches UTF-8 strings (Code 2)
db.students.find({
    name: { $type: "string" }
})

// Matches arrays (Code 4)
db.students.find({
    skills: { $type: "array" }
})
```

### 7.6 Master Query Operators Reference Table

| Operator | Purpose | Example Syntax |
| :--- | :--- | :--- |
| **`$eq`** | Matches values equal to a specified value. | `{ age: { $eq: 18 } }` |
| **`$ne`** | Matches values not equal to a specified value. | `{ age: { $ne: 18 } }` |
| **`$gt`** | Matches values greater than a specified value. | `{ marks: { $gt: 80 } }` |
| **`$gte`** | Matches values greater than or equal to a value. | `{ marks: { $gte: 80 } }` |
| **`$lt`** | Matches values less than a specified value. | `{ age: { $lt: 20 } }` |
| **`$lte`** | Matches values less than or equal to a value. | `{ age: { $lte: 20 } }` |
| **`$in`** | Matches any value in a specified array. | `{ course: { $in: ["IT", "Computer"] } }` |
| **`$nin`** | Matches none of the values in a specified array.| `{ course: { $nin: ["IT"] } }` |
| **`$or`** | Joins clauses with a logical OR. | `{ $or: [ { age: 18 }, { course: "IT" } ] }` |
| **`$and`** | Joins clauses with a logical AND. | `{ $and: [ { age: 18 }, { marks: { $gt: 70 } } ] }` |
| **`$not`** | Inverts the effect of a query expression. | `{ marks: { $not: { $lt: 40 } } }` |
| **`$exists`** | Matches documents that have the specified field. | `{ phone: { $exists: true } }` |
| **`$type`** | Selects documents if field is of specified BSON type.| `{ age: { $type: "int" } }` |

---

### Practical Application: find() Function on Inventory Collection

> [!important] 🎯 MSBTE PYQ High-Yield Question — Winter 2025 Q5(a) [6 Marks]
> - **Exact Board Question Formulation:** *Write query to execute find( ) function on collection: Inventory:–*
>   - *i) To display all documents where status equals either "A" or "G".*
>   - *ii) To display all documents in collection.*
>   - *iii) To display all documents where status equals "D".*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q5(a) [6 Marks]
> **MongoDB Queries on `Inventory` Collection (6 Marks):**
> 
> *(Marking Scheme: 2 Marks for each sub-query = 6 Marks)*
> 
> Given Collection: `inventory` with fields `{ item, qty, status }`.
> 
> ---
> 
> **(i) Query to display all documents where status equals either "A" or "G" (2 Marks):**
> ```javascript
> // Using $in operator (recommended):
> db.inventory.find({
>     status: { $in: ["A", "G"] }
> }).pretty();
> 
> // Alternative using $or operator:
> db.inventory.find({
>     $or: [
>         { status: "A" },
>         { status: "G" }
>     ]
> }).pretty();
> ```
> 
> ---
> 
> **(ii) Query to display all documents in collection (2 Marks):**
> ```javascript
> db.inventory.find().pretty();
> ```
> 
> ---
> 
> **(iii) Query to display all documents where status equals "D" (2 Marks):**
> ```javascript
> db.inventory.find({
>     status: "D"
> }).pretty();
> ```
> 
> ---
> 
> **(Optional Bonus) Common Combined Queries (Safety Buffer):**
> - *Compound AND query (status "A" AND qty < 30):*
>   `db.inventory.find({ status: "A", qty: { $lt: 30 } }).pretty();`
> - *Compound OR query (status "A" OR qty < 30):*
>   `db.inventory.find({ $or: [{ status: "A" }, { qty: { $lt: 30 } }] }).pretty();`
> 
> **5. Extra Safety Queries (Extra Backup Points):**
> - *Projection Query (Returning only `item` and `qty`, suppressing `_id`):*
>   ```javascript
>   db.inventory.find(
>       { status: "A" },
>       {
>           item: 1,
>           qty: 1,
>           _id: 0
>       }
>   );
>   ```
> - *Sorting Query (Sort by `qty` descending):*
>   ```javascript
>   db.inventory.find().sort({
>       qty: -1
>   });
>   ```
> - *Array Membership (`$in`):*
>   ```javascript
>   db.inventory.find({
>       status: {
>           $in: ["A", "D"]
>       }
>   });
>   ```

> [!important] Mandatory MSBTE Lab Manual Practical (Experiment 9.2)
> This exact practical experiment is required by the MSBTE K-Scheme Lab Manual for Practical Experiment 9.2 (CO4).

### 8.1 Lab Setup Instructions
- **Step 1: Open mongosh:** Open terminal and run `mongosh`. Prompt appears: `test>`.
- **Step 2: Switch to Database:**
  ```javascript
  use MSBTE_Practical
  ```
  Output: `switched to db MSBTE_Practical`
- **Step 3: Create Collection:**
  ```javascript
  db.createCollection("Inventory")
  ```
  Output: `{ ok: 1 }`

---

### 8.2 Insert Sample Inventory Documents
```javascript
db.Inventory.insertMany([
    { item: "Pen", qty: 50, status: "A" },
    { item: "Notebook", qty: 30, status: "D" },
    { item: "Pencil", qty: 100, status: "G" },
    { item: "Marker", qty: 20, status: "A" },
    { item: "File", qty: 40, status: "D" },
    { item: "Eraser", qty: 80, status: "G" }
])
```

---

### 8.3 Solved Practical Queries
```javascript
// Query (i): Display documents where status is either "A" or "G"
db.Inventory.find({
    $or: [
        { status: "A" },
        { status: "G" }
    ]
})
// Alternative using $in (same result, shorter):
// db.Inventory.find({
//     status: { $in: ["A", "G"] }
// })

// Query (ii): Display all documents in the Inventory collection
db.Inventory.find()

// Query (iii): Display all documents where status equals "D"
db.Inventory.find({
    status: "D"
})

// Query (iv): Display item and qty (excluding _id)
// where status is "A" AND qty >= 50
db.Inventory.find(
    {
        status: "A",
        qty: { $gte: 50 }
    },
    {
        item: 1,
        qty: 1,
        _id: 0
    }
)
```

## MongoDB Aggregation & Aggregation Pipeline

### 9.1 What is Aggregation?
**Aggregation** is the process of collecting, filtering, transforming, and computing data across multiple documents to return a single summarized or calculated analytical result.

While the `find()` function is designed primarily for simple document retrieval and filtering, aggregation is required when an application needs to:
- Calculate sums, averages, totals, and counts.
- Find minimum and maximum values.
- Group documents according to a category or department.
- Sort and paginate calculated groups.
- Deconstruct nested arrays for individual element processing.
- Generate operational and analytical reports.

### 9.2 Comparison: find() vs. aggregate()

| `find()` Method | `aggregate()` Method |
| :--- | :--- |
| 1. Used for simple document search and retrieval. | 1. Used for multi-stage document processing, analysis, and reporting. |
| 2. Filters documents only; cannot calculate group aggregates. | 2. Filters, groups, computes arithmetic, and reshapes documents. |
| 3. Executes as a single-step operation (criteria + projection). | 3. Executes as a multi-stage **Aggregation Pipeline** (`[ stage1, stage2, ... ]`). |
| 4. Cannot group records together. | 4. Provides native grouping via the `$group` stage. |
| 5. SQL equivalent: basic `SELECT * FROM T WHERE ...`. | 5. SQL equivalent: `SELECT dept, AVG(marks) FROM T GROUP BY dept`. |
| 6. Returns a set of existing documents from the collection. | 6. Returns newly synthesized analytical result documents. |

---

### 9.3 The Aggregation Pipeline Architecture

The **Aggregation Pipeline** is a sequence of multi-stage processing steps through which MongoDB passes documents. Each stage transforms the document stream and feeds its output into the next stage:

#### Pipeline Syntax:
```javascript
db.collection.aggregate([
    { <stage 1> },
    { <stage 2> },
    { <stage 3> }
])
```

#### Pipeline Method Anatomy:
```javascript
db.sales.aggregate([
    {
        $match: {
            category: "Electronics"
        }
    }
])
```
- **`sales`:** The target collection containing documents.
- **`aggregate()`:** The aggregation pipeline execution method.
- **`$match`:** The aggregation stage operator (filters documents).
- **`{ category: "Electronics" }`:** The stage condition argument.

---

### 9.4 Core Aggregation Pipeline Stages
1. **`$match` Stage (SQL `WHERE`):** Filters documents early in the pipeline (reduces memory & uses indexes).
   ```javascript
   // Filter Computer department students with marks >= 75
   db.students.aggregate([
       {
           $match: {
               department: "Computer",
               marks: { $gte: 75 }
           }
       }
   ])
   ```
2. **`$group` Stage (SQL `GROUP BY`):** Groups documents by `_id` expression and computes aggregations using accumulators (`$sum`, `$avg`, `$max`, `$min`, `$push`, `$addToSet`).
   ```javascript
   // A. Department-wise count ($sum: 1) and average marks ($avg)
   db.students.aggregate([
       {
           $group: {
               _id: "$department",
               count: { $sum: 1 },
               avgMarks: { $avg: "$marks" }
           }
       }
   ])

   // B. Overall aggregation across ALL documents using _id: null
   db.students.aggregate([
       {
           $group: {
               _id: null,
               overallAvg: { $avg: "$marks" },
               maxMarks: { $max: "$marks" },
               minMarks: { $min: "$marks" }
           }
       }
   ])
   ```

   > [!important] Why `_id: null`? [MSBTE 2M]
   > Setting `_id: null` treats the entire collection as **one single group**, computing global aggregates (overall average, highest, or lowest marks) across all documents.

3. **`$project` Stage (SQL `SELECT`):** Reshapes documents by including (`1`), excluding (`0`), renaming, or computing new fields.
   ```javascript
   // Rename name -> studentName, keep marks, hide _id
   db.students.aggregate([
       {
           $project: {
               _id: 0,
               studentName: "$name",
               marks: 1
           }
       }
   ])
   ```
4. **`$sort` Stage (SQL `ORDER BY`):** Sorts documents (`1` = Ascending, `-1` = Descending).
   ```javascript
   // Sort by marks descending (highest first)
   db.students.aggregate([
       {
           $sort: { marks: -1 }
       }
   ])
   ```
5. **`$limit` & `$skip` Stages (SQL `LIMIT` / `OFFSET`):** Restricts output count or skips $N$ documents.
   ```javascript
   // Top 3 after skipping the 1st (i.e. rank 2,3,4)
   db.students.aggregate([
       { $sort: { marks: -1 } },
       { $skip: 1 },
       { $limit: 3 }
   ])
   ```
6. **`$count` Stage (SQL `COUNT(*)`):** Returns total number of documents reaching that stage.
   ```javascript
   // Count total IT department students
   db.students.aggregate([
       {
           $match: {
               department: "IT"
           }
       },
       {
           $count: "totalITStudents"
       }
   ])
   ```
7. **`$unwind` Stage (Array Deconstruction):** Deconstructs an array field into separate output documents (one document per array element).
   ```javascript
   // Count how many students have each skill
   db.students.aggregate([
       { $unwind: "$skills" },
       {
           $group: {
               _id: "$skills",
               count: { $sum: 1 }
           }
       }
   ])
   ```

### 9.5 Aggregation Accumulators (Used within group Stage)

| Accumulator | Mathematical Purpose | Practical Example Syntax |
| :--- | :--- | :--- |
| **`$sum`** | Calculates total sum or document count. | `totalStudents: { $sum: 1 }`<br>`totalQty: { $sum: "$quantity" }` |
| **`$avg`** | Calculates the arithmetic mean. | `averageMarks: { $avg: "$marks" }` |
| **`$min`** | Resolves the lowest minimum value. | `lowestScore: { $min: "$marks" }` |
| **`$max`** | Resolves the highest maximum value. | `highestScore: { $max: "$marks" }` |
| **`$push`** | Returns an array of values (preserves duplicates). | `studentsList: { $push: "$name" }` |
| **`$addToSet`**| Returns an array of unique values (deduplicated). | `uniqueCities: { $addToSet: "$city" }` |
| **`$first`** | Returns value from the first document in group. | `firstEntry: { $first: "$name" }` |
| **`$last`** | Returns value from the last document in group. | `lastEntry: { $last: "$name" }` |

#### Distinction Between `$push` and `$addToSet`:
- If three students in the "Computer" department are from `"Pune"`:
  - `{ $push: "$city" }` $\implies$ `["Pune", "Pune", "Pune"]`
  - `{ $addToSet: "$city" }` $\implies$ `["Pune"]` (Automatically eliminates duplicates).

---

### 9.6 Multi-Stage Aggregation Pipeline Workflows

#### End-to-End Multi-Stage Pipeline (`$match` + `$group` + `$sort`)
```javascript
db.sales.aggregate([
    {
        $match: { category: "Electronics" }
    },
    {
        $group: {
            _id: "$product",
            totalSales: { $sum: "$amount" }
        }
    },
    {
        $sort: { totalSales: -1 }
    }
])
```

---

### 9.7 SQL Clauses vs. MongoDB Aggregation Operators Mapping

> [!important] High-Yield Board Exam Comparative Table

| Relational SQL Clause | MongoDB Aggregation Equivalent |
| :--- | :--- |
| **`WHERE`** | **`$match`** |
| **`GROUP BY`** | **`$group`** |
| **`SELECT`** | **`$project`** |
| **`ORDER BY`** | **`$sort`** |
| **`LIMIT`** | **`$limit`** |
| **`OFFSET`** | **`$skip`** |
| **`COUNT()`** | **`$count`** or `{ $sum: 1 }` |
| **`SUM()`** | **`$sum`** |
| **`AVG()`** | **`$avg`** |
| **`MIN()`** | **`$min`** |
| **`MAX()`** | **`$max`** |
| **`HAVING`** | **`$match`** (Applied *after* a `$group` stage) |

---

### 9.8 Solved Laboratory Practice Exercise (Student Dataset)
> [!important] High-Yield 6-Mark Board & Lab Queries on `students` Collection (`{ name, department, marks, city }`)
```javascript
// Q1. Count total students in collection
db.students.aggregate([
    {
        $count: "totalStudents"
    }
])

// Q2. Overall average marks across college (_id: null = single group):
db.students.aggregate([
    {
        $group: {
            _id: null,
            overallAverage: { $avg: "$marks" }
        }
    }
])

// Q3. Department-wise student count
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            totalStudents: { $sum: 1 }
        }
    }
])

// Q4. Department-wise average marks
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            avgMarks: { $avg: "$marks" }
        }
    }
])

// Q5. Find highest marks scored across the college
db.students.aggregate([
    {
        $group: {
            _id: null,
            highestMarks: { $max: "$marks" }
        }
    }
])

// Q6. Display top 2 students based on marks
db.students.aggregate([
    { $sort: { marks: -1 } },
    { $limit: 2 }
])
```

---

## 🔗 Vault Navigation & Related Notes
- 📊 **PYQ Master Blueprint:** [[MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|Past Papers Analysis & Master Blueprint]]
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 3 - Object Based Database and XML|Unit III: Object Based Database & XML]]
- ➡️ **Next Unit:** [[Unit 5 - Data Mining and Warehousing|Unit V: Data Mining & Warehousing]]
- 📝 **Exam Question Bank:** [[MSBTE Important Question Bank & Model Answers#🍃 Unit IV: NoSQL and MongoDB (18 Marks)|Unit IV Model Answers]]
- 🍃 **Practical Lab Reference:** [[MongoDB Commands & Practical Reference]]
- 🧮 **Aggregation Math & Tracing:** [[MSBTE Formula & Numerical Problem Solver#3. Unit IV: MongoDB Aggregation Pipeline Computational Model|Aggregation Pipeline Solver]]
- 📅 **Study Schedule:** [[Schedule for W26]]
