# Tooling Landscape

Current state of tooling for cross-agent workflows. Last updated: March 2026.

## IDE-Level Integration

This document mixes stable workflow guidance with fast-moving product details.
Where a claim is vendor- or version-specific, treat it as time-bounded and verify
before operationalizing it.

### VS Code + GitHub Copilot
At times, it is possible to use multiple model families from closely related IDE
surfaces in the same workspace. When that is available, it can be a natural
environment for dual-wielding.

- Same workspace, same file context, different models
- Exact model availability and UX may vary by product version, plan, and date

**Cross-Talk relevance:** Good for Phase 1 (generate with one model, switch to
another for review). No built-in protocol support — you manage the handoff manually.

### Claude Code CLI
Supports subagents for parallel task delegation within a session. Works well for
fan-out implementation after convergence when you want one environment to coordinate multiple tasks.

### Codex CLI
Operates well with sandboxed execution and parallel independent tasks. Reusable
skills or instruction systems help codify common patterns.

## Orchestration Frameworks

### LangGraph
One of the stronger orchestration choices for explicit control flow and supervisor
patterns. Good for building the full Cross-Talk protocol programmatically.

- Define agents as nodes, review loops as edges
- Explicit state management between phases
- Supervisor pattern fits the convergence phase well
- Python-first, good API design

**Best for:** Teams that want programmatic control over the entire protocol.

### CrewAI
Commonly recommended for role-based agent teams with less low-level plumbing.

- Define agents with roles, goals, and backstories
- Task delegation between agents
- Less boilerplate than LangGraph for simple flows

**Best for:** Quick setup of role-based review workflows.

### AutoGen (Microsoft)
Known for multi-agent conversation patterns and research-oriented workflows.
Still relevant for conversational review patterns, even as the surrounding Microsoft
agent ecosystem continues to evolve.

**Best for:** Research and experimentation with conversation-based review.

### Google Agent Development Kit (ADK)
Multi-agent patterns within Google's ecosystem. Worth watching if you use
Google Cloud or Gemini models.

**Best for:** Google ecosystem integration.

### Anthropic Agent SDK
Building custom multi-agent pipelines programmatically with Claude models.
Handoff patterns between agents, tool use orchestration.

**Best for:** Claude-centric workflows with custom tooling.

### OpenAI Agents SDK
Similar to Anthropic's SDK. Exposes codex_tool for orchestration.
Handoff patterns, multi-agent coordination.

**Best for:** OpenAI-centric workflows, Codex integration.

## Interoperability Layer

### Model Context Protocol (MCP)
MCP matters significantly for Cross-Talk because it can reduce tool-integration
friction across agents and vendors. Instead of each agent needing its own
tool implementations, MCP provides a shared protocol.

- Shared tool definitions across agent providers
- Reduces vendor lock-in for tool integrations
- Makes it easier to swap agents for different phases

## Community & Emerging Tools

### Multiclaude
Community tool for running multiple Claude instances in parallel.
Useful for Phase 1 (parallel generation) within the same model family.

### Beam
Orchestration tool for multi-agent workflows.

## What's Missing (Opportunities)

### No Standard Cross-Review Protocol Tool
There's no off-the-shelf tool that implements the full Cross-Talk protocol:
independent generation → cross-review → convergence. The closest would be
building a custom pipeline with LangGraph or one of the Agent SDKs.

### No Automated Convergence Analysis
No tool automatically compares two agent outputs, identifies agreements/disagreements,
and produces a structured diff. This is done manually today.

### No Agent Performance Tracking
No tool tracks which agent originated adopted ideas, which caught the most issues,
or comparative token efficiency per task type. This would be valuable for calibrating
agent assignments over time.

### No Artifact Contract Enforcement
No tool validates that agent output follows a specified structure/template.
You rely on prompt engineering and hope.

## Practical Setup (Minimal)

For getting started with Cross-Talk today, you need:
1. **Two terminal windows** (or split panes) — one per agent
2. **A shared project folder** with reference docs both agents can read
3. **A `docs/` directory** for artifact output
4. **A text editor** for the convergence phase

No framework required. The protocol is the tool. Infrastructure can be added
as your workflow matures.

## Practical Setup (Automated)

For automating the protocol:
1. **LangGraph** or **Agent SDK** for orchestration
2. **MCP** for shared tool definitions
3. **Git** for artifact versioning
4. **A comparison script** that diffs two markdown docs structurally

This is a build-it-yourself situation for now. The frameworks provide the plumbing;
you provide the protocol logic.
