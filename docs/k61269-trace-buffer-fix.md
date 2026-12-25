# K61269 trace-buffer fix candidate (OnePlus 15 g5fd report)

Status: **experimental, unreliable on-device results**.  The first 2026-12-25
log from the original #246 reporter confirms the trace-buffer change is
active (the original page-discovery blocker moves), but two attempts in that
boot exited 13 at selinux/fake-uid. A later log shows a full success
(uid 0, KernelSU loaded, exit 0), but that boot reports
`BOOT_REASON=kernel_panic,oops:_fatal_exception`, not a clean boot.
These results show 20625 can work but is not validated or stable; do not
present it as a working fix or supported build.

## Report and finding

Issue #246 (OnePlus 15 CPH2749, OxygenOS 17.0.1.203(EX01), Android 17,
kernel `6.12.69-android16-6-g5fd39602326e-ab16372235-4k`, KernelSU) reports
that temporary root stopped working. The pasted log shows both preflight
attempts ending in:

```text
[-] page event ids not found (records=8192 pairs=192 votes=0)
PLANT_FAIL (enforce=Enforcing)
exploit exit=13
```

The small 8192-byte capture and zero votes match a ring smaller than the
page-event discovery window. The shared C source already contains
`grow_trace_buffer()` / `restore_trace_buffer()`, but both call sites were
gated by `PLANT_RELIABILITY()`, which defaults to 0 and is defined only by
the HONOR K66118 profile. `libk61269.so` is built through the frozen
`rust-kplant-legacy` wrapper from `K61269_plant.c`, so its binary did not
contain `buffer_size_kb` or restore strings.

## Candidate change

- Add `PLANT_TRACE_BUFFER_FIX` (default 0) in `exploit/src/plant_core.inc`.
- Enable it only in `K61269_plant.c` (value 1).
- Use `PLANT_RELIABILITY() || PLANT_TRACE_BUFFER_FIX` only at the two
  `grow_trace_buffer()` calls and two `restore_trace_buffer()` calls
  (probe path, main path, fail_exit, park_forever).
- Leave all other `PLANT_RELIABILITY()` branches (page-free order handling,
  split-window fallback, spray/free policy, churn paths) disabled for
  K61269. This is not a wholesale enable of the HONOR reliability profile.
- `grow_trace_buffer()` asks 8192KB then 4096KB, reads the value back,
  no-ops when the ring is already >=8192KB, and restores the original
  per-CPU size at normal exit, fail_exit, and parking. It does not force
  changes on devices whose ring is already large enough.

## Builds

- Rebuilt with the existing legacy wrapper and NDK r27 (API31):
  `libk61269.so` 448,336 bytes, SHA-256
  `5283F6964399ADF575F8BD8B655804209800856837A8F3D4C2BF5D5D5488B9D1`.
  Old binary: 447,240 bytes, no `buffer_size_kb` string; new binary has
  `buffer_size_kb`, `buffer_size_kb restored`, and its grow log string.
  ELF e_machine=183 (AArch64).
- Local experimental
  `2.6.10-op15-k61269-tracebuf-preview`/20625: 34,802,285 bytes,
  SHA-256 `95733B7DD4D7EFBB5550995F848F2644ED7670B2A94387CFDA11673850433649`;
  packaged libk61269.so matches the rebuilt binary. Stable defaults stay
  2.6.10/20610 until validation.
- Published prerelease (experimental-build run51527453982 from main
  `7ce1d59`): https://github.com/kpgc10kai/Shark-en/releases/tag/exp-20625-90
  `Shark-en_2.6.10-op15-k61269-tracebuf-preview.apk`: 43,088,765 bytes,
  SHA-256 `6177CB9FBB230D2A68C63868BB019A3590196152ABC80F157941A2A0CE59B193`;
  versionCode20625, stable signing cert, packaged libk61269.so matches
  `5283F696...B9D1`. Delivered to #246 in comment8023700270. Still
  untested; no stable release yet.
- This is a source-derived candidate, not proof of a fix. The reporter's
  clean-boot log, Shark-en version, backend and raw fingerprint are still
  requested in #246; the configuration remains 3/3 pending and no support
  is promised.

## First on-device report against 20625 (2026-12-25 JST)

