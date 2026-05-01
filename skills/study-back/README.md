# study-back Skill

## What it does

Returns you to the outline view so you can pick a different topic to study. Use when you want to switch topics or review what topics are available.

## When to use it

- Finished studying one topic and want to pick another
- Want to see all available topics
- Need to switch gears to a different concept
- Want to check what topics you haven't covered yet

## Basic usage

During a study session:
```
/study-back
```

This shows all available topics and lets you choose a new one.

## Output format

You see:
```
📚 Study Outline

Based on the materials, this study covers:

1. Introduction to Data Structures
   - What are data structures?
   - Why they matter
   - Time and space complexity

2. Arrays and Lists
   - Array basics
   - Dynamic arrays
   - Linked lists

3. Stacks and Queues
   - Stack operations
   - Queue operations
   - Real-world applications

Which part would you like to study?
```

Then you can:
- Enter a number (1, 2, 3, etc.)
- Type a topic name directly
- Continue with a subtopic

## Related skills

- **study**: Main learning environment
- **study-quiz**: Take a quiz on a topic
- **study-example**: Get examples for any topic

## Tips

- Use this to navigate when you get lost
- Great for review - see what topics you haven't studied yet
- Come back here to try different topics or review earlier ones
- You can study the same topic multiple times from different angles

## Example flow

```
You: I'm done with binary search. What else can I study?

You: /study-back

AI: 📚 Study Outline

1. Data Structures Basics
2. Arrays and Lists
3. Searching Algorithms
   - Binary Search ✓ (completed)
   - Linear Search
   - Other searching methods
4. Sorting Algorithms
...

You: 4

AI: Great! Let's explore Sorting Algorithms...
```

## No arguments

Just type `/study-back` with no arguments to return to the topic list.
