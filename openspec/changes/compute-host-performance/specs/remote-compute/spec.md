## ADDED Requirements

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
