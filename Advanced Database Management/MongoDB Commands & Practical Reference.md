---
title: "MongoDB Commands & Practical Reference Manual"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Advanced Database Management"
aliases:
  - "MongoDB Reference"
  - "ADMS Practical Cheatsheet"
  - "mongosh Reference"
tags:
  - msbte
  - adm
  - practical
  - mongodb
  - shell-commands
  - xpath
  - xquery
  - sql-inheritance
---

# 🍃 MongoDB Commands & Practical Reference Manual

> [!abstract] Practical Lab Reference Overview
> This document provides the complete, copy-paste ready syntax manual for the **MSBTE Advanced Database Management (315324)** practical curriculum. It covers:
> 1. **MongoDB Administration & Database/Collection Setup**
> 2. **Full CRUD Operations (`insert`, `find`, `update`, `delete`)**
> 3. **Comparison, Logical, Element, and Array Query Operators**
> 4. **Embedded Document & Dot Notation Practical Scripts**
> 5. **Aggregation Pipeline (`$match`, `$group`, `$sort`, `$project`)**
> 6. **XML Practical Queries (XPath & XQuery FLWOR Scripts)**
> 7. **Object-Relational SQL Table & Type Inheritance Scripts**
> 
> - **Related Vault Notes:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]], [[Unit 3 - Object Based Database and XML|Unit 3 (XML & SQL Inheritance)]], [[Unit 4 - NoSQL and MongoDB|Unit 4 (NoSQL & MongoDB)]], [[MSBTE Important Question Bank & Model Answers|Exam Question Bank]].

> [!tip] 🎯 MSBTE PYQ High-Yield Strategy (Units III & IV Practical Integration)
> - **Unit IV carries 18 Theory Marks (26%)**: Practical MongoDB shell CRUD and `find()` queries recur in **every board paper (2/2)**.
> - **Unit III carries 18 Theory Marks (26%)**: Table Inheritance (`INHERITS`), Array/Multiset, and XQuery FLWOR queries recur in **every board paper (2/2)**.
> - Practise writing these exact queries by hand; board examiners award full marks for correct syntax without syntactic errors.

---

## 1. MongoDB Shell (mongosh) Administrative Commands

```javascript
// 1. Check current mongosh version
db.version()

// 2. Display all databases on the server (Only lists DBs with stored data)
show dbs

// 3. Switch to / Create a database (Context switch)
use collegeDB

// 4. Print the currently selected active database name
db

// 5. Display all collections inside the active database
show collections

// 6. View detailed database storage statistics
db.stats()

// 7. View specific collection statistics (size, count, indexes)
db.students.stats()

// 8. Drop (Delete) a specific collection
db.students.drop()

// 9. Drop (Delete) the entire active database
db.dropDatabase()
```

---

## 2. Complete CRUD Syntax Reference

### 2.1 Create (Insert Documents)

```javascript
// 1. insertOne(): Insert a single document
db.students.insertOne({
    rollNo: 101, name: "Aarav Sharma", branch: "CO", marks: 85,
    skills: ["Java", "MongoDB", "Python"],
    address: { street: "FC Road", city: "Pune", pin: "411004" },
    admissionDate: new Date("2024-08-01")
});

// 2. insertMany(): Insert an array of documents
db.students.insertMany([
    {
        rollNo: 102,
        name: "Priya Patel",
        branch: "IT",
        marks: 92,
        skills: ["React", "NodeJS", "MongoDB"],
        address: { city: "Mumbai", pin: "400050" }
    },
    {
        rollNo: 103,
        name: "Rohan Deshmukh",
        branch: "CO",
        marks: 74,
        skills: ["C++", "SQL"],
        address: { city: "Pune", pin: "411038" }
    },
    {
        rollNo: 104,
        name: "Pooja Joshi",
        branch: "CO",
        marks: 89,
        skills: ["Java", "Flutter"],
        address: { city: "Nagpur", pin: "440001" }
    }
]);
```

---

### 2.2 Read (Query Documents with find())

