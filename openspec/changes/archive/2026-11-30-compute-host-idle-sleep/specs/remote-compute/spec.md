## ADDED Requirements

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

## MODIFIED Requirements

### Requirement: Resource Guards
The worker SHALL refuse new jobs past 16 running per grant or 64 per VM with `busy`. The broker SHALL refuse to start a VM whose memory would exceed host RAM minus 4 GiB with `host_busy`. A VM stop SHALL be refused with `vm_busy` while any jobs run, unless forced by a grant allowed to control VMs. While any VM runs on a Mac host, the broker SHALL prevent idle sleep unless told not to. An Android host instead follows Android Host Sleeps When Idle.

#### Scenario: Stop protects others' jobs
- **WHEN** a grant stops a VM where another grant's job is running, without force
- **THEN** the stop is refused with `vm_busy` and the job keeps running
