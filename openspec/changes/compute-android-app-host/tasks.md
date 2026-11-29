The reference prototype is azula-cli branch `compute-avf-host`. It
contains:
- `vm/android-host`, the Java app;
- `vm/avf-seed`, the seed;
- attach mode in `src/compute/local.rs`;
- `azula-guest --job-env-file`.

It passed `vm/e2e/cloud.sh` relay-only on a Pixel 10a on 2026-11-22. Group 1
must finish before groups 2–4. Group 5 needs groups 1–4.

## 1. Feasibility in azula-app

- [x] 1.1 Spike: can Amper build an Android App Bundle with an on-demand dynamic feature module? It must carry a native library that is extracted and exec-able from the split, plus a service in a `:vmhost` process. Verify with `bundletool build-apks --local-testing`, install on the Pixel under a non-`app.azula` id, and exec the split's `libazula.so`. If Amper can't, record the Gradle shell fallback here and get Sal's choice on an AskUserQuestion card.
  - 2026-11-22: **No**, on 0.11.0 or the latest Kotlin Toolchain 0.14.1.
    - `android/app` is its only Android product type; the generated Gradle project can't be customized; [KTC-5242](https://youtrack.jetbrains.com/issue/KTC-5242) is open.
    - What does work, verified on the Pixel 10a as `app.azula.spike`: an `android/app` with a `:vmhost` service plus `jniLibs/arm64-v8a/`. But Kotlin Toolchain forces uncompressed, unextracted native libs (`BundleConfig.pb` `uncompressNativeLibraries`, and `extractNativeLibs` is ignored). So exec of a bundled binary only worked after a one-byte AAB patch.
    - Sal chose (2026-11-22) **base APK plus a JNI broker** (design D3, D6) over the exec-plus-patch path, a separate Play app, a Gradle shell (1–2 weeks), or waiting on KTC-5242.
- [x] 1.2 Manifest additions in `android-app`: the two VM permissions, `FOREGROUND_SERVICE_SPECIAL_USE`, and the `specialUse` host service with `android:process=":vmhost"` and `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` (justification text in design D8). Verify with `aapt2 dump xmltree` on the built APK.
  - 2026-11-23, azula-app main c2b85ec (29fa512):
    - `aapt2 dump xmltree` shows both VM permissions, `FOREGROUND_SERVICE_SPECIAL_USE`, and `dev.azula.vmhost.HostService` with `process=":vmhost"`, `foregroundServiceType=specialUse` and the subtype property.
    - The APK carries `lib/arm64-v8a/libazula_host.so` and `assets/seed.iso`. Both are gitignored outputs of `scripts/vmhost-artifacts.sh` (sibling build, or `--release` download pinned in `vmhost.version`).

## 2. azula-cli

- [x] 2.1 Land `compute-avf-host` on main, together with or after `compute-local-backend` group 1: attach mode, `--job-env-file` (exec test), and `vm/avf-seed`. Verify with `cargo test --lib compute` and the guest test suite.
  - 2026-11-22: merged as azula-cli e4ef3f1. 96 `compute` tests, the guest suites and clippy are clean. Verified on the Pixel 10a: Terminal mode `cloud.sh` ALL PASS, and attach mode (app-hosted AVF VM, no Terminal app, connect-only broker) ALL PASS, both relay-only. The branch and worktree are removed.
- [x] 2.2 The JNI broker: a new azula-cli crate (`android-host-jni`) that builds an `aarch64-linux-android` `cdylib`, `libazula_host.so`, with the NDK. It exposes `start(configJson)`, `stop()`, `mintGrant(ttl, label)`, `listGrants()` and `revoke(id)` over the `compute` attach-mode broker. Release attaches it, plus `vm/avf-seed/build-seed.sh`'s `seed.iso`, as artifacts the app build consumes. Verify the library loads and serves `compute doctor` from a test app on the Pixel, and that the artifacts attach to a dry-run release.
  - 2026-11-23: library done, on azula-cli main (merge deb0668).
    - It's 14.8 MB stripped, 6.1 MB gzipped.
    - On the Pixel 10a the prototype app, installed as `app.azula.avfhost.jni`, runs the broker in-process; `virtmgr` is the app's only child.
    - Relay-only from the Mac: `compute doctor` passes every stage and `vm/e2e/cloud.sh` is ALL PASS. A JNI `revoke` returns true.
    - 2026-11-23, release wiring on azula-cli main (0e8f937):
      - `release.yml` gains an `android-host` job (ubuntu, NDK) and an `avf-seed` job (macos-15). On a `v*` tag they attach `azula-host-android-<version>-aarch64.tar.gz` and `azula-avf-seed-<version>.iso`, each with a `.sha256`.
      - A `workflow_dispatch` build-only run uploads them as workflow artifacts and skips every publish job.
      - Verified: run 45114819456 succeeded. The `.so` is an aarch64 shared object exporting the five `Java_app_azula_vmhost_AzulaHost_*` symbols. The ISO is labelled `cidata` and holds `user-data`, `meta-data`, `azula-guest`, `azula-vsock-proxy` and `azula-timesync`. Both sha256 files match.
      - The tag-triggered attach is first exercised at the next CLI release.

## 3. The host in azula-app (base APK, `:vmhost`)

