# Day 08 — Theory Wrap-up: The Complete College Design + Modeling Mock Test

**Exam syllabus points covered today (1Z0-006 → "What is a Database?", "The Language of Database and Data Modeling", "Data Modeling — Creating the Physical Model", "Mapping the Physical Model")**
- Revision of every Part A point: database concepts and models, levels of abstraction, requirements and business rules, tables and the conceptual model, instance and schema
- Entities, attributes, supertype/subtype, unique identifiers (candidate, composite, artificial)
- Relationships (optionality, cardinality, ERDish), resolving many-to-many, barred, hierarchical, recursive, arc
- Tracking changes over time; normalization (1NF, 2NF, 3NF)
- Creating the physical model; mapping entities, columns, data types, primary, composite primary and foreign keys

**By the end of today, a student can:**
1. Draw the whole design path from requirements to physical model and say what each step produces.
2. Re-do the complete College design on paper from the requirements text alone, in a group, within one hour.
3. Answer "which is it?" drills on the pairs the exam loves (mandatory/optional, 1:M/M:M, barred/not, arc/subtype, 1NF/2NF/3NF, composite/artificial UID).
4. Sit a 40-question theory mock under exam timing and find the days they still need to revise.

---

## Today's topics

**0. Recap**
- 5 questions from Day 7 (physical model)
**1. The design path in one picture**
- 1.1 The nine steps
- 1.2 What each step produces
**2. The complete College design (worked example, re-done in groups)**
- 2.1 The requirements text
- 2.2 The final list of business rules
- 2.3 Entities, attributes and UIDs
- 2.4 Relationships as ERDish sentences
- 2.5 The final ERD as text
- 2.6 Time and normalization check
- 2.7 The physical table list
**3. Revision: 20 "which is it?" drills**
**4. Mock Test 1 — 40 MCQs, 60 minutes**
**5. Answer key and marking**

---
## Time plan

| Time | Block | What we do |
|---|---|---|
| 0:00 – 0:10 | 0 | Recap: 5 quick questions from last class; collect homework |
| 0:10 – 0:20 | 1 | The design path in one picture |
| 0:20 – 1:20 | 2 | The complete College design: groups re-do it step by step, trainer reveals each step |
| 1:20 – 1:30 | — | Break |
| 1:30 – 1:45 | 3 | 20 quick drills, hands up |
| 1:45 – 2:45 | 4 | Mock Test 1 (40 questions, 60 minutes, silence) |
| 2:45 – 2:55 | 5 | Swap papers, mark from the answer key, count the score |
| 2:55 – 3:00 | last | Key points, homework (Oracle account, laptop) |

---

## Block 0 — Recap (10 min)

