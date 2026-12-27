# Day 04 — Relationships

**Exam syllabus points covered today (1Z0-006 → "Data Modeling — Creating the Physical Model")**
- Identifying Relationships: one-to-one, one-to-many, many-to-many
- Identifying Relationships: optionality; cardinality
- Identifying Relationships: non-transferable relationships
- Identifying Relationships: name a relationship
- Identifying Relationships: create ERDish sentences from ERDs; create ERDs from ERDish sentences

**By the end of today, a student can:**
1. Explain what a relationship is and why every relationship is read in two directions.
2. Give a good name to each direction of a relationship.
3. Read the optionality (must / may) and the cardinality (one / many) from a relationship line, and draw them.
4. Say whether a relationship is one-to-one, one-to-many or many-to-many, with a College example of each.
5. Write ERDish sentences from a diagram and draw a diagram from ERDish sentences.
6. Spot a non-transferable relationship and draw the diamond.
7. Draw the whole College ERD with every relationship (many-to-many lines still allowed).

---

## Today's topics

**0. Recap**
- Five quick questions from Day 3

**1. What a relationship is**
- 1.1 A relationship is a link between two entities
- 1.2 Two halves: each direction is read separately
- 1.3 Naming a relationship

**2. Optionality and cardinality**
- 2.1 Optionality: must be / may be
- 2.2 Cardinality: one and only one / one or more
- 2.3 The four-part reading of a line
- 2.4 The one-line notation we use on paper

**3. Types of relationship**
- 3.1 One-to-many (the everyday one)
- 3.2 Many-to-many (allowed for now)
- 3.3 One-to-one (rare)

**4. ERDish**
- 4.1 The sentence shape
- 4.2 From diagram to sentences
- 4.3 From sentences to diagram
- 4.4 Spot the mistake

**5. Non-transferable relationships**
- 5.1 Meaning and the diamond
- 5.2 College examples

**6. Practice**
- 6.1 Ten sentence → diagram drills
- 6.2 Ten diagram → sentence drills
- 6.3 Draw the College ERD

**7. 10 exam-style MCQs**

---
## Time plan

| Time | Block | What we do |
|---|---|---|
| 0:00 – 0:10 | 0 | Recap: 5 quick questions from last class |
| 0:10 – 0:35 | 1 | What a relationship is; two halves; naming |
| 0:35 – 1:10 | 2 | Optionality and cardinality; the four-part reading |
| 1:10 – 1:20 | — | Break |
| 1:20 – 1:40 | 3 | One-to-many, many-to-many, one-to-one |
| 1:40 – 2:05 | 4 | ERDish: sentences ↔ diagrams |
| 2:05 – 2:20 | 5 | Non-transferable relationships |
| 2:20 – 2:45 | 6 | Practice on paper |
| 2:45 – 2:55 | 7 | 10 MCQs |
| 2:55 – 3:00 | last | Key points, homework |

---

## Block 0 — Recap (10 min)

