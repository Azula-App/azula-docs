Every phone measurement below needs the Pixel free, so it waits for the
overnight soak (compute-android-app-host 5.2) to be collected. Tests are on
azula-cli main at `eebc013`. One change at a time, paired A/B, 50 or more
observations for short-command p95, with revisions, guest kernel, temperature
and charging state recorded.

## 1. Landed 2026-11-23, not yet measured on a phone

- [x] 1.1 Guest SHA-256 through the `sha2` crate. Digests match the old code in the tests. In isolation on an Apple-silicon Mac: 211 to 2308 MiB/s.
- [x] 1.2 One worker ping per warm request (`VmBackend::probe`): 3 connections to 2 for a forwarded request, 2 to 1 for `guest_ping`.
- [x] 1.3 Unread stdin bounded at 4 MiB in memory, spooled after that. Guest tests: 24 MiB to a slow child in order; cancel and disconnect not stuck behind unread input.

## 2. Measure the landed items on the Pixel

- [x] 2.1 Guest CPU-seconds per GiB for 1, 64 and 256 MiB pushes and pulls, and an interrupted transfer near 80%, before and after 1.1.
  - 2026-11-24, Pixel 10a (raw files in `.worktrees/measure-audit/`, not committed): in the VM, `sha2` hashes 1741 to 1748 MiB/s against 200 for the scalar code (3 runs; the VM's CPU has the ARMv8 SHA2 instructions). Direct pushes of 64 MiB ran about 12 MiB/s with about 1.2 s of guest CPU. The before/after transfer comparison is still to do.
  - 2026-11-29, Pixel 10a on 0.0.11 (2560 MB, 4 vCPUs). Raw log in `.worktrees/perf37/out-21/`, not committed.
    - Method:
      - One VM with the same files and grant throughout; only `azula-guest` was swapped (systemd restart of the worker). Old is built from 426c4f4^ (37a9d4d); new from ff75cc6, byte-identical to the seed's own.
      - Direct path, Mac client 0.4.2; 3 runs each. Guest CPU is the worker's utime+stime around each command.
    - Guest CPU-seconds per GiB, mean of 3, old → new:
      - 64 MiB push 31.3 → 18.5; 64 MiB pull 38.9 → 16.2.
      - 256 MiB push 22.2 → 15.1; 256 MiB pull 36.6 → 16.2.
      - 1 MiB: about 0.1 s per transfer either way (fixed cost; pull 0.08 → 0.04 s).
    - 256 MiB cut at 80% (`AZULA_COMPUTE_FAULT=drop-after`), then resumed:
      - Every run resumed and finished, rc 0.
      - Guest CPU per transfer: push 9.0 → 4.1 s, pull 10.1 → 4.2 s.
      - One new-binary pull logged a relay rate-limit warning.
    - Throughput is unchanged:
      - 256 MiB push 22.5 → 24.5 MiB/s; pulls about 9.5 MiB/s both ways.
      - Pulls are bound elsewhere: the Mac client spent 13-17 s of CPU per 256 MiB pull.
    - So `sha2` halves guest CPU on large pulls and cuts it by a third on large pushes, which leaves more of the phone's CPU free during transfers.
- [x] 2.2 p50/p95 of 50+ warm `azula compute exec -q -- /bin/true`, `doctor` and 1 KiB push and pull, and Bridge accept counts per request, before and after 1.2.
  - 2026-11-24, Pixel 10a, 60 runs: relay-only p50 1.94 s, p95 2.09 s; default path 1.81 s and 1.96 s; 2.0 Bridge connections per request (3 before 1.2, by construction). Almost all of a warm request is the CLI's own bind and relay registration, which 3.3 addresses.

## 3. Remaining findings (each: measure, then change, or drop)

- [x] 3.1 Proxy pump: separate direct-Android from proxied-guest throughput on the same Pixel against a fixed LAN origin first. Then try `Splice.kt` at 64 and 128 KiB (now 16 KiB, with a flush per chunk) and `recv_into` in `vm/avf-seed/azula-vsock-proxy`.
  - 2026-11-24, Pixel 10a, 256 MiB from a LAN origin, 5 runs per cell: the proxy is not the bottleneck, Wi-Fi is. Direct and proxied both run about 32 MiB/s at 1, 4 and 16 clients, on every build.
  - CPU per GiB in the app's `:vmhost`, 1 / 4 / 16 clients: 16 KiB 7.1 / 9.9 / 14.6 s; 64 KiB 5.3 / 9.8 / 12.7 s; 128 KiB 5.6 / 10.0 / 16.1 s. Landed 64 KiB (azula-app 1dec0c6).
  - The guest's Python shim costs more than the pump: 16 to 21 s per GiB for one client, 110 to 117 s at 16. `recv_into` wasn't tried; replacing the shim would be the bigger win, if guest CPU on downloads ever matters.
- [x] 3.2 `HostService.kt` `stageSeed()` copies `seed.iso` on every START.
  - 2026-11-24: not worth doing. The seed is 900 KB. Overlapping broker binding with AVF creation is still open, if a START trace shows it on the critical path.
- [x] 3.3 Client endpoint reuse across a session (`src/compute/client.rs` `dial`): one retained Dialer per session and relay, a fresh authenticated connection per request. Verify expiry and revocation between and during commands. No wire change.
  - 2026-11-24, measured from a Mac relay-only through n0 (medians of 12-25): a fresh endpoint per request 1.84 s, of which 1.35 s is bind and relay registration; an endpoint kept between requests 0.37 s.
  - Landed the part that needs no new surface (azula-cli bf7b7be): a command whose token names the relay dials while it registers: 1.14 s. `doctor` still waits, and an unreachable relay gives the same error as before.
  - The rest needs a long-lived client. Sal chose (2026-11-29) an explicit start with automatic use: `azula compute session start` runs a background helper for the token's grant, and every later command with that token finds it by grant id (Claude Code's Bash calls are fresh shells, so not by an environment variable).
  - Built (2026-11-29): one endpoint per helper, on a 0600 socket in a 0700 directory; same-uid callers only; a proof of the token instead of the secret on the socket; and a fresh authenticated broker connection for every request. It exits when idle (10 min), when the grant is revoked or expires, or on `session stop`. 528 library tests pass, 8 of them new. Measured with real binaries through n0's relay from a Mac (20 runs, medians): 363 ms per `exec -- echo hi` without a helper, 196 ms with one; with direct paths allowed, 321 against 51 ms.
