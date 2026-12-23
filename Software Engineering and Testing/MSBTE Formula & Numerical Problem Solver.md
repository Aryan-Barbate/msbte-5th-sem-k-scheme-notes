---
title: "MSBTE Formula & Numerical Problem Solver: Software Engineering and Testing (315332)"
course: "Diploma in Computer Engineering / Information Technology"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
subject: "Software Engineering and Testing (SET)"
tags:
  - msbte
  - software-engineering
  - formulas
  - numericals
  - cocomo
  - function-point
  - cpm
  - pert
  - dre
  - defect-density
  - 5th-sem
  - diploma
---

# 🧮 MSBTE Formula & Numerical Problem Solver

> [!abstract] Quick-Reference Numerical Manual & Formula Sheet
> This guide is the definitive mathematical formula cheatsheet and step-by-step numerical problem solver for **Software Engineering and Testing (Course Code: 315332, 5th Sem K-Scheme)**.
> Numericals across Units III and V make up **up to 20 Marks** in the final 70-mark theory paper.
> - **Authoritative Audit Reference:** [[SET - PYQ & Current Syllabus Audit]]
> - **Connected Units:** [[00 - Software Engineering and Testing (315332) - Master MOC|Master MOC]], [[Unit 3 - Software Project Management]], [[Unit 5 - Test and Defect Management]], [[MSBTE Important Question Bank & Model Answers]].

---

## 📑 Master Formula Reference Table

| Formula Category | Exam Weightage & Syllabus Tier | Mathematical Formula | Variables & Units |
| :--- | :---: | :--- | :--- |
| **Unadjusted Function Points (UFP)** | `[Tier 1 Must-Master 6x]` (S26 Q6a, W25 Q2d, S25 Q4d, S24 Q3d, W23 Q3d, S22 Q3c) | $$\mathbf{\text{UFP} = \sum (\text{Count} \times \text{Weight})}$$<br>$$= (\text{EI}\cdot W) + (\text{EO}\cdot W) + (\text{EQ}\cdot W) + (\text{ILF}\cdot W) + (\text{EIF}\cdot W)$$ | Add $(\text{Count} \times \text{Weight})$ for all 5 parameters: $\text{EI, EO, EQ, ILF, EIF}$. |
| **Value Adjustment Factor (VAF)** | `[Tier 1 Must-Master 6x]` (S26 Q6a, W25 Q2d, S25 Q4d, S24 Q3d, W23 Q3d, S22 Q3c) | $$\mathbf{\text{VAF} = 0.65 + (0.01 \times \sum F_i)}$$ | $\sum F_i = \text{TDI}$ (Total Degree of Influence across 14 GSCs, $0 \le \sum F_i \le 70$). |
| **Adjusted Function Points (FP)** | `[Tier 1 Must-Master 6x]` (S26 Q6a, W25 Q2d, S25 Q4d, S24 Q3d, W23 Q3d, S22 Q3c) | $$\mathbf{\text{FP} = \text{UFP} \times \text{VAF}}$$ | $\text{FP}$ = Technology-independent software size metric. |
| **Basic COCOMO: Effort ($E$)** | `[Tier 1 Must-Master 7x]` (S26 Q5b, W25 Q6a, S25 Q5c, W24 Q5c, S24 Q5c, S23 Q5c, S22 Q6c) | $$\mathbf{E = a \times (\text{KLOC})^b}$$ | $E$ in **Person-Months (PM)**; $\text{KLOC} = \frac{\text{LOC}}{1000}$. |
| **Basic COCOMO: Dev Time ($TDEV$)** | `[Tier 1 Must-Master 7x]` (S26 Q5b, W25 Q6a, S25 Q5c, W24 Q5c, S24 Q5c, S23 Q5c, S22 Q6c) | $$\mathbf{TDEV = c \times (E)^d}$$ | $TDEV$ in **Months**. |
| **Basic COCOMO: Staffing ($N$)** | `[Tier 1 Must-Master 7x]` (S26 Q5b, W25 Q6a, S25 Q5c, W24 Q5c, S24 Q5c, S23 Q5c, S22 Q6c) | $$\mathbf{N = \frac{E}{TDEV}}$$ | $N$ in **Persons (Staff Size)**. |
| **Basic COCOMO: Productivity ($P$)** | `[Tier 1 Must-Master 7x]` (S26 Q5b, W25 Q6a, S25 Q5c, W24 Q5c, S24 Q5c, S23 Q5c, S22 Q6c) | $$\mathbf{P = \frac{\text{KLOC}}{E}}$$ | $P$ in **KLOC / PM (or LOC / PM)**. |
| **Total Software Project Cost** | `[Tier 1 Must-Master 7x]` | $$\mathbf{\text{Cost} = E \times \text{Labor Cost per PM}}$$ | Monetary currency (₹ or \$). |
| **Risk Exposure (RE)** | `[Tier 1 High-Yield 5x]` (S26 Q1e, W25 Q1c, W24 Q1d, W23 Q1d, S23 Q1d) | $$\mathbf{\text{RE} = P \times C}$$ | $P$ = Probability ($0 \le P \le 1.0$); $C$ = Impact / Financial Loss. |
| **Timeline / Gantt Chart** | `[Tier 1 Must-Master 6x]` (S26 Q2b, W25 Q5b, W24 Q4e, S24 Q4e, W23 Q4e, S22 Q3d) | $$\mathbf{\text{Duration} = \text{End Day} - \text{Start Day} + 1}$$ | Activity scheduling matrix across 15 days or 5 weeks. |
| **PERT: Expected Activity Duration ($t_e$)** | `[Tier 2 High-Yield]` (S25 Q1g, Syllabus 3.5) | $$\mathbf{t_e = \frac{t_o + 4t_m + t_p}{6}}$$ | $t_o$ = Optimistic, $t_m$ = Most likely, $t_p$ = Pessimistic time. |
| **CPM: Total Float / Slack ($S$)** | `[Tier 2 High-Yield]` (S25 Q1g, Syllabus 3.5) | $$\mathbf{S = LS - ES = LF - EF}$$ | $LS$ = Late Start, $ES$ = Early Start, $LF$ = Late Finish, $EF$ = Early Finish. |
| **Defect Density** | `[Tier 1 Must-Master 5x]` (S26 Q3d, S25 Q4a, W24 Q4b, S23 Q4b, S22 Q4b) | $$\mathbf{\text{Defect Density} = \frac{\text{Total Defects}}{\text{KLOC or FP}}}$$ | Expressed in **Defects / KLOC**. |
| **Defect Removal Efficiency (DRE)** | `[Tier 1 Must-Master 5x]` (S26 Q3d, S25 Q4a, W24 Q4b, S23 Q4b, S22 Q4b) | $$\mathbf{\text{DRE (\%)} = \left( \frac{E}{E + D} \right) \times 100}$$ | $E$ = Internal QA bugs, $D$ = Production client bugs. |
| **Defect Leakage Rate** | `[Tier 1 Must-Master 5x]` | $$\mathbf{\text{Leakage (\%)} = \left( \frac{D}{E + D} \right) \times 100 = 100\% - \text{DRE}}$$ | Percentage of bugs escaping to production. |

