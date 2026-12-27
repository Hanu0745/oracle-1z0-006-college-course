# Day 06 — Time and Normalization

**Exam syllabus points covered today (1Z0-006 → "Data Modeling — Creating the Physical Model")**
- Tracking Data Changes Over Time: why track changes over time; identify data that changes over time; changes in UIDs after adding time to an ERD
- Normalization: purpose; rules of 1NF, 2NF, 3NF; apply them

**By the end of today, a student can:**
1. Give three College examples of data that changes over time and say why the old values matter.
2. Ask the three time questions about any attribute (do we need history? what is the time unit? how long do we keep it?).
3. Explain what happens to the UID when time is added to an entity, with the FEE PAYMENT and ENROLLMENT examples.
4. Say in one line each what 1NF, 2NF and 3NF mean.
5. Take a messy sheet through 1NF, 2NF and 3NF step by step, showing the tables after each step.
6. Explain the update, insert and delete problems that a table which is not normalized causes.

---

## Today's topics

**0. Recap**
- 5 quick questions from Day 5

**1. Data that changes over time**
- 1.1 Why track changes over time
- 1.2 Which College data changes over time
- 1.3 The three questions to ask

**2. Changing the ERD for time**
- 2.1 From "student pays a fee" to FEE PAYMENT with a date
- 2.2 From ENROLLMENT to semester in the UID
- 2.3 What happens to the UID when time is added
- 2.4 Date in the UID or a made-up id? (both are correct)

**3. Normalization: purpose and the three rules**
- 3.1 What normalization is for
- 3.2 The three problems a bad table causes
- 3.3 One phrase we need: "depends on"
- 3.4 The three rules: 1NF, 2NF, 3NF

**4. Worked example: the messy marks sheet**
- 4.1 The starting sheet
- 4.2 Step 1 — 1NF
- 4.3 Step 2 — 2NF
- 4.4 Step 3 — 3NF
- 4.5 Check that the three problems are gone

**5. Practice**
- 5.1 Normalize the library register
- 5.2 Normalize the fee sheet
- 5.3 Check the College ERD against 1NF, 2NF, 3NF
- 5.4 Add time to one relationship

**6. 10 exam-style MCQs**

---
## Time plan

| Time | Block | What we do |
|---|---|---|
| 0:00 – 0:10 | 0 | Recap: 5 quick questions from last class |
| 0:10 – 0:35 | 1 | Data that changes over time; the three questions |
| 0:35 – 1:05 | 2 | Changing the ERD for time; what happens to the UID |
| 1:05 – 1:30 | 3 | Normalization: purpose, the three problems, the three rules |
| 1:30 – 1:40 | — | Break |
| 1:40 – 2:15 | 4 | Worked example: messy marks sheet → 1NF → 2NF → 3NF |
| 2:15 – 2:45 | 5 | Practice on paper |
| 2:45 – 2:55 | 6 | 10 MCQs |
| 2:55 – 3:00 | last | Key points, homework |

---

## Block 0 — Recap (10 min)

Ask quickly, one-line answers:
1. How do we resolve a many-to-many relationship? (Add an intersection entity in the middle; two one-to-many lines.)
2. What is the UID of ENROLLMENT and what kind is it? (Roll number + subject code; composite, barred to both parents.)
3. A teacher reports to another teacher — what kind of relationship is that? (Recursive; UID unchanged.)
4. A loan is taken by a student OR a teacher — what do we draw? (An arc across the two lines.)
5. One-line difference between an arc and a supertype/subtype. (Arc: "or" across relationships to separate entities. Subtype: "or" inside one entity whose kinds share attributes.)

## Block 1 — Data that changes over time (25 min)

### 1.1 Why track changes over time

> **In simple words:** "Ravi's marks in Database Systems are 88. He re-writes the exam next year and gets 92. Do we overwrite the 88? If we do, we lose the fact that he had to repeat, and we can never answer 'how many students improved after a re-exam?'. Sometimes the **old value matters** as much as the new one."

**Tracking changes over time** (plain meaning): keeping the **old values** of some data instead of overwriting them, so that we can answer questions about the past.

Reasons a college needs history:
- **Money:** every fee payment must be kept for accounts and audits, not just the latest one.
- **Records:** a student's marks in every semester, not just the current one.
- **Responsibility:** who borrowed the book that went missing, and when.
- **Reports:** "how many students changed branch last year?" cannot be answered if we only store today's branch.