- [x] 3.4 `src/compute/transfer.rs` pull ignores the final flush result and renames without `sync_all` or a parent sync. Durability fix, measured separately.
  - 2026-11-24 (azula-cli 225d012): flush checked, file synced, renamed, directory synced; `pull -` reports a failed last write. About 10 ms for a small file and 27 ms for 64 MiB on a Mac.
- [x] 3.5 Grant watcher polls every 2 s and guest timesync goes to the internet every 5 min: measure idle battery cost first, then decide.
  - 2026-11-24: a quiet attached follower no longer wakes every second (azula-cli 34b5dda).
  - 2026-11-29, Pixel 10a on 0.0.11 (2560 MB, 4 vCPUs). Unplugged, screen off, no clients or grants. Raw files in `.worktrees/perf37/out-35/`, not committed.
    - Method: diffs of the charge counter and `batterystats --charged`.
    - Hosting idle, 2 h: 107.5 mAh, or 53.7 mA (1.07%/h of the 5010 mAh battery). The phone never suspended.
    - Hosting off with adb disconnected, 92 min: 50 mAh, or 32.8 mA (0.65%/h). The phone was awake 4.5% of the time.
    - So an idle host costs about 21 mA over the phone's own floor: about 0.4%/h, or 10% a day.
    - Battery figures need adb disconnected. A first hosting-off run with wireless adb connected drew 70 mA, more than hosting did. adb's ~3 packets/s plus the app's own traffic woke the phone 5,912 times in 2 h.
  - Neither item costs anything worth changing. Decision: no change to either.
    - The grant watcher runs in `:vmhost`. That process used 60 s of CPU in 2 h for everything it does (0.8% of one core). The phone is held awake anyway, so the 2 s timer adds no wakeups.
    - With no grants, the watcher re-reads the store on every tick (`broker.rs` ~156). That is harmless at this size.
    - Timesync made 24 HEADs in 2 h. Nothing else went through the proxy.
  - The real cost is the `azula:vmhost` partial wake lock, held for 119.4 of the 120 min. batterystats charges 45 of the 107.5 mAh to it.
  - The wake lock also keeps both of the app's iroh endpoints (main and broker) running at full rate:
    - With no clients, the app's uid moved 17 packets/s: 76 MB in 2 h, about 0.9 GB a day. With hosting off it moved 1 packet/s.
    - From iroh 1.5.0's timers, a healthy idle endpoint needs about 1 packet/s.
    - The packets average ~600 bytes, which points to repeated handshakes (net_report/QAD probes, portmapper) rather than keep-alives.
  - Two follow-ups sit outside this change: whether hosting needs the wake lock, and where the iroh traffic comes from.
