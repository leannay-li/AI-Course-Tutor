# Your AI Course Tutor

Learn any college course, online course, or bootcamp actively—with AI guidance, personalized to how you learn. Manages your learning roadmap. Shareable with friends to build study groups.

---

## What You Get

**20 slash commands** for the tasks students actually do: searching materials, studying concepts, testing understanding, preparing office hours, communicating with professors.

**Adapts to your learning style.** Set your preferences once (tone, pace, explanation depth). Every skill adjusts automatically. Works for visual learners, kinesthetic learners, deep divers, quick sprinters—everyone.

**Organization built in.** Course materials stay in Git. Everything is searchable, structured, and under your control. No vendor lock-in. No browser tabs. Just your terminal and your course.

**Shareable.** Study alone or build a study group with friends. Share your setup and learning preferences. Same system, personalized to each person.

---

## Quick Tour: What Each Skill Does

### Setup Skills (Do This First)

**[/add-ref](skills/add-ref/SKILL.md)** — Import course materials from any source
- Fetches a URL and auto-downloads all linked resources it finds
- Categorizes and archives files to the right directories automatically
- Also accepts pasted text or screenshots — whatever format you have

**[/update-course-info](skills/update-course-info/SKILL.md)** — Save your course's key details
- Extracts professor name, exam dates, office hours, and deadlines from any source
- Updates `COURSE_INFO.md` — your quick-reference card for the whole course
- Works from a URL, pasted text, or a local file

**[/rebuild-index](skills/rebuild-index/SKILL.md)** — Regenerate searchable navigation
- Scans all directories and builds `INDEX.md` navigation files
- Run this after any bulk import or file changes to keep things in sync
- Can target a single directory or rebuild everything at once

**[/extract-to-md](skills/extract-to-md/SKILL.md)** — Convert documents to Markdown
- Turns web pages, PDFs, or any file into clean, readable Markdown
- Never translates — keeps original language exactly as-is
- Run this on PDFs before studying them so the AI can read them

**[/chunk-pdf](skills/chunk-pdf/SKILL.md)** — Split large PDFs into chapters
- Splits big textbooks or lecture PDFs into manageable chapter-sized files
- Generates a chapter index file for easy navigation
- Makes large PDFs usable by the study skills

---

### Personalization (Set Once, Affects Everything)

**[/personalization](skills/personalization/SKILL.md)** — Configure how you learn
- Set your learning style: visual, auditory, reading/writing, or kinesthetic
- Define your preferred pace, explanation depth, and goals
- Every study skill reads these settings and adjusts automatically

---

### Study Skills (The Core Learning Loop)

**[/study](skills/study/SKILL.md)** — Start an interactive study session
- Pick a topic from your materials; AI explains it in your preferred style
- Covers any discipline: CS, math, humanities, business, law, and more
- Launches the session that all the skills below live inside

**[/study-quiz](skills/study-quiz/SKILL.md)** — Test what you just learned
- Generates multiple choice or open-ended questions on the current concept
- Gives immediate feedback with an explanation of why you got it right or wrong
- The check after `/study` — proves you understood, not just read

**[/study-example](skills/study-example/SKILL.md)** — See a concrete, runnable example
- Creates a small focused example for the concept being studied
- Works across disciplines: code for CS, calculations for math/physics, case scenarios for business
- Hands-on anchor that makes abstract ideas tangible

**[/study-source](skills/study-source/SKILL.md)** — Find where this concept lives in your materials
- Points you to the page, chapter, or section in your textbooks or lecture notes
- Useful when you want to read the original alongside the AI explanation
- Works from the source files stored in your session's `tmp/sources/`

**[/study-note](skills/study-note/SKILL.md)** — Save what you learned
- Summarizes the current topic into a structured note
- Saves to `notes/` organized by date and topic
- Format adapts to your personalization settings

**[/study-back](skills/study-back/SKILL.md)** — Return to the topic outline
- Re-displays the full outline of the current study session
- Jump to a different section without losing where you are
- Escape hatch when you go down a rabbit hole and need to reorient

---

### Search Skills (Find Anything)

**[/find](skills/find/SKILL.md)** — Master search across all course content
- Searches by filename first, then extension, then full text — in layers
- Covers textbooks, notes, assignments, emails, code — everything
- Use this when you don't know which directory holds what you need

Focused versions — same search logic, scoped to one folder:

- **[/find-references](skills/find-references/SKILL.md)** — Searches `references/` only (textbooks, lectures, readings, slides)
- **[/find-assignments](skills/find-assignments/SKILL.md)** — Searches `assignments/` only (requirements, submissions, grades, feedback)
- **[/find-notes](skills/find-notes/SKILL.md)** — Searches `notes/` only; supports date search ("March", "last week", "2026-03")
- **[/find-communication](skills/find-communication/SKILL.md)** — Searches `communication/` only (emails, office hour records, call logs)

---

### Communication Skills (Talk to Your Prof)

**[/office-hour](skills/office-hour/SKILL.md)** — Prepare and record office hour visits
- Builds a structured question script before you visit a professor or TA
- Records what was discussed and any action items after the visit
- Keeps a searchable history of all your office hour interactions

**[/email](skills/email/SKILL.md)** — Draft and analyze course emails
- Drafts emails to your professor, TA, or classmates
- Can also analyze a received email and draft a reply
- Saves all drafts and records to `communication/`

**[/phone](skills/phone/SKILL.md)** — Prepare and log phone calls
- Builds a call prep script before you phone your professor or TA
- Records notes and key outcomes after the call ends
- Keeps a searchable log of all phone interactions

