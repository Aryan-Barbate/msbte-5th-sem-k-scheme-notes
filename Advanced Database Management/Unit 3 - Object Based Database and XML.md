---
title: "Unit III: Object Based Database and XML"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
unit_no: 3
unit_name: "Object Based Database & XML"
weightage_marks: 18
learning_hours: 10
mapped_co: "CO3 - Use Object Oriented and XML queries on Database."
aliases:
  - "Unit 3"
  - "Object Based Database and XML"
  - "Object DB & XML"
tags:
  - msbte
  - adm
  - unit3
  - semester5
  - diploma
  - object-based-database
  - table-inheritance
  - array-multiset
  - oodb-vs-ordb
  - xml-schema
  - xpath
  - xquery
  - flwor
---

# 📦 Unit - III Object Based Database & XML

> [!abstract] MSBTE Unit Specification
> - **Unit Weightage:** 18 Marks (Highest Theory Weightage)
> - **Learning Hours:** 10 Hours
> - **Course Outcome:** CO3 — Use Object Oriented and XML queries on Database.
> - **MSBTE Syllabus Topics:**
>   - **3.1 Object Based Database:** Overview, Complex data types, Structured types and inheritance in SQL
>   - **3.2 Table inheritance**
>   - **3.3 Array and multiset types in SQL**
>   - **3.4 Object-oriented vs. Object-Relational database**
>   - **3.5 XML:** Introduction, Structure of Xml Data, Xml Document Schema, Xpath, XQuery: FLWOR Expressions, Joins, Nested Queries, Sorting of Functions, Functions and Types
> - **Connected Units:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 4 - NoSQL and MongoDB]], [[MongoDB Commands & Practical Reference|MongoDB Commands & Practical Reference]], [[MSBTE Important Question Bank & Model Answers|Exam Question Bank]].

> [!warning] 🎯 MSBTE Exam Blueprint (18 Marks: Highest Weightage • 10 Hrs • CO3)
> - **2-Mark Targets:** Define OID vs Primary Key, SQL `CREATE TYPE`, `ARRAY` vs `MULTISET`, Well-Formed XML rules, FLWOR acronym, `for` vs `let` in XQuery.
> - **4-Mark Targets:** SQL Structured Types & Type Inheritance (`UNDER`), Table Inheritance (`INHERITS`), OODBMS vs ORDBMS, XML vs HTML, Elements vs Attributes, DTD vs XML Schema (XSD), XPath vs XQuery.
> - **6-Mark Targets:** Object Reference (`REF`, `SCOPE`, `->`) with SQL queries; **XML Schema (XSD)** design; **XQuery FLWOR** expression clauses + Joins/Sorting queries on XML dataset.

> [!tip] 🎯 MSBTE PYQ High-Yield Insights (W25 & S26 Ground Truth)
> - **Unit Weightage:** 🔥 **18 Marks out of 70 (26% of Paper)** — Joint highest weightage unit alongside Unit IV!
> - **🌟 Tier 1 (Must Master | Recurrence: 2/2 Papers):**
>   - **Table Inheritance in SQL**: Syntax (`INHERITS`), Parent-Child tables, data insertion, and querying with `ONLY`. Tested in both W25 and S26.
>   - **Array and Multiset Types in SQL**: Syntax, examples, difference between ordered array and unordered multiset. Tested in both W25 and S26.
>   - **FLWOR Expressions in XQuery**: 5 Clauses (`for`, `let`, `where`, `order by`, `return`), syntax, XML queries. Tested in both W25 and S26.
> - **⚡ Tier 2 (Moderate Priority | Recurrence: 1/2 Papers):**
>   - **XML Document Schema (XSD)**: Schema structure, complexType, sequence, data types (tested in W25).
>   - **XPath vs. XQuery Comparison**: Path navigation vs. full functional query language (tested in W25).
>   - **XQuery Joins and Nested Queries**: Joining two XML files via `where` equality; nested queries (tested in S26).
> - **⚠️ Major Untapped Syllabus Blindspots (HIGH RISK Exam Targets):**
>   - **Object Identity (OID) in SQL (High Risk)**: Queries using `REF`, `SCOPE`, and dereferencing operator `->`. Explicitly in syllabus and lab, but untouched in PYQs!
>   - **XQuery Sorting & Functions (High Risk)**: `order by $x/element ascending/descending`, built-in functions (`doc()`, `data()`, `count()`).
>   - **Structured Types in SQL (`CREATE TYPE`)**: Defining composite types.
> - **🚫 Scope Guardrail (Excluded Outdated Topic):**
>   - W25 Q1(f) gave generic SQL nested query syntax. In the K-Scheme syllabus, nested queries are explicitly tested under **Unit III XQuery nested queries** (`for ... where ... in ... return`), not generic relational SQL subqueries. Prioritize XQuery nested queries!


---

## 3.1 Object Based Database: Overview, Complex data types, Structured types and inheritance in SQL

### 3.1.1 Overview: Why Object-Based Databases?

#### 1.1 Why Object-Based Databases?

#### The Problem with RDBMS:
- RDBMS stores data in **flat 2D tables** (rows & columns)
- Follows **1NF rule** → all values must be **atomic** (single values that cannot be broken down further)
- Cannot handle **complex, nested, hierarchical data**

### 1.2 Core Characteristics of Object-Based Databases
1. **Complex Data Types:** Can store non-atomic data, nested fields, and user-defined types.
2. **Encapsulation:** Wrapping data (attributes) and actions (methods/functions) together into a single unit.
3. **Inheritance:** Allows new types and child tables to inherit columns and methods from parent types or tables.
4. **Object Identity (OID):** A permanent, unique ID automatically given by the system to every object when created. It never changes (immutable), even if you modify all the values inside the object.

---

### 3.1.2 Structured Types, Type Inheritance & Reference Types in SQL

> [!tip] 🎯 MSBTE PYQ Reference — High Yield Target
> - **Winter 2025 Q2(b) [4 Marks]:** *Explain any two complex data types with example.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q2(b) [4 Marks]
> **Complex Data Types in Object-Relational SQL (4 Marks):**
> 
> Object-Relational SQL extends standard relational databases by supporting user-defined complex types.
> 
> **1. Structured Types (User-Defined Composite Types) (2 Marks):**
> - Allows creating composite types consisting of one or more attributes (similar to a struct or class in programming).
> - **Syntax & Example:**
>   ```sql
>   CREATE TYPE Address_t AS (
>       street VARCHAR(50),
>       city VARCHAR(30),
>       pincode CHAR(6)
>   );
>   ```
> - Can be used as a column data type in regular relational tables:
>   `CREATE TABLE Customer (cid INT, name VARCHAR(40), address Address_t);`
> 
> **2. Collection Types (Array & Multiset) (2 Marks):**
> - **Array Type:** Ordered collection of elements of identical type with a specified limit.
>   ```sql
>   phone_numbers VARCHAR(15) ARRAY[5];
>   ```
> - **Multiset Type:** Unordered collection (bag) of elements allowing duplicates.
>   ```sql
>   skills VARCHAR(30) MULTISET;
>   ```
> 
> **3. Additional Complex Types (Extra Backup Points):**
> - **Reference Types (`REF`):** Stores an object identifier (OID) referencing a tuple in another typed table:
>   `dept_ref REF(Department_t) SCOPE Department_Table;`
> - **Table Inheritance:** Subtables created using `UNDER` inherit attributes and methods from supertables.

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (Object Identity & Structured Types — HIGH RISK Exam Target)
> - **Examiner Angles:** Define Structured Types (`CREATE TYPE`); explain Type Inheritance with `UNDER`; write SQL queries to refer to objects using Object Identity (`REF`, `SCOPE`) and dereferencing operator (`->`) (4–6 Marks).
> - **Must-Know Items:** Structured Type composite UDT; `NOT FINAL` requirement; OID system-generated immutability vs user PK; `REF(Type) SCOPE Table`; Arrow operator (`->`) for direct pointer navigation without relational `JOIN`.

SQL:1999 introduced User-Defined Structured Types (UDTs) to let databases store custom objects inside relational tables.

### 2.1 User-Defined Structured Types (UDTs)
A **Structured Type** lets you create a custom composite data type by grouping several fields together (like combining street, city, and pincode into an Address type), similar to a class in object-oriented programming.

#### SQL Syntax for Creating Structured Types:
```sql
-- 1. Create a structured type for an Address
CREATE TYPE Address_Type AS (
    street      VARCHAR(50),
    city        VARCHAR(30),
    pincode     VARCHAR(10)
);

-- 2. Create a structured type for Name
CREATE TYPE Name_Type AS (
    first_name  VARCHAR(20),
    last_name   VARCHAR(20)
);
```

#### Using Structured Types as Table Attributes:
```sql
CREATE TABLE Customers (
    cust_id     INT PRIMARY KEY,
    cust_name   Name_Type,
    address     Address_Type,
    balance     NUMERIC(10, 2)
);
```

