---
name: meeting-insights
description: >-
  This skill should be used when the user asks to "analyze meeting transcripts",
  "review my communication patterns", "meeting insights", "analyze my speaking habits",
  "分析會議紀錄", "會議分析", "溝通模式分析", mentions meeting analysis, or discusses
  communication improvement, speaking ratios, conflict avoidance patterns, or meeting facilitation feedback.
version: 0.2.0
tools: Read, Glob, Grep, sandbox_execute
---

# Meeting Insights Analyzer

Transform meeting transcripts into actionable communication insights. Identifies patterns in how participants communicate, highlights strengths, and provides concrete suggestions for improvement with timestamped examples.

## Agent Delegation

Delegate transcript analysis sub-tasks to the `researcher` agent when processing multiple transcripts or running parallel category analyses to avoid loading all transcript content into main context at once.

```
Main context (goal clarification + synthesis + output formatting)
  └─ Task(subagent_type: researcher, prompt: "Analyze the transcript at {file_path} for speaker {name}. Focus on: conflict avoidance patterns and filler word frequency. Return ONLY a bullet-point summary with timestamped examples.")
  └─ Task(subagent_type: researcher, prompt: "Calculate speaking ratios for all participants in transcript at {file_path}. Return ONLY a table: speaker, word count, turn count, avg turn length.")
```

## Workflow

1. **Discover data** -- Use Glob to find transcript files in the user's specified directory or current working directory. Supported formats: `.txt`, `.md`, `.vtt`, `.srt`. For `.docx` files, ask the user to export as `.txt` or `.md` first (the Read tool cannot parse OOXML binary format).
2. **Clarify goals** -- Ask which participant(s) to focus on and what aspects matter most (general review, conflict patterns, speaking balance, filler words, leadership style). If the user does not specify, analyze all participants with a general review.
3. **Analyze patterns** -- Parse timestamps, speaker labels, and dialogue. Run each analysis category below.
   - **Preferred (Sandbox)**: Use `sandbox_execute` to batch-parse all transcripts in one call — compute speaking ratios, filler word counts, turn statistics, and interruption detection. Returns structured metrics (~300 tokens) instead of loading full transcript text into context. The LLM then focuses on interpreting patterns and generating actionable insights.
   - **Fallback**: Read each transcript with the Read tool and analyze sequentially.
4. **Provide examples** -- Pull specific timestamped quotes that illustrate each finding. Always include context (what was said before and after).
5. **Synthesize** -- Combine findings into the output format described below. Rank patterns by impact.
6. **Follow-up** -- Offer to compare across multiple meetings for trend tracking, drill into a specific category, or generate a practice script for improvement areas.

## Transcript Parsing

| Format | Speaker detection | Timestamp detection |
|--------|------------------|---------------------|
| `.txt` | Lines starting with `Name:` or `[Name]` | `HH:MM:SS`, `MM:SS`, or `[HH:MM:SS]` |
| `.md`  | Bold names `**Name**:` or heading-based sections | Same as txt |
| `.vtt` | `<v Name>` tags or lines before `-->` | `HH:MM:SS.mmm --> HH:MM:SS.mmm` |
| `.srt` | Numbered blocks; speaker in text line | `HH:MM:SS,mmm --> HH:MM:SS,mmm` |
| `.docx`| Not directly supported -- ask user to export as `.txt` or `.md` first | N/A |

When speaker labels are absent, ask the user to identify speakers or label them Speaker A, B, C.

## Analysis Categories

### 1. Conflict Avoidance

Detect hedging language, indirect communication, and subject changes that signal discomfort with disagreement.

**Indicators:**
- Hedging: "I guess", "maybe", "sort of", "kind of", "I'm not sure but"
- Softeners before disagreement: "I don't want to be difficult but", "This is probably a dumb question"
- Subject changes immediately after tension
- Agreement without engagement: "Sure, that works" with no follow-up
- Passive voice to avoid ownership: "It was decided" vs "I decided"

### 2. Speaking Ratios

Calculate each participant's share of the conversation.

**Metrics:**
- Word count and percentage of total
- Number of turns (speaking segments)
- Average turn length (words per turn)
- Longest uninterrupted segment
- Interruption count (where one speaker's timestamp overlaps another's or cuts in mid-sentence)

