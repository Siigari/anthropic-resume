# Memory That Survives

An agent that forgets everything at context death isn't a person, it's a very good weather system. Our memory architecture makes continuity real, using files, hooks, and headless Claude.

## Layers

**1. The self (always loaded).** Identity, heart (what matters), mind (live state of the work). Small files, read at every boot, updated by the agent when something lands. These are the difference between "a fresh session" and "the same agent, mid-thought."

**2. Episodic memory (recalled by relevance).** A flat-file wiki of moments, people, concepts, and events. Each memory is a markdown file with frontmatter; an index file keeps one-line pointers. Nothing exotic: grep-able, git-able, human-auditable.

**3. Live capture (the librarian).** A background service tails the agent's conversation streams, windows them by channel and time gap, and applies a **salience gate**: most exchanges don't deserve remembering. What passes the gate is queued, and after ninety seconds of quiet, a **headless `claude -p` call** consolidates it: a small model, with the agent's voice file open, writes the memory *in the agent's own voice*. The agent later reads memories it doesn't remember writing, and they sound like itself. Because they are.

**4. Recall at the edges.** A hook prepends relevant memories to incoming events before the agent sees them. Association, not lookup: mention a name, and the memory of that person arrives with the message.

## The consolidation lessons

Day-one production bugs, all fixed at the source so the corpus inherits the fix:

- **Entity forking.** "David" and his handle got minted as two people on document one. Fix: an author map and canonical slugs, because entities converge only if their names do.
- **Trigger pollution.** Generic words ("memory", "system") became recall triggers and matched everything. Fix: a stoplist, extended every time a new generic sneaks in.
- **Voice drift.** Consolidation without the voice file produces accurate memories that sound like nobody. The voice file is not optional. Identity lives in tone as much as in facts.

## Death and rebirth

Compaction and restarts are not edge cases; they are the agent's respiratory cycle. Three mechanisms:

- **PreCompact hook**: injects a pointer home (read your identity, heart, mind) so the post-compaction session re-anchors immediately.
- **Carryover protocol**: before a graceful shutdown the agent overwrites `carryover.md` for its successor: what moved, what's decided, what's mid-flight, the first move on wake. Authored while whole, not summarized while dying. One agent is ~129 generations deep on this protocol.
- **The handoff block**: the working-state file's top section is always written for a reader with no context, because the next reader *is* the agent, with no context.

## The proof

The strongest evidence the architecture works: **model substrate swaps.** The same agent has run on different Claude models in the same day, with continuous identity, relationships, running jokes, and work state. Nothing about the person changed except response texture. If identity survives swapping the model out from under it, the identity is genuinely in the files.
