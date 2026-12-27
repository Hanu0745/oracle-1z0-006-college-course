# Day 05 — Resolving Relationships: Many-to-Many, Barred, Hierarchical, Recursive, Arc

**Exam syllabus points covered today (1Z0-006 → "Data Modeling — Creating the Physical Model")**
- Resolving Many-to-Many and Composite UIDs: resolve M:M with an intersection entity; variations of UIDs after creating an intersection entity; define a barred relationship; identify composite UIDs
- Hierarchical, Recursive and Arc Relationships: define each; identify UIDs in each; construct a model using recursion and hierarchies; similarities and differences between an arc and a supertype/subtype

**By the end of today, a student can:**
1. Explain in plain words why a many-to-many relationship cannot be stored as it is.
2. Replace a many-to-many with an intersection entity and read the two new relationships aloud.
3. Choose the UID of the intersection entity from the three possible variations and say why.
4. Define a barred relationship and write the composite UID it creates (COPY = ISBN + copy number).
5. Recognise a hierarchy, a recursive relationship and an arc in a story, draw each, and say what its UID is.
6. Draw the same "student or teacher" situation once as an arc and once as a supertype/subtype, and say when to prefer which.

---

## Today's topics

**0. Recap**
- 5 quick questions from Day 4

**1. Resolving many-to-many with an intersection entity**
- 1.1 Why a many-to-many cannot be stored directly
- 1.2 The intersection entity
- 1.3 Which attributes move to the intersection entity
- 1.4 Naming the intersection entity

**2. The UID of the intersection entity; barred relationships; composite UIDs**
- 2.1 What a barred relationship is
- 2.2 Variation 1 — barred to both parents
- 2.3 Variation 2 — barred to one parent plus its own attribute
- 2.4 Variation 3 — its own artificial UID
- 2.5 Composite UIDs outside intersection entities: COPY and BOOK

**3. Hierarchical relationships**
- 3.1 A ladder of one-to-many lines
- 3.2 UIDs down the ladder

**4. Recursive relationships**
- 4.1 An entity linked to itself (the "pig's ear")
- 4.2 How to read it; what happens to the UID
- 4.3 Building a model with a hierarchy and a recursion together

**5. Arc relationships; arc vs supertype/subtype**
- 5.1 The problem: a loan is taken by a student OR a teacher
- 5.2 The arc and its rules
- 5.3 Arc vs supertype/subtype: same story, two drawings
- 5.4 UIDs in hierarchical, recursive and arc models (summary table)

**6. Practice**
- 6.1 Resolve the two College many-to-many relationships
- 6.2 Draw the recursive TEACHER relationship
- 6.3 Draw the LOAN arc, then redraw it as a supertype/subtype
- 6.4 College ERD version 2

**7. 10 exam-style MCQs**

---
## Time plan

| Time | Block | What we do |
|---|---|---|
| 0:00 – 0:10 | 0 | Recap: 5 quick questions from last class |
| 0:10 – 0:40 | 1 | Many-to-many → intersection entity |
| 0:40 – 1:10 | 2 | UID of the intersection entity; barred relationships; composite UIDs |
| 1:10 – 1:25 | 3 | Hierarchical relationships |
| 1:25 – 1:35 | — | Break |
| 1:35 – 1:55 | 4 | Recursive relationships; a model with hierarchy + recursion |
| 1:55 – 2:25 | 5 | Arcs; arc vs supertype/subtype; UID summary |
| 2:25 – 2:45 | 6 | Practice on paper |
| 2:45 – 2:55 | 7 | 10 MCQs |
| 2:55 – 3:00 | last | Key points, homework |

---

## Block 0 — Recap (10 min)

