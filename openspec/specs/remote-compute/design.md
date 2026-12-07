# remote-compute — design

Shipped in azula-cli 0.4.1 (2026-11-22). The decisions and their rationale —
including where this departs from the first ChatGPT draft — are recorded in
the archived change
[`changes/archive/2026-11-21-remote-compute-vm/design.md`](../../changes/archive/2026-11-21-remote-compute-vm/design.md)
(D1–D11), together with the scenario catalog (H1–H9, S1–S31) the tests cover.
This page is the map for whoever works on it next.

## Shape

```
cloud sandbox             Mac host (Apple silicon)                      Linux VM (Debian 13 arm64)
azula compute …  ─iroh─▶  azula compute serve ─unix─▶ azula-vm ─vsock─▶ azula-guest
(client, any OS)          (broker; grants, VMs)        (Swift helper,     (static musl worker;
                                                        one per VM)        durable jobs, files)
```

| Piece | Where | Notes |
|---|---|---|
| Wire contract (frames, guest protocol, helper CLI, bundles) | `azula-cli/vm/README.md` | §1 frame test vector is mirrored by both codecs |
| Broker, grants, client, CLI, exit codes | `azula-cli/vm/BROKER.md`, `src/compute/`, `src/cli/{compute,vm}_cmd.rs` | ALPN `azula/compute/1` |
| VM helper | `azula-cli/vm/helper/` (Swift, `build.sh`) | ad-hoc signed with `com.apple.security.virtualization` |
| Guest worker | `azula-cli/vm/guest/` (own `[workspace]`, `build.sh`) | static `aarch64-unknown-linux-musl`, linked with rust-lld |
| End-to-end check | `azula-cli/vm/e2e/cloud.sh` | run from a real sandbox; see below |
| User docs | azula.app `/docs/compute` and the inline recipe in `/llms.txt` (`azula-site/src/lib/llms.ts`) | |

## Running it from Claude Code cloud

The sandbox has no UDP and an HTTPS CONNECT proxy that re-signs TLS with a CA
in the system store. What makes it work:

- Allowlist `use1-1`/`usw1-1`/`euc1-1`/`aps1-1.relay.n0.iroh.link` and
  `dns.iroh.link`. Sal's Claude Code cloud environment `azula-cli` has exactly
  these; the Default environment has none and gets proxy 403s.
- azula sends relay traffic through `HTTPS_PROXY` and uses the OS trust store
  whenever a proxy or relay-only is in play (`src/endpoint.rs`).
- Clients home on the token's relay, so both directions use the host's relay.
- `AZULA_RELAY_ONLY=1` skips UDP attempts.

Measured from the sandbox on 0.4.0/0.4.1: bind+relay 1.0–1.5 s, dial 150–250
ms, auth ~200 ms; `vm/e2e/cloud.sh` ALL PASS in 1m28s. n0's public relays
rate-limit bulk transfers (a WARN during a 9 MB push); fine at that size.

## Android app host

Since azula-app 0.0.10 (2026-11-29) an Android phone can be the host, with no
Mac and no Terminal app: Settings → "host compute on this phone". The azula
app runs one Linux VM itself (Android Virtualization Framework, stock Debian
13 cloud image), and the same broker, built as `libazula_host.so` from
azula-cli's `android-host-jni`, serves `azula/compute/1` in attach mode. The
client protocol, tokens, jobs and transfers are the same as against a Mac.

- **Pieces:** a `:vmhost` foreground service (specialUse) owns the VM, a
  vsock bridge to the guest worker, and an HTTP CONNECT proxy that is the
  guest's only internet (the guest has no NIC). Guest time comes through the
  proxy. The seed ISO and the library ship from each azula-cli release
  (`vmhost.version` pins it; 0.4.3 first).
