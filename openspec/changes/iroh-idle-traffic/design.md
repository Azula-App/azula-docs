# Design: idle iroh traffic

## Context

compute-host-performance 3.5 ran on 2026-11-29 on a Pixel 10a with azula-app
0.0.11 (2560 MB, 4 vCPUs), unplugged, screen off, no clients or grants. It
diffed `dumpsys batterystats --charged` per phase. The numbers below are for
app.azula.dev's uid, which crosvm also runs as.

| Phase | Length | Packets | Rate |
| --- | --- | --- | --- |
| Hosting on | 120 min | 121,676 (55,460 in, 68,377 out; 41.3 MB in, 35.4 MB out) | 16.9/s |
| Hosting off, wireless adb up | 120 min | 26,184 | 3.6/s |
| Hosting off, adb disconnected | 92 min | 5,702 | 1.0/s |

Raw files are in `.worktrees/perf37/out-35/` and the parser is `bs-net.py`.
Neither is committed.

## Where it comes from

Two iroh 1.5.0 endpoints are live while hosting, and both are built from
`presets::N0`:

- the main app's, from iroh-kmp 0.2.3 (`config.rs` `builder_from_options`);
- the broker's in `:vmhost`, from azula-cli 0.4.4 (`endpoint.rs`
  `bind_with_options`). Compute's 2 s / 10 s QUIC timeouts apply only to its
  own connections.

They share the uid, so per-uid counters cannot tell them apart. The patched
builds below do.

### Ruled out

- **The guest.** All guest traffic goes through the app's CONNECT proxy.
  `proxy.log` shows one `HEAD deb.debian.org:80` every 5 min (about 630 bytes)
  and nothing else in the hosting-on window.
- **Network-change events and rebinds.**
  - netwatch 0.20 has no route monitor on Android: `netmon/android.rs` is an
    empty stub.
  - Nothing in the app or the broker calls `Endpoint::network_change()`.
  - netwatch's only other trigger, a wall-clock jump check, runs hourly on
    mobile.
- **Relay keep-alives.** Each relay connection sends one ping and gets one
  pong every 15 s (`relay/actor.rs` `PING_INTERVAL`).
- **QAD keep-alives.** The kept QAD connections have their own transport
  config, a 25 s keep-alive and a 35 s idle timeout (`iroh-relay` `quic.rs`),
  not compute's 2 s.

### The cause

The relevant code is in `iroh/src/socket.rs` and `iroh/src/net_report.rs`.

1. The socket actor runs `re_stun(Periodic)` on a timer. After every report
   the timer is re-armed to a random 20–26 s (`new_re_stun_timer`). Each run
   also calls `port_mapper.procure_mapping()`.
2. `Client::get_report` does a full report every 5 min
   (`FULL_REPORT_INTERVAL`) and incremental ones in between.
   `spawn_qad_probes` is meant to answer an incremental report from the kept
   connections:
   - `needs_v4_probe = current_v4().is_none()`;
   - `needs_v6_probe = current_v6().is_some() != have_v6`.
3. `run_probe_v4`/`run_probe_v6` take the first value of
   `conn.observed_external_addr()` for the report they return. That is a
   `WatchStream`, which yields the current value first. They then start the
   kept connection's `observer` as `Watchable::new(None)`, and a task updates
   it only on later values.
   - That task runs under `inner_token = cancel_v4.child_token()`, and
     `cancel_v4` is cancelled as soon as three probes have answered
     (`enough probes: 3`).
   - So the observer stays `None` for the connection's whole life.
4. So `current_v4()` is always `None`. Every incremental report spawns QAD
   probes to up to 5 relays, on IPv4 and IPv6. It takes the first three
   answers, closes the new connections (the kept slot is already filled) and
   cancels the rest.
   - Each probe is a QUIC + TLS handshake: 1200-byte padded Initials plus a
     certificate chain. That fits the roughly 600-byte average packet the
     phone shows.
   - Each run costs about 50 KB with the 4 default relays.