Ask quickly, one-line answers:
1. An entity becomes a ___, an attribute becomes a ___, a UID becomes a ___. (Table, column, primary key.)
2. Which data type for "paid on"? For "grade A–F"? (DATE; CHAR(1).)
3. Where does the foreign key go in a one-to-many relationship? (On the many side, the crow's-foot end.)
4. The ENROLLMENTS table's primary key is made of what? (Two foreign keys: roll number + subject code — a compound key.)
5. How is the LOAN arc stored? (Two foreign key columns that allow NULL, plus a rule that exactly one is filled.)

Homework check: collect the neat table lists and the three table instance charts.

---

## Block 1 — The design path in one picture (10 min)

### 1.1 The nine steps

```
 1 Requirements  →  2 Business rules  →  3 Entities + attributes  →  4 UIDs  →  5 Relationships
       Day 2              Day 2                    Day 3                 Day 3          Day 4

 →  6 Resolve M:M, arcs, recursion  →  7 Add time  →  8 Normalize  →  9 Physical model
              Day 5                        Day 6           Day 6              Day 7
```

> **In simple words:** "Every design question in the exam sits somewhere on this line. When you read a question, first ask: which step is this about? Then the vocabulary of that step gives you the answer."

### 1.2 What each step produces

| Step | Input | Output | Words the exam uses |
|---|---|---|---|
| 1 Requirements | interviews, forms, registers | a plain-English story of what the business wants | gather requirements |
| 2 Business rules | the story | numbered rules: structural / procedural / needs programming | structural rule, procedural rule |
| 3 Entities and attributes | nouns and facts in the rules | soft boxes with `#`, `*`, `o` | entity, attribute, instance, mandatory, optional, volatile, supertype, subtype |
| 4 UIDs | the attributes | one UID per entity, candidates noted | candidate UID, primary UID, secondary UID, composite UID, artificial UID |
| 5 Relationships | verbs between nouns | lines with optionality and cardinality; ERDish sentences | one-to-many, many-to-many, must be, may be, non-transferable |
| 6 Resolve | every M:M, every "or", every self-link | intersection entities, arcs, recursive lines, barred lines | intersection entity, barred relationship, arc, recursive, hierarchical |
| 7 Add time | "do we need history?" | new entities or dates in UIDs | tracking changes over time |
| 8 Normalize | the ERD or a messy sheet | 1NF, 2NF, 3NF checked | first, second, third normal form |
| 9 Physical model | the final ERD | table list / table instance charts with data types, PK, FK, NOT NULL | table, column, primary key, foreign key, data type |

---

## Block 2 — The complete College design (60 min, groups of 3)

### 2.1 The requirements text (hand out)

> **The College office says** (the same text as Day 2):
> 
> 1. We have four branches: CSE, ECE, MECH and CIVIL. Each branch has a short code, a full name and, usually, a head of branch — but a new branch may have no head yet.
> 2. Every student is admitted into exactly one branch and has a roll number that never changes. We also record the student's name, email, phone, date of birth and admission date. Name, email and admission date are compulsory; phone and date of birth may be left out. No two students may share an email.
> 3. Every teacher has a teacher id given by the office, a name, and possibly an email and a joining date. A teacher normally belongs to one branch, but a visiting teacher may belong to none.
> 4. Most teachers report to a head, and the head is also a teacher. The most senior teachers report to nobody.
> 5. Every subject has a code, a title and a credit value between 1 and 5. A subject is usually offered by one branch, but a few subjects such as HS101 Communication Skills are common to all branches and belong to no branch.
> 6. Each semester a student takes several subjects, and each subject is taken by many students. For each student in each subject we record the semester, and later the marks (0 to 100) and a grade. Marks and grade are empty until the exam is over.
> 7. A teacher can teach several subjects, and a subject can be taught by more than one teacher.
> 8. Students pay fees in parts. Every payment gets a payment id, and we record the amount, the date paid and the pay mode: cash, UPI, card or net banking. We must keep every payment forever, never just the latest one.
> 9. Fees for a semester must be paid in full before the student is allowed to sit the semester exam.
> 10. The library keeps books. Each book title has an ISBN, a title, an author and possibly a publisher. We may have several physical copies of the same book; the copies are numbered 1, 2, 3… within each ISBN.
> 11. Each copy is always in one state: available, issued or lost.
> 12. When a copy is lent out we record a loan: a loan id, the issue date, the due date, and later the return date. A loan is for one copy only, and once recorded it can never be moved to another copy.
> 13. A loan is made either by a student or by a teacher — never both, and never nobody.
> 14. A student may hold at most 3 books at one time; a teacher may hold at most 5. A late return is fined 2 rupees per day.
> 15. Salaries, the hostel and the timetable are **not** part of this system.

### 2.2 The final list of business rules

### 2.3 Entities, attributes and UIDs

### 2.4 Relationships as ERDish sentences

### 2.5 The final ERD as text

**Part 1 — Academic**

```
 ┌───────────────┐                              ┌────────────────┐
 │ BRANCH        │                              │ STUDENT        │
 │ # code        │┼- - - - - - - - ────────────<│ # roll number  │
 │ * name        │  may be home of / must be    │ * name         │
 │ o head name   │  enrolled in                 │ * email        │
 └───┬───────┬───┘                              │ o phone        │
     ┆       ┆                                  │ o date of birth│
     ┆       ┆                                  │ * admission    │
     ┆       ┆                                  └───────┬────────┘
     ┆       ┆                                          ┆ may be in
     ┆       ┆ may offer /                              ┆
     ┆       ┆ may be offered by                ┌───────┴────────┐
     ┆       ┆                                  │ ENROLLMENT     │‖ (barred to STUDENT
     ┆       ┆                                  │ * semester     │   and to SUBJECT)
     ┆       ┆                                  │ o marks        │
     ┆       ┆                                  │ o grade        │
     ┆       ┆                                  └───────┬────────┘
     ┆       ┆                                          │ must be in
     ┆       ┆ (dashed both halves,             ┌───────┴────────┐
     ┆       ┆  crow's foot at SUBJECT)         │ SUBJECT        │
     ┆       └- - - - - - - - - - - - - - - - -<│ # code         │
     ┆                                          │ * title        │
     ┆ may employ /                             │ * credits      │
     ┆ may belong to                            └───────┬────────┘
     ┆                                                  ┆ may be taught through
 ┌───┴───────────┐                              ┌───────┴────────┐
 │ TEACHER       │- - - - - - - - - - - - - - -<│ TEACHES        │‖ (barred to TEACHER
 │ # teacher id  │  may teach through           │ (no attributes)│   and to SUBJECT)
 │ * name        │                              └────────────────┘
 │ o email       │
 │ o joining date│┐
 └───────────────┘┆  may report to / may be head of  (recursive "pig's ear",
        ┆- - - - -┘  single end = the head, crow's foot end = the teachers)
```

**Part 2 — Fees**

```
 ┌────────────────┐                              ┌────────────────┐
 │ STUDENT        │┼- - - - - - - - ──────◇─────<│ FEE PAYMENT    │
 │ (as above)     │  may make / must be made by  │ # payment id   │
 └────────────────┘  ◇ = cannot be moved to      │ * amount       │
                        another student          │ * paid on      │
                                                 │ o pay mode     │
                                                 └────────────────┘
```

**Part 3 — Library**

```
 ┌────────────────┐                        ┌────────────────┐                        ┌────────────────┐
 │ BOOK           │                        │ COPY           │                        │ LOAN           │
 │ # ISBN         │┼- - - - - ─────────‖──<│ # copy number  │┼- - - - - - ───◇──────<│ # loan id      │
 │ * title        │  may have /            │ * status       │  may be lent in /      │ * issue date   │
 │ * author       │  must be a copy of     └────────────────┘  must be for           │ * due date     │
 │ o publisher    │  ‖ = barred: UID of COPY                    ◇ = cannot move to    │ o return date  │
 └────────────────┘      is ISBN + copy number                    another copy        └───────┬────────┘
                                                                                             │ must be
                                                                       ┌─────────────────────)─────────┐  borrowed by
                                                                       │           arc: exactly one    │
                                                                       │                               │
                                                             ┌─────────┴──────┐              ┌─────────┴──────┐
                                                             │ STUDENT        │              │ TEACHER        │
                                                             │ (as above)     │              │ (as above)     │
                                                             └────────────────┘              └────────────────┘
                                                        (each STUDENT / TEACHER may borrow through one or more LOANs)
```

Board layout tip: put BRANCH top-left, STUDENT top-middle, TEACHER bottom-left, SUBJECT bottom-middle, the two intersection entities between them, FEE PAYMENT to the right of STUDENT, and the library trio on the far right with the arc coming back to STUDENT and TEACHER.

### 2.6 Time and normalization check

### 2.7 The physical table list

---

## Break (10 min)

---

## Block 3 — Revision: 20 "which is it?" drills (15 min)

Read each one aloud; students shout or raise the left hand for the first option and the right hand for the second. Answers are in brackets.

1. STUDENT's phone: mandatory or optional?
2. STUDENT's date of birth: volatile or non-volatile?
3. COPY's status: volatile or non-volatile?
4. BRANCH–STUDENT: one-to-many or many-to-many?
5. TEACHER–SUBJECT: one-to-many or many-to-many?
6. COPY–BOOK: barred or not barred?
7. FEE PAYMENT–STUDENT: barred or not barred?
8. "LOAN borrowed by STUDENT or TEACHER": arc or subtype?
9. "PERSON is a STUDENT or a TEACHER": arc or subtype?
10. Roll number: natural UID or artificial UID?
11. Payment id: natural or artificial UID?
12. ISBN + copy number: simple or composite UID?
13. Email in STUDENT: primary UID or secondary UID?
14. A cell holding "CS201, CS202": 1NF or 2NF problem?
15. "Student name" stored in ENROLLMENT (UID roll number + subject code): 2NF or 3NF problem?
16. "Branch name" stored in STUDENT next to branch code: 2NF or 3NF problem?
17. TEACHER reports to TEACHER: recursive or hierarchical?
18. COLLEGE → BRANCH → SUBJECT, a chain of one-to-many: recursive or hierarchical?
19. In the physical model a "must be" relationship gives a foreign key that is NOT NULL or NULL allowed?
20. ENROLLMENTS primary key: simple or compound?

---

## Block 4 — Mock Test 1: 40 exam-style MCQs (60 minutes)

**Instructions for students:** No notes. One answer per question unless the question says "Choose two". Write the letter(s) on the answer sheet. 90 seconds per question on average. Pass mark for this mock: 24 out of 40 (60%, the same as the real exam).

### Section 1 — What is a Database? (Q1–Q7)

1. What is the main purpose of a database?
   A. To replace the need for computers in an office
   B. To keep related data in one place so it can be shared, kept correct and searched
   C. To draw entity relationship diagrams
   D. To print reports faster than a spreadsheet

2. Which of these is NOT one of the five components of a database system?
   A. Hardware
   B. Procedures
   C. The internet
   D. People

3. In which database model can one child record be linked to more than one parent record?
   A. Flat file
   B. Hierarchical
   C. Network
   D. Relational

4. Which two are characteristics of a relational database? (Choose two.)
   A. The order in which rows are stored changes their meaning
   B. Each cell holds exactly one value
   C. Tables are linked by matching values, not by physical pointers
   D. All the data is kept in one large file

5. A clerk in the fee office can see only roll number, name and amount due, and nothing else. This is an example of which level of data abstraction?
   A. Physical (internal) level
   B. Logical (conceptual) level
   C. External (view) level
   D. Storage level

6. In storage terminology, a group of related fields that together describe one student is called a:
   A. Bit
   B. Byte
   C. Record
   D. File

7. Which sequence shows the order in which database technology developed?
   A. Relational → hierarchical → flat files → object-oriented
   B. Flat files → hierarchical and network → relational → object-oriented
   C. Object-oriented → relational → flat files → network
   D. Hierarchical → flat files → relational → network

### Section 2 — The Language of Database and Data Modeling (Q8–Q14)

8. Which two are good sources when gathering requirements for a new database? (Choose two.)
   A. Interviewing the people who do the work every day
   B. Guessing what the users probably want
   C. Reading the registers and forms the office already uses
   D. Copying another college's database without asking

9. "A student's fees must be fully paid before the hall ticket is issued." This is best described as a:
   A. Structural business rule
   B. Procedural business rule
   C. Data type
   D. Unique identifier

10. Which rule cannot be shown on the ERD and must be enforced by additional programming?
    A. Each student belongs to one branch
    B. Each subject has a title
    C. A student may not have more than three books out at the same time
    D. Marks are optional

11. Which statement about the structure of a single table is TRUE?
    A. A cell may hold a list of values
    B. Each row is identified by the primary key
    C. Two columns in the same table may have the same name
    D. The order of the rows changes their meaning

12. The description of the tables, their columns and data types is called the:
    A. Instance
    B. Schema
    C. Record
    D. Transaction

13. The components of a conceptual data model are:
    A. Tables, rows and columns
    B. Entities, attributes and relationships
    C. Files, records and fields
    D. Primary keys and foreign keys only

14. One instance of the entity STUDENT (for example, Ravi Kumar) corresponds in the database to:
    A. A table
    B. A column
    C. A row
    D. A schema

### Section 3 — Data Modeling: Creating the Physical Model (Q15–Q34)

15. Which is the best definition of an entity?
    A. A single value stored in a cell
    B. A thing of importance about which the business needs to store data
    C. The line drawn between two boxes
    D. A rule about who may log in

16. Which attribute of STUDENT is most likely to be volatile?
    A. Date of birth
    B. Admission date
    C. Phone number
    D. Roll number

17. Which two statements about supertypes and subtypes are TRUE? (Choose two.)
    A. A subtype inherits the attributes and relationships of its supertype
    B. An instance of the supertype may belong to two subtypes at the same time
    C. Each instance of the supertype belongs to exactly one subtype
    D. A subtype cannot have attributes of its own

18. TEACHER has no attribute that is unique, never empty and never changes, so the designer adds "teacher id" only for the database. This is a(n):
    A. Candidate UID
    B. Artificial UID
    C. Composite UID
    D. Secondary UID

19. Look at the entity below. Which attribute may be left empty for some students?
    ```
    STUDENT
    # roll number
    * name
    o phone
    * admission date
    ```
    A. roll number
    B. name
    C. phone
    D. admission date

20. "Each STUDENT must be enrolled in one and only one BRANCH." Which statement is TRUE?
    A. A student may exist without a branch
    B. Every student has exactly one branch
    C. A student may be in several branches
    D. Every branch must have at least one student

21. On the ERD, the line between BRANCH and TEACHER is dashed on both halves, has a single line end at BRANCH and a crow's foot at TEACHER. Which ERDish sentence is correct?
    A. Each TEACHER must belong to one and only one BRANCH
    B. Each TEACHER may belong to one and only one BRANCH
    C. Each BRANCH must employ one or more TEACHERs
    D. Each TEACHER may belong to one or more BRANCHes

22. In the ERD notation, a dashed half of a relationship line means:
    A. One or more
    B. One and only one
    C. May be (optional)
    D. Must be (mandatory)

23. Each BRANCH may offer one or more SUBJECTs, and each SUBJECT may be offered by one and only one BRANCH. This relationship is:
    A. One-to-one
    B. One-to-many
    C. Many-to-many
    D. Recursive

24. Each STUDENT may take one or more SUBJECTs, and each SUBJECT may be taken by one or more STUDENTs. In the conceptual model this is:
    A. Not allowed and must be deleted
    B. A many-to-many relationship, which is allowed in the conceptual model and resolved later
    C. A barred relationship
    D. An arc

25. A FEE PAYMENT, once recorded for one STUDENT, can never be moved to another STUDENT. On the ERD this is shown by:
    A. A crow's foot at the STUDENT end
    B. A diamond on the relationship line (non-transferable)
    C. A dashed line
    D. A bar across the line

26. To resolve the many-to-many relationship between TEACHER and SUBJECT, the designer:
    A. Adds a foreign key attribute to TEACHER
    B. Adds a new intersection entity with a one-to-many relationship to each side
    C. Removes one of the two entities
    D. Draws an arc across the two entities

27. The intersection entity ENROLLMENT is barred to both STUDENT and SUBJECT. Its UID is:
    A. A new artificial number only
    B. The UIDs of STUDENT and SUBJECT together
    C. The semester
    D. The marks

28. A short bar across the relationship line at the COPY end of BOOK–COPY means:
    A. The relationship is optional
    B. BOOK's UID is part of COPY's UID
    C. COPY has no UID
    D. The relationship is many-to-many

29. "Each TEACHER may report to one and only one TEACHER." This relationship is:
    A. Hierarchical
    B. Recursive
    C. An arc
    D. A subtype

30. Which two statements about an arc are TRUE? (Choose two.)
    A. For each instance, exactly one of the relationships in the arc applies
    B. It is drawn across two or more relationships that leave the same entity
    C. All the relationships in an arc must go to the same entity
    D. It is another name for a recursive relationship

31. "A LOAN is borrowed by a STUDENT or a TEACHER" can be drawn as an arc, or by making STUDENT and TEACHER subtypes of a BORROWER supertype. Which statement is TRUE?
    A. Only the arc is correct
    B. Both show the same business situation; the supertype is preferred when STUDENT and TEACHER share attributes and relationships
    C. The subtype way is wrong because LOAN has its own UID
    D. An arc and a barred relationship are the same thing

32. The college decides to keep every fee payment instead of one "fees paid" amount per student. What changes in the model?
    A. Nothing changes
    B. A new entity FEE PAYMENT with a date is added, one instance per payment, with its own UID
    C. STUDENT gets one more optional attribute
    D. BRANCH is removed

33. A marks sheet has a column "subjects" holding "CS201, CS202, MA101" in one cell. Which normal form does it break?
    A. First normal form
    B. Second normal form
    C. Third normal form
    D. It breaks no rule

34. In ENROLLMENT (UID: roll number + subject code), the attribute "student name" depends on roll number alone. This breaks:
    A. First normal form
    B. Second normal form
    C. Third normal form
    D. No rule

### Section 4 — Mapping the Physical Model (Q35–Q40)

35. The entity BRANCH with attributes code, name and head name becomes, in the physical model:
    A. A table BRANCH with three attributes
    B. A table BRANCHES with columns BRANCH_CODE, BRANCH_NAME and HEAD_NAME
    C. Three separate tables
    D. One row

36. The attribute "admission date" should be stored using which data type?
    A. VARCHAR2(10)
    B. NUMBER(8)
    C. DATE
    D. CHAR(10)

37. When mapping an ERD, the attribute marked `#` becomes:
    A. A NOT NULL column that is not a key
    B. The primary key of the table
    C. A foreign key
    D. An optional column

38. Each STUDENT must be enrolled in one and only one BRANCH; each BRANCH may be the home of one or more STUDENTs. In the physical model the foreign key is placed:
    A. In BRANCHES, allowing NULL
    B. In STUDENTS as BRANCH_CODE, NOT NULL
    C. In both tables
    D. In a new table

39. COPY is barred to BOOK (UID: ISBN + copy number). In the COPIES table:
    A. Copy number alone is the primary key
    B. ISBN is a foreign key to BOOKS and also part of the composite primary key
    C. ISBN is not stored in COPIES
    D. The primary key must be an artificial number

40. Which statement about a foreign key is TRUE?
    A. It must always have the same name as the primary key it points to
    B. It must have the same data type as the primary key it points to
    C. It can never be NULL
    D. It must always be a NUMBER

---

## Homework (bring to Day 9)

1. **Create your free Oracle account** at https://profile.oracle.com (use your college email, remember the password).
2. **Log in once** to https://livesql.oracle.com with that account, so any sign-in problem is solved before class, not during it.
3. **Bring a laptop** (charged) on Day 9 and every day after. Laptops are needed for the whole of Part B.
4. **Re-do the College table list from memory** (all ten tables) and check it against Block 2.7. On Day 9 you will type it in.

---

## One-slide summary

- The design path: requirements → rules → entities and attributes → UIDs → relationships → resolve (M:M, arc, recursive) → add time → normalize → physical model.
- Structural rules become boxes and lines; procedural rules and limits go on the programmers' list.
- The College design: 10 entities, 10 tables; ENROLLMENT and TEACHES resolve the two M:M; COPY is barred to BOOK; TEACHER reports to TEACHER; LOAN has an arc to STUDENT or TEACHER; FEE PAYMENT keeps history over time.
- `#` → primary key, `*` → NOT NULL, `o` → NULL allowed, line → foreign key on the many side, "must be" → NOT NULL.
- The pairs to know cold: mandatory/optional, volatile/non-volatile, 1:M/M:M, barred/not, arc/subtype, recursive/hierarchical, 1NF/2NF/3NF, composite/artificial UID.
- A design built from an ERD step by step is usually already in 3NF; normalization is the final check.
- Mock Test 1 pass mark is 24/40; under 24 means redo the Days 3–6 homework.
- Part A is finished. From Day 9: laptops, Live SQL, and the same ten tables built for real.

## Simple glossary

| Word | Meaning in one line |
|---|---|
| Design path | The ordered steps from requirements to the physical model |
| Structural rule | A rule about what data exists and how it relates; shown in the ERD |
| Procedural rule | A rule about what must happen and in what order; not shown in the ERD |
| Entity | A thing of importance about which data is stored; becomes a table |
| Attribute | A fact about an entity; becomes a column |
| UID | The attribute(s) that pick out one instance; becomes the primary key |
| Candidate / secondary UID | An attribute that could be the UID; if not chosen, it becomes a unique column |
| Artificial UID | A made-up number used when no natural attribute is safe |
| Composite UID | A UID made of two or more attributes together |
| Optionality | Must be (solid) or may be (dashed) |
| Cardinality | One and only one (single line) or one or more (crow's foot) |
| ERDish | The sentence "Each A must be / may be … one and only one / one or more B" |
| Intersection entity | The new entity that resolves a many-to-many relationship |
| Barred relationship | A relationship whose parent UID is part of the child UID |
| Recursive relationship | A relationship from an entity to itself |
| Hierarchical relationship | A chain of one-to-many relationships |
| Arc | A mark across two or more relationships meaning exactly one applies |
| Non-transferable | A relationship that cannot be moved to another parent once set (diamond) |
| 1NF / 2NF / 3NF | One value per cell / depends on the whole UID / depends only on the UID |
| Physical model | The table list with data types, primary keys, foreign keys and NOT NULL |
| Mock test | A practice exam under the real time and pass mark |