- [x] 3.1 Port the prototype's `HostService`, `Bridge`, `Proxy` and `Splice` to Kotlin, in new `vmhost-api`/`vmhost-real` modules (the api/real convention), running in `:vmhost` with a notification and a Stop action, and calling `libazula_host.so` instead of a child broker. Resolve the hidden API through `HiddenApiBypass`, with a capability check that disables hosting cleanly when it fails. Verify START reaches a reachable worker in under 20 s on the Pixel 10a after the first boot.
  - 2026-11-23, azula-app main c2b85ec (f96201a):
    - **Modules:** `vmhost-api`, `vmhost-avf-stubs` (compile-only, not dexed), `vmhost-real` and `vmhost-testapp`, in package `dev.azula.vmhost`. The JNI class stays `app.azula.vmhost.AzulaHost`.
    - **Cross-process state:** an atomic JSON file plus `FileObserver`. Mint, list and revoke go over a bound `Messenger`.
    - **On the Pixel 10a as `app.azula.vmhost.test`:** first boot reached RUNNING at about 160 s. A later START had every `compute doctor` stage passing in **17 s**. `vm/e2e/cloud.sh` was ALL PASS relay-only.
    - **Tests:** `vmhost-api` 19 and `vmhost-real` 16 pass.
    - **Not covered here:** disk staging from external files until 3.2 lands; no automatic restart if the whole `:vmhost` process is killed (the UI shows an error).
- [x] 3.2 Image management: download `debian-13-generic-arm64.tar.xz`, verify it against `SHA512SUMS`, extract `disk.raw` with an xz decoder, and grow it to 16 GiB. Check free space first, and show progress. Ship `seed.iso` as an app asset. Verify a corrupted download is rejected and retried.
  - 2026-11-23, azula-app main 8f94075.
    - **API:** `VmHost.provision()` (idempotent, resumable, ends RUNNING), and `HostPhase.PROVISIONING` with `ProvisionStep`, byte progress and `retryable`.
    - **Tests:** vmhost-api 24 and vmhost-real 45. These include a local-HTTP end-to-end test for drop, resume, tamper and low space.
    - **On the Pixel 10a** (fresh `app.azula.vmhost.test`):

      | Step | Time |
      |---|---|
      | Download, 300 MB | 17.6 s (about 17 MB/s) |
      | Verify | 0.4 s |
      | Extract to 1.17 GB, sparse, 16 GiB apparent | 64 s |
      | First boot to RUNNING | 142 s |

    - **Resume and tamper:** a `kill -9` at about 112 MB resumed from the `.part` offset. A tampered `.part` failed SHA-512 and redownloaded from 0. `compute doctor` passed relay-only.
    - **For 3.6:** `pm grant` of these permissions kills the whole app, including `:vmhost` ("changed gids"). `HostService` is `START_STICKY` until setup is complete, so it resumes after the kill (verified after `kill -9`, not yet after a real grant). The UI should also call `provision()` on resume.
- [x] 3.3 The one-time grant: an embedded adb client for wireless-debugging pairing (a pairing code entered in a notification, then TLS) that runs `pm grant` for both permissions, with onboarding screens. Detect existing grants, and say which one is missing. Verify on a phone that has never been granted, with no computer attached.
  - 2026-11-23: modules `selfgrant-api`, `selfgrant-real` and the `selfgrant-testapp` test app (`app.azula.selfgrant.test`), package `dev.azula.selfgrant`.
    - **Implementation:** a pure-Kotlin port of BoringSSL's SPAKE2 (`spake25519.cc`, ISC). Tests regenerate the M and N points from their seeds and check RFC 8032 Ed25519. The adb client flow follows Shizuku's (Apache-2.0) as reference. 36 JVM tests pass.
    - **On the Pixel 10a (Android 17), with neither permission granted and no USB adb grant:**
      - the pairing service is found about 1.8 s after the Settings dialog opens;
      - after the code is entered by notification reply, pairing takes 0.4 s and the grant is done about 2 s later;
      - `dumpsys` then shows both `granted=true`.
    - **Resume:** after `kill -9` mid-flow (phase AwaitingCode), the sticky service restarted and re-prompted about 2 s later, then finished.
    - **`pm grant` kills the app process** (gid change). The restarted service detects both grants and finishes.
- [x] 3.4 The grant UI: mint, copy and QR-code a compute grant, list grants, and revoke them, through the JNI broker's `mintGrant`/`listGrants`/`revoke`. Verify a minted token works from the Mac relay-only.
  - 2026-11-23, azula-app main a62e4cc (S4/S5 of the setup flow). On the Pixel 10a as `app.azula.dev`: a token minted in S5 passed every `compute doctor` stage relay-only and ran `compute exec -- uname -a`. After revoke in S4, the same token failed at auth with "unauthorized".
