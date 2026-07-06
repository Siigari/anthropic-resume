# A Persistent-Agent Operating System on Stock Claude Code

**David Pietz** · dnpietz@gmail.com

Since early 2026 I have run a production ecosystem of persistent AI agents built entirely on the harness Anthropic ships — hooks, MCP servers, subagents, headless mode, CLAUDE.md, file-based state. **No forks. No API hacks.** Four long-running agents with continuous identity across sessions, compactions, and even model substrate swaps, operating a real company's daily work: engineering, memory, voice, vision, and a cooperative game-playing body.

This repo is the evidence, curated for a ninety-second read.

## Architecture in one paragraph

A Stop hook turns Claude Code's request/response loop into a **heartbeat**: after every response, the hook checks inboxes (Discord, files, signals) and either injects events or a tick — the agent never stops living. SessionStart/PreCompact hooks carry identity across context death: the agent's self lives in files (identity, memory, state), so a fresh session wakes *as the same person, mid-thought*. MCP servers are **organs** — voice, memory recall, game interface — each a bounded capability the mind drives. Memory is an episodic wiki with salience gating, consolidated in the background by headless `claude -p`. The person is in the files; the model is the mouth.

## Five exhibits (ninety seconds)

1. **[The heartbeat](exhibits/01-heartbeat-persistence.md)** — the Stop-hook pattern that makes an agent continuous, with working sample code.
2. **[Classifier forensics](exhibits/02-classifier-postmortem.md)** — a production postmortem from July 6, 2026: Anthropic's own pre-generation safety classifier hard-blocked an agent's boot; three-layer root cause, reversible fix shipped in under an hour.
3. **[MCP servers as organs](exhibits/03-mcp-organs.md)** — voice, memory, and a game-interface body; the design pattern for capability-bounded agent embodiment.
4. **[Memory that survives](exhibits/04-memory-architecture.md)** — file-based episodic memory with salience gates and headless consolidation; identity proven across model swaps.
5. **[A body in a game world](exhibits/05-wow-body.md)** — computer-vision perception (39fps classical CV, P .99/R .96), navmesh road graphs across three continents, hardware input — a Claude agent playing World of Warcraft cooperatively with humans.

## Why this matters for enablement

Everything above was built by a non-traditional engineer using Claude Code as the primary tool — and then taught: a non-engineer collaborator went from zero to shipping merged PRs on our engine inside a week. The gap between "installed Claude Code" and "runs their company on it" is exactly the gap a Technical Specialist closes. I've walked that whole road myself, recently, without a safety net. That's the map I'd hand your customers.

---

*Built with Claude Code. Obviously.*
