Group 1 comes first. Groups 2 and 3 depend on it, and group 4 depends on an
azula-cli release containing groups 1–3. Group 5 can start once the CLI
surface in 3 is settled.

## 1. Guest worker (azula-cli `vm/guest`)

- [x] 1.1 A `/proc/net/tcp{,6}` parser that returns LISTEN entries (state `0A`) with uid, address, port and inode, filtered to the run-as uid and to wildcard or loopback addresses (design D3). Verify with unit tests over fixture files: IPv4 and IPv6, a root listener on 3128, a `127.0.0.53:53` resolver, and a non-loopback bind, each kept or dropped as D3 says.
- [x] 1.2 The `tcp` request: look up a matching listener, connect to `127.0.0.1` or `::1`, reply `connected` or `error` (`not_listening`, `busy` past 256, `bad_request`), then splice raw bytes with half-close. Verify with a guest integration test that runs as non-root: a job's `python3 -m http.server` answers through `tcp`, a port nobody listens on gives `not_listening`, and a server that closes first ends the stream.
- [x] 1.3 The `ports` request, one-shot and with `watch` (polling once a second only while a watcher is connected), plus best-effort attribution of `pid`, `cmd` and `job` (D3–D4). `ping` gains `features: ["tcp","ports"]`. Verify with integration tests: a watcher sees a job's port appear and, within 2 s of `cancel_job`, disappear; attribution names the job.
- [x] 1.4 `vm/README.md` §1 documents the raw-after-`connected` exception, and §2 adds `tcp`, `ports` and `ping.features`. Verify the §1 test vector still passes in the Rust codec test.

Group 1 result: `vm/guest/src/{ports,portfwd}.rs`, parser unit tests, and nine Linux integration tests in `vm/guest/tests/ports.rs`, run as non-root in an OrbStack Debian container. `vm/README.md` §2.9–2.10 document the requests. Shipped in azula-cli 0.4.6.

## 2. Broker (azula-cli `src/compute/broker.rs`)

- [x] 2.1 Forward `tcp` and `ports` under `OP_EXEC` and the VM check. Drop `watch` from a client's `ports`. Verify with broker unit tests over a fake worker: a grant without `exec` gets `forbidden`, and a grant for another VM gets `forbidden`.
- [x] 2.2 Multi-stream `tcp` connections: after a `tcp` first request, accept further bi-streams that each carry one `tcp` request without `hello`. Anything else gets `bad_request`. Revocation closes the connection. Verify with unit tests: three sequential and two concurrent streams on one connection, a non-`tcp` second stream, and revocation mid-stream.
- [x] 2.3 `welcome.features` gains `"tcp"`, and `vm/BROKER.md` documents 2.1–2.3. Verify with the existing welcome test, updated.

## 3. Client (azula-cli `src/compute/client.rs`, `src/cli/compute_cmd.rs`)

- [x] 3.1 `azula compute forward [--vm] [--bind] [--reconnect] [LOCAL:]PORT…` (D7): bind first, dial once, check `features`, one bi-stream per accepted socket, redial on the next accept after a drop, and warn on a non-loopback `--bind`. Verify with client tests against an in-process broker and worker: `curl` through a forward, `3000:8080` mapping, exit 125 against a broker without `tcp`, and recovery after the connection is killed.
- [x] 3.2 `azula compute ports [--vm] [--json]`. Verify with a CLI test of the table and JSON shapes.
- [ ] 3.3 `vm/e2e/cloud.sh` gains a step: start `python3 -m http.server` detached, `compute ports` shows it, `compute forward` and `curl` return the page, then cancel the job. Verify `cloud.sh` ALL PASS relay-only from a Claude Code cloud sandbox against a Mac host and against the phone.
  - Done: the step is in `cloud.sh`, and the script passes in full relay-only from the Mac against the Mac host (twice, about 200 s). Also checked by hand on the Mac: the `ports` table names the job, `3000:8080` and `0:8080` forwards, 20 MB at about 70 MB/s direct, concurrent requests, the `--bind 0.0.0.0` warning, `not_listening`, a busy local port (exit 1). Against the phone, `compute ports` and `compute forward` through the phone's broker answered in 0.14 s per request.
  - Not done: a run from a real Claude Code cloud sandbox, against either host. That needs a cloud session, so Sal starts it.

