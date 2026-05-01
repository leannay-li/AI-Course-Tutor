# find-references Skill

## What it does

Finds course materials like textbooks, lecture notes, reading materials, and slides. Specialized search focused on course resources.

## When to use it

- Looking for a specific lecture or textbook
- You want materials about a certain topic
- You need to find recommended readings
- You're looking for slides from a week
- You want to find all materials on a subject

## Basic usage

Search for materials:
```
/find-references week 3 lecture
/find-references data structures textbook
/find-references photosynthesis readings
```

Or search without knowing what:
```
/find-references
```

## What it finds

- **Textbooks** - Full textbooks and course notes
- **Lectures** - Lecture slides and recorded notes
- **Readings** - Assigned papers and articles
- **Slides** - Presentation slides from class
- **Supplementary** - Additional resources and examples

## Search examples

```
/find-references binary tree
→ All materials about binary trees

/find-references week 5
→ All materials from week 5

/find-references chapter 7
→ Materials from chapter 7

/find-references calculus derivatives
→ All calculus derivative materials
```

## Tips

- Use week numbers for organized course materials
- Topic names usually appear in filenames
- Chapter numbers help find specific textbook sections
- Check both textbooks and supplementary for comprehensive coverage

## Related skills

- **find**: Global search for all content
- **find-assignments**: Search assignments
- **find-notes**: Search study notes
- **extract-to-md**: Convert PDFs to readable text
- **chunk-pdf**: Break large PDFs into chapters

## Output format

Results show material type and location:
```
[1] 📘 references/textbooks/DS-textbook.pdf
    └─ Match: filename contains "textbook"
    └─ Tip: Use /extract-to-md to read PDF

[2] 📄 references/lectures/week-05-bst.md
    └─ Match: filename contains "bst"

[3] 📊 references/slides/lecture-7-trees.pptx
    └─ Match: content related to trees
```

## File types shown

- `📘` Textbooks (PDFs - need `/extract-to-md`)
- `📄` Lecture notes and readings (Markdown, ready to read)
- `📊` Slides (PowerPoint/Keynote)
- `📃` Supplementary materials

## Working with PDFs

If you find a PDF:
```
/extract-to-md references/textbooks/DS-textbook.pdf
```
Converts it to readable Markdown format.

## Organized by type

Results are grouped by material type:
- **Textbooks** - Comprehensive references
- **Lectures** - Class materials
- **Readings** - Assigned articles
- **Slides** - Visual presentations
- **Supplementary** - Extra resources

## Using found materials

- Study them with `/study`
- Extract PDFs to Markdown for reading
- Save notes about them with `/study-note`
- Search within them for specific topics
