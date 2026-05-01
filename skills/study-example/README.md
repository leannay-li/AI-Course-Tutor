# study-example Skill

## What it does

Creates practical, runnable examples to help you understand concepts. Generates code snippets, calculations, data analyses, or other hands-on demonstrations based on what you're studying.

## When to use it

- You need to see a concept in action
- Understanding theory but want practical application
- Learning programming and want code examples
- Studying math and want worked calculations
- You learn better by doing than by reading

## Basic usage

During a study session:
```
/study-example
```

Or for a specific topic:
```
/study-example binary search trees
/study-example supply and demand equilibrium
```

## Example output

The skill creates:
- **Code examples** - Python, JavaScript, etc. with explanations
- **Calculations** - Step-by-step math with results
- **Data analysis** - Sample data with processing steps
- **Visualizations** - Charts and diagrams when applicable

## Where examples are saved

All examples go to: `study/[session]/tmp/examples/`

They're organized by concept name and can be:
- Run directly (Python scripts, etc.)
- Copied to your code editor
- Modified to experiment further

## Tips

- Examples are self-contained - you can run them immediately
- Modify examples to experiment and deepen understanding
- Each example focuses on one concept - don't expect everything at once
- Use "Try This" suggestions to practice variations

## Related skills

- **study**: Main environment where you use study-example
- **study-note**: Save example code/results in your notes
- **study-source**: Find where the concept is in your materials

## Example flow

```
You: I'm learning about binary trees. Can you show an example?

You: /study-example

AI: 💡 Example: Binary Tree Traversal

[Python code showing tree creation and traversal]

Result / Output:
[Output of running the code]

📝 Key Points:
- Pre-order traversal visits root first
- In-order gives sorted sequence for BST
- Post-order used for deletion

💡 Try This:
- Modify the code to implement post-order traversal
```

## Subjects with examples

- **Programming**: Code in Python, JavaScript, Java, C++
- **Math**: Calculation steps with numerical results
- **Data Science**: Analysis with sample datasets
- **Economics**: Model calculations and data
- **Physics**: Numerical simulations
- **Engineering**: Design calculations