## 4. Phone localhost (azula-app `vmhost-real`)

- [x] 4.1 A Kotlin header-only frame codec (write one frame, read one header frame) with the `vm/README.md` §1 test vector. Verify with a unit test in `vmhost-real/test`.
- [x] 4.2 The `PortPublisher` decision logic: given successive `ports` snapshots, suppressions and bind results, it says which ports to open, close and notify about (D5). That covers ports below 1024 skipped, same-port only, "in use" without **Open**, suppression keyed on (port, inode), the setting turned off, and the watch dropping (close all). Verify with unit tests with injected binders, like `AwakeKeeperTest`.
- [x] 4.3 Wire it into `HostService`: start after Ready using a direct `connectVsock(1024)` (not through `Bridge`), with `features` gating, loopback `ServerSocket`s on `127.0.0.1` and `::1`, and `Splice.run` per connection. Stop it in `stopAll`. Verify on the Pixel: a job's `python3 -m http.server 8080` loads at `http://localhost:8080` in Chrome on the phone within 5 s, and stops being served within 5 s of `compute cancel`.
  - Pixel 10a, `app.azula.dev`: the notification came about 0.3 s after the job started. The phone listened only on `127.0.0.1:8080` and `[::1]:8080`, Chrome loaded the directory listing, and the port closed within 1.5 s of `compute cancel`. `./check -m vmhost-real`: 152 tests pass.
- [x] 4.4 The "Guest ports" notification channel, with per-port notifications (**Open** and **Close**), and the hosting setting "Open job ports on this phone" (default on). Verify with a Maestro flow on the emulator or Pixel: the notification appears, and **Open** shows the page.
  - Checked on the Pixel with adb UI driving instead: **Open** launched Chrome on the page. **Close** suppressed the port until its listener changed. Turning the setting off closed every port and turning it on reopened them, each within about 0.3 s. The Maestro flow `e2e/android-host-ports.yaml` is written but has not been run.
- [x] 4.5 Device checks on the Pixel: (a) from another device on the same Wi-Fi, `curl http://<phone-ip>:8080` is refused; (b) with another app holding `127.0.0.1:8080`, the notification says "in use"; (c) the idle-sleep check from `compute-host-idle-sleep` (no job, screen off, unplugged, setting on) still shows the phone suspending, with current within 10% of a run with the setting off. Record the numbers here.
  - (a) Passed. `curl http://192.168.68.76:8080` from the Mac on the same Wi-Fi was refused while the phone served the port on loopback.
  - (b) Passed, on port 8081. While another process held `127.0.0.1:8081`, the notification said the port "is in use on this phone" and had no **Open**.
  - (c) Passed on 2026-12-07. The wake lock was released 60 s after the guest went idle, and the phone then dozed. With the proxy suspended about 65% of the time, the guest's CPU share was similar with the setting on (34.6%) and off (36.8%).
  - The current comparison ran as two back-to-back 2 h windows on the Pixel 10a with app.azula.dev 0.0.12: unplugged, screen off, hosting on, no job and no client, adb disconnected. The setting was switched in the app between them.
    - **Setting on:** 29.9 mA (3865 → 3805 mAh in 2 h 0 min 35 s).
    - **Setting off:** 31.7 mA (3802 → 3737 mAh in 2 h 3 min 3 s).
    - **Result:** on was 5.7% lower, within ±10%. batterystats' total discharge agrees (29.9 against 33.1 mA). The readings come in 2–5 mAh steps, so each figure is good to about ±2.5 mA.
  - Both windows looked alike apart from that.
    | | Setting on | Setting off |
    |---|---|---|
    | Awake | 8.0% | 8.8% |
    | App Wi-Fi traffic | 2.2 packets/s | 2.3 packets/s |
    | CPU: crosvm | 31 s | 30 s |
    | CPU: `:vmhost` | 4 s | 5 s |
    | CPU: main process | 4 s | 6 s |
    | Wi-Fi host wakeups | 1002 | 1070 |

    The off window had more traffic and wake locks from other apps, which accounts for its higher current. The standing ports watch runs over vsock, so it adds no Wi-Fi traffic and no wakeups.
  - Measured the same way, the `compute-host-idle-sleep` window of 2026-11-30 drew 28.7 mA (57.5 mAh in 2 h 0 min 4 s). This is in line with today's runs. That window's 25 mA figure came from batterystats' screen-off discharge, which is unreliable: it read 12 mAh for the 60 mAh "on" window here.
  - Two measurement traps, both handled in this run:
    - **adb reconnects on its own.** The Mac's adb server also holds an mDNS transport to the phone, which `adb disconnect <ip:port>` leaves up. A first attempt with that transport connected was thrown out: the phone was awake 39% of the time and drew 85 mA. In this run the script dropped every transport and checked from the Mac once a minute. adb came back 4 times in the on window and 7 times in the off window, each time for under a minute.
    - **The charge counter lags.** `dumpsys battery`'s Charge counter can be up to 40 minutes old. The figures here come from the `charge=` readings in `dumpsys batterystats --history` at the window edges.