---

## 1. Function Point (FP) Analysis — Step-by-Step Solver (Tier 1 Must-Master 6x • S26 Q6a 6M, W25 Q2d 4M, S25 Q4d, S24 Q3d, W23 Q3d, S22 Q3c)

> [!tip] Examiner Tip: FP Calculation Steps
> Function Points measure software functionality from the user's perspective, completely independent of the programming language. Always state the 3 distinct steps: **1. Calculate UFP**, **2. Calculate VAF**, **3. Calculate FP = UFP $\times$ VAF**.

### 1.1 IFPUG Standard Complexity Weight Matrix

| Information Domain Element | Low Complexity | Average Complexity (Standard) | High Complexity |
| :--- | :---: | :---: | :---: |
| **External Inputs (EI)** | 3 | **4** | 6 |
| **External Outputs (EO)** | 4 | **5** | 7 |
| **External Inquiries (EQ)** | 3 | **4** | 6 |
| **Internal Logical Files (ILF)** | 7 | **10** | 15 |
| **External Interface Files (EIF)** | 5 | **7** | 10 |

---

### 1.2 Solved FP Problem 1 (Summer 2026 Q6(a) Archetype — 6 Marks)

> [!example] Problem Statement (MSBTE Summer Exam)
> A software system has the following information domain measurements:
> - Number of user inputs (EI) = **30** (Low complexity, Weight = 3)
> - Number of user outputs (EO) = **20** (Average complexity, Weight = 5)
> - Number of user inquiries (EQ) = **25** (High complexity, Weight = 6)
> - Number of internal files (ILF) = **08** (Average complexity, Weight = 10)
> - Number of external interfaces (EIF) = **04** (High complexity, Weight = 10)
> 
> The project has a **Total Degree of Influence ($\text{TDI} = \sum F_i$) = 42**.
> **Calculate:** (a) Unadjusted Function Points (UFP), (b) Value Adjustment Factor (VAF), and (c) Adjusted Function Points (FP).

**Step-by-Step Solution:**

- **Step 1: Compute weighted counts for Unadjusted Function Points (UFP):**
  - $\text{EI} = 30 \times 3 = 90$
  - $\text{EO} = 20 \times 5 = 100$
  - $\text{EQ} = 25 \times 6 = 150$
  - $\text{ILF} = 8 \times 10 = 80$
  - $\text{EIF} = 4 \times 10 = 40$

  $$\mathbf{\text{UFP}} = 90 + 100 + 150 + 80 + 40 = \mathbf{460}$$

- **Step 2: Calculate Value Adjustment Factor (VAF):**
  $$\mathbf{\text{VAF}} = 0.65 + \left( 0.01 \times \sum F_i \right) = 0.65 + (0.01 \times 42) = 0.65 + 0.42 = \mathbf{1.07}$$

- **Step 3: Calculate Adjusted Function Points (FP):**
  $$\mathbf{\text{FP}} = \text{UFP} \times \text{VAF} = 460 \times 1.07 = \mathbf{492.2 \text{ FP}}$$

---

### 1.3 Solved FP Problem 2: Standard Average Complexity Weights & LOC Conversion (6 Marks Archetype)

> [!example] Problem Statement (MSBTE 6-Mark Numerical Archetype)
> An online examination portal has the following functional requirements:
> - Number of user inputs ($\text{EI}$) = **50**
> - Number of user outputs ($\text{EO}$) = **40**
> - Number of user inquiries ($\text{EQ}$) = **35**
> - Number of internal logical files ($\text{ILF}$) = **06**
> - Number of external interface files ($\text{EIF}$) = **04**
> 
> Assume **Average Complexity** for all five information domain characteristics. The 14 General System Characteristics (GSCs) are rated by the project manager as:
> - 4 factors rated *Significant Influence* (Score = 4)
> - 4 factors rated *Moderate Influence* (Score = 3)
> - 3 factors rated *Average Influence* (Score = 2)
> - 3 factors rated *Minor Influence* (Score = 1)
> 
> **Calculate:**
> 1. Total Degree of Influence ($\text{TDI} = \sum F_i$)
> 2. Unadjusted Function Points ($\text{UFP}$)
> 3. Value Adjustment Factor ($\text{VAF}$)
> 4. Final Adjusted Function Points ($\text{FP}$)
> 5. If the software is implemented in **Java** with an industry expansion factor of **$53 \text{ LOC / FP}$**, estimate the total equivalent software size in **Lines of Code (LOC)** and **KLOC**.

