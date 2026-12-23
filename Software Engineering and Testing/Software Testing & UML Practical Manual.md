---
title: "Software Testing & UML Practical Manual (315332)"
course: "MSBTE Diploma (Computer Engineering / Information Technology)"
course_code: "315332"
semester: "5th Semester"
scheme: "K-Scheme"
tags:
  - msbte
  - practical-manual
  - uml
  - software-testing
  - selenium
  - test-cases
  - dfd
  - defect-report
  - 5th-sem
  - diploma
---

# 🧪 Software Testing & UML Practical Manual

---

## 📑 Laboratory Experiments Index (MSBTE Practical Curriculum)

| Lab # | Experiment Title | LLO | CO | Status |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Problem Statement & Project Scope Definition | LLO 1.1 | CO1 | Mandatory (*) |
| 2 | Process Model Selection & Task Definition | LLO 2.1 | CO1 | Mandatory (*) |
| 3 | Requirements Gathering & SRS Document | LLO 3.1, 3.2 | CO2 | Mandatory (*) |
| 4 | Use Case Diagram Design | LLO 4.2 | CO2 | Mandatory (*) |
| 5 | Activity Diagram & Decision Table | LLO 5.1, 5.2 | CO2 | Mandatory (*) |
| 6 | DFD Level 0, 1, 2 | LLO 6.1 | CO2 | Mandatory (*) |
| 7 | Class, Sequence & Collaboration Diagrams | LLO 7.1–7.3 | CO2 | Mandatory (*) |
| 8 | Function Point Size Estimation | LLO 8.1 | CO3 | Mandatory (*) |
| 9 | COCOMO / COCOMO II Cost Estimation | LLO 9.1 | CO3 | Mandatory (*) |
| 10 | Risk Identification & RMMM Plan | LLO 10.1, 10.2 | CO3 | Mandatory (*) |
| 11 | CPM / PERT Scheduling | LLO 11.1 | CO3 | Mandatory (*) |
| 12 | Timeline / Gantt Chart | LLO 12.1 | CO3 | Mandatory (*) |
| 13 | Functional Test Case Design | LLO 13.1 | CO4 | Mandatory (*) |
| 14 | Control Statement Test Cases | LLO 14.1 | CO4 | Mandatory (*) |
| 15 | Web Page Testing | LLO 15.1 | CO4 | Mandatory (*) |
| 16 | GUI Testing (E-Commerce Login) | LLO 16.1 | CO4 | Mandatory (*) |
| 17 | Test Plan — Standalone Application | LLO 17.1 | CO5 | Mandatory (*) |
| 18 | Test Plan — Web Application | LLO 18.1 | CO5 | Mandatory (*) |
| 19 | Defect Report (Login Functionality) | LLO 19.1 | CO5 | Mandatory (*) |
| 20 | Automation Tool Test Execution | LLO 20.1 | CO5 | Mandatory (*) |

---

## 1. Practical 1: UML Use Case Diagram Design

### 1.1 Problem Statement: Library Management System
Design a UML Use Case diagram for a college library management system with three main actors: **Student**, **Librarian**, and **Administrator**.

```mermaid
flowchart TD
    subgraph LibrarySystem ["🏢 Library Management System"]
        UC1(["🔐 Login & Auth"])
        UC2(["🔍 Search Catalog"])
        UC3(["📖 Reserve Book"])
        UC4(["📤 Issue Book"])
        UC5(["📥 Return Book"])
        UC6(["💰 Calculate Overdue Fine"])
        UC7(["🆔 Verify Student Eligibility"])
        UC8(["📚 Manage Book Inventory"])
        UC9(["📊 Generate Monthly Reports"])
    end

    Student[👤 Student] --> UC1
    Student --> UC2
    Student --> UC3

    Librarian[👤 Librarian] --> UC1
    Librarian --> UC4
    Librarian --> UC5
    Librarian --> UC8

    Admin[👤 Administrator] --> UC1
    Admin --> UC9

    UC4 -.->|"«include»"| UC7
    UC5 -.->|"«extend»"| UC6
```

