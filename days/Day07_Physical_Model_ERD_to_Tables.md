# Day 07 — The Physical Model: From ERD to Tables

**Exam syllabus points covered today (1Z0-006 → "Data Modeling — Creating the Physical Model" and "Mapping the Physical Model")**
- Creating Physical Data Models: create a physical data model; compare conceptual and physical data models
- Mapping Entities, Columns and Data Types: map entities to tables from an ERD; identify column data types from an ERD; common data types
- Mapping Primary, Composite Primary and Foreign Keys: identify primary keys from an ERD; which attributes would make candidate primary keys; the purpose of a foreign key; identify foreign keys from an ERD; the relationship between primary keys, composite primary keys and foreign keys

**By the end of today, a student can:**
1. Say what a physical data model is and how it differs from the conceptual model (six differences).
2. Turn an entity into a table name and its attributes into column names using the naming rules.
3. Pick the right data type (NUMBER, VARCHAR2, CHAR, DATE) for any column by looking at the ERD.
4. Map a UID to a primary key, a composite UID to a composite primary key, and a relationship to a foreign key.
5. Map the special cases: barred relationship, intersection entity, recursive relationship, arc, supertype/subtype.
6. Read and fill a table instance chart, and write the full College table list on paper.

---

## Today's topics

**0. Recap**
- 5 questions from Day 6 (time and normalization)
**1. Conceptual model vs physical model**
- 1.1 Where we are on the design path
- 1.2 Side by side: the drawing and the table list
- 1.3 What a physical data model looks like (table list, table instance chart)
**2. Mapping entities and attributes**
- 2.1 Naming rules for tables and columns
- 2.2 Attribute → column
- 2.3 The four common data types
- 2.4 Picking a data type from the ERD
- 2.5 Mandatory and optional → NOT NULL and NULL allowed
**3. Mapping keys and relationships**
- 3.1 UID → primary key; secondary UID → unique
- 3.2 Composite UID → composite primary key
- 3.3 Relationship → foreign key on the "many" side
- 3.4 Barred relationship → foreign key inside the primary key
- 3.5 Intersection entity → compound primary key of two foreign keys
- 3.6 Recursive relationship → foreign key to the same table
- 3.7 Arc → one foreign key per relationship, plus a rule
- 3.8 Supertype / subtype → two ways to map
- 3.9 How primary keys, composite primary keys and foreign keys fit together
- 3.10 The mapping cheat-sheet
**4. Reading a table instance chart**
- 4.1 STUDENTS
- 4.2 COPIES
- 4.3 LOANS
**5. Practice**
- 5.1 Map the full College ERD to a table list
**6. 10 exam-style MCQs**

---
## Time plan

| Time | Block | What we do |
|---|---|---|
| 0:00 – 0:10 | 0 | Recap: 5 quick questions from last class |
| 0:10 – 0:35 | 1 | Conceptual vs physical; what a physical model looks like |
| 0:35 – 1:05 | 2 | Naming rules, attribute → column, data types, NOT NULL |
| 1:05 – 1:15 | — | Break |
| 1:15 – 1:55 | 3 | Mapping keys: PK, composite PK, FK, barred, intersection, recursive, arc, subtype |
| 1:55 – 2:10 | 4 | Reading table instance charts: STUDENTS, COPIES, LOANS |
| 2:10 – 2:40 | 5 | Practice: the full College ERD → table list (paper) |
| 2:40 – 2:55 | 6 | 10 exam-style MCQs |
| 2:55 – 3:00 | last | Key points, homework |

---

## Block 0 — Recap (10 min)

Ask quickly, one-line answers:
1. Why did FEE become FEE PAYMENT with a date? (To keep history — one row per payment, not one changing number.)
2. When we added "semester" to ENROLLMENT, what happened to its UID? (Semester became part of the UID.)
3. A cell holds "CS201, CS202, MA101". Which normal form is broken? (1NF — more than one value in a cell.)
4. In a sheet with UID (roll number + subject code), "student name" depends only on roll number. Which form is broken? (2NF.)
5. "Branch name" depends on "branch code", and branch code is not the UID. Which form is broken? (3NF.)