- Original reporter `Solar-cmd` posted
  [comment 8057089199](https://github.com/kpgc10kai/Shark-en/issues/246#issuecomment-8057089199)
  with `shark-en-live-log-1798176189879.txt` (9,953 bytes, 159 lines,
  SHA-256 `b6cb291d06876cbb8ea4f09c0951e60185ed1542258c92ef039448b8725644e6`).
  They report running `2.6.10-op-15-k61269-tracebuf-preview` right after a
  reboot and say they cannot confirm the new build works.
- **The trace-buffer change is active:** first attempt logs
  `[trace] buffer_size_kb=8195 (was 1410)`. Page discovery changes from the
  original `records=8192 pairs=192 votes=0` failure to
  `page_alloc=334 page_free=332 pairs=1029 votes=1026`. The original
  page-event-id discovery blocker is therefore no longer limiting this log.
- **Attempt 1** (21:19:48, `BOOT_REASON=reboot,userrequested`):
  fake_cred succeeds; `stage selinux` reports `free_seen=1`, then
  `burst hit=0 after 3006ms`, `stage selinux failed`, `FAIL=selinux`,
  `PLANT_FAIL (enforce=Enforcing)`, `exploit exit=13`,
  `KernelSU module not loaded`. Trace buffer is restored to 1410.
- **Attempt 2** (21:20:06, same boot, after failed zombies were held):
  selinux succeeds, then `stage fake_uid` fails with
  `burst hit=0 after 3015ms`, `FAIL=fake-uid`,
  `PLANT_FAIL (enforce=Permissive)`, `exploit exit=13`, KernelSU not loaded.
  This retry is not an independent clean-boot sample and should not be
  counted as another clean attempt. The user was asked not to retry again
  in the same boot.
- The log says `reboot,userrequested`, not the requested full power-off/on.
  The missing exact fingerprint/versionCode/clean-boot evidence still keeps
  `needs-info` on #246. No EDL/flash/device action was performed by us.
- Replied in English with the triage at
  [comment 8057194906](https://github.com/kpgc10kai/Shark-en/issues/246#issuecomment-8057194906).
  The K61269 configuration remains **3/3 pending** and 20625 remains
  experimental; no fix, support, or stable promotion is promised. An earlier
  one-line “test build is working” comment from another user had no
  versionCode/device/log evidence and cannot outweigh this detailed failure.

## Later #246 log: one real success, but on a panic-origin boot

- At 2026-12-25 05:38:05Z (14:38 JST) `Solar-cmd` posted a second log with
  “It seems like it is rather unreliable, this is a sucessful run after
  another restart”:
  [comment 8057345828](https://github.com/kpgc10kai/Shark-en/issues/246#issuecomment-8057345828),
  `shark-en-live-log-1798176997938.txt` (6,117 bytes, 106 lines,
  SHA-256 `5056c1b4a0c7781b82296e3de80d6ffa651d06783cdfcdef62926bd27df43070`).
- This run does reach **success**: `buffer_size_kb=8195`, selinux and
  fake_uid hit, `PLANT_OK`, `LATE_LOAD_RC=0`, `uid=0(root)`,
  `context=u:r:ksu:s0`, `Enforcing`, `kernelsu ... Live` and
  `exploit exit=0`, `KernelSU module loaded`. The trace buffer restores to
  1410. So 20625 demonstrably can complete under the right runtime state.
- **It is not a clean-boot sample:** line 3 reports
  `BOOT_REASON=kernel_panic,oops:_fatal_exception`. It occurred after earlier
  failed attempts that held zombies. The previous `reboot,userrequested`
  boot had two failures (selinux then fake-uid). The third logged run
  succeeds on a panic-origin boot. This is evidence of success-capability
  and unreliability, not 3/3 clean-boot validation.
- Replied in English at
  [comment 8057806892](https://github.com/kpgc10kai/Shark-en/issues/246#issuecomment-8057806892):
  acknowledge the real success chain, do not count it toward3/3, ask to avoid
  more attempts in a failure-contaminated boot and if testing further use a
  full power-off/on with one attempt only. Exact versionCode/fingerprint
  still useful. Status stays experimental/3/3 pending; no stable support or
  fix promised. `needs-info` remains.

## Offline interpretation after the two logs (15:30 JST own-side)

No device test or code change was made from this comparison.

- The original deterministic blocker is removed: both logs show the larger
  trace buffer and usable page-event votes (1029 pairs/1026 votes).
- `fake_cred` succeeded in every logged attempt (first-boot attempt 1,
  same-boot retry, and the panic-origin boot). The failures are not a wrong
  fake-cred target or a consistently invalid profile offset.
- In the first boot, attempt 1 then fails at `selinux`: `free_seen=1` but
  `burst hit=0 after 3006ms`; attempt 2 gets through selinux and fails at
  `fake_uid`: `burst hit=0 after 3015ms`. The panic-origin success log hits
  at those stages after 674/281/272ms respectively. This is consistent with
  nondeterministic victim-page reclamation/spray timing, not a deterministic
  stage-logic or address error. The exact cause is unproven.
- In `plant_core.inc`, K61269 enables the trace grow/restore calls through
  `PLANT_TRACE_BUFFER_FIX`, but not the other `PLANT_RELIABILITY()` branches.
  Those disabled branches include more detailed page-free detection
  (`scan_page_free` order check at ~line 624), split-window page discovery
  (only relevant when the original discovery still fails), PID/theft
  diagnostics, post-free re-free handling, and continuous small allocations
  while waiting for a hit. This makes them plausible follow-up diagnosis
  points, but the logs do not prove any one would fix the burst misses.
- A narrow next investigation (not implemented, not built) would be to add
  K61269-only diagnostics around the post-`free_seen` wait to see whether
  the victim page is taken by another allocator or merged out of reach,
  before enabling extra churn/allocation policy. Do not enable the whole
  HONOR/iGreen `PLANT_RELIABILITY` path on speculation; its policies were
  deliberately left off for K61269 and may have separate crash/reboot risk.
- Further device attempts should wait for a new reviewed build and follow
  the full power-off/on, one-attempt-per-boot protocol. The current result
  remains a real success capability plus mixed reliability, not 3/3.