**Step-by-Step Solution:**

- **Step 1: Calculate Total Degree of Influence ($\sum F_i$):**
  $$\sum F_i = (4 \times 4) + (4 \times 3) + (3 \times 2) + (3 \times 1)$$
  $$\sum F_i = 16 + 12 + 6 + 3 = \mathbf{37}$$

- **Step 2: Construct IFPUG Average Complexity Weight Table and Calculate UFP:**

| Information Domain Element | User Count | Average Weight | Weighted Total ($\text{Count} \times \text{Weight}$) |
| :--- | :---: | :---: | :---: |
| **External Inputs (EI)** | 50 | 4 | $50 \times 4 = 200$ |
| **External Outputs (EO)** | 40 | 5 | $40 \times 5 = 200$ |
| **External Inquiries (EQ)** | 35 | 4 | $35 \times 4 = 140$ |
| **Internal Logical Files (ILF)** | 06 | 10 | $6 \times 10 = 60$ |
| **External Interface Files (EIF)** | 04 | 7 | $4 \times 7 = 28$ |
| **TOTAL UNADJUSTED FUNCTION POINTS (UFP)** | | | $\mathbf{\text{UFP} = 200 + 200 + 140 + 60 + 28 = 628}$ |

- **Step 3: Calculate Value Adjustment Factor (VAF):**
  $$\mathbf{\text{VAF}} = 0.65 + (0.01 \times \sum F_i) = 0.65 + (0.01 \times 37) = 0.65 + 0.37 = \mathbf{1.02}$$

- **Step 4: Calculate Adjusted Function Points (FP):**
  $$\mathbf{\text{FP}} = \text{UFP} \times \text{VAF} = 628 \times 1.02 = \mathbf{640.56 \text{ FP}}$$

- **Step 5: Estimate Software Size in LOC and KLOC for Java:**
  $$\text{Total LOC} = \text{FP} \times \text{LOC per FP} = 640.56 \times 53 = \mathbf{33,949.68 \approx 33,950 \text{ LOC}}$$
  $$\text{Total KLOC} = \frac{\text{Total LOC}}{1000} = \frac{33950}{1000} = \mathbf{33.95 \text{ KLOC}}$$

---

### 1.4 Solved FP Problem 3: Team Productivity & Cost per Function Point (4/6 Marks)

> [!example] Problem Statement
> A software development house completed an e-commerce platform measured at **$750 \text{ FP}$**. The project was delivered in **10 calendar months** by a dedicated team of **6 full-time software engineers**. The total burdened cost of development was **₹45,00,000**.
> **Calculate:**
> 1. Total Project Effort in Person-Months ($\text{PM}$)
> 2. Team Productivity in $\text{FP / PM}$
> 3. Effort required per Function Point ($\text{PM / FP}$)
> 4. Financial Cost per Function Point ($\text{₹ / FP}$)

**Step-by-Step Solution:**

- **Step 1: Calculate Total Effort ($E$):**
  $$\text{Effort } (E) = \text{Team Size} \times \text{Duration (Months)} = 6 \text{ Persons} \times 10 \text{ Months} = \mathbf{60 \text{ Person-Months (PM)}}$$

- **Step 2: Calculate Team Productivity ($P$):**
  $$\text{Productivity} = \frac{\text{Total Function Points}}{\text{Total Effort (PM)}} = \frac{750 \text{ FP}}{60 \text{ PM}} = \mathbf{12.50 \text{ FP / PM}}$$

- **Step 3: Calculate Effort Required per Function Point:**
  $$\text{Effort per FP} = \frac{\text{Total Effort}}{\text{Total FP}} = \frac{60 \text{ PM}}{750 \text{ FP}} = \mathbf{0.08 \text{ PM / FP}} \quad (\text{or } 0.08 \times 160 \text{ hrs} \approx \mathbf{12.8 \text{ Hours / FP}})$$

- **Step 4: Calculate Cost per Function Point:**
  $$\text{Cost per FP} = \frac{\text{Total Project Cost}}{\text{Total Function Points}} = \frac{₹45,00,000}{750 \text{ FP}} = \mathbf{₹6,000 \text{ per FP}}$$

---

## 2. COCOMO Estimation Model — Step-by-Step Solver (Tier 1 Must-Master 7x • S26 Q5(b) 6M, W25 Q6(a) 6M, S25 Q5(c) 6M, W24 Q5(c) 6M, S24 Q5(c) 6M, S23 Q5(c) 6M, S22 Q6(c) 6M)

> [!tip] Examiner Tip: Complete COCOMO Metric Suite
> Across 7 confirmed board exam sessions (`S26, W25, S25, W24, S24, S23, S22`), examiners tested all 3 project modes (**Organic, Semi-Detached, Embedded**) and the complete 4-metric suite: **Effort ($E$)**, **Development Time ($TDEV$)**, **Average Staff Size ($N$)**, and **Productivity ($P$)**. Always calculate $N$ and $P$ and box your answers with engineering units!

### 2.1 Basic COCOMO Empirical Model Coefficients