> [!tip] Standard UML Use Case Diagram (Library Management System)
> ![UML Use Case Diagram - Library Management System](assets/use-case-library-management.png)
> *(Fig 1.1: Complete UML Use Case Diagram for Library Management System showing Actors, System Boundary, Use Cases, `<<include>>`, and `<<extend>>` relationships)*

> [!note] Textbook Historical Reference Diagram (Pressman SafeHome)
> ![UML Use Case Diagram (Pressman Fig 5.2)](assets/uml-use-case-diagram.png)
> *(Fig 5.2: Real UML Use Case Diagram for SafeHome Security System, Pressman Ch. 5)*

---

## 2A. Practical 5: Activity Diagram

### 2A.1 Issue Book Workflow — Activity Diagram

```mermaid
flowchart TD
    Start((●)) --> Login[Librarian Login]
    Login --> EnterID[Enter Student ID]
    EnterID --> Verify{Student Valid?}
    Verify -- No --> Block[Display Error: Invalid Student]
    Verify -- Yes --> ScanBook[Scan Book Barcode]
    ScanBook --> Avail{Book Available?}
    Avail -- No --> OutOfStock[Display: Book Unavailable]
    Avail -- Yes --> Record[Record Issue Transaction]
    Record --> Print[Print Issue Receipt]
    Print --> End((◎))
    Block --> End
    OutOfStock --> End
```

> [!tip] Textbook Reference Diagram: Activity & Swimlane (Pressman Fig 5.3 & 5.4)
> ![UML Activity Diagram (Pressman Fig 5.3)](assets/uml-activity-diagram.png)
> *(Fig 5.3: UML Activity Diagram for Access Camera Surveillance Function, Pressman Ch. 5)*
>
> ![UML Swimlane Activity Diagram (Pressman Fig 6.6)](assets/uml-swimlane-diagram.png)
> *(Fig 6.6: UML Swimlane Activity Diagram Splitting User and System Responsibilities, Pressman Ch. 5)*

---

## 2B. Practical 7: UML Structural Diagrams

### 2B.1 Class Diagram — Library Management System

```mermaid
classDiagram
    class Student {
        -studentId: String
        -name: String
        +login()
        +searchBook()
    }
    class Book {
        -isbn: String
        -title: String
        -status: String
        +isAvailable()
    }
    class LoanTransaction {
        -issueDate: Date
        -dueDate: Date
        +calculateFine()
    }
    class Librarian {
        -staffId: String
        +issueBook()
        +returnBook()
    }
    Student "1" --> "*" LoanTransaction
    Book "1" --> "*" LoanTransaction
    Librarian "1" --> "*" LoanTransaction
```

### 2B.2 Sequence Diagram — Student Login Flow

```mermaid
sequenceDiagram
    actor Student
    participant UI as Login Page
    participant Auth as Auth Service
    participant DB as Database
    Student->>UI: Enter credentials
    UI->>Auth: validate(user, pass)
    Auth->>DB: queryUser(user)
    DB-->>Auth: userRecord
    Auth-->>UI: authToken
    UI-->>Student: Redirect to Dashboard
```

> [!tip] Textbook Reference Diagrams: Class & Sequence Models (Pressman Fig 6.5 & 7.6)
> ![UML Class Diagram (Pressman Fig 6.9)](assets/uml-class-diagram.png)
> *(Fig 6.9: UML Class Diagram with Attributes, Operations, and Relationships, Pressman Ch. 6)*
>
> ![UML Sequence Diagram (Pressman Fig 7.7)](assets/uml-sequence-diagram.png)
> *(Fig 7.7: UML Sequence Diagram Showing Lifelines and Synchronous/Asynchronous Invocations, Pressman Ch. 7)*

### 2B.3 Collaboration Diagram — Issue Book (Numbered Messages)

```mermaid
flowchart TD
    L["👤 :Librarian"] -->|"1: enterStudentID(id)"| UI["🖥️ :LibraryUI"]
    UI -->|"2: verifyStudent(id)"| SDB[("🗄️ :StudentDB")]
    UI -->|"3: checkBookStatus(isbn)"| BDB[("📚 :BookInventory")]
    UI -->|"4: createLoanRecord(id, isbn)"| LDB[("📝 :LoanTransaction")]
    LDB -.->|"5: printIssueReceipt()"| L
```