### 1.2 Which College data changes over time

Two questions about every attribute: **does it change?** and **if it changes, do we need the old value?**

| Data | Changes? | Old value needed? | What we do |
|---|---|---|---|
| Student's date of birth | Never | — | Ordinary attribute |
| Student's phone | Sometimes | No | Ordinary attribute; just overwrite |
| Copy status (AVAILABLE / ISSUED / LOST) | Often | No — the loans keep the story | Ordinary attribute; overwrite |
| Fees paid by a student | Many times | Yes, every payment | One **instance per payment**: FEE PAYMENT entity with a date |
| Marks in a subject | Once per semester (more with re-exams) | Yes | One ENROLLMENT instance per student per subject **per semester** |
| A book copy on loan | Many times | Yes, every loan | One LOAN instance per loan, with issue and return dates |
| A student's branch | Rarely (branch change) | Yes, for records | A BRANCH HISTORY entity with a from date |
| A teacher's head | Sometimes (head changes) | Usually yes | A "reports to" history with from and to dates |

If both answers are **yes**, we must keep history — and that changes the design.

### 1.3 The three questions to ask

When a requirement mentions time, ask the person who gave it:

| Question | Plain meaning | College example |
|---|---|---|
| **Do we need history?** | Is the old value ever needed, or only the current one? | Fees: yes. Phone: no. |
| **What is the time unit?** | Day? Semester? Academic year? Exact time? | Fees: the day. Marks: the semester. Loans: the day. |
| **How long do we keep it?** | Forever? Until the student leaves? A fixed number of years? | Fees: 7 years for audit. Marks: forever (transcripts). |

> **In simple words:** "The answers decide the design. 'The semester' as time unit means semester goes into the ENROLLMENT UID. 'The day' for fees means a date on each payment."

## Block 2 — Changing the ERD for time (30 min)

### 2.1 From "student pays a fee" to FEE PAYMENT with a date

**Before time (wrong for fees):**
```
 ┌──────────────────┐
 │ STUDENT          │
 │ # roll number    │
 │ * name           │
 │ o fee paid       │   ← only ONE value; the second payment overwrites the first
 └──────────────────┘
```

Ravi paid 45,000 in August 2024 and 45,000 again in January 2025. One attribute cannot hold two payments, and "fee1, fee2, fee3" attributes break the one-value rule from Day 1 (see 1NF later today).

**After time — the payment becomes its own entity:**
```
 ┌──────────────────┐                             ┌──────────────────┐
 │ STUDENT          │  makes / made by            │ FEE PAYMENT      │
 │ # roll number    │- - - - - - - - - - - - - -<─┤ # payment id     │
 │ * name           │  (STUDENT may, many;        │ * amount         │
 │ * email          │   FEE PAYMENT must, one)    │ * paid on        │
 └──────────────────┘                             │ o pay mode       │
                                                  └──────────────────┘
```
"Each STUDENT **may** make **one or more** FEE PAYMENTs. Each FEE PAYMENT **must** be made by **one and only one** STUDENT."

The pattern: **an attribute that has a value per point in time becomes an entity**, with one instance per point in time, and the time itself (`paid on`) is an attribute of the new entity.

### 2.2 From ENROLLMENT to semester in the UID

On Day 5 we gave ENROLLMENT the UID roll number + subject code. Now ask the time question: can Ravi be enrolled in CS201 in **two different semesters** (say, he failed and repeats)? If the college says yes, the same pair appears twice and the old UID is no longer unique.

**Before time:**
```
 STUDENT  - - - - -<┼ ENROLLMENT ┼>- - - - -  SUBJECT
                      * semester            UID = roll number + subject code
                      o marks
                      o grade
```

