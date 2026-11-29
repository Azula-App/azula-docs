## ADDED Requirements

### Requirement: Sends Report Delivery Only Once Established
A send SHALL be reported as sent only once delivery is established: the connection it went out on outlived the peer's admission window without the peer ending it, and, for a one-shot command, the peer acknowledged its bytes before the command exited. A send the peer refused by closing the session SHALL enter the usual delivery chain (relay, then local mailbox) and SHALL be reported as refused, distinct from queued.

#### Scenario: Peer closes the session pending approval
- **WHEN** `send_message` targets a device whose app closed the session because it is awaiting approval on the phone
- **THEN** the message is not reported as sent, and it enters the delivery chain for later delivery

#### Scenario: Refused is distinguishable from offline
- **WHEN** a caller compares a send to a peer that closed the session against a send to a peer that is simply unreachable
- **THEN** the two are reported as different outcomes, not collapsed into one

#### Scenario: One-shot command exits after delivery
- **WHEN** a one-shot `azula message send` writes to a device that accepts the session
- **THEN** the command exits only after the device has acknowledged the message, and the device receives it

### Requirement: Hung-Up Peers Read As Disconnected
A connection whose reader has ended SHALL be marked disconnected, so later sends, `status` and `watch` show that the peer hung up rather than that it is still connected.

#### Scenario: Hung-up peer is no longer shown connected
- **WHEN** a connected device's stream ends
- **THEN** that device is marked disconnected, and `status` and `watch` reflect that
