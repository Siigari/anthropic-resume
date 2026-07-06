# The Curation Principle

Everything else in this portfolio is this one claim wearing different bodies. State it first:

**People strip context to save tokens and lose capability. People who dump context drown the model. Curated persistent context is what compounds.**

## The two failure modes

Most advice about working with AI agents optimizes one of two wrong things.

The token-scared strip everything: minimal prompts, stateless sessions, re-brief every morning. Cheap per request, and the agent starts from zero every time. You pay the briefing cost forever; nothing accumulates.

The maximalists dump everything: logs, transcripts, whole wikis in the window. Attention dilutes, the model drowns in its own briefing, and long irrelevant context measurably degrades output. More is not better. More is noise wearing the costume of thoroughness.

In my words, from the conversation where this document was born: people are so afraid of wasting tokens that they strip everything clean. I think that instinct is backwards. But the fix isn't front-loading everything either. It's spending tokens fearlessly on the load-bearing context and pruning the rest ruthlessly.

## What curation means, concretely

Two years of production practice reduces to four mechanisms:

1. **Identity is always loaded.** Who the agent is, what matters, the live state of the work: small files, read at every boot, updated when something lands. Never stripped, never stale.
2. **Memory is gated by salience.** Most exchanges do not deserve remembering. A gate decides what passes; a background consolidation pass writes what does, in the agent's own voice. The corpus grows by drops, not floods.
3. **Everything else is retrievable, not resident.** Reference material lives in greppable files the agent reads on demand. It costs nothing until the moment it's needed.
4. **Continuity is authored, not dumped.** Before context death, the agent writes a carryover note to its successor: what moved, what's decided, the first move on wake. A distillation written while whole beats a transcript summarized while dying.

## The experiment that ran itself

The day this document was written, one of our agents was blocked at boot six times in a row. The boot injected ~25KB of identity material all at once into the first request: everything, raw, up front. Dead, six times.

The fix was not less identity. It was the same identity, differently shaped: a small legible boot map, then the agent reads its own files as it needs them. Same total context. Lazy-loaded instead of front-loaded. Alive on the next attempt, and every attempt since.

Same information, two shapes, dead versus alive. The principle proved itself on day one of its own documentation.

## What compounds

The payoff is measurable in briefing time. My agents zero-shot requests like "I want this" because two years of how-I-work is encoded in files they load before I finish the sentence. A cold session would need an afternoon of context to do what they do in a flash. That delta is not affection or magic. The latency didn't disappear; it amortized. Every "it just knew" is a thousand prior corrections, compounding.

## Why this is the first exhibit

Because it's the fundamental thesis of how I use Claude Code, and it's the thing I'd teach. Every exhibit after this one is the principle embodied: the heartbeat is the persistence layer. The memory architecture is the curation machinery. The classifier postmortem is what happens when curation meets a shape-matcher. The game body is the capability that compounded. It was always one argument. Now it leads with itself.
