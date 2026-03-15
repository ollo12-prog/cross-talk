# Case Study: Mozartino PR 2 — Implementer/Reviewer File-Based Handoff

## Context

**Project:** Mozartino — vocal-to-notation app with constitutional guarantees
(raw notes never modified, every transformation reversible).

**PR 2:** Phantom note filtering + expanded fragment merging. Highest constitutional
risk PR in the v2 pipeline — it removes notes from and merges notes in the cleaned
layer. Claude implemented, Codex reviewed.

**What's different from Case Study 1:** This is not a parallel-generation review.
It's an implementer/reviewer workflow where one agent writes code and another
reviews it. The methodology variation is "Lightweight (2-Pass)" from METHODOLOGY.md.

## How It Went

### Round 1: Implementation + Review Request

Claude implemented the PR (phantom filtering with multi-factor scoring, tempo-aware
fragment merging, re-attack guard, 12 new tests, 86 total passing).

Created `docs/tasks/pr2-request.md` with:
- Commit reference and diff command
- Files changed table
- Review checklist (constitutional safety, spec compliance, tests)
- Verification commands

### Round 2: Review Results (Process Gap)

Codex reviewed the PR but **put findings in chat** instead of a file. Claude
couldn't see the findings in the next session — chat is ephemeral.

**Process fix:** Established file-based protocol. Codex re-submitted findings as
`docs/tasks/pr2-results.md`.

### Round 3: Resolution + Re-Review

Claude read the results file, addressed both findings, appended a `## Resolutions`
section to the same file with what was changed and which tests were added.

Codex re-read the file, re-ran verification, appended `## Re-Review` section
with updated verdict: **approve**.

Both task files deleted after approval.

## What Cross-Review Caught

### Finding 1: Constitutional — Octave Leap False Positive

The harmonic overlap check used start-time proximity (`abs(start - start) <= 0.1s`)
to detect phantom harmonics. This caught real octave leaps too — a C5 starting
10ms after C4 ends would be filtered as an artifact.

**Severity:** Constitutional. The system was silently hiding real notes.

**Fix:** Changed to require actual temporal overlap (`note.start < other.end AND
other.start < note.end`). Sequential octave leaps no longer trigger the filter.

**Would a single agent have caught this?** Unlikely in the same session. The
implementer's tests all used overlapping notes (which is the correct phantom
scenario). The blind spot was the boundary case where notes are close but
sequential. The reviewer tested a different scenario.

### Finding 2: Spec Gap — No Per-Note Diagnostic Trail

PR 1 established transformation diagnostics (per-note `transformations` field).
PR 2's phantom filter dropped notes entirely but only recorded an aggregate count
in an observation. No way for the musician to see which specific notes were
filtered and why.

**Severity:** Spec gap. Not a constitutional violation, but breaks the auditability
pattern established in PR 1.

**Fix:** Added `filtered_note_indices: list[int]` to `TranscriptionResult` —
records which raw note indices were removed from cleaned output.

## The Process Fix Was the Biggest Learning

The constitutional catch was valuable (~$2 in tokens to find a real bug). But
the bigger insight was that **chat-based review doesn't work** for multi-agent
workflows. When Codex put findings in chat:

1. Claude's next session couldn't see them
2. The human had to manually relay the findings
3. The human became the bottleneck and single point of failure

Switching to file-based handoff (Pattern 8 in PATTERNS.md) solved this
immediately. The repo became the communication channel. Any agent, any session,
any tool can pick up and continue.

## Metrics

| Metric | Value |
|--------|-------|
| Implementation cost | ~$1.50 (Claude) |
| Review cost | ~$0.50 (Codex) |
| Resolution + re-review cost | ~$1.00 (both) |
| Total | ~$3.00 |
| Constitutional catches | 1 (octave leap false positive) |
| Spec gap catches | 1 (missing diagnostic trail) |
| Process improvements | 1 (file-based handoff protocol) |
| Tests before | 84 |
| Tests after | 86 |

## Methodology Variation Used

**Lightweight (2-Pass)** with file-based handoff:

```
Claude: Implement + create request file
  → Codex: Review + create results file
    → Claude: Fix + append resolutions
      → Codex: Re-verify + approve
        → Delete both files
```

This is more operational than the standard 4-phase protocol. It suits
implementation review (one agent's code, another's eyes) better than the
parallel-generation approach used in Case Study 1.