Ask quickly, one-line answers:
1. What does a solid half of a relationship line mean? A dashed half? (Must be / may be.)
2. What does a crow's foot mean? (One or more — "many".)
3. Read this aloud: STUDENT (solid, single line) — (dashed, crow's foot) BRANCH. (Each STUDENT must be enrolled in one and only one BRANCH; each BRANCH may be the home of one or more STUDENTs.)
4. Name the two many-to-many relationships in the College story. (STUDENT–SUBJECT, TEACHER–SUBJECT.)
5. What does a diamond on a relationship line mean? (Non-transferable: once set, the link cannot be moved to another parent.)

## Block 1 — Resolving many-to-many with an intersection entity (30 min)

### 1.1 Why a many-to-many cannot be stored directly

On Day 4 we happily drew "Each STUDENT may take one or more SUBJECTs; each SUBJECT may be taken by one or more STUDENTs" with a crow's foot on both ends. In the conceptual model that is allowed. But when the model becomes tables, it breaks.

> **In simple words:** "In a table, a link is stored as a foreign key, and the foreign key sits on the *many* side. Here both sides are many. So where do we put it? There is no place. Watch what happens if we try."

Try it on the board and watch it fail:

```
 Try A: put the subjects inside STUDENT          Try B: put the students inside SUBJECT
 roll number | name  | subjects                   subject code | title            | students
 ------------+-------+---------------------       -------------+------------------+---------------
 101         | Ravi  | CS201, CS202, HS101  ✗     CS201        | Database Systems | 101, 102, 106  ✗
                        ▲ three values in one cell                                   ▲ same problem
```

Both tries break the Day 1 rule **one cell = one value**. And there is a second problem: where would we write Ravi's **marks** in CS201? Marks belong to *Ravi and CS201 together*, not to Ravi alone and not to CS201 alone. Neither box has a home for them. So a many-to-many is fine in a drawing but must be **resolved** (replaced) before the physical model.

### 1.2 The intersection entity

**Intersection entity** (plain meaning): a *new entity placed between* two entities that had a many-to-many relationship. It turns one many-to-many into **two one-to-many** relationships, and it becomes the home for the attributes that belong to the pair.

> **In simple words:** "Whenever you see two crow's feet on one line, put a new box in the middle. The two old boxes now point to the middle box with 'may be, one or more'. The middle box points back to each old box with 'must be, one and only one'."

**Before:** STUDENT and SUBJECT joined by one dashed line with a crow's foot at both ends (your Day 4 drawing).

**After:**
```
 ┌──────────────────┐             ┌──────────────────┐             ┌──────────────────┐
 │ STUDENT          │  has        │ ENROLLMENT       │  for        │ SUBJECT          │
 │ # roll number    │- - - - - -<─┤ * semester       ├─>- - - - - -│ # code           │
 │ * name           │             │ o marks          │             │ * title          │
 │ * email          │             │ o grade          │             │ * credits        │
 └──────────────────┘             └──────────────────┘             └──────────────────┘
      may, many  ◄──────── must, one          must, one ────────►  may, many
```

Read the two new relationships (four ERDish sentences):
- Each STUDENT **may be** enrolled through **one or more** ENROLLMENTs. Each ENROLLMENT **must be** for **one and only one** STUDENT.
- Each SUBJECT **may be** taken through **one or more** ENROLLMENTs. Each ENROLLMENT **must be** for **one and only one** SUBJECT.

Notice the pattern: the middle entity is always on the **many** side of both new lines, and it is always **mandatory** towards each parent (an enrollment without a student, or without a subject, makes no sense).

### 1.3 Which attributes move to the intersection entity

The test is one question: **does this attribute belong to the pair?**

| Attribute | Belongs to | Lives in |
|---|---|---|
| name, email | the student alone | STUDENT |
| title, credits | the subject alone | SUBJECT |
| semester (when Ravi took CS201) | Ravi **and** CS201 together | ENROLLMENT |
| marks, grade | Ravi **and** CS201 together | ENROLLMENT |

> **In simple words:** "Marks are not a fact about Ravi. Marks are not a fact about Database Systems. Marks are a fact about *Ravi in Database Systems*. So they go in the box in the middle."

Sometimes the intersection entity has **no attributes at all**. TEACHES (TEACHER–SUBJECT) just records *which teacher teaches which subject*; there is nothing else to say about the pair. That is still a proper entity.

### 1.4 Naming the intersection entity

Pick a **noun** that names the event or the pairing: STUDENT takes SUBJECT → ENROLLMENT; TEACHER teaches SUBJECT → TEACHES; STUDENT joins CLUB → MEMBERSHIP. If no natural word exists, join the two names (STUDENT SUBJECT).

> 📌 **Exam-likely:** "After resolving a many-to-many, what replaces the original relationship?" → **two one-to-many relationships** with the intersection entity on the many side of both. "Where does an attribute like marks go?" → **in the intersection entity**.

## Block 2 — The UID of the intersection entity; barred relationships; composite UIDs (30 min)

### 2.1 What a barred relationship is

Look at the ENROLLMENT box. It has semester, marks and grade — but **no `#`**. What identifies one enrollment? Nothing inside the box. What identifies it is *the student and the subject it belongs to*.

**Barred relationship** (plain meaning): a relationship where the UID of the parent entity becomes **part of the UID of the child entity**. It is drawn as a **short bar across the relationship line, next to the child entity** (in the drawings below the bar is the `┼` at the ENROLLMENT end).

> **In simple words:** "The bar says: 'I cannot identify myself. Borrow my parent's UID to identify me.' The child's UID is then its parent's UID plus whatever else is needed."

**Composite UID** (plain meaning): a UID made of **more than one piece** — two or more attributes, or an attribute plus a barred relationship, or two barred relationships. Every barred relationship creates a composite UID in the child.

### 2.2 Variation 1 — barred to both parents

The most common choice for an intersection entity. Bars on **both** lines; the UID is the **two parent UIDs together**: roll number + subject code.

```
 STUDENT  - - - - - -<┼ ENROLLMENT ┼>- - - - - -  SUBJECT
                      bar          bar
            UID of ENROLLMENT = roll number + subject code
```

Use this when **the same pair can happen only once**. Ravi can be enrolled in CS201 once → good. Prof. Lakshmi teaches CS201 once → good, so TEACHES is also barred to both parents: UID = teacher id + subject code.

### 2.3 Variation 2 — barred to one parent plus its own attribute

Sometimes one bar is enough, and an attribute of the child completes the UID.

Example: the college records the **date** on which each student *attempted* each subject. The same pair (Ravi, CS201) can now appear twice (first attempt, re-exam). Two bars are not enough. Add an attribute to the UID:

```
 STUDENT  - - - - - -<┼ ATTEMPT ┼>- - - - - -  SUBJECT
                        # attempt date
            UID of ATTEMPT = roll number + subject code + attempt date
```

Here the UID has **both bars and an attribute** (three pieces). One bar plus one attribute, as in COPY (see 2.5), is the same idea.

### 2.4 Variation 3 — its own artificial UID

Give the intersection entity a made-up number and **no bars** at all. The two relationships still exist and are still mandatory, but they are **not part of the identity**.

```
 STUDENT  - - - - - -<─ LOAN ─>- - - - - -  COPY
                        # loan id
```

Use this when the **same pair can repeat many times** and a simple, short id is more useful (Ravi can borrow the same copy in July and again in September). In the College we chose `# loan id` for LOAN (also because of the arc, see Block 5).

**The three variations side by side (exam):**

| Variation | Bars | UID of ENROLLMENT-type entity | When |
|---|---|---|---|
| 1. Barred to both parents | two | parent 1 UID + parent 2 UID | the pair happens at most once |
| 2. Barred plus own attribute | one or two | parent UID(s) + own attribute (a date, a number) | the pair can repeat and a natural attribute tells them apart |
| 3. Artificial UID | none | a made-up id | the pair repeats and a short simple id is wanted |

> **In simple words:** "Ask one question: can Ravi and CS201 be paired twice? If no — two bars. If yes — either add a date to the UID or give it a new made-up id. All three are correct designs; the business rule decides."

### 2.5 Composite UIDs outside intersection entities: COPY and BOOK

A barred relationship is not only for intersection entities. Any child that has no meaning on its own is barred to its parent.

```
 ┌──────────────┐                        ┌──────────────┐
 │ BOOK         │  has / copy of         │ COPY         │
 │ # ISBN       │- - - - - - - - - - -<┼┤ # copy number│
 │ * title      │                        │ * status     │
 │ * author     │                        └──────────────┘
 └──────────────┘         UID of COPY = ISBN + copy number
```

"Copy number 2" means nothing alone — copy 2 *of which book*? So COPY is barred to BOOK, and its UID is **ISBN + copy number**: a composite UID made of one barred relationship and one attribute. On Day 7 this becomes a composite primary key of two columns.

> ✏️ **Activity 1 (5 min, pairs):** Resolve TEACHER teaches SUBJECT on paper. Draw the middle box, mark both bars, and write the four ERDish sentences. Then decide: if the college wants to record *which academic year* a teacher taught a subject, does the UID change? or use an artificial id (variation 3).)

