# Meeting Insights Analyzer

Transform meeting transcripts into actionable communication insights. Identifies patterns in how participants communicate, highlights strengths, and provides concrete suggestions for improvement with timestamped examples.

## Quick Start

```bash
# Provide transcript file (.txt, .md, .vtt, .srt)
# Skill discovers transcripts and analyzes patterns
```

## Supported Formats

| Format | Speaker Detection | Timestamp Detection |
|--------|------------------|---------------------|
| `.txt` | Lines: `Name:` or `[Name]` | `HH:MM:SS`, `MM:SS`, `[HH:MM:SS]` |
| `.md`  | Bold: `**Name**:` or headings | Same as txt |
| `.vtt` | `<v Name>` tags | `HH:MM:SS.mmm --> HH:MM:SS.mmm` |
| `.srt` | Numbered blocks | `HH:MM:SS,mmm --> HH:MM:SS,mmm` |

## Analysis Categories

### 1. Conflict Avoidance
Detect hedging, indirect communication, and subject changes:
- Hedging: "I guess", "maybe", "sort of", "I'm not sure but"
- Softeners: "I don't want to be difficult but"
- Passive voice: "It was decided" vs "I decided"

### 2. Speaking Ratios
Calculate each participant's share:
- Word count and percentage
- Number of turns
- Average turn length
- Longest segment
- Interruption count

### 3. Filler Words
Track verbal crutches:
- um, uh, ah, like, you know, I mean, right?, basically, actually, literally, honestly, so, just
- Count per speaker
- Frequency per minute
- Filler clusters (confidence indicator)

### 4. Active Listening
Identify genuine engagement:
- Referencing previous points
- Paraphrasing: "So what you're saying is"
- Asking clarifying questions
- Acknowledging contributions

### 5. Leadership & Facilitation
Evaluate meeting management:
- Drawing others in: "What do you think, [Name]?"
- Summarizing decisions
- Time management
- Decision-making style
- Handling disagreement

## Output Format

For each finding:
```
### [Pattern Name]

**Finding:** Summary of observation.
**Frequency:** How often it occurred.
**Severity:** Low / Medium / High.

#### Example — [Timestamp]

> **What happened:** Direct quote with context.
> **Why this matters:** Communication impact.
> **Better approach:** Alternative phrasing.
```

## Summary Template

```
## Meeting Analysis Summary

**Transcript:** [filename] | **Duration:** [time] | **Participants:** [count]

### Key Patterns Identified
1. [Pattern] — [one-line summary]
2. [Pattern] — [one-line summary]

### Strengths
- [Positive behavior with example]
- [Positive behavior with example]

### Growth Areas
- [Area]: [actionable recommendation]
- [Area]: [actionable recommendation]

### By the Numbers
| Metric | Value |
|--------|-------|
| Total words | X |
| Speaking ratio | Name: X%, Name: Y% |
| Filler rate | X per minute |
| Active listening signals | X instances |
| Interruptions | X total |
```

## Common Requests

- "Analyze this meeting" — Run all categories
- "How much did each person talk?" — Speaking ratios
- "Am I using too many fillers?" — Filler word analysis
- "How is our team communicating?" — Active listening + conflict avoidance
- "Compare my last 3 meetings" — Trend tracking

## Workflow

1. Discover transcript files via Glob
2. Clarify analysis goals and participant focus
3. Parse timestamps, speakers, dialogue
4. Run analysis categories
5. Pull timestamped quotes as examples
6. Synthesize findings with ranking by impact
7. Offer follow-up: cross-meeting trends, deep dives, practice scripts

## License

Included in Claude Code as part of the Skills Collection.