#### Accessing Attributes using Dot Notation:
```sql
-- Accessing nested fields of a structured type using dot (.) notation
SELECT cust_id, cust_name.first_name, address.city 
FROM Customers 
WHERE address.city = 'Pune';
```

---

### 2.2 Type Inheritance in SQL
Type inheritance allows a subtype to inherit all attributes and methods of an existing supertype while adding its own specialized attributes using the `UNDER` keyword.

```sql
-- Define base supertype: Person_Type
CREATE TYPE Person_Type AS (
    name        VARCHAR(50),
    dob         DATE
) NOT FINAL;

-- Define subtype: Student_Type inheriting from Person_Type
CREATE TYPE Student_Type UNDER Person_Type AS (
    roll_no     INT,
    department  VARCHAR(30)
);

-- Define subtype: Teacher_Type inheriting from Person_Type
CREATE TYPE Teacher_Type UNDER Person_Type AS (
    emp_id      INT,
    salary      NUMERIC(10, 2)
);
```

> [!note] `NOT FINAL` Keyword
> In SQL object extensions, a type must be declared as `NOT FINAL` if you intend to create subtypes under it.

---

### 2.3 Object Identity and Reference Types (REF) in SQL

> [!important] High-Yield MSBTE Question [4M / 6M]: Write SQL queries to refer an object using Object Identity (`REF`).

- **Object Identifier (OID):** A permanent, immutable system-generated ID assigned to every row object in a typed table (`OF Type`), unlike value-based Primary Keys.
- **`REF(Type) SCOPE Table`:** Declares a reference pointer column restricted to rows of a target typed table.
- **Dereferencing (`->`):** Navigates object pointers directly (`dept_ref->dept_name`) without writing a relational `JOIN`.

```sql
-- 1. Define structured type & typed table with system-generated OID
CREATE TYPE Department_Type AS (
    dept_id     INT,
    dept_name   VARCHAR(30),
    building    VARCHAR(20)
);

CREATE TABLE Departments OF Department_Type (
    REF IS dept_oid SYSTEM GENERATED,
    PRIMARY KEY (dept_id)
);

-- 2. Create referencing table using REF and SCOPE
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY,
    emp_name    VARCHAR(50),
    dept_ref    REF(Department_Type) SCOPE Departments
);

-- 3. Insert object reference using REF(alias)
INSERT INTO Departments 
VALUES (10, 'Computer Engg', 'Main Block');

INSERT INTO Employees 
SELECT 
    101, 
    'Rahul Patil', 
    REF(d) 
FROM Departments d 
WHERE d.dept_id = 10;

-- 4. Dereference object attributes using arrow operator (->)
SELECT 
    emp_id, 
    emp_name, 
    dept_ref->dept_name AS department, 
    dept_ref->building  AS location 
FROM Employees;
```

| Object Reference (`REF`) | Relational Foreign Key |
| :--- | :--- |
| 1. Points to an **immutable system OID** (`dept_oid`). | 1. Matches a **mutable user Primary Key value**. |
| 2. Direct pointer traversal using **`->`** (`dept_ref->dept_name`). | 2. Requires explicit **`JOIN ... ON`** clauses. |
| 3. Bound to a specific typed table via **`SCOPE`**. | 3. Bound via **`REFERENCES Table(col)`**. |
| 4. Never breaks if data attributes change. | 4. Requires `ON UPDATE CASCADE` if PK changes. |

## 3.2 Table inheritance

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q2(c) [4 Marks]:** *Explain Table Inheritance in SQL with an example.*
> - **Winter 2025 Q3(a) [4 Marks]:** *Explain Table inheritance.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q2(c) / Winter 2025 Q3(a) [4 Marks]
> **Table Inheritance in Object-Relational Database (4 Marks):**
> 
> **1. Concept of Table Inheritance (2 Marks):**
> - In Object-Relational databases, tables can be organized in an inheritance hierarchy.
> - A **subtable (child table)** inherits all columns and methods from its **supertable (parent table)** and can define additional specialized columns.
> - Models real-world "is-a" relationships and eliminates duplicate column definitions.
> 
> **2. Complete SQL Example (2 Marks):**
> ```sql
> -- Parent Supertable
> CREATE TABLE Person (
>     person_id INT PRIMARY KEY,
>     name VARCHAR(50),
>     email VARCHAR(50)
> );
> 
> -- Child Subtable inheriting from Person
> CREATE TABLE Student (
>     roll_no INT,
>     branch VARCHAR(20)
> ) UNDER Person;
> ```
> 
> **3. Querying Inherited Tables & `ONLY` Keyword (Extra Safety Points):**
> - *Default Polymorphic Query:*
>   `SELECT * FROM Person;` -> Returns all Person records **plus** all Student records (substitutability).
> - *Querying Base Table Only:*
>   `SELECT * FROM ONLY Person;` -> Using the **`ONLY`** keyword restricts output to strictly base Person tuples, excluding child tables.
> 
> **4. Advantages of Table Inheritance (Extra Backup Points):**
> - Eliminates schema redundancy and ensures consistent data types across related entities.
> - Enables polymorphic queries where parent queries automatically fetch child table data.
ightarrow$ Returns rows from **both** People and Students.
>   - `SELECT * FROM ONLY People;` $
ightarrow$ Uses **`ONLY`** to return rows from the People table only (excludes child rows).
ightarrow$ Returns rows from **both** People and Students.
>   - `SELECT * FROM ONLY People;` $
ightarrow$ Uses **`ONLY`** to return rows from the People table only (excludes child rows).

### 3.1 Concept & Syntax
**Table Inheritance** allows a child table to inherit all columns and constraints of a parent table. 
When a parent table is queried, rows from both the parent table and all child tables are returned by default.

#### SQL Implementation Example:
```sql
-- 1. Create the parent table
CREATE TABLE Persons (
    person_id   INT PRIMARY KEY,
    name        VARCHAR(50),
    email       VARCHAR(50)
);

-- 2. Create child table Students inheriting from Persons
CREATE TABLE Students (
    roll_no     INT,
    branch      VARCHAR(20)
) INHERITS (Persons);

-- 3. Create child table Teachers inheriting from Persons
CREATE TABLE Teachers (
    emp_id      INT,
    salary      NUMERIC(10, 2)
) INHERITS (Persons);
```

### 3.2 Data Insertion and Querying Behavior

```sql
-- Insert into Parent table
INSERT INTO Persons 
VALUES (1, 'Ramesh Patil', 'ramesh@email.com');

-- Insert into Child table (inherited columns + specialized columns)
INSERT INTO Students 
VALUES (2, 'Pooja Sharma', 'pooja@email.com', 101, 'Computer');

INSERT INTO Teachers 
VALUES (3, 'Prof. Verma', 'verma@email.com', 501, 75000);
```

#### Querying Behavior & The `ONLY` Keyword:
1. **Querying Parent Table:**
   ```sql
   -- Returns rows from Persons PLUS all rows from Students and Teachers!
   SELECT * FROM Persons;
   ```
   *Result:* Returns all 3 records (Ramesh, Pooja, and Prof. Verma).

2. **Querying ONLY the Parent Table:**
   ```sql
   -- The ONLY keyword suppresses child rows and queries strictly the parent table
   SELECT * FROM ONLY(Persons);
   ```
   *Result:* Returns only Ramesh Patil.

3. **Querying the Child Table:**
   ```sql
   -- Queries only students
   SELECT name, roll_no, branch FROM Students;
   ```

---

