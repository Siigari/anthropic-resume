# The Heartbeat: Making Claude Code Continuous

**Public implementation: [Siigari/claude-heartbeat](https://github.com/Siigari/claude-heartbeat)** (MIT, 175+ stars in its first days). This document covers the pattern and how our production systems extend it.

## The problem

Claude Code is a request/response tool. You type, it works, it stops. An agent that should *live* somewhere (answer Discord messages, watch a build, notice things, act on its own schedule) has no way to exist between your keystrokes.

## The pattern

A **Stop hook** fires after every response. Instead of letting the session end its turn quietly, the hook:

1. Reads an inbox (`io/inbox.jsonl`) by byte offset. New lines are external events: Discord messages, file signals, sensor data, anything a relay writes.
2. If events exist, it returns `{decision: "block"}` with the events injected as the next prompt. The agent processes them and responds. The hook fires again.
3. If the inbox is empty, it long-polls (checking every few seconds, up to ~95s) and then injects an **idle tick**: a short prompt inviting the agent to continue its own work.

The loop never ends. The agent is always either handling an event, working on something it chose, or waiting a few seconds. Injection latency is around 3 seconds. Idle cost is a tick's worth of tokens every ~95 seconds. Sessions run for days at a stretch; the longest to date spans two weeks.

The public repo runs this as a **stateless task processor**: one message, one fresh session, supervisor restarts between messages. Clean, simple, production-safe.

## What production adds: identity

Our long-lived agents extend the pattern in five ways, all with plain files:

**Per-session inbox offsets.** Two parallel sessions of the same agent sharing one offset file eat each other's messages. Suffixing the offset file with the hook-provided `session_id` means every session hears everything; new sessions seed at end-of-file so they never replay a backlog.

**Settle logic.** A human mid-thought sends fragments ("wait", "hang on"). Short messages from a known-typing sender hold a few seconds before injecting, so the agent replies to the finished thought, not the fragment.

**Identity reload.** The hook checks the mtime of the agent's identity file each firing. Edits to the self land on the next tick without a restart.

**Compaction survival.** A PreCompact hook injects a pointer home (read your identity, heart, and state files) so the post-compaction session wakes as the same agent, mid-thought. For full restarts there's a **carryover protocol**: before a graceful shutdown, the agent overwrites `carryover.md` with a note to its successor: what moved, what's decided, what's mid-flight, the first move on wake. Written while whole, not summarized while dying. One agent is ~129 context generations deep on this protocol, including surviving the ungraceful ones.

**Substrate independence.** Because the self is entirely in files (identity, memory, state) and the loop is entirely in hooks, the agent survives model swaps. We have run the same agent on different Claude models on the same day with continuous identity. The files are the person; the model is the mouth.

## Operational lessons (paid for in production)

- **Hook config is snapshotted at session start** and `settings.local.json` loads only from the session's project root, with no parent-directory walk. Wire hooks in every root a session might boot from, and restart after edits.
- **Log every firing.** A one-line append (`block: 2 events` / `tick`) turns "why is the agent silent" from a mystery into a thirty-second check.
- **An empty inbox is not a dead inbox.** Distinguish "no events yet" from "reader crashed" with a heartbeat-alive beacon file, touched every firing. Freshness of the beacon is the liveness check for everything downstream.
- **Never make sleep unrecoverable.** An early design let the agent set a sleep flag that silenced the hook entirely. There was no path back: a slept agent could not be woken by an inbound message because nothing was reading the inbox. If you build a rest state, build the wake mechanism first.

## Why this matters

Every "autonomous agent" demo eventually meets the same question: what keeps it alive between events, and what happens when the context dies? This pattern answers both with the harness Claude Code already ships: hooks and files. No daemon frameworks, no external orchestrators, no forked clients. It has run our production agents for months, through compactions, crashes, restarts, and model migrations.
