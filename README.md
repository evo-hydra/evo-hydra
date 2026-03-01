# Evolving Intelligence AI

**Verification infrastructure for AI coding agents.**

AI coding agents aren't dumb — they're blind. They can reason about code they've never seen, but they can't see the project history, the runtime behavior, the API contracts, the mutation-surviving bugs, or the documentation buried under 93% HTML noise. No model improvement will ever fix structural blindness.

We build the sensors.

## The EvoIntel MCP Suite

Five tools for five blindnesses. Each one gives AI coding agents sight into something no model can see on its own.

| Tool | Blindness | What It Does | Install |
|------|-----------|--------------|---------|
| [**Sentinel**](https://github.com/evo-hydra/sentinel) | Project History | Mines git for conventions, pitfalls, decisions, hot files, co-changes | `pip install git-sentinel` |
| [**Niobe**](https://github.com/evo-hydra/niobe) | Runtime Behavior | Snapshots process metrics, ingests logs, detects anomalies, diffs before/after | `pip install niobe` |
| [**Merovingian**](https://github.com/evo-hydra/merovingian) | Cross-Service Dependencies | Maps API contracts, tracks consumers, detects breaking changes across repos | `pip install merovingian` |
| [**Seraph**](https://github.com/evo-hydra/seraph) | Code Quality | Mutation testing, static analysis, flakiness detection, risk scoring | `pip install seraph-ai` |
| [**Anno**](https://github.com/evo-hydra/anno) | Web Content | Extracts clean text from web pages — 93% fewer tokens than raw HTML | `npm install -g @evointel/anno` |

**33 MCP tools. 648 tests. All open source.**

## Architecture

Every tool follows the same pattern:

1. Identify what AI is genuinely blind to
2. Build a local sidecar that extracts intelligence from that domain
3. Persist it in SQLite (WAL + FTS5)
4. Expose it via [MCP](https://modelcontextprotocol.io/) (Model Context Protocol)

No cloud. No Docker. No external databases. Install and go.

## Links

- [evolvingintelligence.ai](https://evolvingintelligence.ai)
- [PyPI: git-sentinel](https://pypi.org/project/git-sentinel/) | [niobe](https://pypi.org/project/niobe/) | [merovingian](https://pypi.org/project/merovingian/) | [seraph-ai](https://pypi.org/project/seraph-ai/)
- [npm: @evointel/anno](https://www.npmjs.com/package/@evointel/anno)
