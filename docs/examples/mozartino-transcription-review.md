# Case Study: Mozartino Transcription Pipeline Review

## Context

**Project:** Mozartino — a vocal-to-notation app that converts sung melodies into
structured musical notation with AI-powered analysis.

**Core principle:** The Product Constitution guarantees that AI serves the musician's
intent and never substitutes its own. Raw notes are never modified without explicit
musician approval. Every transformation must be reversible.

**The problem:** Mozartino's transcription output for a real song ("Terra Promessa")
was compared against a professional human composer's notation. Six significant gaps
were identified: wrong tempo, wrong key, too many notes, fragmented durations,
missing meter changes, and inconsistent accidentals.

**The question:** Which of these gaps are transcription bugs (safe to fix) and which
are human-composer editorial decisions (future optional features)?

## How Cross-Talk Was Applied

### Phase 1: Independent Generation

Both agents received:
- The MIDI output from Mozartino
- A PDF of the human composer's notation
- The original author's comments (in Ukrainian)
- The Mozartino Product Constitution
- Full codebase access

**Agent A (Claude)** produced: `claude-review-transcription-fixes.md`
- 7 Group 1 items (safe fixes): harmonic filtering, min velocity, tempo correction,
  rhythmic quantization, merge window expansion, key estimation, enharmonic spelling
- 7 Group 2 items (editorial features)

**Agent B (Codex)** produced: `codex-view-cross-agent-evaluation.md`
- 8 Group 1 items: adds confidence-aware guard and transformation diagnostics
  (not in Claude's list)
- ~11 Group 2 items (more granular editorial breakdown)

### Phase 2: Cross-Review

**Claude reviewed Codex's doc:**
- Identified 6 shared items (full agreement)
- Flagged Claude's own min-velocity filter as inferior to Codex's multi-factor approach
- Adopted Codex's anti-overcleaning guard and diagnostics system
- Verdict: "No need for another round — views are convergent"

**Codex reviewed Claude's doc:**
- Agreed on the core fixes
- Strengthened the case for multi-factor filtering over single-metric gates
- Added nuance on pipeline ordering

### Phase 3: Convergence

Both agents produced final convergence documents. The human synthesized into a
final implementation plan.

### Phase 4: Implementation Plan

Final output: `IMPLEMENTATION_PLAN_TRANSCRIPTION_V2.md` with:
- 8 ordered fixes with full implementation details
- Pipeline execution order (10 phases)
- PR grouping (5 PRs)
- Per-fix constitutional safety analysis
- Validation criteria for the original test case

## What Cross-Talk Caught

### The Critical Catch: Velocity Filter

Claude's initial proposal included a minimum-velocity filter (item 1.2) that would
discard notes below a threshold. This seemed reasonable — very quiet notes are
often transcription artifacts.

Codex flagged this as **constitutionally risky**: real pianissimo passages would be
silently deleted. Instead, Codex proposed multi-factor scoring where velocity is
one of several signals (harmonic overlap, confidence, duration, pitch outlier),
and notes are only filtered when the combined evidence score exceeds a threshold.

**Without cross-review:** The blunt filter would have shipped and violated the
Product Constitution's guarantee that the system never reshapes the musician's idea.

**Cost of cross-review:** ~$2-3 in tokens
**Cost of the bug:** User trust (potentially unrecoverable for a music app)

### Two Codex-Originated Ideas Adopted

1. **Transformation diagnostics** — a per-note `transformations` field tracking
   exactly what changed and why. Neither agent would have built this alone, but
   the review process surfaced it as constitutionally important (reversibility
   requires knowing what was done).

2. **Confidence-aware anti-overcleaning** — reducing cleaning strength for
   low-confidence passages. This emerged from Codex's observation that aggressive
   cleaning on uncertain passages violates the "no silent reshaping" principle.

## What Didn't Need Cross-Review

The 6 shared items (tempo fix, key estimation, fragment merging, enharmonic spelling,
quantization, phantom filtering concept) were independently identified by both agents.
Cross-review confirmed but didn't change them. For these items, a single agent would
have been sufficient.

## Metrics

| Metric | Value |
|--------|-------|
| Total token cost (both agents) | ~$2-3 |
| Time (including human orchestration) | ~2 hours |
| Independent agreement items | 6 of 8 |
| Critical catches (cross-review only) | 1 (velocity filter) |
| Adopted ideas from review | 2 (diagnostics, anti-overcleaning) |
| Final plan quality vs. single-agent | Measurably better on constitutional safety |

## Lessons Learned

1. **The constitution was the force multiplier.** Both agents could point to specific
   principles when arguing for or against a change. Without the shared contract,
   the velocity filter disagreement would have been "opinion vs. opinion."

2. **The most valuable output was the disagreement.** The 6 agreements were expected.
   The velocity filter divergence was the insight that justified the entire process.

3. **Artifact trail paid for itself.** The intermediate docs (now archived) made the
   convergence phase a structured comparison rather than a "start over" exercise.

4. **Group 1/Group 2 classification was the right framing.** It forced both agents to
   reason about "is this a bug or a feature?" rather than "what should we build?"
   This prevented scope creep and kept the review focused.

5. **Implementation plan quality was higher.** The final plan included constitutional
   safety analysis, pipeline ordering, and validation criteria that neither agent's
   initial analysis contained. The convergence process synthesized a better artifact
   than either input.
