## Why

A server a job starts in a compute VM can't be reached from outside the
guest. On 2026-12-06 Sal asked Claude to run a hello-world web server on the
phone and look at it. The Android host's guest has no NIC, and inbound ports
were a non-goal of
[`compute-android-app-host`](../archive/2026-11-29-compute-android-app-host/design.md),
so the only way to see it was a public localhost.run tunnel opened from
inside the VM. That put the page on the internet just to show it on the
same phone, and an agent had no way to check a dev server it started
without a third-party tunnel. Mac hosts have the same gap for remote
clients.

## What Changes

- **A `tcp` request in the guest worker.** It connects to a TCP port
  on the guest's loopback, but only when a socket owned by the job user
  listens there. After a `connected` reply, the stream carries raw bytes
  both ways with half-close, like HTTP `CONNECT`. A `ports` request lists
  the job user's listeners, and with `watch` it streams the list as it
  changes. Both work on every backend: Mac VMs, the Android app host, and
  the local backend.
- **Phone localhost on the Android app host.** While hosting, the app
  opens each job-user listener on port 1024 or higher at the same port on
  the phone's `127.0.0.1` and `::1`, never on a non-loopback address, so
  Chrome on the phone can load `http://localhost:8080`. Each open port
  gets a notification with **Open**, which launches the browser, and
  **Close**. A port is open only while its listener exists. A setting turns
  this off; it's on by default.
- **`azula compute forward`** on clients, like `ssh -L`:
  `azula compute forward [--vm NAME] [--bind ADDR] [LOCAL:]PORT…` listens on
  the client's loopback and carries each accepted connection to the guest
  port over iroh. It holds one authenticated connection and opens a QUIC
  stream for each TCP connection. It works against every host.
- **`azula compute ports`** lists the VM's job-user listeners: port,
  address, process and owning job.
- **Broker.** It forwards `tcp` and `ports` under the existing `exec`
  operation, and a connection whose first request is `tcp` accepts further
  `tcp` streams without re-authenticating. `welcome.features` gains
  `"tcp"`, so a new client gives a clear error against an older host.
- **Spec change:** the Android guest still has no network device. Besides
  the worker on vsock, it now also accepts TCP connections that the worker
  opens to job-user listeners on its loopback for a `tcp` request.
- **Docs.** azula.app `/docs/compute` and `/llms.txt` gain a "see a server
  you started" recipe that replaces any tunnel workaround. `vm/README.md`
  documents the two worker requests and `vm/BROKER.md` the broker side.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `remote-compute`:
  - New requirements for guest port connections, listing guest ports,
    client port forwarding, and phone localhost ports on the Android host.
  - "Android Guest Networking Through The Host" now allows the worker's
    loopback connections to job-user listeners.

## Impact

- **`azula-cli`:**
  - `vm/guest`: the `tcp` and `ports` requests, a `/proc/net/tcp{,6}`
    parser, and listener-to-job attribution. `ping` reports `features`.
  - `src/compute/broker.rs`: `tcp` and `ports` forwarding, and multi-stream
    `tcp` connections.
  - `src/compute/client.rs` and `src/cli/compute_cmd.rs`: `compute forward`
    and `compute ports`.
  - `vm/README.md` §1–2, `vm/BROKER.md`, and `vm/e2e/cloud.sh`.
- **`azula-app`:** a new port publisher in `vmhost-real`, alongside `Proxy`
  and `Bridge`. It holds a watch connection to the worker over direct vsock
  (not through `Bridge`, so it doesn't keep the phone awake), loopback
  listeners, a "Guest ports" notification channel, and a hosting setting.
  It ships when `vmhost.version` moves to an azula-cli release with the new
  worker; the new seed's instance-id reinstalls `azula-guest` at the next
  boot.
- **`azula-site`:** `/docs/compute` and `/llms.txt`.
- **Exposure:** any app on the phone can connect to a port the host opens on
  loopback. Sal chose auto-open over per-port prompts. The setting and
  **Close** are the controls, and nothing is ever bound off loopback on the
  phone.
- **Compatibility:** the protocol is additive. Older clients are unaffected.
  A new client against an older host gets `unsupported` for
  `forward`/`ports`. An older worker leaves phone localhost off.