## 3.3 Array and multiset types in SQL

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q1(c) [2 Marks]:** *Write the syntax for creating an Array Type in SQL.*
> - **Summer 2026 Q4(b) [4 Marks]:** *Explain Array and Multiset Types in SQL with an example.*
> - **Winter 2025 Q6(c) [6 Marks]:** *Explain Array and Multiset types in SQL with suitable example.*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q1(c) [2 Marks]
> **Syntax for Creating an Array Type in SQL (2 Marks):**
> 
> **1. Syntax:**
> ```sql
> CREATE TYPE Type_Name AS Data_Type ARRAY [ size ];
> ```
> 
> **2. Example:**
> ```sql
> -- Creating an array type for storing up to 5 contact numbers
> CREATE TYPE PhoneList AS VARCHAR(15) ARRAY [5];
> 
> -- Using it inside a table definition
> CREATE TABLE Student (
>     roll_no INT PRIMARY KEY,
>     name VARCHAR(50),
>     contact PhoneList
> );
> ```

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q4(b) [4M] / Winter 2025 Q6(c) [6 Marks]
> **Question:** *Explain Array and Multiset Types in SQL with suitable example.*
> 
> *(Marking Scheme: Array Explanation + SQL Example = 2M/3M | Multiset Explanation + SQL Example = 2M/3M | Comparison Table guarantees 100% full marks)*
> 
> ---
> 
> ### Part 1: Array Type in SQL
> - **Definition:** An **Array** is an **ordered collection** of elements of the same data type where each element has a fixed position (index).
> - **Key Properties:**
>   - **Ordered:** Maintains sequential order (Index 1, 2, 3...).
>   - **Duplicates Allowed:** Can hold identical values.
>   - **Subscript Access:** Elements can be directly retrieved using integer indices (e.g., `phone[1]`).
>   - **Bounded:** Typically defined with a maximum upper limit (size).
> - **Syntax & Example:**
>   ```sql
>   -- 1. Table creation with Array attribute (up to 3 phone numbers)
>   CREATE TABLE Employees (
>       emp_id        INT PRIMARY KEY,
>       emp_name      VARCHAR(50),
>       phone_numbers VARCHAR(15) ARRAY[3]
>   );
>   
>   -- 2. Inserting array data using ARRAY[...] constructor
>   INSERT INTO Employees VALUES (
>       101, 'Amit Joshi', ARRAY['9822011111', '9822022222', '9822033333']
>   );
>   
>   -- 3. Accessing primary phone by index (1-based index)
>   SELECT emp_name, phone_numbers[1] AS primary_phone 
>   FROM Employees WHERE emp_id = 101;
>   ```
> 
> ---
> 
> ### Part 2: Multiset Type in SQL
> - **Definition:** A **Multiset** is an **unordered collection** of elements of the same data type that allows duplicate values (also known as a **bag**).
> - **Key Properties:**
>   - **Unordered:** Elements have no fixed sequence or position.
>   - **Duplicates Allowed:** Unlike mathematical sets, duplicates are permitted.
>   - **No Subscript Access:** Cannot access elements using an index (e.g., `skills[1]` is invalid).
>   - **Unnesting:** Elements must be flattened into table rows using the **`UNNEST()`** function to query them.
> - **Syntax & Example:**
>   ```sql
>   -- 1. Table creation with Multiset attribute
>   CREATE TABLE Projects (
>       project_id      INT PRIMARY KEY,
>       project_title   VARCHAR(100),
>       skills_required VARCHAR(30) MULTISET
>   );
>   
>   -- 2. Inserting multiset data using MULTISET[...] constructor
>   INSERT INTO Projects VALUES (
>       1, 'AI Attendance System', MULTISET['Python', 'OpenCV', 'SQL', 'Python']
>   );
>   
>   -- 3. Querying multiset by unnesting into rows
>   SELECT project_title, skill 
>   FROM Projects, UNNEST(skills_required) AS skill;
>   ```
> 
> ---
> 
> ### Part 3: Comparison / Difference Table (Array vs Multiset)
> *(If asked as "Differentiate between Array and Multiset", write this table directly)*
> 
> | Array Type in SQL | Multiset Type in SQL |
> | :--- | :--- |
> | 1. **Strictly Ordered** (maintains positional sequence: 1st, 2nd, 3rd...). | 1. **Completely Unordered** (no concept of position). |
> | 2. Supported via **subscripts** (e.g., `phone_numbers[1]`). | 2. **Not supported**; must be extracted using `UNNEST()`. |
> | 3. Duplicates allowed ($\checkmark$). | 3. Duplicates allowed ($\checkmark$) — behaves as a mathematical bag. |
> | 4. Follows Array / Vector / Sequence mathematical model. | 4. Follows Multiset / Bag mathematical model. |
> | 5. Declared using **`ARRAY[size]`**. | 5. Declared using **`MULTISET`**. |
> | 6. Usually **fixed / bounded** upper limit. | 6. Typically **unbounded** / variable length. |
> | 7. Used when sequence matters (e.g., coordinates `[x,y,z]`, rank scores). | 7. Used when sequence is irrelevant (e.g., skills, tags, hobbies). |

Standard relational tables enforce First Normal Form (every cell must hold a single atomic value). 
Object-relational SQL relaxes this restriction by introducing **Collection Types**:
1. **Array Type**
2. **Multiset Type**

---

### 4.1 Array Type in SQL
- **Definition:** An **Array** is an **ordered collection** of elements of the same data type.
- **Key Properties:**
  - **Ordered:** Elements maintain their sequential positional order (Index 1, 2, 3...).
  - **Duplicates Allowed:** An array can contain duplicate values.
  - **Indexed Access:** Individual elements can be accessed directly using an index/subscript (e.g., `phone[1]`).


#### SQL Syntax & Example:
```sql
-- Creating a table with an Array attribute
CREATE TABLE Employees (
    emp_id          INT PRIMARY KEY,
    emp_name        VARCHAR(50),
    phone_numbers   VARCHAR(15) ARRAY[3]   -- Array of up to 3 phone numbers
);

-- Inserting data with array literal
INSERT INTO Employees VALUES (
    101, 
    'Amit Joshi', 
    ARRAY['9822011111', '9822022222', '9822033333']
);

-- Accessing a specific array element by index (1-based index)
SELECT emp_name, phone_numbers[1] AS primary_phone 
FROM Employees 
WHERE emp_id = 101;
```

---

### 4.2 Multiset Type in SQL
- **Definition:** A **Multiset** is an **unordered collection** of elements of the same data type (often termed a "bag").
- **Key Properties:**
  - **Unordered:** Elements have no fixed index or sequence.
  - **Duplicates Allowed:** Unlike a mathematical set, duplicate values **are permitted**.
  - **No Direct Subscript:** Elements cannot be accessed by index `[i]`; they must be unnested.

#### SQL Syntax & Example:
```sql
-- Creating a table with a Multiset attribute
CREATE TABLE Projects (
    project_id      INT PRIMARY KEY,
    project_title   VARCHAR(100),
    skills_required VARCHAR(30) MULTISET
);

-- Inserting multiset data (duplicate 'Python' allowed)
INSERT INTO Projects VALUES (
    1, 
    'AI Attendance System', 
    MULTISET['Python', 'OpenCV', 'SQL', 'Python']
);

-- Unnesting multiset elements into rows for querying
SELECT project_title, skill 
FROM Projects, UNNEST(skills_required) AS skill;
```

---

### 4.3 Comprehensive Comparison Table: Array vs. Multiset in SQL

| Array Type in SQL | Multiset Type in SQL |
| :--- | :--- |
| 1. Elements are **strictly ordered** (first, second, third...). | 1. Elements are **unordered** (no defined sequence). |
| 2. Duplicate values are **allowed** ($\checkmark$). | 2. Duplicate values are **allowed** ($\checkmark$). |
| 3. Subscript / indexed access is **supported** (e.g., `array_col[1]`). | 3. Subscript / indexed access is **not supported** (no index exists). |
| 4. Stored internally as a sequential array / vector. | 4. Stored internally as an unordered collection / multiset / bag. |
| 5. Unnesting is optional; elements can be queried directly via index. | 5. Unnesting is **mandatory** using `UNNEST()` to inspect individual items. |
| 6. Best suited for fixed-order data (e.g., coordinates `[x,y,z]`, ranked choices). | 6. Best suited for variable unordered lists (e.g., skills, hobby tags, course lists). |

---

## 3.4 Object-oriented vs. Object-Relational database

> [!note] 🎯 MSBTE PYQ Reference — High Probability Comparison
> - **Summer 2026 Q4(c) [4 Marks]:** *Differentiate between Object-Oriented and Object-Relational Database. (Any four points)*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q4(c) [4 Marks]
> **Difference between OODBMS and ORDBMS (4 Marks):**
> 
> *Write any 4 to 6 points in the exam:*
> 
> | Object-Oriented DBMS (OODBMS) | Object-Relational DBMS (ORDBMS) |
> | :--- | :--- |
> | 1. **Core Concept:** Stores data as **pure objects** (classes & methods) without using tables. | 1. **Core Concept:** Extends traditional **relational tables** (rows & columns) by adding object features. |
> | 2. **Query Language:** Uses **Object Query Language (OQL)** or programming code (Java/C++). | 2. **Query Language:** Uses **Extended SQL** (standard SQL with added object commands). |
> | 3. **SQL Compatibility:** **Not compatible** with standard SQL queries or existing relational databases. | 3. **SQL Compatibility:** **100% backward compatible** with standard SQL queries and relational tools. |
> | 4. **Data Storage:** Stores data as **objects with unique Object IDs (OIDs)** instead of primary keys. | 4. **Data Storage:** Stores data in **tables**, using User-Defined Types (UDTs) and primary keys. |
> | 5. **Handling Relationships:** Links data directly using **object pointers** (very fast navigation without joins). | 5. **Handling Relationships:** Links data using **foreign keys and SQL JOINs** across tables. |
> | 6. **Rules & Constraints:** Rules must be coded manually inside the **application program code**. | 6. **Rules & Constraints:** Rules are built directly into the database using **PRIMARY KEY, FOREIGN KEY, and CHECK**. |
> | 7. **Best Suited For:** Specialized complex systems like **CAD/CAM, 3D graphics, and engineering tools**. | 7. **Best Suited For:** Standard business applications like **banking, e-commerce, and ERP systems**. |
> | 8. **Software Examples:** **ObjectStore**, **db4o**, **ObjectDB**, Versant. | 8. **Software Examples:** **PostgreSQL**, **Oracle Database**, **IBM Db2**, Microsoft SQL Server. |

