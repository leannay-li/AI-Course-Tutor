# add-ref Skill

## What it does

Automatically downloads and organizes course materials from URLs, pasted text, or screenshots. Discovers linked resources and saves them to the right folders with minimal user effort.

## When to use it

- Your professor gives you a course URL with links to materials
- You have a syllabus or course outline to save
- You want to download all slides, readings, and assignments at once
- You're collecting materials from multiple sources and need organization

## Basic usage

```
/add-ref https://canvas.edu/courses/12345
```

Or paste content:
```
/add-ref paste
# Then paste your syllabus or course outline text
```

Or process a screenshot:
```
/add-ref screenshot ~/Downloads/screenshot.png
```

## What it does automatically

1. **Downloads** all PDFs, slides, and documents from the URL
2. **Converts** web pages to readable Markdown
3. **Organizes** files into proper folders:
   - Slides → `references/slides/`
   - Textbooks → `references/textbooks/`
   - Articles → `references/readings/`
   - Other → `references/supplementary/`
4. **Updates** all INDEX.md files so you can find materials later
5. **Records** external links (YouTube, Canvas) that couldn't be downloaded

## Output

After running, you get:
- Downloaded files organized by type
- Updated INDEX files for searching
- A summary of what was downloaded and what couldn't be accessed

## Related skills

- **find-references**: Search for materials you've added
- **chunk-pdf**: Break down large PDFs into chapters
- **extract-to-md**: Convert PDFs to readable text
- **update-course-info**: Extract and save course details

## Tips

- The skill finds all linked resources automatically - just give it a URL
- Works with Canvas, Blackboard, web pages, and course websites
- Handles files that require login gracefully (records them in INDEX)
- All files are organized for easy searching with `/find-references`

## Limitations

- Can't download files that require login (but records them)
- May not find all embedded resources (videos, external sites)
- Binary files are kept as-is, not converted to text
