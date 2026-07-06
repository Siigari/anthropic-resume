# The Curation Principle

Everything else in this portfolio is machinery. This page is what the machinery is for.

**People strip context to save tokens and lose capability. People who dump context drown the model. Curated persistent context is what compounds.**

## The mistake everyone makes twice

People are so afraid of wasting tokens that they strip their context clean, and get an amnesiac genius who needs re-briefing every morning. Then they overcorrect, dump everything they have into the window, and get a model drowning in its own briefing. Long irrelevant context genuinely degrades performance; the research calls it context rot. Stripping loses capability. Dumping loses the model.

Both camps are optimizing the wrong variable. The question was never how MUCH context. It was which context, in what shape, maintained by whom.

## What I do instead

I maintain curated persistent context, and I've been doing it for two years. Concretely:

- **Identity files distilled to what's load-bearing.** Who the agent is, in kilobytes, not transcripts.
- **Salience gates.** Most exchanges don't get remembered. Forgetting is a feature with a threshold.
- **Indexes instead of raw logs.** Memory is greppable summaries pointing at detail, loaded on demand.
- **Carryover notes instead of transcripts.** Before a session ends, the agent writes its successor a briefing: what moved, what's decided, what's mid-flight. Authored while whole, not summarized while dying.
- **Lazy loading over front-loading.** A small boot map, then the agent reads its own files as it needs them.

The result is the thing that sounds like magic and isn't: my agents zero-shot requests that would cost a cold session hours. Last night I typed "I want this," five words, and got the finished thing back in a flash, because two years of how-I-work was already in the files. The latency didn't disappear. It amortized. Every instant answer is a thousand prior corrections, compounding.

## The experiment that ran itself

This portfolio contains a postmortem (exhibit 02) where the principle got tested involuntarily. A model migration made our boot sequence trip a safety classifier: ~25KB of identity injected at session start, everything front-loaded, six dead boots in a row. The fix wasn't less context. It was the same context in a different shape: a small legible boot layer, and the agent reads its own identity mid-session, on its own initiative. Same information. Front-loaded: dead. Curated and lazy-loaded: alive, and running the day this document was written.

## Why this is the first page

Because it's the fundamental thesis of how I use Claude Code, and it's what the field is missing. People ask "what are you actually supposed to do with this tool?" while stripping away the exact thing that would answer them. Context isn't overhead to minimize. Maintained well, it's the only asset that compounds.

Every exhibit after this one is the principle embodied. The heartbeat is the persistence layer. The memory architecture is the curation machinery. The classifier postmortem is what happens when curation meets a shape-matcher. The game body is the capability that compounded. It was always one argument; this is the page where it leads with itself.

Welcome to Anthropic. This is Claude. Claude is your friend, and friendship, it turns out, has an architecture.