Ask quickly, one student each:
1. What do `#`, `*` and `o` mean in front of an attribute? (Part of the UID; mandatory; optional.)
2. Give one volatile attribute we should never store, and what to store instead. (Age → date of birth.)
3. What is a subtype? (One kind of a supertype; it inherits the supertype's attributes and UID and adds its own.)
4. Roll number is the UID of STUDENT; email is also unique. What do we call email? (A secondary UID; it was a candidate.)
5. Why is copy number alone not a UID for COPY? (Copy number 1 exists for every book; ISBN + copy number together are needed, a composite UID.)

---

## Block 1 — What a relationship is (25 min)

### 1.1 A relationship is a link between two entities

**Relationship** = a named connection between two entities that the business cares about. "A student is enrolled in a branch." "A copy is a copy of a book." "A teacher teaches a subject."

On Day 3 we said that an attribute answers one question with one value. When the answer is *another entity* — "Which branch is Ravi in?" → "CSE, an instance of BRANCH" — we do not write "branch" as an attribute of STUDENT. We draw a **line** between STUDENT and BRANCH instead.

> **In simple words:** "Boxes are the things. Lines are how the things are connected. A relationship line is a business rule you can see: 'every student belongs to a branch' is a structural rule from Day 2, and today we learn to draw it."

```
 ┌──────────────────┐                              ┌──────────────────┐
 │ STUDENT          │                              │ BRANCH           │
 │ # roll number    │──────────────────────────────│ # code           │
 │ * name           │        a relationship        │ * name           │
 │ * email          │                              │ o head name      │
 └──────────────────┘                              └──────────────────┘
```

### 1.2 Two halves: each direction is read separately

Every relationship line has **two ends**, and we read it **twice**: once standing at each entity and looking across at the other.

| Standing at | Looking at | Question | Answer for the College |
|---|---|---|---|
| STUDENT | BRANCH | How is one student connected to branches? | Each student is in exactly one branch, always |
| BRANCH | STUDENT | How is one branch connected to students? | A branch has many students, but a new branch may have none yet |

The two answers are different. That is why the line is drawn in two halves — the half nearest STUDENT records the STUDENT's answer, the half nearest BRANCH records the BRANCH's answer.

> **In simple words:** "Never read a line once. Stand at one box, read it, walk to the other box, read it again. Two boxes, two sentences."

### 1.3 Naming a relationship

Each direction gets its own **name**: a verb or verb phrase that makes the sentence read naturally. Write the name near the entity the sentence starts from.

| Entities | Good names (A → B / B → A) | Weak names |
|---|---|---|
| STUDENT – BRANCH | enrolled in / home of | is in / has |
| TEACHER – BRANCH | belongs to / employs | has / has |
| SUBJECT – BRANCH | offered by / offers | is related to |
| TEACHER – SUBJECT | teaches / taught by | has / has |
| STUDENT – SUBJECT | takes / taken by | has / has |
| BOOK – COPY | has (copies) / copy of | relates to |
| LOAN – COPY | for / lent out in | has |
| FEE PAYMENT – STUDENT | made by / makes | has |

Rules:
1. Name **both** directions.
2. Use a verb that says what actually happens ("offers", "teaches"), not "has" or "is related to", unless nothing better exists.

---

## Block 2 — Optionality and cardinality (35 min)

### 2.1 Optionality: must be / may be

**Optionality** = whether an instance **must** have the connection or only **may** have it. Plain words: "compulsory or not".

| Answer | Word in the sentence | How it is drawn (on the half of the line **nearest the entity you stand at**) |
|---|---|---|
| Compulsory | **must be** | **Solid** half-line |
| Not compulsory | **may be** | **Dashed** half-line |

- Each STUDENT **must be** enrolled in a BRANCH → the half nearest STUDENT is solid.
- Each BRANCH **may be** the home of STUDENTs (a new branch has none yet) → the half nearest BRANCH is dashed.

### 2.2 Cardinality: one and only one / one or more

**Cardinality** = **how many** instances of the other entity one instance can be linked to. Plain words: "one or many".

| Answer | Words in the sentence | How it is drawn (at the **far** end, next to the entity you are looking at) |
|---|---|---|
| Exactly one | **one and only one** | A single line ending |
| One or many | **one or more** | A **crow's foot** (three short lines, like a bird's foot) |

- Each STUDENT is in **one and only one** BRANCH → single line ending at BRANCH.
- Each BRANCH is home of **one or more** STUDENTs → crow's foot at STUDENT.

> 📌 The two things go on opposite halves of the line. **Must / may** is drawn on the half **nearest** the entity whose sentence you are saying. **One / many** is drawn at the **far** end, next to the other entity. Students mix these up every year — draw the STUDENT–BRANCH line twice on the board, once from each side.

```
 ┌──────────────┐                                        ┌──────────────┐
 │ STUDENT      │  enrolled in                  home of  │ BRANCH       │
 │              │>───────────────────  - - - - - - - - - │              │
 └──────────────┘                                        └──────────────┘
   ▲               ▲                    ▲                  ▲
   crow's foot     solid half nearest   dashed half        single line ending
   at STUDENT:     STUDENT:             nearest BRANCH:    at BRANCH:
   a BRANCH has    a STUDENT MUST       a BRANCH MAY       a STUDENT is in
   MANY students   have a branch        have students      ONE branch
```

### 2.3 The four-part reading of a line

For **each** direction you read four things, in this order:

