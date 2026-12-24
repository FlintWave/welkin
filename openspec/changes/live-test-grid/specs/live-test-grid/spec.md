## ADDED Requirements

### Requirement: Automatic deployment of main
The test grid SHALL run the newest commit on `main` that passes its checks, and SHALL be updated without manual steps.

#### Scenario: Commit lands
- **WHEN** a commit lands on `main` and its CI checks pass
- **THEN** the test grid restarts into a build of that commit and reports the commit in its health response

#### Scenario: Several commits land during a deployment
- **WHEN** more commits land while a deployment is running
- **THEN** the grid next deploys the newest of them and marks the others as skipped

### Requirement: Rollback
The test grid MUST return to the previous build and its data when a new build does not become healthy or fails a required gate scenario.

#### Scenario: Build never becomes healthy
- **WHEN** a new build does not report healthy within the time limit
- **THEN** the previous image and the snapshot taken before the deployment are restored, and the failed commit is marked as failed

#### Scenario: Gate scenario fails
- **WHEN** a new build is healthy but a required gate scenario fails
- **THEN** both services return to the previous build together

### Requirement: Restart notice
The region SHALL warn logged-in people before a planned restart.

#### Scenario: Person online
- **WHEN** a deployment is ready and at least one account not marked as a bot is online
- **THEN** the region announces the restart at 2 minutes, 1 minute and 10 seconds before it happens

#### Scenario: Only bots online
- **WHEN** a deployment is ready and every online account is marked as a bot
- **THEN** the restart begins without a countdown

### Requirement: Scenarios observe results
Each bot scenario MUST confirm its result from data received by a client, not from the success of the request that caused it.

#### Scenario: Server fakes success
- **WHEN** the server acknowledges a chat message but does not deliver it to a second bot in range
- **THEN** the chat scenario fails

### Requirement: Declared scenario state
Each scenario SHALL be declared either `required` or `expected-fail` with an issue link.

#### Scenario: Expected failure starts passing
- **WHEN** an `expected-fail` scenario passes
- **THEN** the report lists it as ready to become `required`

#### Scenario: Missing link
- **WHEN** a scenario is declared `expected-fail` with no issue link
- **THEN** the scenario runner refuses to start and names the scenario

### Requirement: Reported results
The result of every run SHALL be attached to the commit it tested, and a newly failing scenario SHALL open exactly one issue.

#### Scenario: Same failure twice
- **WHEN** a scenario fails in two consecutive runs
- **THEN** one issue exists for it, holding both reports

### Requirement: Private network only
The test grid MUST NOT be reachable from the public internet while circuits and capabilities are unauthenticated.

#### Scenario: Outside connection
- **WHEN** a client outside the private network tries the login, service or UDP ports
- **THEN** no connection is made