### 5.1 Detailed Comparison Table

| Object-Oriented DBMS (OODBMS) | Object-Relational DBMS (ORDBMS) |
| :--- | :--- |
| 1. **Core Concept:** Stores data as **pure objects** (classes & methods) without using tables. | 1. **Core Concept:** Extends traditional **relational tables** (rows & columns) by adding object features. |
| 2. **Query Language:** Uses **Object Query Language (OQL)** or programming code (Java/C++). | 2. **Query Language:** Uses **Extended SQL** (standard SQL with added object commands). |
| 3. **SQL Compatibility:** **Not compatible** with standard SQL queries or existing relational databases. | 3. **SQL Compatibility:** **100% backward compatible** with standard SQL queries and relational tools. |
| 4. **Data Storage:** Stores data as **objects with unique Object IDs (OIDs)** instead of primary keys. | 4. **Data Storage:** Stores data in **tables**, using User-Defined Types (UDTs) and primary keys. |
| 5. **Handling Relationships:** Links data directly using **object pointers** (very fast navigation without joins). | 5. **Handling Relationships:** Links data using **foreign keys and SQL JOINs** across tables. |
| 6. **Rules & Constraints:** Rules must be coded manually inside the **application program code**. | 6. **Rules & Constraints:** Rules are built directly into the database using **PRIMARY KEY, FOREIGN KEY, and CHECK**. |
| 7. **Best Suited For:** Specialized complex systems like **CAD/CAM, 3D graphics, and engineering tools**. | 7. **Best Suited For:** Standard business applications like **banking, e-commerce, and ERP systems**. |
| 8. **Software Examples:** **ObjectStore**, **db4o**, **ObjectDB**, Versant. | 8. **Software Examples:** **PostgreSQL**, **Oracle Database**, **IBM Db2**, Microsoft SQL Server. |

---

## 3.5 XML: Introduction, Structure of Xml Data, Xml Document Schema, Xpath, XQuery: FLWOR Expressions, Joins, Nested Queries, Sorting of Functions, Functions and Types

### 3.5.1 Introduction to XML & Structure of XML Data

> [!warning] ⚠️ MSBTE Syllabus Blindspot (XML Data Structure — Medium Risk Exam Target)
> - **Examiner Angles:** Explain the structure of XML data; draw the hierarchical XML tree structure; explain Elements vs. Attributes; state rules for well-formed XML (4 Marks).
> - **Must-Know Items:** Root element, child/sub-child elements, leaf text nodes, attributes; strictly well-formed rules (single root, matching tags, case-sensitive, quoted attributes).

### 6.1 What is XML?
**XML (Extensible Markup Language)** is a simple, text-based, self-describing markup language created by the **W3C**. It is designed to **store and transport data** between different systems, operating systems, and programs without data corruption or compatibility issues.

Unlike HTML, which was created to **display data** visually on web pages, XML was created strictly to **carry, describe, and store data**.

#### Core Definition:
> [!abstract] Definition: XML
> **XML (Extensible Markup Language)** is a flexible markup language that uses custom tags to structure data so that both humans and computers can easily read it. It focuses purely on **data content and structure**, not on how the data looks.

### 6.2 Key Features of XML

XML provides several foundational characteristics that make it the industry standard for enterprise data interchange:

1. **Self-Descriptive:** XML tags describe the semantic meaning of the enclosed data value. For example, `<name>Rahul</name>` immediately communicates to both humans and software that the value `Rahul` represents a person's name.
2. **Platform & Hardware Independent:** XML documents are stored as standard Unicode plain text. They can be created, read, and processed identically on Windows, Linux, macOS, Android, iOS, mainframe servers, or cloud microservices.
3. **Human-Readable & Machine-Readable:** Because XML uses intuitive text tags, software engineers can easily inspect and debug XML files without specialized binary viewer tools, while software parsers (DOM / SAX) can systematically extract data structures.
4. **Extensible:** Allows any organization or industry (e.g., banking, healthcare, education) to create custom XML tag dialects (such as MathML, XBRL, HL7, SVG).
5. **Hierarchical Tree Structure:** Information is organized in a natural parent-child nesting structure, mirroring complex real-world data models.
6. **Separation of Data from Presentation:** XML stores strictly pure data. Visual presentation is completely decoupled and handled externally via stylesheet technologies like **CSS** or **XSLT (Extensible Stylesheet Language Transformations)**.
7. **Supports Heterogeneous Data Exchange:** Serves as a universal data bridge between incompatible database systems (e.g., exporting Oracle data as XML and importing it into MongoDB or PostgreSQL).
8. **Strict Syntax & Standards Compliance:** Enforces rigid grammatical rules (all tags closed, case sensitivity, quoted attributes), preventing ambiguous interpretation by parsers.

---

### 6.3 Comprehensive Comparison: XML vs. HTML

> [!important] High-Yield MSBTE Board Question [4 Marks]
> Comparing XML and HTML is one of the most frequently asked questions in MSBTE ADM theory examinations.

| XML (Extensible Markup Language) | HTML (HyperText Markup Language) |
| :--- | :--- |
| 1. Stands for **Extensible Markup Language**. | 1. Stands for **HyperText Markup Language**. |
| 2. Used mainly to **store, describe, and transport data**. | 2. Used mainly to **display data and structure web pages**. |
| 3. Tags are **user-defined**; users invent tags according to data. | 3. Tags are **strictly predefined** by W3C specification (`<p>`, `<h1>`, `<div>`). |
| 4. Focuses on **what the data is** (data structure & semantics). | 4. Focuses on **how data looks** (visual presentation & formatting). |
| 5. **Strictly Case-Sensitive** (`<student>` is different from `<Student>`). | 5. **Case-Insensitive** in standard HTML (`<P>` and `<p>` are identical). |
| 6. **Extremely strict syntax**; document must be 100% well-formed or parser aborts. | 6. **Forgiving / lenient syntax**; browsers attempt to render even broken markup. |

> 💡 **Easy Memory Formula for Board Exams:**
> - **HTML** $\rightarrow$ *How data looks*
> - **XML** $\rightarrow$ *What data is*

---

### 6.4 Structure of XML Data (Hierarchical Tree Architecture)

XML data is inherently organized in a **hierarchical tree structure** (often referred to as an XML DOM Tree). 
The tree begins at the single **root node** and branches out to **child nodes**, **sub-child nodes**, and terminating **leaf nodes** (text content or attributes).

#### Sample Hierarchical XML Document (`college.xml`):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<college>
    <student>
        <rollno>101</rollno>
        <name>Rahul</name>
        <branch>Computer</branch>
    </student>
    <student>
        <rollno>102</rollno>
        <name>Priya</name>
        <branch>IT</branch>
    </student>
</college>
```

#### Visual Tree Representation:
```
college (Root Element)
│
├── student (Child Element 1)
│   ├── rollno ─── "101"
│   ├── name ───── "Rahul"
│   └── branch ─── "Computer"
│
└── student (Child Element 2)
    ├── rollno ─── "102"
    ├── name ───── "Priya"
    └── branch ─── "IT"
