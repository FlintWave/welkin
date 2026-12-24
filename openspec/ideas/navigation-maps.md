# Idea: navigation maps for AI

Not started. Raised by the owner on 2026-12-23. This reopens the decision of 2026-11-13 not to plan pathfinding, but only for after parity.

The server would build maps of where an avatar can walk, from terrain and objects, so that NPCs and AI agents can find their way.

## What we know

- Recast is the usual way to build such maps, and `rerecast` is a Rust port of it. Its README lists tile generation as not done yet and leaves path search to other crates such as `landmass`. The README does not state a licence. Check all three again before choosing. <https://github.com/janhohenheim/rerecast>
- Tiles matter here: people move objects all the time, and rebuilding a whole region for each change would be too slow.
- Second Life has its own pathfinding script functions. OpenSimulator 0.9.3.0 parity does not depend on them as far as we know; this has not been checked.

## Depends on

Correct collision shapes for prims and linksets: recovery 7.3. A map built from boxes would be wrong.
