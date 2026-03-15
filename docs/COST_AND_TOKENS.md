# Cost & Token Economics

## The Fundamental Tradeoff

Cross-agent review costs more tokens than single-agent work. The question is
whether the improved output quality justifies the cost. The answer depends on
the **consequence of being wrong**.

## What Costs Tokens

### Expensive Tasks (High Input + High Reasoning)
- Repository onboarding and broad codebase exploration
- Ambiguous requirements analysis
- Architecture comparison and tradeoff writing
- Multi-round review and convergence
- Large diff review with test/log output

### Cheap Tasks (Narrow Scope + Clear Spec)
- Localized bug fixes
- Narrow refactors with clear patterns
- Adding tests to a known file
- Mechanical implementation from a strong plan
- Code formatting and style fixes

### Key Insight
> The biggest token burners are not raw code generation. They are understanding,
> deciding, and comparing. Implementation is cheap; judgment is expensive.

## Cost Model (March 2026 Pricing)

### Per-Model Pricing (per million tokens)

| Model | Input | Output | Notes |
|-------|-------|--------|-------|
| Claude Opus 4 | $15 | $75 | Deepest reasoning |
| Claude Sonnet 4 | $3 | $15 | Best balance for Cross-Talk |
| GPT-4o | $2.50 | $10 | Good general purpose |
| Codex (via API) | Varies | Varies | Optimized for code tasks |
| Gemini 2.5 Pro | $1.25-$10 | $2.50-$10 | Tiered by context usage |

*Pricing changes frequently. Verify current rates before budgeting.*

### Typical Cross-Talk Session Costs

**Standard 4-Phase Protocol (Architecture Decision)**
| Phase | Est. Tokens (in+out) | Model | Est. Cost |
|-------|---------------------|-------|-----------|
| Phase 1a: Agent A generation | ~80K in + 15K out | Claude Sonnet | ~$0.47 |
| Phase 1b: Agent B generation | ~80K in + 15K out | Codex/GPT-4o | ~$0.35 |
| Phase 2a: Agent A reviews B | ~60K in + 10K out | Claude Sonnet | ~$0.33 |
| Phase 2b: Agent B reviews A | ~60K in + 10K out | Codex/GPT-4o | ~$0.25 |
| Phase 3: Convergence | ~40K in + 10K out | Claude Sonnet | ~$0.27 |
| **Total** | | | **~$1.67** |

**Lightweight 2-Pass (Simple Decision)**
| Phase | Est. Tokens | Est. Cost |
|-------|------------|-----------|
| Generation | ~60K in + 10K out | ~$0.33 |
| Review | ~40K in + 8K out | ~$0.24 |
| **Total** | | **~$0.57** |

**Deep 3-Round (Critical Decision)**
| Phase | Est. Tokens | Est. Cost |
|-------|------------|-----------|
| Full protocol + extra rounds | ~400K total | ~$3-5 |

### Comparison: Cross-Talk vs. Alternatives

| Approach | Cost | Quality | Time |
|----------|------|---------|------|
| Single agent, one pass | $0.30-0.50 | Good | 2-5 min |
| Single agent, self-review | $0.60-1.00 | Better | 5-10 min |
| Cross-Talk standard | $1.50-2.50 | Best | 15-30 min |
| Human senior engineer (4hrs) | $200-400 | Best | 4 hours |

Cross-Talk standard protocol achieves comparable quality to human senior review
at <1% of the cost and <10% of the time.

## Cost Optimization Strategies

### 1. Spend Tokens Once on a Strong Shared Plan
The most expensive token spend is context exploration and ambiguity resolution.
Do this once, produce a strong artifact, and every subsequent agent starts from
a clear foundation instead of rediscovering context.

### 2. Keep Implementation Tasks Narrow and File-Scoped
After convergence, split implementation into small, focused tasks. Each task
needs minimal context (just the relevant section of the plan + the target files).
This dramatically reduces input tokens.

### 3. Use a Reviewer Agent Only on Risky Deltas
Don't cross-review everything. Review architecture decisions, safety-sensitive
changes, and novel approaches. Skip review for mechanical implementations,
style changes, and well-understood patterns.

### 4. Archive Decisions in Docs
Future agents should not have to rediscover what was already decided. Every
Cross-Talk session should produce durable artifacts that become part of the
project's institutional memory. This is the highest-ROI token investment you
can make.

### 5. Choose the Right Model for the Right Phase
- **Reasoning-heavy phases** (analysis, review, convergence): Claude Sonnet or Opus
- **Implementation phases** (code generation, tests): Codex or lighter models
- **Simple verification** (does this compile, do tests pass): cheapest available model

### 6. Use the "Second Opinion" Threshold
Before starting a Cross-Talk session, ask: "Would I pay a senior engineer for
a second opinion on this?" If yes, the ~$2 Cross-Talk cost is justified.
If no, use a single agent.

## Token Efficiency by Agent

Observed in practice (Mozartino case study):

| Task Type | Claude Tokens | Codex Tokens | Ratio |
|-----------|--------------|--------------|-------|
| Architecture analysis | ~95K | ~80K | 1.2x |
| Implementation planning | ~130K | ~90K | 1.4x |
| Code generation | ~60K | ~15K | 4x |
| Review | ~70K | ~50K | 1.4x |

Claude consistently uses more tokens for the same output, especially for code
generation. For reasoning-heavy tasks, the gap narrows. For implementation,
Codex is significantly more efficient.

## Break-Even Analysis

Cross-Talk breaks even (vs. single-agent + fixing mistakes later) when:

- **Bug cost > ~$5**: If a missed issue would cost more than ~$5 of engineer time
  to fix, the cross-review was worth it.
- **Trust cost is high**: Products where user trust is the primary value proposition
  should always use cross-review for changes that affect user-facing behavior.
- **Rework risk > 20%**: If there's a >20% chance a single-agent approach would
  need significant rework, cross-review is cheaper upfront.

For most non-trivial engineering decisions, cross-review is cheaper than the
alternative.
