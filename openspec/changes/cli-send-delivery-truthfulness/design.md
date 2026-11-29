## Context

Two facts in `azula-cli` combine into a false success report:

- `core::send_message` (`src/core/mod.rs:663-666`) writes four frames to the
  QUIC send stream and returns `SendOutcome::Sent`. Nothing is read back;
  there is no ack in the protocol.
- `connect_device` (`src/core/device.rs:131-164`) sets `conn.connected = true`
  after a successful dial and a `Hello` write, without waiting for a reply,
  and no code path ever sets it back to `false`. `reader_loop`
  (`src/core/device.rs:151`, `173`) just returns when the stream ends.

On the app side, `InviteService.enqueuePending` closes an incoming stream
when a pending request from that endpoint id already exists:

```kotlin
if (pending.any { it.endpointId == endpointId }) {
    scope.launch { runCatching { stream.close() } } // already have one from this peer
    return
}
```

So a session awaiting approval on the phone gets its stream closed, the CLI
never notices, and `azula message send` prints `ok`.

(Correction found at apply time: the CLI dials the app on the **LLM** ALPN,
and `enqueuePending` is reached only on the CHAT ALPN. A CLI session the app
will not admit — its machine root is not a contact — is turned away in
`ConnectService.handleStrangerConnection`, which calls `inc.stream.close()`.
Both paths end in `IrohP2pStream.close()`, which is `IrohStream.finish()` and
nothing else: the app finishes its own half, never reads again, and leaves its
receive half and the connection alive until the Kotlin object is collected.)

The 2026-11-29 hardware evidence (azula-cli bf7b7be, azula-app 916ef3a) added a
second, independent way to lose a send: a one-shot `azula message send` or
`azula file send` printed `ok` and dropped its endpoint about 1 ms after
connecting (iroh: "Endpoint dropped without calling `Endpoint::close`"), before
the bytes were on the wire, and the phone logged `acceptNext failed: timed
out`. Both are this change's bug.

### What is observable, and when (tasks 1.1–1.2)

Measured by in-process tests with real iroh endpoints
(`azula-cli/src/core/delivery.rs`; a stub peer that reads `Hello` then
finishes its half, as the app does, or closes the connection, as a relay or
peer bridge does):

- **The first send cannot see a refusal at write time.** On localhost the
  writes complete ~10–20 µs after the connection is attached; the refusal
  reaches the session's reader 3–4 ms later with no peer processing at all, and
  ~63–70 ms later with a 60 ms stand-in for the network round trip plus the
  app's processing (the hardware figure).
- **Writes never see an app-style refusal.** Because the app's receive half
  lingers, a write *after* the refusal still succeeds.
- **QUIC's acknowledgement does not separate refused from delivered.**
  `finish()` then `stopped()` reports every byte acknowledged (`Ok(None)`)
  against the app-style refusal — the app's QUIC stack takes the bytes whether
  or not the app reads them — and also against a peer that closes the whole
  connection, because the stack acknowledges before the application decides.
- **The one sign is the end of the session's own receive half** (EOF for the
  app; a peer-initiated connection close for a relay or peer bridge), about one
  round trip plus the peer's processing after `Hello`. The reader loop
  (Decision 1) observes it; nothing else does.
- **The one-shot loss is what the acknowledgement does answer.** A process
  that finishes, awaits `stopped()`, and closes the endpoint before exiting
  has its bytes on the peer; one that drops the endpoint after writing does
  not (`a_one_shot_send_reaches_the_peer_before_the_process_exits` failed on
  the unchanged code with nothing received).

The constraint that shapes every option below: **there is no ack, and no
`pending`/`denied` frame in `src/proto.rs`.** The app signals refusal by
closing the stream and nothing else. Truthfulness has to be inferred from
transport behaviour, or the protocol has to grow a signal.

## Goals / Non-Goals

**Goals:**

- `azula message send` and the MCP `send_message` tool never report delivery
  they have not established.
- A refused message still gets delivered when possible — it enters the
  relay → mailbox chain rather than being dropped.
- A caller can distinguish refused from queued-offline without parsing prose.
- A peer that hung up stops reading as connected across `status` and `watch`.

**Non-Goals:**

- Pairing defaults and registry keying — `cli-naming-and-registry-keying`.
- Changing the delivery chain itself (relay, then mailbox) or the mailbox
  format. Only what counts as delivered changes.
- Retry-on-approval. The mailbox already covers deferred delivery; a retry
  loop would risk duplicates.

## Decisions

### 1. Mark a device disconnected when its reader loop ends

