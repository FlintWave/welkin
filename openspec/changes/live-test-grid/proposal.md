# Live test grid

**Status:** Proposed. No code yet.
**Depends on:** `welkin-recovery` work packages listed in `design.md`, section 2.

## Why

Welkin's tests almost all run inside one process. In the November 2026 assessment 2,949 of them passed while the server had no working teleport, lost deletions on restart and accepted packets from anyone. Nobody saw that from the test results, because nothing ran the real servers and nobody could log in to the current build.

The owner wants a grid that is always running the newest `main`, so that a person can log in with a viewer and look around, and so that RealmWalker bots can check each build against a real server without a person present.

## What changes

- A dedicated test host runs `welkin-robust` and `welkin-region` built from the newest commit on `main`.
- Every commit that lands on `main` is built, tested, packaged and deployed with no manual step. If a build does not become healthy or fails its first bot checks, the host goes back to the previous build and its data.
- People who are logged in get an in-world notice and a two-minute countdown before a restart. With only bots online the restart is immediate.
- RealmWalker gains a scenario runner. A short set of scenarios gates each deployment, and a longer set runs against the live grid between deployments.
- Each result is attached to the commit it tested. A new failure opens one issue, which becomes work for the project's agents.

## Impact

- New capability: `live-test-grid`.
- `welkin-recovery` 0.9, 0.10 and 0.11 become prerequisites, and part of 2.8 (addresses sent to viewers) moves forward, because a viewer on another machine cannot use `localhost` addresses.
- RealmWalker's remaining tasks are ordered by which scenarios need them.

## Out of scope

- A public grid. The host stays on a private network until circuit authentication and per-agent capabilities (`welkin-recovery` 2.5 and 2.6) are done.
- High availability or zero-downtime restarts.
- Load testing beyond a handful of bots, which is `welkin-recovery` 10.3.
- Comparing against a C# grid, which is `welkin-recovery` 1.11.
