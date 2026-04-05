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

## Failure Modes and Anti-Patterns

Cross-Talk is useful, but it is not self-validating. These are the most common
ways it can go wrong:

### 1. Correlated Error from Shared Bad Context

If both agents are given the same flawed premise, stale architecture document,
or biased framing, they may independently converge on the same wrong answer.
Agreement is not proof of correctness.

Mitigation:
- Include source-of-truth documents, not just summaries
- Ask at least one reviewer to challenge assumptions explicitly
- Prefer validation criteria tied to code, tests, or user-visible behavior

### 2. Human Steering Bias

If the human subtly nudges one agent toward a preferred answer, the process stops
being independent review and becomes prompt-shaped confirmation.

Mitigation:
- Keep Phase 1 prompts symmetrical
- Avoid hints like "the other model missed X"
- Use a fixed artifact contract before either agent starts

### 3. Anchoring During Convergence

The convergence phase can collapse too early around whichever draft is more
confidently written, more detailed, or simply arrives first.

Mitigation:
- Compare disagreements explicitly before merging
- Require the convergence doc to explain why one view was adopted
- Treat "better argued" and "more correct" as different things

### 4. Review Loop Bloat

More rounds do not always produce more truth. They can also produce repetition,
false confidence, and unnecessary token spend.

Mitigation:
- Stop when disagreement has narrowed to a small set of real decisions
- Use deeper rounds only for high-stakes or high-ambiguity work
- Prefer a human decision when the remaining disagreement is fundamentally about product tradeoffs

### 5. Artifact Drift

If old review docs remain visible but no longer reflect the current decision,
future agents may pick up stale context and restart already-resolved debates.

Mitigation:
- Promote one active source-of-truth document after convergence
- Archive or clearly label intermediate artifacts
- Update project state docs to point at the active decision

### 6. False Precision

Cross-Talk outputs can look rigorous even when they are based on one example,
light evidence, or local intuition. Nice tables are not validation.

Mitigation:
- Mark clearly what is observed, inferred, or hypothesized
- Separate implementation-ready decisions from future research ideas
- Prefer phrases like "in this case" or "based on this workflow" when broad evidence is limited

### 7. Overuse

Not every task benefits from cross-agent review. Overusing it slows momentum and
burns tokens on work that was already low-risk.

Mitigation:
- Use the second-opinion threshold
- Skip Cross-Talk for mechanical changes
- Reserve it for judgment-heavy or trust-sensitive work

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