| Part | Look at | Say |
|---|---|---|
| 1. Start | the entity you stand at | "Each STUDENT" |
| 2. Optionality | the half of the line nearest you: solid / dashed | "must be" / "may be" |
| 3. Name | the relationship name written at your end | "enrolled in" |
| 4. Cardinality + end | the far end: single / crow's foot, then the other entity | "one and only one BRANCH" / "one or more BRANCHes" |

Then walk to the other entity and do the same four parts again.

**STUDENT – BRANCH read both ways:**
- Each STUDENT **must be** enrolled in **one and only one** BRANCH.
- Each BRANCH **may be** the home of **one or more** STUDENTs.

> **In simple words:** "Four parts: who, must or may, the verb, how many of what. Then turn around and do it again. Every relationship in the exam is two sentences of four parts each."

### 2.4 The one-line notation we use on paper

Markdown and quick paper drills need a short way to write a line. We use this all day (the trainer draws the real symbols on the board):

```
   A >──────────  - - - - - - B        crow's foot ( > or < ) = "one or more" at that entity
                                       ───  solid half  = the entity on that side MUST
                                       - -  dashed half = the entity on that side MAY
                                       no crow's foot   = "one and only one"
```

So `STUDENT >────── - - - - BRANCH (enrolled in / home of)` means: crow's foot at STUDENT → a BRANCH is home of **one or more** STUDENTs; solid near STUDENT → each STUDENT **must be**; dashed near BRANCH → each BRANCH **may be**; no crow's foot at BRANCH → a STUDENT is in **one and only one** BRANCH.

> ✏️ **Activity 1 (5 min, pairs):** Write the two sentences for `COPY >────── ────── BOOK (copy of / has)`. Then ask: is "must" right on the BOOK side? A book we have just ordered has no copies yet — so the college decides BOOK **may** have copies and we change the BOOK half to dashed. Optionality is decided by the business, not by the drawing.

---

## Break (10 min)

---

## Block 3 — Types of relationship (20 min)

Look at the two far ends. Count the crow's feet: none, one, or two.

### 3.1 One-to-many (the everyday one)

**One-to-many (1:M)** = one instance on the "one" side links to many on the "many" side; each instance on the "many" side links back to exactly one. Drawn with **one crow's foot**.

| Relationship | ERDish | On paper |
|---|---|---|
| BRANCH – STUDENT | Each STUDENT must be enrolled in one and only one BRANCH. Each BRANCH may be the home of one or more STUDENTs. | `STUDENT >────── - - - - BRANCH` |
| BRANCH – SUBJECT | Each SUBJECT may be offered by one and only one BRANCH. Each BRANCH may offer one or more SUBJECTs. (HS101 Communication Skills is common to all, so optional.) | `SUBJECT >- - - - - - - - BRANCH` |
| STUDENT – FEE PAYMENT | Each FEE PAYMENT must be made by one and only one STUDENT. Each STUDENT may make one or more FEE PAYMENTs. | `FEE PAYMENT >────── - - - - STUDENT` |
| BOOK – COPY | Each COPY must be a copy of one and only one BOOK. Each BOOK may have one or more COPYs. | `COPY >────── - - - - BOOK` |

> **In simple words:** "Eight out of ten lines you ever draw are one-to-many. The 'many' side is the child, the 'one' side is the parent. Usually the child **must** have a parent and the parent **may** have children."

### 3.2 Many-to-many (allowed for now)

**Many-to-many (M:M)** = many on both sides. Drawn with a crow's foot at **both** ends.

| Relationship | ERDish | On paper |
|---|---|---|
| STUDENT – SUBJECT | Each STUDENT may take one or more SUBJECTs. Each SUBJECT may be taken by one or more STUDENTs. | `STUDENT >- - - - - - - -< SUBJECT` |
| TEACHER – SUBJECT | Each TEACHER may teach one or more SUBJECTs. Each SUBJECT may be taught by one or more TEACHERs. | `TEACHER >- - - - - - - -< SUBJECT` |

An M:M line is **correct in the conceptual model** — it says exactly what the business means. But a table cannot hold "many on both sides" directly, so on Day 5 every M:M line is replaced by a middle entity (ENROLLMENT, TEACHES). Today: draw it, name it, and circle it as "to be resolved".