---

## 2. Practical 2: Data Flow Diagram (DFD Level 0, 1, 2)

> [!tip] Notebook Reference DFD Levels (MSBTE Syllabus & Practice Model)
> ![Library Management System DFD (Level 0 & Level 1)](assets/dfd-library-management-system.png)
> *(Fig 7.1: Authentic DFD Level 0 (Context Diagram) & Level 1 DFD for Library Management System)*
>
> ![Hotel Management System DFD (Level 0 & Level 1)](assets/dfd-hotel-management-system.png)
> *(Fig 7.2: Authentic DFD Level 0 (Context Diagram) & Level 1 DFD for Hotel Management System)*

### 2.1 Level 0: Context Diagram
```mermaid
graph TD
    Student[👤 Student] -->|Book Search Query| LMS((0.0 Library System))
    LMS -->|Catalog Results| Student

    Librarian[👤 Librarian] -->|Issue/Return Details| LMS
    LMS -->|Fine Receipts & Reports| Librarian
```

### 2.2 Level 1: Subsystem Functional DFD
```mermaid
graph TD
    Student[👤 Student] -->|Credentials| P1((1.0 Authentication))
    P1 --> D1[(D1: User Accounts)]

    Student -->|Search Criteria| P2((2.0 Search Books))
    D2[(D2: Book Catalog)] --> P2
    P2 -->|Book List| Student

    Librarian[👤 Librarian] -->|Loan Request| P3((3.0 Issue Book))
    P3 --> D2
    P3 --> D3[(D3: Loan Transactions)]

    Librarian -->|Return Record| P4((4.0 Return Book))
    P4 --> D3
    P4 --> P5((5.0 Calculate Fine))
    P5 -->|Receipt| Student
```

---

## 3. Practical 3: Decision Table Design

### 3.1 Book Loan Approval Policy
**Rules:**
1. Student must be officially registered.
2. Book must be currently available on the shelf.
3. Student must have 0 overdue unpaid fines.
4. Total books checked out must be $< 3$.

| Condition / Action | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Student Registered & Active?** | **Y** | **Y** | **Y** | **Y** | **N** |
| **Book Available on Shelf?** | **Y** | **N** | **Y** | **Y** | **-** |
| **Overdue Fine Balance == 0?** | **Y** | **Y** | **N** | **Y** | **-** |
| **Active Books Checked Out $< 3$?** | **Y** | **Y** | **Y** | **N** | **-** |
| *Action: Approve Issue & Print Slip* | **X** | | | | |
| *Action: Display "Out of Stock"* | | **X** | | | |
| *Action: Block Loan (Prompt Fine Payment)* | | | **X** | | |
| *Action: Block Loan (Limit Exceeded)* | | | | **X** | |
| *Action: Reject Transaction (Invalid Student)*| | | | | **X** |

---

## 4. Practical 4: Functional Test Case Suite (Web Portal)

### 4.1 Test Cases for User Login & Authentication

| Test ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `TC_FUNC_01` | Valid login with active credentials. | User registered and active. | 1. Enter email.<br>2. Enter pass.<br>3. Click Submit. | `aryan@poly.edu`<br>`Pass@1234` | Redirected to `/dashboard` with username banner. | **PASS** |
| `TC_FUNC_02` | Login with invalid password. | User registered. | 1. Enter valid email.<br>2. Enter wrong pass.<br>3. Click Submit. | `aryan@poly.edu`<br>`Wrong#999` | Error message: *"Invalid username or password."* | **PASS** |
| `TC_FUNC_03` | Login with empty input fields. | Login page open. | 1. Leave fields blank.<br>2. Click Submit. | Username: `""`<br>Password: `""` | Inline validation: *"Fields cannot be empty."* | **PASS** |
| `TC_FUNC_04` | Account lockout on 3 failed attempts. | User registered. | 1. Enter wrong pass 3 times in 5 mins. | `Wrong#1, #2, #3` | Account temporarily locked for 15 minutes. | **PASS** |