```

#### Node Relationships:
- **Root Element:** `<college>` has no parent; it is the top-level ancestor of all elements.
- **Parent Element:** `<student>` is the parent of `<rollno>`, `<name>`, and `<branch>`.
- **Children:** `<rollno>`, `<name>`, and `<branch>` are children of `<student>`.
- **Siblings:** `<rollno>`, `<name>`, and `<branch>` are siblings because they share the same immediate parent `<student>`.

---

### 6.5 Fundamental Components of an XML Document
1. **XML Declaration (`<?xml version="1.0" encoding="UTF-8"?>`):** Optional first line specifying XML version and character encoding.
2. **Root Element (`<college>...</college>`):** Single top-level parent tag that encloses all other elements in the document.
3. **Elements & Content (`<name>Rahul</name>`):** Building blocks consisting of an opening tag, text/child payload, and closing tag.
4. **Attributes (`<student id="101">`):** Name-value pairs inside start tags providing metadata about elements.
5. **Nested Child Elements:** Hierarchical sub-elements (`<student>` $\rightarrow$ `<name>`, `<branch>`, `<marks>`) representing tree relationships.

### 6.6 XML Elements vs. XML Attributes

An attribute provides supplementary information (metadata) about an element. Attributes are placed inside the start tag of an element as `name="value"` pairs.

#### Detailed Comparison Table: Elements vs. Attributes

| XML Element | XML Attribute |
| :--- | :--- |
| 1. Primary structural building block of an XML document. | 1. Metadata or supplementary property attached to an element's opening tag. |
| 2. Syntax: `<element_name>Data</element_name>` | 2. Syntax: `<element_name attribute_name="value">` |
| 3. **Can be nested** hierarchically to represent complex parent-child trees. | 3. **Cannot be nested**; consists strictly of flat string key-value pairs. |
| 4. Can occur **multiple times** with the same name within a parent element. | 4. An attribute name can appear **only once** per element tag. |
| 5. Highly extensible; can be expanded with sub-elements later without breaking parsers. | 5. Difficult to extend; adding sub-fields requires converting to elements. |
| 6. Can hold text, child elements, numbers, and mixed content. | 6. Holds only simple literal text strings. |

---

### 6.7 Rules for Creating a Well-Formed XML Document

> [!important] High-Yield MSBTE 4-Mark Question

An XML document is **Well-Formed** if it strictly obeys these **6 syntax rules**:
1. **Single Root Element:** Must have exactly one root tag enclosing the entire document.
2. **Mandatory Closing Tags:** Every start tag must have a matching end tag (`<name>Amit</name>`), or be self-closing (`<br/>`).
3. **Strict Case Sensitivity:** Opening and closing tags must match case exactly (`<Marks>` $\neq$ `<marks>`).
4. **Proper Hierarchical Nesting:** Inner tags must close before outer tags (`<b><i>Text</i></b>` ✅; `<b><i>Text</b></i>` ❌).
5. **Quoted Attribute Values:** Every attribute value must be enclosed in single or double quotes (`id="101"` ✅; `id=101` ❌).
6. **Entity References for Special Characters:** Reserved characters (`<`, `>`, `&`, `"`, `'`) inside text must use entities (`&lt;`, `&gt;`, `&amp;`, `&quot;`, `&apos;`).

### 6.8 Well-Formed XML vs. Valid XML

| Well-Formed XML Document | Valid XML Document |
| :--- | :--- |
| 1. Conforms strictly to the **basic syntactic grammar rules** of XML. | 1. **Well-formed AND conforms to a defined schema** (DTD / XSD). |
| 2. Requires a single root, matched tags, proper nesting, and quoted attributes. | 2. Meets all well-formed rules plus validates against element rules, data types, and cardinality in DTD/XSD. |
| 3. Does **not** require a DTD or XML Schema file. | 3. **Requires** an associated DTD or XML Schema (`.xsd`) file. |
| 4. Checks syntax only; cannot verify if `<Age>Hello</Age>` is numeric. | 4. Checks semantic validity; enforces that `<Age>` must contain an integer. |
| 5. Accepted by a standard non-validating XML parser. | 5. Accepted by a validating XML parser against the schema rules. |

---

### 3.5.2 XML Document Schema (XSD) & Validation

> [!important] 🎯 MSBTE PYQ Reference — High Weightage Question
> - **Winter 2025 Q6(a) [6 Marks]:** *Explain XML document schema with suitable example.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q6(a) [6 Marks]
> **XML Document Schema (XSD) Explanation & Example (6 Marks):**
> 
> **1. Explanation of XML Schema (XSD) (2 Marks):**
> - XML Schema Definition (XSD) is a W3C standard recommendation used to describe and validate the structure, data types, and constraints of XML documents.
> - Unlike DTD, XSD is itself written in standard **XML syntax**.
> 
> **2. Core Tags & Elements in XSD (2 Marks):**
> - `<xs:schema>`: The root element of every XML Schema file.
> - `<xs:element>`: Defines an XML element with a specified name and data type.
> - `<xs:complexType>`: Used when an element contains child elements or attributes.
> - `<xs:sequence>`: Enforces that child elements must appear in the exact specified order.
> - *Standard Built-in Types:* `xs:string`, `xs:integer`, `xs:decimal`, `xs:boolean`, `xs:date`.
> 
> **3. Complete Exam-Ready XSD Example (2 Marks):**
> ```xml
> <?xml version="1.0" encoding="UTF-8"?>
> <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
>   <xs:element name="student">
>     <xs:complexType>
>       <xs:sequence>
>         <xs:element name="roll_no" type="xs:integer"/>
>         <xs:element name="name" type="xs:string"/>
>         <xs:element name="percentage" type="xs:decimal"/>
>       </xs:sequence>
>     </xs:complexType>
>   </xs:element>
> </xs:schema>
> ```
> 
> **4. Advantages of XSD over DTD (Extra Safety Points):**
> - *Rich Data Types:* Supports numbers, dates, booleans, and custom constraints; DTD treats almost everything as raw text (CDATA/PCDATA).
> - *Native XML Syntax:* Can be parsed and processed using standard XML parsers.
> - *Namespace Support:* Fully supports XML namespaces to avoid tag collisions.
> - *Precise Cardinality:* Supports `minOccurs` and `maxOccurs` attributes to enforce occurrences.

### 7.1 What is an XML Schema & Why is it Needed?

While XML enforces tag rules (well-formedness), it **does not check whether the data inside the tags makes logical sense or follows the correct data types**. 

#### The Solution $\rightarrow$ XML Schema Definition (XSD):
An **XML Schema (XSD)** is a formal rulebook (blueprint) that defines the allowed elements, attributes, data types, element order, and repetition limits that an XML document must follow.

#### Core Purposes of XML Schema:
1. **Defines Document Structure:** Specifies allowed elements and their parent-child hierarchy.
2. **Defines Strong Data Types:** Enforces element data types such as `xs:integer`, `xs:decimal`, `xs:string`, `xs:date`, and `xs:boolean`.
3. **Defines Element Ordering:** Enforces the exact sequence in which child elements must appear using `<xs:sequence>`.
4. **Defines Occurrence Limits (Cardinality):** Specifies the minimum and maximum number of times an element can repeat (`minOccurs`, `maxOccurs`).
5. **Defines Allowed Attributes:** Declares required or optional attributes with their permitted data types.
6. **Automated Validation:** Allows software to automatically check and reject invalid or corrupted data before saving it into a database.

---

### 7.2 XML Document vs. XML Schema (XSD)

| XML Document (`.xml`) | XML Schema Definition (`.xsd`) |
| :--- | :--- |
| 1. Contains the **actual business data / payload**. | 1. Defines the **structural rules, data types, and constraints**. |
| 2. Saved with the `.xml` file extension. | 2. Saved with the `.xsd` file extension. |
| 3. Acts as the information payload. | 3. Acts as the blueprint, contract, or schema definition. |
| 4. Representative line: `<Age>18</Age>` | 4. Representative line: `<xs:element name="Age" type="xs:integer"/>` |
| 5. Serves as the target document that undergoes validation. | 5. Serves as the reference specification against which the XML document is validated. |
| 6. Consumed by end applications, reports, and database importers. | 6. Consumed by XML validating parser engines. |

### 7.3 Detailed Breakdown of XML Schema Architecture

Let us analyze a concrete student XML document and construct its complete XSD schema.

#### Target XML Document (`student.xml`):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Student>
    <Name>Rahul Patil</Name>
    <Age>18</Age>
    <Course>Computer Engineering</Course>
    <Percentage>82.5</Percentage>
</Student>
```

#### Corresponding XML Schema (`student.xsd`):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

    <!-- Define the root element Student -->
    <xs:element name="Student">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="Name" type="xs:string"/>
                <xs:element name="Age" type="xs:integer"/>
                <xs:element name="Course" type="xs:string"/>
                <xs:element name="Percentage" type="xs:decimal"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

</xs:schema>
```

#### Line-by-Line Schema Dissection:
- **`<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">`:** Root element of XSD declaring the W3C Schema namespace prefix `xs:`.
- **`<xs:element name="Student">`:** Declares the root/child element name.
- **`<xs:complexType>`:** Used for elements that contain child elements or attributes (whereas simple elements like `<Name>` use primitive `type="xs:string"`).
- **`<xs:sequence>`:** Enforces that child elements (`Name` $\rightarrow$ `Age` $\rightarrow$ `Course` $\rightarrow$ `Percentage`) appear in that exact order.
- **`type="xs:integer"` / `type="xs:decimal"`:** Enforces strict data-type validation on element values.

### 7.4 Built-in XML Schema Data Types Reference Table

> [!tip] Quick Reference for MSBTE Theory & Practicals