Homework check: two students show their 3NF version of the fee sheet. Collect the rest.

---

## Block 1 — Conceptual model vs physical model (25 min)

### 1.1 Where we are on the design path

```
 Requirements → Business rules → ERD (conceptual model) → TABLE LIST (physical model) → build it in Oracle
   Day 2          Day 2            Days 3–6                    TODAY                       Day 9 onwards
```

> **In simple words:** "For six days we drew boxes and lines. A drawing is true for any database — Oracle, MySQL, anything. Today we decide how our design will look **inside Oracle**: real table names, real column names, real data types, and which columns are keys. That decided list is the **physical model**. On Day 9 you will type it in, so what you write today must be exact."

**Physical data model** (plain meaning): the list of tables, columns, data types and keys that will actually be built in one particular database product.

### 1.2 Side by side: the drawing and the table list

| In the conceptual model (ERD) | In the physical model (tables) |
|---|---|
| Entity (STUDENT) | Table (STUDENTS) |
| Attribute (roll number) | Column (ROLL_NO) |
| Instance (one student, Ravi) | Row (one line of data in the table) |
| UID (`#`) | Primary key |
| Secondary UID (email) | Unique column |
| Relationship (a line) | Foreign key column |
| Mandatory attribute (`*`) | Column marked NOT NULL |
| Optional attribute (`o`) | Column that allows NULL |
| Soft box with a name | Table instance chart |
| No data types | Every column has a data type and size |
| Works for any database | Made for one database (Oracle) |

**Word check.** The exam sometimes says **logical model** for the drawing. For this exam: drawing = conceptual (or logical) model; table list = physical model.

> 📌 **Exam-likely:** "Which model contains data types?" → the **physical** model. "An entity in the conceptual model becomes a ___ in the physical model" → **table**. "An attribute becomes a ___" → **column**. "A UID becomes a ___" → **primary key**. "A relationship becomes a ___" → **foreign key**.

### 1.3 What a physical data model looks like

Two ways to write it down. Both are used in the exam.

**Way 1 — the table list.** One line per table: name, columns with data types, primary key, foreign keys, NOT NULL. This is what you will produce in Practice today.

```
 BRANCHES:  BRANCH_CODE VARCHAR2(10)  primary key
            BRANCH_NAME VARCHAR2(60)  NOT NULL
            HEAD_NAME   VARCHAR2(50)
```

**Way 2 — the table instance chart.** One chart per table. Columns go across the top; the rows describe each column, and the last row shows sample data. (Details in Block 4.)

| Column name | BRANCH_CODE | BRANCH_NAME | HEAD_NAME |
|---|---|---|---|
| Key type | PK | | |
| Nulls / Unique | NN, U | NN | |
| FK table | | | |
| FK column | | | |
| Data type | VARCHAR2(10) | VARCHAR2(60) | VARCHAR2(50) |
| Sample data | CSE | Computer Science and Engineering | Dr. Rao |

> **In simple words:** "A table instance chart is the ERD box rewritten as a table, with one extra row of real sample data so everyone can see what a row will look like."

---

## Block 2 — Mapping entities and attributes (30 min)

### 2.1 Naming rules for tables and columns

| Rule | In the ERD | In the table |
|---|---|---|
| Entity name is singular → table name is **plural** | STUDENT | STUDENTS |
| Spaces become **underscores** | date of birth | DATE_OF_BIRTH (or shorter: DOB) |
| Keep names **short and clear** | roll number | ROLL_NO |
| Only letters, digits and `_`; must **start with a letter** | 2024 fees | FEES_2024 (not 2024_FEES) |
| No special characters, no spaces | fee-payment | FEE_PAYMENT |
| At most **30 characters** | | ADMISSION_DATE is fine |
| Oracle stores names in capitals; case does not matter when you type them | | students = STUDENTS |
| Do not use words Oracle already uses for itself (DATE, NUMBER, ORDER, USER, TABLE) | date | PAID_ON, ISSUE_DATE |
| A foreign key column gets the **same name** as the primary key it points to | belongs to BRANCH | BRANCH_CODE in STUDENTS = BRANCH_CODE in BRANCHES |

