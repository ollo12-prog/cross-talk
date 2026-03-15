# Cross-Talk Methodology

The step-by-step protocol for running cross-agent review.

## Prerequisites

Before starting, you need:
1. **Two or more AI agents** from different model families (e.g., Claude + Codex).
2. **Shared context documents** — project docs, architecture decisions, design principles,
   any "constitution" or non-negotiable rules. Both agents must have access to the same
   reference material.
3. **A specific question or task** — narrow enough that both agents can produce a
   concrete artifact (not "make the code better" but "analyze these 6 gaps and propose
   fixes classified as safe-by-default vs. editorial").
4. **An artifact contract** — what format should the output take? Markdown doc with
   specific sections? A numbered list? A table? Define this upfront so outputs are
   comparable.

## The Protocol

### Phase 1: Independent Generation (Parallel)

```
Human → Agent A: [shared context] + [task] + [artifact contract]
Human → Agent B: [shared context] + [task] + [artifact contract]
```

**Rules:**
- Both agents receive identical source material.
- Neither agent sees the other's output.
- Both produce a structured document as output.
- The human does NOT inject opinions or hints into either prompt.

**Output:** Two independent analysis documents.

### Phase 2: Cross-Review (Sequential)

```
Human → Agent A: "Review Agent B's document. Where do you agree? Disagree? What did they catch that you missed?"
Human → Agent B: "Review Agent A's document. Where do you agree? Disagree? What did they catch that you missed?"
```

**Rules:**
- Each agent sees only the other's output (not the other's review).
- The review should be structured: agreements, disagreements, new insights.
- Agents should explicitly flag items where they changed their mind.

**Output:** Two review documents with explicit convergence/divergence mapping.

### Phase 3: Convergence (Either Agent or Human)

```
Human → Agent A or B: "Produce a final converged document incorporating the best of both analyses."
```

Or the human synthesizes manually.

**Rules:**
- Disagreements must be explicitly resolved, not papered over.
- The converged document should note which agent originated each idea.
- Any remaining open questions are flagged as "needs human decision."

**Output:** One final converged document.

### Phase 4: Implementation Planning (Optional)

If the review was for a technical change:
```
Human → Either Agent: "Convert the converged analysis into an implementation plan with: file changes, test criteria, PR structure, validation approach."
```

**Output:** Actionable implementation plan ready for execution.

## Variations

### Lightweight (2-Pass)
Skip Phase 2's second review. One agent generates, one reviews, human converges.
Good for: simpler decisions, time-constrained situations.

```
Agent A: Generate → Agent B: Review → Human: Decide
```

### Deep (3+ Rounds)
Multiple review rounds until convergence. Each round narrows the disagreement space.
Good for: architectural decisions, safety-critical changes.

```
A: Generate → B: Review → A: Respond → B: Final review → Human: Converge
```

### Specialized Roles
Assign agents based on task type (see AGENT_PROFILES.md for guidance).
Good for: teams with established workflows.

```
Agent A (Architect): Design → Agent B (Implementer): Feasibility review → Converge
```

### Fan-Out Implementation
After convergence, split implementation across agents for parallel execution.
Good for: large changes with independent work items.

```
Converged plan → Agent A: PR 1-3 → Agent B: PR 4-5 → Cross-review PRs
```

## Artifact Contract Templates

### Analysis Document
```markdown
# [Topic] Analysis — [Agent Name]
## Context
[What was analyzed and why]
## Findings
[Numbered list of findings with classification]
## Recommendations
[Numbered list with implementation direction]
## Constitutional/Safety Review
[How recommendations align with project principles]
## Open Questions
[Things that need human decision]
```

### Review Document
```markdown
# Cross-Review of [Other Agent]'s Analysis — [Agent Name]
## Agreements
[Items where both agents converge]
## Disagreements
[Items where this agent disagrees, with reasoning]
## Missed by Me
[Items the other agent caught that this agent did not]
## Missed by Them
[Items this agent caught that the other did not]
## Revised Recommendations
[Updated list incorporating review insights]
```

### Convergence Document
```markdown
# Converged Analysis — [Topic]
## Shared Conclusions
[Items both agents agreed on]
## Resolved Disagreements
[Items where one agent's view was adopted, with reasoning]
## Implementation Plan
[Ordered list of changes]
## Open Decisions
[Items requiring human judgment]
## Validation Criteria
[How to verify the changes worked]
```

## When to Use Each Variation

| Situation | Variation | Why |
|-----------|-----------|-----|
| Architecture decision | Deep (3+ rounds) | High impact, worth extra tokens |
| Feature implementation plan | Standard (4-phase) | Good balance of rigor and cost |
| Bug fix analysis | Lightweight (2-pass) | Usually one clear answer |
| Safety/compliance review | Deep (3+ rounds) | Can't afford blind spots |
| Routine refactor | Don't use Cross-Talk | Single agent is sufficient |
| Small bug fix | Don't use Cross-Talk | Overkill |
| Code style/formatting | Don't use Cross-Talk | No meaningful divergence possible |

## The "Second Opinion" Threshold

Use Cross-Talk when the answer to this question is yes:

> "Would I want a second opinion from a senior engineer before shipping this?"

If the change is mechanical, well-understood, and low-risk — skip it.
If the change involves judgment, tradeoffs, or could break trust — use it.