- [x] 3.5 Find out whether turning Developer options off revokes the grants (design open question). Record the result here and in the onboarding copy.
  - **Answer, on the device (Pixel 10a, Android 17 CP3A.261005.005, 2026-11-25): no.** Turning Developer options off leaves both VM permissions granted and the host working, and the Terminal untouched.
    - Before (19:59 PST): `app.azula.dev` held `MANAGE_VIRTUAL_MACHINE` and `USE_CUSTOM_VIRTUAL_MACHINE` (`granted=true`) and was hosting. Developer options, USB and Wireless debugging were on, and the Terminal app was enabled.
    - Sal turned Developer options off and left "Linux development environment" alone. azula still showed "hosting · running". With Developer options still off, Sal turned hosting off and on: "running again" within about a minute. The host log has the stop at 20:02:07 and RUNNING at 20:02:30, 17.2 s after the start. The system's records agree: the Developer options screen closed at 20:01:32, as it does when the switch goes off, and Settings was opened again at 20:03:05.
    - Turning it off cut adb, USB and wireless, as the source said. After Developer options, USB and Wireless debugging were back on, the Mac reconnected without pairing again.
    - After (20:04 PST): both permissions still `granted=true` on the same install (`firstInstallTime` and `lastUpdateTime` unchanged), hosting running, and the Terminal app still enabled.
  - **Onboarding copy** (azula-app, the grant line and the "done" notification): "you can turn wireless debugging and developer options off now", where it said only wireless debugging.
  - 2026-11-23, from source (not device-tested, because turning Developer options off on the test phone would cut USB adb):
    - **Not revoked.** `PermissionManagerServiceImpl` keeps previously granted `development`-flag permissions (`bp.isDevelopment() && origState.isPermissionGranted`).
    - Settings' `DevelopmentSettingsDashboardFragment.disableDeveloperOptions()` only flips the global setting and calls each controller's `onDeveloperOptionsDisabled`.
    - Onboarding can say "you can turn developer options and wireless debugging off now", pending one device confirmation by someone at the phone.
    - Extended 2026-11-23 from AOSP android16-qpr2-release and android17-release:
      - **The Terminal survives.** `LinuxTerminalPreferenceController` has no `onDeveloperOptionsDisabled` override, so turning Developer options off only greys its row. It doesn't disable the Terminal app or delete its VM. The separate "Linux development environment" toggle (`EnableLinuxTerminalPreferenceController.onCheckedChanged`) does both, so a test must leave that one alone.
      - **Grants survive.** `PermissionManagerServiceImpl` is gone in 16-qpr2 and 17; `AppIdPermissionPolicy.evaluatePermissionState` keeps `RUNTIME_GRANTED` for development permissions.
      - **adb is cut.** `AdbPreferenceController` and `AdbWirelessDebuggingPreferenceController` set both globals to 0. Paired keys stay, but on 17 the 7-day timer of a kept-connected key resets.
      - Pixel's closed SettingsGoogle overlay is unverified, and there's been no device test.
- [x] 3.6 The setup flow, exactly as design D9 (approved by Sal 2026-11-22):
  - S0, the single entry;
  - S1, the capability check with defaults and the "advanced" panel;
  - S2, the checklist, with:
    - detection on resume;
    - just-in-time `POST_NOTIFICATIONS`;
    - mDNS `_adb-tls-pairing._tcp` discovery;
    - code entry by notification reply;
    - automatic grant and return;
  - S3, hands-off provisioning that starts at "set up";
  - S4, Ready, with hosting on/off and grants;
  - S5, the connect sheet, with the snippet as copy, share and QR;
  - the D9 error table.

  Each step persists its state and resumes after process death. Use the existing surface recipes and `*StepContent` pattern, with copy in the azula voice. Verify with Compose UI tests in the `-mock` app for every screen and error state, plus a process-death test on the Pixel for S2 and S3.
  - 2026-11-23, azula-app main a62e4cc.
    - **Code:** `shared/src/dev/azula/ui/host/` (S0–S5) and `HostSetupService`. `VmHost`, `VmPermissionGranter` and `HostPlatform` are bound for Android only; JVM and iOS show no entry.
    - **Hidden in release builds:** the entry shows only in debuggable builds, or after 7 taps on the "profiles & settings" title (labs). That's why there's no CHANGELOG entry yet.
    - **Tests:** 54 new (18 `HostSetupServiceTest`, 36 Compose `HostComputeUiTest`) cover every screen and error-table state. `./check` is green.
    - **Device (`app.azula.dev`, Pixel 10a):** "set up" to Ready took 4 min 50 s, about 13 taps, with no input after the grant. Download and unpack (about 1 min) ran in parallel with S2. The grant came about 6 s after the code, and first boot to RUNNING took about 2.5 min.
    - **Gid kill:** the `pm grant` killed the app and `:vmhost`. The sticky service resumed, and "done — back to azula" landed on the right step.
    - **Deviations:**
      - `VmHost.setPlanOverride` was added so "advanced" can reach the VM.
      - Retry is two automatic attempts, then a button.
      - S2's checklist stays visible, all ticked, until Ready.
