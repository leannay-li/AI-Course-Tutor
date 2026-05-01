# extract-to-md Skill

## What it does

Extracts text from PDFs, web pages, and other documents and converts them to clean, readable Markdown format. Perfect for making PDFs and web content searchable and easy to read.

## When to use it

- You have a PDF that's hard to search or read
- You want to convert a web page to a readable format
- You need to extract text from Word documents
- You want to make content searchable in your system
- You're preparing materials for study sessions

## Basic usage

Convert a local file:
```
/extract-to-md references/textbooks/organic-chemistry.pdf
```

Convert a web page:
```
/extract-to-md https://en.wikipedia.org/wiki/Photosynthesis
```

Or process multiple files:
```
/extract-to-md file1.pdf file2.docx file3.txt
```

## What it does

1. **Reads** PDF, web pages, or document files
2. **Extracts** all text content
3. **Formats** it as clean Markdown
4. **Preserves** document structure (headings, lists, tables)
5. **Saves** in same location with .md extension

## Output files

Files are saved as Markdown with the same name:
- `document.pdf` becomes `document.md`
- `webpage.html` becomes `webpage.md`
- `notes.docx` becomes `notes.md`

## Example input vs output

**Input**: A 50-page PDF textbook
```
complicated-calculus.pdf  (hard to search, need PDF reader)
```

**Output**: 
```
complicated-calculus.md  (clean markdown, searchable, readable)
```

## Tips

- Preserves original language - never translates
- Works with PDFs, Word documents, web pages, text files
- Creates Markdown tables from document tables
- Removes page headers/footers automatically
- Placeholders for images: `[Image: description]`

## Related skills

- **find**: Search extracted Markdown files
- **study**: Use extracted files for learning
- **chunk-pdf**: Break large PDFs into chapters before extracting
- **add-ref**: Organize extracted files with course materials

## What it preserves

- Document structure (headings, sections)
- Lists and bullet points
- Tables (converted to Markdown format)
- Links and references
- Original language (no translation)

## What it removes

- Page numbers
- Headers and footers
- Formatting that doesn't translate to Markdown
- Watermarks
- Ads and non-content elements

## File formats supported

**Input formats**:
- PDFs (.pdf)
- Word documents (.docx, .doc)
- Text files (.txt)
- Web pages (URLs)
- Markdown files (reformatted)

**Output format**:
- Clean Markdown (.md)

## Using extracted files

After extraction:
- Read in any text editor
- Search with `/find`
- Use in study sessions with `/study`
- Save notes on them with `/study-note`
- Edit manually if needed
- Organize with `/add-ref` and `/rebuild-index`

## Important notes

- No translation happens - original language is preserved exactly
- Large PDFs may take a moment to extract
- Complex formatting may simplify to basic Markdown
- All extracted files are searchable with `/find`