**After time — semester joins the UID:**
```
 STUDENT  - - - - -<┼ ENROLLMENT ┼>- - - - -  SUBJECT
                      # semester            UID = roll number + subject code + semester
                      o marks
                      o grade
```
The only visible change is `*` semester becoming `#` semester. But the meaning changed: one instance per student per subject **per semester**. (This is Day 5's UID variation 2: barred to both parents plus an own attribute.)

### 2.3 What happens to the UID when time is added

This is the exam point. When we keep history, **one instance becomes many instances**, one per point in time. The UID must now tell them apart, so it needs **something about time** — a date, a semester, an attempt number — or the entity gets a new made-up id.

| Entity | UID before time | UID after adding time | Plain reason |
|---|---|---|---|
| fee paid (attribute of STUDENT) | roll number | FEE PAYMENT: roll number + paid on, or **payment id** | Ravi pays twice; roll number alone is no longer unique |
| ENROLLMENT | roll number + subject code | roll number + subject code + **semester** | a repeated subject gives a second instance for the same pair |
| a copy on loan | ISBN + copy number | LOAN: copy + issue date, or **loan id** | the same copy is lent many times |
| student's branch | roll number | BRANCH HISTORY: roll number + **from date** | Priya moved from ECE to CSE in year 2 |
| subject fee amount | subject code | SUBJECT FEE: subject code + **effective date** | CS201 cost 20,000 in 2024 and 22,000 in 2025 |

> **In simple words:** "Whenever you add time, ask: 'is one of these still unique on its own?' If not, put the date, the semester or the attempt number into the UID — or give the new entity a made-up id."

### 2.4 Date in the UID or a made-up id? (both are correct)

| Option | Example | Good side | Weak side |
|---|---|---|---|
| Put the time attribute in the UID | FEE PAYMENT: roll number + paid on | Natural, no extra attribute | Two payments by the same student on the same day would clash |
| Give the entity an artificial UID | FEE PAYMENT: `#` payment id, with the STUDENT relationship not barred | Always unique, short, simple | The id has no meaning on its own |

In our College we chose **payment id** for FEE PAYMENT and **loan id** for LOAN.

> 📌 **Exam-likely:** "After adding the element of time to an entity, the unique identifier…" → **usually needs an extra attribute such as a date or period, or the entity gets a new artificial UID.** "Which of these needs history?" → fees paid, marks, loans, salary, prices — **not** name or date of birth.

> ✏️ **Activity 1 (5 min, pairs):** For each item say (a) does it change, (b) do we need the old value, (c) what is the UID after time is added: a student's hostel room; the price of a book; the status of a book copy; a teacher's branch; a student's email.; teacher's branch — rarely, yes, teacher id + from date; email — rarely, no, unchanged.)

## Block 3 — Normalization: purpose and the three rules (25 min)

### 3.1 What normalization is for

**Normalization** (plain meaning): a set of **checks** we run on our design to make sure **each fact is stored only once, in the right place**. It removes repeated data and the mistakes repeated data causes.

> **In simple words:** "Normalization is like tidying a cupboard. Everything has one place. If the same shirt is on three shelves, one day one of them will be dirty and you won't know which is the real one."

Purpose in two lines: **no repeated data** (the same fact written in many rows) and **no update mistakes** (changing it in some rows and forgetting others).

### 3.2 The three problems a bad table causes

Look at this single "everything in one sheet" table:

```
 STUDENT MARKS (one big sheet)
 roll | name  | branch | branch head | subject | marks | teacher      | teacher email
 -----+-------+--------+-------------+---------+-------+--------------+---------------------
 101  | Ravi  | CSE    | Dr. Rao     | CS201   | 88    | Prof. Lakshmi| lakshmi@college.edu
 101  | Ravi  | CSE    | Dr. Rao     | CS202   | 79    | Prof. Anand  | anand@college.edu
 102  | Priya | CSE    | Dr. Rao     | CS201   | 92    | Prof. Lakshmi| lakshmi@college.edu
 103  | Arjun | ECE    | Dr. Iyer    | EC201   | 74    | Prof. Bhaskar| bhaskar@college.edu
```

| Problem | What goes wrong | Example |
|---|---|---|
| **Update problem** | The same fact must be changed in many rows; miss one and the data no longer agrees with itself | CSE gets a new head → change 3 rows. Change 2, forget 1 → CSE now shows two heads |
| **Insert problem** | You cannot add a fact until some *other*, unrelated fact exists | New subject CS204 taught by Prof. Anand cannot be written down until a student enrols in it, because roll cannot be empty |
| **Delete problem** | Deleting one fact accidentally deletes another | Arjun leaves → delete his row → we lose that EC201 is taught by Prof. Bhaskar, and his email |

### 3.3 One phrase we need: "depends on"

**Depends on** (plain meaning): attribute B **depends on** attribute A when knowing A tells you **exactly one** value of B.
- Knowing the roll number tells you the name → name **depends on** roll.
- Knowing the branch tells you the branch head → branch head **depends on** branch.
- Knowing the roll alone does **not** tell you the marks (which subject?) → marks depend on roll **and** subject together.