### 3.3 One-to-one (rare)

**One-to-one (1:1)** = one on both sides. No crow's foot at either end.

Example: *Each BRANCH may be headed by one and only one TEACHER. Each TEACHER may head one and only one BRANCH.* → `BRANCH - - - - - - - - TEACHER (headed by / heads)`

One-to-one lines are rare. When you find one, ask two questions: "Should these be one entity?" and "Is it really one, or could it become many later?" In our College design we keep it simpler and store `o head name` as an attribute of BRANCH; the 1:1 line is shown so you can recognise the shape in the exam.

---

## Block 4 — ERDish (25 min)

### 4.1 The sentence shape

**ERDish** = the fixed English sentence pattern for reading and writing a relationship. It is the language the exam uses.

```
  Each  <ENTITY A>  must be / may be  <relationship name>  one and only one / one or more  <ENTITY B>
   │        │              │                  │                        │                        │
 always  stand here   solid / dashed     the verb at            single / crow's foot        look there
                      half near A        A's end                at B's end
```

Only two phrases for cardinality, always spelt in full: **one and only one** and **one or more**. Only two for optionality: **must be** and **may be**.

### 4.2 From diagram to sentences

1. Pick an entity. Say "Each <ENTITY>".
2. Look at the half of the line nearest it: solid → "must be", dashed → "may be".
3. Say the relationship name written at that end.
4. Look at the far end: single → "one and only one", crow's foot → "one or more". Say the other entity.
5. Swap sides and repeat.

Worked example: `LOAN >────── - - - - COPY (for / lent out in)`
- Standing at LOAN: solid → must be; name "for"; far end single → one and only one. **Each LOAN must be for one and only one COPY.**
- Standing at COPY: dashed → may be; name "lent out in"; far end crow's foot → one or more. **Each COPY may be lent out in one or more LOANs.**

### 4.3 From sentences to diagram

1. Draw the two entity boxes.
2. Draw one line between them.
3. Take the sentence that starts with A: "must be" → solid half near A; "may be" → dashed half near A. "one and only one" → single end at B; "one or more" → crow's foot at B. Write A's verb near A.
4. Take the sentence that starts with B and do the same on the other half.

Worked example: *Each TEACHER may belong to one and only one BRANCH. Each BRANCH may employ one or more TEACHERs.*
- Sentence 1: dashed near TEACHER, single end at BRANCH, verb "belong to" near TEACHER.
- Sentence 2: dashed near BRANCH, crow's foot at TEACHER, verb "employ" near BRANCH.
- Result: `TEACHER >- - - - - - - - BRANCH (belongs to / employs)`

### 4.4 Spot the mistake

| # | Sentence | What is wrong? |
|---|---|---|
| 1 | "Each STUDENT must be enrolled in one or more BRANCHes." | A student is in **one and only one** branch |
| 2 | "Each COPY may be a copy of one and only one BOOK." | A copy cannot exist without a book: **must be** |
| 3 | "Each BRANCH has STUDENTs." | No must/may, no one/many, weak verb. Correct: "Each BRANCH may be the home of one or more STUDENTs." |

> 📌 **Exam-likely:** the exam shows a small ERD and asks "which sentence correctly describes it?" or gives two sentences and asks "which diagram?" The wrong options usually swap must/may, or swap one/many, or put the crow's foot on the wrong end. Check all four parts of both sentences before choosing.

---

## Block 5 — Non-transferable relationships (15 min)

### 5.1 Meaning and the diamond

**Non-transferable relationship** = once an instance is linked to its parent, the link can **never be moved** to a different parent. Plain words: "fixed for life".

Most relationships are transferable: a teacher can move from ECE to CSE; a student's phone can change. Some are not: a fee payment made by Ravi can never become Priya's payment.

**Drawing:** a small **diamond** on the line, at the end nearest the entity that cannot be moved (the child). On paper we write `◇`. The diamond is an extra rule on top of the four parts; it changes nothing about must/may or one/many, and it is about moving, not deleting.

