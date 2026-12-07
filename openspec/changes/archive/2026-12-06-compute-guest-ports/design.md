## Context

- **Android app host.** The guest has no NIC. A third-party app can't
  give an AVF VM network, and the app can't accept vsock connections the
  guest starts. The app *can* call `connectVsock(port)` into the guest at
  any time. `Proxy` uses that for outbound traffic (a pool of idle
  connections to guest port 3129), `Bridge` for the broker (guest port 1024,
  exposed as an app-private Unix socket), and `WorkerJobs` for its job
  count. The job user is uid 1000 `azula`. Root services listen on
  `127.0.0.1:3128` (the proxy shim) and port 53 (resolved).
- **Broker.** One request per QUIC connection: `hello`/`welcome`, one
  request, then for forwarded requests it writes the frame to the worker and
  `tokio::io::copy`s raw bytes both ways. It doesn't parse what follows.
  The connection closes when the request ends.
- **Worker.** One request per vsock connection. The first frame selects it.
  Frames are `u32 header_len, u32 payload_len, JSON, payload`
  (`vm/README.md` §1).
- **Idle sleep.** `AwakeKeeper` holds the wake lock while any `Bridge`
  connection is open, while the guest lists a running job, and for 60 s
  after the last of these.
- **Google's Terminal app** forwards guest ports to `127.0.0.1` with a
  guest agent that watches listen states (`tcpstates`), after a per-port
  prompt (`android-pkvm-findings.md`).

## Goals / Non-Goals

**Goals:**
- One worker primitive that both front doors use: the phone's loopback and
  `azula compute forward`.
- Same-port mapping on the phone, so URLs a dev server prints work as
  printed.
- No change to idle-sleep behavior when nothing is being served.

**Non-Goals:**
- UDP, and listeners bound to a specific non-loopback guest address (a Mac
  guest's NAT IP, for example).
- Listeners owned by root (`sudo python3 -m http.server 80`).
- Reverse forwarding (guest reaching a client port, `ssh -R`).
- Remapping a phone port that's taken. That's reported, not worked around.
- A public URL. Sharing beyond the phone or the client stays a job for
  the user's own tunnel.
- A security boundary between grants on the same VM. Every job runs as one
  uid and can already reach every other job's loopback listener.

## Decisions

### D1. One worker request, two front doors

`tcp {port}` in `azula-guest` is the only thing that touches the guest's
network. The phone connects to it directly over vsock, and remote clients
reach it through the broker. That makes `forward` work on Mac, Android and
local-backend hosts alike, and keeps one place that decides which listeners
are reachable.

*Alternatives.*
- A Terminal-style Python shim on its own vsock port, like
  `azula-vsock-proxy`. It would serve only the phone, and Mac and local
  hosts would need a second path.
- A userspace network stack over vsock (gvisor-tap-vsock or passt, the
  "later option" of `compute-android-app-host` D4). It brings inbound ports
  and UDP, but it needs a TUN device and a new daemon in the guest, and it
  doesn't help remote clients. That's out of proportion for "open
  localhost:8080".
- Phone listeners inside the Rust broker, through JNI. Its worker
  connections go through `Bridge`, so `AwakeKeeper` would count a watch as
  a session and never let the phone sleep. It also has no notification UI.
  Kotlin already owns vsock, `Splice` and the notifications.

### D2. Raw bytes after `connected`

The worker replies with one frame, `{"t":"connected","port":8080}` or
`{"t":"error","code":…}`, then splices raw bytes, like HTTP `CONNECT`. It
doesn't wrap the data in frames.

- The broker already copies raw bytes after forwarding a request, so it
  needs no new code for the data path.
- The phone side writes one frame and reads one frame, then hands both fds
  to the existing `Splice.run`. Kotlin needs a header-only codec, not a
  data-frame codec.
- There's no per-chunk header, and half-close maps directly onto vsock
  `SHUT_WR` and QUIC `finish`.

`vm/README.md` §1 states the exception: frames carry everything except the
body of a `tcp` stream after `connected`. Kotlin's header codec gets the
§1 test vector as a unit test, like the other two codecs.

### D3. Which listeners are reachable

The worker reads `/proc/net/tcp` and `/proc/net/tcp6`. It keeps entries
in state `0A` (LISTEN) whose uid is the run-as user and whose local address
is wildcard (`0.0.0.0`, `::`) or loopback (`127.0.0.0/8`, `::1`). It
connects to `127.0.0.1` for IPv4 entries and `::1` for IPv6. It never
resolves a name or connects off-box.

- The uid filter keeps root services off the phone (the proxy shim on 3128,
  resolved on 53) and out of `forward`. A grant gains nothing it couldn't
  already reach with `exec curl`, so `exec` is the right operation to gate
  it (D6).
- Root listeners are a non-goal. On the Android host jobs can `sudo`, but a
  root-owned listener there is almost always an accident.
- Attribution (`pid`, `cmd`, `job`) is best-effort. The worker matches
  socket inodes to `/proc/<pid>/fd` links of job-user processes and maps the
  pid's process group to a job. If it can't, the field is null. It does
  this only when the set of listeners changes.

`tcp` with no matching listener is `not_listening`. Concurrent `tcp`
connections are capped at 256 per worker (`busy`).

### D4. Watching for listeners

`ports {"watch":true}` keeps the connection open. The worker polls
`/proc/net/tcp{,6}` once a second while at least one watcher is
connected, and sends `{"t":"ports","ports":[…]}` whenever the filtered set
changes, plus once at the start. With no watcher it doesn't poll.

*Alternative:* the eBPF `tcpstates` tracepoint, as Terminal uses. It needs
root, BPF and a kernel config the stock cloud kernel may not have. Polling
two small files while a phone is attached costs nothing measurable, and the
guest doesn't run at all while the phone is suspended.

`ping` gains `"features":["tcp","ports"]` so the app and broker can tell an
older worker apart without sending it an unknown request, which would be a
protocol error.

### D5. The phone side: `PortPublisher` in `vmhost-real`

- **Watching.** Once the VM is Ready, `HostService` starts it next to
  `Proxy`. It pings the worker over a direct `connectVsock(1024)` and stays
  off if `features` lacks `ports`. Otherwise it opens a direct `ports`
  watch. Direct, not through `Bridge`, so `AwakeKeeper` doesn't count it.
  When the watch drops (worker restart, VM stop) it closes everything and
  retries with backoff while hosting continues.
- **Opening.** For each listener with port ≥ 1024 that isn't suppressed,
  it binds `ServerSocket`s on `127.0.0.1` and `::1` at the same port. Android
  apps can't bind below 1024. It never binds `0.0.0.0`. If the IPv4 bind
  fails with `EADDRINUSE`, the port is "in use on this phone". An `::1`
  failure alone is ignored, since browsers try both.
- **Carrying connections.** Each accepted socket gets a new
  `connectVsock(1024)`, a `tcp` frame, a read of the reply, then
  `Splice.run(Tcp, Fd)`. An `error` reply closes the local socket. These
  connections don't take the wake lock: someone on the phone is using them,
  and a running server job already holds it.
- **Notifications.** One per port in a low-importance "Guest ports"
  channel, grouped under the hosting notification. The text is
  `localhost:8080 · python3 -m http.server (j_f858…)`, with **Open**
  (`ACTION_VIEW http://localhost:8080/`) and **Close**. **Close** unbinds
  and suppresses that (port, socket inode) pair. A new listener on the same
  port has a new inode and opens again. The "in use" variant has no
  **Open**.
- **Setting.** "Open job ports on this phone" under hosting settings, on
  by default. Turning it off closes everything and stops the watch.

### D6. Broker: forwarding, multi-stream `tcp`, features

- `tcp` and `ports` join `FORWARDED` under `OP_EXEC` and the VM check.
  `ports` from a remote client is one-shot: the broker drops `watch`.
- A connection whose first request is `tcp` stays open after that stream.
  The broker keeps accepting bi-streams on it, and each one's first (and
  only) frame must be another `tcp` request. That avoids a new QUIC
  handshake and `hello` (about 0.4 s through the relay) for each browser
  connection. Revocation and expiry already close live connections. A
  non-`tcp` frame on a later stream gets `bad_request`, and that stream is
  closed.
