# find-assignments Skill

## What it does

Quickly find assignments, projects, and submission files. Specialized search focused only on your assignments directory.

## When to use it

- You need to find a specific assignment
- You want to review project requirements
- You're looking for your submission files
- You need to check feedback on an assignment
- You want to find all assignments from a certain week

## Basic usage

Find a specific assignment:
```
/find-assignments assignment 3
/find-assignments hw5
/find-assignments project requirements
```

Or search without knowing details:
```
/find-assignments
```

## What it finds

- Assignment instructions and specs
- Project requirement documents
- Your submitted code and files
- Feedback and grades
- Due dates (if available)

## Search examples

```
/find-assignments binary tree
→ Finds all assignments about binary trees

/find-assignments week 2
→ Finds all assignments from week 2

/find-assignments midterm project
→ Finds midterm project files
```

## Tips

- Use assignment number ("assignment 3") for fastest results
- Try project name if looking for team projects
- Dates work too ("week 3", "march", "deadline")
- Search shows submission files and original specs together

## Related skills

- **find**: Global search for all course content
- **find-references**: Search course materials
- **find-notes**: Search study notes
- **email**: Contact professor about assignments

## Output format

Results show:
- Assignment specifications
- Your submission files
- Feedback and grades
- Due dates
- File locations

Example:
```
[1] 📝 assignments/assignment-3-readme.md
    └─ Due: 2026-05-15

[2] 💻 assignments/assignment-3-solution.py
    └─ Submitted: 2026-05-14

[3] 📄 assignments/assignment-3-feedback.md
    └─ Grade: 95/100
```

## File types you'll see

- `📝` Assignment specifications
- `💻` Code submissions
- `📄` Documentation
- `📊` Rubrics and feedback
- `📑` Grade reports