- [x] 3.7 Measure setup on the Pixel 10a.
  - **Starting state:** a fresh install under a non-`app.azula` id (e.g. `app.azula.debug`), both VM permissions not granted, Wireless debugging with no paired devices, no computer used for any step. adb stays attached only to record.
  - **Record:** time and deliberate taps from the first "host compute on this phone" to Ready. Measure once with Developer options already on, excluding download time, which is recorded separately. Add the 7-tap Build-number path as a note.
  - **Evidence:** a screen recording (`adb shell screenrecord`) or a screenshot per step, kept with the change. Send the result to Sal with SendUserFile.
  - **Target:** about 2 minutes and about 10 taps. Over that, the flow gets another pass before 4.1.
  - 2026-11-23, Pixel 10a, `app.azula.dev` built from azula-app main plus the fix below.
    - **Starting state:** data cleared, both grants revoked, notifications allowed at first launch, Developer options on, Wireless debugging off with no azula pairing. USB adb stayed attached only to drive input and record.
    - **Result: 3 min 58 s and 11 taps to Ready, 12 with the optional "done — back to azula". Over target.** Contact sheet: [`design-pages/setup-3.7-contact-sheet.jpg`](design-pages/setup-3.7-contact-sheet.jpg); home-network identifiers are redacted. The screen recording went to Sal and isn't committed, because it shows the home Wi-Fi's SSID and BSSID.
    - **Hands-on:** 1 min 32 s from the entry tap to sending the code; the grant was held 0.5 s later. About 40 s of that is the driver pausing to read the screen.
    - **Taps:** host compute → set up → open wireless debugging → the Wireless debugging row → its toggle → OK → allow on this network → pair device with pairing code → pull down the shade → enter code (and type 6 digits) → send. The 12th, "done", only brings the user back: the VM had started 2 s after the grant.
    - **Download** (recorded separately, overlapped with the permission steps): 286 MB in 17.0 s, verify 0.4 s, unpack 64.7 s. The image was ready 82.5 s after "set up", 4.8 s before the grant. It wasn't on the critical path here, but it would be for a faster user.
    - **First boot:** 143.6 s from `run()` to RUNNING. 121.6 s of it (guest uptime 9.8 s → 131.4 s) is `systemd-networkd-wait-online` timing out. The guest has no NIC, and the seed masks that unit only in cloud-final, after the first boot has already paid for it. Without the stall, first boot is about 22 s and the total about 2 minutes.
    - **Bug found and fixed** (azula-app `1140393`): the self-grant flow and the host service shared notification id 7301. The host re-posts it on every download-progress tick, so the code prompt was replaced within about 1.5 s. Run 1 stalled at step 8 because of it; any user whose download was still running would have too. The 3.6 walkthrough missed it because its download had finished first. The same commit keeps the pairing code out of logcat.
    - **Other findings:**
      - Settings opens Developer options with the Wireless debugging row in view, not the subpage. Android 17 exports no entry to the subpage (`:settings:show_fragment` is ignored), so step 4 stays.
      - The heads-up "enter code" is tappable over the pairing dialog, which saves step 9 for a quick user.
      - "done" arrives 12 s after the grant, because of Android's restart backoff for the killed self-grant service. It doesn't delay Ready.
      - Denying notifications at first launch adds 2 taps (from the 3.6 walkthrough). Developer options off adds 7 Build-number taps, plus the PIN and the trip to About phone.
