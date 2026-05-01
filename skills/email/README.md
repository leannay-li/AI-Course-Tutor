# email Skill

## What it does

Helps you draft professional emails to professors, TAs, and classmates. Also analyzes received emails to help you understand tone and respond appropriately.

## When to use it

- You need to email your professor about an assignment
- You received an email and want help understanding it
- You need to ask for an extension or clarification
- You want to draft a professional reply
- You're unsure about the right tone or formality

## Basic usage

Draft a new email:
```
/email draft assignment extension request
```

Analyze an email you received:
```
/email analyze
# Then paste the email content
```

Draft a reply:
```
/email reply assignment feedback
```

Or list your previous emails:
```
/email list
```

## What gets created

**Email drafts include**:
- Professional greeting and closing
- Clear subject line
- Purpose statement
- Proper formality level for your course
- Specific details about your situation

**Email analysis includes**:
- Summary of what the sender said
- Key points and action items
- Tone (formal, friendly, urgent, etc.)
- What they're asking you to do
- How you should respond

## Example output

Draft:
```
# Email: Assignment Extension Request

To: Professor Smith (john.smith@university.edu)
Subject: Request for Extension - Assignment 3

Dear Professor Smith,

I am writing to request a brief extension on Assignment 3...
[Full email draft]
```

Analysis:
```
# Email Analysis: Assignment Feedback

From: Professor Smith, received today

Summary: Professor approved your topic and wants to see draft by Friday

Key Points:
- Your thesis is well-focused
- Need more supporting evidence
- Deadline: Friday 5pm

Action Items:
- [ ] Write draft with supporting evidence
- [ ] Submit before Friday 5pm

Tone: Professional and encouraging
```

## Tips

- Drafts are saved for your review before sending
- Analyze emails to understand what's really being asked
- Check the tone - match it in your reply
- Always include specific details (assignment name, date, etc.)
- Save copies for your records

## Related skills

- **office-hour**: Use for face-to-face follow-up after email
- **phone**: For more urgent communication
- **find-communication**: Search your email history

## Professional tips

- Use clear subject lines
- Keep it concise
- Address the recipient professionally
- Ask specific questions if you need help
- Proofread before sending
- Respond promptly to emails from instructors

## File locations

All emails are saved in `communication/`:
- **Drafts**: `YYYY-MM-DD-subject-email-draft.md`
- **Sent copies**: `YYYY-MM-DD-subject-email-sent.md`
- **Analysis**: `YYYY-MM-DD-subject-email-analysis.md`

Search them later with `/find-communication`.