Books write this as roll → name. Read the arrow as "tells you".

### 3.4 The three rules: 1NF, 2NF, 3NF

**Normal form** (plain meaning): a level of tidiness. A table "is in 2NF" means it passes the first two checks.

| Form | Rule in plain words | Check question |
|---|---|---|
| **1NF** | Every attribute holds **one value** (no lists in a cell), and there are **no repeating groups** (no subject1, subject2, subject3). Each instance has a UID. | "Is there a list inside a cell, or a set of numbered columns?" |
| **2NF** | 1NF **and** every non-UID attribute depends on the **whole** UID, not just part of it. Only matters when the UID is composite. | "Does this attribute depend on only *one piece* of the UID?" |
| **3NF** | 2NF **and** no non-UID attribute depends on **another non-UID attribute**. | "Does this attribute depend on something that is not the UID?" |

> **In simple words (the memory line):** "Every non-UID attribute must depend on **the key, the whole key, and nothing but the key**. The key → 1NF. The whole key → 2NF. Nothing but the key → 3NF."

Two exam names for the two mistakes: a **partial dependency** is an attribute that depends on only part of the UID (breaks 2NF); a **transitive dependency** is an attribute that depends on another non-UID attribute (breaks 3NF).

> 📌 **Exam-likely:** "A table with one value per cell and no repeating groups is in…" → **1NF**. "A non-UID attribute depends on part of a composite UID" → **breaks 2NF**. "A non-UID attribute depends on another non-UID attribute" → **breaks 3NF**. "Can a table with a single-attribute UID break 2NF?" → **no**, 2NF only concerns composite UIDs.

> ✏️ **Activity 2 (5 min):** Which rule is broken? (a) BOOK with an attribute authors = "Cormen, Leiserson, Rivest"; (b) LOAN with UID (ISBN, copy number, issue date) that also stores title; (c) TEACHER with attributes branch code and branch head. 1NF — a list in a cell; (b) 2NF — title depends on ISBN alone; (c) 3NF — branch head depends on branch code, not on teacher id.)

## Break (10 min)

## Block 4 — Worked example: the messy marks sheet (35 min)

### 4.1 The starting sheet

The exam cell keeps one sheet per year. Here are three rows of it:

```
 roll | name  | branch | branch head | subject1 | title1            | marks1 | teacher1      | temail1               | subject2 | title2            | marks2 | teacher2      | temail2
 -----+-------+--------+-------------+----------+-------------------+--------+---------------+-----------------------+----------+-------------------+--------+---------------+-----------------------
 101  | Ravi  | CSE    | Dr. Rao     | CS201    | Database Systems  | 88     | Prof. Lakshmi | lakshmi@college.edu   | CS202    | Operating Systems | 79     | Prof. Anand   | anand@college.edu
 102  | Priya | CSE    | Dr. Rao     | CS201    | Database Systems  | 92     | Prof. Lakshmi | lakshmi@college.edu   | CS203    | Data Structures   | 67     | Prof. Lakshmi | lakshmi@college.edu
 103  | Arjun | ECE    | Dr. Iyer    | EC201    | Digital Electron. | 74     | Prof. Bhaskar | bhaskar@college.edu   | EC202    | Signals and Sys.  | 58     | Prof. Bhaskar | bhaskar@college.edu
```

Ask the class: "What if a student takes a third subject?" (Add subject3 columns? Then every other student has empty columns. What about a sixth subject? This is the **repeating group** problem.)

> **In simple words:** "We are going to clean this sheet in three steps. After each step I will stop and we will look at the tables we have. Do not jump ahead."

### 4.2 Step 1 — 1NF: one value per cell, no repeating groups

**Check:** Are there lists in cells? No. Are there numbered columns (subject1, subject2)? **Yes** — a repeating group.

**Fix:** Make **one row per student per subject**. Drop the numbers from the column names. The UID is now **roll + subject** (roll alone is repeated).

