# K61269 trace-buffer fix candidate (OnePlus 15 g5fd report)

Status: **untested experimental candidate**, built after issue #246.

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
