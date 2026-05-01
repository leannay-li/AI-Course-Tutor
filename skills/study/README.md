# study Skill

## What it does

Interactive learning system where you select course materials and an AI tutor guides you through explanations, examples, and quizzes. Adapts to any subject: math, history, programming, law, etc.

## When to use it

- You want guided learning on a specific topic
- You prefer step-by-step explanations over self-study
- You need quizzes to check understanding
- You're studying for an exam and need organized learning
- You want help with multiple materials at once

## Basic usage

Start a new study session:
```
/study
```

Or create a study session for specific materials:
```
/study references/chapter-5.pdf
/study references/slides/ assignments/project-1.md
```

Or continue a previous study:
```
/study study/2026-03-10-constitutional-law-intro/
```

## How it works

1. **Orientation**: See all topics covered and pick what to learn
2. **Explanation**: Get clear, interactive explanations
3. **Examples**: See practical examples for your subject
4. **Quiz**: Answer questions to check understanding
5. **Continue**: Move to next topic or save your progress

## Available commands during study

- `/study-back` - Return to topic list
- `/study-quiz` - Take a quiz on current topic
- `/study-example` - Get a practical example
- `/study-source` - See where content is from
- `/study-note` - Save what you've learned
- Direct questions welcome - just ask!

## Output structure

Study sessions are organized in `study/` folder with:
- **sources/** - Your course materials
- **explanations/** - Notes from AI tutoring
- **examples/** - Working examples you created
- **quizzes/** - Quiz records and scores
- **notes/** - Your study notes

## Related skills

- **study-quiz**: Take a quiz during study
- **study-example**: Generate examples for concepts
- **study-note**: Save your learning as notes
- **study-source**: Find where concepts are in materials
- **study-back**: Return to topic selection
- **find-references**: Search for materials to study

## Tips

- Provide all related materials when starting - the scope is fixed once created
- Ask questions directly - the AI tutor encourages interaction
- Save notes regularly with `/study-note`
- Take quizzes to find weak areas before exams
- You can continue any previous study session by name

## Subjects supported

- STEM (math, physics, chemistry, computer science)
- Social sciences (history, sociology, economics)
- Humanities (literature, philosophy, languages)
- Professional (business, law, medicine)
- Any discipline with text-based materials
