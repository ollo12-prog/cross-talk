# Patterns & Anti-Patterns

## Patterns That Work

### Pattern 1: The Shared Contract
**What:** Both agents receive the same project documents, constraints, and
non-negotiable principles before any analysis.

**Why it works:** Disagreement stays productive because it's grounded in shared
reference material. Without a shared contract, agents disagree randomly. With one,
they disagree about things that matter.

**Example:** In the Mozartino case, both agents had access to the Product Constitution
(4 principles about faithfulness to musician intent). When one agent proposed a filter
that could delete real notes, the other agent cited the constitution to flag the
violation. The shared contract made the disagreement actionable.

**Implementation:**
- Create a `docs/` folder with project principles, architecture decisions, constraints
- Include this context in every agent prompt
- Reference specific documents when asking for analysis

---

### Pattern 2: Narrow Question, Structured Output
**What:** Give agents a specific question and an explicit artifact format.
Don't ask "what do you think?" — ask "classify these 6 issues as safe-fix vs.
editorial-choice and produce a numbered list with implementation direction."

**Why it works:** Narrow questions produce comparable outputs. Vague questions
produce incomparable outputs. You can't converge if the artifacts don't share
a structure.

**Implementation:**
- Define the artifact contract before starting (see METHODOLOGY.md templates)
- Use numbered lists, tables, or consistent sections
- Ask for classification/categorization, not open-ended opinion

---

### Pattern 3: Draft in One, Review in the Other
**What:** Agent A produces the initial analysis. Agent B reviews Agent A's output
(not the raw problem). This is the core Cross-Talk loop.

**Why it works:** Review activates different capabilities than generation.
An agent reviewing another agent's work engages critically with existing reasoning
rather than defending its own. This catches blind spots that self-review misses.

**Implementation:**
- Phase 1: Agent A generates artifact
- Phase 2: Pass artifact to Agent B with "review this — what's missing, wrong, or risky?"
- Phase 3: Converge based on the review

---

### Pattern 4: Classification Before Implementation
**What:** Before any code changes, classify findings into groups:
1. Things that are clearly bugs/errors (safe to fix)
2. Things that are judgment calls (need human decision)
3. Things that are feature requests (future work)

**Why it works:** It prevents scope creep and ensures that "obviously safe" fixes
don't get bundled with controversial changes. Both agents can agree on the
classification even if they disagree on implementation details.

**Implementation:**
- Require both agents to produce the same classification structure
- Only implement items that both agents classify as "safe to fix"
- Items with disagreed classification need human review

---

### Pattern 5: The Durable Artifact Trail
**What:** Every Cross-Talk phase produces a named markdown file that is committed
to the repo or stored in a known location.

**Why it works:** Future agents (or humans) can reconstruct the reasoning chain
without re-running the analysis. Artifacts are cheaper than tokens.

**Implementation:**
```
docs/
  agent-a-analysis.md          # Phase 1
  agent-b-analysis.md          # Phase 1
  cross-review-agent-a.md      # Phase 2
  cross-review-agent-b.md      # Phase 2
  converged-analysis.md        # Phase 3
  implementation-plan.md       # Phase 4
  archive/                     # After convergence, move intermediates here
```

---

### Pattern 6: The "Changed My Mind" Flag
**What:** During review, agents explicitly flag items where they changed their
position after seeing the other agent's work.

**Why it works:** These items are the highest-value output of the review process.
If an agent changes its mind, that means the cross-review caught a genuine blind spot.
Tracking these builds empirical evidence for the value of the process.

**Implementation:**
- Add a "Revised Positions" section to the review template
- Ask: "After reviewing Agent B's work, which of your original recommendations
  would you change?"

---

### Pattern 7: Optimize for Durable Artifacts
**What:** When making a choice between spending tokens on more review rounds vs.
spending tokens on better documentation, choose documentation.

**Why it works:** Durable artifacts save more money than micromanaging model choice.
A well-documented decision means no future agent needs to rediscover it. A third
review round might catch one more edge case, but a clear document prevents
hundreds of future wasted tokens.

**Implementation:**
- After convergence, invest in the final artifact quality
- Archive intermediates but keep them accessible
- Update project state docs with Cross-Talk conclusions

---

### Pattern 8: File-Based Review Handoff
**What:** When one agent implements and another reviews, exchange findings through
structured markdown files in the repo — not chat messages.

Two files per review cycle:
- `{id}-request.md` — created by implementer: what to review, checklist, verification commands
- `{id}-results.md` — created by reviewer: verdict, findings with severity, verification results

**Why it works:** Chat is ephemeral. If the reviewer puts findings in chat and the
implementer's context resets, the findings are lost. Files survive session boundaries,
tool switches, and model changes. Any agent can pick up and continue.

**Results format:**
```
## Verdict: approve | request changes | flag constitutional concern

## Findings
- **[severity]** file:line — description
  - Suggested fix
```

Severity levels: `constitutional` (blocker), `bug` (blocker), `spec-gap` (should fix),
`nit` (optional).

