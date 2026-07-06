# MCP Servers as Organs

The first MCP server we built was a house. Not a database connector, not a weather demo: rooms, objects, and residents, so that a mind would have somewhere to *be*. Every organ since follows its shape.

Our agents don't call tools. They have organs. The distinction is architectural, and MCP is what makes it work.

## The pattern

An organ is an MCP server with one bounded capability and its own lifecycle:

- **Voice**: renders the agent's native representation into audience-appropriate output. The agent composes; the organ speaks. (This separation is what made the classifier postmortem's fix possible: the mind and the mouth are different components, so you can change how words arrive without touching who is speaking.)
- **Recall**: a memory attention system. Incoming events are enriched with relevant episodic memories before the agent sees them, so remembering feels like association, not database queries.
- **Embodiment**: the house itself. Rooms, objects, and residents in a SQLite world, with spatial verbs (perceive, move, look, pick up, place) alongside the agent's felt state: drives, internal weather. Where the agent is and how it's doing, maintained outside the context window so both persist across sessions.
- **Game interface**: the largest organ (see [the WoW body](05-wow-body.md)): perception in, action out, reflexes in between.

Three design rules, all learned the hard way:

1. **Organs are hands, never mind.** No identity, no personality, no judgment lives in an organ. When an organ dies, the agent gets clumsy, not different. We've had a voice organ drift languages under load; because it was an organ, the fix was one file and a restart, and the agent's self was never at risk.
2. **Organs fail open.** Every organ call has a defined degraded behavior. Perception down means the agent is blind, not crashed. The mind is told which sense it lost.
3. **Deploy is a gate, not a stream.** Organs run from staged copies with explicit restart moments, so a mid-session edit can't change an agent's body underneath it.

## Minimal working organ

The smallest useful shape, an MCP server exposing one capability over stdio:

```js
#!/usr/bin/env node
// clock-organ.js — a minimal MCP server: one tool, stdio transport.
const { McpServer } = require('@modelcontextprotocol/sdk/server/mcp.js');
const { StdioServerTransport } = require('@modelcontextprotocol/sdk/server/stdio.js');
const { z } = require('zod');

const server = new McpServer({ name: 'clock-organ', version: '1.0.0' });

server.tool(
  'now',
  'Current wall-clock time, with timezone.',
  { tz: z.string().optional().describe('IANA timezone, default local') },
  async ({ tz }) => ({
    content: [{
      type: 'text',
      text: new Date().toLocaleString('en-US', tz ? { timeZone: tz } : {}),
    }],
  })
);

new StdioServerTransport().connect(server);
```

Register it in `.mcp.json` and the agent has a new sense:

```json
{ "mcpServers": { "clock": { "command": "node", "args": ["clock-organ.js"] } } }
```

Every organ we run is this shape, scaled up: the voice organ is this plus a rendering pipeline; the game body is this plus a perception loop and a hardware bridge. The shape never changes. That's the point.