- **Permissions:** `MANAGE_VIRTUAL_MACHINE` and `USE_CUSTOM_VIRTUAL_MACHINE`
  come from a one-time, on-phone Wireless debugging pairing (an embedded adb
  client; no computer). They survive reboots, app updates and turning
  Developer options off. The AVF API is reached through LSPosed's
  HiddenApiBypass; Test Lab reports that as blocklisted non-SDK use from the
  app's own code, with no crash.
- **Measured on the Pixel 10a:** about 1 min 45 s from the first tap to Ready
  with the tools installed (Wireless debugging already on); an idle,
  screen-off night cost about 2% battery an hour with no missed heartbeat
  while hosting held the phone awake. Since azula-app `17def85` an idle host
  lets the phone sleep: 29 mA (0.6% an hour) over 2 h by total discharge
  (the change below says 25 mA, from batterystats' screen-off figure, which
  reads low), and a relay-only exec
  after 2 h asleep answered in about 1 s (see the archived change
  [`2026-11-30-compute-host-idle-sleep`](../../changes/archive/2026-11-30-compute-host-idle-sleep/)).
  `cloud.sh` passes from a Claude Code cloud sandbox in 3 m 38 s over n0's
  relay. Pixel 8, 9 (Android 16) and 11 (Android 17) pass the same steps on
  Test Lab; Pixel 6 and 7 are unverified.
- **Design, findings and numbers:** the archived change
  [`2026-11-29-compute-android-app-host`](../../changes/archive/2026-11-29-compute-android-app-host/)
  (`design.md`, `tasks.md`, and
  [`design-pages/android-app-host-findings.md`](../../changes/archive/2026-11-29-compute-android-app-host/design-pages/android-app-host-findings.md)).
  The Terminal-app path is still the open change `compute-local-backend`.
- **Phone localhost** (azula-app 0.0.12, azula-cli 0.4.6): when a job's
  server listens in the guest, the app opens the same port on the phone's
  loopback (`127.0.0.1` and `::1`, never other interfaces). It posts one
  notification per port, with **Open** and **Close**. The setting "Open job
  ports on this phone" (default on) turns this off. The app watches the
  worker's `ports` over a direct vsock connection, not through the Bridge, so a
  standing watch never holds the wake lock. Each connection is a worker `tcp`
  request. Any app on the phone can reach an open port, and the docs say so.
  An idle host costs nothing measurable with the setting on. Over 2 h each,
  with the screen off, the Pixel 10a drew 29.9 mA with the setting on and
  31.7 mA with it off, and it was awake 8–9% of the time either way.
  Clients get the same reach from anywhere with `azula compute forward` and
  `azula compute ports` (both need the host on 0.4.6). Design, measurements
  and the seed-restart finding are in the archived change
  [`2026-12-06-compute-guest-ports`](../../changes/archive/2026-12-06-compute-guest-ports/).
- **Seed updates:** the first boot of a new seed restarts `azula-guest` and
  the vsock proxy after installing them. Before azula-cli 0.4.6, the old worker
  kept running until the VM's next start. The phone can reach Ready (from
  azula-provision's report) before cloud-init's runcmd has finished, so
  anything that reads the worker's `ping.features` right after Ready has to
  ask again.

## Known limits and next steps

- A broker restart stops its VMs (jobs become `interrupted`); making helpers
  adoptable across broker restarts is the next robustness step (D11).
- Agent-provisioned VMs (`provision` op with a name prefix and quota) are
  designed in D10, not built.
- macOS guests: macOS 27's `VZMacGuestProvisioningOptions` (user + SSH, no
  Setup Assistant) is the path (D3).
- Codex Cloud hasn't been tested; it needs Sal's sign-in and the same relay
  allowlist.
- `compute forward` and `compute ports` (compute-guest-ports) have not been
  run from a real Claude Code cloud sandbox. `cloud.sh` has the step and
  passes relay-only from the Mac.
- Forwarding reaches only the job user's listeners on loopback or wildcard
  addresses inside the guest. A server bound to another address, or run as
  root, isn't reachable. Phone localhost skips ports below 1024 and never
  moves a busy port to another number.
