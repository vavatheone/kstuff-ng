# kstuff-ng Rest Mode investigation status

Last updated: 2026-12-30 (post-update + controlled wake tests)

## 0.0 BREAKTHROUGH — controlled Rest Mode tests on `82bee201` + SMP `1.7beta14a`

- **Wake test 1 (no outfit manager loaded): SUCCESS.**
  - Console slept 18:16:57 → woke 18:18:02 (PS clock).
  - Kernel log shows `[Syscore App] Resume App : 0x18 PPSA26344 => SCE_OK`,
    `[SceLncService] Completed resuming PPSA26344`,
    `[AvControl] video owner is switched to registered app(appId=0x18)`.
  - No AppCrash, no frozen keepalive, no Kill App, no coredump/FPKG resume failure;
    Yōtei (pid 108) stayed running. Log saved: `%TEMP%\yotei_diag\kernel_wake_82bee201.log`.
- **Wake test 2 (new outfit manager loaded, `ada-lunar-qipao` active): FAILED.**
  - Slept 18:20:46 → woke 18:22:04 (only ~78 seconds of sleep!).
  - At resume, **Yōtei crashed immediately**: `SCE_SYSCORE_EVENT_APP_CRASH`,
    `SceLncService AppCrash: pid={0x0000006c} appId={0x00000018}`, `mDBG: Debughandler
    crashed(108:101944 code 0xb)`, coredump sequence, debug handler failure 0x3a.
  - Only after that did kstuff show its gate/validation sequence: `fresh ShellCore
    request; holding app resume`, `app swap settled after 6500 ms threads=16`,
    `FPKG patch installed successfully`, `original FPKG worker restore failed`,
    `request=0x1 denied`; system killed Yōtei (`Kill App : 0x18`) + frozen keepalive.
  - Watcher log shows the outfit equip program woke and logged `EQUIP hero changed;
    restoring what remains`, then alpha write/verify failed because the game was already
    going down. Saved logs: `kernel_wake2_mod.log`, `sm_debug_wake2_mod.log`,
    `watcher2.log`, `child2.log` in `%TEMP%\yotei_diag`.
- **Conclusion so far:** the Rest Mode failure in these tests is triggered by the outfit
  mod being active while Yōtei is suspended; it is not simply a fixed sleep-duration
  issue (failure at ~78 s vs success at ~65 s without mod). The earlier "kstuff wake
  bug" symptoms (frozen keepalive, worker restore fail, denied gate, black screen) are
  downstream of the game crashing at resume. Longer sleep may increase the chance but is
  not required; kstuff's handling of a crashed suspended app still turns it into the
  console-level hang.
- **Next isolation test:** run Yōtei with the manager/input hook loaded but outfit
  disabled (`enabled=0`, no equip child) and sleep/wake. If that succeeds, the active
  equip child / game modifications are the trigger; then implement suspend-aware mod
  behaviour (cleanly unequip/stop equip child and restore game state when system leaves
  WORKING, reapply after wake) and retest. If it also crashes, the watcher's hooks/preset
  state alone are incompatible with app-swap resume.

## 0. TL;DR / current state

- **Autoload target for kstuff-ng:** `local/kstuff-ng-main-82bee201` — upstream
  EchoStretch/kstuff-ng `main` `82bee201` (2026-12-30 10:57 UTC), built by
  `vavatheone/kstuff-ng` Actions run `52797964898`, SHA-256
  `ae1261814c2a02e66aa1275b05f6cacf4e96e7fbede0413c585f7b790e8cc6cc`.
  (Added 2026-12-30; takes effect on next reboot/loader start.)
- **Fallback kstuff slot kept:** `local/kstuff-ng-main-60a5937b` (upstream `60a5937b`,
  SHA-256 `a321b48555c7e75fb8e821eb21ae30f81f3291ba1518161b4816cff79b22d5e3`).
- **Autoload target for ShadowMountPlus:** `local/shadowmountplus-1.7beta14a`
  (drakmor/ShadowMountPlus prerelease `1.7beta14a`, published 2026-12-23 20:47 UTC,
  ELF 3,667,760 bytes). Added 2026-12-30; takes effect on next reboot.
  Old `repo/shadowmountplus@e8cce5d1` (`v1.17beta13b`) is still in place as fallback.
- **Bad experimental kstuff slot `local/kstuff-ng-fix1` (fork `9406a0c`) was removed
  and deleted from the console on 2026-12-30**; its branch is preserved only in the
  fork as `experiment/early-release-v1`.
