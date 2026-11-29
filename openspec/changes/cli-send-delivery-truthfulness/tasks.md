All work lands in `azula-cli` unless option (c) in `design.md` is chosen, in
which case `azula-app` is involved too. Create a worktree first —
`git -C azula-cli worktree add ../.worktrees/azula-cli--cli-send-delivery-truthfulness -b cli-send-delivery-truthfulness`
— per the Conventions in `openspec/project.md`; never switch branches in the
shared checkout.

**Group 1 gates the rest.** Decision 2 in `design.md` is deliberately
unresolved: the test in 1.1 measures what is actually observable, and that
result picks the mechanism. Do not implement the send path before it.

## Evidence, 2026-11-29 (found while recording a Play demo on the Pixel 10a)

With azula-cli bf7b7be and the app at azula-app 916ef3a (`app.azula.dev`),
from a throwaway CLI identity paired with the app:
- A one-shot `azula message send` or `azula file send` prints `ok`, but the
  CLI drops its endpoint about 1 ms after connecting (iroh logs "Endpoint
  dropped without calling Endpoint::close"), and nothing reaches the app. The
  phone logs `acceptNext failed: timed out`.
- Whenever the CLI dialed the phone, the phone closed the connection within
  about 60 ms. It worked when the phone dialed the CLI's `start_pairing` link
  (`azula mcp`), which is how the demo was made.
So a one-shot verb can lose a message even with no pending invitation, from
the process exiting before the stream is delivered.

## 1. Establish what is observable, then pick the mechanism

- [x] 1.1 Write the failing integration test: a peer that accepts a dial then
      immediately closes the stream (the app's
      `InviteService.enqueuePending` behaviour) currently yields
      `SendOutcome::Sent`. Assert the outcome that *should* be reported.
      (`src/core/delivery.rs` tests, real iroh endpoints: app-style and
      close-style refusals, the one-shot process exit, a refused mailbox flush,
      and a refusing relay all failed on ff75cc6 and pass now.)
- [x] 1.2 From that test, determine whether the close is detectable on the
      first `send_message` after it, or only after `reader_loop` observes the
      end. Record the answer in `design.md` — it decides whether the refused
      status is reliable on the first attempt.
      (Only through the reader's end, ~1 RTT + app processing after `Hello`;
      writes and QUIC acks never show it — design.md "What is observable".)
- [x] 1.3 Resolve Decision 2 (stream liveness / await `Hello` / new protocol
      frame) against that evidence and the state of
      `invitations-legacy-sunset`. Record the choice and rationale in
      `design.md` before writing the send path.
      ((a) as admission window + acknowledgement; (b) needs an app change too —
      design.md Decision 2.)

## 2. Connection liveness

- [x] 2.1 Mark a device disconnected when its `reader_loop`
      (`src/core/device.rs:151`, `173`) ends: clear `connected` and the send
      handle. `connect_device` sets `connected = true` optimistically
      (`src/core/device.rs:159`) and nothing resets it today. This is
      independent of 1.3 and can land first.
- [x] 2.2 Test that a device whose stream ends stops reading as connected in
      `status` and `watch`, and that `ensure_device`
      (`src/core/mod.rs:584-611`) re-dials it on the next send rather than
      failing.
      (Both done by `cli-device-presence`, azula-cli 0.3.1: `connection_ended()`
      on either reader, plus a presence loop that redials without a send.)

## 3. Truthful send outcome

- [x] 3.1 In `core::send_message` (`src/core/mod.rs:663-666`), stop returning
      `Sent` on write completion alone, using the mechanism chosen in 1.3.
      (`SessionCore::confirm` → `delivery::{await_admission,
      finish_and_confirm}`; one-shot verbs end with `SessionCore::close`.)
- [x] 3.2 Ensure a send that fails that check falls into the existing
      relay → mailbox chain rather than being dropped, so the message is
      still delivered once the peer admits the session.
      (`deliver_later`; dial-flushed mail now cleared only once admitted —
      `queued_mail_flushed_into_a_refused_connection_is_kept`.)
- [x] 3.3 Add a `SendOutcome` variant distinguishing "peer refused the
      connection" from "peer unreachable, queued".
      (`SendOutcome::Refused`, plus `SayOutcome::Refused` for `say`.)
- [x] 3.4 Surface it in `message::send` (`src/cli/message.rs:53-67`): replace
      the bare `ok` on the human line, and add the third `--json` status.
      (`sent to '<d>'` / unchanged queued line / `not delivered: …`; `--json`
      `status` `sent|queued|refused`, all exit 0.)
- [x] 3.5 Check the MCP tool's result mapping in `src/mcp.rs` reports the new
      outcome — it shares `core::send_message` via cli-surface's "CLI and MCP
      Share One Core", but confirm rather than assume it inherits.
      (It lives in `src/bridge/tools.rs` and did not inherit; now
      `send_message_text` — `send_message_tool_reports_a_refusal_as_not_delivered`.)
- [x] 3.6 Check whether `try_deliver_via_relay` (`src/core/mod.rs:678`) has
      the same optimistic-report problem — a relay that accepts and drops
      should not read as success (design open question).
      (It did; same check now, falls through to the local mailbox —
      `a_relay_that_refuses_the_session_does_not_take_the_message`.)

## 4. Verification

- [x] 4.1 Tests: peer-closed stream reports not-delivered and enters the
      chain; the three `--json` statuses are distinguishable; an ordinary
      offline send still reports queued exactly as before.
      (`core::delivery` tests, `cli::message::tests::the_three_send_outcomes_are_distinguishable`,
      existing `send_message_falls_back_to_local_mailbox_when_no_relay_is_known`.)
- [x] 4.2 `cargo test --workspace` and
      `cargo clippy --workspace --all-targets` clean, per
      `openspec/specs/testing/`.
      (564 passed / 4 ignored across the workspace; clippy `-D warnings` clean.)
- [x] 4.3 On hardware: pair a phone, leave the request unapproved, and send a
      message from the CLI. Confirm the CLI does not report success and that
      the message arrives once the request is approved. This is the bug as
      originally observed.
      - 2026-11-29, Pixel 10a with `app.azula.dev` (azula-app main + a test
        build) and a CLI built from azula-cli 48a9ea6, using throwaway CLI
        identities (isolated HOME and `AZULA_*_DIR`, no machine key, so each
        session pairs on its own). The phone's 1 h invite was saved with
        `azula pair`.
      - Unapproved: the one-shot `azula message send` from session `cli`
        printed `not delivered: 'pixel10a' closed the connection without
        accepting this session; queued for delivery once it does (pair or
        approve this session on the device)` in 1.8 s. `--json` printed
        `{"device":"pixel10a","status":"refused"}`; exit 0 both times. The
        two messages were in the local mailbox, and the app showed nothing.
      - Approved: `azula mcp --session cli` → `start_pairing`, opened in the
        app. The conversation opened (direct, 11 ms) with both queued
        messages already in it, and the mailbox file was gone.
      - Approved session, one-shot each:
        - `message send` printed `sent to 'pixel10a'` and exited after 1.3 s;
          `--json` printed `"status":"sent"`.
        - `file send --caption …` printed `sent 'a43.txt' (text/plain,
          45 bytes) to 'pixel10a'` (exit 0, 1.25 s); `--json` printed
          `"status":"sent"`.
        - All four arrived in the app: two messages, and two `a43.txt · 45 B`
          attachments, the first with its caption.
      - A second identity, paired but never approved: `file send` printed
        `error: 'b.txt' was not delivered: 'pixel10a' closed the connection
        without accepting this session (pair or approve it on the device,
        then send again)` and exited 1. With `--json` it printed nothing on
        stdout (the same error on stderr, exit 1).
- [x] 4.4 Run the `doc-examples` skill — the `message send` result line is a
      published surface and its output text changes.
      (Release build: static checker clean, 26 blocks / 10 examples; run.sh
      9/10 — `qr-ticket` fails independently of this change (qr/link code
      untouched): azula-cli 6aaa440 encodes a complete link in `azula qr`, the
      example still expects a rejection. `message send` output is not
      published.)
- [x] 4.5 Add a release-notes entry per `openspec/specs/release-notes/`: a
      command that used to print `ok` can now report not-delivered, which is
      user-visible and may affect scripts.
      - 2026-11-29: the release-notes spec covers azula-app's CHANGELOG only,
        and azula-cli has no changelog file, so the entry goes into the next
        azula-cli tag's message, which is its release notes. Text:
        Fixed: `azula message send`, `file send` and the `ui` verbs no longer
        exit before their data reaches the device; a device that closes a
        session it hasn't accepted no longer counts as delivered, and the
        message is queued (relay, else local mailbox). Changed: `message send`
        prints `sent to '<device>'` instead of `ok` and reports a refusal as
        `not delivered: ... queued`; `--json` adds `"status": "refused"`
        (all exit 0); `file send` to a refusing device exits 1.