**After step 1 (1NF):**
```
 STUDENT MARKS        UID = roll + subject
 roll | name  | branch | branch head | subject | title             | marks | teacher       | teacher email
 -----+-------+--------+-------------+---------+-------------------+-------+---------------+---------------------
 101  | Ravi  | CSE    | Dr. Rao     | CS201   | Database Systems  | 88    | Prof. Lakshmi | lakshmi@college.edu
 101  | Ravi  | CSE    | Dr. Rao     | CS202   | Operating Systems | 79    | Prof. Anand   | anand@college.edu
 102  | Priya | CSE    | Dr. Rao     | CS201   | Database Systems  | 92    | Prof. Lakshmi | lakshmi@college.edu
 102  | Priya | CSE    | Dr. Rao     | CS203   | Data Structures   | 67    | Prof. Lakshmi | lakshmi@college.edu
 103  | Arjun | ECE    | Dr. Iyer    | EC201   | Digital Electron. | 74    | Prof. Bhaskar | bhaskar@college.edu
 103  | Arjun | ECE    | Dr. Iyer    | EC202   | Signals and Sys.  | 58    | Prof. Bhaskar | bhaskar@college.edu
```
Passed 1NF: one value per cell, no numbered columns, every row has a UID. Still lots of repetition (Ravi, Dr. Rao, lakshmi@ appear again and again) — that is fine for now; steps 2 and 3 fix it.

### 4.3 Step 2 — 2NF: every attribute must depend on the WHOLE UID (roll + subject)

**Check:** Go column by column and ask "does this depend on roll only, on subject only, or on both?"

| Column | Depends on | Verdict |
|---|---|---|
| name, branch, branch head | roll only | partial → move out |
| title, teacher, teacher email | subject only | partial → move out |
| marks | roll **and** subject | stays |

**Fix:** Split into three tables. Each moved column goes to a table whose UID is the piece it depends on. Keep roll and subject in the middle table as the links.

**After step 2 (2NF):**
```
 STUDENT               UID = roll                  SUBJECT           UID = subject
 roll | name  | branch | branch head               subject | title             | teacher       | teacher email
 -----+-------+--------+-------------              --------+-------------------+---------------+---------------------
 101  | Ravi  | CSE    | Dr. Rao                   CS201   | Database Systems  | Prof. Lakshmi | lakshmi@college.edu
 102  | Priya | CSE    | Dr. Rao                   CS202   | Operating Systems | Prof. Anand   | anand@college.edu
 103  | Arjun | ECE    | Dr. Iyer                  CS203   | Data Structures   | Prof. Lakshmi | lakshmi@college.edu
                                                   EC201   | Digital Electron. | Prof. Bhaskar | bhaskar@college.edu
 ENROLLMENT            UID = roll + subject        EC202   | Signals and Sys.  | Prof. Bhaskar | bhaskar@college.edu
 roll | subject | marks
 -----+---------+------
 101  | CS201   | 88
 101  | CS202   | 79
 102  | CS201   | 92
 102  | CS203   | 67
 103  | EC201   | 74
 103  | EC202   | 58
```
Passed 2NF: in ENROLLMENT the only non-UID attribute (marks) depends on the whole UID. STUDENT and SUBJECT have single-piece UIDs, so 2NF cannot be broken there. Ravi's name now appears once.

### 4.4 Step 3 — 3NF: no attribute may depend on a NON-UID attribute

**Check:** In each table, ask "does any attribute depend on something other than the UID?"

| Table | Column | Depends on | Problem | Verdict |
|---|---|---|---|---|
| STUDENT | branch head | branch (not the UID roll) | "Dr. Rao" repeated for every CSE student | transitive → move out |
| SUBJECT | teacher email | teacher (not the UID subject) | "lakshmi@" repeated for every subject she teaches | transitive → move out |
| ENROLLMENT | marks | the UID | none | stays |

**Fix:** Move branch head into a BRANCH table (UID branch code). Keep branch code in STUDENT as the link. Move teacher email into a TEACHER table (UID teacher id). Because one subject can have two teachers in our College (CS201: Dr. Rao and Prof. Lakshmi), the teacher–subject link is many-to-many, so it becomes the TEACHES intersection entity from Day 5.