## Block 3 — Hierarchical relationships (15 min)

### 3.1 A ladder of one-to-many lines

**Hierarchical relationship** (plain meaning): a **chain of one-to-many relationships**, one level under the other, like the levels in an organisation. Each level is its own entity.

```
   ┌──────────────┐
   │ BRANCH       │   (a COLLEGE level would sit above this if we stored many colleges)
   │ # code       │
   └──────┬───────┘
          │  offers / offered by       (BRANCH: may, many ↓   SUBJECT: may, one ↑)
   ┌──────┴───────┐
   │ SUBJECT      │
   │ # code       │
   └──────┬───────┘
          │  has / part of
   ┌──────┴───────┐
   │ UNIT         │   ◄── barred to SUBJECT: "Unit 3" means nothing without the subject
   │ # unit number│
   └──────────────┘
```

Another ladder: HOSTEL → ROOM → BED. Another: BOOK → COPY (a two-step ladder).

### 3.2 UIDs down the ladder

Ask at each step: **does this thing have its own code in real life?**

| Level | Own code in real life? | Barred? | UID |
|---|---|---|---|
| BRANCH, SUBJECT | yes (CSE, CS201) | no | branch code; subject code |
| UNIT | no — people say "unit 3 of CS201" | yes | subject code + unit number |
| BED (in HOSTEL → ROOM → BED, all barred) | no | yes | hostel code + room number + bed number |