```javascript
// 1. Fetch All Documents
db.students.find();

// 2. Formatted Pretty Print
db.students.find().pretty();

// 3. Find First Matching Document
db.students.findOne({ rollNo: 101 });

// 4. Filter by Exact Field Match
db.students.find({ branch: "IT" });

// 5. Projection: Include specific fields (1 = Show, 0 = Hide)
// Note: _id is included by default; explicitly pass _id: 0 to suppress it
db.students.find(
    { branch: "IT" },              // Criteria: IT department only
    { name: 1, marks: 1, _id: 0 }  // Projection: show name & marks, hide _id
);

// 6. Limit and Skip (Pagination)
db.students.find().limit(2);          // Return first 2 records
db.students.find().skip(2).limit(2);   // Skip first 2, return next 2

// 7. Sort Records (1 = Ascending, -1 = Descending)
db.students.find().sort({ marks: -1 }); // Highest marks first

// 8. Count Matching Documents
db.students.countDocuments({ branch: "IT" });
```

---

### 2.3 Update (Modify Documents)

```javascript
// 1. updateOne(): Update marks and add grade for student with rollNo = 101
db.students.updateOne(
    { rollNo: 101 },
    { $set: { marks: 88, grade: "Distinction" } }
);

// 2. updateMany(): Add college name to all students in IT branch
db.students.updateMany(
    { branch: "IT" },
    { $set: { college: "Government Polytechnic Pune" } }
);

// 3. $inc: Increment student marks by 5
db.students.updateOne(
    { rollNo: 103 },
    { $inc: { marks: 5 } }
);

// 4. $unset: Delete the 'grade' field from document
db.students.updateOne(
    { rollNo: 101 },
    { $unset: { grade: "" } }
);

// 5. $rename: Rename field 'name' to 'fullName'
db.students.updateMany(
    {},
    { $rename: { "name": "fullName" } }
);
```

---

### 2.4 Delete (Remove Documents)

```javascript
// 1. Delete a single document matching rollNo = 103
db.students.deleteOne({ rollNo: 103 });

// 2. Delete all students who scored marks less than 40
db.students.deleteMany({ marks: { $lt: 40 } });

// 3. Delete all documents in collection (Keeps collection schema)
db.students.deleteMany({});
```

---

### 2.5 Official MSBTE Lab Manual Experiment 9.2: Inventory Collection Practical
```javascript
// Step 1: Switch to database
use MSBTE_Practical;

// Step 2: Create Inventory collection
db.createCollection("Inventory");

// Step 3: Insert sample inventory documents
db.Inventory.insertMany([
    { item: "Pen", qty: 50, status: "A" },
    { item: "Notebook", qty: 30, status: "D" },
    { item: "Pencil", qty: 100, status: "G" },
    { item: "Marker", qty: 20, status: "A" },
    { item: "File", qty: 40, status: "D" },
    { item: "Eraser", qty: 80, status: "G" }
]);

// Query (i): Display documents where status is either "A" or "G" ($in operator)
db.Inventory.find({ status: { $in: ["A", "G"] } });

// Query (ii): Display all documents in formatted JSON
db.Inventory.find().pretty();

// Query (iii): Display all documents where status equals "D"
db.Inventory.find({ status: "D" });
```

---

## 3. Query Operators Master Reference

### 3.1 Comparison Operators
```javascript
// $eq (Equals)
db.students.find({ branch: { $eq: "IT" } });

// $ne (Not Equals)
db.students.find({ branch: { $ne: "CO" } });

// $gt (Greater Than > 80)
db.students.find({ marks: { $gt: 80 } });

// $gte (Greater Than or Equal >= 90)
db.students.find({ marks: { $gte: 90 } });

// $lt (Less Than < 75)
db.students.find({ marks: { $lt: 75 } });

// $lte (Less Than or Equal <= 85)
db.students.find({ marks: { $lte: 85 } });

// $in (Matches any value in list)
db.students.find({ branch: { $in: ["IT", "AI"] } });

// $nin (Matches none of the values in list)
db.students.find({ branch: { $nin: ["CO", "ME"] } });
```

---