- `/data/pldmgr/autoload.txt` now:
  - `local/kstuff-ng-main-82bee201`
  - `!3000`
  - `local/shadowmountplus-1.7beta14a`
  - `!3000`
  - `repo/nanodns@e8cce5d1`
- Backups: `/data/pldmgr/autoload.txt.before-kstuff-fix` (original main-60a5937b
  stack) and `/data/pldmgr/autoload.txt.before-dec30-update` (fix1 stack).
- **Reboot pending:** the running console was still booted with the previous
  kstuff/ShadowMount processes (ShadowMount log showed v1.17beta13b, build
  2026-12-23T17:33:08Z). No reboot was triggered; ask the user before rebooting.
- Rest Mode wake bug: not fixed yet by upstream `82bee201` (no gate/worker changes in
  the 17 commits after `60a5937b`, though `8f87ebef` and `c8f21363` touch 11.60 paths).
  Re-test with logging after the update.

## 1. Environment

- PS5 firmware: **11.60** (retail).
- Game: **PPSA26344** Ghost of Yōtei v02.002 (app id `0x18`).
- Jailbreak payload manager: pldmgr at `/data/pldmgr`, WFM on port 8888,
  ShadowMount+ v1.17beta13b (itsPLK mirror / drakmor build 2026-12-23) on port 10101.
- Working autoload stack (before experiment):
  1. `local/kstuff-ng-main-60a5937b` (`!3000`)
  2. `repo/shadowmountplus@e8cce5d1` (`!3000`)
  3. `repo/nanodns@e8cce5d1`
- Mod stack also present: Yōtei outfit manager (not autoloaded; launched manually) and
  `/data/yotei-outfit/ps5-reboot.elf` (WFM `launch-elf` reboot helper, built in
  `vavatheone/ps5-yotei-outfit-mod-beta`).

## 2. kstuff-ng versions

### 2.1 v1.06 / older slot (`repo/kstuff-ng@e8cce5d1`)

