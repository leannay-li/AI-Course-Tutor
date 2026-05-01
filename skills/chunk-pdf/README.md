# chunk-pdf Skill

## What it does

Splits large PDF textbooks or lecture notes into smaller chapter-based files and creates an index. Perfect for making dense PDFs more manageable for reading and AI analysis.

## When to use it

- You have a large PDF textbook (100+ pages) that's hard to navigate
- You want to break a PDF into chapters for easier studying
- You need to make a PDF more AI-friendly for content extraction
- You want an organized index of a PDF's chapter structure

## Basic usage

```
/chunk-pdf references/textbooks/organic-chemistry.pdf
```

The skill will:
1. Analyze the PDF structure and identify chapters
2. Create a chapter index file (`filename-index.md`)
3. Generate individual PDF files for each chapter in a `chapters/` subdirectory

## Output files

- **Index file**: Shows all chapters with page ranges and summaries
- **Chapter PDFs**: Individual files like `filename-01-Introduction-0001-to-0015.pdf`

## Related skills

- **extract-to-md**: Convert a chunked PDF chapter to readable Markdown text
- **find-references**: Search for PDF files in your course materials
- **study**: Use chunked PDFs as study materials

## Tips

- Works best with structured PDFs that have clear chapter headers
- Chunk size is optimized for ~10-20 pages per chapter for easy reading
- The index file helps you quickly navigate the original PDF