Independent of the mechanism chosen in Decision 2, and worth doing on its
own: when `reader_loop` ends (EOF, reset, or error), clear `connected` and
the send handle. Today's forever-connected state misreports `status` and
`watch` as well as `send`, and it is the reason a refused peer looks live on
the next call.

### 2. How delivery is established — **resolved: (a), as an admission window plus acknowledgement**

**Decision (2026-11-29).** A send counts as delivered once the connection it
went out on has outlived its *admission window* without the peer ending it,
and — from a one-shot verb — once the peer has acknowledged every byte:

- **Admission window.** When this session attaches a connection it dialed,
  it records `admitted_at = now + 2 × RTT + 500 ms` (`ADMISSION_GRACE`; RTT
  from the selected path, 250 ms if unknown). A connection the peer dialed in
  is admitted on arrival — dialing us is admitting us. A send waits until
  `admitted_at` (returning early if the reader sees the connection end) and is
  delivered only if that same connection is still live. The reader records how
  it ended: the peer ending it (EOF, reset, or a peer close) is **refused**;
  anything else (timeout, local close) is **lost**. A connection that has
  been up longer than its window costs a send nothing.
- **One-shot verbs** (`message send|recv`, `file send`, `ui render|update|
  delete`) run a one-shot session: after the window, the send finishes the
  stream and awaits `stopped()` (10 s bound) before reporting, and every verb
  ends with `SessionCore::close()`, which does the same for each live
  connection (5 s bound, concurrently) and then `Endpoint::close()`. The order
  matters: finishing *before* the window would let a peer that closes once it
  has read to the end (a relay, a peer bridge) look like a refusal; after the
  window, such a close counts as delivered. `azula mcp` (stdio) also closes this
  way when its client hangs up. Long-lived sessions never finish a stream they
  mean to keep.
- **Queued mail.** A dial still writes the mailbox ahead of anything else (so
  order holds) but clears it only once that connection is admitted — and, in a
  one-shot session, acknowledged — removing exactly the frames it wrote
  (`mailbox::remove_delivered`). Clearing on the write had lost queued mail to
  every refused connection.
- **The relay hand-off** gets the same check (task 3.6): a relay that does not
  know the session's root reads `Hello` and closes, so a write that only
  succeeded locally now falls through to the local mailbox.

**Why.** It is the only option that needs no app change. Option (b) turned out
not to be available as described: the app sends *nothing* on an inbound
connection it admits (no `Hello` — mcp-bridge's Hello-reply requirement is the
CLI's obligation when the *app* dials in, not the reverse — and a `RelayHint`
only when a relay is known), so awaiting a reply would need an app release just
like (c). And the measurements above rule out the transport acknowledgement as
the separator on its own; it closes the one-shot loss, not the refusal.

**What it does not guarantee.** The window is inferred from the absence of a
refusal, not a positive admission signal. The app decides synchronously on
reading `Hello` (~60 ms after connect on hardware), well inside the window, but
an app that took longer than 2 × RTT + 500 ms to refuse would be reported as
delivered once; the next send sees the ended connection (Decision 1). A causal
guarantee needs a positive signal from the app — an admission or ack frame,
i.e. option (c) or an app-sent reply — which is a protocol change for Sal to
decide on separately.

The options as originally laid out, in increasing cost and precision:

**(a) Stream liveness.** After writing the frames, confirm the peer has not
stopped the stream, and treat the reader-loop disconnect from Decision 1 as
the backstop. Stays inside azula-cli, needs no app release, and fixes the
stale-`connected` misreport for free.
*Cost:* QUIC buffers writes, so a stream closed microseconds earlier can
still accept bytes locally. This narrows a systematic misreport to a race
rather than eliminating it — the first send after a close may still report
optimistically, with the next call correct. Whether that race is observable
in practice is the open question below, and it must be answered by test
before the refused status is promised in the JSON contract.

**(b) Await the peer's `Hello` reply.** `mcp-bridge` already requires that
"every accepted app connection (not peer-bridge connection) SHALL receive a
`Hello{name: own_name}` frame in reply" — and a connection closed at
`enqueuePending` never sends one. That makes the reply a positive admission
signal rather than an inference.
*Cost:* the same requirement exempts peer-bridge connections, and legacy
clients admitted under the still-open `--allow-legacy` hatch may not send it.
Making admission conditional on a frame that is legitimately absent would
break working setups, and a timeout fallback reinstates the optimistic answer
this change exists to remove. Becomes viable once
`invitations-legacy-sunset` closes the hatch — which is the argument for
sequencing this change after it.