| Project Mode | $a$ | $b$ | $c$ | $d$ | Typical Project Characteristics |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Organic** | **2.4** | **1.05** | **2.5** | **0.38** | Small team, familiar environment, well-understood requirements ($< 50 \text{ KLOC}$). |
| **Semi-Detached** | **3.0** | **1.12** | **2.5** | **0.35** | Medium team, mixed experience, moderate hardware/system constraints ($50 - 300 \text{ KLOC}$). |
| **Embedded** | **3.6** | **1.20** | **2.5** | **0.32** | Extreme constraints, complex hardware/firmware, safety-critical ($> 300 \text{ KLOC}$). |

---

### 2.2 Solved COCOMO Problem 1: Embedded Mode (Winter 2025 Q6(a) Board Numerical — 6 Marks)

> [!example] Real MSBTE Board Problem Statement (Winter 2025 Q6(a))
> *Assume estimated size of software is **800 KLOC**. Use basic COCOMO to calculate: (i) Effort, (ii) Development time, (iii) Average staff size, (iv) Productivity. Consider project is developed under **Embedded system**.*

**Step-by-Step Solution:**

- **Given Parameters:**
  - Size = **800 KLOC**
  - Mode = **Embedded Mode**
  - Basic COCOMO Empirical Coefficients: $a = 3.6,\; b = 1.20,\; c = 2.5,\; d = 0.32$

- **Step 1: Calculate Total Effort ($E$):**
  $$E = a \times (\text{KLOC})^b = 3.6 \times (800)^{1.20}$$
  $$(800)^{1.20} = 3045.847$$
  $$E = 3.6 \times 3045.847 = \mathbf{10,965.05 \text{ Person-Months (PM)}}$$

- **Step 2: Calculate Development Time ($TDEV$):**
  $$TDEV = c \times (E)^d = 2.5 \times (10965.05)^{0.32}$$
  $$(10965.05)^{0.32} = 19.624$$
  $$TDEV = 2.5 \times 19.624 = \mathbf{49.06 \text{ Months}}$$

- **Step 3: Calculate Average Staff Size ($N$):**
  $$N = \frac{E}{TDEV} = \frac{10965.05}{49.06} = 223.50 \approx \mathbf{224 \text{ Persons}}$$
  *(Staff size is always rounded to the next whole person).*

- **Step 4: Calculate Team Productivity ($P$):**
  $$P = \frac{\text{KLOC}}{E} = \frac{800}{10965.05} = \mathbf{0.0730 \text{ KLOC/PM}} \quad \left( \text{or } \frac{800,000}{10965.05} = \mathbf{72.96 \text{ LOC/PM}} \right)$$

---

### 2.3 Solved COCOMO Problem 2: Organic & Semi-Detached Modes (Summer 2026 Q5(b) Board Numerical — 6 Marks)

> [!example] Real MSBTE Board Problem Statement (Summer 2026 Q5(b))
> *Use COCOMO model to calculate: (i) Effort, (ii) Development time. If estimated size of project is **500 KLOC** using **Organic** and **Semi-detached mode**.*

**Step-by-Step Solution:**

- **Given Parameters:**
  - Size = **500 KLOC**

- **Case A: Organic Mode ($a = 2.4,\; b = 1.05,\; c = 2.5,\; d = 0.38$):**
  - **1. Effort ($E$):**
    $$E = a \times (\text{KLOC})^b = 2.4 \times (500)^{1.05}$$
    $$(500)^{1.05} = 682.213$$
    $$E = 2.4 \times 682.213 = \mathbf{1,637.31 \text{ Person-Months (PM)}}$$
  - **2. Development Time ($TDEV$):**
    $$TDEV = c \times (E)^d = 2.5 \times (1637.31)^{0.38}$$
    $$(1637.31)^{0.38} = 16.649$$
    $$TDEV = 2.5 \times 16.649 = \mathbf{41.62 \text{ Months}}$$

- **Case B: Semi-Detached Mode ($a = 3.0,\; b = 1.12,\; c = 2.5,\; d = 0.35$):**
  - **1. Effort ($E$):**
    $$E = a \times (\text{KLOC})^b = 3.0 \times (500)^{1.12}$$
    $$(500)^{1.12} = 1054.013$$
    $$E = 3.0 \times 1054.013 = \mathbf{3,162.04 \text{ Person-Months (PM)}}$$
  - **2. Development Time ($TDEV$):**
    $$TDEV = c \times (E)^d = 2.5 \times (3162.04)^{0.35}$$
    $$(3162.04)^{0.35} = 16.787$$
    $$TDEV = 2.5 \times 16.787 = \mathbf{41.97 \text{ Months}}$$

---

### 2.4 Solved COCOMO Problem 3: Raw LOC Conversion, Three-Mode Comparison, and Cost Estimation (6 Marks Archetype)

> [!example] Problem Statement (Comprehensive Master Numerical)
> A software development company is bidding on a municipal governance management system. The size of the application is estimated at **$150,000 \text{ LOC}$**.
> **Calculate:**
> 1. Size in KLOC.
> 2. Effort ($E$), Development Time ($TDEV$), Average Staff Size ($N$), and Productivity ($P$) under:
>    - (a) **Organic Mode**
>    - (b) **Semi-Detached Mode**
>    - (c) **Embedded Mode**
> 3. If an average software engineer costs **₹75,000 per person-month**, calculate the **Total Development Cost** in Indian Rupees for all three modes.

**Step-by-Step Solution:**

- **Step 1: Convert raw LOC to KLOC:**
  $$\mathbf{\text{KLOC}} = \frac{\text{LOC}}{1000} = \frac{150,000}{1000} = \mathbf{150 \text{ KLOC}}$$

