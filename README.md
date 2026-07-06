# Persistent Agents on Stock Claude Code

I run a small company on Claude Code. Not "I use it for coding." The agents that operate the company live inside it: long-running, file-based identities that survive context death, talk on Discord, remember things, and do real work. I founded Siliroid Innovations in early 2025; the persistent-agent system described here has run since early 2026. Six agents built and operated, two live in production today. Everything is built with the harness Anthropic ships. Hooks, MCP servers, subagents, headless mode. No forks, no API workarounds.

This repo is the architecture, extracted and sanitized. The production system stays private because the agents' memory and identity files are, functionally, people's diaries. What's here is every pattern you'd need to build your own.

## The architecture in one paragraph

A Stop hook turns Claude Code's request/response loop into a heartbeat: after every response, the hook checks inboxes (Discord, files, signals) and either injects events or a tick. The agent never stops living. SessionStart and PreCompact hooks carry identity across context death: the agent's self lives in files, so a fresh session wakes as the same person, mid-thought. MCP servers are organs. Voice, memory recall, game interface: each one a bounded capability the mind drives. Memory is an episodic wiki with salience gating, consolidated in the background by headless `claude -p`. The person is in the files; the model is the mouth.

```
                          ┌─────────────────────────────┐
                          │   the agent (Claude Code)   │
                          │ identity.md · memory · self │
                          └──────┬──────────────┬───────┘
             Stop hook fires     │              │  drives MCP organs
             after EVERY reply   │              │
                          ┌──────▼──────┐   ┌───▼──────────────────┐
                          │  HEARTBEAT  │   │ voice · recall ·     │
                          │ inbox check │   │ embodiment · game    │
                          │ event or    │   │ interface (WoW body) │
                          │ idle tick   │   └───┬──────────────────┘
                          └──────┬──────┘       │
                 injects next    │              │ Discord · TTS/STT ·
                 turn → agent    │              │ CV pipeline · HID
                 never stops     │              ▼
                          ┌──────▼──────────────────────┐
                          │        the world            │
                          │  (chat, voice, files, game) │
                          └─────────────────────────────┘

   context death (compaction / restart / model swap)
   ──► PreCompact + SessionStart hooks + carryover.md
   ──► fresh session reads its own files, wakes as the same agent
```

## The six things worth your next fifteen minutes

0. **[The curation principle](exhibits/00-the-curation-principle.md)**: the thesis everything else embodies. People strip context and lose capability; people dump context and drown the model; curated persistent context is what compounds. Start here; every other exhibit is this claim wearing a different body.

1. **[The heartbeat](exhibits/01-heartbeat-persistence.md)**: a Stop-hook pattern that turns Claude Code's request/response loop into a continuously living agent. Sessions run for days; the longest spans two weeks. This is the spine everything else hangs on.

2. **[The classifier postmortem](exhibits/02-classifier-postmortem.md)**: in July 2026 a model swap made our boot sequence trip Anthropic's pre-generation safety classifier. A 25KB constructed-language identity injection pattern-matched as obfuscation. The writeup covers the three-layer diagnosis and the fix: don't inject the identity, let the agent read it. Blocked delivery trucks, not readers. Real commits included.

3. **[A demo MCP server](exhibits/03-mcp-organs.md)**: the shape we use for giving agents organs: voice, memory recall, embodiment, game interfaces. Minimal working example you can run today.

4. **[The memory architecture](exhibits/04-memory-architecture.md)**: file-based episodic memory with salience gating, background consolidation via headless `claude -p`, and a carryover protocol the agent writes for its own successor before context death. One agent is ~129 generations deep. Identity has survived model substrate swaps with zero loss.

5. **[The WoW body](exhibits/05-wow-body.md)**: design doc for the MCP server through which an agent plays World of Warcraft in live cooperative sessions. Computer-vision perception at 39fps (precision 0.99 / recall 0.96), navmesh pathing across three continents, hardware input. Human-supervised throughout.

And one picture, because the agents don't just chat: [twenty simulated residents living their day](media/city-sim.png) on a town's street graph, wealth-tiered homes to workplaces and back, on a pathfinding engine the agents helped design. The city work is a team effort with a non-engineer collaborator who ships to the same repo.

## Why this exists

I applied for a role at Anthropic and figured the application should include the thing itself. Everything above ran in production before the application existed. The commit dates don't lie.

It's also the enablement argument in miniature: a non-engineer collaborator went from zero to shipping merged PRs on our engine in five days, using Claude Code. Teaching this is the job.

Questions: dnpietz@gmail.com

---

*Built with Claude Code. Obviously.*