**(c) Add a `pending`/`denied` frame.** The app tells the CLI why it closed.
The only option that yields a precise "waiting for approval on your phone"
message instead of a generic not-delivered.
*Cost:* crosses into azula-app, needs a wire addition, a lockstep release,
and a story for clients that do not send it — which is the same legacy
problem as (b), plus a release dependency.

### 3. Refused is reported distinctly from queued

Whichever mechanism lands, a refused send is not the same event as an
offline one. `SendOutcome` gains a variant, the human line replaces the bare
`ok`, and `--json` reports a third status. A script polling delivery needs to
tell "the phone is off" from "the phone is refusing this connection until you
approve it" — they call for different user action.

As landed: `SendOutcome::{Sent, Queued, Refused}` (and `SayOutcome::Refused`
for `say`). `azula message send` prints `sent to '<device>'`, `queued for
delivery to '<device>' (offline)` (unchanged), or `not delivered: '<device>'
closed the connection without accepting this session; queued for delivery once
it does (pair or approve this session on the device)`; `--json` reports
`"status"` as `sent`, `queued` or `refused`. All three exit 0 — a refused
message, like an offline one, is queued and delivered later. The MCP
`send_message` tool keeps `ok` for a delivered message and returns the
not-delivered text, as a successful call, for a refused one. `send_file`, which
has no queue, now fails (exit 1, `Operational`) when the device refuses or the
bytes are never acknowledged, instead of reporting `sent`. A failed write in
`send_message` now queues the message (and says why) instead of returning a
transport error.

Not changed here: the A2UI verbs (`ui render|update|delete` and their MCP
tools) still report on the write. They gain the graceful one-shot close, so
their bytes are no longer lost at exit, but not refusal detection — a follow-up
if wanted.

## Risks / Trade-offs

- **Option (a) leaves a race.** → Accepted deliberately: it converts an
  always-wrong report into an occasionally-late one, and Decision 1 makes the
  following call correct. Quantified by test before the contract promises the
  status. (Quantified: the refusal lands ~1 RTT plus the app's processing after
  `Hello`; the window is 2 × RTT + 500 ms, so the race needs an app that takes
  over half a second longer than the network to decide.)
- **Sends got slower where a connection is fresh.** A send on a connection
  dialed less than a window ago waits out the rest of it (≤ ~0.5–1 s); a
  one-shot verb also waits one round trip for the acknowledgement and the
  close. Measured end to end with the release binary against a second local
  azula process: 1.2–1.9 s per `message send`, both outcomes.
- **Marking disconnected on reader-loop end may flap.** A transient stream
  end could mark a device down that is about to reconnect. → `ensure_device`
  already re-dials on demand (`src/core/mod.rs:584-611`), so a flap costs a
  redial, not a lost message.
- **A newly honest CLI reports failures that were previously silent.** Scripts
  keying on `ok` will start seeing a non-success status where they saw none.
  → That is the point, but it is a behaviour change worth a release note.
- **Sequencing against `invitations-legacy-sunset`.** If that lands first,
  option (b) becomes materially better and this design should be revisited
  rather than implemented as-is.

## Migration Plan

1. Decision 1 can ship on its own — it is a strict improvement with no
   contract change.
2. Resolve Decision 2 before implementing the send path. (Done: (a).)
3. If option (a): CLI-only, ship independently. (This is the path taken; no
   app release, no sequencing against `invitations-legacy-sunset`.)
   If (b) or (c): sequence after `invitations-legacy-sunset`, and for (c)
   coordinate the app release.
4. Release-note the reporting change: a command that used to print `ok` can
   now report not-delivered.

## Open Questions

- ~~**What is actually observable when the app closes at `enqueuePending`?**~~
  Answered in Context, "What is observable, and when": not at write time on
  the first send; only through the reader's end, ~1 RTT plus the app's
  processing later. The refused status is reliable on the first attempt
  because the send waits out the admission window for it.
- ~~Should this change wait for `invitations-legacy-sunset` so option (b) is
  on the table?~~ Moot: (b) needs an app change regardless (the app sends no
  reply on an admitted inbound connection).
- ~~Does the relay path have the same optimistic-report problem?~~ Yes — a
  relay that refuses the session closes after `Hello` and the write before it
  succeeded locally, so the message was lost while reported queued. It now
  gets the same check and falls through to the local mailbox
  (`a_relay_that_refuses_the_session_does_not_take_the_message`). A relay that
  admits the session and then fails to store is still invisible to the CLI.
- **Should the app send a positive admission signal?** The only way to make
  "delivered" causal rather than inferred. A protocol change (app + CLI), for
  Sal to decide.