- Previously used slot in pldmgr: `repo/kstuff-ng@e8cce5d1` (v1.06-era build).
- Symptom with Yōtei open in Rest Mode: kernel panic on wake. Captured A53/kernel log
  showed kstuff FPKG resume installing the patch, coredump/IODUMP timeouts, A53 SDBGP
  transaction failure, FPKG install error, and A53MM panic (the class of failure tracked
  upstream as EchoStretch/kstuff-ng issue #79 / PR #131).
- Replaced with upstream main `60a5937b` to get the APPSWAP/A53MM settle wait added by
  PR #131 (`c01655d`, "enable APPSWAP/A53MM settle wait on FW 11.60+ MSGBUF resumes").

### 2.2 Latest upstream at the time of testing (`60a5937b`, live slot `kstuff-ng-main-60a5937b`)

- Upstream: EchoStretch/kstuff-ng main, HEAD `60a5937b` (2026-12-28 12:55:43Z,
  "perf(fpkg): drop redundant test race and trim alias readback spans").
- Installed in pldmgr local slot `kstuff-ng-main-60a5937b` (ELF 2,217,144 bytes;
  SHA-256 `a321b48555c7e75fb8e821eb21ae30f81f3291ba1518161b4816cff79b22d5e3`).
- It boots and FPKG games launch. Rest Mode wake with Yōtei suspended no longer panics
  at the kernel level, but fails as follows.
- **Kernel log from failed wake (saved excerpt, 2026-12-28 ~20:53):**
  - console entered sleep 18:55:38, woke 20:53:19, system resume started
  - kstuff sequence:
    - `fpkg-resume: manager: state=1000 pattern=0x3000003e8`
    - `fpkg-resume: security_flags bit 0x04 restored`
    - `fpkg-resume: original callback contexts restored mounts=1`
    - `fpkg-resume: fresh ShellCore request; holding app resume`
    - `fpkg-resume: manager: validation begin`
  - kernel/system:
    - APPSWAP swap-in for appid `0x18` (Yōtei)
    - `[SceShellCore] Main thread has frozen in sceLncServiceKeepAlive() for 1 seconds`
    - `... for 2 seconds`
    - `... for 3 seconds`
    - `[Syscore App] Kill App : 0x18 PPSA26344`
  - kstuff after the kill:
    - `fpkg-resume: app swap settled after 6000 ms threads=16`
    - `fpkg: Installing FPKG patch. Please wait...`
    - `fpkg: Waiting for 3 unchanged MDSR reads`
    - `fpkg: Writing GET_BACKTRACE handler via lane0 ...`
    - `fpkg: [!] GET_BACKTRACE stock response on lane1; retrying worker on lane0`
    - `fpkg: Worker check passed: 74/74 records, table restored; ...`
    - `fpkg: FPKG patch installed successfully (1/0).`
    - `fpkg-resume: manager: validation end rc=0`
    - `fpkg-resume: original FPKG worker restore failed`
    - `fpkg-resume: request=0x1 denied`
  - VSH/ShellCore resumed (`System Resume end`, white light), network services stayed up,
    screen stayed black; Yōtei process was dead.
- **Mechanism:** kstuff's ShellCore hook (`resume_gate` in
  `src/core/shellcore_hooks/fpkg_resume.asm`) sends `FPKG_RESUME_REQUEST` before
  `forceResumeAllApps` and waits for kstuff's power monitor. `poll_power_gate_request`
  sets `validation_required=1` but deliberately does **not** complete the gate for a
  retained FPKG mount; the monitor then runs `fpkg_manager_resume()`:
  - `wait_for_app_swap_idle()` on FW ≥ 11.60 (added by PR #131) waits for
    `SceAppswapIo`, `SceAppswapComp*`, `SceTaskQ: a53mm*` threads to go quiet:
    60 polls × 100 ms = **6000 ms** in the live log.
  - `restore_fpkg_ready()` installs the MSGBUF FPKG patch (A53/coredump IPC).
  - `resume_original_fpkg_workers()` wakes the FPKG plaintext mount worker.
  - Only then is the gate completed (`request=0x1 confirmed`).
- The system's `LncService` keepalive watchdog kills the suspended app after ~3 s of
  frozen `sceLncServiceKeepAlive`, i.e. **before** the 6 s settle + install can finish.
  Killing the app also likely makes `resume_original_fpkg_workers()` fail (and/or the
  plaintext worker path itself is unverified on 11.60 — see §4).
- Net result: worker restore fails, gate is denied, app is killed, display handoff gets
  stuck. PR #131 fixed the A53MM panic but introduced/exposed this app-kill path on
  11.60.

### 2.3 Upstream update applied 2026-12-30 (`82bee201`)

- Latest upstream `EchoStretch/kstuff-ng` `main`: `82bee201` (2026-12-30 10:57 UTC,
  "perf(fpkg): escalate alias-1423 race copy window (0x20000 -> 0x60000 -> 0x171140)").
- `60a5937b...82bee201` is 17 commits. Relevant `< 14.00` / core changes:
  - `8f87ebef` fpkg(a53): validate polled MSGBUF read replies and use kevent on < 14.00
  - `c8f21363` core: top up and freeze kmalloc pool before IDT handover on all firmwares
  - `3e3adc75` fix(uelf): log and forward unhandled kernel #GP to stock int13_handler
  - `5accaea0`, `e1da1893`, `8bd0c39b`, `dcffa506`, etc.
  - No commits change `poll_power_gate_request` / `wait_for_app_swap_idle` /
    `resume_original_fpkg_workers`; the Rest Mode gate/keepalive issue is expected to
    remain until separately fixed.
- Built in fork `vavatheone/kstuff-ng` run `52797964898`; installed as
  `local/kstuff-ng-main-82bee201` (SHA-256 `ae1261814c2a02e66aa1275b05f6cacf4e96e7fbede0413c585f7b790e8cc6cc`).
- Also updated ShadowMountPlus to prerelease `1.7beta14a` (2026-12-23 20:47 UTC) in
  slot `local/shadowmountplus-1.7beta14a` (old repo slot kept). Upstream default branch
  `1.7` is at `34206a50`; installed prior slot was `v1.17beta13b` build
  2026-12-23T17:33:08Z (latest non-prerelease).
- Bad `kstuff-ng-fix1` slot was deleted; `/data/pldmgr/autoload.txt` now points to
  `kstuff-ng-main-82bee201` and `shadowmountplus-1.7beta14a`.
- Verification of the new kstuff build requires a reboot/loader restart (not yet done).

## 3. First experimental fix and why it was not safe

### 3.1 What was changed

Fork: `vavatheone/kstuff-ng` (from `EchoStretch/kstuff-ng` at `60a5937b`).
Commit: `9406a0c` — "fpkg: release app resume before settle/install on FW 11.60-13.60".
File changed: `src/fpkg/fpkg_manager.c`.

1. Added `int settle_on_resume;` to `struct power_monitor_state`.
2. Added `early_release_resume_gate(monitor)`:
   - only for `0x1160 <= fw < 0x1400`
   - sets `settle_on_resume = 1`
   - logs `FW %04x releasing app resume before validation; will settle app-swap threads before FPKG install`
   - calls `complete_resume_gate_request(monitor, 1)` immediately so ShellCore's
     `forceResumeAllApps` is not blocked by the 6 s wait.
3. Called it for `FPKG_RESUME_REQUEST` in both the `!count` (no retained FPKG mounts)
   and bottom retained-mounts branches of `poll_power_gate_request()`.
4. `fpkg_manager_resume()` now waits for swap idle based on `settle_on_resume` as well
   as the existing `resume_requested == FPKG_RESUME_REQUEST` check (for < 0x1400).
5. Added staged fallback logging in `resume_original_fpkg_workers()` (profile/kekcall/
   mount-count/call/worker/pending/suspended).
6. No changes to boot-time FPKG installation or other firmware paths.

Build: GitHub Actions workflow (upstream `.github/workflows/build.yml`) succeeded,
including `KSTUFF_OBS=1` build check and payload build; run `52385473876`.
Artifact: `kstuff.elf` 2,217,144 bytes, SHA-256
`e956cbd115755ea6c16053e32bc13648fb0c75b84b6f2a17bf45701be3cec522`.

### 3.2 Deployment done on console

- Uploaded to `/data/pldmgr/payloads/local/kstuff-ng-fix1/kstuff.elf` +
  `meta.json` (slot verified byte-identical).
- Backed up autoload to `/data/pldmgr/autoload.txt.before-kstuff-fix`.
- Rewrote `/data/pldmgr/autoload.txt` first entry to `local/kstuff-ng-fix1`.
- Triggered a reboot via `/data/yotei-outfit/ps5-reboot.elf` through WFM
  `launch-elf` **while the user was playing Yōtei** — process mistake; user was not
  asked first.
- Normal boot with `kstuff-ng-fix1` worked (Yōtei/mods ran), but on Rest Mode wake the
  console failed to come back (user report: "your kstuff was not able to boot" /
  "from rest mode").
- **No kernel log of the failed `fix1` wake has been retrieved yet.** The console went
  offline (ping failed) right after; if it was power-cycled, the ring buffer log is gone.
  The diagnostic log lines added in `9406a0c` would have shown whether early release ran
  and which `worker restore:` check failed.

### 3.3 Suspected reasons `9406a0c` failed (to confirm with logs)

1. **Releasing the gate before worker restore is unsafe on its own.** If
   `resume_original_fpkg_workers()` fails (as it did in the 60a5937b log), the code path
   sets FPKG readiness to suspended and sets `early_resume_failed=1`. With the gate
   already returned READY, Yōtei is already resuming/running while its fake-pkg plaintext
   mount worker is still parked/FKG disabled, so the game/console can hang (black screen).
2. **The worker-restore failure may be independent of the app kill.** The 11.60 firmware
   profile in `include/fpkg-firmware-profile.h` has `cleanup_resume = 0`, so
   `relocated_resume_entry()` uses the native `worker` entry. Commit `498ffa2` states
   "Plaintext mounts have no SBL key pair, so the native resume worker never returned for
   them"; `cleanup_resume` was only added/verified for 14.22/14.40/14.42. If 11.60's
   plaintext mount also needs a cleanup-resume entry (not yet located), worker restore
   will fail even with the app alive, and any early-release design deadlocks the game.
3. **Install after app thaw may still collide with A53/PFS activity.** The settle wait
   was designed to run while apps are still frozen at the gate; releasing the gate lets
   the app run during the wait/install window. `wait_for_app_swap_idle()` only watches
   `SceAppswapIo`/`SceAppswapComp*`/`SceTaskQ: a53mm*` thread activity, and its 100 ms
   sampling may not cover post-thaw A53MM activity; a collision with the MSGBUF install's
   coredump IPC can hang/panic.
4. **Unverified assumption:** that `fix1` actually loaded at boot on the test after
   reboot. Boot logs/`kstuff.elf` running probe were not checked before the user tested
   Rest Mode.

## 4. Key open facts needed for the proper fix

- Capture kernel log from a `fix1` wake if possible; otherwise capture a fresh
  baseline wake with `60a5937b` and detailed instrumentation. Needed lines:
  - did `releasing app resume before validation` / `request=0x1 confirmed` appear?
  - `Main thread has frozen ...` / `Kill App` present or not?
  - which `worker restore:` stage failed (if any)?
  - `app swap settled after ...` value with early release.
- Confirm whether 11.60 plaintext-mount worker restore works when the app is alive
  (needs diagnostic build with no behavior change or early-release only + logs).
- Locate 11.60 kernel's `cleanup_resume` equivalent if native worker doesn't clear
  pending/suspended for plaintext mounts. Upstream profiles only populate it for
  14.22/14.40/14.42.

## 5. Next iteration plan (do not repeat the same mistake)

### Step 0 — recovery/revert (completed 2026-12-30)

1. Restored autoload off the bad slot; `/data/pldmgr/autoload.txt` now points to
   `local/kstuff-ng-main-82bee201` and `local/shadowmountplus-1.7beta14a`.
2. Deleted `/data/pldmgr/payloads/local/kstuff-ng-fix1`; old slots remain in place.
3. Reboot/loader restart pending: do not reboot or run Rest Mode tests without explicit
   user approval; user must save and stop playing first.

### Step 0b — baseline test of updated upstream stack

- With user approval and after reboot, confirm `82bee201` and ShadowMount `1.7beta14a`
  are running via kernel/debug logs.
- Reproduce Rest Mode wake with Yōtei suspended exactly once, capturing the kernel log
  before any power cycle:
  - if it still kills Yōtei / denies gate, proceed to instrumented baseline;
  - if `8f87ebef`/`c8f21363` changed behavior, re-evaluate worker restore and timing.

### Step 1 — instrumented baseline (diagnose, no behavior change)

- Build a fork slot (do not autoload; load only with user present) from `60a5937b` with:
  - detailed logs around gate hold, keepalive timing, `wait_for_app_swap_idle` per-poll
    thread activity, `restore_fpkg_ready` timing, and `resume_original_fpkg_workers`
    per-stage/mount results.
  - optionally print `monitor->resume_requested`, `no_retained_mounts`,
    `early_resume_armed`, worker/pending/suspended before/after each step.
- Reproduce wake with Yōtei suspended; capture kernel log before power cycling.
- This determines whether the primary blocker is (a) keepalive kill during gate hold,
  (b) plaintext worker restore on 11.60, or both.

### Step 2 — proper fix design candidates

1. **If 11.60 plaintext worker restore is broken:** locate/implement 11.60
   `cleanup_resume` path or avoid native worker dependency for plaintext mounts; verify
   worker restore succeeds while app is held. Without this, no gate timing change can
   keep Yōtei alive on wake.
2. **Avoid long gate hold without exposing app to parked FPKG workers:**
   - Prefer making FPKG patch revalidation fast enough (<3 s) or detect/reuse an already
     valid wake patch instead of full MSGBUF IODUMP install; or
   - release gate only after worker restore/FPKG readiness is assured, and move the
     swap-settle wait off the critical path if a non-colliding install path exists.
   - Avoid early-releasing the gate before FPKG readiness/worker restore; that design
     is what `9406a0c` did and it failed live.
3. **Fallback if kernel-side fix is not yet safe:** keep upstream `60a5937b` and disable
   "Keep Applications Suspended" in PS5 Rest Mode settings so Rest Mode closes Yōtei
   cleanly; revisit kstuff once logs identify the exact failure.

### Step 3 — validation protocol

- Never put an experimental kstuff in autoload without user approval; keep old slot and
  autoload backup.
- Ask user before any reboot, game close, or Rest Mode test.
- Verify normal boot first (check running kstuff build/sha in kernel log), then launch
  Yōtei, confirm mod works, then user saves/stops and enters Rest Mode.
- Capture kernel log after every wake; only mark success when Yōtei pid survives, no
  keepalive kill, worker restore succeeds, and `request=0x1 confirmed` appears.

## 6. Useful paths / commands

- Working slot: `/data/pldmgr/payloads/local/kstuff-ng-main-60a5937b/kstuff.elf`
- Bad experimental slot: `/data/pldmgr/payloads/local/kstuff-ng-fix1/kstuff.elf`
- Autoload backup: `/data/pldmgr/autoload.txt.before-kstuff-fix`
- Reboot helper: `/data/yotei-outfit/ps5-reboot.elf` (WFM `POST /api/launch-elf`)
- ShadowMount+ kernel log API: `POST http://192.168.1.95:10101/api/v1/kernel-log`
  with `{"max_bytes":262144}`.
- WFM: `http://192.168.1.95:8888` (`/api/list`, `/fs?path=...`, `/api/upload/*`,
  `/api/launch-elf`).
- Yōtei outfit manager UI: `http://192.168.1.95:8174/api/state`.
- Local kstuff fork clone: `%TEMP%\kstuff-ng`; fork remote
  `https://github.com/vavatheone/kstuff-ng` (main at `9406a0c`).
- Saved failed wake kernel log from `60a5937b`: `%TEMP%\yotei_diag\kernel.log`.