- `welcome.features` becomes `["jobs","files","tcp"]`.
- Each carried TCP connection is a `Bridge` session on the Android host, so
  the phone stays awake while a remote `forward` has traffic open. That's
  correct: someone is using the server.

### D7. Client: `azula compute forward` and `compute ports`

- `forward [--vm NAME] [--bind ADDR] [LOCAL:]PORT…` binds every spec
  before dialing, so a busy local port fails fast with exit 1. Then it
  dials and authenticates once and checks `features` (exit 125 without
  `tcp`). Each accepted socket opens one bi-stream with a `tcp` request.
- If the connection drops, the open streams end. The next accept redials,
  with `--reconnect` semantics like `exec`.
- It prints one line per spec,
  `forwarding 127.0.0.1:8080 -> default:8080`, then a line per connection
  on stderr only with `-v`.
- A non-loopback `--bind` prints a one-line warning that the port is now
  reachable from the network.
- `ports [--vm NAME] [--json]` prints a table: `PORT ADDRESS PID JOB
  COMMAND`.
- The session helper isn't involved: `forward` is itself a long-lived
  process holding one connection.

## Risks / Trade-offs

- [Any app on the phone can reach an open port, and Sal chose auto-open
  over prompts] → Loopback only, job-user listeners only, ports ≥ 1024,
  **Close**, and a global setting. The docs say plainly that open ports are
  visible to every app on the phone, as with Terminal's forwarding once
  allowed.
- [Another app squats the port first, and **Open** would land on it] → We
  only offer **Open** for a port we bound ourselves. A squatted port shows
  "in use" without **Open**.
- [A web page in the phone's browser can send requests to an open localhost
  port (CSRF, DNS rebinding)] → The same exposure as any dev server on a
  laptop. Chrome's Private Network Access blocks most public-to-localhost
  requests. Documented, not otherwise mitigated.
- [Remote `forward` traffic keeps the phone awake] → Only while a
  connection is open, which is when someone is using it. Idle keep-alive
  connections close when the browser or curl ends.
- [Throughput over n0's relay is tens of KB/s for bulk data] → That's
  enough for pages and APIs. Direct paths are much faster, and the
  phone-local path runs at vsock speed (about 8 MB/s, measured for the
  proxy).
- [Attribution scans `/proc/*/fd`] → Only job-user processes, only when
  the set of listeners changes, and it can fail to null.

## Migration Plan

1. Release azula-cli with the worker, broker and client changes. Mac hosts
   pick up the new worker when the host updates azula. Local-backend hosts
   pick it up on `local-setup`.
2. Bump azula-app's `vmhost.version` to that release. The new seed has a
   new cloud-init instance-id, so `azula-guest` is reinstalled at the next
   VM boot. `PortPublisher` stays off until `ping` reports `ports`.
3. Rollback: the setting turns the phone side off. An older client never
   sends `tcp`, and an older app never watches.