> **In simple words:** "Three habits: plural table name, underscores instead of spaces, and the foreign key column is named exactly like the primary key it points to. Follow these and your table list reads itself."

### 2.2 Attribute → column

Every attribute in the box becomes one column. The `#`, `*`, `o` marks tell you the keys and NOT NULL (next sections). Worked example, STUDENT:

```
 ERD box                          Table STUDENTS
 ┌──────────────────┐             ROLL_NO         NUMBER(6)       primary key
 │ STUDENT          │             NAME            VARCHAR2(50)    NOT NULL
 │ # roll number    │   ────►     EMAIL           VARCHAR2(80)    NOT NULL, unique
 │ * name           │             PHONE           VARCHAR2(15)
 │ * email          │             DOB             DATE
 │ o phone          │             ADMISSION_DATE  DATE            NOT NULL
 │ o date of birth  │             BRANCH_CODE     VARCHAR2(10)    NOT NULL, foreign key → BRANCHES
 │ * admission date │
 └──────────────────┘
```

Notice one column that is **not** an attribute in the box: BRANCH_CODE. It comes from the relationship line to BRANCH (Block 3). Relationships add columns.

### 2.3 The four common data types

**Data type** (plain meaning): the kind of value a column may hold (number, text, date) and how big it may be.

| Data type | Holds | Use it for | College examples |
|---|---|---|---|
| NUMBER(p) | A whole number with up to *p* digits | Counts, ids, marks, credits | ROLL_NO NUMBER(6) (up to 999999); MARKS NUMBER(3); CREDITS NUMBER(1) |
| NUMBER(p,s) | A number with *p* digits in total and *s* after the decimal point | Money, amounts | AMOUNT NUMBER(8,2) (up to 999999.99) |
| VARCHAR2(n) | Text **up to** *n* characters; only the space actually used is taken | Names, emails, codes, anything typed | NAME VARCHAR2(50); BRANCH_CODE VARCHAR2(10); ISBN VARCHAR2(13) |
| CHAR(n) | Text of **exactly** *n* characters (shorter values are padded with spaces) | Fixed-length codes only | GRADE CHAR(1) |
| DATE | A calendar date **and** a time | Birth date, admission date, payment date, due date | DOB DATE; PAID_ON DATE |

> **In simple words:** "Ask three questions. Will we do maths on it? → NUMBER. Is it a date? → DATE. Anything else → VARCHAR2. Use CHAR only when every value has exactly the same length, like a one-letter grade."

Common mistakes to say out loud:
- Phone number as NUMBER → loses a leading zero and cannot store `+91`. Use VARCHAR2(15).
- ISBN as NUMBER → an ISBN can start with 0 and we never add ISBNs. Use VARCHAR2(13).
- A date as text ("15-03-2006") → cannot be sorted or subtracted. Use DATE.

(For awareness only: Oracle also has types for very long text and for pictures or files. Not needed for this exam.)

### 2.4 Picking a data type from the ERD

The ERD does not show data types, so you read the attribute name and the business rules:

| Attribute in the ERD | Question to ask | Data type |
|---|---|---|
| roll number (6-digit number given by the college) | digits only, no leading zero? | NUMBER(6) |
| name | typed text, longest realistic name? | VARCHAR2(50) |
| credits (1 to 5) | whole number, one digit | NUMBER(1) |
| amount (fee in rupees and paise) | decimals needed? | NUMBER(8,2) |
| paid on | a date? | DATE |
| grade (A, B, C, D, E, F) | always exactly one letter? | CHAR(1) |
| status (AVAILABLE / ISSUED / LOST) | text, longest value 9 letters | VARCHAR2(10) |

