## 1. Find the source

- [x] 1.1 Attribute the 3.5 idle traffic (2026-11-29).
  - Ruled out:
    - the guest (one timesync HEAD every 5 min);
    - network-change events and rebinds (none happen on Android);
    - relay keep-alives (one ping per relay connection every 15 s).
  - Found: iroh 1.5.0 re-probes QAD on every 20–26 s net report, in both
    endpoints. A refused UPnP mapping is retried on every report.
- [x] 1.2 Minimal repro against plain iroh 1.5.0 (`design.md`), checked on a
  Mac: 6 reports in 2 min, 18 fresh QAD probes.
- [x] 1.3 Patched iroh on the Mac.
  - With the seeded observer, probes run only on full reports. Byte counters
    stayed flat over 150 s, against +393 KB unpatched.
  - With the full four-line patch, 5 incremental reports in a row were
    answered from the kept connections.
- [x] 1.4 Pixel 10a, hosting on, screen off, no clients: compare stock 0.0.11
  against the broker patched and against both endpoints patched
  (2026-11-30, `design.md`).
  - Stock: 8.96 packets/s, 5.7 KB/s.
  - Broker patched: 5.59 packets/s, 3.2 KB/s.
  - Both patched: 2.25 packets/s, 0.8 KB/s.

## 2. Decide (Sal)

- [x] 2.1 Carry the patch until iroh ships a fix, or wait for upstream.
  - Decided 2026-11-29: wait. No patched iroh and no releases.
  - Revisited 2026-11-30, once the wake-lock result was in (azula-app
    17def85): carry the patch.
- [x] 2.2 Upstream: no comment on n0-computer/iroh#4715 (Sal, 2026-11-29).
  The write-up and the repro stay here.

## 3. Carry the patch

- [x] 3.1 iroh-kmp: add `[patch.crates-io] iroh` with the four-line patch,
  and release. Done: 0.2.4 (15e8c0e), on Maven Central 2026-11-30.
- [x] 3.2 azula-cli: the same, and release. The Android host library ships
  with it. Done: 0.4.5 (b950645, 8818da8), released 2026-11-30. The crates.io
  build keeps stock iroh, since `cargo publish` drops `[patch]`.
- [ ] 3.3 Android: call `Endpoint::network_change()` on default-network
  changes.
  - In the app, iroh-kmp already exposes it.
  - In the broker, it needs a JNI entry point.
- [ ] 3.4 Android broker: decide on `PortmapperConfig::Disabled`. The app's
  endpoint on the same IP usually holds the router's only mapping.
- [x] 3.5 azula-app: bump iroh-kmp and `vmhost.version`, add a CHANGELOG
  entry, and re-measure on the Pixel. Done: 745b31f; 2.14 packets/s with
  the phone awake (`design.md`). Shipped in 0.0.12.
- [ ] 3.6 Drop the patch once an iroh release fixes #4715.
  - iroh 1.6.0 does not. The patch moved to it in iroh-kmp 0.2.5 and
    azula-cli 0.4.7, and azula-app 52c6da2 pins both (`design.md`).