---

## 5. Practical 5: Test Case Design for Control Statements (White-Box)

### 5.1 Testing if-else Branch Logic
```c
float calculateDiscount(float purchaseAmount) {
    if (purchaseAmount >= 5000) {
        return purchaseAmount * 0.20; // 20% discount
    } else {
        return purchaseAmount * 0.05; // 5% discount
    }
}
```

| Test ID | Targeted Path | Input Amount | Expected Discount | Justification |
| :--- | :--- | :---: | :---: | :--- |
| `TC_IF_01` | `True` Branch (High Purchase) | ₹8,000 | ₹1,600 | Runs True condition ($\ge 5000$). |
| `TC_IF_02` | `False` Branch (Low Purchase) | ₹2,500 | ₹125 | Runs False condition ($< 5000$). |
| `TC_IF_03` | Exact Boundary Value | ₹5,000 | ₹1,000 | Runs exact boundary value ($= 5000$). |
| `TC_IF_04` | Boundary Minus One | ₹4,999 | ₹249.95 | Runs upper boundary of low bracket. |

---

### 5.2 Testing for Loop Logic
```c
int sumFirstN(int n) {
    int sum = 0;
    for (int i = 1; i <= n; i++) {
        sum += i;
    }
    return sum;
}
```

| Test ID | Loop Test Condition | Input ($n$) | Expected Return | Loop Executions |
| :--- | :--- | :---: | :---: | :---: |
| `TC_LOOP_01` | Zero Iterations (Skip Loop) | $0$ | $0$ | 0 times |
| `TC_LOOP_02` | Single Iteration | $1$ | $1$ | 1 time |
| `TC_LOOP_03` | Typical Iterations | $5$ | $15$ | 5 times |
| `TC_LOOP_04` | Negative Input (Boundary) | $-3$ | $0$ | 0 times |

---

## 6. Practical 6: GUI & Usability Test Case Suite

| Test ID | UI Component | Test Action | Expected Result |
| :--- | :--- | :--- | :--- |
| `TC_GUI_01` | Password Field | Type confidential string. | Characters are masked with bullets (`••••••••`). |
| `TC_GUI_02` | Form Tab Order | Press `Tab` key sequentially. | Focus moves: First Name $\rightarrow$ Last Name $\rightarrow$ Email $\rightarrow$ Submit. |
| `TC_GUI_03` | Responsive Layout | Resize viewport to 375px (Mobile). | Navigation menu collapses into a responsive hamburger menu. |
| `TC_GUI_04` | Button State | Form with validation errors. | Submit button is visually disabled (greyed out) until errors are fixed. |

---

## 7. Practical 7: Standard Defect Report Template (Jira Format)

```text
============================================
     MSBTE DEFECT REPORT (BUG LOG SHEET)
============================================
Defect ID      : DEF_SET_2026_014
Project Name   : E-Commerce Bookstore Portal
Module         : Shopping Cart & Checkout
Build Number   : v1.8.2-rc4
Discovered By  : QA Engineer Aryan
Date Reported  : 27-August-2026
Assigned To    : Senior Backend Developer
Summary        : Cart total does not apply
                 10% student coupon discount.

Severity       : MAJOR (Financial calc bug)
Priority       : P1 - URGENT (Blocks promo)
Status         : OPEN

ENVIRONMENT:
- OS           : Windows 11 64-bit
- Browser      : Chrome v128.0
- Database     : PostgreSQL 16.2

PRECONDITIONS:
1. Logged in as active student.
2. Book in cart (Total > ₹500).

STEPS TO REPRODUCE:
1. Navigate to /cart.
2. Enter "STUDENT10" in Promo Code box.
3. Click "Apply Coupon" button.
4. Observe Discount and Payable Total.

EXPECTED RESULT:
Discount ₹50 deducted; Final Total = ₹450.

ACTUAL RESULT:
Banner says "Coupon Applied", but Discount
is ₹0 and Final Total remains ₹500.

ATTACHMENTS:
- screenshot_bug_discount_zero.png
- payment_calc_error.log
============================================
```