### 3.2 Logical Operators
```javascript
// 1. $or Operator (At least one condition true)
db.students.find({
    $or: [
        { branch: "IT" },
        { marks: { $gt: 90 } }
    ]
});

// 2. $and Operator (All conditions true)
db.students.find({
    $and: [
        { branch: "IT" },
        { marks: { $gte: 80 } }
    ]
});

// 3. $nor Operator (None of the conditions true)
db.students.find({
    $nor: [
        { branch: "CO" },
        { marks: { $lt: 50 } }
    ]
});

// 4. $not Operator (Inverts expression)
db.students.find({
    marks: { $not: { $lt: 80 } }
});
```

---

### 3.3 Array & Embedded Document Querying
```javascript
// 1. Match element inside array
db.students.find({ skills: "Python" });

// 2. $all: Matches documents containing BOTH 'Java' AND 'Python'
db.students.find({ skills: { $all: ["Java", "Python"] } });

// 3. $size: Matches array with exact number of elements
db.students.find({ skills: { $size: 3 } });

// 4. $push: Add a new element to array
db.students.updateOne(
    { rollNo: 101 },
    { $push: { skills: "React" } }
);

// 5. $pull: Remove an element from array
db.students.updateOne(
    { rollNo: 101 },
    { $pull: { skills: "React" } }
);

// 6. Dot Notation: Query nested sub-document field
db.students.find({ "address.city": "Pune" });

// 7. Dot Notation: Query nested pin code
db.students.find({ "address.pin": "411001" });
```

---

### 3.4 Type-Specific Querying (type Operator)
```javascript
// Query by BSON Type Name
db.students.find({ marks: { $type: "int" } });
db.students.find({ skills: { $type: "array" } });
db.students.find({ address: { $type: "object" } });

// Query by BSON Type Number (16 = 32-bit integer, 2 = String)
db.students.find({ rollNo: { $type: 16 } });
```

---

## 4. MongoDB Aggregation Pipeline Reference

The aggregation framework processes documents through multi-stage transformation pipelines:

```mermaid
flowchart TD
    Input["📄 Raw Input Documents"] --> M["$match<br>(Filter Documents)"]
    M --> G["$group<br>(Group & Aggregate)"]
    G --> S["$sort<br>(Sort Output)"]
    G --> U["$unwind<br>(Deconstruct Arrays)"]
    S --> P["$project<br>(Select / Reshape Fields)"]
    P --> Output["📊 Analytical Result Set"]
```

### 4.1 Master Aggregation Pipeline Stages

| Stage | SQL Equivalent | Description | Practical Syntax |
| :--- | :--- | :--- | :--- |
| **`$match`** | `WHERE` | Filters documents by specified query criteria. | `{ $match: { marks: { $gte: 40 } } }` |
| **`$group`** | `GROUP BY` | Groups documents by key `_id` and computes accumulators. | `{ $group: { _id: "$branch", count: { $sum: 1 } } }` |
| **`$project`**| `SELECT` | Selects, renames, computes, or suppresses fields. | `{ $project: { name: 1, marks: 1, _id: 0 } }` |
| **`$sort`** | `ORDER BY` | Orders documents (1 = Ascending, -1 = Descending). | `{ $sort: { averageScore: -1 } }` |
| **`$limit`** | `LIMIT` | Restricts output to first $N$ documents. | `{ $limit: 5 }` |
| **`$skip`** | `OFFSET` | Skips over first $N$ documents (used for pagination). | `{ $skip: 10 }` |
| **`$count`** | `COUNT()` | Counts documents passing through pipeline. | `{ $count: "totalRecords" }` |
| **`$unwind`** | *N/A* | Deconstructs an array field into individual documents. | `{ $unwind: "$skills" }` |

---

### 4.2 Group Accumulators Reference

