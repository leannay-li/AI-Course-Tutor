# study-note Skill

## What it does

Creates organized study notes from your learning session. Summarizes concepts you've studied, including key points, examples, and connections to other topics.

## When to use it

- After studying a concept, to save what you learned
- To create notes for exam review
- To document confusing parts for later study
- To keep a record of what you've covered

## Basic usage

During a study session:
```
/study-note
```

Or save notes for a specific topic:
```
/study-note quadratic equations
/study-note photosynthesis
```

## What gets saved

Your notes include:
- **Core Concept**: One-sentence summary
- **Key Points**: Numbered main ideas
- **Examples**: Practical examples you discussed
- **Confusions**: Tricky parts and common mistakes
- **Relationships**: How this connects to other topics
- **To Explore**: Topics you want to dive deeper into
- **Date & Source**: When you learned it and where from

## Note format

Notes are saved as Markdown files in `study/[session]/tmp/notes/`

Example:
```
# Binary Trees Study Notes

Date: 2026-05-01
Source: chapter-05-trees.pdf, pages 120-135

## Core Concept
A binary tree is a tree data structure where each node has at most two children.

## Key Points
1. Nodes have left and right child pointers
2. Traversal methods: pre-order, in-order, post-order
3. Binary Search Trees maintain sorted order

... (more content)
```

## Tips

- Save notes regularly during long study sessions
- Review saved notes before exams
- Notes are AI-assisted but should verify against source
- You can edit notes later if you find corrections
- Move valuable notes to git for permanent storage

## Related skills

- **study**: Create notes during active learning
- **study-source**: Find sources for your notes
- **study-example**: Include examples in your notes
- **find-notes**: Later search through saved notes

## Example flow

```
You: /study-note

AI: 📝 Notes Saved

File location: study/2026-03-13-trees/tmp/notes/2026-05-01-binary-trees.md

Note preview:
# Binary Trees Study Notes
Date: 2026-05-01
...

💡 Tips:
If these notes are valuable:
1. Verify content against source
2. Save to permanent location
3. Commit to git
```

## Note location

All notes are saved in: `study/[session-name]/tmp/notes/`

You can review them anytime, edit them, or use them for revision before exams.