---

## How to Start (4 Steps, 30 Minutes)

**1. Import your course materials**
```
/add-ref https://your-course-website.edu
```
Fetches your course page and auto-downloads everything linked — syllabus, slides, assignments. Run it again anytime new materials are posted. Also accepts pasted text or a screenshot if you don't have a URL.

**2. Save course details**
```
/update-course-info
```
Pulls out professor name, exam dates, office hours, and deadlines and saves them to a single quick-reference file. Give it the same URL, paste your syllabus, or point it at a local file.

**3. Build your searchable index**
```
/rebuild-index
```
Scans everything you imported and generates navigation indexes across all directories. Re-run this any time you add new materials in bulk.

**4. Set how you learn (optional but recommended)**
```
/personalization
```
Tell the system your learning style, pace, and explanation depth. Every study skill adjusts automatically from this point on.

Done. Your course is organized, indexed, and ready to learn from.

---

## 5 Common Workflows

### Workflow 1: "I Just Enrolled" (Quick Setup)

**For:** Just registered for a course, materials are scattered, don't know where to start.

**Timeline:** 30 minutes, one-time setup

**What you do:**
1. `/add-ref <course-url>` (5 min) — Download all course materials
2. `/update-course-info` (10 min) — Save professor, exam dates, important links
3. `/rebuild-index` (10 min) — Build searchable index of everything
4. `/personalization` (5 min, optional) — Set how you like to learn

**Output:** Organized course ready to start learning from

**When to use this:** Just got your course syllabus / Materials are scattered / Want everything searchable before diving in

**What to expect:** Everything organized and findable. Ready to start learning immediately.

---

### Workflow 2: "Active Weekly Learning"

**For:** In an ongoing course, want structured progress + understand what you're learning.

**Timeline:** 5-10 hours per week, ongoing

**Your weekly rhythm:**
- **Monday:** `/add-ref` — Import new materials
- **Tue-Thu:** `/study <topic>` + `/study-quiz` — Learn actively, test yourself
- **Fri:** `/office-hour` — Prepare questions if needed
- **Sunday:** `/study-note` — Capture what you learned

**Output:** Weekly learning progress + understanding checks + organized notes

**When to use this:** You're actively taking a course / Want to understand, not just memorize / Want clear weekly progress

**What to expect:** Clear sense of what you understand vs. what's confusing. Learning sticks.

---

### Workflow 3: "Exam Prep Sprint"

**For:** Exam is in 2 weeks, need to consolidate + know exactly what you don't understand.

**Timeline:** 2 weeks, 1-2 hours daily

**What you do:**
1. `/find <weak-topic>` (15 min/day) — Search for materials on unsure topics
2. `/study-quiz <topic>` (30-45 min/day) — Intense self-quizzing on weak areas
3. `/study <topic>` (30 min/gap) — Learn the gaps deeply
4. Quiz again on same topic

**Output:** Know exactly what you understand + what you don't + targeted study plan

**When to use this:** Exam coming in 1-2 weeks / Want to know weak spots before exam day / Want honest assessment

**What to expect:** You'll find things you don't understand (good—better now than exam day). No surprises on exam day.

---

### Workflow 4: "Study Group (With Friends)"

**For:** Want to study with friends, not alone.

**Timeline:** 10 minutes initial setup + ongoing

**What you do:**
1. Share your `/personalization` settings with friends
2. Share your study notes (`/study-note` outputs)
3. Create shared study schedule (optional)
4. Compare quiz results to identify weak spots

**Output:** Study group with shared materials + coordinated learning

**When to use this:** Prefer studying with friends / Want accountability + shared insights / Same course, different friends

**What to expect:** Everyone uses the same system but personalized to them. Shared notes help everyone learn.

---

### Workflow 5: "Knowledge Assets (End of Course)"

**For:** Course is ending, want learning to stick beyond the exam.

**Timeline:** 2-3 hours after course ends

**What you do:**
1. Gather your notes from `/study-note` outputs
2. Extract key concepts + common mistakes
3. Create personal reference sheets for this domain
4. Save in a place you'll reuse for future related courses

**Output:** Reusable knowledge base for future courses in same field

**When to use this:** Course is over / You're likely taking related courses later / Want learning to compound

**What to expect:** Reference materials for future courses. Next related course has faster setup. You're building a personal learning library.

---

## Why This Works

Traditional learning is scattered. You're lost in textbooks with no guidance, can't tell if you understand, everything evaporates after the exam.

This system is different:
- Everything organized in one place
- Clear progression (learn → check → next)
- Knowledge that sticks (reusable across courses)
- Works the way *you* actually learn

---

## Quick FAQ

**Q: Do I need technical skills?**
A: No. Just Claude Code basics—just slash commands.

**Q: Can I use this for different types of courses?**
A: Yes. STEM, humanities, languages, business, law, etc.

**Q: Can my study group use this?**
A: Yes. Share settings and notes. Everyone gets personalized experience.

**Q: What if I don't understand something in a quiz?**
A: Go back to `/study` for that topic, learn more, quiz again. No pressure.

**Q: Can I use this with bootcamps/online courses/self-study?**
A: Yes. Any course, any format.

**Q: Do I have to use all 20 skills?**
A: No. Use what fits your needs. Start with workflow 1 or 2.

---

## Getting Started Right Now

1. Pick a workflow above
2. Run the first skill listed
3. Follow the prompts
4. Move to the next skill

**Quickest start:** Run `/add-ref <course-url>` right now.

---

Built with Claude Code Skills Framework | For anyone learning anything
