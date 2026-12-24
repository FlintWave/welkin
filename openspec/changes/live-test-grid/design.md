# Live test grid: design

## 1. Overview

```text
commit lands on main
  -> CI runner:   build, unit tests, ephemeral grid + gate scenarios
  -> registry:    one image, tagged with the commit
  -> test host:   notices the new image, warns people, snapshots data,
                  restarts, checks health, runs gate scenarios
       pass ->    keep; record the commit as last good
       fail ->    restore the previous image and the snapshot
  -> scenario runner: live scenarios until the next deployment
  -> results on the commit; a new failure opens one issue
```

## 2. Prerequisites

| Work package | Why it is needed here |
|---|---|
| 0.1 login throttle | Bots log in often. The current throttle can lock out the whole grid. |
| 0.9 single Containerfile | No image builds today. |
| 0.10 `/health` | The deployment decides pass or fail from it. |
| 0.11 E2E smoke job | The same scenarios, run on a throwaway grid in CI. |
| 0.13 script permissions | Scripts must not get every permission from people who visit. |
| 2.8, partly | `welkin-region` and `welkin-caps` send viewers `localhost` and `127.0.0.1` addresses for uploads, the map and login. Only the parts a remote viewer needs move forward. |

## 3. Decisions

### 3.1 A host of its own

The grid runs in its own container guest with memory and CPU limits, apart from other services. Alpha server code will crash, and until Phase 2 it accepts forged packets. A separate guest limits what either problem can reach, and it can be wiped and rebuilt.

Builds never run on the test host. It is small, and compiling Rust there would starve the server being tested.

### 3.2 The host pulls; CI has no access to it

CI pushes an image to the project's registry and stops there. The host looks for a new image and deploys it itself, so CI holds no login for the host. This matters because CI runs code from every branch it builds, and the Gitea and Forgejo documentation both treat runners as machines that execute untrusted code.

Only the job that runs on `main` can push the deployable tag. Gitea gives workflows from forked pull requests the job token but not repository secrets, and it ignores `environment:` protections, so the rule is enforced by a separate workflow that triggers only on pushes to `main`.

### 3.3 Podman and systemd, with a small deploy script

The services are Podman Quadlet units. Quadlet's `Notify=healthy` holds back "started" until the container's health check passes, so systemd itself knows whether a build came up.

`podman auto-update` was considered first, because it already pulls a new image, restarts the unit and rolls back when the restart fails. It is not enough alone:

- It updates each unit separately, so a failure could leave the grid service and the region on different builds.
- It knows nothing of the database. Going back to old code with a migrated database is not a rollback.
- It cannot warn people in-world or run the bots before calling a build good.

The script covers only those gaps: one image for both services, a data snapshot, the countdown, the gate scenarios and the restore. Podman and systemd do the rest. If Podman later covers these cases, the script goes.

### 3.4 Newest build wins

If several commits land while one deployment is running, the host deploys the newest and skips the ones between. Skipped commits are marked as skipped, not as passed.

### 3.5 Restart notice

The deploy script asks the region how many people are online. Accounts used by bots are marked as such and do not count. With people online, the region announces the restart at 2 minutes, 1 minute and 10 seconds. Otherwise it restarts at once.

This needs a small authenticated admin call on the region: online count, announce, and shut down cleanly after saving. It listens on the host only.

### 3.6 Data

- SQLite first. It is the only database Welkin has been run on.
- The snapshot is taken after a clean shutdown, so the files are consistent. The last ten are kept.
- A failed deployment restores the snapshot taken just before it. Nothing is lost, because nobody could log in between the two.
- The world on this grid is for testing and may be reset. Until objects are deleted from the database correctly (3.1), expect resets.

### 3.7 Two kinds of scenario

| Set | Where | When | Budget |
|---|---|---|---|
| Gate | Throwaway grid in CI, then the live grid | Every build | about 1 minute |
| Live | Live grid | Between deployments, on a timer | about 10 minutes a round |

Independent scenarios run in parallel, each with its own bot accounts and its own patch of land, so that they neither wait on nor disturb each other. Bots clean up what they create. They stay out of the area set aside for people.

A scenario that breaks things on purpose, such as sending forged packets, runs only on the throwaway grid.