| Accumulator | Function | Example Syntax |
| :--- | :--- | :--- |
| **`$sum`** | Computes sum or counts records (`{ $sum: 1 }`). | `totalStudents: { $sum: 1 }`, `totalFee: { $sum: "$fee" }` |
| **`$avg`** | Calculates numerical average of field. | `avgMarks: { $avg: "$marks" }` |
| **`$min`** | Identifies lowest value in group. | `minScore: { $min: "$marks" }` |
| **`$max`** | Identifies highest value in group. | `maxScore: { $max: "$marks" }` |
| **`$push`** | Appends values into array (preserves duplicates). | `allStudents: { $push: "$name" }` |
| **`$addToSet`**| Appends unique values into array (deduplicates). | `cities: { $addToSet: "$city" }` |

---

### 4.3 Practical Script: Branch-Wise Average Marks & Statistics
```javascript
db.students.aggregate([
    // Stage 1: Filter qualifying documents (SQL WHERE marks >= 40)
    {
        $match: {
            marks: { $gte: 40 }
        }
    },
    // Stage 2: Group by branch & compute stats (SQL GROUP BY)
    {
        $group: {
            _id: "$branch",
            averageScore: { $avg: "$marks" },
            totalStudents: { $sum: 1 },
            maxScore: { $max: "$marks" },
            minScore: { $min: "$marks" }
        }
    },
    // Stage 3: Sort descending by average score (SQL ORDER BY)
    {
        $sort: {
            averageScore: -1
        }
    },
    // Stage 4: Reshape output fields & suppress _id (SQL SELECT)
    {
        $project: {
            _id: 0,
            branchName: "$_id",
            averageScore: { $round: ["$averageScore", 2] },
            totalStudents: 1,
            maxScore: 1,
            minScore: 1
        }
    }
]);
```

---

### 4.4 Practical Script: Array Deconstruction via `$unwind`
```javascript
// Deconstructs 'skills' array into individual documents,
// then calculates students per skill:
db.students.aggregate([
    // Stage 1: Deconstruct array elements into separate documents
    {
        $unwind: "$skills"
    },
    // Stage 2: Group by each skill name and count students
    {
        $group: {
            _id: "$skills",
            studentCount: { $sum: 1 }
        }
    },
    // Stage 3: Sort highest student count first
    {
        $sort: {
            studentCount: -1
        }
    }
]);
```

---

### 4.5 Practical Script: Inventory Collection Aggregation
```javascript
use MSBTE_Practical;

db.Inventory.aggregate([
    // Stage 1: Group by status and compute total quantity and item count
    {
        $group: {
            _id: "$status",
            totalQuantity: { $sum: "$qty" },
            itemCount: { $sum: 1 }
        }
    },
    // Stage 2: Sort descending by total quantity
    {
        $sort: {
            totalQuantity: -1
        }
    }
]);
```

---

### 4.6 Practical Script: Official MSBTE Student Collection Aggregation Lab
```javascript
db.students.insertMany([
    { name: "Amit",  department: "Computer", marks: 80, city: "Pune" },
    { name: "Riya",  department: "Computer", marks: 90, city: "Mumbai" },
    { name: "Raj",   department: "IT",       marks: 70, city: "Pune" },
    { name: "Sneha", department: "IT",       marks: 85, city: "Pune" }
]);

// 1. Total student count in collection ($count stage):
db.students.aggregate([
    {
        $count: "totalStudents"
    }
]);

// 2. Overall average marks across college (_id: null groups all docs):
db.students.aggregate([
    {
        $group: {
            _id: null,
            averageMarks: { $avg: "$marks" }
        }
    }
]);

// 3. Department-wise student count ($sum: 1 increments per record):
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            totalStudents: { $sum: 1 }
        }
    }
]);

// 4. Department-wise average marks ($avg accumulator):
db.students.aggregate([
    {
        $group: {
            _id: "$department",
            averageMarks: { $avg: "$marks" }
        }
    }
]);

// 5. Highest marks across entire college ($max accumulator):
db.students.aggregate([
    {
        $group: {
            _id: null,
            highestMarks: { $max: "$marks" }
        }
    }
]);

// 6. Top 2 students based on marks ($sort descending + $limit):
db.students.aggregate([
    {
        $sort: { marks: -1 }
    },
    {
        $limit: 2
    }
]);
```

---

### 4.7 Master SQL vs. MongoDB Aggregation Mapping Cheatsheet

