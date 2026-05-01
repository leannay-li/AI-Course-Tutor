# find-notes Skill

## What it does

Searches through your personal study notes to find what you learned before. Quick access to notes organized by topic or date.

## When to use it

- You want to review notes on a topic before an exam
- You're looking for notes from a specific week or month
- You want to see what you've already studied
- You need to refresh your memory on a concept
- You're looking for a note you saved before

## Basic usage

Search by topic:
```
/find-notes binary search
/find-notes photosynthesis
/find-notes constitutional law
```

Search by date:
```
/find-notes march
/find-notes 2026-03
/find-notes last week
```

Or search without knowing what:
```
/find-notes
```

## How notes are organized

Your notes are saved with dates, like:
- `2026-04-15-binary-search-notes.md`
- `2026-04-10-photosynthesis-notes.md`

Searching works on both the date and topic parts.

## Search examples

```
/find-notes algorithms
→ All notes about algorithms

/find-notes march
→ All notes from March

/find-notes 2026-04-15
→ Notes from April 15

/find-notes binary tree april
→ April notes about binary trees
```

## Tips

- Newest notes appear first in results
- Search by month ("march") to see all notes from that time
- Note preview shows first few lines for quick scanning
- Topic names from `/study-note` help organize searches

## Related skills

- **study-note**: Save new notes during studying
- **study**: Learn and create notes with `/study-note`
- **find**: Global search for all content
- **find-references**: Search course materials related to notes

## Results format

You see:
```
[1] 📝 notes/2026-04-20-binary-trees.md
    Preview: # Binary Trees Study Notes...
    
[2] 📝 notes/2026-04-15-sorting-algorithms.md
    Preview: # Sorting Algorithms Study Notes...
```

Shows newest notes first with a preview of the content.

## File types

- `📝` Study notes (all note files)

Notes are plain Markdown files, easy to read and edit.

## Using found notes

After finding a note:
- Read it to review what you learned
- Edit it to add new insights
- Use it to prepare for exams
- Reference it while doing assignments
- Build on it with new study sessions

## Using with other skills

- Start a new `/study` session using notes for reference
- Compare notes with source materials using `/find-references`
- Create quizzes from concepts in notes using `/study-quiz`
