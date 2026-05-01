# study-source Skill

## What it does

Shows you where in your course materials a topic is discussed. Helps you find the original source so you can verify explanations or get more detail.

## When to use it

- You want to see the original source material on a topic
- You need to verify an explanation against the textbook
- You want to read more deeply about a concept
- You prefer learning from the original material first

## Basic usage

During a study session:
```
/study-source
```

The AI shows approximately where the current topic is in your materials.

## Output format

You get locations like:
```
📍 Source Location

Regarding binary trees, you can find related content at:

• chapter-05-trees.pdf
  - Pages 120-135, Section "Tree Structures"
  - Keywords: node, parent, child, traversal

• lecture-week-7-slides.pdf
  - Pages 12-18
  - Keywords: binary search tree definition
```

## Important note

Locations are **approximate estimates**. The AI tries its best to find the content, but:
- Page numbers might be slightly off
- Content might be explained differently than searched terms
- Multiple sections might cover the topic
- Always verify by reading the source

## Related skills

- **study**: Main learning environment
- **study-example**: See practical examples
- **study-note**: Save content when reviewing source material
- **find-references**: Search all your course materials

## Tips

- The source material is always the most authoritative version
- Use this to double-check explanations you don't fully understand
- Reading the original helps prepare for exams in professor's wording
- Compare AI explanations with source to deepen understanding

## Example flow

```
You: I don't fully understand that concept. Where is it in my materials?

You: /study-source

AI: 📍 Source Location

Regarding quadratic equations, you can find:

• textbook-chapter-3.pdf
  - Pages 45-52, Section "Solving Quadratic Equations"
  - Keywords: quadratic formula, discriminant, roots

💡 Suggestion:
The source material is most authoritative. Read pages 45-52
and come back if you have questions about specific parts.
```

## No arguments needed

Just type `/study-source` - it finds sources for the topic you're currently discussing.
