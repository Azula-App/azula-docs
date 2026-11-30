## Why

An idle Android compute host never let the phone sleep. compute-host-performance 3.5
measured a Pixel 10a hosting with no clients at 53.7 mA (1.07% of the battery an hour)
against 32.8 mA with hosting off. The `azula:vmhost` partial wake lock was held for
119.4 of 120 minutes, and batterystats charged 45 of the 107.5 mAh to it. Holding it
also kept both of the app's iroh endpoints running their timers at full rate: 17
packets/s idle.

Nothing an idle host does needs the CPU awake:

- The VM runs in crosvm under virtualizationservice. A frozen guest loses nothing,
  and its clock keeps real time across a suspend (it was within 0.6 s after 20 min).
- The broker (`libazula_host.so`) and the app's endpoint stay reachable while the
  phone sleeps. The relay pings each connected client every 16 to 20 s (iroh-relay
  1.5 `server/client.rs`), and those pings and a client's packets wake the phone.
  An app with a foreground service keeps its network in Doze.
- The grant watcher (2 s) and iroh's timers run on CLOCK_MONOTONIC, so they pause
  in suspend rather than waking the phone.

The CPU is needed only while the guest works for someone.

## What Changes

- `:vmhost` holds `azula:vmhost` while the VM boots, until Ready, and while the
  broker has a connection open to the guest worker (the vsock bridge sees every
  exec, attach, put, get and probe). It also holds it while the guest lists a
  running job (a detached job has no connection), asked every 30 s, and for 60 s
  after the last of these. Otherwise the phone may suspend.
- If the guest can't be asked for its jobs, the phone may sleep: a stuck guest
  must not keep it awake.
- No change to the broker, the guest, the client or the protocol, so no azula-cli
  release is needed.

## Capabilities

### Modified Capabilities
- `remote-compute`: the Android host lets an idle phone sleep. Resource Guards'
  "prevent idle sleep" now applies to Mac hosts only.

## Impact

- azula-app `vmhost-real`: `AwakeKeeper` (new), `WorkerJobs` (new), `Bridge`,
  `HostService`.
- User-visible: an idle host costs about as much battery as not hosting. The first
  command after a long sleep can take slightly longer.
