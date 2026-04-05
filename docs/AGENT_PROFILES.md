# Agent Profiles & Specialization

## Core Insight

> Model specialization helps, but good task framing helps more.

The biggest factor in output quality is not which model you choose — it's:
1. **Quality of context** — what shared documents, constraints, and history the agent has
2. **Clarity of the artifact contract** — what format and structure the output should take
3. **Whether the task is open-ended analysis or constrained execution**

That said, different models do have real strengths. The guidance below is based
on observed workflow fit, not a permanent ranking. Re-check it as models, tools,
and your prompting quality change.

## Current Agent Landscape (March 2026)

This section is best read as a working field guide. It is intentionally practical,
but it should not be treated as a stable benchmark across all teams or all releases.

### Claude (Anthropic)

**Available through:** Claude Code CLI, Claude.ai, API, VS Code extension

**Strengths:**
- Architectural reasoning and tradeoff analysis
- Constitutional/principle-based evaluation ("should we?" not just "can we?")
- Synthesis across multiple documents and domains
- Nuanced review — catches conceptual issues, not just mechanical ones
- Long-context reasoning (200K tokens)
- Documentation and narrative writing
- Explaining *why* a decision matters

**Weaker at:**
- Can over-reason on simple tasks (uses more tokens than necessary)
- Sometimes verbose when concise would suffice
- Reasoning tokens are expensive on complex tasks

**Best for in Cross-Talk today:**
- Phase 1 generation for architecture and design
- Phase 2 review (especially catching principle violations)
- Phase 3 convergence synthesis
- Any task involving "is this safe/right?"

**Subagent support:** Claude Code supports subagents for parallel task delegation
within a single session. Experimental "Agent Teams" feature.

### Codex (OpenAI)

**Available through:** Codex CLI, ChatGPT, API, VS Code (via Copilot)

**Strengths:**
- Efficient code generation (3-4x fewer tokens for equivalent implementation)
- Sandboxed execution in git worktrees (built for parallel work)
- Following specifications precisely
- Mechanical transformations across many files
- Test generation from existing patterns
- Reusable skills system

**Weaker at:**
- Can be too literal — follows instructions even when they conflict with intent
- Less likely to push back on questionable approaches
- Shorter effective context for multi-document reasoning

**Best for in Cross-Talk today:**
- Implementation from converged specs
- Parallel execution of independent work items
- Test generation and verification
- Mechanical refactors (rename, restructure, migrate)

**Multi-agent support:** Designed for worktree-style isolation. OpenAI Agents SDK
exposes codex_tool for orchestration.

### GPT-4o / o1 / o3 (OpenAI)

**Strengths:**
- Strong general reasoning
- Good at structured output
- o1/o3 models excel at complex reasoning chains

**Best for in Cross-Talk:**
- Alternative reviewer when you want a third perspective
- Structured data extraction and classification

### Gemini (Google)

**Strengths:**
- Very long context window (1M+ tokens)
- Good at grounding in provided documents
- Google ecosystem integration

**Best for in Cross-Talk:**
- Tasks requiring massive context (entire codebases)
- Google ecosystem integration via ADK

## Task-to-Agent Assignment Guide

Use these tables as starting heuristics. They are not rules. If your results
show the opposite pattern for your codebase, trust the evidence from your own workflow.

### By Workflow Phase

| Workflow Phase | Often a good fit | Reasoning |
|---------------|-------------------|-----------|
| Requirements synthesis | Claude | Open-ended analysis, needs judgment |
| Architecture & tradeoff review | Claude | Principle-based reasoning |
| Implementation | Codex | Token-efficient, precise execution |
| Test generation | Codex | Pattern-following, mechanical |
| Adversarial review | Claude | Catches conceptual issues |
| Documentation & rollup | Claude | Synthesis and narrative |
| Parallel coding tasks | Codex | Worktree isolation model |
| Safety/constitutional review | Claude | "Should we?" reasoning |

### By Task Shape

| Task Shape | Often a better fit | Why |
|-----------|-----------|-----|
| Open-ended analysis | Claude | Better at exploring possibility space |
| Constrained execution | Codex | Efficient at following clear specs |
| Multi-document synthesis | Claude | Stronger cross-reference reasoning |
| File-scoped changes | Codex | Fast, precise, fewer tokens |
| "Is this right?" questions | Claude | Constitutional/ethical reasoning |
| "Make this work" tasks | Codex | Pragmatic implementation focus |

## Anti-Pattern: Brand Loyalty

Don't lock into "always use X for Y" as a rigid rule. The assignment guide above
is a starting heuristic, not a law. Re-evaluate when:
- A model gets a major update (capabilities shift)
- Your task framing improves (the model matters less)
- You discover a model is surprisingly good/bad at something specific

The Cross-Talk process itself helps you calibrate — after a few rounds, you'll
develop intuition for which agent to assign to which phase.

## Building Agent Profiles Over Time

As you use Cross-Talk, document:
1. Which agent originated each adopted idea
2. Which agent caught the most significant review issues
3. Where each agent was surprisingly strong or weak
4. Token usage per agent per task type

This empirical data is more valuable than any generic benchmark.
After 5-10 Cross-Talk sessions, you'll have a personalized profile that reflects
your specific project types and task framing style.
