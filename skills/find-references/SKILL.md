---
name: find-references
description: Search course textbooks, lectures, and reference materials in the references/ directory. Use when users need to find textbooks or course resources.
argument-hint: "[search description] or leave empty for AI to ask"
---

# Search Reference Materials

Search textbooks, lectures, reading materials, slides, and other course resources in the `references/` directory.

**Uses find core search capability, but limited to the references/ directory.**

## Usage

```
/find-references week 3 lecture       # Find related files
/find-references                       # No arguments, AI asks what you want to find
```

## Search Scope

- `references/textbooks/` - Textbooks
- `references/lectures/` - Lectures and course notes
- `references/readings/` - Reading materials
- `references/slides/` - Slides
- `references/supplementary/` - Supplementary materials

## Execution Method

Calls `/find` core search logic, but:
1. If user provides arguments, limits search scope to references/ directory
2. If user has no arguments, asks what they want to find, then searches in references/
3. Prompts to use `/extract-to-md` for PDF files to extract text
4. Shows filename, type, and match reason in search results

## Arguments

$ARGUMENTS
