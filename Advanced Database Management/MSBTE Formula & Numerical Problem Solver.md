---
title: "MSBTE Formula & Numerical Problem Solver"
course: "MSBTE Diploma (Computer / IT)"
course_code: "315324"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Advanced Database Management"
aliases:
  - "Formula Solver"
  - "ADMS Numerical Solver"
  - "Formulas & Numericals"
tags:
  - msbte
  - adm
  - formulas
  - numericals
  - problem-solver
  - 5th-sem
  - diploma
---

# 🧮 MSBTE Formula & Numerical Problem Solver

> [!abstract] Master Cheatsheet
> This document consolidates all mathematical formulas, evaluation metrics, step-by-step algorithms, and solved numerical problems across the **MSBTE Advanced Database Management (315324)** syllabus.
> 
> **Connected Units:**
> - [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
> - [[Unit 2 - Parallel and Distributed Database System#2.1.3 Quantitative Measures of Performance (Throughput, Response Time, Speedup, Scaleup)|Unit 2: Speedup & Scaleup]]
> - [[Unit 4 - NoSQL and MongoDB#MongoDB Aggregation & Aggregation Pipeline|Unit 4: MongoDB Aggregation Pipeline]]
> - [[Unit 5 - Data Mining and Warehousing#5.3.5 Validating a Classifier|Unit 5: Classifier Validation]]
> - [[Unit 5 - Data Mining and Warehousing#5.4 Association Rules, Clustering, Other Forms of Data Mining|Unit 5: Association Rules]]
> - [[MSBTE Important Question Bank & Model Answers|Question Bank]]

> [!tip] 🎯 MSBTE PYQ High-Yield Numerical Insights
> - MSBTE board exams focus primarily on **theory, architecture diagrams, and query writing** (SQL, XQuery FLWOR, MongoDB shell).
> - However, quantitative formulas appear regularly in **2-Mark and 4-Mark questions**:
>   - **Unit II:** Speedup ($S = \frac{T_1}{T_p}$), Scaleup ($T_1/T_p \text{ scaled}$), Throughput ($\text{TPS} = \frac{N}{T}$), and the 3 speedup bottlenecks (Startup, Interference, Data Skew).
>   - **Unit V:** Confusion Matrix Accuracy ($\frac{TP+TN}{Total}$), Precision, Recall, and Market Basket Association Rules ($\text{Support} = \frac{\text{Count}(A \cup B)}{N}$, $\text{Confidence} = \frac{\text{Count}(A \cup B)}{\text{Count}(A)}$).

---

## 1. Unit II: Parallel Database Performance Formulas

### 1.1 Throughput (TPS)
Measures the number of completed database transactions processed per unit of time.

$$\boxed{\text{Throughput} = \frac{\text{Number of Completed Transactions } (N)}{\text{Time Elapsed in Seconds } (T)} \quad (\text{Units: Transactions / Second [TPS]})}$$

- **Note on Units:** Always convert minutes or hours into seconds ($1 \text{ min} = 60 \text{ sec}$).

---

### 1.1b Response Time (Latency)
Measures the elapsed time taken to execute a single transaction or query from submission to completion.

$$\boxed{\text{Response Time} = \text{Time of Completion} - \text{Time of Submission}}$$

- **Units:** Milliseconds ($ms$) or Seconds ($s$).
- **Goal:** Minimize response time (lower is better).

---

### 1.2 Speedup (S)
Measures execution time reduction when executing a **constant (fixed) workload** on $p$ processors compared to $1$ processor.

$$\boxed{\text{Speedup } (S) = \frac{\text{Execution Time on 1 Processor } (T_1)}{\text{Execution Time on } p \text{ Processors } (T_p)} = \frac{T_1}{T_p}}$$

| Speedup Result | System State | Explanation |
| :--- | :--- | :--- |
| **$S = p$** | **Ideal / Linear Speedup** | Doubling processors halves the execution time. |
| **$S < p$** | **Sublinear Speedup (Normal)** | Real-world overhead (startup cost, communication latency, lock contention). |
| **$S > p$** | **Superlinear Speedup (Rare)** | Occurs when aggregate cache memory across $p$ CPUs holds entire dataset. |

---

### 1.3 Scaleup
Measures the ability to maintain **constant execution time** when both the workload ($W$) and processors ($p$) are increased by the same factor.

$$\boxed{\text{Scaleup} = \frac{T_1}{T_p} \quad (\text{where Workload on } p \text{ processors is } W_p = p \times W_1)}$$

- **Ideal Linear Scaleup:** $\text{Scaleup} = 1.0$ (or $100\%$, meaning $T_p = T_1$).

---

### 🧮 Solved Unit II Master Numerical Problems

#### Problem 1:
**Problem Statement:** A database system executes an analytical query in **240 seconds** on a single CPU. When deployed on an MPP cluster with **8 CPUs**, the query executes in **36 seconds**.
1. Calculate the Speedup achieved.
2. Calculate the Throughput if the cluster processes **3,600 transactions** in **10 minutes**.
3. State whether the speedup is linear or sublinear with justification.

**Step-by-Step Solution:**
1. **Speedup Calculation:**
   $$\text{Speedup } (S) = \frac{T_1}{T_p} = \frac{240}{36} = \mathbf{6.67}$$
2. **Throughput Calculation:**
   $$\text{Time } T = 10 \text{ minutes} = 10 \times 60 = 600 \text{ seconds}$$
   $$\text{Throughput} = \frac{N}{T} = \frac{3600}{600} = \mathbf{6.0 \text{ TPS}}$$
3. **Speedup Justification:**
   - Ideal Speedup for $p = 8$ is $S = 8.0$.
   - Since $S = 6.67 < 8.0$, the system demonstrates **Sublinear Speedup** due to network message passing and inter-processor synchronization overhead.

#### Problem 2: Realistic Speedup & Discrepancy Analysis
**Problem Statement:** A database query takes **120 seconds** on a single processor. With **4 processors**, the actual execution time is **35 seconds**.
1. Calculate ideal execution time and ideal speedup.
2. Calculate actual speedup.
3. State why actual speedup is less than ideal speedup.

**Step-by-Step Solution:**
1. **Ideal Values:**
   $$T_{\text{ideal}} = \frac{120}{4} = \mathbf{30\text{ seconds}}, \quad S_{\text{ideal}} = p = \mathbf{4.0}$$
2. **Actual Speedup:**
   $$S_{\text{actual}} = \frac{T_1}{T_p} = \frac{120}{35} \approx \mathbf{3.43}$$
3. **Technical Discrepancy Reasons:**
   - Communication overhead across the 4 processors.
   - Synchronization delays waiting for parallel subqueries to aggregate.
   - Shared disk I/O contention.

---

## 2. Unit V: Data Mining & Warehousing Formulas

> [!note] MSBTE Diploma Exam Scope
> In the MSBTE K-Scheme curriculum (Course 315324), **Correlation and Regression** are tested strictly as conceptual, descriptive topics (identifying redundant attributes and explaining continuous estimation). Hand-calculated statistical table problems (like Pearson's $r$ summations or regression slope derivations) are degree-level math that do **not** appear in MSBTE diploma examinations.
> The **prescribed, high-scoring board numericals** for Unit V are:
> 1. **Classifier Validation (Confusion Matrix: Accuracy, Precision, Recall, Error Rate)**
> 2. **Association Rule Mining (Market Basket: Support & Confidence)**

### 2.1 Classifier Validation: Confusion Matrix & Metrics

![Confusion Matrix Performance Metrics and Formulas](assets/confusion_matrix_metrics.png)

| Actual Class $\downarrow$ / Predicted Class $\rightarrow$ | Predicted Positive | Predicted Negative |
| :--- | :---: | :---: |
| **Actual Positive** | **True Positive ($TP$)** | **False Negative ($FN$)** *(Type II Error)* |
| **Actual Negative** | **False Positive ($FP$)** *(Type I Error)* | **True Negative ($TN$)** |

#### MSBTE Prescribed Performance Metric Formulas:

1. **Total Number of Test Samples ($N$):**
   $$N = TP + TN + FP + FN$$

2. **Classification Accuracy:**
   $$\boxed{\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN} \times 100\% = \frac{TP + TN}{N} \times 100\%}$$

3. **Error Rate (Misclassification Rate):**
   $$\boxed{\text{Error Rate} = \frac{FP + FN}{N} \times 100\% = 100\% - \text{Accuracy}}$$

4. **Precision (Exactness):**
   $$\boxed{\text{Precision} = \frac{TP}{TP + FP} \times 100\%}$$

5. **Recall / Sensitivity (Completeness):**
   $$\boxed{\text{Recall} = \frac{TP}{TP + FN} \times 100\%}$$

---

### 🧮 Solved Unit V Master Confusion Matrix Problem

**Problem:** A spam classification model tested on **500 emails** produced:
- $TP = 180$ (Spam correctly classified as Spam)
- $TN = 280$ (Non-spam correctly classified as Non-spam)
- $FP = 20$ (Non-spam falsely flagged as Spam)
- $FN = 20$ (Spam missed and flagged as Non-spam)

*Calculate Accuracy, Error Rate, Precision, and Recall.*

**Step-by-Step Solution:**
1. **Total Samples:** $N = 180 + 280 + 20 + 20 = 500$
2. **Accuracy:**
   $$\text{Accuracy} = \frac{180 + 280}{500} \times 100\% = \frac{460}{500} \times 100\% = \mathbf{92.0\%}$$
3. **Error Rate:**
   $$\text{Error Rate} = \frac{20 + 20}{500} \times 100\% = \frac{40}{500} \times 100\% = \mathbf{8.0\%}$$
4. **Precision:**
   $$\text{Precision} = \frac{180}{180 + 20} \times 100\% = \frac{180}{200} \times 100\% = \mathbf{90.0\%}$$
5. **Recall:**
   $$\text{Recall} = \frac{180}{180 + 20} \times 100\% = \frac{180}{200} \times 100\% = \mathbf{90.0\%}$$

---

### 2.2 Association Rule Mining: Support & Confidence

![Association Rule Mining: Market Basket Analysis](assets/association_rules_mining.png)

For a transaction database with $N$ total transactions and an association rule $X \implies Y$:

$$\boxed{\text{Support}(X \implies Y) = P(X \cup Y) = \frac{\text{Count}(X \cup Y)}{N} \times 100\%}$$

$$\boxed{\text{Confidence}(X \implies Y) = P(Y \mid X) = \frac{\text{Count}(X \cup Y)}{\text{Count}(X)} \times 100\% = \frac{\text{Support}(X \implies Y)}{\text{Support}(X)} \times 100\%}$$

---

### 🧮 Solved Unit V Master Association Problem

**Problem:** Given a supermarket dataset of **2,000 transactions**:
- Transactions with **Diapers ($D$)**: $500$
- Transactions with **Beer ($B$)**: $400$
- Transactions with **both Diapers and Beer ($D \cup B$)**: $300$

*Calculate Support and Confidence for the rule $D \implies B$ (Diapers $\implies$ Beer).*

**Step-by-Step Solution:**
1. **Support:**
   $$\text{Support}(D \implies B) = \frac{300}{2000} \times 100\% = \mathbf{15.0\%}$$
2. **Confidence:**
   $$\text{Confidence}(D \implies B) = \frac{300}{500} \times 100\% = \mathbf{60.0\%}$$
- **Interpretation:** $15\%$ of all transactions contain both items; when a customer buys Diapers, there is a **$60\%$ probability** that they will also purchase Beer.

---

## 3. Unit IV: MongoDB Aggregation Pipeline Computational Model

### 3.1 Pipeline Computational Semantics & Rules

Unlike traditional relational scalar functions, MongoDB Aggregation evaluates documents sequentially through an ordered pipeline. In MSBTE examinations, questions frequently test **manual pipeline tracing**, where students must compute intermediate and final result sets from given raw documents.

#### 1. Grouping Scope Rules (`$group` Stage)
- **Global Collection Scope (`_id: null`):** Collapses all incoming documents into a single global summary record.
  $$\text{Output Document Count} = 1$$
- **Partitioned Scope (`_id: "$field"`):** Partitions documents into disjoint equivalence classes defined by unique values of `$field`.
  $$\text{Output Document Count} = \text{Count of Unique Values in } \$field$$

#### 2. Accumulator Evaluation Rules
$$\text{Document Count: } \quad \text{count} = \sum_{i=1}^{k} 1 \quad \implies \quad \{ \text{total}: \{ \$sum: 1 \} \}$$
$$\text{Field Summation: } \quad \text{sum} = \sum_{i=1}^{k} x_i \quad \implies \quad \{ \text{totalQty}: \{ \$sum: "\$quantity" \} \}$$
$$\text{Arithmetic Mean: } \quad \bar{x} = \frac{\sum_{i=1}^{k} x_i}{k} \quad \implies \quad \{ \text{averageMarks}: \{ \$avg: "\$marks" \} \}$$
$$\text{Extremes: } \quad x_{\max} = \max(x_1, \dots, x_k), \quad x_{\min} = \min(x_1, \dots, x_k) \quad \implies \quad \{ \$max: "\$marks" \}, \; \{ \$min: "\$marks" \}$$

#### 3. Conditional Projection Expression (`$cond`)
$$\text{Result} = \begin{cases} \text{"Pass"}, & \text{if } marks \ge 40 \\ \text{"Fail"}, & \text{otherwise} \end{cases} \quad \implies \quad \{ \$cond: [ \{ \$gte: ["\$marks", 40] \}, "\text{Pass}", "\text{Fail}" ] \}$$

---

### 🧮 Solved Unit IV Master Pipeline Trace Problem

**Given Collection `students` (4 Documents):**
```json
[
  { "name": "Amit",  "department": "Computer", "marks": 80, "city": "Pune" },
  { "name": "Riya",  "department": "Computer", "marks": 90, "city": "Mumbai" },
  { "name": "Raj",   "department": "IT",       "marks": 70, "city": "Pune" },
  { "name": "Sneha", "department": "IT",       "marks": 85, "city": "Pune" }
]
```

1. **Task 1 — Overall Average Marks (`_id: null`):**
   - **Query (Single global group across all documents):**
     ```javascript
     db.students.aggregate([
         {
             $group: {
                 _id: null,
                 averageMarks: { $avg: "$marks" }
             }
         }
     ]);
     ```
   - **Math & Output:**
     $$\bar{x} = \frac{80 + 90 + 70 + 85}{4} = \frac{325}{4} = \mathbf{81.25} \implies \{ \text{"_id": null, "averageMarks": 81.25} \}$$

2. **Task 2 — Department-Wise Count & Average Marks Sorted Descending:**
   - **Query (`$group` + `$sort`):**
     ```javascript
     db.students.aggregate([
         // Stage 1: Group by department and compute count + average
         {
             $group: {
                 _id: "$department",
                 totalStudents: { $sum: 1 },
                 averageMarks: { $avg: "$marks" }
             }
         },
         // Stage 2: Sort descending by average marks
         {
             $sort: {
                 averageMarks: -1
             }
         }
     ]);
     ```
   - **Math:** `Computer`: count $= 2$, avg $= \frac{80+90}{2} = \mathbf{85.0}$ • `IT`: count $= 2$, avg $= \frac{70+85}{2} = \mathbf{77.5}$.
   - **Output:**
     ```json
     [
       { "_id": "Computer", "totalStudents": 2, "averageMarks": 85.0 },
       { "_id": "IT",       "totalStudents": 2, "averageMarks": 77.5 }
     ]
     ```

3. **Task 3 — Filtered Multi-Stage Trace (`$match` $\rightarrow$ `$group`):**
   - **Query (Filter first, then group):**
     ```javascript
     db.students.aggregate([
         // Stage 1: Discard documents where city is not "Pune"
         {
             $match: {
                 city: "Pune"
             }
         },
         // Stage 2: Group surviving documents by department
         {
             $group: {
                 _id: "$department",
                 studentsFromPune: { $sum: 1 },
                 avgMarks: { $avg: "$marks" }
             }
         }
     ]);
     ```
   - **Trace:** `$match` discards Riya (`Mumbai`), passing 3 docs $\implies$ `Computer`: count $= 1$, avg $= \mathbf{80.0}$; `IT`: count $= 2$, avg $= \mathbf{77.5}$.

---

## 4. Master Formula Summary Table

| Unit | Formula / Metric Name | Mathematical / Query Representation | Key Operational Meaning |
| :--- | :--- | :--- | :--- |
| **[[Unit 2 - Parallel and Distributed Database System|Unit 2]]** | **Throughput** | $\text{Throughput} = \frac{N}{T}$ | $N = \text{Txn Count}, T = \text{Seconds}$ |
| **[[Unit 2 - Parallel and Distributed Database System|Unit 2]]** | **Speedup** | $S = \frac{T_1}{T_p}$ | $T_1 = 1\text{ CPU time}, T_p = p\text{ CPU time}$ |
| **[[Unit 2 - Parallel and Distributed Database System|Unit 2]]** | **Scaleup** | $\text{Scaleup} = \frac{T_1}{T_p}$ | Workload scaled $p \times$ on $p$ CPUs |
| **[[Unit 4 - NoSQL and MongoDB|Unit 4]]** | **Pipeline Document Count** | `{ $count: "total" }` or `{ $sum: 1 }` | Total documents matching pipeline stream |
| **[[Unit 4 - NoSQL and MongoDB|Unit 4]]** | **Aggregation Average** | `{ $avg: "$field" }` $\implies \bar{x} = \frac{\sum x_i}{k}$ | Arithmetic mean computed inside `$group` |
| **[[Unit 4 - NoSQL and MongoDB|Unit 4]]** | **Aggregation Sum** | `{ $sum: "$field" }` $\implies \sum x_i$ | Accumulated total across grouped documents |
| **[[Unit 4 - NoSQL and MongoDB|Unit 4]]** | **Global Aggregation** | `{ $group: { _id: null, ... } }` | Single global summary record ($N_{\text{out}} = 1$) |
| **[[Unit 4 - NoSQL and MongoDB|Unit 4]]** | **Conditional Expression** | `{ $cond: [ { $gte: ["$val", min] }, T, F ] }` | Ternary conditional branching in `$project` |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Correlation & Regression** | Descriptive / Conceptual | Predictive Modeling: Attribute redundancy & trend line |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Accuracy** | $\text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN}$ | $TP, TN, FP, FN$ from Matrix |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Precision** | $\text{Precision} = \frac{TP}{TP+FP}$ | Fraction of relevant instances |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Recall** | $\text{Recall} = \frac{TP}{TP+FN}$ | Fraction of retrieved instances |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Support** | $\text{Support}(X \implies Y) = \frac{\text{Count}(X \cup Y)}{N}$ | Frequency of itemset in all txns |
| **[[Unit 5 - Data Mining and Warehousing|Unit 5]]** | **Confidence** | $\text{Confidence}(X \implies Y) = \frac{\text{Count}(X \cup Y)}{\text{Count}(X)}$ | Conditional probability of $Y$ given $X$ |

---

## 🔗 Vault Navigation
- 🗄️ **Master Map of Content:** [[00 - Advanced Database Management (315324) - Master MOC|Master MOC]]
- ⚡ **Unit 2 (Speedup/Scaleup Theory):** [[Unit 2 - Parallel and Distributed Database System]]
- 🍃 **Unit 4 (MongoDB Aggregation Pipeline):** [[Unit 4 - NoSQL and MongoDB]]
- 🧠 **Unit 5 (Confusion Matrix & Association Rules):** [[Unit 5 - Data Mining and Warehousing]]
- 📝 **Question Bank & Model Answers:** [[MSBTE Important Question Bank & Model Answers]]
- 📅 **Study Schedule:** [[Schedule for W26]]