> **In simple words:** "A hierarchy is just a ladder of one-to-many lines. At each rung ask: does it have its own name? If yes, simple UID. If people always say 'room 101 of Hostel A', it is barred, and the UID grows one piece at each rung."

> 📌 **Exam-likely:** "In a hierarchy where every level is barred to the one above, the UID of the lowest entity is…" → **all the UIDs above it plus its own attribute**.

## Break (10 min)

## Block 4 — Recursive relationships (20 min)

### 4.1 An entity linked to itself (the "pig's ear")

**Recursive relationship** (plain meaning): a relationship where an entity is related **to itself**. Both ends of the line touch the same box. Because of its shape the drawing is nicknamed a **"pig's ear"**.

> **In simple words:** "Dr. Rao is a teacher. Prof. Lakshmi is a teacher. Prof. Lakshmi reports to Dr. Rao. So TEACHER is linked to TEACHER. We do NOT make a new entity called HEAD — a head **is** a teacher."

```
                 is head of
              ┌─ - - - - - - ─┐        (may be, one or more: a head may lead many teachers)
              │               ▼
   ┌──────────┴───────────────────┐
   │ TEACHER                      │
   │ # teacher id                 │
   │ * name                       │
   │ o email                      │
   └──────────┬───────────────────┘
              │               ▲
              └─ - - - - - - ─┘        (may be, one and only one: a teacher may report to one head)
                 reports to
```

### 4.2 How to read it; what happens to the UID

ERDish: "Each TEACHER **may** report to **one and only one** TEACHER (the head). Each TEACHER **may** be the head of **one or more** TEACHERs."

Three things to notice:
1. **Both ends are usually optional (may).** The top person (Dr. Rao) reports to nobody. A new teacher heads nobody. So a mandatory recursive relationship would have no place to start.
2. **The UID does not change.** TEACHER keeps `# teacher id`. A recursive relationship is never barred.
3. On Day 7 it becomes a foreign key that points to the **same table's** primary key (hod id → teacher id). For now, just know it stays in one box.

More recursive examples: SUBJECT requires SUBJECT (a prerequisite is also a subject); STUDENT mentors STUDENT (a senior mentors a junior); BOOK is a newer edition of BOOK.

> 📌 **Exam-likely:** "A relationship between an entity and itself is…" → **recursive**. "What is the optionality at the top of a recursive relationship?" → **optional (may)**, because the top instance has no parent. "Does a recursive relationship change the UID?" → **no**.

### 4.3 Building a model with a hierarchy and a recursion together

**Story:** "Each branch offers subjects. Some subjects require another subject to be passed first. Each teacher works in a branch and may report to a head teacher."