- **Step 2: Calculate for Organic Mode ($a = 2.4,\; b = 1.05,\; c = 2.5,\; d = 0.38$):**
  - Effort: $E = 2.4 \times (150)^{1.05} = 2.4 \times 194.275 = \mathbf{466.26 \text{ PM}}$
  - Duration: $TDEV = 2.5 \times (466.26)^{0.38} = 2.5 \times 10.276 = \mathbf{25.69 \text{ Months}}$
  - Staff: $N = \frac{466.26}{25.69} = 18.15 \approx \mathbf{19 \text{ Persons}}$
  - Productivity: $P = \frac{150,000}{466.26} = \mathbf{321.71 \text{ LOC / PM}}$
  - Total Cost: $\text{Cost} = 466.26 \times ₹75,000 = \mathbf{₹3,49,69,500 \text{ (₹3.50 Crore)}}$

- **Step 3: Calculate for Semi-Detached Mode ($a = 3.0,\; b = 1.12,\; c = 2.5,\; d = 0.35$):**
  - Effort: $E = 3.0 \times (150)^{1.12} = 3.0 \times 277.625 = \mathbf{832.88 \text{ PM}}$
  - Duration: $TDEV = 2.5 \times (832.88)^{0.35} = 2.5 \times 10.514 = \mathbf{26.29 \text{ Months}}$
  - Staff: $N = \frac{832.88}{26.29} = 31.68 \approx \mathbf{32 \text{ Persons}}$
  - Productivity: $P = \frac{150,000}{832.88} = \mathbf{180.10 \text{ LOC / PM}}$
  - Total Cost: $\text{Cost} = 832.88 \times ₹75,000 = \mathbf{₹6,24,66,000 \text{ (₹6.25 Crore)}}$

- **Step 4: Calculate for Embedded Mode ($a = 3.6,\; b = 1.20,\; c = 2.5,\; d = 0.32$):**
  - Effort: $E = 3.6 \times (150)^{1.20} = 3.6 \times 414.288 = \mathbf{1,491.44 \text{ PM}}$
  - Duration: $TDEV = 2.5 \times (1491.44)^{0.32} = 2.5 \times 10.292 = \mathbf{25.73 \text{ Months}}$
  - Staff: $N = \frac{1491.44}{25.73} = 57.97 \approx \mathbf{58 \text{ Persons}}$
  - Productivity: $P = \frac{150,000}{1491.44} = \mathbf{100.57 \text{ LOC / PM}}$
  - Total Cost: $\text{Cost} = 1491.44 \times ₹75,000 = \mathbf{₹11,18,58,000 \text{ (₹11.19 Crore)}}$

- **Step 5: Master Comparative Summary Matrix:**

| Mode | Size | Effort ($E$) | Duration ($TDEV$) | Staff ($N$) | Productivity ($P$) | Total Budget Cost (₹) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Organic** | 150 KLOC | **466.26 PM** | **25.69 Mo** | **19 Persons** | **321.71 LOC/PM** | **₹3,49,69,500** |
| **Semi-Detached** | 150 KLOC | **832.88 PM** | **26.29 Mo** | **32 Persons** | **180.10 LOC/PM** | **₹6,24,66,000** |
| **Embedded** | 150 KLOC | **1491.44 PM** | **25.73 Mo** | **58 Persons** | **100.57 LOC/PM** | **₹11,18,58,000** |

---

### 2.5 Solved COCOMO Problem 4: Intermediate COCOMO with Cost Drivers (EAF) (4/6 Marks)

> [!example] Problem Statement
> A software project of size **$40 \text{ KLOC}$** is being developed in **Organic Mode** ($a_i = 3.2,\; b_i = 1.05,\; c = 2.5,\; d = 0.38$). The project manager has identified the following Cost Driver Effort Multipliers:
> - High Analyst Capability ($\text{ACAP}$) = **0.85**
> - High System Reliability Requirement ($\text{RELY}$) = **1.15**
> - Complex Database Size ($\text{DATA}$) = **1.08**
> - High Use of Software Modern Tools ($\text{TOOL}$) = **0.91**
> 
> **Calculate:**
> 1. Effort Adjustment Factor ($\text{EAF}$)
> 2. Nominal Effort ($E_{\text{nom}}$)
> 3. Adjusted Actual Effort ($E_{\text{adj}}$)
> 4. Development Time ($TDEV$)

**Step-by-Step Solution:**

- **Step 1: Calculate Effort Adjustment Factor (EAF):**
  $$\mathbf{\text{EAF}} = \prod_{i=1}^{n} \text{EM}_i = 0.85 \times 1.15 \times 1.08 \times 0.91 = \mathbf{0.961}$$

- **Step 2: Calculate Nominal Effort ($E_{\text{nom}}$):**
  $$E_{\text{nom}} = a_i \times (\text{KLOC})^{b_i} = 3.2 \times (40)^{1.05}$$
  $$(40)^{1.05} = 48.089$$
  $$\mathbf{E_{\text{nom}}} = 3.2 \times 48.089 = \mathbf{153.88 \text{ Person-Months (PM)}}$$

- **Step 3: Calculate Adjusted Actual Effort ($E_{\text{adj}}$):**
  $$\mathbf{E_{\text{adj}}} = E_{\text{nom}} \times \text{EAF} = 153.88 \times 0.961 = \mathbf{147.88 \text{ Person-Months (PM)}}$$

- **Step 4: Calculate Adjusted Development Time ($TDEV$):**
  $$\mathbf{TDEV} = c \times (E_{\text{adj}})^d = 2.5 \times (147.88)^{0.38} = 2.5 \times 6.669 = \mathbf{16.67 \text{ Months}}$$

---