---

## 8. Practical 8: Web Automation Script using Selenium WebDriver (Java)

```java
package com.msbte.testing;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

public class LoginAutomationTest {
    private WebDriver driver;
    private final String BASE_URL = "https://demo.polytechnic.edu/login";

    @BeforeMethod
    public void setUp() {
        // Initialize ChromeDriver
        System.setProperty("webdriver.chrome.driver", "drivers/chromedriver.exe");
        driver = new ChromeDriver();
        driver.manage().window().maximize();
    }

    @Test(priority = 1, description = "Verify successful login with valid credentials")
    public void testValidLogin() {
        driver.get(BASE_URL);

        // Locate input elements using ID locators
        WebElement usernameField = driver.findElement(By.id("txtUsername"));
        WebElement passwordField = driver.findElement(By.id("txtPassword"));
        WebElement loginButton   = driver.findElement(By.id("btnLogin"));

        // Enter test data and submit
        usernameField.sendKeys("student101");
        passwordField.sendKeys("SecurePass#2026");
        loginButton.click();

        // Verify successful redirect to dashboard
        String expectedUrl = "https://demo.polytechnic.edu/dashboard";
        Assert.assertEquals(driver.getCurrentUrl(), expectedUrl, "Login URL mismatch!");

        WebElement welcomeBanner = driver.findElement(By.id("lblWelcome"));
        Assert.assertTrue(welcomeBanner.isDisplayed(), "Welcome banner is not visible!");
    }

    @Test(priority = 2, description = "Verify error message on invalid password")
    public void testInvalidPassword() {
        driver.get(BASE_URL);

        driver.findElement(By.id("txtUsername")).sendKeys("student101");
        driver.findElement(By.id("txtPassword")).sendKeys("WrongPassword");
        driver.findElement(By.id("btnLogin")).click();

        WebElement errorAlert = driver.findElement(By.className("alert-danger"));
        Assert.assertTrue(errorAlert.isDisplayed(), "Error alert is not displayed!");
        Assert.assertEquals(errorAlert.getText(), "Invalid username or password.");
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

---

## 9. Practical 9: Standard Test Plan Summary (IEEE 829)

```text
Project Name   : MSBTE Online Exam System
Document ID    : TP-EXAM-2026-V1
Prepared By    : Test Lead
Target Release : October 2026

1. OBJECTIVE:
   Verify end-to-end exam flow, timer sync,
   auto-submit, and result calculation under
   5,000 concurrent student loads.

2. TEST SCOPE:
   - In-Scope: Auth, Paper Rendering, Timer,
     Auto-save, Submission, Result Calc.
   - Out-of-Scope: Center router hardware.

3. TEST APPROACH:
   - Functional : Black-box manual testing.
   - Automation : Selenium WebDriver sanity.
   - Performance: JMeter (5,000 virtual users).

4. ENTRY CRITERIA:
   - Build v3.0 deployed to QA staging.
   - DB loaded with 500 validated MCQs.

5. EXIT CRITERIA:
   - 100% test cases executed.
   - 0 Blocker/Critical defects open.
   - 99.5% test pass rate.
```

---

## 🔗 Vault Navigation
- 📱 **Mobile Master Hub:** [[00 - Mobile Study Hub (OSY, SET, ADMS)|00 - Mobile Study Hub]]
- 📅 **Study Schedule:** [[Schedule for W26|End-Semester Study Schedule (W26)]]
- ⚡ **Mobile Flashcards:** [[01 - Mobile Quick Revision & Flashcards (OSY, SET, ADMS)|01 - Quick Revision & Flashcards]]
- 📚 **Master MOC:** [[Software Engineering and Testing/00 - Software Engineering and Testing (315332) - Master MOC|SET Master MOC]]
- 🧮 **Formula Solver:** [[Software Engineering and Testing/MSBTE Formula & Numerical Problem Solver|SET Formula Solver]]
- 📝 **Question Bank:** [[Software Engineering and Testing/MSBTE Important Question Bank & Model Answers|SET Question Bank]]
