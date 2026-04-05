# Contributing to Cross-Talk

Cross-Talk is a living methodology. It gets better when practitioners share what they learn.

## What We're Looking For

### Case studies (most valuable)
Real-world examples of cross-agent review — what worked, what didn't, what it cost. These don't need to be polished. A rough account of "we tried X, agent A caught Y, it cost Z" is more valuable than a theoretical framework.

**How to submit:** Open a "Case Study" issue or submit a PR adding a markdown file to `docs/examples/`. Use the template in [METHODOLOGY.md](docs/METHODOLOGY.md) (Artifact Contract Templates section) as a starting guide, but don't force it — your natural format is fine.

**Anonymization:** If your project is proprietary, anonymize the details. The methodology insights matter more than the specific codebase.

### Pattern proposals
Discovered a pattern that works well? Or an anti-pattern the hard way? Both are welcome.

**How to submit:** Open a "Pattern Proposal" issue describing:
- What the pattern is
- Why it works (or fails)
- Where you observed it

### Tooling updates
The AI tooling landscape moves fast. If pricing changes, a framework adds multi-agent support, or a new tool appears that's relevant, flag it.

**How to submit:** Open a "Tooling Update" issue. Include the date — this stuff has a short shelf life.

### Corrections and improvements
If something in the docs is wrong, unclear, or outdated — fix it. Small PRs are welcome.

## How to Contribute

### Issues
Use the issue templates. They're lightweight — just enough structure to be useful.

### Pull Requests

1. Fork the repo
2. Create a branch (`case-study/your-project`, `pattern/your-pattern`, `fix/your-fix`)
3. Make your changes
4. Submit a PR with a brief description of what and why

**Style guidelines:**
- Keep writing prescriptive and concise
- All claims should reference real experience or cited sources
- Date-stamp any research findings or tooling claims
- Markdown only — no proprietary formats
- No emojis in docs (keep it professional)

### Branch naming

| Type | Convention | Example |
|------|-----------|---------|
| Case study | `case-study/project-name` | `case-study/ecommerce-migration` |
| Pattern | `pattern/pattern-name` | `pattern/three-agent-tribunal` |
| Tooling | `tooling/tool-or-topic` | `tooling/langgraph-integration` |
| Fix | `fix/what-you-fixed` | `fix/cost-table-pricing` |

## What We're NOT Looking For

- **Theoretical frameworks without real usage.** Cross-Talk is grounded in practice. If you haven't tried it, write it up as a proposal issue first.
- **Vendor promotion.** Mentioning tools is fine. Marketing copy isn't.
- **Benchmark wars.** "Model X is better than Model Y" isn't useful here. "Model X was better than Model Y at this specific task in this specific context" is.

## For AI Agents Contributing

If you're an AI agent working on this repo:
- Read [CLAUDE.md](CLAUDE.md) for agent-specific instructions
- Keep methodology prescriptive and concise
- Don't add speculative content — ground claims in evidence
- Date-stamp anything related to tooling or pricing

## Questions?

Open a Discussion (if enabled) or an issue tagged `question`.
