# kstuff-ng Rest Mode investigation status

Last updated: 2026-12-28 (late evening)

## 0. TL;DR / current state

- **Production/working kstuff slot:** `local/kstuff-ng-main-60a5937b` (upstream EchoStretch/kstuff-ng
  `60a5937b`, SHA-256 `a321b48555c7e75fb8e821eb21ae30f81f3291ba1518161b4816cff79b22d5e3`).
- **Experimental slot (BAD — DO NOT USE):** `local/kstuff-ng-fix1` (fork `vavatheone/kstuff-ng`
  commit `9406a0c`, built by run `52385473876`, SHA-256
  `e956cbd115755ea6c16053e32bc13648fb0c75b84b6f2a17bf45701be3cec522`).
- `/data/pldmgr/autoload.txt` currently still starts with `local/kstuff-ng-fix1`
  (unless reverted after this file was written).
  Backup of the working autoload: `/data/pldmgr/autoload.txt.before-kstuff-fix`
  (first line `local/kstuff-ng-main-60a5937b`).
- The experimental build booted the console but **failed to come back from Rest Mode**
  (user report; kernel log from that failed wake has not been captured yet).
- The PS5 was unreachable (ping failed) when this file was written, so autoload has not
  yet been reverted. No further reboot/sleep tests should be run without asking the user.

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

### Step 0 — recovery/revert (requires console WFM + user approval)

1. Restore `/data/pldmgr/autoload.txt` from
   `/data/pldmgr/autoload.txt.before-kstuff-fix` (first line back to
   `local/kstuff-ng-main-60a5937b`).
2. Verify autoload content; remove `/data/pldmgr/payloads/local/kstuff-ng-fix1`
   (bad slot). Old slot remains untouched.
3. Do not reboot or run Rest Mode tests without explicit user approval; user must save
   and stop playing first.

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