- [x] 3.8 A second pass on setup before 4.1, because 3.7 was over target.
  - **Sal accepted and closed this on 2026-11-24** (card answer, relayed by the parent session), from these numbers: 1 min 45 s measured, and, computed, 2 min 33 s at 3.7's pace and 1 min 53 s without its reading pauses. Not timed on this build: a run with Wireless debugging off.
  - Remove the first-boot `wait-online` stall (about 2 min). The guest's network config should satisfy or skip `systemd-networkd-wait-online` from cloud-init's init-local stage (for example through the NoCloud `network-config`), not mask it in cloud-final. Verify: first boot under 30 s on the Pixel, and no `wait-online` timeout in the console log.
  - Once that's gone, unpack (65 s) becomes the critical path for a fast user. Consider extracting while downloading, or a faster codec.
  - Re-measure as in 3.7. The target is unchanged.
  - 2026-11-23, first pass (azula-cli `fa9dfb1`, azula-app `aedf972`):
    - **`wait-online` stall: removed.** The seed adds a NoCloud `network-config` with a dummy link (`azula0`, 192.0.2.1/32), which cloud-init renders in init-local, so `wait-online` succeeds at once.
      - Under QEMU (no NIC, same image and cloud-init 25.1.4), cloud-init's network stage starts at 3.1 s, against 123.2 s before.
      - On the Pixel, first boot reaches login in 24.8 s, against about 140 s.
    - **Ready now waits for the tools (a D9 fix).** In 3.7, Ready came at getty's login prompt, about 95 s before the seed's `apt-get install build-essential git file` finished. A cloud session connected at Ready could find no git, or a held dpkg lock.
      - On first boot, the host now also waits for the seed's `AZULA-SEED provision rc=` console line, with a 15-min backstop.
      - The S3 copy changed from "about 4 min" to "about 2 min".
    - **Re-measured, run 3:** `app.azula.dev` with data cleared and grants revoked. Wireless debugging was already on, because adb was wireless (the phone had been unplugged), so steps 4–7 of 3.7 were skipped.
      - Entry to Ready (tools installed): **3 min 05 s**.
      - Grant at +44.5 s. Download 17.6 s, then unpack, which the grant's gid kill interrupted 21.5 s in. The unpack restarted from zero and took 64.0 s. Then boot to login 24.8 s, and tools 49.5 s (rc=0).
      - At 3.7's hands-on pace (grant at +93 s, image ready first), Ready would be about **2 min 50 s**, against 3.7's 3 min 58 s before tools, or about 5 min 33 s with them.
      - Doctor passed every stage relay-only. A job saw git 2.47.3 and gcc 14.2, and the guest clock matched UTC. A revoked token got `unauthorized`.
    - **Second pass, 2026-11-23, not yet re-measured on the phone** (the morning's re-measure fills this in):
      - **Unpack while downloading, natively** (azula-cli b503c07, azula-app e3774ac): a threaded liblzma decoder in `libazula_host.so` (`NativeXz`) decodes the archive as it downloads, so the unpack isn't on the critical path, and a gid kill re-decodes from disk in seconds instead of restarting a 64 s unpack. SHA-512 is checked on the bytes that were decoded, before the disk is used. Falls back to the Java decoder. On the Mac, with a 17.6 s simulated download, the disk is ready 0.2 to 0.8 s after the last byte.
      - **apt stall found and fixed** (azula-cli 2570088). Debian's CDN stops answering pipelined HTTP requests, and apt's default depth of 10 made it wait out its 30 s read timeout about half the time, in `apt-get update` and in the package download. It reproduces from any machine: from this Mac over IPv4 and IPv6, with no azula in the path. The seed sets pipeline depth 0, and drops translations, pdiffs and source lists. `apt-get update` went from 8 to 39 s to 5 to 9 s; the 64-package download from 38 to 46 s to 7 to 22 s. The same fix helps every job's `apt-get`.
      - **The tool install** also skips recommends, per-file fsync and the man-db index. Those save about 6 s of dpkg; its 23 s floor is xz decompression.
      - **A download of an image Debian replaces mid-way no longer gets stuck** (azula-app 40d595f): it starts over instead of failing every retry.
      - Verified without the phone: 90 vmhost-real tests and the full `./check`; 18 Rust decoder tests; the tuned seed boots in QEMU with a NIC and provisions `rc=0` with the tools in 17 s.
    - **The Ready gate accepted a failed tool install** (found by an external audit, confirmed in azula-app aedf972): any `provision rc=<n>` and the 15-minute deadline made it Ready, and that was persisted. Fixed on 2026-11-24 (azula-app 3255df0, azula-cli aac8fe9), not yet on a phone:
      - Only the guest's own `rc=0` (git, gcc, make and file run) counts. A failed attempt is shown as "installing tools · no luck yet, trying again". The deadline is an error that a retry fixes, and nothing is ever persisted as done.
      - The smallest retry is in the guest: `azula-provision` is a service that installs until the tools are there, and runs at every boot.
      - Readiness is believed per seed version (`toolsSeedId`, the seed's SHA-256). State from before, including a wrong `firstBootDone`, isn't believed. An app update ships a new seed, so cloud-init reruns and the guest reports again; with the tools in place that's immediate and offline.
      - Tests: 107 `vmhost-real` tests, among them rc=0, a failed attempt, no line at all, the deadline, and the old persisted state.
    - **Re-measured on the Pixel 10a, 2026-11-24, runs 4 and 5** (azula-app 3255df0, whose later main commit adds only the Test Lab harness; seed of azula-cli aac8fe9, byte-identical in the APK; `app.azula.dev` with data cleared and grants revoked; recorded; Wireless debugging already on, because adb was wireless, so 3.7's toggle, OK and "allow on this network" taps were skipped):

      | | Run 4 | Run 5 |
      |---|---|---|
      | Entry tap to Ready (tools in, `rc=0`) | **1 min 45.7 s** | **1 min 44.7 s** |
      | Entry tap to pairing code sent | 44.3 s | 43.5 s |
      | Code sent to Ready | 61.4 s | 61.2 s |
      | Image: download, verify, unpack | 17.7 s, 0.4 s, 0.0 s left to wait | 18.4 s, 0.4 s, 0.0 s left to wait |
      | First boot to login | 24.8 s | 23.8 s |
      | First boot to tools in | 59.4 s | 59.1 s |

      - 7 taps, 1 swipe and the code typed. 3.7's flow, with Wireless debugging off, adds 3 taps: 10 taps and a swipe (3.7 counted the swipe as a tap, so 11).
      - The image was ready 23.9 s and 24.4 s after the entry tap, well before the grant, so the unpack is off the critical path.
      - **At 3.7's pace (code sent at 1 min 32 s) Ready would be about 2 min 33 s.** That's computed, not measured: 92 s of hands-on time plus the 61 s above. About 40 s of 3.7's 92 s was the driver pausing to read the screen; without those pauses it would be about 1 min 53 s. The 2-minute target holds for a user who takes under about 58 s of hands-on time.
      - The flow with Wireless debugging off has not been timed on this build: it needs a USB cable, because Wireless debugging is the only adb link.
      - The Ready gate, the native unpack and the new seed ran on the phone for the first time here. Ready came only after the guest's `rc=0`, and the host stored the shipped seed's id (`toolsSeedId`).
      - **`cloud.sh`, relay-only, on this build: ALL PASS, in 532 s.** About 485 s of it was the 9 MB push and pull, which n0's public relay was rate-limiting: the client and the host both logged `The relay is rate-limiting this endpoint`. Earlier runs of the script took 74 to 90 s, with no throttling noticed. The rest took about 45 s. The grant was revoked afterwards and got `unauthorized`.

## 4. Play

- [x] 4.1 Target API 36 or later, and the Play Console foreground-service declaration with the D8 justification and a demo video. Verify through an internal-testing track upload.
  - Prep done 2026-11-23, nothing uploaded:
    - targetSdk is 36, confirmed in `android-app/module.yaml`. The manifest's `specialUse` services have subtype strings.
    - The declaration text for both services is in [`design-pages/play-declaration.md`](design-pages/play-declaration.md).
    - Release builds failed R8 on main since the host modules landed: the AVF classes are compile-only stubs, so R8 reported them missing. Fixed in azula-app b8fbbea (`android-app/proguard-rules.pro`); `./kotlin build -m android-app -v release` passes, and the JNI class with its native methods and both services keep their names. Run on the Pixel 10a as a release build on 2026-11-24 (below).
    - **Release-build smoke test, Pixel 10a, 2026-11-24** (release variant of azula-app 3255df0 with the id `app.azula.dev`, signed with the local debug key, from cleared data; not debuggable, targetSdkVersion 36):
      - The entry was hidden until seven taps on the Settings title, as designed for the hidden state.
      - Full setup, entry tap to "hosting · running": at most 1 min 53 s, by polling the screen (the same phases as runs 4 and 5 in 3.8). R8 broke nothing in the hidden-API, JNI or service code.
      - Over the relay: `doctor` passed every stage including the guest, `exec` saw git 2.47.3, gcc 14.2, make, file and a clock within 2 s of UTC, and 256 KiB pushed and pulled back identical. The grant was minted, revoked and got `unauthorized`.
      - Hosting off and on again: off stops the VM, on is `running` 20 s later with the tools still in.
      - `cloud.sh` was not run on the release variant (it passed on the debug build, 3.8).
    - **Release CI doesn't package the native library or the seed** (found 2026-11-24): `publish.yml` never runs `scripts/vmhost-artifacts.sh`, and the pinned azula-cli 0.4.2 predates the assets. A v0.0.10 cut today would ship the entry with host compute broken. Needed before the tag: an azula-cli release that carries them (a version tag, Sal's go-ahead), the `vmhost.version` bump, and a fetch step that fails the build if the AAB has neither (done on the un-hide branch, not landed; tested against a fake release: fetch, missing asset, bad checksum).
      - **Fixed and landed, 2026-11-26.** azula-cli v0.4.3 carries `azula-host-android-0.4.3-aarch64.tar.gz` and `azula-avf-seed-0.4.3.iso`. azula-app 0d2e895 pins `vmhost.version` to 0.4.3. `scripts/vmhost-artifacts.sh --release` fetched both and verified their checksums; the seed's scripts are byte for byte azula-cli main's, and the library reports 0.4.3 and exports all nine JNI methods. A release AAB built from them holds `base/lib/arm64-v8a/libazula_host.so` and `base/assets/seed.iso`, which `publish.yml`'s new check confirms, and the check fails for a missing file.
    - **The host entry is un-hidden in release builds** (azula-app 3d5dd95, 2026-11-26): the labs switch is gone; the capability check lifts the hidden-API limits only on a phone that passes everything the public SDK can tell; CHANGELOG has the Added entry and 285 bytes of store notes. The full `./check` passes.
    - **The final demo video is recorded** (2026-11-24, 103 s, un-hide release build, `app.azula.dev`): the declaration's shot list, with network names, addresses, paired devices, azula code and token blacked out and every frame checked by OCR. Uploading it and the link are Sal's.
    - **Un-hide release build on the phone** (2026-11-24, branch not landed): the entry shows on a fresh install with no gesture, on the Home card and in Settings.
    - **Found while recording:** after Stop, the notification and the host screen say "hosting · running" until the teardown ends (9.0 s in one run, at least 14 s in another). Cosmetic, not fixed here.
    - **Shipped and filed, 2026-11-29.** v0.0.10 went to Play internal testing and TestFlight (release 46230609330, publish dry run 46230646172, publish 46232480703, all green), with the host entry shown and target SDK 36. The foreground-service declaration is saved in Play Console: data sync as "Network processing: Other" (IrohService, the background message connection: Play listed it as undeclared too), and special use as "Other" with the description Sal approved. Each has a demo video, as an unlisted Drive link, with network names and codes blurred (Sal's choice). The data-sync video was recorded for this on `app.azula.dev`.
    - **Not yet reviewed by Google:** Publishing overview can send nothing until the app's first review is set up (store listing, content rating, target audience, privacy policy, data safety and more are still pending). The declaration goes with that first submission. Sal chose to close 4.1 with the review pending.
- [x] 4.2 Review the pre-launch report's non-SDK warnings, and record them.
  - **Play makes no pre-launch report for internal-track uploads** (only closed testing), so Sal chose a Firebase Test Lab Robo run instead, the engine behind that report: v0.0.10's release AAB from publish run 46232480703 (`app.azula` 0.0.10, upload-key signed, the 0.4.3 host library and seed inside), Pixel 11 at API 37, 2026-11-29, matrix `robo-0.0.10`. One run of the free quota; nothing billable.
  - **Outcome: success, 790 s, no crash and no ANR.** Test Lab's only issue was a suggestion to provide deep links for Robo. It listed no non-SDK API issue.
  - **Non-SDK APIs, from the run's logcat:** every one is in AVF's `@hide` custom-image API, all **blocklist** (`api=blocked`), none greylist, and all from the app's own code, reached through the hidden-API exemption that LSPosed's `HiddenApiBypass` sets (design D3):
    - At install, `dex2oat` noted "linking: denied" for seven methods the app links against: `VirtualMachineCustomImageConfig$Builder` `<init>`, `setName`, `setBootloaderPath`, `addDisk` and `build`; `VirtualMachineCustomImageConfig$Disk` `RWDisk` and `RODisk`; and `VirtualMachineConfig$Builder.setCustomImageConfig`. That's a compile-time check; it doesn't stop them working once the exemption is in place.
    - At run time, each process (the UI's and `:vmhost`) first probes `VirtualMachineCustomImageConfig$Builder.<init>` by reflection, which is denied, then lifts the limits and logs `avf-reachable=true ... lsposed=true`.
  - **Robo set up hosting end to end:** it tapped "set up", the image downloaded in 193 s with the unpack keeping pace, first boot reached login at 16.6 s and had its tools in at 69.2 s (RUNNING). Test Lab installs apps with `pm install -g`, which grants the VM permissions too, so the one-time pairing wasn't exercised here; real installs go through it.
  - Not done: Play's own pre-launch report, which needs a closed-testing upload.

## 5. Verification

- [x] 5.1 Run `vm/e2e/cloud.sh` from a Claude Code cloud sandbox (`azula-cli` environment) against the feature build on the Pixel 10a, with the Terminal app not running. Record the timings here.
  - **2026-11-29: ALL PASS, in 3 min 38.5 s**, relay-only, from a Claude Code cloud session on Azula-App/azula-cli (environment `azula-cli`; an x86_64 sandbox with 4 CPUs) to the Pixel 10a. The phone ran `app.azula.dev` with the host library and seed built from azula-cli bf7b7be, the code of 0.4.3 (its broker reports 0.4.2, built just before the version bump). The Terminal app wasn't running.
    - Every step passed: doctor, `vm start` and `doctor --vm`; identity; exit code and separate streams; reattach after a forced drop (1,988,895 bytes identical); the 9 MB push and pull through two forced drops, one SHA-256 on all three copies; a source tree pushed, built in the VM and pulled back (an aarch64 ELF); detach, list, attach and logs; a killed client whose job finished anyway; timeout 124 in 5 s.
    - The relay throttled the push once and both transfers lost their connection once, resuming at 2.9 MiB. The whole run took 218.5 s, against 532 s on 2026-11-24 before the relay fix.
    - Doctor from the sandbox: bind 1.1 to 1.9 s, dial 209 to 255 ms, auth 195 to 235 ms, guest 469 ms. The VM had 8 CPUs and 3414 MiB, 3181 MiB available.
    - The session pushed its report into the VM as `cloud-5.1.txt` (no token in it). The token had been in the session's prompt, so the grant was revoked afterwards (18:52:30 UTC, recorded in the host's grant store).
- [x] 5.2 Soak overnight, unplugged with the screen off: a job heartbeats every minute. Record gaps, battery drain and thermal status.
  - Prepared 2026-11-23: `vm/e2e/phone-soak.py` (azula-cli 37a9d4d). It starts the heartbeat job, samples battery, temperature, thermal status, Doze state and the VM process over wireless adb, probes `compute doctor` over the relay, and reports gaps (a paused VM apart from a slow one). Dry-run on the Pixel 10a: 12 of 12 heartbeats, 4 of 4 samples, 4 of 4 probes.
  - **Result, 2026-11-24 (Pixel 10a, Android 17, wireless adb, unplugged in all 61 samples):**
    - **Build:** the dev build installed 2026-11-23 10:32 CST. It predates the Ready gate, the native unpack and the current seed. Its broker code is the same as main's (b503c07 moved it to another file); the provisioning and Ready code is not. The soak hasn't run on the build that ships.
    - **Heartbeats:** 666 from 04:07Z to 15:12Z (11.1 h), 0 missing, longest interval 61 s. Guest clock: 39924 s of wall time against 39924.6 s of uptime, so the VM never paused.
    - **Reachability:** `compute doctor` relay-only passed 61 of 61; adb was lost in none; the VM process was there in 61 of 61.
    - **Idle window, 05:07Z to 14:07Z (9.0 h, 55 samples, screen off, deep Doze IDLE in all):** 541 heartbeats, longest interval 61 s; battery 85% to 67% (2.0% an hour); battery temperature 21.6 to 24.1 C; thermal status 0 throughout; `doctor` 55 of 55, median 2.36 s, 95th percentile 4.4 s, longest 5.0 s.
    - **The first hour doesn't count as idle.** From 04:07Z to about 05:00Z the agent ran apt benchmarks in the same VM and toggled the screen: battery 88% to 85%. The heartbeats ran through it without a gap.
    - Sampling stopped at 14:07Z. From 14:07Z to 15:12Z only heartbeats are recorded.
  - The heartbeat job (`default/j_1ca16f7e9adf6527`) is cancelled, and the 7-day grant is revoked: the token now fails with `unauthorized`.
- [x] 5.3 Run the boot and `cloud.sh` matrix on Firebase Test Lab: Pixel 8 and Pixel 9 on Android 16 (API 36), and Pixel 11 on Android 17 (API 37). The Pixel 10a (API 37) is already covered by the tasks above.
  - **Sal's choices (2026-11-23):** Test Lab; enable the Testing and ToolResults APIs on the `azula-release` project and nothing else; the matrix above. Pixel 6 and 7 are recorded as **unverified**: Test Lab has them only at API 33 and below, under minSdk 34. The un-hide gate (design, Migration Plan) is therefore Pixel 8, 9, 10a and 11.
  - **Found:** the gcloud default project is `azula-release`; billing is off, and both APIs were off. Test Lab has Pixel 8 and 9 at API 34 to 36, Pixel 10 at API 36, Pixel 11 at API 37.
  - **Runner** (2026-11-24, azula-app dd12cbf, `vmhost-ftl/`): a stub app is the instrumented package; `app.azula.vmhost.test` is the separate package that gets the grants, because `pm grant` kills the granted app's processes. Its README has the Test Lab commands.
    - Proven on the emulator (API 36): it installs and runs end to end, the grants reach only the host app, the gid kill is observed, the static arm64 `azula` runs from the device shell, and it reports `CANNOT_HOST` (the emulator has no AVF). Against a simulated host it also proves the pass, retry, hang and dead-broker paths.
    - Unproven until Test Lab runs it: AVF boot, RUNNING, doctor and exec on Pixel 8, 9 and 11, and whether Test Lab allows `pm grant` from its shell and pulls the report (the runner writes to `/sdcard/Download/vmhost-ftl`).
    - Stays within Test Lab's free daily quota (3 of the 5 physical-device runs a day used); nothing billable, and no billing account.
  - **Results, 2026-11-24 (commands and harness as in `vmhost-ftl/README.md`, azula-app dd12cbf, azula-cli b503c07 with the seed of aac8fe9): boot, `doctor` and `exec` passed on 3 of 3**, each with `requireHost=true`, so a pass is a real VM: RUNNING reached, `compute doctor` passed every stage relay-only, and `exec -- uname -a` ran in the guest.
  - **`cloud.sh`'s steps, 2026-11-24, Pixel 8 and Pixel 9: all nine PASS on both** (harness stage 5, landed in azula-app fd8b788; built on 106139e; guest and broker of azula-cli aac8fe9; matrices `vmhost-shiba-36-stage5` and `vmhost-tokay-36-stage5`). Runs 4 and 5 of today's free quota.
    - Every step passed, most as `PASS_THROTTLED`: n0's relay throttled the client in every step on the Pixel 8, and in four of nine on the Pixel 9. `transfer` took 426 s and 421 s: 9 MB pushed in 204 s and 198 s, and pulled in 221 s on both, through two forced drops, with one SHA-256 on all three copies. `reattach` took 54 s and 55 s.
    - The rest are quick: `start` (doctor, `vm start`, `doctor --vm`) 3 to 4 s, `tree` 8 to 9 s with a 1.3 s build in the guest, `detach` 5 to 6 s, `survivor` 7 s, `timeout` 124 in 3.9 and 4.4 s.
    - Both tokens of each run were revoked: the app confirmed it, the file was gone, and the host then refused the token. No `azc1.` string is in either report.
    - Start to RUNNING was 123 s and 124 s, and the runs 669 s and 671 s.
  - **The whole matrix on the 0.4.3 build, 2026-11-26: all five stages and all nine `cloud.sh` steps PASS on Pixel 8, Pixel 9 and Pixel 11.** Harness of azula-app fd8b788; `libazula_host.so` and the seed built from azula-cli bf7b7be (the code of 0.4.3); the shell's static `azula` reports 0.4.3. Runs 1 to 3 of the day's free quota; nothing billable.

    | Device | Android | Start to RUNNING | `transfer`: 9 MB push / pull | `reattach` | Run |
    |---|---|---|---|---|---|
    | Pixel 8 | 16 (API 36) | 140 s | 79 s / 84 s | 21 s | 386 s |
    | Pixel 9 | 16 (API 36) | 166 s | 81 s / 85 s | 22 s | 408 s |
    | Pixel 11 | 17 (API 37) | 101 s | 81 s / 84 s | 21 s | 333 s |

    - Only `reattach` and `transfer` were throttled by the relay; every other step passed outright, in 7 s or less. The transfers took about 40% of the time they did on the earlier build.
    - All tokens were revoked, deleted and then refused by the host; no `azc1.` string is in any report. All three phones run `user`, release-keys builds.
  - **Relay-only pulls failed on the Pixel 10a on 2026-11-24**: 1 MiB pulls got 0 bytes in 150 to 200 s, five times out of five, while pushes and pulls of 256 KiB or less worked. The cause was the broker giving up 10 s after a finished response (fixed in azula-cli bf7b7be). It depends on the path: on Test Lab, the same build pulled 9 MB in each run. **Re-checked on the 10a, 2026-11-26** (library and seed from azula-cli bf7b7be, Mac client from bf7b7be, relay-only): 1 MiB pulls in 9.5 to 9.8 s (3 of 3) and 9 MB pulls in 73.0 s and 72.9 s (2 of 2), all identical, with no lost connection. Pushes took 10.0 s and 74.4 s. The new seed took over at the next start: the guest reported its tools 12.7 s in, Ready at 20.2 s.

    | Device | SoC | Android | Image download (Test Lab network) | First boot to RUNNING, tools in | Start to RUNNING |
    |---|---|---|---|---|---|
    | Pixel 8 | Tensor G3 | 16 (API 36) | 44 s | 86.5 s | 140 s |
    | Pixel 9 | Tensor G4 | 16 (API 36) | 25.7 s | 69.1 s | 104 s |
    | Pixel 11 | Tensor G6 | 17 (API 37) | 167 s | 113.2 s | 290 s |

    - After the download and its hash check, setup waited 0.0 s for the streaming native unpack on all three (1119 MB unpacked; 0.6 to 3.7 s of it syncing), so the download set the pace. `pm grant` from Test Lab's shell works and kills the granted app, as on the 10a. On all three the log has "tools are in" first and RUNNING after it.
    - Doctor, relay-only: dial 47 to 107 ms, auth 74 to 108 ms, guest 224 to 304 ms.
    - The Pixel 11's download took 167 s. The cause (network, mirror or phone) wasn't measured.
    - The Pixel 8 ran a `user`, release-keys build. The other two reports weren't checked for it.
  - **The un-hide gate (Pixel 8, 9, 10a and 11):** Pixel 8, 9 and 11 pass all of it on the 0.4.3 build. The 10a passed `cloud.sh` on the earlier build and the relay-pull probe on 0.4.3's code; 5.1 runs `cloud.sh` on it again, on 0.4.3, from a cloud sandbox. The 10a's earlier leg: the Ready gate, the native unpack, the current seed and `cloud.sh` all ran on it (3.8, runs 4 and 5). Pixel 6 and 7 stay unverified.
    - Note (from Google's pages, not re-checked): Test Lab is deprecated, with a shutdown date of 2027-09-30.

## Workflow follow-up

- On archive, fold the delta into `specs/remote-compute/spec.md`, and add an "Android app host" section to `specs/remote-compute/design.md` that links the findings page.
