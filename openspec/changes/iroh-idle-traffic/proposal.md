# Idle iroh endpoints re-dial every relay every 20–26 s

## Why

compute-host-performance 3.5 measured an idle hosting Pixel 10a (0.0.11,
screen off, no clients) moving 16.9 packets/s for app.azula.dev's uid. That
was 121,676 Wi-Fi packets and 76.7 MB in 2 h, about 0.9 GB a day. With
hosting off and adb disconnected it was 1.0 packets/s. That is data on a
metered link, and radio time on a phone that is otherwise asleep.

## What we found

The traffic comes from iroh 1.5.0, not from azula code. Both endpoints that
are live while hosting do it: the main app's (iroh-kmp 0.2.3) and the
`:vmhost` broker's (azula-cli 0.4.4).

- iroh runs a net report every 20–26 s. An incremental report is meant to be
  answered by the QUIC address discovery (QAD) connections it keeps open to
  the relays. A full re-probe runs every 5 min.
- That cache never hits. `run_probe_v4` and `run_probe_v6`
  (`iroh/src/net_report.rs`) use the first observed address for the report
  they return, then start the kept connection's `observer` as `None`. The
  task that would update it is cancelled as soon as three probes have
  answered. So `QadConns::current_v4/v6()` stay `None`.
- As a result, every run dials a fresh QUIC + TLS connection to every relay
  (up to 5), on IPv4 and IPv6. It takes the first three answers and closes
  the rest.
- Each run also retries the router's UPnP mapping. This router grants one
  mapping per IP, so the phone's second endpoint fails every time, at about
  16 KB per attempt.
- The wake lock is why this shows only while hosting. With `azula:vmhost`
  held, both endpoints' timers fire on schedule. With hosting off the phone
  suspends, so they barely run.

Upstream knows about it: n0-computer/iroh#4715 is open, and #4523/#4524
before it were closed unmerged. The maintainers agree the caching is broken.
They want a net_report redesign and new noq APIs rather than the one-line
fix, so no release with a fix is near. Others carry the fix in forks.

On the Pixel, with hosting on, patching iroh in both endpoints cut the uid's
traffic from 8.96 to 2.25 packets/s, and from 5.7 to 0.8 KB/s (netstats).
Separately, the wake-lock session's build, which lets the phone sleep while
hosting, measured 3.0 packets/s against 17 (batterystats).

Details, measurements and a minimal repro are in `design.md`.

## What Changes

On 2026-11-29 Sal chose to wait, with no comment upstream. On 2026-11-30,
once the wake-lock result was in, Sal switched to carrying the fix. iroh-kmp
0.2.4 and azula-cli 0.4.5 were released with it, and azula-app 745b31f pinned
both and shipped in 0.0.12. iroh 1.6.0 does not fix #4715, so on 2026-12-06
Sal kept the fix and moved it to 1.6.0: iroh-kmp 0.2.5 and azula-cli 0.4.7
are released with it, and azula-app 52c6da2 pins both. There is still no
comment upstream.

- **Carry a fix until iroh ships one.** Patch iroh (1.5.0, now 1.6.0) in
  iroh-kmp and azula-cli (`[patch.crates-io]`), release both, and bump the app.
  - The patch is four lines: seed the observer with the first report, and
    stop cancelling its task when three probes have answered (`design.md`).
  - On Android, also call `Endpoint::network_change()` on default-network
    changes, from the app and the broker. That way a network switch is
    noticed at once, rather than by the periodic re-probe this removes.
    Netwatch has no route monitor on Android, and nothing calls it today.
  - Optionally, turn off the portmapper on the Android broker. The app's
    endpoint on the same IP already holds the router's mapping.

## Impact

- Data: about 0.9 GB a day for an idle hosting phone on 0.0.11. Any azula
  endpoint that is awake sends at the same per-endpoint rate: the main app
  in the foreground, or a long-running `azula` CLI process.
- Battery: radio wakeups on top of the wake lock. The wake-lock work in a
  sibling session reduces how often the CPU is awake for this to run. It does
  not stop it while the phone is awake for other reasons.
