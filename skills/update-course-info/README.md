# update-course-info Skill

## What it does

Extracts course details (syllabus, schedule, professor info, grading) from URLs, files, or pasted text and automatically updates your COURSE_INFO.md quick reference.

## When to use it

- You have a new course syllabus to process
- You need to update course details (office hours, grading, deadlines)
- You're setting up a new course and want organized information
- You found course information and want to save it

## Basic usage

```
/update-course-info https://canvas.edu/courses/12345
```

Or paste your syllabus text:
```
/update-course-info paste
# Paste syllabus content
```

Or use a local file:
```
/update-course-info ~/Downloads/syllabus.pdf
```

## What gets saved

The skill extracts and organizes:
- **Basic Info**: Course code, name, semester, credits, meeting times
- **Teaching Team**: Professor and TA names, emails, office hours
- **Course Outline**: Weekly topics and key milestones
- **Grading**: Grade breakdown (assignments, midterm, final, etc.)
- **Key Dates**: Deadlines, exams, holidays
- **Communication**: Preferred contact method, response time
- **Platforms**: Canvas, GitHub Classroom, Gradescope links
- **Policies**: Attendance, late submission, collaboration rules

## Output

COURSE_INFO.md is updated with:
- Summary of what was added/updated
- List of missing information (marked with [TODO])
- Suggestions for where to find remaining details

## Related skills

- **add-ref**: Download all course materials and resources
- **email**: Uses course info to draft emails with correct contact details
- **office-hour**: Uses office hour times from course info
- **phone**: Uses contact info for communication

## Tips

- Start with your syllabus URL or PDF for best results
- Multiple sources (URL + pasted text) are combined intelligently
- Dates and times are timestamped so you know when they were last updated
- Still-missing information is marked with [TODO] for easy finding

## What it needs

For best results, provide:
- Your course syllabus (URL or file)
- Course home page
- Schedule/calendar page
- Any document with grading or contact information