> ✏️ **Activity 1 (5 min):** Write a data type and size for: subject title; teacher joining date; copy number (1–99); book publisher; head name of a branch; due date; payment id (up to 6 digits).
>; DATE; NUMBER(2); VARCHAR2(60); VARCHAR2(50); DATE; NUMBER(6).)

### 2.5 Mandatory and optional → NOT NULL and NULL allowed

| ERD mark | Meaning | In the table |
|---|---|---|
| `*` mandatory | every instance must have a value | column is **NOT NULL** (a row cannot be saved without it) |
| `o` optional | a value may be missing | column **allows NULL** |
| `#` UID | identifies the instance | primary key — always NOT NULL and unique, automatically |

**NULL** (plain meaning): "no value here". Not zero, not a blank space — simply nothing.

Example from STUDENT: name, email, admission date are `*` → NOT NULL. Phone and date of birth are `o` → NULL allowed. That is why student 102 Priya can exist with no phone.

---

## Break (10 min)

---

## Block 3 — Mapping keys and relationships (40 min)

### 3.1 UID → primary key; secondary UID → unique

**Primary key** (plain meaning): the column (or columns) whose value picks out exactly one row. Every table has one primary key. It is always NOT NULL and never repeats.

| ERD | Table |
|---|---|
| `#` on one attribute (simple UID) | primary key on one column: STUDENTS.ROLL_NO |
| Secondary UID (also unique, but not chosen) | a **unique** column: STUDENTS.EMAIL is NOT NULL and unique |
| Artificial UID (a made-up number) | a NUMBER primary key: TEACHERS.TEACHER_ID, FEE_PAYMENTS.PAYMENT_ID, LOANS.LOAN_ID |

**Candidate primary keys.** Any column that is unique and never empty could be the primary key (roll number, email). The one we chose on Day 3 is the primary key; the others become unique columns.

### 3.2 Composite UID → composite primary key

**Composite primary key** (plain meaning): a primary key made of two or more columns together. Neither column alone is unique; the pair is.

COPY has UID = ISBN + copy number (`#` copy number, barred to BOOK):

```
 COPY (barred to BOOK)              Table COPIES
 # copy number                      ISBN      VARCHAR2(13)  ┐ primary key (ISBN, COPY_NO)
 * status                           COPY_NO   NUMBER(2)     ┘ ISBN is also a foreign key → BOOKS
                                    STATUS    VARCHAR2(10)  NOT NULL
```

Copy 1 exists for many books; ISBN 9780073523323 has copies 1, 2, 3. Only (ISBN, copy number) picks out one row.

### 3.3 Relationship → foreign key on the "many" side

**Foreign key** (plain meaning): a column in one table that holds the primary key value of a row in another table. It is the link. Its purpose: to make sure the row you point to really exists (you cannot put a student in branch "XYZ" if there is no such branch).