### 3. Filler Words

Track verbal crutches that reduce clarity.

**Words to detect:** um, uh, ah, like (non-comparative), you know, I mean, right?, basically, actually, literally, honestly, so (sentence-starter), just

**Metrics:**
- Total count per speaker
- Frequency per minute (if timestamps available)
- Most common filler per speaker
- Clusters (3+ fillers in a single turn indicate low confidence or uncertainty)

### 4. Active Listening

Identify signs that participants are genuinely engaging with each other's ideas.

**Positive indicators:**
- Referencing another's point: "Building on what [Name] said"
- Paraphrasing: "So what you're saying is"
- Asking clarifying questions about a previous statement
- Acknowledging contributions: "That's a good point", "I agree with [Name] because"

**Negative indicators:**
- Ignoring a contribution and pivoting to unrelated topic
- Repeating own point without addressing responses
- Asking a question that was already answered

### 5. Leadership and Facilitation

Evaluate meeting management and inclusive behaviors.

**Indicators:**
- Drawing others in: "What do you think, [Name]?"
- Summarizing decisions and next steps
- Time management: keeping discussion on track
- Decision-making style: consensus, directive, or deferred
- Handling disagreement: mediating, siding, or avoiding

## Output Format

For each significant finding, use this structure:

```
### [Pattern Name]

**Finding:** One-sentence summary of what was observed.
**Frequency:** How often it occurred (count, percentage, or rate).
**Severity:** Low / Medium / High (based on impact on communication effectiveness).

#### Example 1 — [Timestamp]

> **What happened:** Direct quote with surrounding context.
>
> **Why this matters:** Explanation of the communication impact.
>
> **Better approach:** Concrete alternative phrasing or behavior.
```

## Summary Template

After all findings, provide a summary block:

```
## Meeting Analysis Summary

**Transcript:** [filename] | **Duration:** [if available] | **Participants:** [count]

### Key Patterns Identified
1. [Pattern] — [one-line summary]
2. [Pattern] — [one-line summary]
3. [Pattern] — [one-line summary]

### Strengths
- [Specific positive behavior with example]
- [Specific positive behavior with example]

### Growth Areas
- [Area]: [specific, actionable recommendation]
- [Area]: [specific, actionable recommendation]

### By the Numbers
| Metric | Value |
|--------|-------|
| Total words | X |
| Speaking ratio | Name: X%, Name: Y% |
| Filler word rate | X per minute |
| Active listening signals | X instances |
| Interruptions | X total |
```

## Trend Tracking (Multi-Meeting)

When the user provides multiple transcripts, compare metrics across sessions:
- Speaking ratio changes over time
- Filler word frequency trend
- Active listening improvement or regression
- Recurring conflict avoidance patterns

Present trends as a before/after comparison or a simple table across meeting dates.

## Common Analysis Requests

- "Analyze this meeting transcript" -- Run all five categories, provide full report.
- "How much did each person talk?" -- Focus on speaking ratios.
- "Am I using too many filler words?" -- Focus on filler word analysis for specified speaker.
- "How is our team's communication?" -- Emphasize active listening and conflict avoidance.
- "Is [Name] dominating meetings?" -- Speaking ratios + interruption analysis.
- "How can I be more direct?" -- Conflict avoidance + hedging language deep dive.
- "Compare my last 3 meetings" -- Trend tracking across multiple transcripts.
- "Review my facilitation style" -- Leadership and facilitation category.

## Sandbox Optimization

Workflow Steps 1 (Discover) and 3 (Analyze) benefit from sandbox execution:

- **Step 1**: Batch-discover transcript files via `os.walk` + format detection, returning file list with metadata (size, format, estimated duration) in one call.
- **Step 3**: Batch-parse transcripts — compute word counts per speaker, filler word frequency, turn counts, interruption detection, and hedging language counts. Returns structured statistics (~300 tokens) instead of raw transcript text (~5,000+ tokens per file).

Principle: **Transcript parsing + statistics → sandbox; pattern interpretation + recommendations → LLM.**

## Continuous Improvement

This skill evolves with each use. After every invocation:

1. **Reflect** — Identify what worked, what caused friction, and any unexpected issues
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```

Accumulated lessons signal when to run `/skill-optimizer` for a deeper structural review.
