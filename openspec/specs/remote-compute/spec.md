# remote-compute Specification

## Purpose

Let a remote azula client — typically a Claude Code or Codex cloud sandbox — run
commands and move files inside Linux VMs on an Apple silicon Mac, over iroh,
authorized by revocable grants, without anything the client sends executing on
the Mac itself. Shipped in azula-cli 0.4.1 (`azula compute`, `azula vm`); see
`design.md` for the architecture and where the wire contract lives.

## Requirements

### Requirement: Compute Hosting Is Apple Silicon macOS Only
`azula compute serve`, `azula compute grant|grants|revoke` and `azula vm create|delete|list` SHALL run only on Apple silicon macOS and SHALL fail with an explanatory error elsewhere. The client verbs `azula compute exec`, `azula compute doctor` and `azula vm start|stop|status` SHALL work on every platform azula supports. Builds and release artifacts for other platforms SHALL NOT require Swift or contain the VM helper.

#### Scenario: Host verb on Linux
- **WHEN** `azula compute serve` runs on Linux
- **THEN** it exits nonzero with a message that compute hosting requires Apple silicon macOS

#### Scenario: Client verb on Linux
- **WHEN** a Linux cloud sandbox runs `azula compute exec -- uname -a` with a valid token
- **THEN** the command runs in the host's VM and the client prints its output

### Requirement: Grants Authorize Remote Compute
A remote client SHALL be authorized only by a grant the host minted. `azula compute grant` SHALL print a token naming the host's endpoint id, the host's relay URL, a grant id, and a secret of at least 256 bits. The host SHALL store only a hash of the secret, together with an expiry, the allowed operations and the allowed VM names.

#### Scenario: Secret only reaches the named host
- **WHEN** a client connects using a token
- **THEN** it sends the secret only on a connection authenticated as the endpoint id the token names

#### Scenario: Host stores no usable secret
- **WHEN** the host's grant store is read
- **THEN** it contains a hash of each secret and not the secret itself

### Requirement: Grant Enforcement And Revocation
The broker SHALL reject a request whose grant is unknown, expired, revoked, or does not allow the requested operation or VM, and SHALL perform no action for it. `azula compute revoke` SHALL make a grant unusable for all new requests immediately. Tokens and secrets SHALL NOT be written to logs or to status output.

#### Scenario: Revoked grant
- **WHEN** a grant is revoked and a client then presents its token
- **THEN** the broker replies with an `unauthorized` error and runs nothing

#### Scenario: Grant scoped to one VM
- **WHEN** a grant allows only VM `build` and the client requests exec in VM `other`
- **THEN** the broker replies with a `forbidden` error and runs nothing

### Requirement: Relay Traffic Honors Proxies
Every azula endpoint SHALL send its relay traffic through the proxy named by `HTTPS_PROXY`/`HTTP_PROXY` unless `NO_PROXY` excludes the relay host, and SHALL verify relay TLS against the operating system's trust store. When `AZULA_RELAY_ONLY=1` is set, azula SHALL NOT attempt direct IP paths.

#### Scenario: Sandbox without UDP
- **WHEN** the client runs in an environment with no UDP egress and a TLS-intercepting HTTPS proxy, whose CA is in the system trust store, that allows the relay host
- **THEN** the client reaches the host over the relay

### Requirement: Compute Doctor Reports The Failing Stage
`azula compute doctor` SHALL check, each with its own deadline, that it can bind, reach the relay, dial the host, authenticate, and (with `--vm`) reach the guest worker. It SHALL report which stage failed, with the relay URL and a hint, and SHALL NOT print credentials embedded in proxy URLs.

#### Scenario: Relay blocked
- **WHEN** the proxy refuses the relay host
- **THEN** `azula compute doctor` fails at the relay stage within its deadline and names the relay URL

#### Scenario: All stages pass
- **WHEN** the relay is allowed and the grant is valid
- **THEN** `azula compute doctor` reports every stage as passed

### Requirement: Jobs Execute Only Inside The Guest
The broker SHALL execute nothing on the host on behalf of a client. An exec request SHALL run its argv directly, with no implicit shell, inside the named VM, as the guest's unprivileged job user, in its own process group.

