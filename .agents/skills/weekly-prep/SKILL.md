---
name: weekly-prep
description: >-
  Use this skill whenever the user asks to "summarize week X", "prepare week X",
  or requests a static lecture briefing, study guide, or topic summary for a specific week or chapter
  in IS 503 (Database Concepts and Applications), IS 507 (Introduction to Software Engineering),
  or IS 501 (Introduction to Information Systems). (If the user asks to interactively "master" a lecture
  or wants a Socratic mastery tutor, use `lecture-mastery` instead.) Finds the relevant syllabus
  requirements, slide decks, and textbook source material (Elmasri & Navathe for IS 503, Pressman for
  IS 507, Laudon & Laudon for IS 501), generates an in-depth, graduate-level briefing enriched with
  real-world case studies, visual mental models, and quiz/exam preparation, and automatically saves
  permanent study notes into the course's notes/ directory.
---

# Weekly Lecture Preparation & Briefing Skill (`weekly-prep`)

This skill standardizes the preparation and delivery of master-class-level weekly summaries and study guides for **IS 503**, **IS 507**, and **IS 501** at METU Informatics Institute.

> **Note:** If the user wants to interactively **master** a lecture through diagnostic testing, first-principles Socratic questioning, progressive problem levels, and the Feynman technique (rather than generating a static summary), use the [`lecture-mastery`](../lecture-mastery/SKILL.md) skill instead.

---

## 🚀 Execution Workflow

### Step 1: Resolve Course and Week / Chapter Number
1. **Identify the Course:**
   - If the user specifies `IS 503`, `IS 507`, or `IS 501`, select that course.
   - If the course is ambiguous (e.g. user just said "prepare week 1"), check recent conversation context. If still ambiguous, ask the user to clarify:
     - **IS 503:** Database Concepts and Applications (Prof. Dr. Tuğba Taşkaya Temizel)
     - **IS 507:** Introduction to Software Engineering
     - **IS 501:** Introduction to Information Systems (Prof. Dr. Pekin Erhan Eren)
2. **Identify the Week / Chapter Number:**
   - Parse the target week or chapter (e.g. `1`, `2`, ..., `14`).

---

### Step 1.5: Check Existing Study Materials
Before generating new content, check for previously created materials:
1. **Check Notes & Slide Transcripts:** Look in `<course>/notes/` for any existing weekly notes, slide transcriptions (e.g., `IS503/notes/ch03_part1_er_model_slides.md`), or lecture transcripts (e.g., `IS503/notes/ch03_part1_lecture_transcript.md`). If found, read them to build upon rather than duplicate effort.
2. **Check Slides:** Look in `<course>/slides/` (e.g., `IS503/slides/`) for official lecture slide PDFs and extracted figures.
3. **Check Quizzes:** Look in `<course>/quizzes/` for related quiz prep materials that may contain relevant cheatsheets or practice questions.
4. **Check Chapter Text:** Look in `<course>/chapters/` for pre-extracted chapter text. If the chapter file exists (e.g., `IS507/chapters/ch03_agile_development.md`), read it directly instead of running `search_textbook.sh` — this provides complete textbook content.
5. **Cross-Reference:** If the topic overlaps with another course, check that course's chapters and notes too.

---

### Step 3: Retrieve Course & Textbook Source Context
1. **Consult the Course Week Mapping:**
   Read [course_week_map.md](./references/course_week_map.md) to look up:
   - Topic name & syllabus module.
   - Assigned textbook chapter(s) & slide decks.
   - In-class quiz alerts or assignment deadlines for that week.
2. **Extract Key Passages from the Textbook / Slides:**
   > **Preferred Method:** If pre-extracted chapter files or slide/lecture transcripts exist in `<course>/chapters/` or `<course>/notes/`, read them directly with `view_file` instead of running `search_textbook.sh`.

   Run the helper script from the workspace root:
   ```bash
   .agents/skills/weekly-prep/scripts/get_week_info.sh <IS503|IS507|IS501> <week_number>
   ```
   Or use the repository search utility for specific terms:
   ```bash
   ./scripts/search_textbook.sh <IS503|IS507|IS501> "<specific keyword>" 3
   ```

---

### Step 4: Generate the Master-Class Weekly Briefing
Follow the quality guidelines in [explanation_framework.md](./references/explanation_framework.md). The response must be comprehensive, graduate-level, and formatted in clear GitHub markdown:

1. **Executive Context & "Why It Matters":**
   - Framing of the topic within database systems, software engineering, or enterprise IT practice.
   - Why senior architects, database engineers, engineering managers, and researchers care about these concepts.
2. **Deep Conceptual Breakdown:**
   - Detailed walkthrough of each syllabus concept for that week (no superficial one-liners).
   - Markdown comparison tables for contrasting models (e.g., Three-Schema levels, Chen vs Crow's Foot vs $(min, max)$; Waterfall vs Agile vs Spiral; TPS vs MIS vs DSS).
   - Key definitions, lifecycle phases, formal notations, and core tradeoffs.
3. **High-Impact Real-World Case Studies & Applied Examples:**
   - **Success Example:** How an industry leader or canonical system implemented this successfully.
   - **Failure / Cautionary Tale:** Real-world incident when this was done poorly.
   - The concrete engineering/management/modeling lesson derived from each case.
4. **Visual Mental Model (Mermaid):**
   - At least one `mermaid` diagram (flowchart, ER diagram, sequence, or architecture) illustrating the week's core mechanism.
5. **In-Class Quiz & Exam Readiness:**
   - **Deliverables & Quiz Alert:** State if there is an in-class quiz (quizzes are 25% of grade in both IS 503 and IS 507!) or homework/project phase due.
   - **3 High-Yield Exam / Quiz Practice Questions:** Multiple-choice or short conceptual/modeling questions with model graduate-level answers and common student pitfalls ("gotchas").

---

### Step 5: Automatically Save Notes
To ensure the student has permanent revision materials for midterm and final exams:
1. Save the generated guide as a Markdown file:
   - For IS 503: `IS503/notes/week_<0N>_<topic_slug>.md`
   - For IS 507: `IS507/notes/week_<0N>_<topic_slug>.md`
   - For IS 501: `IS501/notes/week_<0N>_<topic_slug>.md`
2. Provide a clickable link in your chat response pointing directly to the generated note file, and let the user know they can follow up with an interactive mastery session (`lecture-mastery`) to test and solidify their understanding.