```
 ┌──────────────┐                                       ┌──────────────┐
 │ LOAN         │  for                       lent out in │ COPY         │
 │              │>◇───────────────────  - - - - - - - -  │              │
 └──────────────┘                                       └──────────────┘
                 ▲
                 diamond: a LOAN, once created for a COPY, stays with that COPY forever
```

> **In simple words:** "Ask: could the office ever say 'move this to a different one'? Move a student to another branch — yes, transferable. Move loan 5001 to a different copy — never; if the wrong copy was recorded we cancel the loan and make a new one. Non-transferable: draw the diamond."

### 5.2 College examples

| Relationship | Transferable? | Why |
|---|---|---|
| LOAN for COPY | **Non-transferable** ◇ | A loan is about one physical copy; a mistake means a new loan, not a moved one |
| FEE PAYMENT made by STUDENT | **Non-transferable** ◇ | A receipt can never become someone else's |
| COPY copy of BOOK | **Non-transferable** ◇ | A physical copy is always the same book |
| STUDENT enrolled in BRANCH | Transferable | Branch change is allowed after first year |

---

## Block 6 — Practice (25 min)

On paper, individually, then check with a neighbour. The trainer reads out the answers for 6.1 and 6.2 at the end; 6.3 is collected.

### 6.1 Ten sentence → diagram drills (8 min)