**After step 3 (3NF):**
```
 BRANCH        UID = branch code        STUDENT                 UID = roll            SUBJECT       UID = subject
 branch code | head name                roll | name  | branch code                   subject | title
 ------------+----------                -----+-------+------------                   --------+------------------
 CSE         | Dr. Rao                  101  | Ravi  | CSE                           CS201   | Database Systems
 ECE         | Dr. Iyer                 102  | Priya | CSE                           CS202   | Operating Systems
                                        103  | Arjun | ECE                           CS203   | Data Structures
                                                                                     EC201   | Digital Electron.
 TEACHER              UID = teacher id                                                EC202   | Signals and Sys.
 teacher id | name          | email
 -----------+---------------+---------------------          TEACHES      UID = teacher id + subject
 3          | Prof. Lakshmi | lakshmi@college.edu           teacher id | subject
 4          | Prof. Anand   | anand@college.edu             -----------+--------
 5          | Prof. Bhaskar | bhaskar@college.edu           3          | CS201
                                                            3          | CS203
 ENROLLMENT           UID = roll + subject                  4          | CS202
 roll | subject | marks                                     5          | EC201
 -----+---------+------                                     5          | EC202
 101  | CS201   | 88      (six rows, unchanged from step 2)
 ...
```
Passed 3NF: every non-UID attribute depends on the key, the whole key, and nothing but the key. Every fact is now written **exactly once**.

> **In simple words:** "Look at what we ended with: BRANCH, STUDENT, SUBJECT, TEACHER, TEACHES, ENROLLMENT — exactly the boxes we drew on Days 3 to 5. If you draw the ERD well, normalization finds nothing to fix. If you start from a messy sheet, normalization *produces* the ERD."

### 4.5 Check that the three problems are gone

| Problem | Before (one sheet) | After (3NF) |
|---|---|---|
| Update | New CSE head → change every CSE row | Change **one** instance of BRANCH |
| Insert | Cannot record subject CS204 without a student | Add one SUBJECT instance; no student needed |
| Delete | Deleting Arjun loses EC201's teacher details | Delete Arjun's ENROLLMENT instances; SUBJECT and TEACHER untouched |

## Block 5 — Practice (30 min)

All on paper. Show the table(s) after **each** step, and write the UID of every table.

### 5.1 Normalize the library register (10 min)

The librarian keeps one register:

```
 member id | member name | member type | phone | ISBN          | title                    | author       | copy no | issue date | due date  | return date | fine per day
 ----------+-------------+-------------+-------+---------------+--------------------------+--------------+---------+------------+-----------+-------------+-------------
 101       | Ravi        | STUDENT     | 9800  | 9780073523323 | Database System Concepts | Silberschatz | 1       | 01-SEP-25  | 15-SEP-25 |             | 2
 102       | Priya       | STUDENT     |       | 9780133591620 | Operating System Concepts| Galvin       | 2       | 20-AUG-25  | 03-SEP-25 |             | 2
 5         | Bhaskar     | TEACHER     | 9333  | 9780132126953 | Digital Design           | Morris Mano  | 1       | 25-AUG-25  | 24-SEP-25 |             | 5
 103       | Arjun       | STUDENT     | 9600  | 9780073523323 | Database System Concepts | Silberschatz | 2       | 01-JUL-25  | 15-JUL-25 | 14-JUL-25   | 2
```

1. Is it in 1NF? Choose a sensible UID.
2. Apply 2NF: which columns depend on only part of the UID?
3. Apply 3NF: which columns depend on a non-UID column?
4. Write the final table list with UIDs.

### 5.2 Normalize the fee sheet (8 min)

The accounts office keeps this sheet:

```
 roll | name  | branch | branch fee per year | payment1 date | amount1 | mode1 | payment2 date | amount2 | mode2
 -----+-------+--------+---------------------+---------------+---------+-------+---------------+---------+--------
 101  | Ravi  | CSE    | 90000               | 05-AUG-24     | 45000   | UPI   | 10-JAN-25     | 45000   | UPI
 102  | Priya | CSE    | 90000               | 03-AUG-24     | 90000   | NETBANK|              |         |
 103  | Arjun | ECE    | 90000               | 20-AUG-24     | 45000   | CASH  | 15-JAN-25     | 45000   | UPI
 105  | Karthik| MECH  | 60000               | 15-AUG-24     | 30000   | CASH  |               |         |
```

Take it to 3NF. Show the tables after each step, with UIDs.

### 5.3 Check the College ERD against 1NF, 2NF, 3NF (7 min)

Take your College ERD v2 from Day 5. For each entity, answer: any multi-valued attribute or repeating group? Any attribute that depends on part of a composite UID? Any attribute that depends on another non-UID attribute?

### 5.4 Add time to one relationship (5 min)

Requirement: "The college wants to record every change of a student's branch, with the date it happened."

Draw the entity needed, mark its UID, and write the ERDish sentences.

