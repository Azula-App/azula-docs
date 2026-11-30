Follow-up to compute-host-performance 3.5. Pixel 10a (8 GB, 5010 mAh) on azula-app
0.0.11 plus this change, with azula-cli 0.4.4's host library and seed, guest at
2560 MB and 4 vCPUs, `app.azula.dev` only. Clients: azula 0.4.2 on the Mac,
relay-only (`AZULA_RELAY_ONLY=1`), the path a cloud session takes. Raw files are
in `.worktrees/wakelock-measure/`, not committed.

## 1. What needs the CPU on an idle host

- [x] 1.1 Read where the lock is taken and who could need it.
  - `HostService.startAll` took `azula:vmhost` before booting and released it only on stop.
  - crosvm runs under virtualizationservice, and a frozen guest loses nothing.
  - The broker's endpoint is woken by the network. The iroh-relay 1.5 server pings each
    client every 16 to 20 s and drops one that doesn't answer within 5 s, so a sleeping
    phone keeps its relay link: each ping wakes it.
  - A foreground-service uid keeps its network in Doze.
  - The broker's grant watcher and iroh's own timers run on CLOCK_MONOTONIC, which stops
    in suspend. They never wake the phone.
  - Conclusion: only the guest working for someone needs the CPU.

## 2. Hold the lock only while the guest has work

- [x] 2.1 `AwakeKeeper` holds the lock while the VM boots until Ready; while the vsock
  bridge has a connection open (every exec, attach, put, get and probe goes through it);
  while the guest lists a running job, asked every 30 s; and for 60 s after the last of
  these. If the guest can't be asked, the phone may sleep. Unit tests cover each path.
- [x] 2.2 The job query goes straight to vsock 1024 (`{"t":"jobs","owner":"*"}`), not
  through the bridge, so asking doesn't count as a session.
  - The app may not `setsockopt` its vsock sockets (EACCES), so the query's timeout uses `poll(2)`.

## 3. Measure on the Pixel

- [x] 3.1 Lock transitions, plugged in.
  - Released 60 s after the last client command.
  - A detached `sleep 150` held it from the end of the grace until the job ended, then
    released it 0.7 s after the next 30 s check.
- [x] 3.2 Window A, 21 min unplugged, screen off, adb disconnected.
  - Awake 12% of the time. Most of it was the closing probes, a 60 s job and the grace.
  - Deep doze was reached.
  - After 20 min asleep, the first exec answered in 0.96 s (awake: 0.5 s). The guest
    clock was within 0.6 s.
  - A 60 s attached command took 60 s, with no pause.
- [x] 3.3 Window B, 2 h unplugged, screen off, adb disconnected, no client until the end.
  - Discharge: 50 mAh by charge counter, or 25.0 mA (0.50%/h); 57.5 mAh by batterystats,
    or 28.7 mA.
    - Compare 53.7 mA holding the lock and 32.8 mA with hosting off (3.5). Being below
      hosting-off is within the noise of separate nights: an idle host now costs about
      what the phone's own floor does.
  - Awake 7.4% of the time (3.5, with the lock: 99.5%), in deep doze throughout.
  - `azula:vmhost` was held 0.6 min, all of it around the closing probes. The host log
    shows no guest session in the window.
  - The app's uid moved 3.0 packets/s (17 with the lock, 1 with hosting off).
  - CPU: crosvm 35.9 s, `:vmhost` 5.9 s, main process 5.5 s.
  - The guest's timesync kept its 5-minute cadence: it ran in the phone's short wakeups.
  - After 2 h asleep, the first relay-only exec answered in 0.96 s, the next two in
    0.47 s. The guest clock was within 0.3 s of the Mac's.

## 4. Land

- [x] 4.1 Sal chose to ship it (2026-11-30). azula-app main `17def85`, with a CHANGELOG
  entry; no azula-cli change.
