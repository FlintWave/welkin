# Tasks: live test grid

Each box is one branch and one PR. Tick it only with an `Evidence:` line, as in `welkin-recovery`.

## 1. Prove the approach

- [ ] 1.1 Test host created as its own guest with memory and CPU limits, private network only
- [ ] 1.2 Spike: a Quadlet unit with `Notify=healthy` whose build never becomes healthy fails to start within the timeout on that host
- [ ] 1.3 Run Welkin there by hand and log in with a viewer from a second machine; list every address that stops it

## 2. Make Welkin deployable (needs `welkin-recovery` 0.1, 0.9, 0.10, 0.13)

- [ ] 2.1 Addresses sent to viewers come from `ExternalHostName` for everything found in 1.3
- [ ] 2.2 `/health` reports the commit the binary was built from
- [ ] 2.3 Region admin call: online count without bots, announce, save and shut down (HIGH RISK: security)
- [ ] 2.4 Accounts can be marked as bots

## 3. Build and deploy

- [ ] 3.1 CI workflow that runs only on pushes to `main`, builds the image and pushes it by commit
- [ ] 3.2 Quadlet units for both services, rootless, read-only root filesystem
- [ ] 3.3 Deploy script: newest image by digest, countdown, clean stop, snapshot, start, health check (HIGH RISK: persistence)
- [ ] 3.4 Rollback of image and data together, tested with a build that never starts and one that fails a gate scenario (HIGH RISK: persistence)
- [ ] 3.5 Keep ten snapshots and three images; stop and report when disk space is low

## 4. Scenario runner (needs `welkin-recovery` 0.11)

- [ ] 4.1 Runner on top of RealmWalker: parallel scenarios, own accounts and land, clean-up, time limits, JSON report
- [ ] 4.2 `required` and `expected-fail` states, with a check that rejects a missing issue link
- [ ] 4.3 Gate set: login, chat with range, instant message, movement, prim rez and edit, each seen by a second bot
- [ ] 4.4 Gate set runs on the throwaway grid in CI and is a required check on `main`
- [ ] 4.5 Gate set runs after each deployment and decides keep or roll back
- [ ] 4.6 Live set: persistence across restart, physics, scripts and stability, declared `expected-fail` where the feature is missing

## 5. Results

- [ ] 5.1 Commit status and stored report for every run
- [ ] 5.2 One issue per newly failing scenario, closed when it passes
- [ ] 5.3 Notification hook for failed deployments
- [ ] 5.4 Operator page: how to log in, reset the world, pause deployments and read results

## 6. Ready for autonomous work

- [ ] 6.1 The four conditions in `design.md` section 4 hold, each shown by an attempt that was refused
