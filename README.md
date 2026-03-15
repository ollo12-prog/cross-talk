# Cross-Talk

A methodology for structured cross-agent review — using multiple AI agents from
different model families to produce better outcomes than any single agent alone.

## What Is This?

Cross-Talk is a protocol for:
1. Giving the same problem to two or more AI agents independently
2. Having each agent review the other's work
3. Converging on a final result that captures the best of both

It works because different models have different blind spots, and the review step
catches things that generation misses.

## Quick Start

1. Read `docs/MANIFESTO.md` — understand *why* this works
2. Read `docs/METHODOLOGY.md` — learn the step-by-step protocol
3. Read `docs/PATTERNS.md` — learn what to do (and not do)
4. Browse `docs/examples/` — see it applied to a real project

## When to Use It

**Use Cross-Talk when:** you'd want a second opinion from a senior engineer.
Architecture decisions, risky changes, ambiguous requirements, safety-sensitive
modifications.

**Don't use Cross-Talk when:** the change is mechanical, well-understood, and
low-risk. Typo fixes, style changes, adding a log line.

## Project Structure

```
CLAUDE.md                   # Agent instructions for working on this project
README.md                   # You are here
docs/
  MANIFESTO.md              # Core principles — why cross-agent review works
  METHODOLOGY.md            # The step-by-step protocol with templates
  AGENT_PROFILES.md         # Agent strengths and specialization guidance
  TOOLING_LANDSCAPE.md      # Current tools and ecosystem (dated, update regularly)
  COST_AND_TOKENS.md        # Token economics and cost optimization
  PATTERNS.md               # Patterns that work, anti-patterns to avoid
  examples/
    mozartino-*.md           # Real-world case studies
  research/                  # Raw research and landscape notes
```

## The Five Principles

1. **Diverge Before You Converge** — independent analysis first, always
2. **Frame Tasks, Not Agents** — task clarity matters more than model choice
3. **Review the Disagreements** — agreements validate, disagreements illuminate
4. **Artifacts Over Chat** — produce durable documents, not conversation
5. **Know When Not to Use It** — not every change needs a second opinion

## Status

Early-stage methodology project. Born from real multi-agent work on a production
application. Contributions, case studies, and tooling experiments welcome.

## Origin

Developed during the Mozartino project (2026), where Claude and Codex were used
in a structured cross-review workflow to analyze transcription quality gaps.
The process caught a constitutionally-violating filter that would have silently
deleted real musical notes. Total cost of the review: ~$2-3. Cost of the bug
it prevented: user trust.
