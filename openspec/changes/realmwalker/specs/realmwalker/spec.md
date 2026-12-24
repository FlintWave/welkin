## ADDED Requirements

### Requirement: Session lifecycle
RealmWalker SHALL log an account in to an OpenSimulator-compatible grid, keep the session alive and log it out, without a viewer or a display.

#### Scenario: Login and logout
- **WHEN** a client logs in with valid credentials and later logs out
- **THEN** it has non-nil agent and session identifiers while connected, and reports itself disconnected afterwards

#### Scenario: Wrong password
- **WHEN** a client logs in with a wrong password
- **THEN** login returns a login failure, not a connected client

### Requirement: Events come from the server
RealmWalker SHALL report chat, objects, movement and teleports as events built from data the server sent, so that a test can check what a client really received.

#### Scenario: Two clients in one region
- **WHEN** one client speaks on the public channel within range of another
- **THEN** the second client receives a chat event with the message and the speaker's name

### Requirement: Independent clients
Several RealmWalker clients SHALL run in one process, each with its own session, socket and events.

#### Scenario: One client leaves
- **WHEN** one of two connected clients logs out
- **THEN** the other stays connected and keeps receiving events