| SQL Clause / Function | MongoDB Aggregation Equivalent |
| :--- | :--- |
| `WHERE condition` | `{ $match: { condition } }` |
| `GROUP BY column` | `{ $group: { _id: "$column" } }` |
| `SELECT col1, col2` | `{ $project: { col1: 1, col2: 1 } }` |
| `ORDER BY column DESC` | `{ $sort: { column: -1 } }` |
| `LIMIT N` | `{ $limit: N }` |
| `OFFSET N` | `{ $skip: N }` |
| `COUNT(*)` | `{ $count: "alias" }` or `{ $sum: 1 }` |
| `SUM(column)` | `{ $sum: "$column" }` |
| `AVG(column)` | `{ $avg: "$column" }` |
| `MIN(column)` | `{ $min: "$column" }` |
| `MAX(column)` | `{ $max: "$column" }` |
| `HAVING condition` | `{ $match: { condition } }` *(placed after `$group`)* |

---

## 5. XML XPath & XQuery Practical Scripts

### Sample XML Data (students.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Students>
    <Student roll_no="101" dept="IT">
        <Name>Amit Sharma</Name>
        <Marks>85</Marks>
        <City>Pune</City>
    </Student>
    <Student roll_no="102" dept="AI">
        <Name>Neha Patil</Name>
        <Marks>94</Marks>
        <City>Mumbai</City>
    </Student>
    <Student roll_no="103" dept="IT">
        <Name>Raj Deshmukh</Name>
        <Marks>72</Marks>
        <City>Pune</City>
    </Student>
</Students>
```

### XPath Expressions:
```xpath
-- 1. Select all student names
/Students/Student/Name

-- 2. Select all students in IT department
//Student[@dept='IT']

-- 3. Select students with marks greater than 80
//Student[Marks > 80]

-- 4. Select the name of the first student in the XML
/Students/Student[1]/Name
```

### XQuery FLWOR Script:
```xquery
<HighScorers>
{
    for $s in doc("students.xml")/Students/Student
    where $s/Marks > 80 and $s/@dept = "IT"
    order by xs:integer($s/Marks) descending
    return
        <StudentResult>
            <Name>{ $s/Name/text() }</Name>
            <Score>{ $s/Marks/text() }</Score>
            <Location>{ $s/City/text() }</Location>
        </StudentResult>
}
</HighScorers>
```

---

## 6. Object-Relational SQL Table Inheritance Scripts (PostgreSQL Syntax)

```sql
-- Step 1: Create Master Parent Table
CREATE TABLE Person (
    id          INT PRIMARY KEY,
    name        VARCHAR(50) NOT NULL,
    age         INT CHECK (age > 0)
);

-- Step 2: Create Child Table Student inheriting from Person
CREATE TABLE Student (
    roll_no     INT UNIQUE,
    branch      VARCHAR(30)
) INHERITS (Person);

-- Step 3: Create Child Table Teacher inheriting from Person
CREATE TABLE Teacher (
    emp_id      INT UNIQUE,
    salary      DECIMAL(10, 2)
) INHERITS (Person);

-- Step 4: Insert Records into Tables
INSERT INTO Person VALUES (1, 'Ramesh Patil', 55);
INSERT INTO Student VALUES (2, 'Amit Sharma', 19, 101, 'IT');
INSERT INTO Teacher VALUES (3, 'Dr. Sunita Kulkarni', 48, 901, 85000.00);

-- Step 5: Query All Records across entire hierarchy
SELECT * FROM Person;

-- Step 6: Query ONLY Parent records (Excluding child tables)
SELECT * FROM ONLY Person;
```

---

## 🔗 Vault Navigation
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- 📦 **Unit 3 (XML & Object DB):** [[Unit 3 - Object Based Database and XML]]
- 🍃 **Unit 4 (NoSQL & MongoDB):** [[Unit 4 - NoSQL and MongoDB]]
- 📝 **Exam Question Bank:** [[MSBTE Important Question Bank & Model Answers]]
- 🧮 **Formulas & Numerical Solver:** [[MSBTE Formula & Numerical Problem Solver]]