### 3.8 Scenarios that cannot pass yet

Many features are missing, so a plain red or green result would be red for months and nobody would read it. Each scenario is declared as one of:

- `required`: a failure fails the build.
- `expected-fail`, with an issue link: a failure is reported but does not fail the build. If it starts passing, the run says so and the scenario must be promoted to `required` in the next change.

A scenario moves from `required` back to `expected-fail` only in a reviewed change of its own. Agents must not do it to get a build through.

### 3.9 Scenario list

A check must observe the result from outside, usually through a second bot. "The call returned success" is not a check: about 20 of Welkin's capabilities returned made-up success in November.

| Area | Check | Becomes possible with |
|---|---|---|
| Login | Bot logs in, sees the region, logs out; a second bot sees it arrive and leave | now; leaving needs 2.9 |
| Communication | Bot A speaks, whispers and shouts; bot B hears each only within range | now |
| Communication | Instant message from A to B | now |
| Movement | Walk, run, jump, fly and land; B sees A at the expected position | now |
| Objects | Rez, move, recolour and delete a prim; B sees each step | now |
| Persistence | A prim and a terrain edit survive a restart; a deleted prim stays deleted | 3.1 for deletion |
| Physics | A dropped prim falls about 4.9 m in the first second | 7.1 |
| Physics | An avatar stands on a prim floor and is stopped by a prim wall | 7.3, 7.4 |
| Scripts | A script says a line on touch and keeps its counter after a restart | 8.5, 8.6 |
| Inventory | Create, rename, move and delete items; correct after relog | 4.1 |
| Travel | Teleport and walk between two regions | Phase 6 |
| Stability | Memory and frame time stay level over a round | 1.4 for metrics |

### 3.10 Results

Every run writes a JSON report with the commit, scenario, outcome, timings and server log excerpt. The commit status shows the summary. A newly failing scenario opens one issue; repeats add to it, and it closes when the scenario passes again.

## 4. Autonomous work

When Welkin is adopted into the agent factory, issues opened here are part of its queue. Owner decision, 2026-12-23: the factory may merge any work that passes every check, including work marked high risk. That replaces the "produces PRs, never merges" rule in `welkin-recovery` section 7.3 for the factory only.

The checks are then the only thing between a mistake and `main`, so the factory is not switched on for this repo until all of these hold:

1. The gate scenarios are required checks on `main`.
2. The factory cannot change scenarios, their `required` state, CI workflows or the deploy script. Changes to those need the owner or Claude.
3. For work marked high risk, a test that fails before the change and passes after it is itself a required check.
4. An automated review of the full diff is a required check, and a review with an empty diff counts as failed.

## 5. Security

- Private network only. The registry, the admin call and the grid's private service port are not reachable from outside it.
- `AllowCreateUser` is off. Accounts are created from the console, and bot passwords are secrets on the machine that runs the bots.
- Containers run rootless, with a read-only root filesystem and only the data directory writable.
- The deploy script accepts only images from the project's registry, by digest.

## 6. To prove before building the rest

1. `Notify=healthy` with a health check inside an unprivileged container guest: does a build that never becomes healthy make `systemctl start` fail within the timeout? The Podman manual describes the parts but not the combination.
2. A viewer on a second machine can log in, move and chat when `ExternalHostName` is set. List every `localhost` address that stops it.
3. Whether the project's Gitea version cancels an older run when a newer commit lands. The pages read did not say. If not, the host's "newest wins" rule is enough.

## 7. Sources

Read 2026-12-23.

- Podman auto-update: rollback, and why readiness must be signalled. <https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html>
- Quadlet `Notify=healthy` and `AutoUpdate=`. <https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html>
- Gitea Actions compared with GitHub Actions: fork pull requests and `environment`. <https://docs.gitea.com/usage/actions/comparison>
- Gitea Actions secrets. <https://docs.gitea.com/usage/actions/secrets>
- Securing Forgejo Actions deployments (search summary only). <https://forgejo.org/docs/latest/admin/actions/security/>
- OpenSimulator's own load-test bot, `pCampBot`, whose behaviours (physics, teleport, grab, inventory download) informed the scenario list (search summary only). Source: `OpenSim/Tools/pCampBot` in the OpenSimulator tree.