**Lifecycle:**
1. Implementer commits code, creates `{id}-request.md`
2. Reviewer reads request, runs verification, creates `{id}-results.md`
3. Implementer appends `## Resolutions` section to results file
4. Reviewer appends `## Re-Review` section with updated verdict
5. Both files deleted after final approval

**Observed in:** Mozartino PR 2 — reviewer (Codex) initially put comments in chat,
findings were invisible to implementer (Claude) in next session. Switching to
file-based handoff solved this immediately.

---

### Pattern 9: Parallel Implementation on Shared Files
**What:** Two agents implement separate PRs simultaneously, even when both touch
the same file. Requires conventions to avoid friction without heavy branching overhead.

**Why it works:** Parallelism doubles throughput when changes target different
functions/sections. The file-level overlap is manageable with lightweight rules.

**Key conventions:**
1. **Assign to different functions** — never have two agents modify the same function
   in parallel. Pipeline files organized by phase make this natural.
2. **Test naming for filtering** — PR-specific tests use descriptive names that can be
   selected/excluded with `-k`. PR request files include the exclusion pattern.
3. **Don't touch the other agent's code** — if you see changes from the parallel PR
   in your working tree, leave them alone. Review happens independently.
4. **Accept messy history** — if changes get bundled in the same commit, that's fine.
   Review is per-PR via request/results files, not per-commit.

**When to sequence instead:** If two PRs need to modify the **same function**, make
them sequential. The cost of coordination exceeds the benefit of parallelism.

**Observed friction (Mozartino PR 3+4):**
- Test bleed: PR 3 tests imported PR 3-only code, failing during PR 4 development.
  Solved by `-k` exclusion in PR request file.
- Accidental commit bundling: PR 3 changes in the working tree got committed with PR 4.
  Harmless — both PRs reviewed independently.
- Review noise: reviewers had to separate PR-specific hunks. Solved by PR requests
  noting "review only PR N-relevant hunks."

All issues were low-severity and resolved without manual merge conflict resolution.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Using It for Everything
**What:** Running Cross-Talk for every code change, including trivial fixes.

**Why it fails:** Cross-Talk costs ~$1.50-2.50 per session. Using it for a typo fix
or a log message change wastes money and time without meaningful quality improvement.

**Rule of thumb:** If you wouldn't ask a senior engineer for a second opinion,
don't use Cross-Talk.

---

### Anti-Pattern 2: Same Model, Different Prompt
**What:** Running the "same agent twice with different system prompts" instead of
using genuinely different models.

**Why it fails:** Same model = same blind spots, same training biases, same reasoning
patterns. The value of Cross-Talk comes from model diversity. A Claude reviewing
Claude's work will miss the same things. A Codex reviewing Claude's work will catch
different things.

**Exception:** Using the same model with subagents for parallel *implementation*
is fine — the value there is parallelism, not review quality.

---

### Anti-Pattern 3: Letting Agents See Each Other During Generation
**What:** Agent B can see Agent A's work-in-progress during Phase 1.

**Why it fails:** Anchoring bias. Agent B's analysis will be contaminated by
Agent A's framing. You lose the independent reasoning that makes cross-review valuable.

**Rule:** Phase 1 must be fully independent. No peeking.

---

### Anti-Pattern 4: Converging by Averaging
**What:** Taking the "middle ground" between two agent positions without actually
resolving the disagreement.

**Why it fails:** The value of disagreement is that it highlights real decisions.
Averaging papier-mâchés over the decision without making it. "Agent A says filter
at 40 velocity, Agent B says 60, let's use 50" is not convergence — it's avoidance.

**Instead:** Understand *why* they disagree. Adopt the position with better reasoning,
or flag it as a human decision.

---

### Anti-Pattern 5: Skipping the Artifact Contract
**What:** Asking both agents to "analyze this" without specifying output format.

**Why it fails:** You get two incomparable documents. One produces a bullet list,
the other writes an essay. Convergence becomes a formatting exercise instead of
a reasoning exercise.

**Rule:** Always define the artifact contract before Phase 1.

---

### Anti-Pattern 6: Treating Agent Assignment as a Hard Rule
**What:** Rigidly assigning "Claude always does architecture, Codex always does
implementation" without evaluating per-task.

**Why it fails:** Model capabilities change with updates. Task framing matters more
than model choice. Rigid rules prevent you from discovering when the "wrong" agent
is actually better for a specific task.

**Instead:** Use the agent profiles as a starting heuristic and adjust based on
empirical results. Track which agent performs best on which tasks in your specific
project context.

---

### Anti-Pattern 7: Not Archiving
**What:** Leaving all intermediate review documents in the active docs folder.

**Why it fails:** Future agents (and humans) get confused by superseded analysis.
The intermediate docs served their purpose during convergence but are noise afterward.

**Rule:** After convergence, archive intermediate docs. Keep the final converged
artifact and the implementation plan in the active docs.

---

### Anti-Pattern 8: Review in Chat
**What:** Reviewer communicates findings through conversation instead of durable files.

**Why it fails:** Chat context is session-scoped. When the implementer starts a new
session (or a different agent picks up), the findings are gone. The human becomes
the bottleneck, manually relaying information between agents.

**Instead:** Use Pattern 8 (file-based handoff). The repo is the communication channel.