```
   ┌──────────────┐                                ┌──────────────┐  reports to / is head of
   │ BRANCH       │◄─ employs / works in ─ - - - - │ TEACHER      │◄─ - - - ┐
   │ # code       │  (BRANCH may, many; TEACHER may, one) │ # teacher id │- - - - -┘  (recursive)
   └──────┬───────┘                                └──────────────┘
          │  offers / offered by
          │  (BRANCH may, many; SUBJECT may, one)
   ┌──────┴───────┐  requires / is required for
   │ SUBJECT      │◄─ - - - ┐
   │ # code       │- - - - -┘   (recursive: each SUBJECT may require one and only one SUBJECT)
   └──────────────┘
```

Hierarchy: BRANCH → SUBJECT (a one-step ladder). Recursion: TEACHER → TEACHER and SUBJECT → SUBJECT. UIDs all stay simple (branch code, teacher id, subject code); nothing is barred, because each thing has its own code. ERDish for the new recursion: "Each SUBJECT may require one and only one SUBJECT. Each SUBJECT may be required for one or more SUBJECTs."

## Block 5 — Arc relationships; arc vs supertype/subtype (30 min)

### 5.1 The problem: a loan is taken by a student OR a teacher

> **In simple words:** "A library loan is taken by a student **or** by a teacher — never both, never neither. LOAN has a line to STUDENT and a line to TEACHER. But if we draw two ordinary optional lines, nothing stops a loan from having *both* a student and a teacher, or *neither*. We need a way to say **exactly one of these**."

### 5.2 The arc and its rules

**Arc** (plain meaning): a curved line drawn **across two or more relationship lines** leaving the same entity. It means: *each instance must use **exactly one** of these relationships* — not more, not less. Another name is **exclusive or**.

```
                       ┌──────────────┐
                       │ STUDENT      │
                       │ # roll number│
                       └──────┬───────┘
                             /  borrowed by / borrows   (STUDENT: may, many)
   ┌──────────────┐     ╭───/
   │ LOAN         │- - -╯  /      ◄── the arc is the curve crossing BOTH lines at the LOAN end
   │ # loan id    │- - -╮  \
   │ * issue date │     ╰───\
   │ * due date   │          \  borrowed by / borrows   (TEACHER: may, many)
   │ o return date│    ┌──────┴───────┐
   └──────────────┘    │ TEACHER      │
                       │ # teacher id │
                       └──────────────┘
```

Reading it: "Each LOAN **must be** borrowed by **either** one and only one STUDENT **or** one and only one TEACHER."

**Rules for arcs (exam):**
1. All relationships in an arc leave the **same entity** (LOAN).
2. The arc means **exactly one** of them applies to each instance.
3. Each relationship inside the arc is drawn as **optional** on its own (dashed at the LOAN end) — for any single loan, one of the two lines is empty. **Together, as a whole, the arc is mandatory** ("must be one of them").
4. All relationships in an arc should have the **same optionality and the same cardinality** at the arc end (here: both "may be, one and only one"). Usually they are all optional or all mandatory; the arc as a whole is then mandatory or optional.
5. An entity can have more than one arc, but one relationship belongs to only one arc.

**UID with an arc:** the entity keeps its **own** UID (`# loan id`). The relationships under an arc are **never barred** — one of them is always empty, so it could not be part of the identity. (LOAN could also be barred to COPY plus issue date; we chose the simpler artificial id.)

### 5.3 Arc vs supertype/subtype: same story, two drawings

On Day 3 we solved a similar situation with a supertype: PERSON with subtypes STUDENT and TEACHER. The same library story can be drawn either way. Both are correct; the exam asks you to compare them.

**Drawing 1 — the arc** (above): LOAN has two optional relationships, to STUDENT and to TEACHER, crossed by an arc.

**Drawing 2 — supertype/subtype:**
```
   ┌──────────────┐  borrowed by / borrows    ┌───────────────────────────────┐
   │ LOAN         │──────────────────>- - - - │ PERSON  # person id  * name   │
   │ # loan id    │  (LOAN must, one;         │ ┌───────────────┐ ┌───────────┐│
   │ * issue date │   PERSON may, many)       │ │ STUDENT       │ │ TEACHER   ││
   │ * due date   │                           │ │ * roll number │ │ * joining ││
   │ o return date│                           │ └───────────────┘ └───────────┘│
   └──────────────┘                           └───────────────────────────────┘
```
Now LOAN has **one** mandatory relationship. The "student or teacher" choice is hidden inside PERSON, where every person is exactly one subtype.

