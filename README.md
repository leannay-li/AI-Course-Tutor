# Your AI Course Tutor

Learn any college course, online course, or bootcamp actively—with AI guidance, personalized to how you learn. Manages your learning roadmap. Shareable with friends to build study groups.

---

## What You Get

**20 slash commands** for the tasks students actually do: searching materials, studying concepts, testing understanding, preparing office hours, communicating with professors.

**Adapts to your learning style.** Set your preferences once (tone, pace, explanation depth). Every skill adjusts automatically. Works for visual learners, kinesthetic learners, deep divers, quick sprinters—everyone.

**Organization built in.** Course materials stay in Git. Everything is searchable, structured, and under your control. No vendor lock-in. No browser tabs. Just your terminal and your course.

**Shareable.** Study alone or build a study group with friends. Share your setup and learning preferences. Same system, personalized to each person.

---

## How to Start (3 Steps, 30 Minutes)

**1. Import your course**
```
/add-ref https://your-course-website.edu
```

**2. Save course details**
```
/update-course-info
```

**3. Build searchable index**
```
/rebuild-index
```

Done. Your course is organized and ready to learn from.

---

## What You Can Do With It

**Learn a topic**
- Ask the AI to explain a concept in your style
- Test yourself with quizzes
- Get concrete examples
- Save what you learned in your preferred format

**Find anything**
- Search across all your course materials
- Find your own past notes
- Locate specific assignments
- Find professor feedback

**Prepare & communicate**
- Organize questions before office hours
- Draft emails to your professor
- Record what you discussed and action items

**Personalize everything**
- Set how you like to learn (once, at the start)
- Every skill adapts to your preferences
- Change anytime if needed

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

## All 20 Skills (Organized by Course Order)

### Preprocessing (Getting materials ready)
- `extract-to-md` — Web pages/PDFs → clean Markdown
- `chunk-pdf` — Large textbooks → chapter-sized pieces
- `personalization` — Set your learning preferences

### Setup (Initialize your course)
- `add-ref` — Download all course materials automatically
- `update-course-info` — Store professor, exams, deadlines
- `rebuild-index` — Generate searchable navigation

### Learning (Core interaction)
- `study` — Interactive learning on any topic
- `study-quiz` — Test understanding
- `study-example` — See concrete examples
- `study-source` — Find source location in materials
- `study-note` — Save learning in your preferred format
- `study-back` — Navigate back during study

### Communication (Before & after interactions)
- `office-hour` — Prepare structured questions
- `email` — Draft emails to prof/peers
- `phone` — Record & organize conversation notes

### Search (Find what you need)
- `find` — Full-text search across everything
- `find-assignments` — Quick search assignments
- `find-notes` — Find your notes
- `find-communication` — Find prof feedback
- `find-references` — Find course materials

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