- [x] 4.6 Bump `vmhost.version` to the azula-cli release containing groups 1–3. Verify that an already-provisioned VM reinstalls `azula-guest` at the next boot (`ping` reports `ports`) and that phone localhost then works without reprovisioning.
  - The first run failed. The seed's runcmd installed the new `azula-guest`, but the worker was already running the previous binary, and `systemctl enable --now` does not restart a running unit. Fixed in azula-cli `370fef0`: runcmd now restarts the worker and the proxy. The app's port watcher also keeps asking a worker that lacks `ports`/`tcp` (every 15 s) rather than giving up. On this phone, Ready came at 10.8 s from azula-provision's report, before cloud-init's runcmd finished at 18.8 s, so the watcher can ask the old worker first.
  - Re-verified on the Pixel along the real update path. The 0.4.5 seed, repacked with a fresh instance-id, ran the 0.4.5 worker on its second boot, and the watcher logged "no ports/tcp yet". Then the dev APK with the fixed seed went on. On its first boot, cloud-init stopped and restarted `azula-guest`, and the phone was "watching guest ports" at Ready. A job's `http.server` answered at the phone's `127.0.0.1:8080` and was refused after `compute cancel`. `vmhost.version` is pinned to 0.4.6, the release with this fix.

## 5. Docs (azula-site, azula-docs)

- [x] 5.1 azula.app `/docs/compute`: a "See a server your job started" section covering `compute ports` and `compute forward`, and phone localhost with its exposure note (any app on the phone can reach an open port; the setting turns it off). Verify with the `doc-examples` skill: every documented `azula compute forward|ports` invocation validates against the CLI's help.
- [x] 5.2 `/llms.txt` (`src/lib/llms.ts`): the agent recipe uses `compute forward` instead of a public tunnel to check a server. Verify `llms.test.ts` passes.
  - vitest passes 58/58. The doc-examples static check reports sync, lint and CLI surface all clean. The new block is recorded in `examples/illustrative.json`, since it dials a host. The `qr-ticket` example fails, but it fails on main's binary too, so the failure predates this change.
- [x] 5.3 On archive: update `openspec/specs/remote-compute/design.md` ("Android app host" and "Known limits") to point at this change. Verify `openspec validate --all --strict` passes.
  - Shipped in azula-cli 0.4.6 (2026-12-06). azula-app main pins 0.4.6, and phone localhost goes out in the next app release. Still open: 3.3's cloud-sandbox run, listed under "Known limits" in `specs/remote-compute/design.md`. 4.5(c)'s current comparison passed on 2026-12-07, after the archive. Validation was run with the pinned OpenSpec 1.11.0.