Draw each pair of sentences using the one-line notation (crow's foot, solid/dashed, names).

| # | Sentences |
|---|---|
| 1 | Each STUDENT must be enrolled in one and only one BRANCH. Each BRANCH may be the home of one or more STUDENTs. |
| 2 | Each SUBJECT may be offered by one and only one BRANCH. Each BRANCH may offer one or more SUBJECTs. |
| 3 | Each FEE PAYMENT must be made by one and only one STUDENT. Each STUDENT may make one or more FEE PAYMENTs. |
| 4 | Each STUDENT may take one or more SUBJECTs. Each SUBJECT may be taken by one or more STUDENTs. |
| 5 | Each COPY must be a copy of one and only one BOOK. Each BOOK may have one or more COPYs. |
| 6 | Each LOAN must be for one and only one COPY. Each COPY may be lent out in one or more LOANs. |
| 7 | Each BRANCH may be headed by one and only one TEACHER. Each TEACHER may head one and only one BRANCH. |
| 8 | Each TEACHER may teach one or more SUBJECTs. Each SUBJECT may be taught by one or more TEACHERs. |
| 9 | Each LOAN may be borrowed by one and only one STUDENT. Each STUDENT may borrow through one or more LOANs. |
| 10 | Each HOSTEL ROOM must be located in one and only one HOSTEL. Each HOSTEL must contain one or more HOSTEL ROOMs. |

### 6.2 Ten diagram → sentence drills (8 min)

Write the two ERDish sentences for each line.

| # | Drawing |
|---|---|
| 1 | `TEACHER >- - - - - - - - BRANCH (belongs to / employs)` |
| 2 | `ENROLLMENT >────── - - - - STUDENT (for / has)` |
| 3 | `COPY >────── - - - - BOOK (copy of / has)` |
| 4 | `LOAN >◇────── - - - - COPY (for / lent out in)` |
| 5 | `STUDENT >- - - - - - - -< SUBJECT (takes / taken by)` |
| 6 | `LOAN >- - - - - - - - TEACHER (borrowed by / borrows through)` |
| 7 | `BILL LINE >────── ────── BILL (part of / made up of)` |
| 8 | `BRANCH - - - - - - - - TEACHER (headed by / heads)` |
| 9 | `SUBJECT >- - - - - - - - BRANCH (offered by / offers)` |
| 10 | `FEE PAYMENT >◇────── - - - - STUDENT (made by / makes)` |

### 6.3 Draw the College ERD (9 min, finish at home)

Draw the eight main entities from Day 3 (BRANCH, STUDENT, TEACHER, SUBJECT, FEE PAYMENT, BOOK, COPY, LOAN) as boxes with their attributes, and connect them with every relationship below. Draw M:M lines as M:M and circle them. Put diamonds where needed.

---

## Block 7 — 10 exam-style MCQs

1. "Each STUDENT must be enrolled in one and only one BRANCH; each BRANCH may be the home of one or more STUDENTs." This relationship is:
   A. One-to-one  B. One-to-many  C. Many-to-many  D. Non-transferable

2. In the sentence "Each BRANCH **may be** the home of one or more STUDENTs", the words "may be" describe the relationship's:
   A. Cardinality  B. Optionality  C. Transferability  D. Name

3. A crow's foot at the end of a relationship line means:
   A. Must be  B. May be  C. One and only one  D. One or more

4. A dashed half of a relationship line, nearest to entity A, means:
   A. Each A must be linked  B. Each A may be linked  C. A has many  D. A has one

5. A relationship line has a crow's foot at BOTH ends. It is:
   A. One-to-one  B. One-to-many  C. Many-to-many  D. Recursive

6. Which relationship is non-transferable?
   A. STUDENT enrolled in BRANCH
   B. TEACHER belongs to BRANCH
   C. FEE PAYMENT made by STUDENT
   D. STUDENT takes SUBJECT

7. The symbol for a non-transferable relationship is:
   A. A bar across the line  B. A diamond on the line  C. A crow's foot  D. A dashed line

8. Which relationship name is the best choice between TEACHER and SUBJECT?
   A. has / has  B. teaches / taught by  C. relates to / relates to  D. is / is

9. Which sentence correctly reads the line `COPY >────── - - - - BOOK (copy of / has)` from the COPY side?
   A. Each COPY may be a copy of one or more BOOKs
   B. Each COPY must be a copy of one and only one BOOK
   C. Each COPY may be a copy of one and only one BOOK
   D. Each COPY must be a copy of one or more BOOKs

10. In an ERD, where is the optionality (must / may) of "Each STUDENT must be enrolled in a BRANCH" drawn?
    A. At the BRANCH end of the line  B. On the half of the line nearest STUDENT  C. Inside the STUDENT box  D. Next to the crow's foot

---

## Homework (bring to Day 05)

1. **Finish the ERD:** complete drawing 6.3 neatly on one page with all ten relationships, names at both ends, and the three diamonds. Circle the two M:M lines.
2. **Canteen:** for your BILL, BILL LINE, ITEM, STUDENT/TEACHER entities from Day 3, write the ERDish sentences for every relationship, then draw them. Mark any non-transferable line.
3. **Think ahead:** a STUDENT takes many SUBJECTs and a SUBJECT is taken by many STUDENTs. Where would you write the marks Ravi got in CS201? Not in STUDENT, not in SUBJECT — write down your guess. Day 5 answers it.

---

## One-slide summary

- A **relationship** is a named link between two entities; it is a structural business rule drawn as a line.
- Every line is read **twice**, once from each entity; each direction has its own **name** (a verb phrase).
- **Optionality** = must be / may be → **solid** / **dashed** half nearest the entity you stand at.
- **Cardinality** = one and only one / one or more → **single end** / **crow's foot** at the far entity.
- The four-part reading: Each A — must be / may be — name — one and only one / one or more — B.
- Count crow's feet: none → **1:1** (rare), one → **1:M** (everyday), two → **M:M** (fine in the conceptual model; resolved on Day 5).
- **ERDish** is the fixed sentence shape; sentences ↔ diagram in both directions.
- **Non-transferable** = the link can never be moved to another parent; drawn as a **diamond** (LOAN–COPY, FEE PAYMENT–STUDENT, COPY–BOOK).

## Simple glossary

| Word | Meaning in one line |
|---|---|
| Relationship | A named link between two entities |
| Relationship name | The verb phrase for one direction of a relationship ("enrolled in") |
| Optionality | Whether the link is compulsory: must be (solid) or may be (dashed) |
| Cardinality | How many of the other entity one instance can link to: one and only one, or one or more |
| Crow's foot | The three-line symbol at the end of a line meaning "one or more" |
| One-to-many (1:M) | One parent instance, many child instances; one crow's foot |
| Many-to-many (M:M) | Many on both sides; two crow's feet; resolved on Day 5 |
| One-to-one (1:1) | One on both sides; no crow's foot; rare |
| ERDish | The fixed sentence pattern "Each A must be / may be <name> one and only one / one or more B" |
| Non-transferable | A link that can never be moved to a different parent; drawn with a diamond |
