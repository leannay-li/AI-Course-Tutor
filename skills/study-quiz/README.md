# study-quiz Skill

## What it does

Creates quizzes during a study session to test your understanding. Generates multiple choice, true/false, or open-ended questions about topics you're learning.

## When to use it

- During a `/study` session when you want to test yourself
- Before an exam to practice with quiz questions
- After learning a new concept to verify understanding
- To identify weak areas that need more review

## Basic usage

During a study session:
```
/study-quiz
```

The AI will create a question based on what you just learned.

## Question types

The skill chooses the best type for each concept:

- **Multiple Choice** - For comparing concepts
- **True/False** - For quick fact checking
- **Open-Ended** - For deep understanding

## How feedback works

- **Correct answer**: Your response is affirmed + extra insight added
- **Incorrect answer**: Kind explanation + right answer + guidance to source material
- **Partial answer**: Praise for what you got right + point out missing parts

## Tips

- Quiz yourself regularly - it's the best way to find knowledge gaps
- If you get it wrong, ask to review that section
- Open-ended questions help you prepare for essay exams
- Multiple choice helps you distinguish between similar concepts

## Related skills

- **study**: Main learning environment where you use study-quiz
- **study-source**: Find where the quiz topic is in your materials
- **study-note**: Review and save concepts you missed

## Example flow

```
You: /study-quiz

AI: 📝 Quick Check:
Which of these best describes photosynthesis?
A. Breaking down glucose for energy
B. Converting light energy to chemical energy
C. Transporting nutrients through plants
D. Decomposing dead matter

You: B

AI: ✓ Correct! Light energy is converted to chemical energy stored in glucose...
```

## No arguments needed

Just type `/study-quiz` in your study session - the skill automatically creates questions based on your current conversation.