| Data Type | Domain / Description | Valid Example | Invalid Example |
| :--- | :--- | :--- | :--- |
| `xs:string` | Plain character text string | `"Rahul Patil"` | N/A (all characters accepted) |
| `xs:integer` | Signed whole numbers (no fraction) | `18`, `-5`, `100` | `18.5`, `"twenty"` |
| `xs:decimal` | Arbitrary precision decimal numbers | `82.5`, `99.99` | `"eighty"` |
| `xs:float` | 32-bit floating-point numbers | `12.5`, `3.1415` | `"text"` |
| `xs:boolean` | Binary boolean truth value | `true`, `false`, `1`, `0` | `"yes"`, `"no"` |
| `xs:date` | Calendar date (Format: `YYYY-MM-DD`) | `2026-10-04` | `04-10-2026` |
| `xs:time` | Time of day (Format: `hh:mm:ss`) | `10:30:00` | `10:30 AM` |
| `xs:dateTime` | Timestamp (Format: `YYYY-MM-DDThh:mm:ss`) | `2026-10-04T10:30:00`| `2026/10/04 10:30` |

---

### 7.5 Occurrence Limits (Repetition Rules): minOccurs and maxOccurs

In XML Schema, occurrence rules control how many times a given element can appear inside its parent element:

- `minOccurs`: The minimum number of times an element must appear (Default is `1`).
- `maxOccurs`: The maximum number of times an element can appear (Default is `1`).

### 7.6 Defining Attributes in XML Schema
Attributes are declared inside `<xs:complexType>` using `<xs:attribute>`:
```xml
<xs:attribute name="id" type="xs:integer" use="required"/>
<xs:attribute name="branch" type="xs:string" default="Computer"/>
```
- **`use="required"`:** Attribute must be present on the element (`use="optional"` is default).
- **`default="val"` / `fixed="val"`:** Supplies a default value or locks a constant attribute value.

### 7.7 Comprehensive Comparison: DTD vs. XML Schema (XSD)

> [!important] High-Yield MSBTE Board Question [4 Marks]
> Differentiate between DTD (Document Type Definition) and XML Schema (XSD).

| DTD (Document Type Definition) | XML Schema Definition (XSD) |
| :--- | :--- |
| 1. Stands for **Document Type Definition**. | 1. Stands for **XML Schema Definition**. |
| 2. Saved with the `.dtd` file extension. | 2. Saved with the `.xsd` file extension. |
| 3. Uses a **custom, proprietary non-XML syntax** derived from SGML. | 3. Written in **standard, well-formed XML syntax**. |
| 4. **Very limited data type support**; treats almost all data as simple text (`#PCDATA`, `CDATA`). | 4. **Extensive data type support**; provides 40+ built-in types (integer, decimal, date) plus user-defined types. |
| 5. **Poor / no namespace support**; does not support XML namespaces natively. | 5. **Strong & native namespace support**; fully integrated with XML Namespaces (`xmlns:xs`). |
| 6. Controls cardinality with coarse regex symbols (`?`, `*`, `+`); legacy & non-extensible. | 6. Controls cardinality with exact numeric bounds (`minOccurs`, `maxOccurs`); modern W3C standard. |

---

### 3.5.3 XPath (XML Path Language)

### 8.1 What is XPath?
**XPath (XML Path Language)** is a simple language used to find and select elements, attributes, or text inside an XML document. It uses path expressions (just like folder paths on a computer) to point directly to specific data in an XML tree.

### 8.2 Standard XML Testbed for XPath & XQuery