## 3. Project Scheduling: Timeline / Gantt Chart (Tier 1 Must-Master 6x • S26 Q2(b) 4M, W25 Q5(b) 4M, W24 Q4(e) 4M, S24 Q4(e) 4M, W23 Q4(e) 4M, S22 Q3(d) 4M)

> [!important] MSBTE Diploma Scheduling Examination Standard
> Timeline Charts (Gantt Charts) are the dominant 4M/6M scheduling design questions with **6 confirmed appearances** (`S26, W25, W24, S24, W23, S22`). Always illustrate clear sequential dependencies, parallel tracks, and milestones across the specified duration.

### 3.1 Solved 15-Day SDLC Timeline Chart (Summer 2026 Q2(b) Board Question — 4 Marks)

> [!example] Problem Statement (Summer 2026 Q2(b))
> Prepare a 15-day timeline chart (Gantt chart) for software development of a software project. Consider standard SDLC framework activities with dependencies.

```text
ACTIVITY / TASK          | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10| D11| D12| D13| D14| D15| MILESTONE
-------------------------+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+-----------------
1. Requirement Gathering | == | == |    |    |    |    |    |    |    |    |    |    |    |    |    | M1: SRS Sign-off
2. System & DB Design    |    |    | == | == | == |    |    |    |    |    |    |    |    |    |    | M2: Design Freeze
3. Coding & Construction |    |    |    |    |    | == | == | == | == | == |    |    |    |    |    | M3: Code Freeze
4. Testing & QA (STLC)   |    |    |    |    |    |    |    |    |    |    | == | == | == |    |    | M4: TSR Approval
5. Deployment & UAT Demo |    |    |    |    |    |    |    |    |    |    |    |    |    | == | == | M5: Client Acceptance
```

- **Examiner Scoring Rules (4/4 Marks):**
  1. Clearly show sequential dependencies (Design starts after Requirements; Testing starts after Coding).
  2. Clearly mark milestone indicators ($M_1$ through $M_5$).
  3. Include all 5 primary SDLC phases across the specified 15-day timeline.

---

### 3.2 Solved 4-Week / 30-Day Project Timeline Chart with Concurrent Tracks (4/6 Marks Archetype)

> [!example] Problem Statement (MSBTE 6-Mark Scheduling Archetype)
> A software company has 4 weeks (30 days) to develop and deploy a college portal. Construct a Timeline Chart showing parallel frontend and backend engineering, QA testing cycles, and client review milestones.

```text
SDLC PHASE & TASKS        | W1 (Days 1-7) | W2 (Days 8-14)| W3 (Days 15-21)| W4 (Days 22-30)| MILESTONE
--------------------------+---------------+---------------+----------------+----------------+--------------------
1. Req. Inception & SRS   | [===========] |               |                |                | M1: SRS Sign-off (Day 7)
2. DB Architecture & ERD  |               | [=====]       |                |                | M2: DB Schema Approved
3. Backend API Services   |               |   [=========] | [=====]        |                | 
4. Frontend UI Components |               |       [=====] | [==========]   |                | M3: Code Freeze (Day 21)
5. Integration & QA STLC  |               |               |     [========] | [=====]        | M4: TSR Sign-off (Day 26)
6. Security & UAT Fixes   |               |               |                |   [======]     | 
7. Production Deployment  |               |               |                |        [=====] | M5: Go-Live (Day 30)
```

- **Critical Concurrent Principles:**
  - **Parallel Development:** Backend API Services (Task 3) and Frontend UI Components (Task 4) run concurrently during Weeks 2 and 3.
  - **Early QA Ingestion:** Integration & QA testing starts on Day 18 before all UI components are completely finished.

---

## 4. Software Quality & Defect Metrics Solver (Tier 1 Must-Master 5x • S26 Q3(d) 4M, S25 Q4(a), W24 Q4(b), S23 Q4(b), S22 Q4(b))

### 4.1 Solved Defect Density, DRE & Defect Leakage Rate Problem

> [!example] Problem Statement (MSBTE Summer Exam Archetype)
> An enterprise banking software release of size **$60 \text{ KLOC}$** completed full testing cycles:
> - Defects discovered and resolved internally during QA testing ($E$) = **$240 \text{ defects}$**.
> - Defects reported by end-users and banking staff during the first 3 months in live production ($D$) = **$30 \text{ defects}$**.
> 
> **Calculate:**
> 1. Internal QA Defect Density (Defects / KLOC)
> 2. Total System Defect Density (Defects / KLOC)
> 3. Defect Removal Efficiency (DRE %)
> 4. Defect Leakage Rate (%)

**Step-by-Step Solution:**

- **Step 1: Calculate Internal QA Defect Density:**
  $$\mathbf{\text{Internal Defect Density}} = \frac{E}{\text{KLOC}} = \frac{240 \text{ Defects}}{60 \text{ KLOC}} = \mathbf{4.0 \text{ Defects / KLOC}}$$

- **Step 2: Calculate Total System Defect Density:**
  $$\text{Total Defects} = E + D = 240 + 30 = \mathbf{270 \text{ Defects}}$$
  $$\mathbf{\text{Total Defect Density}} = \frac{270 \text{ Defects}}{60 \text{ KLOC}} = \mathbf{4.5 \text{ Defects / KLOC}}$$

- **Step 3: Calculate Defect Removal Efficiency (DRE):**
  $$\mathbf{\text{DRE (\%)}} = \left( \frac{E}{E + D} \right) \times 100 = \left( \frac{240}{240 + 30} \right) \times 100 = \left( \frac{240}{270} \right) \times 100 = \mathbf{88.89\%}$$