The four rules:
1. The foreign key column goes on the **many** side (the crow's-foot end).
2. It gets the **same name, same data type and same size** as the primary key it points to.
3. If that side of the relationship is **must be** → the foreign key is NOT NULL. If **may be** → NULL allowed.
4. If the relationship is **barred** → the foreign key is also part of the primary key (3.4).

```
 Each STUDENT must be enrolled in one and only one BRANCH
      → STUDENTS.BRANCH_CODE  VARCHAR2(10)  NOT NULL  foreign key → BRANCHES

 Each TEACHER may belong to one and only one BRANCH
      → TEACHERS.BRANCH_CODE  VARCHAR2(10)            foreign key → BRANCHES  (NULL allowed)

 Each SUBJECT may be offered by one and only one BRANCH
      → SUBJECTS.BRANCH_CODE  VARCHAR2(10)            foreign key → BRANCHES  (HS101 has NULL)
```

> **In simple words:** "Look at the crow's foot. The table on that end gets the extra column. Then look at the line next to that table: solid means NOT NULL, dashed means NULL is allowed."

### 3.4 Barred relationship → foreign key inside the primary key

A **barred relationship** (the short bar across the line at the child end) means the child's UID includes the parent's UID. In the table: the foreign key column is **also part of the primary key**. COPIES in 3.2 is the example: ISBN is both a foreign key to BOOKS and half of the primary key.

### 3.5 Intersection entity → compound primary key of two foreign keys

On Day 5 we resolved STUDENT–SUBJECT with ENROLLMENT and TEACHER–SUBJECT with TEACHES, each barred to both parents. In the physical model:

```
 STUDENT ─┼─────< ENROLLMENT >─────┼─ SUBJECT        Table ENROLLMENTS
              (barred both sides)                     ROLL_NO       NUMBER(6)     ┐ primary key (ROLL_NO, SUBJECT_CODE)
                                                      SUBJECT_CODE  VARCHAR2(10)  ┘ both are foreign keys
                                                      SEMESTER      NUMBER(1)     NOT NULL
                                                      MARKS         NUMBER(3)     (0 to 100)
                                                      GRADE         CHAR(1)

 TEACHER ─┼─────< TEACHES >─────┼─ SUBJECT           Table TEACHES
              (barred both sides)                     TEACHER_ID    NUMBER(4)     ┐ primary key (TEACHER_ID, SUBJECT_CODE)
                                                      SUBJECT_CODE  VARCHAR2(10)  ┘ both are foreign keys
```

**Compound primary key** (plain meaning): a composite primary key made entirely of foreign keys. The exam uses "compound" for this case and "composite" for any multi-column key; the ENROLLMENTS key is both.

If on Day 5 we had chosen an artificial UID for the intersection instead (enrollment id), the table would have ENROLLMENT_ID as primary key and the two foreign keys would be ordinary NOT NULL columns. Both are correct physical models; we chose the compound key.

### 3.6 Recursive relationship → foreign key to the same table

```
 Each TEACHER may report to one and only one TEACHER          Table TEACHERS
 Each TEACHER may be the head of one or more TEACHERs         TEACHER_ID  NUMBER(4)  primary key
                                                              ...
                                                              HOD_ID      NUMBER(4)  foreign key → TEACHERS (TEACHER_ID), NULL allowed
```

HOD_ID is a normal foreign key; it just happens to point at the same table. It allows NULL because the head of a branch reports to nobody (teacher 1 Dr. Rao has HOD_ID empty). The UID does not change.

### 3.7 Arc → one foreign key per relationship, plus a rule

An **arc** means "exactly one of these relationships applies". Each relationship inside the arc becomes its **own** foreign key column. All of them allow NULL. Then one extra rule says: exactly one of them must be filled.

```
 LOAN ── borrowed by ──> STUDENT   ╮ arc         Table LOANS
      ── borrowed by ──> TEACHER   ╯             ROLL_NO     NUMBER(6)  foreign key → STUDENTS  (NULL allowed)
                                                 TEACHER_ID  NUMBER(4)  foreign key → TEACHERS  (NULL allowed)
                                                 rule: exactly one of ROLL_NO / TEACHER_ID is filled
```

Loan 9001 has ROLL_NO 101 and TEACHER_ID empty; loan 9003 has ROLL_NO empty and TEACHER_ID 5. Never both, never neither.

### 3.8 Supertype / subtype → two ways to map

On Day 3 we drew PERSON with subtypes STUDENT and TEACHER. There are two common physical models:

| Way | How | Good when | College choice |
|---|---|---|---|
| **One table for the supertype** | One table PERSONS with all columns; a type column (S or T) with a check rule; subtype-only columns allow NULL | Subtypes share most attributes and relationships | not chosen |
| **One table per subtype** | STUDENTS and TEACHERS as separate tables; the shared attributes (name, email, phone) appear in both | Subtypes have different attributes and different relationships, and are used separately | **chosen** |

Why we chose two tables: a student has a roll number, a branch (must), enrollments and fee payments; a teacher has a teacher id, a head, and subjects taught. They share only name, email and phone. Two clean tables are simpler to read than one wide table full of NULLs.

> **In simple words:** "The arc in 3.7 and the subtype here are the same business situation drawn two ways (Day 5). An arc becomes several nullable foreign keys in one table; a subtype becomes either one table with a type column, or one table per subtype."

### 3.9 How primary keys, composite primary keys and foreign keys fit together

- A foreign key **always points at a primary key** (or a unique column) of some table — its own or another.
- The foreign key has the **same data type and size** as that primary key. ROLL_NO is NUMBER(6) in STUDENTS, so it is NUMBER(6) in ENROLLMENTS, FEE_PAYMENTS and LOANS.
- When the parent's primary key is composite, the foreign key is composite too: LOANS points at COPIES with **two** columns, ISBN + COPY_NO.
- A column can be both: part of the primary key **and** a foreign key (barred, intersection).
- A primary key can never be NULL; a foreign key can, if the relationship is optional.

### 3.10 The mapping cheat-sheet

| In the ERD | In the physical model |
|---|---|
| Entity | Table (plural name) |
| Attribute | Column with a data type |
| Instance | Row |
| `#` attribute | Primary key |
| `#` on two or more attributes | Composite primary key |
| Secondary UID | Unique column |
| `*` attribute | NOT NULL column |
| `o` attribute | Column that allows NULL |
| One-to-many relationship | Foreign key column on the many side |
| Must-be side of a relationship | Foreign key NOT NULL |
| May-be side | Foreign key allows NULL |
| Barred relationship | Foreign key that is also part of the primary key |
| Intersection entity | Table with a compound primary key (two foreign keys) |
| Recursive relationship | Foreign key pointing at the same table's primary key |
| Arc | One nullable foreign key per relationship + rule "exactly one filled" |
| Supertype / subtype | One table + type column, **or** one table per subtype |
| Non-transferable | Not visible in the table list; a rule the program must enforce |

> 📌 **Exam-likely:** "A many-to-many relationship is implemented as…" → **a new table whose primary key is made of both foreign keys.** "A mandatory one-to-many relationship becomes…" → **a NOT NULL foreign key on the many side.** "In a barred relationship the child's primary key…" → **includes the parent's primary key.** "A foreign key must have the same ___ as the primary key it references" → **data type**.

> ✏️ **Activity 2 (5 min):** Write the table, columns, types, primary key and foreign keys for FEE PAYMENT (must be made by one STUDENT) and for SUBJECT (may be offered by one BRANCH). Compare with the practice answer.

---

## Block 4 — Reading a table instance chart (15 min)

**Table instance chart** (plain meaning): one page per table listing each column's name, key type, NULL rule, foreign key target, data type and a sample value. Short codes: PK = primary key, FK = foreign key, NN = NOT NULL, U = unique.

### 4.1 STUDENTS (simple primary key, one foreign key, one unique column)

| Column name | ROLL_NO | NAME | EMAIL | PHONE | DOB | ADMISSION_DATE | BRANCH_CODE |
|---|---|---|---|---|---|---|---|
| Key type | PK | | | | | | FK |
| Nulls / Unique | NN, U | NN | NN, U | | | NN | NN |
| FK table | | | | | | | BRANCHES |
| FK column | | | | | | | BRANCH_CODE |
| Data type | NUMBER(6) | VARCHAR2(50) | VARCHAR2(80) | VARCHAR2(15) | DATE | DATE | VARCHAR2(10) |
| Sample data | 101 | Ravi Kumar | ravi@college.edu | 9800000001 | 15-MAR-2006 | 01-AUG-2024 | CSE |

Reading it aloud: "ROLL_NO is the primary key, so it is NOT NULL and unique. EMAIL is unique too because it was the secondary UID. BRANCH_CODE is a foreign key to BRANCHES.BRANCH_CODE and is NOT NULL because every student must be in a branch."

### 4.2 COPIES (composite primary key from a barred relationship)

| Column name | ISBN | COPY_NO | STATUS |
|---|---|---|---|
| Key type | PK, FK | PK | |
| Nulls / Unique | NN | NN | NN |
| FK table | BOOKS | | |
| FK column | ISBN | | |
| Data type | VARCHAR2(13) | NUMBER(2) | VARCHAR2(10) |
| Sample data | 9780073523323 | 2 | AVAILABLE |

Reading it aloud: "Two columns are marked PK, so the primary key is the pair. ISBN is also FK to BOOKS. STATUS is NOT NULL and its value is one of AVAILABLE, ISSUED, LOST; a new copy starts as AVAILABLE by default."

### 4.3 LOANS (composite foreign key + arc)

| Column name | LOAN_ID | ISBN | COPY_NO | ROLL_NO | TEACHER_ID | ISSUE_DATE | DUE_DATE | RETURN_DATE |
|---|---|---|---|---|---|---|---|---|
| Key type | PK | FK | FK | FK | FK | | | |
| Nulls / Unique | NN, U | NN | NN | | | NN | NN | |
| FK table | | COPIES | COPIES | STUDENTS | TEACHERS | | | |
| FK column | | ISBN | COPY_NO | ROLL_NO | TEACHER_ID | | | |
| Data type | NUMBER(6) | VARCHAR2(13) | NUMBER(2) | NUMBER(6) | NUMBER(4) | DATE | DATE | DATE |
| Sample data | 9003 | 9780132126953 | 1 | | 5 | 25-AUG-2025 | 24-SEP-2025 | |

Reading it aloud: "ISBN and COPY_NO together are one foreign key to COPIES, because COPIES has a composite primary key. ROLL_NO and TEACHER_ID are the arc: both allow NULL, and the rule is that exactly one is filled. In the sample row a teacher borrowed the book, so ROLL_NO is empty. RETURN_DATE is empty because the book is still out."

---

## Block 5 — Practice (30 min)

### 5.1 Map the full College ERD to a table list (paper, groups of 3)

Hand out the final College ERD from Day 5: BRANCH, STUDENT, TEACHER (recursive "reports to"), SUBJECT, ENROLLMENT and TEACHES (intersection entities, barred both sides), FEE PAYMENT, BOOK, COPY (barred to BOOK), LOAN (arc to STUDENT / TEACHER).

**Task.** For each of the ten entities write: the table name; every column with its data type and size; NOT NULL where needed; the primary key (mark composite keys clearly); every foreign key with the table it points to. Then fill a table instance chart for ENROLLMENTS and for TEACHERS.

Do the tables in this order (parents first, so the foreign keys already exist when you need them): BRANCHES → STUDENTS → TEACHERS → SUBJECTS → TEACHES → ENROLLMENTS → FEE_PAYMENTS → BOOKS → COPIES → LOANS.

---

## Block 6 — 10 exam-style MCQs

1. Which statement about the conceptual and physical data models is true?
   A. The conceptual model contains Oracle data types
   B. The physical model is made for a specific database product such as Oracle
   C. The physical model has no primary keys
   D. The two models are identical

2. In the physical model, the entity STUDENT with the attribute "date of birth" is best represented as:
   A. Table STUDENT, column "date of birth"
   B. Table STUDENTS, column DOB
   C. Table STUDENTS, column DATE
   D. Table STUDENT, column DOB#

3. Which data type should store a phone number such as 0891-2345678?
   A. NUMBER(11)  B. DATE  C. VARCHAR2(15)  D. CHAR(1)

4. Which data type should store a fee amount of 45000.50?
   A. NUMBER(8,2)  B. VARCHAR2(10)  C. DATE  D. CHAR(8)

5. An attribute marked `*` (mandatory) in the ERD becomes, in the table:
   A. The primary key  B. A column that allows NULL  C. A column marked NOT NULL  D. A foreign key

6. A mandatory one-to-many relationship is implemented as:
   A. A NOT NULL foreign key column on the many side  B. A nullable foreign key column on the one side
   C. A new table  D. A unique column on the one side

7. The intersection entity ENROLLMENT, barred to both STUDENT and SUBJECT, becomes a table whose primary key is:
   A. A single new number
   B. The two foreign keys together (compound key)
   C. The student's roll number only
   D. Not needed, because it is only a link

8. In a barred relationship, the child table's primary key:
   A. Never contains a foreign key  B. Contains the parent's primary key as part of it
   C. Is always an artificial number  D. Is the same as the parent's primary key

9. An arc between LOAN–STUDENT and LOAN–TEACHER is implemented in the LOANS table as:
   A. One foreign key column that can point at either table
   B. A recursive foreign key
   C. Two foreign key columns that allow NULL, plus a rule that exactly one is filled
   D. A composite primary key of roll number and teacher id

10. A foreign key column must have:
    A. A different name from the primary key it points to  B. The same data type as the primary key it points to
    C. A CHAR data type  D. A value in every row

---

## Homework (bring to Day 8)

1. **Rewrite neatly:** copy your group's College table list (all ten tables) into your notebook in the parent-first order. You will re-do it from memory on Day 8 and type it in on Day 9.
2. **Charts:** fill table instance charts for BRANCHES, SUBJECTS and FEE_PAYMENTS, with one row of sample data each.
3. **Data types:** for ten attributes of your choice from the College ERD, write the data type and size and one line saying why.
4. **Read Days 1–7 one-slide summaries.** Day 8 ends with Mock Test 1: 40 questions on everything so far.

---

## One-slide summary

- **Conceptual model** = the ERD; works for any database. **Physical model** = the table list or table instance charts; made for one database.
- Entity → **table** (plural name); attribute → **column**; instance → **row**; UID → **primary key**; relationship → **foreign key**.
- Naming: plural, underscores, letters/digits/underscore only, start with a letter, at most 30 characters, foreign key named like the primary key it points to.
- Data types: **NUMBER(p,s)** for maths, **DATE** for dates and times, **VARCHAR2(n)** for text, **CHAR(n)** only for fixed length.
- `*` → **NOT NULL**; `o` → NULL allowed; `#` → primary key; secondary UID → **unique**.
- Foreign key goes on the **many** side; "must be" → NOT NULL, "may be" → NULL allowed; same data type and size as the primary key.
- Barred → foreign key inside the primary key. Intersection entity → **compound** primary key of two foreign keys.
- Recursive → foreign key to the same table. Arc → one nullable foreign key per relationship + "exactly one" rule.
- Supertype/subtype → one table with a type column, **or** one table per subtype (College: two tables).
- The College table list from today is the database of Part B. Keep it.

## Simple glossary

| Word | Meaning in one line |
|---|---|
| Physical data model | The list of tables, columns, data types and keys to be built in one database product |
| Table instance chart | One chart per table: column names, key type, NULL rule, foreign key target, data type, sample data |
| Data type | The kind of value a column holds (number, text, date) and its size |
| NUMBER(p,s) | A number with p digits in total and s digits after the decimal point |
| VARCHAR2(n) | Text up to n characters long |
| CHAR(n) | Text of exactly n characters |
| DATE | A calendar date together with a time |
| NULL | No value in a cell |
| NOT NULL | A rule that the column must always have a value |
| Primary key | The column or columns whose value identifies exactly one row; never NULL, never repeated |
| Composite primary key | A primary key made of two or more columns |
| Compound primary key | A composite primary key made of foreign keys (an intersection table) |
| Foreign key | A column holding the primary key value of a row in another (or the same) table |
| Unique | A rule that no two rows may hold the same value in this column |
| Check rule | A rule on the allowed values of a column (1 to 5; CASH / UPI / CARD / NETBANK) |
| Default | The value a column takes when none is given |
