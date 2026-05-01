# find Skill

## What it does

Comprehensive search tool to find any content in your course folder. Searches textbooks, lectures, notes, assignments, emails, and code files. Searches by filename, content, and topic.

## When to use it

- You're looking for something but can't remember the file name
- You want to find all materials about a specific topic
- You need to locate an assignment or email
- You want to review previous notes about a concept
- You need to find code examples you've written

## Basic usage

Search for a topic:
```
/find hash tables
/find week 3 lecture
/find binary search implementation
```

Or search without knowing what you're looking for:
```
/find
```
The skill will ask what type of content and where to search.

## What it searches

- **References**: Textbooks, lectures, reading materials, slides
- **Assignments**: Assignment specs, code submissions, feedback
- **Notes**: Your personal study notes
- **Communication**: Emails, phone calls, office hour records
- **Code**: Program files and implementations
- **Any other files**: PDFs, documents, everything

## Search results show

For each file found:
- **File type indicator** (📄 = text, 📘 = PDF, 💻 = code, etc.)
- **Filename and location**
- **Why it matched** (filename contains keyword, content match, etc.)
- **Content snippet** if relevant

## Example output

```
🔍 Search Results: binary tree

[1] 📄 notes/2026-04-15-binary-trees.md
    └─ Match: filename contains "binary trees"

[2] 💻 assignments/assignment-5-bst-impl.py
    └─ Match: filename + content
    └─ Snippet: "class BinarySearchTree: def __init__..."

[3] 📘 references/textbooks/dsa-chapter-5.pdf
    └─ Match: filename contains "binary"
    └─ Tip: Use /extract-to-md to read PDF content

[4] 📝 study/2026-04-10-bst/tmp/notes/binary-trees.md
    └─ Match: content mentions "binary tree traversal"
    └─ Snippet: "Three ways to traverse: in-order, pre-order..."
```

## Two search modes

**With keywords** (fastest):
```
/find microeconomics supply demand
```
Searches immediately in likely directories

**Without keywords** (interactive):
```
/find
```
Asks you what type of content, where to search, what keywords

## Tips

- Filename matches are more relevant than content matches
- Use specific terms - "binary search" better than "search"
- Try different keywords if first search doesn't find what you want
- Case doesn't matter - "Week3" finds "week 3"
- Works with dates too - "/find march" finds March notes

## Related skills

- **find-references**: Search only course materials
- **find-assignments**: Search only assignments
- **find-notes**: Search only your study notes
- **find-communication**: Search emails and calls
- **extract-to-md**: Extract text from PDF search results
- **study**: Use search to find materials for studying

## After searching

You can:
- Enter a number to view that file
- Search again with new keywords
- Ask questions about a file
- Use other skills on the results
- Go back to the main menu

## PDFs in search results

When you find a PDF:
- Use `/extract-to-md` to convert it to readable text
- Ask questions about its content directly
- Can't be read as-is (PDFs need conversion)

## File type markers explained

- `📄` Text files (.md, .txt)
- `📘` PDFs (need extraction)
- `📊` Word/PowerPoint files
- `💻` Code files (.py, .js, .java, etc.)
- `📧` Emails and call records
- `📝` Study notes