- **Step 4: Calculate Defect Leakage Rate (%):**
  $$\mathbf{\text{Defect Leakage Rate (\%)}} = \left( \frac{D}{E + D} \right) \times 100 = \left( \frac{30}{270} \right) \times 100 = \mathbf{11.11\%}$$
  *(Verification check: $\text{DRE} + \text{Leakage Rate} = 88.89\% + 11.11\% = \mathbf{100.00\%} \quad \checkmark$)*

---

### 4.2 Solved Multi-Phase Defect Removal Efficiency (DRE) Across SDLC (6 Marks Archetype)

> [!example] Problem Statement (Examiner 6-Mark Defect Metric Numerical)
> A software team records defects found in each software engineering phase before delivery to the subsequent phase:
> 1. Requirements Review: **$35 \text{ defects}$** found; **$5 \text{ defects}$** slipped through to Architecture Design.
> 2. Design Review: **$45 \text{ defects}$** found; **$8 \text{ defects}$** slipped through to Coding.
> 3. Code Inspection & Unit Testing: **$90 \text{ defects}$** found; **$15 \text{ defects}$** slipped through to System Testing.
> 4. System Testing: **$60 \text{ defects}$** found; **$6 \text{ defects}$** escaped to Live Production.
> 
> **Calculate:**
> (a) Phase-wise DRE for Requirements, Design, Coding, and System Testing.
> (b) Overall System DRE from Inception to Production.

**Step-by-Step Solution:**

- **Formula for Phase-wise DRE:**
  $$\text{DRE}_i = \frac{E_i}{E_i + D_{i+1}} \times 100\%$$
  *(where $E_i$ = defects caught during phase $i$, $D_{i+1}$ = defects of phase $i$ that leaked into subsequent phases).*

- **Step 1: Calculate Phase-wise DRE:**
  - **Requirements Review DRE:**
    $$\text{DRE}_{\text{Req}} = \frac{35}{35 + 5} \times 100\% = \frac{35}{40} \times 100\% = \mathbf{87.50\%}$$
  - **Design Review DRE:**
    $$\text{DRE}_{\text{Design}} = \frac{45}{45 + 8} \times 100\% = \frac{45}{53} \times 100\% = \mathbf{84.91\%}$$
  - **Code Construction DRE:**
    $$\text{DRE}_{\text{Code}} = \frac{90}{90 + 15} \times 100\% = \frac{90}{105} \times 100\% = \mathbf{85.71\%}$$
  - **System Testing DRE:**
    $$\text{DRE}_{\text{Test}} = \frac{60}{60 + 6} \times 100\% = \frac{60}{66} \times 100\% = \mathbf{90.91\%}$$

- **Step 2: Calculate Overall End-to-End System DRE:**
  - Total Defects caught internally before release:
    $$E_{\text{total}} = 35 + 45 + 90 + 60 = \mathbf{230 \text{ Defects}}$$
  - Total Defects that reached Live Production:
    $$D_{\text{prod}} = \mathbf{6 \text{ Defects}}$$
  - Overall System DRE:
    $$\mathbf{\text{System DRE}} = \frac{E_{\text{total}}}{E_{\text{total}} + D_{\text{prod}}} \times 100\% = \frac{230}{230 + 6} \times 100\% = \frac{230}{236} \times 100\% = \mathbf{97.46\%}$$

---

## 5. CPM & PERT Project Scheduling Solver (Tier 2 High-Yield • S25 Q1(g), Syllabus §3.5)

> [!tip] Syllabus Connection: Unit III §3.5
> Project scheduling techniques CPM (Critical Path Method) and PERT (Program Evaluation and Review Technique) appeared in **S25 (22413) Q1(g)** and are explicitly prescribed under Unit III §3.5.

### 5.1 PERT Three-Time Estimate Formula
In PERT, activity duration is modeled as a Beta probability distribution derived from three time estimates:
$$\mathbf{t_e = \frac{t_o + 4t_m + t_p}{6}}$$
$$\mathbf{\sigma^2 = \left( \frac{t_p - t_o}{6} \right)^2}$$
- **$t_o$ (Optimistic Time):** Minimum possible time if everything proceeds exceptionally well.
- **$t_m$ (Most Likely Time):** Best estimate of normal duration under ordinary working conditions.
- **$t_p$ (Pessimistic Time):** Maximum possible time if major delays or complications occur.

### 5.2 CPM Critical Path & Float (Slack) Equations
For any activity in a project network:
- **Early Finish (EF):** $EF = ES + \text{Duration}$
- **Late Start (LS):** $LS = LF - \text{Duration}$
- **Total Float / Slack ($S$):**
  $$\mathbf{S = LS - ES = LF - EF}$$
- **Critical Path:** The longest path of dependent activities connecting start to finish; all activities on the critical path have **Zero Float ($S = 0$)**. Any delay on the critical path directly delays project completion!

### 5.3 Solved Mini PERT Problem (Calculate Expected Time)
> [!example] Solved PERT Example:
> An activity has optimistic time $t_o = 4 \text{ days}$, most likely time $t_m = 7 \text{ days}$, and pessimistic time $t_p = 16 \text{ days}$. Calculate the expected duration $t_e$ and variance $\sigma^2$.
> 
> **Solution:**
> $$t_e = \frac{4 + 4(7) + 16}{6} = \frac{4 + 28 + 16}{6} = \frac{48}{6} = \mathbf{8 \text{ days}}$$
> $$\sigma^2 = \left( \frac{16 - 4}{6} \right)^2 = \left( \frac{12}{6} \right)^2 = (2)^2 = \mathbf{4 \text{ days}^2}$$

---

### 5.4 Solved Multi-Activity PERT Project Network Problem (6 Marks Archetype)