- [x] 3.6 Single-file push framing copies and the push prehash before dialing (`transfer.rs` ~340, ~485; `frame.rs`).
  - 2026-11-24 (azula-cli 225d012): push data frames go out as header then the caller's payload, two copies fewer per chunk (14-19 us to 0.35 us per 512 KiB on a Mac); a push hashes and dials at once, giving the session back if the hash outlasts half the broker's 10 s request timeout. The guest's get still builds one buffer per frame (one 1 MiB copy, about 2% of a socket hop): not worth a change. The `push -r` entry count while archiving was written and then dropped: 100 lines of tar parsing to save one cached read.
- [x] 3.7 Build parallelism (`-j`) and the memory ceiling: AVF uses MATCH_HOST, and the UI allows 1.5x the half-RAM default. Sweep `-j` on the phone with RAM fixed.
  - 2026-11-24: the host enforces that ceiling for a stored override too (azula-app 106139e). The ceiling on the 10a is 5376 MB, the setting at which lmkd killed the Terminal VM; whether to lower it is a decision for Sal after the sweep.
  - 2026-11-29 sweep, Pixel 10a, clean release build of `vm/guest` (raw files in `.worktrees/perf37/`, not committed):
    - Fresh VM at the default 3584 MB: `-j1/2/4/8` took 44.5 / 26.4 / 21.1 / 20.5 s, host reachable in 0.6 s or less, no lmkd kills.
    - vCPUs, by guest CPU hotplug (AVF offers one or all): 8 at `-j8` 20.5 s, 6 at `-j6` 20.4 s, 4 at `-j4` 20.3 s.
    - Guest memory made resident first, as in a VM that has run a while: 2560 MB built in 21.5 s (`-j8`) with the phone at 1.39 GB available or more; 3072 MB in 22.9 s at 0.88 GB or more; both reachable in 0.4-0.6 s with no kills. At 3584 MB filling the guest alone took the phone to about 0.7 GB available; the host was unreachable for 5+ minutes in both runs, with 12 lmkd kills ("device is not responding") in one.
    - Mechanism: not `-j` and not vCPUs. With no balloon the guest's RAM stays resident as phone shared memory (3.4-3.6 GB), and at about 0.75 GB available `:vmhost` thrashes on its own evicted pages (about 1,900 major faults per 5 s, all system time), so the broker can't answer and Stop, queued on `:vmhost`'s executor, isn't processed.
  - Sal chose (2026-11-29): memory default `min(RAM/2, RAM - 4.5 GiB)` floored to 512 MB (2560 on the 10a), ceiling `RAM - 4 GiB` (3072); half the cores online; a Stop that stops the VM directly; a repairing fsck at guest boot; and a balloon only if it tests well (3.8).
  - Verified 2026-11-29 on the Pixel 10a with azula-app 400a618 and azula-cli d763e53, on a freshly downloaded guest.
    - Boot and plan:
      - The first boot was clean and printed `AZULA-CPUS online=0-3 of 8`.
      - The guest had `nproc` 4 and 2408 MB.
      - crosvm ran with `--mem 2560 --no-balloon`.
      - The UI read "hosting · running · 4 cores · 2.5 GB · 16 GB".
      - After one restart, `/proc/cmdline` had `fsck.repair=yes`.
    - Full build: guest RAM made resident first, then a clean `cargo build --release --bin azula` of azula-cli at the default `-j` (4).
      - Finished in about 5 min 16 s (1022 s user, 52 s system), with a guest peak of 1783 MB.
      - The phone stayed at 1542 MB available or more, load at most 4.3, thermal status 0.
      - The host answered every probe (median 0.5 s, worst 1.4 s), with no lmkd kills.
    - Stop from the notification, 60 s into that build:
      - `:vmhost` logged "stopping the vm directly" 35 ms after the tap.
      - AVF's `onStopped` came 9.55 s after the tap, and the phone's shared memory fell from 2.6 GB to 41 MB.
      - The next boot replayed the journal, deleted one orphan inode, and fsck found the disk clean; builds passed.
    - A clean guest poweroff takes about 2 min 15 s before crosvm exits (every build so far).

