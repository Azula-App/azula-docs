## ADDED Requirements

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

## MODIFIED Requirements

### Requirement: Android Guest Networking Through The Host
The Android host's guest SHALL have no network device. Its outbound HTTP and HTTPS SHALL go only through the host app's proxy, over vsock. Jobs SHALL receive `HTTP_PROXY`/`HTTPS_PROXY` (and the lower-case forms) pointing at it, and apt and git SHALL be configured to use it. The guest SHALL accept no inbound connections other than the worker on vsock and the loopback connections the worker opens to job-user listeners for a `tcp` request.

#### Scenario: Package and source fetches work
- **WHEN** a job runs `sudo apt-get install -y cargo`, `git clone` of a GitHub repository, and `cargo build` with crates.io dependencies
- **THEN** all three succeed through the host proxy

#### Scenario: Inbound only through the worker
- **WHEN** the guest's network interfaces and listening sockets are inspected while the phone has port 8080 open for a job
- **THEN** the guest still has no network device, and the only path into the job's server is a `tcp` request to the worker over vsock