> [!example] Problem Statement (Comprehensive PERT Numerical)
> A software development project has 5 sequential and parallel activities. The estimated times in days are given below:
> 
> | Activity | Predecessor | Optimistic ($t_o$) | Most Likely ($t_m$) | Pessimistic ($t_p$) |
> | :---: | :---: | :---: | :---: | :---: |
> | **A (Requirements)** | — | 2 | 5 | 8 |
> | **B (System Design)** | A | 3 | 6 | 9 |
> | **C (DB Design)** | A | 2 | 4 | 6 |
> | **D (Coding)** | B, C | 4 | 7 | 16 |
> | **E (Testing)** | D | 2 | 5 | 8 |
> 
> **Calculate:**
> 1. Expected duration ($t_e$) and Variance ($\sigma^2$) for each activity.
> 2. Identify the Critical Path and calculate the Total Expected Project Completion Time ($T_e$).
> 3. Calculate Project Standard Deviation ($\sigma_{\text{proj}}$).

**Step-by-Step Solution:**

- **Step 1: Compute $t_e$ and $\sigma^2$ for all activities:**

| Activity | $t_o$ | $t_m$ | $t_p$ | Expected Time $t_e = \frac{t_o + 4t_m + t_p}{6}$ | Variance $\sigma^2 = \left(\frac{t_p - t_o}{6}\right)^2$ |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **A** | 2 | 5 | 8 | $t_e = \frac{2 + 20 + 8}{6} = \frac{30}{6} = \mathbf{5.0 \text{ days}}$ | $\sigma^2 = \left(\frac{8-2}{6}\right)^2 = (1)^2 = \mathbf{1.0}$ |
| **B** | 3 | 6 | 9 | $t_e = \frac{3 + 24 + 9}{6} = \frac{36}{6} = \mathbf{6.0 \text{ days}}$ | $\sigma^2 = \left(\frac{9-3}{6}\right)^2 = (1)^2 = \mathbf{1.0}$ |
| **C** | 2 | 4 | 6 | $t_e = \frac{2 + 16 + 6}{6} = \frac{24}{6} = \mathbf{4.0 \text{ days}}$ | $\sigma^2 = \left(\frac{6-2}{6}\right)^2 = (0.67)^2 = \mathbf{0.44}$ |
| **D** | 4 | 7 | 16 | $t_e = \frac{4 + 28 + 16}{6} = \frac{48}{6} = \mathbf{8.0 \text{ days}}$ | $\sigma^2 = \left(\frac{16-4}{6}\right)^2 = (2)^2 = \mathbf{4.0}$ |
| **E** | 2 | 5 | 8 | $t_e = \frac{2 + 20 + 8}{6} = \frac{30}{6} = \mathbf{5.0 \text{ days}}$ | $\sigma^2 = \left(\frac{8-2}{6}\right)^2 = (1)^2 = \mathbf{1.0}$ |

- **Step 2: Identify Paths and Critical Path:**
  - **Path 1:** $A \to B \to D \to E = 5.0 + 6.0 + 8.0 + 5.0 = \mathbf{24.0 \text{ Days}}$
  - **Path 2:** $A \to C \to D \to E = 5.0 + 4.0 + 8.0 + 5.0 = \mathbf{22.0 \text{ Days}}$
  - **Critical Path:** **$\mathbf{A \to B \to D \to E}$** (Longest path duration).
  - **Total Expected Project Duration ($T_e$):** $\mathbf{24.0 \text{ Days}}$.

- **Step 3: Calculate Project Variance and Standard Deviation:**
  $$\sigma^2_{\text{proj}} = \sum \sigma^2_{\text{critical activities}} = \sigma^2_A + \sigma^2_B + \sigma^2_D + \sigma^2_E$$
  $$\sigma^2_{\text{proj}} = 1.0 + 1.0 + 4.0 + 1.0 = \mathbf{7.0 \text{ days}^2}$$
  $$\mathbf{\sigma_{\text{proj}}} = \sqrt{7.0} = \mathbf{2.65 \text{ Days}}$$

---

## 6. Exam Tips for Scoring Full Marks in MSBTE Numericals

1. **Always Write the General Formula First:** MSBTE marking schemes allocate 1 to 2 marks specifically for stating the general algebraic equation with correct variable names before plugging in values.
2. **Double-Check KLOC Conversions:** If the question states size in lines of code (e.g., $45,000 \text{ LOC}$), explicitly show the conversion:
   $$\text{KLOC} = \frac{\text{LOC}}{1000} = \frac{45000}{1000} = 45 \text{ KLOC}$$
   *Direct substitution of $45000$ into the exponential formula will completely destroy your calculation!*
3. **Explicitly State Appropriate Engineering Units:**
   - Effort $\to$ `Person-Months (PM)`
   - Development Time $\to$ `Months`
   - Staff Size $\to$ `Persons`
   - Productivity $\to$ `KLOC / PM` or `LOC / PM`
   - Function Points $\to$ `FP`
   - Duration $\to$ `Days` or `Weeks`
   - Defect Density $\to$ `Defects / KLOC`
   - DRE & Leakage $\to$ `%`
4. **Round Off Realistically:** Average staff size $N$ must always be rounded up to the nearest whole integer (e.g., $6.59 \approx 7 \text{ Persons}$) because humans cannot be fractionalized.
5. **Draw Clear Step-by-Step Tables:** For Function Point Analysis, always present the $5 \times 3$ information domain complexity table with explicit multiplications and row totals.

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
- 🧪 **UML & Testing Practical Manual:** [[Software Engineering and Testing/Software Testing & UML Practical Manual|Software Testing & UML Practical Manual]]
