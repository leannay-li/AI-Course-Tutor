# find-communication Skill

## What it does

Finds all your communication records including emails, phone calls, and office hour notes. Specialized search for the communication directory.

## When to use it

- You need to find an email you sent or received
- You want to review what you discussed in an office hour
- You're looking for phone call notes
- You need to follow up on something a professor said
- You want to review your correspondence history

## Basic usage

Find communications with a professor:
```
/find-communication professor reply
/find-communication professor smith office hours
```

Or search more broadly:
```
/find-communication
```

## What it finds

- **Emails**: Drafts, sent copies, received emails
- **Office Hours**: Preparation scripts and visit records
- **Phone Calls**: Scripts and call records
- **Contact names**: Search by professor/TA name
- **Dates**: "Recent", "last week", "March"

## Search examples

```
/find-communication grade appeal
→ Finds emails/calls about grade appeal

/find-communication office hour march
→ Finds office hour visits from March

/find-communication professor smith
→ Finds all communications with Professor Smith

/find-communication recent
→ Finds your most recent communications
```

## Tips

- Use professor names for quick searching
- Dates work ("march", "last week", "recent")
- Type of communication shows in results (email, phone, office hour)
- Files show when they were last modified

## Related skills

- **find**: Global search for all content
- **email**: Draft or reply to emails
- **phone**: Prepare phone calls or record them
- **office-hour**: Prepare for or record office hours

## Output format

Results show communication type and date:
```
[1] 📧 communication/2026-05-01-grade-appeal-email-draft.md
    └─ Email draft, modified 2026-05-01

[2] 📞 communication/2026-04-28-grade-discussion-phone-call.md
    └─ Phone call record, modified 2026-04-28

[3] 🏫 communication/2026-04-20-midterm-office-hour.md
    └─ Office hour record, modified 2026-04-20
```

## File types shown

- `📧` Emails (draft, sent, analysis)
- `📞` Phone calls (scripts, records)
- `🏫` Office hours (scripts, records)
- `📝` General communication notes

## Finding specific conversations

Search by:
- **Topic**: "grade appeal", "assignment help", "extension request"
- **Contact**: "professor smith", "TA chen", "classmate"
- **Date**: "march", "last week", "recent"
- **Type**: "email", "phone", "office hour"