#### Scenario: No implicit shell
- **WHEN** a client runs `azula compute exec -- echo '$HOME'`
- **THEN** the output is the literal text `$HOME`

### Requirement: Job Streams And Exit Status
stdout and stderr SHALL be delivered as separate byte streams, each in order. Stdin SHALL be closed unless the client requests it, in which case the client's stdin SHALL be forwarded followed by an explicit end-of-file. The client SHALL exit with the job's exit code, and SHALL report a transport or protocol failure distinctly from any guest exit.

#### Scenario: Exit code is preserved
- **WHEN** a client runs `azula compute exec -- sh -c 'exit 7'`
- **THEN** the client process exits with code 7

#### Scenario: Transport failure is not a guest exit
- **WHEN** the connection to the host drops while a job runs
- **THEN** the client exits with an azula transport error code and message, never with a guest exit code it did not receive

#### Scenario: Binary-safe stdin and stdout
- **WHEN** a client pipes a tar archive through `azula compute exec --stdin -- tar -x -C /work` and later pulls it back with `azula compute exec -- tar -c -C /work .`
- **THEN** the files round-trip byte for byte

### Requirement: Job Timeout And Cancellation
A job SHALL be stopped when its timeout (default 15 minutes, at most 24 hours, and never later than its grant's expiry) expires, or when a client holding its grant cancels it: SIGTERM to its process group, then SIGKILL after 5 seconds.

#### Scenario: Timeout
- **WHEN** a job runs past its timeout
- **THEN** it is stopped and the client exits with code 124

#### Scenario: Timeout clamped to grant expiry
- **WHEN** a job is started with a timeout that would end after its grant expires
- **THEN** the job is stopped no later than the grant's expiry

### Requirement: Jobs Outlive Connections
A job SHALL keep running when the connection that started it closes, with two exceptions: a job whose stdin has not reached end-of-file SHALL be cancelled with reason `stdin_lost`, and a job started with cancel-on-disconnect SHALL be cancelled after 60 seconds with no attached client. Job output SHALL be stored in the guest before it is sent, so no client's speed can stall a job.

#### Scenario: Sandbox destroyed mid-build
- **WHEN** the client is killed while a build runs in the guest
- **THEN** the build runs to completion and its output and exit code remain retrievable for 24 hours

#### Scenario: Partial stdin
- **WHEN** the connection closes before the client sent stdin end-of-file
- **THEN** the job is cancelled with reason `stdin_lost`

### Requirement: Reattach Resumes Output Exactly
A client SHALL be able to reattach to a job by its reference and byte offsets per stream and receive the remaining output with no bytes repeated or skipped. When requested bytes are no longer retained, the client SHALL be told the size of the gap rather than receive a silent hole. `azula compute exec` SHALL reattach automatically for a configurable window (default 5 minutes) and, when it gives up, SHALL exit 255 printing the command that reattaches.

#### Scenario: Blip mid-exec
- **WHEN** the connection drops and recovers while a job is producing output
- **THEN** the client's stdout equals the job's complete stdout

#### Scenario: Window exhausted
- **WHEN** the host stays unreachable past the reconnect window
- **THEN** the client exits 255 and prints `azula compute attach <vm>/<job>`

### Requirement: Exec Is Idempotent
Every exec request SHALL carry a client-generated idempotency key. A repeated request with the same grant and key SHALL return the existing job instead of starting another, and the same key with different parameters SHALL be rejected.

#### Scenario: Lost acknowledgement
- **WHEN** the connection drops after the exec was sent but before the job id arrived, and the client resends it
- **THEN** exactly one job runs and the client attaches to it

### Requirement: Grant Owns Its Jobs
Jobs and uploads SHALL belong to the grant that created them. Another grant SHALL NOT list, attach to, or cancel them, and SHALL receive the same `not_found` as for a nonexistent job. Only a grant with the `admin` operation MAY see and cancel every grant's jobs. The broker, not the client, SHALL assign ownership.

#### Scenario: Two sessions share a VM
- **WHEN** grants A and B each run jobs on the same VM and A lists jobs
- **THEN** A sees only its own jobs and gets `not_found` when attaching to one of B's

### Requirement: File Transfer To And From The VM
`azula compute push` and `azula compute pull` SHALL copy files between the client's filesystem and the VM's filesystem, and SHALL NOT be able to address any path on the host. A single-file transfer SHALL be verified by size and SHA-256 at the receiving end and SHALL replace its destination atomically, so the destination is never left partial.

#### Scenario: Digest mismatch
- **WHEN** received bytes don't match the sender's size or digest
- **THEN** the destination is left unchanged and the command exits 1

#### Scenario: Interrupted push
- **WHEN** a push is cut off and run again
- **THEN** it resumes from the bytes already in the guest and the result passes digest verification

#### Scenario: Remote file changed during resume
- **WHEN** a pull resumes but the guest file changed since it began
- **THEN** the pull restarts from the beginning instead of combining two versions

### Requirement: Tree Transfers Extract Defensively
A recursive pull SHALL reject archive entries with absolute paths, `..` components, links resolving outside the destination, entries beneath a symlinked parent, and device or FIFO nodes, and SHALL NOT write outside the destination directory.

#### Scenario: Malicious archive
- **WHEN** the guest returns a tree containing `../escape` and a symlink to `/etc`
- **THEN** the pull fails and nothing outside the destination is created or modified

### Requirement: Multiple VMs Per Grant
A grant SHALL be able to cover several VMs by name or glob. The client SHALL select a VM with `--vm` or `AZULA_COMPUTE_VM`, defaulting to the grant's only VM, and job references SHALL include the VM name.

#### Scenario: Parallel jobs across VMs
- **WHEN** one session runs jobs on VMs `a` and `b` at the same time
- **THEN** both run, and each job reference names its own VM

### Requirement: Live Revocation
Revoking a grant SHALL close that grant's live connections within a few seconds, and the broker SHALL also close them when the grant expires. Its running jobs SHALL continue unless the revocation requests that they be cancelled.

#### Scenario: Revoked mid-stream
- **WHEN** a grant is revoked while its client is streaming a job's output
- **THEN** the connection is closed within 5 seconds and reconnecting is refused

### Requirement: Resource Guards
The worker SHALL refuse new jobs past 16 running per grant or 64 per VM with `busy`. The broker SHALL refuse to start a VM whose memory would exceed host RAM minus 4 GiB with `host_busy`. A VM stop SHALL be refused with `vm_busy` while any jobs run, unless forced by a grant allowed to control VMs. While any VM runs on a Mac host, the broker SHALL prevent idle sleep unless told not to. An Android host instead follows Android Host Sleeps When Idle.

#### Scenario: Stop protects others' jobs
- **WHEN** a grant stops a VM where another grant's job is running, without force
- **THEN** the stop is refused with `vm_busy` and the job keeps running

### Requirement: VM Lifecycle
`azula vm create <name>` SHALL create a VM from a checksum-verified image without modifying the image, giving the VM its own disk, EFI variable store, machine identifier, MAC address and cloud-init instance id. `azula vm start|stop|status` SHALL be served by the broker, and a VM SHALL NOT keep running after the broker that started it exits. `azula vm delete <name>` SHALL refuse a running VM and otherwise remove its bundle.

#### Scenario: Two VMs from one image
- **WHEN** VMs `a` and `b` are created from the same image and both started
- **THEN** each has a distinct machine identifier, MAC address and hostname, and the image file is unchanged

#### Scenario: Broker exit stops VMs
- **WHEN** `azula compute serve` exits while a VM it started is running
- **THEN** that VM is shut down

### Requirement: Guest Worker Isolation
The guest worker SHALL be reachable only through the VM's virtio socket device, exposed on the host as a Unix socket readable and writable only by the host user. The guest SHALL hold no azula identity, grant, token or host credential, and the host SHALL share no directory with the guest except the read-only directory the worker is installed from.

#### Scenario: No network listener in the guest
- **WHEN** the guest's listening sockets are inspected
- **THEN** the worker listens only on vsock, not on any IP address

### Requirement: Android App Host
On Android devices with AVF support for non-protected VMs, the azula app's host feature SHALL host one Linux VM and serve it on `azula/compute/1` through the broker's attach mode. The client protocol, tokens, durable jobs and file transfer SHALL be identical to a Mac host. Hosting SHALL NOT require Google's Linux Terminal app.

#### Scenario: End-to-end check against a phone
- **WHEN** `vm/e2e/cloud.sh` runs relay-only against a token minted by the Android host, while the Terminal app is not running
- **THEN** every step passes, the same as against a Mac host

#### Scenario: Remote stop is refused
- **WHEN** a client runs `azula vm stop default` against an Android host
- **THEN** it gets error `unsupported`, and the VM keeps running until the user stops hosting on the phone

### Requirement: Android Guest Holds No Host Credentials
The Android host's guest VM SHALL hold no azula identity, grant, token or host credential. The broker's host key and grant store SHALL live only in the app's private storage. The guest worker SHALL be reachable only through the app's vsock bridge, which listens on a Unix socket in an app-private directory with mode 0700.

#### Scenario: Guest root finds no secrets
- **WHEN** a job with sudo searches the guest filesystem for the host key or grant store
- **THEN** nothing is found, because they never leave the app's storage

### Requirement: Android Guest Networking Through The Host
The Android host's guest SHALL have no network device. Its outbound HTTP and HTTPS SHALL go only through the host app's proxy, over vsock. Jobs SHALL receive `HTTP_PROXY`/`HTTPS_PROXY` (and the lower-case forms) pointing at it, and apt and git SHALL be configured to use it. The guest SHALL accept no inbound connections other than the worker on vsock and the loopback connections the worker opens to job-user listeners for a `tcp` request.

#### Scenario: Package and source fetches work
- **WHEN** a job runs `sudo apt-get install -y cargo`, `git clone` of a GitHub repository, and `cargo build` with crates.io dependencies
- **THEN** all three succeed through the host proxy

#### Scenario: Inbound only through the worker
- **WHEN** the guest's network interfaces and listening sockets are inspected while the phone has port 8080 open for a job
- **THEN** the guest still has no network device, and the only path into the job's server is a `tcp` request to the worker over vsock

### Requirement: Android Guest Clock
The Android host's guest SHALL set its clock from the network through the host proxy at boot and at least every 5 minutes, because AVF guests have no working RTC.

#### Scenario: Clock after boot and after sleep
- **WHEN** the guest boots, or resumes after the phone slept, and a job runs `date -u`
- **THEN** the time is within a few seconds of real UTC

### Requirement: One-Time VM Permission Grant On The Phone
When `MANAGE_VIRTUAL_MACHINE` or `USE_CUSTOM_VIRTUAL_MACHINE` is missing, the host feature SHALL guide the user through granting both once on the phone, through a Wireless debugging pairing code. No computer SHALL be required. Hosting SHALL NOT start without both grants, and the app SHALL say which grant is missing.

#### Scenario: First-time setup without a computer
- **WHEN** a user with Developer options enabled follows the in-app steps and enters the pairing code shown by Wireless debugging into azula's notification
- **THEN** azula holds both permissions, and hosting can start

#### Scenario: Grants persist
- **WHEN** the phone reboots or azula updates after the grant
- **THEN** both permissions are still granted and no new pairing is needed

### Requirement: Guided Android Host Setup
Hosting SHALL have one entry point that checks, before downloading or requesting anything, whether the phone can host, and says why not if it can't. Sizes SHALL default from RAM and free space. The image download SHALL start when the user commits and run during the permission step. Every setup stage SHALL resume after process death, and setup SHALL reach Ready without further input once permission is granted.

#### Scenario: Phone that can't host
- **WHEN** a user opens hosting on a phone without non-protected AVF VMs, or with too little RAM or free space
- **THEN** the first screen states the reason in one sentence, and nothing is downloaded or requested

#### Scenario: Process death during setup
- **WHEN** the app process is killed during the pairing step or the image download
- **THEN** reopening hosting resumes at the same step, and a download continues from the bytes already verified

#### Scenario: Handoff to a cloud session
- **WHEN** a ready host's user taps "connect a cloud session"
- **THEN** azula mints a short-lived grant and offers a copyable snippet. Pasted into a cloud session that allowlists the n0 relays, the snippet runs `azula compute exec` against this phone.

### Requirement: Android Host Lifecycle
Hosting SHALL run in a foreground service with a visible notification that has a Stop action. The VM SHALL keep running when the app's activities are closed. Stopping hosting SHALL stop the broker and the VM. Jobs that were running when the VM stopped SHALL be reported as `interrupted` after the next start.

#### Scenario: UI closed
- **WHEN** the user swipes azula away from recents while hosting
- **THEN** the VM and broker keep running, and clients keep working

### Requirement: Bounded Guest Stdin Memory
The guest worker SHALL keep at most a fixed amount of a job's unread stdin in memory, and SHALL deliver all of it to the child in order. A child that does not read its stdin SHALL NOT delay a `cancel` frame or the disconnect that cancels a job. If the worker cannot keep the unread stdin, it SHALL cancel the job with reason `stdin_lost`.

#### Scenario: Slow child, large input
- **WHEN** a client sends a job 24 MiB of stdin and the child starts reading one second later
- **THEN** the child reads every byte, in order, and the worker's memory does not grow with the input

#### Scenario: Cancel behind unread input
- **WHEN** a client sends more stdin than the child will read and then sends `cancel`
- **THEN** the job ends with reason `cancelled` within a few seconds

### Requirement: Transfers Act As The Job User
Where the guest worker runs as root with `--run-as`, it SHALL perform every operation on a put's or get's target, part file and parent directories with the run-as user's filesystem credentials and no effective capabilities, and SHALL open a job's `cwd` as that user. If it cannot take those credentials it SHALL fail the request, never fall back to its own. The worker's own records and the state directory SHALL remain the worker's, unreadable to the run-as user.

#### Scenario: Root-only target
- **WHEN** a client pushes a file to a directory that only root may write, such as `/root`
- **THEN** the transfer fails with `io_error` naming the permission error, and nothing is created there

#### Scenario: A transfer's files belong to the job user
- **WHEN** a client pushes a file with missing parent directories into the job user's home
- **THEN** the file and the directories are owned by the job user, and the same client can pull the file back

#### Scenario: A job's working directory
- **WHEN** a job asks for a `cwd` the run-as user can't enter
- **THEN** it ends with `cwd_missing` before it starts

### Requirement: Compute Session Helper
`azula compute session start` SHALL start a background helper for the token's grant that keeps one client endpoint between commands, returning once the broker accepts the grant, and SHALL start no second helper for a grant that has one. Every other `azula compute` client command with that grant's token SHALL use a usable helper with no flag or variable, and SHALL dial the host itself, without delay, when there is none.

#### Scenario: Short commands from fresh shells
- **WHEN** a cloud session runs `azula compute session start` and then a series of `azula compute exec` commands, each from a new shell
- **THEN** each command goes through the helper and spends no time binding an endpoint or registering with the relay

#### Scenario: Started twice
- **WHEN** `azula compute session start` runs while a helper for the same grant is running
- **THEN** it reports the running helper and exits 0, and no second helper starts

### Requirement: Compute Session Helper Isolation
The helper SHALL authenticate a new broker connection with the token for each command, so outcomes, reconnects and exit codes match those without it. It SHALL listen on a 0600 socket named by the grant id in a private directory, serve only its own user, and keep the token in memory only. A command SHALL use a helper only if the directory and socket are its user's alone and the helper serves its grant.

#### Scenario: Socket that is not private
- **WHEN** the helper's socket or its directory can be reached by other users, the socket is a symlink, or the helper behind it serves another grant
- **THEN** commands do not use it and dial the host themselves

#### Scenario: Two commands at once
- **WHEN** two commands run through one helper at the same time
- **THEN** each gets its own authenticated broker connection, and both complete with their own output

### Requirement: Compute Session Helper Lifetime
The helper SHALL exit after its idle limit with no request (default 10 minutes, `--idle`), when the broker refuses its grant or ends it as revoked or expired, and on `azula compute session stop`. `azula compute session status` SHALL report the helper for the token's grant, or with `--all` every helper of the user.

#### Scenario: Grant revoked while a helper runs
- **WHEN** the host revokes the grant while a command streams through the helper
- **THEN** the helper exits, and the command's reconnect and every later command fail with `unauthorized` and exit code 125, as they would without a helper

#### Scenario: Helper killed
- **WHEN** the helper was killed and left its socket behind
- **THEN** the next command dials the host itself at once and succeeds

#### Scenario: Idle
- **WHEN** no command has used the helper for its idle limit
- **THEN** it exits and removes its socket, while a request still in flight keeps it running

### Requirement: Android Host VM Sizing
The Android host SHALL default the guest's memory to the smaller of half the phone's RAM and RAM minus 4.5 GiB, floored to 512 MB, and SHALL cap any override at RAM minus 4 GiB, including one stored by an older version. The guest SHALL keep half the phone's cores online, rounded up.

#### Scenario: Build on an 8 GB phone
- **WHEN** a client runs a clean `cargo build` at the default `-j` on a Pixel 10a host whose guest memory is already resident
- **THEN** the host keeps answering within a second, and lmkd kills no app

#### Scenario: Override from an older version
- **WHEN** a stored override asks for more memory than RAM minus 4 GiB
- **THEN** the guest gets RAM minus 4 GiB, floored to 512 MB

### Requirement: Android Host Stop Under Memory Pressure
Stopping hosting SHALL stop the VM without waiting behind other host work, and the VM stopping that way SHALL NOT be restarted as a crash.

#### Scenario: Stop while the phone is short of memory
- **WHEN** the user taps Stop while the host process is slowed by memory pressure or busy starting the VM
- **THEN** the VM is stopped directly, its memory goes back to the phone, and hosting ends stopped, not restarting

### Requirement: Android Guest Repairs Its Filesystem At Boot
Because the phone may stop the VM at any moment, the Android host's guest SHALL repair the errors its boot filesystem check finds, instead of booting with a read-only root.

#### Scenario: Errors after a forced stop
- **WHEN** a forced stop leaves the guest's root filesystem with errors that a preen pass won't fix
- **THEN** the next boot repairs them and the worker starts

### Requirement: Android Host Sleeps When Idle
The Android host SHALL keep the phone awake only while the VM boots until Ready, while the broker has a connection open to the guest worker, while the guest lists a running job, and for 60 seconds after the last of these. Otherwise it SHALL let the phone suspend. A suspended host SHALL still answer clients, woken by the network, without the user waking the phone. If the guest cannot be asked for its jobs, the host SHALL let the phone suspend.

#### Scenario: Idle host on battery
- **WHEN** hosting runs with no client and no job, unplugged with the screen off
- **THEN** the phone suspends, and hosting costs far less battery than holding the phone awake would

#### Scenario: Reached while asleep
- **WHEN** a relay-only client runs `azula compute exec` against a host whose phone has slept for two hours
- **THEN** the command succeeds in a few seconds, and the guest's clock is within a few seconds of real UTC

#### Scenario: Detached job
- **WHEN** a client starts a job with `--detach` and disconnects
- **THEN** the phone stays awake until the job ends, and may sleep within 90 seconds after it ends

#### Scenario: Long attached command
- **WHEN** a client runs a command that takes minutes, with the phone's screen off
- **THEN** the command runs without pausing, and its output arrives as it is produced

### Requirement: Guest Port Connections
The guest worker SHALL open a TCP connection for a `tcp` request only to a port on which a socket owned by the job user is listening on a wildcard or loopback address, and only to the guest's loopback. After it replies `connected`, the stream SHALL carry the connection's bytes unchanged in both directions, and a half-close on either side SHALL reach the other. The broker SHALL forward `tcp` only for a grant that allows the `exec` operation and covers the VM.

#### Scenario: Reaching a job's server
- **WHEN** a job runs `python3 -m http.server 8080` and a client sends a `tcp` request for port 8080
- **THEN** the worker replies `connected`, and an HTTP request sent on the stream gets the server's response

#### Scenario: Port with no job-user listener
- **WHEN** a client sends a `tcp` request for a port with no listener, or for a port only a root-owned service listens on, such as the Android guest's proxy shim on 3128
- **THEN** the worker replies `error` `not_listening` and opens no connection

#### Scenario: Grant without exec
- **WHEN** a client whose grant lacks the `exec` operation sends a `tcp` request
- **THEN** the broker replies `forbidden` and nothing reaches the worker

#### Scenario: Server closes first
- **WHEN** the guest server closes its side of a forwarded connection
- **THEN** the client's stream ends, and bytes the client sends after that are discarded without hanging the client

### Requirement: Listing Guest Ports
The guest worker SHALL answer a `ports` request with every TCP socket the job user has listening on a wildcard or loopback address, giving for each its port, address, process id and command and, when known, the job that started it. With `watch`, it SHALL send the list again within 2 seconds of any change, until the connection closes. `azula compute ports` SHALL print this list for the chosen VM.

#### Scenario: Listing a job's server
- **WHEN** a job is serving on port 8080 and the client runs `azula compute ports`
- **THEN** the output lists port 8080 with the server's command and the job id

#### Scenario: Watching for changes
- **WHEN** a `ports` request with `watch` is open and the job serving on port 8080 is cancelled
- **THEN** within 2 seconds the worker sends a list without port 8080

### Requirement: Client Port Forwarding
`azula compute forward [LOCAL:]PORT…` SHALL listen on the client's `127.0.0.1` at LOCAL (default PORT) and SHALL carry each accepted connection to PORT in the chosen VM through a `tcp` request, until it is interrupted. It SHALL listen on a non-loopback address only when `--bind` names one. Against a host whose broker does not offer the `tcp` feature, it SHALL exit with code 125 and an error saying the host needs a newer azula.

#### Scenario: Viewing a server from a cloud sandbox
- **WHEN** a job serves on port 8080, and a relay-only client runs `azula compute forward 8080` and then `curl http://127.0.0.1:8080/`
- **THEN** curl prints the page the guest server returns

#### Scenario: Different local port
- **WHEN** a client runs `azula compute forward 3000:8080`
- **THEN** connections to the client's `127.0.0.1:3000` reach port 8080 in the guest

#### Scenario: Older host
- **WHEN** a client runs `azula compute forward 8080` against a host whose broker doesn't list `tcp` in its features
- **THEN** it exits 125 and names the host-side upgrade needed, without listening locally

#### Scenario: Connection to the host drops
- **WHEN** the client's connection to the host drops while `forward` runs
- **THEN** the connections it was carrying close, and the next local connection reconnects to the host and works

### Requirement: Phone Localhost Ports
While the Android app hosts, it SHALL open each job-user listener on guest port 1024 or higher at the same port on the phone's `127.0.0.1` and `::1`, within 5 seconds of the listener appearing, and SHALL never listen for it on any other address. Each open port SHALL have a notification with **Open**, which opens `http://localhost:PORT/` in the browser, and **Close**, which closes it on the phone until that guest listener goes away and returns. The app SHALL close a port and remove its notification within 5 seconds of its guest listener going away, and close all of them when hosting stops. If the phone port is already taken, the notification SHALL say so and offer no **Open**. A hosting setting SHALL turn the feature off; it SHALL be on by default. The port watching SHALL NOT keep the phone awake.

#### Scenario: Opening a job's server on the phone
- **WHEN** a remote client starts `python3 -m http.server 8080` as a job on the phone's host
- **THEN** within 5 seconds a notification offers to open localhost:8080, and **Open** shows the page in the phone's browser

#### Scenario: Server stops
- **WHEN** the job serving on port 8080 is cancelled
- **THEN** within 5 seconds nothing on the phone listens on port 8080 and the notification is gone

#### Scenario: Not reachable from the network
- **WHEN** port 8080 is open on the phone and another device on the same Wi-Fi connects to the phone's address on port 8080
- **THEN** the connection is refused

#### Scenario: Port taken on the phone
- **WHEN** another app already listens on the phone's `127.0.0.1:8080` and a job starts listening on guest port 8080
- **THEN** the notification says port 8080 is in use on the phone and offers no **Open**

#### Scenario: Closed by the user
- **WHEN** the user taps **Close** on port 8080's notification
- **THEN** nothing on the phone listens on port 8080 for that guest listener, and the port opens again only after the guest listener goes away and comes back

#### Scenario: Turned off
- **WHEN** the user turns the setting off
- **THEN** every port the host opened on the phone closes, its notifications go away, and new guest listeners are not opened

#### Scenario: Idle host still sleeps
- **WHEN** hosting runs with the setting on, no job and no client, unplugged with the screen off
- **THEN** the phone suspends, as it does with the setting off
