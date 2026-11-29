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
`azula compute session start` SHALL start, for the grant of the token it is given, a background helper that keeps one client endpoint between commands, and SHALL return once the helper has reached the host and the broker has accepted the grant, printing one line with the helper's pid, socket path, grant id and idle limit. Run again for the same grant, it SHALL report the running helper and start no other. While a helper runs, every other `azula compute` client command given a token for that grant SHALL use it with no flag or environment variable, and SHALL dial the host itself, without added delay, when there is no usable helper. For each command the helper SHALL open a new broker connection and authenticate it with the token, SHALL NOT carry two requests on one broker connection, and outcomes, reconnects and exit codes SHALL be what they are without a helper. The helper SHALL listen on a Unix socket of mode 0600, named by the grant id, in a 0700 directory under the compute directory; SHALL serve only processes of its own user; and SHALL hold the token in memory only, never on disk, on its command line, in its environment or in logs. A command SHALL use a helper only if the directory and socket are its user's alone, the helper runs as its user, and the helper serves its token's grant. The helper SHALL exit after its idle limit passes with no request (default 10 minutes, `--idle`), when the broker refuses its grant or ends it as revoked or expired, and on `azula compute session stop`. `azula compute session status` SHALL report the helper for the token's grant, or with `--all` every helper of the user.

#### Scenario: Short commands from fresh shells
- **WHEN** a cloud session runs `azula compute session start` and then a series of `azula compute exec` commands, each from a new shell
- **THEN** each command goes through the helper and spends no time binding an endpoint or registering with the relay

#### Scenario: Started twice
- **WHEN** `azula compute session start` runs while a helper for the same grant is running
- **THEN** it reports the running helper and exits 0, and no second helper starts

#### Scenario: Grant revoked while a helper runs
- **WHEN** the host revokes the grant while a command streams through the helper
- **THEN** the helper exits, and the command's reconnect and every later command fail with `unauthorized` and exit code 125, as they would without a helper

#### Scenario: Helper killed
- **WHEN** the helper was killed and left its socket behind
- **THEN** the next command dials the host itself at once and succeeds

#### Scenario: Socket that is not private
- **WHEN** the helper's socket or its directory can be reached by other users, the socket is a symlink, or the helper behind it serves another grant
- **THEN** commands do not use it and dial the host themselves

#### Scenario: Two commands at once
- **WHEN** two commands run through one helper at the same time
- **THEN** each gets its own authenticated broker connection, and both complete with their own output

#### Scenario: Idle
- **WHEN** no command has used the helper for its idle limit
- **THEN** it exits and removes its socket, while a request still in flight keeps it running