Each run also asks the portmapper for a mapping, and it retries UPnP on every
run until it gets one. The Deco router on this network grants one mapping per
host IP. A second endpoint on the same IP therefore fails every run ("UPnP
mapping failed"), and each failure fetches the router's IGD description again:
about 14 KB in and 1.8 KB out, or about 0.6 KB/s. On the phone that is the
endpoint that binds second, normally the broker.

The wake lock explains why only hosting shows the traffic. With `azula:vmhost`
held, the CPU never suspends, so both endpoints' timers fire every 20–26 s.
With hosting off the phone sleeps, and the timers run only when something else
wakes it.

## Upstream

- n0-computer/iroh#4715, opened 2026-11-23 by an outside user, is still open.
  - It has the same diagnosis and the same two-line fix at both sites,
    `Watchable::new(Some(report.clone()))`.
  - Their numbers on macOS, for one idle endpoint with the 4 default relays:
    206.2 MB/day before the fix, 22.5 MB/day after.
- Earlier, #4523 reported the same thing with a failing test, and PR #4524
  fixed it. The PR was closed unmerged on 2026-09-11 and the issue on
  2026-10-06:
  - The issue was first called "functions as intended".
  - Then it was said to need "design work and a holistic view", with a
    planned streaming net_report refactor.
  - A commenter's team carries the fix in a fork.
- Maintainer response on #4715 (flub, 2026-11-25 and 11-27):
  - The polling exists because iroh cannot always observe network changes,
    and it limits an outage to about 30 s.
  - The cache is "pretty meh", but the one-liner is not a full fix. An
    OBSERVED_ADDRESS frame arrives only after client traffic (the 25 s
    keep-alive), and a dead QAD connection is noticed only by its 35 s idle
    timeout.
  - They want noq APIs first: an ACK-eliciting ping that completes when it is
    acknowledged, and PTO notifications.
- Related:
  - #4589 asks for an option to pause the periodic report while no connection
    is open. It is still open.
- iroh 1.5.0 (2026-11-19) is the latest release. `main` still has the `None`.

## The candidate patch

The patch is against iroh 1.5.0 `src/net_report.rs` and changes four lines:

```diff
@@ spawn_qad_probes (v4, and the same for v6)
-                let inner_token = cancel_v4.child_token();
+                let inner_token = shutdown_token.child_token();
@@ run_probe_v4 (and the same in run_probe_v6)
-    let observer = Watchable::new(None);
+    let observer = Watchable::new(Some(report.clone()));
```

- **Seeding the observer** lets incremental reports reuse the kept
  connections. That is the upstream one-liner.
- **The token change** keeps the observer task alive after "enough probes",
  so a later OBSERVED_ADDRESS still updates the cache.
  - The handshake itself stays cancellable, because the outer
    `cancel_v4.child_token().run_until_cancelled_owned(…)` still wraps it.
  - The task still ends when the `QadConn` is dropped (`AbortOnDropHandle`)
    or the endpoint shuts down.
- **What it does not fix** is the maintainers' other point: a dead QAD
  connection lingers until its 35 s idle timeout. With the patch:
  - a changed address arrives within one keep-alive (25 s) while the
    connection lives;
  - a dead connection is noticed within about 35 s plus one report interval,
    against about 26 s today;
  - the 5-min full report and any major link change still clear and re-probe.
- On Android the app can close that gap itself. A `ConnectivityManager`
  default-network callback calling `network_change()` triggers a major change,
  which rebinds, clears the QAD connections and re-probes at once.

## Measurements

### Mac, same Wi-Fi

**One idle endpoint, bound exactly as the broker binds it.** iroh 1.5.0,
200 s, `RUST_LOG=iroh=debug`, `nettop` per process:

| Build | QAD probes | Bytes over 150 s |
| --- | --- | --- |
| Stock 1.5.0 | 3 on every 20–26 s report (usw1 v4 + v6, use1 v4) | +203 KB in, +190 KB out (2.6 KB/s, about 225 MB/day) |
| Seeded observer | 3 on the first (full) report, none after | flat |
| Full patch | 3 on the first report; the next 5 reports answered from the kept connections | not measured |

`nettop`'s per-process totals drop closed sockets, so "flat" means no growth,
not an exact rate.

**Three endpoints at once, 400 s each**, steady state after 30 s. This run was
done by a sibling session that also traced the traffic, with the router's one
UPnP mapping already held by another endpoint:

| Variant | In B/s | Out B/s | Total B/s | MB/day |
| --- | --- | --- | --- | --- |
| Stock 1.5.0, `presets::N0` | 1949 | 1305 | 3254 | 281 |
| Seeded observer | 768 | 195 | 963 | 83 |
| Seeded observer + `NetReportConfig::minimal()` + `PortmapperConfig::Disabled` | 132 | 110 | 241 | 21 |

- Most of what remains after the observer fix is the refused UPnP mapping.
- `NetReportConfig::minimal()` is not worth adopting. It drops the HTTPS
  probes, which run only on full reports, so it saves about 0.3 KB/s. Without
  those probes, a network that blocks UDP never finds a home relay, and that
  breaks relay-only and proxied cloud sandboxes.

### Pixel 10a

Measured 2026-11-30, 00:26–01:06 PST. Conditions:

- hosting on and running, with `azula:vmhost` held as in 0.0.11;
- screen off (dozing), on battery, no clients or grants;
- app.azula.dev's uid (10336), from `dumpsys netstats` with a forced poll;
- per build, 2 min to settle after hosting reached "running", then two 5-min
  windows.

All three APKs are the 0.0.11 dev build, installed with `adb install -r`.
Only the arm64 native libraries are swapped, built from iroh-kmp 0.2.3 and
azula-cli 0.4.4 with the full patch, and the APKs are re-signed with the debug
key.

| Build | Packets/s (two windows) | Bytes/s | MB/day | Avg bytes/packet |
| --- | --- | --- | --- | --- |
| Stock 0.0.11 | 8.96 (9.41, 8.51) | 5711 | 493 | 637 |
| Broker patched | 5.59 (5.66, 5.52) | 3189 | 276 | 570 |
| Both patched | 2.25 (2.42, 2.08) | 803 | 69 | 357 |

- Patching both endpoints cuts packets by 75% and bytes by 86%.
- Each endpoint's share is about the same, roughly 3.4 packets/s and
  2.4–2.5 KB/s. That matches the 2.6 KB/s of one stock endpoint on the Mac.
- The remaining 2.25 packets/s are relay pings, QAD keep-alives, the 5-min
  full reports and the refused UPnP retries.
- 3.5's 16.9 packets/s came from `batterystats`, a different counter. Netstats
  counts 8.96 for the same build, so compare builds within this table only.

The shipped build was measured on 2026-12-01 the same way. It is azula-app
745b31f installed as app.azula.dev, built with iroh-kmp 0.2.4 and azula-cli
0.4.5's released host library. It already lets an idle host sleep, so
`azula:vmhost` was released before both windows. adb stayed connected, which
keeps the phone awake.

| Build | Packets/s (two windows) | Bytes/s | MB/day |
| --- | --- | --- | --- |
| azula-app 745b31f | 2.14 (2.07, 2.21) | 732 | 63 |

That matches "both patched" above, so the released libraries carry the fix.

The wake-lock session measured its change (`azula:vmhost` held only while the
guest has work, now on azula-app `main` as 17def85) with `batterystats` over
2 h idle, adb off. It got 3.0 packets/s for the uid, against 17 with the lock always held.
Its notes are in the shared notes folder, and its raw files are in
`.worktrees/wakelock-measure/out/`. The two changes are independent:

- **The wake-lock change** lets the phone sleep, so the timers barely fire.
- **The iroh patch** cuts what each timer run sends while the phone is awake
  anyway.

## Minimal repro

```toml
[dependencies]
iroh = "=1.5.0"
tokio = { version = "1", features = ["full"] }
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
anyhow = "1"
```

```rust
use std::time::Duration;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    tracing_subscriber::fmt().with_env_filter("iroh::net_report=debug").init();
    let ep = iroh::Endpoint::builder(iroh::endpoint::presets::N0).bind().await?;
    ep.online().await;
    tokio::time::sleep(Duration::from_secs(120)).await;
    ep.close().await;
    Ok(())
}
```

- **Expected:** `probe report` lines after `net_report starting do_full=true`,
  and none after the `do_full=false` reports in between.
- **Actual, on a Mac on 2026-11-29:** 6 reports in 2 min, and three
  `probe report` lines after every one of them, 18 in all.

## Options

1. **Carry the patch until iroh ships a fix.**
   - Add `[patch.crates-io] iroh` in iroh-kmp and azula-cli, pointing at
     iroh 1.5.0 with the four lines changed. The copy is either vendored in
     each repo or kept in a fork.
   - `cargo publish` drops `[patch]`, so the crates.io build of azula-cli
     stays unpatched.
   - The release binaries, the npm packages, the Android host library and the
     iroh-kmp AAR are built from the repo, so they carry the patch.
   - Pair it with `network_change()` on Android, and optionally
     `PortmapperConfig::Disabled` on the Android broker.
2. **Wait for upstream.**

## Decision

On 2026-11-29 Sal chose option 2:

- no patched iroh and no releases;
- no comment on #4715, so this write-up and the repro stay here;
- revisit when the wake-lock result is in, or when an iroh release fixes
  #4715.

The wake-lock result is in. 17def85 landed on azula-app `main` on 2026-11-30.
An idle host now lets the phone sleep, and measured 3.0 packets/s and 25 mA,
against 17 packets/s and 53.7 mA before. The iroh traffic still runs at the
stock rate whenever the phone is awake for another reason.

With that result in, on 2026-11-30 Sal switched to option 1 and carried the
patch:

- iroh-kmp 0.2.4 (15e8c0e) and azula-cli 0.4.5 (b950645, 8818da8) vendor the
  published iroh 1.5.0 crate under `patches/`, with the four-line diff, and
  point `[patch.crates-io]` at it. Each `patches/README.md` says how to check
  the copy and when to drop it.
- Both are released. iroh-kmp 0.2.4 is on Maven Central. azula-cli 0.4.5 is
  on crates.io and npm, and its GitHub release has the binaries, the Android
  host library and the seed. The crates.io build of `azula` keeps stock iroh.
- azula-app 745b31f pins both and adds a CHANGELOG entry. It shipped in
  0.0.12.
- Still no comment on #4715.
- Not done: `network_change()` on Android (task 3.3) and the broker's
  portmapper (task 3.4).

## iroh 1.6.0

iroh 1.6.0 (2026-12-02) does not fix #4715, which is still open. Its
`src/net_report.rs` is byte-identical to 1.5.0's, so the four-line diff
applies unchanged. On 2026-12-06 Sal chose to keep the patch and move it to
1.6.0:

- iroh-kmp 0.2.5 (4d2436e) and azula-cli 0.4.7 (aa3baa9, 5d472e6) vendor the
  published 1.6.0 crate as `patches/iroh-1.6.0`, with the same diff. No API
  changes were needed.
- Both are released. iroh-kmp 0.2.5 is on Maven Central. azula-cli 0.4.7 is
  on crates.io and npm, and its GitHub release has the binaries, the Android
  host library and the seed. The crates.io build still keeps stock iroh.
- azula-app 52c6da2 pins both on `main`, with no CHANGELOG entry. It is not
  released yet.
- The minimal repro, run on a Mac for 2 minutes each, gives the same result
  as on 1.5.0. Stock 1.6.0 opened 3 fresh QAD probes on each of 6 net
  reports, 18 in all. Patched 1.6.0 probed only on the first, full report and
  answered the next 5 from the kept connections.
- The Pixel was not re-measured.