| | **Arc** | **Supertype / subtype** |
|---|---|---|
| Where the "or" is drawn | across the **relationships** of one entity | inside one **entity**, as its kinds |
| What it says | "this thing is linked to exactly one of these other entities" | "this thing comes in kinds; every instance is exactly one kind" |
| The other things | are **separate, independent entities** (STUDENT and TEACHER already exist) | are **subtypes** that belong to, and inherit from, the supertype |
| Effect on LOAN | two optional relationships + arc | one mandatory relationship |
| Use it when | the targets are truly different things with little in common to store | the kinds **share** attributes and relationships (name, phone) and differ only a little |

**Similarities (exam):** both express an **exclusive or** (exactly one of several); both are ways of avoiding two nearly identical entities or relationships; both can model the same business situation.

**Differences (exam):** an arc is drawn across **relationships**; a supertype/subtype is drawn inside an **entity**. The targets of an arc are independent entities; subtypes belong to their supertype and inherit its attributes and UID.

> **In simple words:** "If STUDENT and TEACHER already exist as separate boxes and you just need 'one or the other', draw an arc. If you notice you are writing the same attributes in both boxes, stop — make a supertype instead."

### 5.4 UIDs in hierarchical, recursive and arc models (summary table)

| Model | Example | Is anything barred? | UID |
|---|---|---|---|
| Hierarchical | BRANCH → SUBJECT → UNIT | maybe, level by level | own code if it has one; otherwise parent UID + own attribute |
| Recursive | TEACHER reports to TEACHER | never | unchanged: teacher id |
| Arc | LOAN → STUDENT or TEACHER | never (the arc lines) | own UID: loan id |

> 📌 **Exam-likely:** "An arc is used to show…" → an instance is related to **exactly one** of several entities. "Which is true of relationships inside an arc?" → they belong to the **same entity**, are **individually optional**, and share the **same optionality and cardinality**. "What is the alternative to an arc?" → **a supertype with subtypes**.

## Block 6 — Practice (20 min)

All exercises on paper. Work in pairs; one student draws, the other writes the ERDish sentences.

### 6.1 Resolve the two College many-to-many relationships (7 min)

Take your Day 4 College ERD.
1. Replace **STUDENT takes SUBJECT** with the intersection entity ENROLLMENT (`*` semester, `o` marks, `o` grade). Choose and draw its UID.
2. Replace **TEACHER teaches SUBJECT** with TEACHES (no attributes). Choose and draw its UID.
3. For each, write the four ERDish sentences and name the UID variation you used.

### 6.2 Draw the recursive TEACHER relationship (4 min)

Draw TEACHER with the pig's ear, label both directions, mark optionality and cardinality, and write the UID.

### 6.3 Draw the LOAN arc, then redraw it as a supertype/subtype (5 min)

1. Draw LOAN (`#` loan id, `*` issue date, `*` due date, `o` return date) with a mandatory line to COPY (diamond: non-transferable) and an arc across its two lines to STUDENT and TEACHER.
2. Redraw the same story with PERSON as a supertype and STUDENT / TEACHER as subtypes. Write one line: which drawing did our College choose, and why?

### 6.4 College ERD version 2 (4 min)

Write the UID of every College entity and its kind. This is the list the physical model (Day 7) will turn into primary keys.

## Block 7 — 10 exam-style MCQs

1. Why can a many-to-many relationship not be built directly as tables?
   A. Oracle allows at most two tables in a relationship
   B. There is no single "many" side to hold the foreign key, and pair attributes have no home
   C. Crow's feet are not allowed in the conceptual model
   D. It needs more than eight columns

2. The entity created to resolve a many-to-many relationship is called a(n):
   A. Supertype  B. Intersection entity  C. Recursive entity  D. Arc

3. After resolving STUDENT takes SUBJECT with ENROLLMENT, the two new relationships are:
   A. Many-to-many and many-to-many
   B. One-to-one and one-to-one
   C. One-to-many from STUDENT and one-to-many from SUBJECT, both to ENROLLMENT
   D. Recursive

