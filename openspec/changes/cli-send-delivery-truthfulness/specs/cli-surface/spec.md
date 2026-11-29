## ADDED Requirements

### Requirement: Message Send Reports Its Delivery Status
`azula message send --json` SHALL report a `status` of `sent` for a message delivered to a live peer, `queued` for one held for later delivery, and `refused` for one the peer turned away by closing the session. A caller SHALL be able to tell the three apart without parsing human-readable text. The human-readable line SHALL name the outcome instead of a bare `ok`.

#### Scenario: Script distinguishes delivery outcomes
- **WHEN** a script runs `azula message send --json` against a device that closed the session without accepting it
- **THEN** the emitted object's `status` is `refused`, distinct from both `sent` and `queued`

#### Scenario: Delivered message
- **WHEN** `azula message send` reaches a device that accepts the session
- **THEN** it prints `sent to '<device>'`, and `--json` reports `"status": "sent"`
