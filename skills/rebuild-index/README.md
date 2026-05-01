# rebuild-index Skill

## What it does

Automatically scans your course folders and updates all INDEX.md files to match your current files. Keeps your navigation indexes in sync when files are added, deleted, or reorganized.

## When to use it

- You've added many new files to your course folders
- The INDEX.md is outdated or missing
- You've deleted old files and want to clean up the index
- You moved or renamed files and want the index updated
- You want to verify your indexes are complete

## Basic usage

Rebuild all indexes:
```
/rebuild-index
```

Rebuild a specific folder:
```
/rebuild-index references/
/rebuild-index assignments/
/rebuild-index notes/
```

Or verify what's out of sync:
```
/rebuild-index verify
```

## What it does

1. **Scans** all files in your course directories
2. **Extracts** titles and descriptions from each file
3. **Generates** updated INDEX.md files
4. **Reports** what was added, updated, or removed

## Example output

```
✓ Rebuilt 8 INDEX.md files
✓ Indexed 127 total files
✓ Added 12 new entries
✓ Removed 3 stale entries

Directories updated:
- ROOT INDEX.md (25 files)
- references/INDEX.md (45 files)
  - references/slides/INDEX.md (12 files)
  - references/readings/INDEX.md (18 files)
- assignments/INDEX.md (15 files)
- notes/INDEX.md (30 files)
```

## Related skills

- **find**: Search through files (uses INDEX.md for quick navigation)
- **add-ref**: When you add new materials, rebuild-index keeps your index current
- **study**: Uses INDEX.md to help find study materials

## Tips

- Run after bulk operations (adding multiple materials, cleaning up files)
- Always run after using `/add-ref` to update your indexes
- The verify option helps identify stale or missing files
- Works with your existing README.md files to create descriptions

## How it identifies content

The skill looks for:
- **# Title** - First heading in each file
- **Description** - First paragraph after the title
- **Subdirectories** - Scans README.md for folder descriptions

If a file has no proper header, it uses the filename as the title.
