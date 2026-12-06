Group 1 comes first. Groups 2 and 3 depend on it, and group 4 depends on an
azula-cli release containing groups 1–3. Group 5 can start once the CLI
surface in 3 is settled.

## 1. Guest worker (azula-cli `vm/guest`)

- [ ] 1.1 A `/proc/net/tcp{,6}` parser that returns LISTEN entries (state `0A`) with uid, address, port and inode, filtered to the run-as uid and to wildcard or loopback addresses (design D3). Verify with unit tests over fixture files: IPv4 and IPv6, a root listener on 3128, a `127.0.0.53:53` resolver, and a non-loopback bind, each kept or dropped as D3 says.
- [ ] 1.2 The `tcp` request: look up a matching listener, connect to `127.0.0.1` or `::1`, reply `connected` or `error` (`not_listening`, `busy` past 256, `bad_request`), then splice raw bytes with half-close. Verify with a guest integration test that runs as non-root: a job's `python3 -m http.server` answers through `tcp`, a port nobody listens on gives `not_listening`, and a server that closes first ends the stream.
- [ ] 1.3 The `ports` request, one-shot and with `watch` (polling once a second only while a watcher is connected), plus best-effort attribution of `pid`, `cmd` and `job` (D3–D4). `ping` gains `features: ["tcp","ports"]`. Verify with integration tests: a watcher sees a job's port appear and, within 2 s of `cancel_job`, disappear; attribution names the job.
- [ ] 1.4 `vm/README.md` §1 documents the raw-after-`connected` exception, and §2 adds `tcp`, `ports` and `ping.features`. Verify the §1 test vector still passes in the Rust codec test.

## 2. Broker (azula-cli `src/compute/broker.rs`)

- [ ] 2.1 Forward `tcp` and `ports` under `OP_EXEC` and the VM check. Drop `watch` from a client's `ports`. Verify with broker unit tests over a fake worker: a grant without `exec` gets `forbidden`, and a grant for another VM gets `forbidden`.
- [ ] 2.2 Multi-stream `tcp` connections: after a `tcp` first request, accept further bi-streams that each carry one `tcp` request without `hello`. Anything else gets `bad_request`. Revocation closes the connection. Verify with unit tests: three sequential and two concurrent streams on one connection, a non-`tcp` second stream, and revocation mid-stream.
- [ ] 2.3 `welcome.features` gains `"tcp"`, and `vm/BROKER.md` documents 2.1–2.3. Verify with the existing welcome test, updated.

## 3. Client (azula-cli `src/compute/client.rs`, `src/cli/compute_cmd.rs`)

- [ ] 3.1 `azula compute forward [--vm] [--bind] [--reconnect] [LOCAL:]PORT…` (D7): bind first, dial once, check `features`, one bi-stream per accepted socket, redial on the next accept after a drop, and warn on a non-loopback `--bind`. Verify with client tests against an in-process broker and worker: `curl` through a forward, `3000:8080` mapping, exit 125 against a broker without `tcp`, and recovery after the connection is killed.
- [ ] 3.2 `azula compute ports [--vm] [--json]`. Verify with a CLI test of the table and JSON shapes.
- [ ] 3.3 `vm/e2e/cloud.sh` gains a step: start `python3 -m http.server` detached, `compute ports` shows it, `compute forward` and `curl` return the page, then cancel the job. Verify `cloud.sh` ALL PASS relay-only from a Claude Code cloud sandbox against a Mac host and against the phone.

## 4. Phone localhost (azula-app `vmhost-real`)

- [ ] 4.1 A Kotlin header-only frame codec (write one frame, read one header frame) with the `vm/README.md` §1 test vector. Verify with a unit test in `vmhost-real/test`.
- [ ] 4.2 The `PortPublisher` decision logic: given successive `ports` snapshots, suppressions and bind results, it says which ports to open, close and notify about (D5). That covers ports below 1024 skipped, same-port only, "in use" without **Open**, suppression keyed on (port, inode), the setting turned off, and the watch dropping (close all). Verify with unit tests with injected binders, like `AwakeKeeperTest`.
- [ ] 4.3 Wire it into `HostService`: start after Ready using a direct `connectVsock(1024)` (not through `Bridge`), with `features` gating, loopback `ServerSocket`s on `127.0.0.1` and `::1`, and `Splice.run` per connection. Stop it in `stopAll`. Verify on the Pixel: a job's `python3 -m http.server 8080` loads at `http://localhost:8080` in Chrome on the phone within 5 s, and stops being served within 5 s of `compute cancel`.
- [ ] 4.4 The "Guest ports" notification channel, with per-port notifications (**Open** and **Close**), and the hosting setting "Open job ports on this phone" (default on). Verify with a Maestro flow on the emulator or Pixel: the notification appears, and **Open** shows the page.
- [ ] 4.5 Device checks on the Pixel: (a) from another device on the same Wi-Fi, `curl http://<phone-ip>:8080` is refused; (b) with another app holding `127.0.0.1:8080`, the notification says "in use"; (c) the idle-sleep check from `compute-host-idle-sleep` (no job, screen off, unplugged, setting on) still shows the phone suspending, with current within 10% of a run with the setting off. Record the numbers here.
- [ ] 4.6 Bump `vmhost.version` to the azula-cli release containing groups 1–3. Verify that an already-provisioned VM reinstalls `azula-guest` at the next boot (`ping` reports `ports`) and that phone localhost then works without reprovisioning.

## 5. Docs (azula-site, azula-docs)

- [ ] 5.1 azula.app `/docs/compute`: a "See a server your job started" section covering `compute ports` and `compute forward`, and phone localhost with its exposure note (any app on the phone can reach an open port; the setting turns it off). Verify with the `doc-examples` skill: every documented `azula compute forward|ports` invocation validates against the CLI's help.
- [ ] 5.2 `/llms.txt` (`src/lib/llms.ts`): the agent recipe uses `compute forward` instead of a public tunnel to check a server. Verify `llms.test.ts` passes.
- [ ] 5.3 On archive: update `openspec/specs/remote-compute/design.md` ("Android app host" and "Known limits") to point at this change. Verify `openspec validate --all --strict` passes.