- [x] 3.8 Memory balloon: with `useAutoMemoryBalloon(true)` (crosvm `--balloon-page-reporting`) and `:vmhost` setting the balloon itself (AVF's own policy reacts only to `onTrimMemory`, which a UI-less service likely never gets), does the phone get guest memory back after a build, and what does a build cost? Ship it in 0.0.11 only if it does (Sal, 2026-11-29); otherwise drop it.
  - Dropped 2026-11-29: the balloon corrupts the guest at boot, so the memory question couldn't be measured.
    - Setup: test APKs built from the same tree with the same azula-cli d763e53 host library and seed. They differ from 0.0.11 only by `useAutoMemoryBalloon(true)` and a thread that reads the balloon size.
    - With the balloon on, 3 of 3 boots failed ext4 checksums within 10-16 s (directory blocks and inode tables, then a read-only remount): two on freshly downloaded disks, and one on a disk that had just booted clean on 0.0.11.
    - Restoring that disk from a backup and booting 0.0.11 again was clean. 0.0.11 has had no ext4 errors in 5 boots, including after a Stop mid-build.
    - Likely cause: crosvm's free page reporting discards guest pages that are still in use. Not verified further.
    - This also explains the corruption first blamed on forced stops in the sweep: it first appeared on the first boot of a balloon build.

## 4. Hardening, not performance

- [x] 4.1 In the AVF seed the guest worker runs as root with `--run-as azula`, so single-file push and pull opened files as root.
  - 2026-11-23: first kept as is, because the job user has passwordless sudo there.
  - 2026-11-24: changed, at Sal's request to incorporate the audit (azula-cli 67ff0b1). Put, get and a job's `cwd` use the job user's credentials; the state dir is 0700. 12 of 12 root tests pass in a QEMU Debian 13 VM and fail against the old code. Two holes were found while doing it and fixed with it: a job's `cwd` was entered as root, and jobs could read the worker's state. Not yet run on a phone or in a Mac VM.
  - User-visible: pushing to a place only root can reach is now `io_error`; use `exec` with `sudo`.
- [x] 4.2 Ready accepted a failed tool install (any `provision rc=` counted, and so did the 15-minute backstop).
  - 2026-11-23: fixed under `compute-android-app-host` 3.8 (azula-app 3255df0, azula-cli aac8fe9): only a verified rc=0 counts, and a failed or missing report is a retryable error. Not yet run on a phone.

## 5. Found while measuring

- [x] 5.1 A finished response was cut off after 10 s. The broker gave the client 10 s to receive the rest of a response, then closed the connection; over n0's relay (about 45 KB/s per connection on 2026-11-24, both directions) a 1 MiB pull failed 5 of 5 on the Pixel 10a and from a Mac, resuming at 0 B each time, while two Test Lab Pixels passed a 9 MB pull on the same code (not understood).
  - Fixed in azula-cli bf7b7be: the broker waits while data moves and gives up after 30 s with nothing; data frames are 128 KiB. From a Mac, relay-only: 1 MiB pull 22.8 s, 2 MiB 45.5 s. Not yet re-run on a phone.
- [x] 5.2 n0's public relay throttles each connection, with no published limits (docs.iroh.computer/relays/rate-limiting): about 45 KB/s measured today, so a 10 MB tree takes about 4 minutes relay-only. A relay of our own has no limit. Sal chose to stay on n0 for now (2026-11-24).
  - Dropped with Sal's OK (the 2026-11-24 card: "Stay on n0 for now"). With the 5.1 fix, throttled transfers finish; on 2026-11-29 a whole `cloud.sh` run from a cloud sandbox took 3 min 38 s over n0. A relay of our own is a separate decision if speed ever matters.