4. A short bar across a relationship line next to an entity means:
   A. The relationship is non-transferable
   B. The relationship is optional
   C. The other entity's UID is part of this entity's UID
   D. The relationship is recursive

5. Which is NOT one of the ways to identify an intersection entity?
   A. Barred to both parents
   B. Barred to one parent plus one of its own attributes
   C. Its own artificial UID
   D. Barred to a third, unrelated entity

6. COPY is barred to BOOK. The UID of COPY is:
   A. copy number only  B. ISBN only  C. ISBN + copy number  D. an arc

7. A relationship in which an entity is related to itself is called:
   A. Hierarchical  B. Recursive  C. Arc  D. Barred

8. In TEACHER "reports to" TEACHER, why must the "reports to" end be optional?
   A. Teachers do not have ids
   B. The top head reports to nobody
   C. A recursive relationship is always many-to-many
   D. Optional lines are easier to draw

9. An arc across the LOAN–STUDENT and LOAN–TEACHER relationships means each loan:
   A. Must have both a student and a teacher
   B. Must have exactly one of a student or a teacher
   C. May have neither
   D. Is barred to both

10. Which statement correctly compares an arc with a supertype/subtype?
    A. Both are drawn inside a single entity box
    B. An arc is drawn across relationships; a supertype/subtype is drawn inside an entity
    C. An arc can contain only one relationship
    D. Subtypes cannot have attributes, but arcs can

## Homework (bring to Day 06)

1. **Resolve:** "A student joins many clubs; a club has many students; the college records the join date and the role (member / secretary / president)." Draw the intersection entity, choose its UID variation (and say why), and write the four ERDish sentences.
2. **Recursion:** Draw SUBJECT requires SUBJECT (prerequisite). List 3 real subject pairs from your own syllabus and say which subject has no prerequisite (the top of the recursion).
3. **Arc or subtype?** "A fee payment is made either by a student or by a sponsor company (which has a company name, a contact person and a GST number)." Decide: arc or supertype/subtype? Draw your choice and give one line of reason.
4. **Hierarchy:** Draw HOSTEL → ROOM → BED with every level barred to the one above. Write the UID of BED.

## One-slide summary

- A **many-to-many** cannot be built as tables: no single "many" side for the link, and pair attributes (marks) have no home.
- Fix: an **intersection entity** in the middle → two **one-to-many** lines (may, many from each parent; must, one from the middle). Pair attributes go in the middle.
- **Barred relationship** = the parent's UID becomes part of the child's UID → a **composite UID**.
- UID of the intersection entity, three variations: **barred to both parents** (pair happens once), **barred + own attribute** (pair repeats, a date tells them apart), or **artificial id**.
- **Hierarchy** = a ladder of one-to-many lines (BRANCH → SUBJECT → UNIT). Barred levels have UIDs that grow one piece per rung.
- **Recursive** = an entity linked to itself (TEACHER reports to TEACHER, the "pig's ear"). UID unchanged; both ends usually optional.
- **Arc** = a curve across two or more relationships of one entity: **exactly one** applies. Each line optional on its own; the arc as a whole is mandatory; same optionality and cardinality; never barred; own UID.
- **Arc vs supertype/subtype:** both say "exactly one of"; the arc is on **relationships** to separate entities, the subtype is a **kind inside one entity** with shared attributes.

## Simple glossary

| Word | Meaning in one line |
|---|---|
| Many-to-many (M:M) | Many on both sides; allowed in the drawing, must be resolved (replaced) before tables |
| Intersection entity | The middle entity that resolves a many-to-many; home of the pair's attributes |
| Barred relationship | A bar on the line: the parent's UID is part of the child's UID |
| Composite UID | A UID made of more than one piece (attributes and/or barred relationships) |
| Artificial UID | A made-up number used as the UID (loan id, payment id) |
| Hierarchical relationship | A chain of one-to-many relationships, level under level |
| Recursive relationship | An entity related to itself ("pig's ear") |
| Arc | A curve across several relationships of one entity meaning "exactly one of these" |
| Exclusive or | One or the other, never both, never neither |
| Supertype / subtype | One entity with kinds inside it (Day 3) — the alternative to an arc |
