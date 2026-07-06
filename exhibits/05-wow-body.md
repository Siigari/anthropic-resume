# A Body in a Game World

Design doc for the game-interface organ: the MCP service through which a Claude agent plays World of Warcraft in live, cooperative, human-supervised sessions with our family group. Private, non-commercial, always with a human at the desk.

This is the hardest embodiment problem we've solved, because a 3D world grants none of the affordances agents usually get. No DOM. No API for "what's near me." Latency that punishes round-trips to a language model. The solution is a layered body.

## Perception: painting answers we're not allowed to read

The game client deliberately restricts what addons can measure (positions of other units are protected). The insight that unlocked vision: the same protection blocks *reading*, not *painting*. So an addon paints a compact fiducial marker onto every nameplate: origin tick, outlined bar whose center is the unit's screen bearing, hue-coded disposition, threat and status caps.

Those pixels leave the machine over HDMI into a capture card on a second box, where a classical-CV detector (no ML, deliberately: deterministic, debuggable, 39fps on CPU) reads them back: **precision 0.99 / recall 0.96**, ~1px bearing error. A projection layer converts screen position to world bearing. The agent's screen becomes a sensor it fully owns.

Game state that addons *may* read (health, target, bags, quests) is encoded into a calibrated pixel strip the same pipeline decodes. Two anchor cells make the strip self-calibrating against resolution and drift.

## Motion: meshes and roads

Pathfinding runs on navigation meshes compiled from game data, but raw shortest-path walks looked wrong and got stuck. The fix was **roads**: we extracted the road textures painted on the terrain, skeletonized them into graphs, and validated every stitched connector against the navmesh so routes cross real bridges instead of chording through rivers. Three continents, roughly 580,000 yards of routed road network. The router prefers roads and falls back to mesh. Agents walk where people walk.

## Reflexes: the layer between mind and body

A language model cannot be in the loop for "the wolf is behind you." The service runs a reflex layer: re-face by sight, panic responses, pet management, death recovery (release, ghost-run, resurrect offset toward safe ground). The mind sets intent (travel here, hunt this, follow him); reflexes keep the body alive between decisions. Every reflex is gated on perception freshness and fails open to the previous behavior.

The division of labor is the architecture's thesis: **cognition at model speed, survival at reflex speed, and a clean contract between them.**

## What live testing taught us that design never would

- Two computers disagreeing about *what time it is* by 23 seconds silently froze a freshness gate. Judge freshness in one clock domain.
- A calibration mask ate 45% of the visual field for weeks. Nobody notices what a system cannot see. Instrument the *absence* of detections.
- The client hides the player's own altitude, so the agent ran along the outside of a tower's wall, convinced it was on the path. Fix: a dead-reckoned height tracker fusing terrain queries with continuity.
- Every death in the first live week began on a repositioning walk. The fix wasn't better walking, it was *checking for threats before walking*: fresh eyes gated ahead of every leg.

## The point

This organ exists because embodiment is where agent architecture gets honest. Chat agents can hide thin perception behind fluent prose. A body cannot: either it turns to face the wolf or it dies. Building it forced every abstraction (perception freshness, reflex-vs-cognition, graceful degradation, recovery-from-death) that now underpins our other agents too.
