---
name: quiz-prep
description: >-
  Use this skill whenever the user asks to "prepare the quiz", "quiz prep", "study for quiz X",
  "practice quiz", or requests an in-class quiz preparation or simulation session for IS 503
  (Database Concepts and Applications, where quizzes & mini assignments make up 25% of the grade),
  IS 507 (Introduction to Software Engineering, where in-class quizzes make up 25% of the grade),
  or IS 501. Identifies the quiz scope, cross-references the syllabus, slides, and textbook
  (Elmasri & Navathe, Pressman, or Laudon & Laudon), produces a high-yield concept & formula
  cheatsheet, generates a realistic 5-7 question practice quiz with in-depth rationales and
  pitfalls, and saves the quiz guide into the quizzes/ directory.
---

# In-Class Quiz Preparation Skill (`quiz-prep`)

This skill prepares students for in-class quizzes in **IS 503** (Database Concepts and Applications, where quizzes & mini assignments count for **25%** of the grade), **IS 507** (Introduction to Software Engineering, where quizzes count for **25%** of the grade), and **IS 501** (Introduction to Information Systems) at METU Informatics Institute.

---

## 🚀 Execution Workflow

### Step 1: Identify Quiz Target & Scope
1. **Identify the Course:**
   - Detect whether the quiz is for **IS 503**, **IS 507**, or **IS 501**.
   - If ambiguous, check recent conversation context or clarify with the user.
2. **Identify Quiz Number or Topic:**
   - Consult [quiz_schedule.md](./references/quiz_schedule.md) to determine the targeted quiz:
     - **IS 503 Modules:**
       - Module 1 (Ch 1–2): Conceptual Modeling, DBMS vs File Processing, Three-Schema Architecture
       - Module 2 (Ch 3–4): ER & EER Modeling, Cardinality & Participation Constraints, Specialization/Generalization, Union Types
       - Module 3 (Ch 5–6): Relational Model, Integrity Constraints, 7-Step ER-to-Relational & EER Mapping
       - Module 4 (Ch 7–8): Relational Algebra & SQL
       - Module 5 (Ch 9): SQL Programming, Views & Triggers
       - Module 6 (Ch 10–11): Functional Dependencies, Normalization (1NF–BCNF), Relational Design Algorithms
       - Module 7 (Ch 12): Transaction Processing, ACID, Serializability
     - **IS 507 Quizzes:**
       - **Quiz 1 (Week 4):** Agile Development, XP & Scrum
       - **Quiz 2 (Week 6):** Requirements Elicitation & Analysis (FAST, QFD, Use Cases)
       - **Quiz 3 (Week 7):** Analysis & Design Modelling (DFD, UML Class/Object)
       - **Quiz 4 (Week 8):** Advanced UML Modelling, Multiplicity, CRC Cards
       - **Quiz 5 (Week 10):** Software Metrics, LOC, Function Points, COCOMO II, Scheduling
       - **Quiz 6 (Week 13):** Generative AI and AI Agents in Software Engineering
     - **IS 501 Modules:** Module 1 (Ch 1–4), Module 2 (Ch 9–12), Module 3 (Ch 8, 13–15)

---

### Step 1.5: Check Existing Study Materials
Before generating new content:
1. **Check Previous Quiz Preps:** Look in `<course>/quizzes/` for any existing prep materials for this quiz or related topics. Build on them — don't regenerate identical content.
2. **Check Weekly Notes & Slide Transcripts:** Look in `<course>/notes/` for weekly notes, slide transcriptions, or lecture transcripts covering the quiz's topic range.
3. **Check Chapter Text:** Look in `<course>/chapters/` for pre-extracted chapter text files. If available, read them directly instead of running `search_textbook.sh`.

---

### Step 2: Extract Textbook / Slide Source Material
Run the repository textbook search utility to pull exact textbook definitions, diagrams, and terminology:
> **Preferred Method:** If pre-extracted chapter files or slide transcripts exist in `<course>/chapters/` or `<course>/notes/`, read them directly with `view_file` instead of running `search_textbook.sh`.

```bash
./scripts/search_textbook.sh <IS503|IS507|IS501> "<quiz_topic_keyword>" 3
```

---

### Step 3: Deliver the 4-Phase Quiz Prep Session
Follow the standards in [quiz_framework.md](./references/quiz_framework.md):

1. **Phase 1: High-Yield Cheatsheet ("10-Minute Cram"):**
   - Core definitions, acronyms, and notations.
   - Side-by-side comparison tables of easily confused terms (e.g., $(min, max)$ vs Crow's Foot; Specialization vs Union Types; Aggregation vs Composition; FAST vs QFD).
   - Relevant calculation formulas or mapping rules (e.g., 7-step ER mapping, attribute closure $X^+$, Function Points, COCOMO, CPM float).
   - "Gotchas" and tricky exam pitfalls.

2. **Phase 2: Practice Quiz Simulation (5–7 Questions):**
   - 3 Conceptual Multiple-Choice questions with challenging, realistic distractors.
   - 2 Scenario/Case-based short answer questions requiring trade-off evaluation or modeling.
   - 1 Diagram interpretation, schema mapping, or calculation problem.

3. **Phase 3: Solutions & Graduate-Level Rationales:**
   - Correct answers clearly explained.
   - Explanations for why each wrong option was eliminated.
   - Grading rubric for scenario answers.

4. **Phase 4: Automatic Persistence:**
   - Save the complete preparation document to:
     - `IS503/quizzes/quiz_<0N>_<topic_slug>_prep.md`
     - `IS507/quizzes/quiz_<0N>_<topic_slug>_prep.md`
     - or `IS501/quizzes/...`
   - Include a clickable markdown link in the response.