## Block 6 — 10 exam-style MCQs

1. Which is the best reason to keep historical data?
   A. It makes the database smaller
   B. Old values are needed for reports, records and audits
   C. It removes the need for a UID
   D. It avoids the use of dates

2. A student pays fees several times a year. The best design is:
   A. Add attributes fee1, fee2, fee3 to STUDENT
   B. A separate FEE PAYMENT entity related to STUDENT, with a date
   C. Overwrite the fee attribute each time
   D. Store all payments in one attribute separated by commas

3. After adding time to the entity SUBJECT FEE, its unique identifier is most likely:
   A. Subject code only
   B. Subject code and effective date
   C. Fee amount
   D. Branch code

4. Which question is NOT one of the three time questions?
   A. Do we need history?
   B. What is the time unit?
   C. How long do we keep it?
   D. Which data type will the column use?

5. The main purpose of normalization is to:
   A. Make queries run faster
   B. Store each fact only once and avoid update, insert and delete problems
   C. Reduce the number of tables to one
   D. Remove all relationships

6. A table has an attribute phones containing "9800, 9700". Which rule is broken?
   A. 1NF  B. 2NF  C. 3NF  D. None

7. In a table with UID (roll number, subject code), the attribute student name depends only on roll number. This breaks:
   A. 1NF  B. 2NF  C. 3NF  D. No rule

8. In STUDENT (UID roll number), the attribute branch head depends on branch code, which is not the UID. This breaks:
   A. 1NF  B. 2NF  C. 3NF  D. No rule

9. Deleting the only student enrolled in a subject also removes the subject's teacher details. This is called the:
   A. Update problem  B. Insert problem  C. Delete problem  D. Time problem

10. Which design is in 3NF?
    A. STUDENT (roll number, name, branch code, branch head)
    B. STUDENT (roll number, name, branch code) and BRANCH (branch code, head name)
    C. STUDENT (roll number, name, subject1, subject2)
    D. ENROLLMENT (roll number + subject code, marks, student name)

## Homework (bring to Day 07)

1. **Time:** The college changes the tuition fee for each branch every academic year. Draw the entity (or entities) needed, mark the UID, and explain in two lines why branch code alone is not enough.
2. **Normalize:** The hostel keeps one sheet: room no, block, block warden, warden phone, student1, student2, student3, fee per month (which depends on the block). Take it to 3NF, showing the tables after each step, with UIDs.
3. **Think:** Write 3 lines: after moving branch head out of STUDENT, why did we still keep branch code inside STUDENT?
4. **Revise:** Bring your College ERD v2 (Day 5) and your Day 6 3NF check. On Day 7 we turn this ERD into the table list.

## One-slide summary

- Ask of every attribute: **does it change**, and **do we need the old value**? If yes to both, keep **history**.
- The three time questions: **do we need history? what is the time unit? how long do we keep it?**
- History turns one attribute into a **new entity** (FEE PAYMENT, LOAN, BRANCH HISTORY) with **one instance per point in time**.
- Adding time changes the **UID**: a date, semester or attempt number joins the UID, or the new entity gets an artificial id.
- **Normalization** = one fact in one place. It removes the **update, insert and delete problems**.
- **1NF:** one value per cell, no repeating groups. **2NF:** every attribute depends on the *whole* UID. **3NF:** on *nothing but* the UID.
- Memory line: **the key, the whole key, and nothing but the key.**
- A well-drawn ERD is already in 3NF; normalization is the check. A messy sheet normalized becomes the ERD.

## Simple glossary

| Word | Meaning in one line |
|---|---|
| Historical data | Old values we keep instead of overwriting |
| Time unit | The size of the time step we record: day, semester, year |
| Effective date / from date | The date from which a value applies |
| Normalization | Checks that make sure each fact is stored only once, in the right place |
| Normal form (1NF, 2NF, 3NF) | A level of tidiness a table has reached |
| Repeating group | A set of numbered attributes (subject1, subject2…) or a list inside one cell |
| Depends on | Knowing attribute A tells you exactly one value of attribute B |
| Partial dependency | An attribute depends on only part of a composite UID (breaks 2NF) |
| Transitive dependency | An attribute depends on another non-UID attribute (breaks 3NF) |
| Update problem | The same fact must be changed in many rows |
| Insert problem | A fact cannot be added until an unrelated fact exists |
| Delete problem | Deleting one fact accidentally removes another |
