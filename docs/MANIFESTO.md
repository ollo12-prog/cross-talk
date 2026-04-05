# Cross-Talk Manifesto

## The Core Insight

A single AI agent analyzing a problem will produce reasonable output. Two agents
from different providers analyzing the same problem, then reviewing each other's work,
will produce output that is more thorough, more balanced, and catches blind spots
that neither would find alone.

This is not about "AI vs AI." It is about **structured divergence followed by
principled convergence** — the same reason human peer review works, applied to agents.

## Why Cross-Agent Review Works

### 1. Independent Reasoning Eliminates Echo Chambers
When you give two different models the same source material and a narrow question,
you get genuinely independent analysis. Each model has different training data,
different reasoning patterns, different blind spots. One agent echoing itself
across multiple passes does not produce this effect — you need actual model diversity.

### 2. Review Is Fundamentally Different From Generation
Asking an agent to generate a solution and asking it to critique an existing solution
activate different capabilities. The review step forces genuine engagement with
someone else's reasoning rather than defending one's own. Agents catch things in
review that they miss in generation — just like human developers.

### 3. Convergence Builds Justified Confidence
When two independent models arrive at the same conclusion, that's strong signal.
When they disagree, that disagreement marks exactly the areas that need more thought.
Both outcomes are valuable. Neither is possible with a single agent.

### 4. Shared Contracts Keep Disagreement Productive
Cross-agent review works best when agents share a common reference frame:
project documentation, architectural decisions, design principles, a constitution.
Without shared contracts, disagreement becomes random. With them, it stays focused
on the things that actually matter.

### 5. Artifact Trails Make Review Cheap and Transferable
When each agent produces a structured document (not just chat output), the review
becomes a concrete comparison task. Markdown files are cheap to create, easy to
diff, and transferable to any future agent or human. The artifact trail is the
institutional memory.

## Five Principles

### I. Diverge Before You Converge
Always get independent analysis before combining. Never let Agent B see Agent A's
output during the initial generation phase. The value comes from genuine independence.

### II. Frame Tasks, Not Agents
The quality of output depends more on task framing than on which model you choose.
A well-framed task given to any capable model beats a vague task given to "the best"
model. Invest in clear prompts, shared context, and explicit artifact contracts.

### III. Review the Disagreements, Not Just the Agreements
Agreements validate. Disagreements illuminate. The places where agents diverge are
where the most interesting engineering decisions live. Don't just celebrate convergence —
investigate divergence.

### IV. Artifacts Over Chat
Every meaningful analysis should produce a document, not just conversation history.
Documents can be reviewed, diffed, archived, and handed to future agents.
Chat is ephemeral. Artifacts are durable.

### V. Know When Not to Use It
Cross-agent review is expensive (in tokens and time) relative to single-agent work.
Use it for architecture decisions, risky changes, ambiguous requirements, and
"is this safe?" questions. Do not use it for every small change. The threshold
is: "Would I want a second opinion from a senior engineer on this?"

## The Cost of Not Doing It

In the Mozartino case study, a single agent proposed a minimum-velocity filter
that would have silently deleted real musical notes (quiet pianissimo passages).
The second agent caught this as a violation of the project's core principles.
Without cross-review, this would have shipped as a "reasonable" optimization
that violated the product's constitutional guarantees.

The cost of the review: ~$2-3 in tokens.
The cost of the bug: user trust, potentially unrecoverable.

## Related Work

Cross-Talk was developed independently from hands-on multi-agent work on a production
project. We later discovered strong alignment with academic research on multi-agent debate:

- **Irving, Christiano & Amodei (2018)** — ["AI Safety via Debate"](https://arxiv.org/abs/1805.00899).
  The foundational paper proposing that debate between AI agents can produce more truthful
  outputs than either agent alone. Theoretical result: debate with optimal play can answer
  any question in PSPACE given polynomial-time judges.

- **Du et al. (2023)** — ["Improving Factuality and Reasoning through Multiagent Debate"](https://arxiv.org/abs/2305.14325)
  (ICML 2024). Multiple LLM instances debating over rounds significantly reduces
  hallucinations and improves reasoning. Limitation: uses the same model, not different
  providers. Cross-Talk's requirement for model diversity goes further.

- **A-HMAD (2025)** — ["Adaptive Heterogeneous Multi-Agent Debate"](https://link.springer.com/article/10.1007/s44443-025-00353-3).
  The most directly relevant study. Heterogeneous models (different architectures) debating
  together produce 30%+ fewer factual errors and reach 92% unanimous agreement. This
  validates Cross-Talk's core thesis: model diversity is not optional — it's the mechanism.

- **ChatEval (2023)** — [Chan, Chen et al.](https://arxiv.org/abs/2308.07201) (ICLR 2024).
  Multi-agent evaluation with diverse roles outperforms single-judge evaluation. Key finding:
  same-role prompts degrade performance. This validates Cross-Talk's anti-pattern: same
  model twice = same blind spots.

- **D3 (2024)** — ["Debate, Deliberate, Decide"](https://arxiv.org/abs/2410.04663).
  Cost-aware adversarial framework with role-specialized agents. Finding: 3-7 agents offer
  the best accuracy-to-cost ratio.

The [Ralph Wiggum Technique](https://github.com/ghuntley/how-to-ralph-wiggum) influenced
Cross-Talk's emphasis on artifact-based persistence — progress lives in files and git
history, not in agent memory or chat context.

The key gap Cross-Talk fills: these papers and tools provide theory, evidence, and
infrastructure. None provide a **prescriptive, step-by-step practitioner methodology**
with artifact contracts, failure modes, cost economics, and explicit guidance on when
not to use it.

## Status (March 2026)

Cross-agent review is at the **transition point from cutting edge to early mainstream**.
Multi-agent system adoption has surged (inquiries grew >1,400% from Q1 2024 to Q2 2025).
Both OpenAI and Anthropic explicitly support multi-agent workflows. AWS treats agent
frameworks as real implementation options. But structured cross-model convergence review
is still practiced primarily by power users and AI-native teams. There is no standardized
methodology yet.

That's what this project aims to build.
