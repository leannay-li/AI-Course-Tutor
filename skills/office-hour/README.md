# office-hour Skill

## What it does

Helps you prepare for and document office hour visits. Creates a preparation script with questions and topics, then records what you learned.

## When to use it

- Before visiting professor/TA office hours to prepare
- After an office visit to document what was discussed
- When you have questions and want to organize them
- To track advice and clarifications from instructors

## Basic usage

Prepare for a visit:
```
/office-hour script debugging my assignment
```

Record what happened:
```
/office-hour record debugging discussion
```

Or see your past visits:
```
/office-hour list
```

## Preparation script includes

- List of topics/questions to ask
- Context about your assignment or confusion
- Prioritized questions (in case time runs out)
- Code snippets or examples to show (if relevant)
- What you want to get from the visit

## Visit record includes

- **What was discussed** - Summary of conversation
- **Key insights** - Advice or clarifications received
- **Action items** - What you need to do
- **Unanswered questions** - Topics to follow up on
- **Next steps** - Whether you need to return or send email

## Output format

Preparation script example:
```
# Office Hour: Debugging Assignment 3

Topic: Issues with code functionality
Date planned: 2026-05-05
With: Professor Smith

Questions (prioritized):
1. Why is my binary search returning wrong index?
2. How do I handle edge cases?
3. Should I refactor the code structure?

Code to show: [snippet]
...
```

Visit record example:
```
# Office Hour: Debugging Discussion

Date: 2026-05-05, 2:00 PM
With: Professor Smith (Office 302)

Topics Discussed:
- Binary search bug was off-by-one error
- Use test cases for edge cases
- Current structure is fine

Action Items:
- [ ] Fix off-by-one in binary search
- [ ] Add 5 test cases for edge cases
- [ ] Resubmit by Friday
```

## Related skills

- **email**: Send follow-up emails after office hours
- **phone**: Prepare phone calls if you need to reach professor
- **find-communication**: Find your previous office hour notes
- **study**: Prepare for office hours by studying first

## Tips

- Prepare a script before visiting - shows respect for their time
- Prioritize questions in case they run short on time
- Record notes immediately after - memory fades quickly
- Save action items so you remember follow-ups
- Come back to review advice when working on assignments

## Files saved

- **Preparation**: `communication/YYYY-MM-DD-subject-office-hour-script.md`
- **Record**: `communication/YYYY-MM-DD-subject-office-hour.md`

All files are organized and searchable with `/find-communication`.
