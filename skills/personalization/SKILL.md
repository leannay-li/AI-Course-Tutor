---
name: personalization
description: Customize learning preferences and adapt study materials. Track learning style, pace, goals, and content preferences to tailor the learning experience.
argument-hint: "[setting-name] or [question]"
---

# Personalization Settings

Customize your learning experience by setting preferences and tracking your learning profile.

## Usage

```
/personalization                    - Show current preferences
/personalization learning-style     - Set preferred learning style
/personalization pace               - Set study pace
/personalization goals              - Define learning goals
/personalization preferences        - Review all settings
```

## Learning Profile Components

### 1. Learning Style

Available styles:
- **Visual**: Prefer diagrams, charts, visual explanations
- **Auditory**: Prefer spoken explanations, discussions
- **Reading/Writing**: Prefer reading and taking notes
- **Kinesthetic**: Prefer hands-on practice and examples

Usage:
```
/personalization learning-style visual
```

### 2. Study Pace

Options:
- **Slow**: Take time to understand deeply, fewer topics per session
- **Moderate**: Balanced pace, typical study session
- **Fast**: Quick learning, more topics covered, less repetition

Usage:
```
/personalization pace moderate
```

### 3. Content Preferences

Configure preferences for:
- **Explanation depth**: Detailed theory vs. practical focus
- **Example type**: Math problems, code examples, real-world case studies
- **Difficulty level**: Beginner, intermediate, advanced
- **Language**: Primary language and optional second language

Usage:
```
/personalization difficulty advanced
/personalization examples code
```

### 4. Learning Goals

Set personal objectives:
- Grade target (A/B/C)
- Mastery areas (topics to focus on)
- Skill development goals
- Time availability per week

Usage:
```
/personalization goals mastery data-structures
/personalization time 5-hours-per-week
```

### 5. Study Preferences

Additional settings:
- **Session length**: Short (15min), Medium (30min), Long (60min+)
- **Quiz frequency**: After each topic, after chapter, custom
- **Note-taking style**: Summary style, detailed, Cornell method
- **Break frequency**: Study interval settings

## Profile Storage

Preferences are saved in `CLAUDE.md` under `[personalization]` section:

```markdown
## User Preferences

**Learning Style**: visual
**Study Pace**: moderate
**Content Difficulty**: intermediate
**Primary Language**: English
**Secondary Language**: 中文
```

## Using Preferences Across Skills

Once set, personalization preferences automatically influence:

- **study**: Adapts explanations to your learning style
- **study-example**: Generates examples matching your preference
- **study-quiz**: Creates quizzes at your preferred difficulty level
- **email**: Adapts communication formality to your style

## Resetting Preferences

To reset to defaults:
```
/personalization reset
```

To update a single preference:
```
/personalization pace slow
```

## Viewing Your Profile

Display current profile:
```
/personalization show
/personalization profile
```

Output format:
```
================================================================================
                         📊 Your Learning Profile
================================================================================

Learning Style:      Visual learner
Study Pace:         Moderate (25-30 min sessions)
Content Difficulty: Intermediate
Preferred Examples: Code examples
Quiz Frequency:     After each topic
Session Length:     30 minutes

Last Updated: 2026-05-01
================================================================================
```

## Notes

- Personalization settings are optional - all skills work without them
- Settings adapt over time as you provide feedback
- You can always override preferences for specific sessions
- Preferences are per-course (stored in CLAUDE.md for current course)