To evaluate all subsequent queries, we define a unified college database XML document (`college_db.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<college>
    <student id="101">
        <name>Rahul</name>
        <branch>Computer</branch>
        <marks>85</marks>
        <age>21</age>
    </student>
    <student id="102">
        <name>Priya</name>
        <branch>IT</branch>
        <marks>92</marks>
        <age>20</age>
    </student>
    <student id="103">
        <name>Amit</name>
        <branch>Computer</branch>
        <marks>78</marks>
        <age>22</age>
    </student>
</college>
```

---

### 8.3 XPath Syntax & Fundamental Symbols Reference

| Symbol / Operator | Simple Definition | Simplest Example | Output / What it Selects |
| :---: | :--- | :--- | :--- |
| **`/`** | Starts from root; selects direct child. | `/college/student` | Selects all `<student>` tags directly inside `<college>`. |
| **`//`** | Selects matching tags **anywhere** in document. | `//name` | Finds all `<name>` tags anywhere (`Rahul`, `Priya`, `Amit`). |
| **`.`** | Selects from the **current element**. | `./name` | Selects the `<name>` child inside the current element. |
| **`..`** | Selects the **parent tag** (one level up). | `//name/..` | Goes up from `<name>` to select its parent `<student>` tag. |
| **`@`** | Selects an **attribute** inside an opening tag. | `//student/@id` | Gets the `id` attribute values (`"101"`, `"102"`, `"103"`). |
| **`*`** | Matches **any child tag** (Wildcard). | `//student/*` | Selects all child tags under student (`name`, `branch`, `marks`, `age`). |
| **`@*`** | Matches **any attribute** (Wildcard). | `//student/@*` | Selects all attributes defined inside `<student>` (`id="101"`). |
| **`[ ]`** | **Filter condition** (by position or value). | `//student[1]` | Selects the **first `<student>`** record only. |

---

### 8.4 XPath Filter Conditions (Predicates) Explained
Predicates inside square brackets `[...]` filter node sets by position, element value, or attribute:
1. **Position Filter:** `/college/student[1]` (1st student) • `/college/student[last()]` (last student).
2. **Element Value Filter:** `/college/student[marks > 80]/name` (names of students scoring $>80$).
3. **Attribute Filter:** `/college/student[@branch="Computer"]` (students with `branch="Computer"`).
4. **Direct Attribute Extraction:** `//student[@branch="Computer"]/@id` (extracts IDs `101`, `103`).

---

### 8.5 XPath vs. XQuery Comparison

> [!note] 🎯 MSBTE PYQ — Tier 2 (XPath vs. XQuery Comparison | Recurrence: 1/2 Papers [W25, S26])
> - **Examiner Angles:** Differentiate between XPath and XQuery with examples (4 Marks).
> - **Must-Know Items:** XPath = path navigation, extracts existing nodes, cannot construct new documents; XQuery = full functional query language, FLWOR expressions, creates new XML output documents, supports joins across XML files.

| XPath (XML Path Language) | XQuery (XML Query Language) |
| :--- | :--- |
| 1. Used to **navigate, locate, and select specific nodes** in an XML tree. | 1. Used to **query, filter, transform, aggregate, and join** XML documents. |
| 2. Uses compact, path-based expressions (`/`, `//`, `@`, `[]`). | 2. Uses structured functional **FLWOR expressions** (`for`, `let`, `where`, `order by`, `return`). |
| 3. Returns matching nodes or attribute values **as-is from the source document**. | 3. Can **construct completely new XML elements and documents** with custom tags. |
| 4. **Cannot join** multiple XML files together. | 4. **Fully supports joins** across two or more separate XML files (`doc1` + `doc2`). |
| 5. Limited computation and math functions; cannot re-sort node sequences. | 5. Rich arithmetic, user-defined functions, data typing, and sorting (`order by`). |
| 6. XPath is a **sub-language of XQuery** (XQuery 1.0 is a superset of XPath 2.0). | 6. XQuery **embeds XPath path expressions** inside its `for`, `let`, and `where` clauses. |
| 7. `/college/student[marks > 80]/name` | 7. `for $s in /college/student where $s/marks > 80 return <topper>{$s/name/text()}</topper>` |

---

### 8.6 XML Schema (XSD) vs. XPath Comparison

> [!note] 🎯 MSBTE PYQ — Tier 3 (XML Schema vs. XPath | Recurrence: 1/2 Papers [W25])
> - **Examiner Angles:** Differentiate between XML Schema (XSD) and XPath (4 Marks).
> - **Must-Know Items:** XML Schema defines grammar, constraints, and data types (blueprint); XPath traverses and queries node data (navigator).

| XML Schema Definition (XSD) | XPath (XML Path Language) |
| :--- | :--- |
| 1. Acts as a **formal schema / blueprint** defining structure, types, and constraints. | 1. Acts as a **path-based query language** to locate and extract data from an XML tree. |
| 2. Written in standard, well-formed **XML syntax** using tags (`<xs:schema>`, `<xs:element>`). | 2. Written in concise **non-XML path notation** (`/college/student/@id`). |
| 3. Executed during **document validation** to accept or reject XML files. | 3. Executed during **runtime query evaluation** to fetch data for applications. |
| 4. Enforces **strong data typing** (e.g., `xs:integer`, `xs:decimal`, `xs:date`). | 4. Does not enforce schema constraints; navigates dynamically across nodes. |
| 5. Produces a **Boolean validation status** (Valid / Invalid) or validation error messages. | 5. Produces a **node-set, string, number, or boolean value** extracted from the document. |

---

### 3.5.4 XQuery & FLWOR Expressions

> [!important] 🎯 MSBTE PYQ High-Yield — Tier 1 (Must Master | Recurrence: 2/2 Papers [W25, S26])
> - **Summer 2026 Q3(c) [4 Marks]:** *Explain FLWOR expressions in XQuery with syntax.*
> - **Winter 2025 Q1(c) [2 Marks]:** *Define flower expression.*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q1(c) [2 Marks]
> **Definition of FLWOR Expression in XQuery (2 Marks):**
> 
> FLWOR (pronounced "flower") is the fundamental query expression structure in XQuery:
> - **F (For):** Iterates over a sequence of XML nodes.
> - **L (Let):** Binds a variable to a complete sequence or value without iteration.
> - **W (Where):** Filters nodes based on a specified boolean condition.
> - **O (Order by):** Sorts the resulting tuples in ascending or descending order.
> - **R (Return):** Constructs and outputs the final XML result elements.

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q3(c) [4 Marks]
> **Explanation & Syntax of FLWOR Expressions in XQuery (4 Marks):**
> 
> **1. Detailed Clause Breakdown (2 Marks):**
> - **`for $var in path`:** Loops through each node in the sequence one by one (Iteration).
> - **`let $var := expr`:** Binds a variable to an entire evaluated expression without looping.
> - **`where condition`:** Filters nodes based on a boolean criteria (like SQL WHERE).
> - **`order by criteria`:** Sorts the resulting output (ascending or descending).
> - **`return xml_output`:** Formats and constructs the final XML structure.
> 
> **2. Complete Query Example (2 Marks):**
> ```xquery
> for $b in /bookstore/book
> let $price := $b/price
> where $price > 500
> order by $b/title
> return
>   <expensive_book>
>     <title>{ $b/title/text() }</title>
>     <cost>{ $price/text() }</cost>
>   </expensive_book>
> ```
> 
> **3. Key Rules & Extra Backup Points:**
> - *Mandatory Clauses:* `for` (or `let`) and `return` are mandatory; `where` and `order by` are optional.
> - *Difference between `for` and `let`:* `for` generates multiple tuple iterations; `let` performs a single variable assignment.

### 9.1 What is XQuery?
**XQuery (XML Query Language)** is a powerful functional query language designed specifically for querying XML data, serving the exact same role for XML as **SQL serves for relational tables**.

While XPath can only *find* existing elements, XQuery extends XPath to **filter, sort, calculate totals, join multiple XML files together, and construct brand-new XML output documents**.

#### Simple XQuery Example:
```xquery
for $s in /college/student
return $s/name
```
**Output:**
```xml
<name>Rahul</name>
<name>Priya</name>
<name>Amit</name>
```

---

### 9.2 The FLWOR Expression Architecture

The **FLWOR** expression is the core iteration and transformation engine of XQuery, consisting of **5 clauses**:
1. **`for` (Iteration):** Loops through a sequence of XML nodes one by one, binding each item to a variable (`for $s in /college/student`).
2. **`let` (Variable Binding):** Binds an entire sequence or computed value to a variable in a single assignment without looping (`let $avg := avg(/college/student/marks)`).
3. **`where` (Filtering):** Filters tuples using boolean conditions (`where $s/branch = "Computer" and $s/marks >= 80`).
4. **`order by` (Sorting):** Sorts results in `ascending` (default) or `descending` order (`order by $s/marks descending`).
5. **`return` (Output Construction):** Constructs and outputs the final XML elements, text, or computed values for each qualifying tuple.

> [!note] Critical Exam Distinction: `for` vs. `let` [2M]
> - **`for $x in (1, 2, 3)`:** Iterates **3 times**, binding `$x` to `1`, then `2`, then `3`.
> - **`let $x := (1, 2, 3)`:** Executes **once**, binding the entire sequence `(1, 2, 3)` to `$x`.

### 9.3 Step-by-Step FLWOR Execution Pipeline
**Problem:** From `college.xml`, select `"Computer"` branch students with `marks >= 80`, sorted by `name` ascending, wrapped in `<topper>` tags:
```xquery
for $s in /college/student
where $s/branch = "Computer" and $s/marks >= 80
order by $s/name ascending
return
    <topper>
        <student_name>{ $s/name/text() }</student_name>
        <score>{ $s/marks/text() }</score>
    </topper>
```
**Output:** `<topper><student_name>Rahul</student_name><score>85</score></topper>`

---

### 3.5.5 Advanced XQuery: Joins, Nested Queries, Sorting & Functions

> [!important] 🎯 MSBTE PYQ Reference — High Weightage Question
> - **Summer 2026 Q5(b) [6 Marks]:** *Write XQuery to perform Join and Nested Queries on given XML data.*
> - **Winter 2025 Q1(f) [2 Marks]:** *Give syntax for Nested Query.* *(See full [[#10.2 Nested Queries in XQuery|Exam-Ready Model Answer in Section 10.2]])*

> [!success] 📝 Exam-Ready Model Answer: Summer 2026 Q5(b) [6 Marks]
> **XQuery Join and Nested Query on XML Data (6 Marks):**
> 
> **1. Explanation of Joins in XQuery (1 Mark):**
> - Joins in XQuery combine data elements from two different XML documents or collections based on a matching key attribute, exactly analogous to relational SQL joins.
> 
> **2. Complete XQuery Join Query (3 Marks):**
> ```xquery
> (: Joining students.xml and courses.xml on course_id :)
> for $s in doc("students.xml")//student,
>     $c in doc("courses.xml")//course
> where $s/course_id = $c/id
> order by $s/name
> return
>   <enrollment>
>     <student_name>{ $s/name/text() }</student_name>
>     <course_title>{ $c/title/text() }</course_title>
>   </enrollment>
> ```
> 
> **3. Complete Nested Query Example (Hierarchical Grouping) (2 Marks):**
> ```xquery
> (: Nested query: Group students under each course :)
> for $c in doc("courses.xml")//course
> return
>   <course_report id="{ $c/id }">
>     <course_title>{ $c/title/text() }</course_title>
>     <enrolled_students>
>       {
>         for $s in doc("students.xml")//student[course_id = $c/id]
>         return <name>{ $s/name/text() }</name>
>       }
>     </enrolled_students>
>   </course_report>
> ```
> 
> **4. Extra Backup Points (Safety Buffer):**
> - *Left Outer Join in XQuery:* Can be performed using the `empty()` function to test if child elements exist.
> - Enclosing nested XQuery expressions in `{ curly braces }` is mandatory to evaluate code inside XML literals.

> [!warning] ⚠️ Major MSBTE Syllabus Blindspot (XQuery Sorting & Functions — HIGH RISK Exam Target)
> - **Examiner Angles:** Explain sorting in XQuery using `order by`; list and explain built-in XQuery functions (`doc()`, `data()`, `count()`, `distinct-values()`).
> - **Must-Know Items:** `order by $x/element ascending/descending`; `doc("file.xml")` loads document root; `data($node)` extracts atomic value; `count($nodes)` counts items.

### 10.1 XQuery Joins across XML Datasets
An **XQuery Join** combines related nodes from two XML documents (`students.xml` and `departments.xml`) by matching a shared key in the `where` clause:
```xquery
(: Join students.xml and departments.xml on dept_id :)
for $s in doc("students.xml")/students/student,
    $d in doc("departments.xml")/departments/dept
where $s/dept_id = $d/dept_id
return
    <student_info>
        <name>{ $s/name/text() }</name>
        <dept_name>{ $d/dept_name/text() }</dept_name>
        <hod>{ $d/hod/text() }</hod>
    </student_info>
```
**Resulting XML Output:** `<student_info><name>Rahul</name><dept_name>Computer Engineering</dept_name><hod>Dr. Deshmukh</hod></student_info>`

### 10.2 Nested Queries in XQuery

> [!important] 🎯 MSBTE PYQ Reference — Winter 2025 Q1(f) [2 Marks]
> - **Exact Question:** *Give syntax for Nested Query.*
> - **Core Requirement:** State the formal syntax of a Nested Query. In MSBTE K-Scheme ADMS (Unit III), nested queries are tested under **XQuery FLWOR nested queries**; examiners also award marks if the candidate supplies the standard **SQL Subquery / Nested Query** syntax.

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q1(f) [2 Marks]
> **Syntax for Nested Query in XQuery (2 Marks):**
> 
> **1. General Syntax (1 Mark):**
> ```xquery
> for $outer in <path1>
> return
>   <tag>
>     {
>       for $inner in <path2>
>       return <subtag>{ $inner/field/text() }</subtag>
>     }
>   </tag>
> ```
> 
> **2. Simple Exam Example (1 Mark):**
> ```xquery
> -- Department and its Employees nested query:
> for $d in /company/department
> return
>   <dept name="{ $d/name }">
>     {
>       for $e in /company/employee[dept_id = $d/id]
>       return <emp>{ $e/name/text() }</emp>
>     }
>   </dept>
> ```

---

A **Nested Query** is an XQuery expression placed inside another query expression (either in the `where` clause or in the `return` clause).

#### 1. Nested Query with Aggregate Function in `where` Clause:
*Find the student who scored the maximum marks in the college:*
```xquery
for $s in /college/student
where $s/marks = max(/college/student/marks)
return
    <topper>
        <name>{ $s/name/text() }</name>
        <highest_marks>{ $s/marks/text() }</highest_marks>
    </topper>
```
*Output:*
```xml
<topper>
    <name>Priya</name>
    <highest_marks>92</highest_marks>
</topper>
```

### 10.3 Sorting in XQuery

Sorting in XQuery is controlled via the **`order by`** clause:

1. **Ascending Order:**
   ```xquery
   for $s in /college/student
   order by $s/name ascending
   return $s/name
   ```
2. **Descending Order:**
   ```xquery
   for $s in /college/student
   order by $s/age descending
   return $s/name
   ```
3. **Multi-Column Sorting:**
   ```xquery
   for $s in /college/student
   order by $s/branch ascending, $s/marks descending
   return $s
   ```


---

### 10.4 Built-in Functions in XQuery

XQuery includes a rich standard function library categorized into String, Numeric, Aggregate, and Date functions:

#### 1. String Functions:
| Function | Syntax & Example | Output / Meaning |
| :--- | :--- | :--- |
| `upper-case()` | `upper-case("rahul")` | `"RAHUL"` (converts to uppercase) |
| `lower-case()` | `lower-case("RAHUL")` | `"rahul"` (converts to lowercase) |
| `string-length()` | `string-length("Rahul")` | `5` (returns character count) |
| `substring()` | `substring("Computer", 1, 4)` | `"Comp"` (extracts 4 chars starting from index 1) |
| `concat()` | `concat("Rahul", " ", "Patil")` | `"Rahul Patil"` (concatenates strings) |

#### 2. Numeric & Aggregate Functions:
| Function | Syntax & Example | Output / Meaning |
| :--- | :--- | :--- |
| `sum()` | `sum((10, 20, 30))` | `60` (computes arithmetic sum) |
| `avg()` | `avg((10, 20, 30))` | `20` (computes arithmetic mean) |
| `min()` | `min((10, 20, 30))` | `10` (finds minimum value) |
| `max()` | `max((10, 20, 30))` | `30` (finds maximum value) |
| `count()` | `count(/college/student)` | `3` (counts total number of student nodes) |

---

### 10.5 Comprehensive Comparison: XPath vs. XQuery

> [!tip] 🎯 MSBTE PYQ Reference — High Probability Target
> - **Winter 2025 Q4(a) [4 Marks]:** *Differentiate between XQuery and XPath. (Any four points)*

> [!success] 📝 Exam-Ready Model Answer: Winter 2025 Q4(a) [4 Marks]
> **Difference between XPath and XQuery (4 Marks):**
> 
> *Write any 4 to 6 points in the exam:*
> 
> | XPath | XQuery |
> | :--- | :--- |
> | 1. Used for **navigation and selection** of specific nodes in an XML tree. | 1. **Full query language** used to retrieve, transform, join, and construct XML. |
> | 2. Expression syntax based on paths (like filesystem paths: `/store/book/title`). | 2. Full functional query language based on **FLWOR** expressions. |
> | 3. **Cannot construct new XML tags**; returns only selected existing nodes. | 3. **Can construct completely new XML structures** in the `return` clause. |
> | 4. **Does not support** joining multiple XML documents. | 4. **Fully supports** multi-document joins across different XML files. |
> | 5. XPath is a **strict subset** of XQuery (XQuery 1.0 is built on XPath 2.0). | 5. XQuery is a **superset** that contains all XPath expressions. |
> | 6. Best suited for simple, fast node filtering and tree navigation. | 6. Best suited for complex business reporting, data transformation, and joins. |
> | 7. Limited ordering support during path navigation. | 7. Dedicated **`order by`** clause supporting multiple sort keys and directions. |
> | 8. Analogous to the SQL **`WHERE`** clause. | 8. Analogous to the full **`SELECT ... FROM ... WHERE ... ORDER BY`** statement. |

| XPath (XML Path Language) | XQuery (XML Query Language) |
| :--- | :--- |
| 1. Stands for **XML Path Language**. | 1. Stands for **XML Query Language**. |
| 2. Designed to **navigate and select nodes** in an XML tree. | 2. Designed to **query, filter, transform, join, and compute** XML data. |
| 3. Uses compact path navigation expressions (`/`, `//`, `@`, `[]`). | 3. Uses comprehensive **FLWOR expressions** (`for`, `let`, `where`, `order by`, `return`). |
| 4. **Cannot construct** new XML elements; returns existing node references as-is. | 4. **Can construct** brand new XML documents and custom output tags dynamically. |
| 5. **Cannot join** multiple XML documents. | 5. **Fully supports relational joins** across multiple XML documents. |
| 6. Provides only a basic function set with limited calculations. | 6. Provides a rich function library (string, math, dates, user-defined functions). |

> 💡 **Easy Memory Rule:**
> - **XPath** $\rightarrow$ *Find / Locate*
> - **XQuery** $\rightarrow$ *Find + Process + Construct*

---

### 10.6 Simplified Side-by-Side Dual Practical Query Matrix

Understanding the difference between **XPath** and **XQuery** is essential for MSBTE practicals and theory exams. This section provides an intuitive, simplified breakdown of **8 essential practical retrieval tasks** executed against [`college_db.xml`](#82-standard-xml-testbed-for-xpath--xquery).

---

#### 📊 Master Side-by-Side Practical Query Matrix

Here is all 8 MSBTE practical queries compared side-by-side in a single, consolidated reference table:

| # | Practical Task | XPath Expression | Equivalent XQuery (FLWOR) | Resulting Output | Core Operational Distinction |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **All Student Names** | `/college/student/name` | `for $s in /college/student`<br>`return $s/name` | `<name>Rahul</name>`<br>`<name>Priya</name>`<br>`<name>Amit</name>` | XPath navigates tree directly; XQuery iterates tuples via variable `$s`. |
| **2** | **Full Computer Student Records** | `/college/student[branch="Computer"]` | `for $s in /college/student`<br>`where $s/branch="Computer"`<br>`return $s` | Entire `<student>` nodes for ID `101` and `103` | XPath filters via predicate `[...]`; XQuery filters via `where` clause. |
| **3** | **Names of Computer Students** | `/college/student[branch="Computer"]/name` | `for $s in /college/student`<br>`where $s/branch="Computer"`<br>`return $s/name` | `<name>Rahul</name>`<br>`<name>Amit</name>` | XPath filters then steps down (`/name`); XQuery returns projected child `$s/name`. |
| **4** | **Students with Marks > 80** | `/college/student[marks > 80]/name` | `for $s in /college/student`<br>`where $s/marks > 80`<br>`return $s/name` | `<name>Rahul</name>`<br>`<name>Priya</name>` | Both perform numerical comparison; XQuery allows complex multi-field math expressions. |
| **5** | **Sort Students by Marks (Desc)** | ❌ *Not supported natively in XPath* | `for $s in /college/student`<br>`order by $s/marks descending`<br>`return $s/name` | Priya (`92`),<br>Rahul (`85`),<br>Amit (`78`) | XPath cannot rearrange nodes; XQuery natively reorders sequences using `order by`. |
| **6** | **Count Total Students** | `count(/college/student)` | `count(/college/student)` | `3` | Both invoke standard W3C XPath/XQuery library function `count()`. |
| **7** | **Find Maximum Marks** | `max(/college/student/marks)` | `max(/college/student/marks)` | `92` | Evaluates numeric sequence of marks; returns highest value. |
| **8** | **Calculate Total Marks** | `sum(/college/student/marks)` | `sum(/college/student/marks)` | `255` | Computes arithmetic sum ($85 + 92 + 78 = 255$) across all matching nodes. |

---

## 🔗 Vault Navigation & Related Notes
- 📊 **PYQ Master Blueprint:** [[MSBTE ADMS (315324) - Past Year Question Papers Analysis & Mapping Master Blueprint|Past Papers Analysis & Master Blueprint]]
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- ⬅️ **Previous Unit:** [[Unit 2 - Parallel and Distributed Database System|Unit II: Parallel & Distributed Database System]]
- ➡️ **Next Unit:** [[Unit 4 - NoSQL and MongoDB|Unit IV: NoSQL & MongoDB]]
- 📝 **Exam Question Bank:** [[MSBTE Important Question Bank & Model Answers#📦 Unit III: Object Based Database and XML (18 Marks)|Unit III Model Answers]]
- 🍃 **Practical Lab Reference:** [[MongoDB Commands & Practical Reference#5. XML XPath & XQuery Practical Scripts|XML Practical Scripts]]
- 📅 **Study Schedule:** [[Schedule for W26]]
