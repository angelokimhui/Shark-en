Shark-en is the English derivative of [Yunnijian/Shark](https://github.com/Yunnijian/Shark).
It is an independent fork, not an official upstream build.

- English documentation and English UI strings (Chinese kept in `values-zh`)
- Signed with the fork's own release key, so future releases update in place
- Package `com.shark.kty` (installs alongside the old `com.pyb110.onekey` build)

Root is temporary and disappears after a reboot. The kernel build must match
one of the versions below **exactly**; anything else is rejected.

## Fork changes (v2.6.10-dada)

- **Xiaomi 15 (dada) on HyperOS 4 / Android 17 is supported in stable builds.**
  Kernel `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` is resolved as
  `CVE66118_XIAOMI15` and runs `libk66118.so` without the experimental gate;
  HyperOS 3 / Android 16 support is unchanged.
- **Custom manager package override.** Home → Root manager now has a
  **Manager package** row for renamed or spoofed manager APKs (for example a
  YukiSU build with a non-default package name). When an override is active,
  the root-manager row shows **Custom** so long package names do not squeeze
  the row layout. The selected manager type
  stays the flavor used for native behavior, while the package override is
  persisted per manager flavor and passed as `PYB110_MANAGER_PKG`
  (`PYB110_MANAGER` keeps the flavor). The value is validated, used by
  preflight, launch, hot-switch, the CVE61157 stage script, and the Rust
  runner handoff, and triggers the **Untested manager** warning and
  confirmation. `QUERY_ALL_PACKAGES` was added so Android package visibility
  does not hide the custom package from the app. The Rust wrappers
  (`libk66118.so`, `libk61238.so`, `libk61258.so`, `libk61269.so`,
  `libv2502.so`, `libv2502w.so`, `libv2562.so`, `libcph2841.so`, and the
  `libk61821*.so` runners) were rebuilt from the updated source; the
  `libk66118.so` build is the one used by Xiaomi 15.
- **Direct release publishing.** Pushes to `main` (and manual workflow
  dispatches on `main`) publish the non-debug APK and checksum to the
  `v<versionName>-dada` GitHub Release. The tag follows `versionName`: a
  version bump creates a new release tag, while rebuilding the same version
  updates that release's assets.
- **Xiaomi 15 profile routing.** The `6.6.118-android15-8-g0908354dac1b-ab16143355-4k`
  kernel already uses the same exact profile constants as the verified POCO
  X7 Pro/F7 HyperOS 4 port (`ports/xiaomi-hyperos4-66118/README.md`), but
  Xiaomi 15 previously fell through to the experimental generic
  `CVE66118_HYPEROS4` route and was converted to `UNSUPPORTED` when
  `ALLOW_EXPERIMENTAL_PROFILES=false`. `resolveHyperOs4Variant()` now
  recognizes `dada` as its own `CVE66118_XIAOMI15` variant. Generic HyperOS 4
  remains experimental.

## What's new in 2.6.10

Shark-en 2.6.10 is the current stable release. It adds the verified OnePlus
12 CPH2581 GLO profile for Android 16 and retains all 2.6.9 manager-aware
fixes.

### Verified: OnePlus 12 CPH2581 GLO, kernel 6.1.118

- The exact kernel `6.1.118-android14-11-o-g64180ab070e5` is enabled in
  stable builds and resolved as `CVE-2026-98260-6.1.118-OP12`.
- Three consecutive clean-boot successes were reported on test build 20620
  with KernelSU Next v3.4.2 (33355-5) + Shizuku: History entries at
  09:44:28 (7.4s), 10:15:40 (7.2s) and 10:19:19 (7.6s) all show Success.
  The reporter confirmed a separate clean boot before each run and no
  same-boot retries.
- Each of the three full logs contains one exploit start, no
  `already resident` line, a fresh `late-load rc=0`, uid 0, resident module
  and `exploit exit=0`. The manager screenshot shows Working / LKM (GKI2) /
  Jailbreak mode / Custom.
- **KernelSU Next is the only verified manager for this profile.** The
  other six real managers remain selectable with the Untested manager
  warning and confirmation. A fresh install defaults to KernelSU Next.
  SUSFS remains disabled for this profile.
- This closes the 20618/20619 failures: the 6.1.118 device has a 7 KB
  default trace buffer. The runner now keeps its enlarged buffer through
  discovery, calibration, timer capture and both plants, and restores the
  original per-CPU value on normal process exit. The verified profile and
  its logs are documented in `docs/op12-16.0.3.500-61118-candidate.md`.

### Upgrade

- Stable 2.6.10 uses versionCode **20610**. If a test build with versionCode
  20610 or higher is installed (including 20616 and the 20618/20619/20620
  OP12 previews), uninstall it before installing 2.6.10.
- All 2.6.9 fixes remain: manager-aware CVE61157 runners, FinaSU on
  `CVE61157_FLOURITE`, restored CPH2841 choices, and raw classifier-field
  diagnostic logging.

## What's new in 2.6.9

Shark-en 2.6.9 is the current stable release. It fixes the over-broad
root-manager availability in 2.6.8 and delivers working manager-aware
runners for the CVE61157 variants. The verified KernelSU runners are
unchanged.

### Manager-aware runners and FinaSU on FLOURITE

- Shark-en 2.6.8 exposed untested manager options too broadly. The
  device-specific CVE61157 libs embedded a stage script with
  `PKG=me.weishu.kernelsu` hard-coded; selecting FinaSU on Redmi Turbo 3
  (`CVE61157_FLOURITE`) still loaded KernelSU's `ksud` ([#232](https://github.com/kpgc10kai/Shark-en/issues/232)).
  That run was not a FinaSU success and did not count toward verification.
- 2.6.9 rebuilds the timer core for the nine device-specific variants with
  package-aware manager handoff. The original verified KernelSU runner is
  left unchanged; non-KernelSU choices use the new `lib*_mgr.so`.
  CPH2841 returns to its verified KernelSU/KernelSU Next choices only.
- All CVE61157-family profiles can now attempt all seven real managers.
  Untested choices show **Untested manager**, require explicit risk
  confirmation before One-click root, and skip auto-root-on-boot.
  The generic OnePlus 12 helper's verified set is KernelSU/FinaSU/BakaSU
  with four untested additions; other variants are verified with KernelSU
  only except as promoted below. The older X300 Pro `CVE61258_X300PRO`
  chain stays bundled-KernelSU-Next only, and Dynamic Switching stays
  limited to supported kernels.
- **FinaSU on `CVE61157_FLOURITE` is promoted to verified; its warning and
  confirmation are removed.** Three fresh-boot runs on the 20616 test
  build starting 06:49:59, 06:52:27 and 06:54:58 all returned SUCCESS
  (19559 / 19535 / 22352 ms), using `pkg=me.yuki.fina`, ksud 2.1.1 (uapi 7)
  and FinaSU v2.1.1 (33448-7) with a fresh late-load each time. They
  reached uid 0, Enforcing and a resident module; the FinaSU screen showed
  Working / Jailbreak mode / LKM. The reporter confirmed each attempt was
  a clean restart with no same-boot retry; a fourth success after
  uninstalling KernelSU measured 19229 ms. All other manager choices on
  that profile and the other eight variants remain untested with warnings.

### Diagnostics and experimental status

- History logs now record the raw `CLASSIFIER_MODEL`, `CLASSIFIER_DEVICE`
  and `CLASSIFIER_PRODUCT` fields separately from the display `MODEL`.
  This prevents market-name display values from being confused with
  `Build.*` inputs used by the profile resolver.
- The experimental OnePlus 12 6.1.118 candidate from #233 is kept behind
  the experimental build flag and is not enabled or supported in stable
  2.6.9. Its first candidate run stopped before any UAF attempt at page
  event ID discovery; it is not verified.

### Upgrade

- Stable 2.6.9 uses versionCode **20609**. If a test build with versionCode
  20609 or higher is installed (including the 20616 manager-handoff
  preview and 20618 OP12 6.1.118 candidate), uninstall it before installing
  2.6.9.
- The policy details are in `docs/profile-policy.md` and the manager runner
  provenance is in `docs/cve61157-manager-aware-runners.md`.

## What's new in 2.6.8

Shark-en 2.6.8 attempted to extend the profile-based self-risk policy to
root managers. Its manager availability was too broad, as corrected above.
All existing profiles, warnings and known risks remain.

### Untested root-manager choices

- The original 2.6.8 build incorrectly exposed additional choices on the
  device-specific CVE61157 variants (for example Redmi Turbo 3 /
  `CVE61157_FLOURITE`) and CPH2841. Do not rely on those choices; see the
  correction above. The previously tested manager sets remain the verified
  sets.
- Selecting a manager not verified for the active profile shows
  **Untested manager** on Home, requires explicit risk confirmation before
  One-click root, and skips auto-root-on-boot. The user proceeds at their
  own risk; no support is promised.
- Promotion rule: three consecutive clean-boot successes reported for the
  same profile/manager, with per-boot logs, manager version/backend and
  Shark-en version/versionCode, are required to adopt the combination
  officially and remove its warning.
- The X300 Pro `CVE61258_X300PRO` chain remains bundled-KernelSU-Next only
  (no other manager is offered there). Dynamic Switching remains restricted
  to kernels supported by `supportsUniversal()`.
- Validation scope: the signed preview `2.6.8-manager-preview` / versionCode
  20612 was installed on the existing OnePlus 12. The Root manager list
  showed all seven managers; selecting the untested KernelSU Next showed
  **Untested manager**, and with Shizuku authorized One-click opened the
  confirmation dialog. Only Cancel was pressed: no root was run. Selecting
  the verified KernelSU restored the warning-free state. The optional
  Continue path and auto-root skip for an untested manager were not
  exercised on hardware. No device/profile gate changes were made in this
  release.
- Stable 2.6.8 uses versionCode **20608**. If a test build with versionCode
  20608 or higher is installed (including the 2.6.8-manager-preview /
  20612 and the 2.6.7-profile-preview / 20611), uninstall it before
  installing 2.6.8.

## What's new in 2.6.7

Shark-en 2.6.7 moved to profile-based access: known exact kernels became
usable on untested devices or regional variants at the user's own risk,
with an in-app warning and confirmation. That release also added the
OnePlus 13R ColorOS 17.0.1.200 profile.

### Profile-based access — self-risk for untested devices

- Known exact-kernel matches are no longer turned into `Unsupported` merely
  because the device name or regional variant is not verified. The new
  policy is described in `docs/profile-policy.md`; the README's device table
  is now **Verified devices** (test records, not an allowlist).
- Known untested collisions show **Untested device profile** on Home.
  One-click root requires an explicit risk confirmation, and
  auto-root-on-boot is skipped for those combinations. Unknown kernel
  releases remain unsupported.
- This exposes previously blocked kunzite-family variants (for example
  `kunzite_p_eea`) and non-V2562 devices sharing the V2562 kernel release,
  as well as the new untested OnePlus 13R profile. Known risk: crashes,
  kernel panics, auto-reboots, data loss, or an unbootable device.
- Adds the OnePlus 13R (CPH2691) ColorOS 17.0.1.200 kernel
  `6.1.157-android14-11-o-gf068d80bf43b`. Its derived constants are an exact
  static match to the generic OP12 `k61157` profile; it has not been tested
  on-device and is marked as an untested self-risk device/profile.
- New kernels/profiles and per-device validation remain closed.
- Validation scope: the policy branch built as a signed preview
  (`2.6.7-profile-preview` / versionCode 20611) and its Home screen was
  smoke-tested on the existing OP12, which still matched CVE61157 without an
  untested warning. The flagged untested-device path (warning/confirmation)
  could not be exercised on a second device; it is covered by compilation
  and code review only. Use at your own risk.
- Stable 2.6.7 uses versionCode **20607**. If a test build with versionCode
  20607 or higher is installed (including the 2.6.7-profile-preview /
  20611 and the OP12 candidate 20610), uninstall it before installing
  2.6.7.

## What's new in 2.6.6

Shark-en 2.6.6 is the current stable release. It adds the OnePlus 12
(CPH2573) ColorOS 17.0.2.300 profile for kernel
`6.1.157-android14-11-o-g8d67660c4543`. **KernelSU is the recommended root
manager for this profile.** The 2.6.5 features, profiles and documented
warnings remain included.

### OnePlus 12 (CPH2573) — ColorOS 17.0.2.300

- Maps the exact new kernel to the existing generic `k61157` (OP12) timer
  profile. It is no longer classified as Unsupported.
- **Recommended setup: KernelSU v3.3.1 (32680-5) + Shizuku-Next
  14.0.47-next.** It passed **4/4 consecutive clean-boot tests** on the
  same candidate build (versionCode 20610): each attempt was on a fresh
  boot with one One-click attempt, the boot ID stayed unchanged, and the
  result was `RESULT=SUCCESS`, `EXIT=0`, uid0, Enforcing, with
  `kernelsu 225280 1 - Live`. Durations were 6392 ms, 6695 ms, 38219 ms
  and 6643 ms. The 4th success was requested as an additional check.
- **BakaSU is selectable but not recommended for this kernel.** With
  BakaSU v1.0.0 and Shizuku-Next 14.0.47-next, 9 clean-boot trials gave
  5 successes and 4 failures: one 120.232 s SELinux-stage burst-miss
  timeout, one 120.318 s fake_uid-stage burst-miss timeout, and two
  auto-reboots after one tap (8 s and 4 s). An earlier BakaSU +
  official-Shizuku 13.6.0 set was also 2/3 (one self-reboot). BakaSU did
  not reach the 3/3 validation threshold on this kernel. FinaSU and
  other managers were not tested for this new kernel.
- **Residual exploit risk:** CVE-2026-98260 is a race/UAF. A successful
  KernelSU log also contained a burst miss followed by a successful
  retry. Use one attempt per clean boot; never retry in the same boot
  after a failure, and cold-reboot first. No stability is guaranteed.
- The older OnePlus 12 profile for `6.1.157-android14-11-o-g3d5d51510424`
  remains included.

### Existing profiles and upgrading

- Carries forward the 2.6.5 OnePlus 13 `.300` profiles (with their
  documented intermittent-auto-reboot risk) and the existing CPH2841,
  V2502W, kunzite and other profiles. Read the README warnings before use.
- Stable 2.6.6 uses versionCode **20606**. If a test build with
  versionCode 20606 or higher is installed (including the tested
  OnePlus 12 candidate 2.6.5-op12-ota300-test / 20610), uninstall it
  before installing 2.6.6; do not rely on an in-place upgrade from those
  test builds.

## What's new in 2.6.5

Shark-en 2.6.5 is the current stable release. It adds ColorOS 17.0.2.300
profiles for the OnePlus 13 PJZ110 (CN) and CPH2649 (IN), adds the BakaSU
manager option for the OnePlus 12 CVE61157 chain, and scopes the kunzite
device gate so the validated POCO M8 5G is not blocked. The CPH2841 and
V2502W profiles and their documented instability remain included.

### OnePlus 13 (PJZ110, CN) — ColorOS 17.0.2.300

- Adds the `6.6.118-android15-8-ge10635625ae9-abogki577807702-4k` profile
  (`k66118`, same BTF layout as the older PJZ110 build; timer_site moved
  to `0xffffffc0801a6548`).
- 20606 validation: runs1–2 succeeded, run3 auto-rebooted during
  fake_uid; runs4–6 then succeeded. Aggregate **5 successes and one
  auto-reboot in six attempts**; runs4–6 were three consecutive
  successes. The owner accepted the result with the known intermittent
  auto-reboot risk. This is not a clean 3/3 validation and no stability
  is guaranteed. Use one attempt per clean boot; after a failure or
  reboot, cold-reboot first.
- The older 17.0.1.202 `gb1422e39c313` profile passed 3/3 clean-boot
  app-UI validation with official Shark-en 2.6.4 (KernelSU 3.3.1,
  Shizuku 13.6.0; 2026-12-20) and remains included.

### OnePlus 13 (CPH2649, IN) — ColorOS 17.0.2.300

- Adds the `6.6.118-android15-8-gcfe96e1b603c-ab16683816-4k` profile
  (`k66118`, same BTF layout as the older CPH2649 build; timer_site moved
  to `0xffffffc080195d6c`) and maps it to CVE66118, so the converted
  build is not classified as Unsupported.
- 20608 validation on a converted CPH2649: run1 auto-rebooted during
  fake_uid; runs2–6 then succeeded. Aggregate **5 successes and one
  auto-reboot in six attempts**; runs2–6 were five consecutive successes.
  The owner accepted the result with the known intermittent auto-reboot
  risk. This is not a clean 3/3 validation and no stability is guaranteed.
  Use one attempt per clean boot; after a failure or reboot, cold-reboot
  first.

### OnePlus 12 (CPH2573) — BakaSU manager option

- Adds **BakaSU** (formerly ReSukiSU, `com.resukisu.resukisu`) to the
  CVE61157 Root manager choices for the base CVE61157 variant.
  KernelSU and FinaSU remain available.
- BakaSU v1.0.0 (35341) passed 3/3 clean-boot app-UI runs with a
  2.6.4-based test build. Other 6.1.157 variants and older
  ReSukiSU-branded builds are not validated.

### POCO M8 5G (kunzite) — scoped safety gate

- Narrows the `kunzite` safety gate so it no longer blocks the validated
  POCO M8 5G (`kunzite_p_global`, brand POCO). Redmi Note 15 5G and
  other/unknown `kunzite` variants — including the EEA
  `kunzite_p_eea` variant — remain blocked.
- This restores the CVE66118 classification on the reported
  OS4.0.9.0.XPQMIXM build. That build has a single user success report
  (#210), is not yet 3/3-validated, and no stability is guaranteed.
  The previously verified OS4.0.8.0.XPQMIXM build remains unchanged.

### Upgrading from test builds

Stable 2.6.5 uses versionCode 20605. The 20606–20608 test builds have a
higher versionCode, so Android will not install 2.6.5 over them. Uninstall
the test build before installing 2.6.5.

## What's new in 2.6.4

Shark-en 2.6.4 is the current stable release. It adds the vivo X300 Pro
OriginOS 17.1.13.12 chain and updates FinaSU on the X300 Ultra to the
manager's own stock module.

### vivo X300 Pro OriginOS 17.1.13.12 — V2502W

- Adds the V2502W CVE-2026-99491 chain for vivo X300 Pro (PD2502 / V2502A)
  on kernel `6.12.81-android16-6-g653286294e02-abogki584972954-4k`
  (OriginOS 17.1.13.12.W10), loading each selected manager's LKM.
- Validation: 25/28 cold-boot runs overall; all seven managers reached a
  working root. One SukiSU Ultra attempt panicked in the wacom write race;
  one KernelSU failure came from a missing `fsnotify_destroy_group` symbol,
  now included in both wide tables.
- **Known risk — kernel panic/reboot.** This is a use-after-free chain and
  the result is not 3/3-clean. Any run can panic or reboot. Do not retry in
  the same boot; cold-reboot before retrying. The shipped runner drops the
  campaign-only diagnostic modes; the production path is unchanged, but the
  stripped runner was not re-tested on hardware.

### X300 Ultra — FinaSU stock module

- FinaSU now extracts `android16-6.12_kernelsu.ko` from the installed
  manager APK instead of using Shark-en's self-built module. The custom
  FinaSU module, its symbol tables and LKM build scripts are removed.
- The loader uses `/proc/kallsyms` as a fallback for missing imports and the
  wide tables now include `fsnotify_destroy_group`.
- The V2562 runner was rebuilt from the combined 2.6.4 source and its
  canonical pin updated. CI verifies the rebuilt runner byte-for-byte, but
  this combined V2562 runner was not hardware-retested for the release. The
  contributor's hardware validation used the FinaSU 2.0.4 stock-module path
  on the X300 Ultra running 17.1.7.6.
- The 2.6.3 CPH2841 securebits handshake and the restored CVE-2026-98260
  credential path remain included. The CPH2841 / Find X9 Ultra intermittent
  reboot is still an unresolved known issue; see the README warning.

## What's new in 2.6.3

Shark-en 2.6.3 is the current stable release. It adds the fixed CPH2841
securebits handshake and restores the v2.6.1 CVE-2026-98260 credential path.

### Find X9 Ultra 17.0.2.300 / CPH2841 — CVE-2026-99491

- Adds the child-handshake fix for the securebits state on CPH2841
  (up to three retries). The 20625 build with KernelSU 3.3.2 completed six
  clean-boot roots over two validation rounds.
- **Known issue — intermittent device reboot.** In extended validation, a
  minority of CVE-2026-99491 root attempts on this kernel ended in a full,
  unexplained device reboot. The 20625 KernelSU path completed 6/6 clean
  boots, but the issue reproduced with KernelSU Next (1 success, then 1
  reboot), with a 7-retry experiment build (3 spontaneous reboots in 9
  attempts), and with the upstream realcred reference chain (1 reboot in 3
  attempts). The cause has not been fully identified. This profile is
  therefore released with residual instability.
- Use only on hardware you own and can lose. Use one One-click attempt per
  clean boot; after a failure or reboot, cold-reboot before retrying.
  KernelSU 3.3.2 is the tested default. KernelSU Next is selectable but did
  not complete 3/3 validation.
- The 7-retry experiment build is not part of 2.6.3; 2.6.3 carries the
  three-retry 20625 engine.

### CVE-2026-98260 and other changes

- Restores the v2.6.1 credential path for the CVE61269 g5fd/g242 profiles and
  isolates the frozen legacy Rust runner.
- Keeps the existing pinned native profiles and managers.

## What's new in 2.6.2 (Find X9 Ultra 17.0.2.300 test build)

> [!WARNING]
> **Test build — Find X9 Ultra 17.0.2.300 only.** This is not a general 2.6.2
> release and not the current stable release. It is provided only for Find X9
> Ultra on ColorOS 17.0.2.300 with kernel
> `6.12.69-android16-6-gb1d12d482d76-ab16966461-4k`. Use
> [Shark-en 2.6.1](https://github.com/kpgc10kai/Shark-en/releases/tag/v2.6.1)
> for all other devices.
>
> The 2.6.2 test build has versionCode 20602 (2.6.1 is 20601), so uninstall it
> before installing 2.6.1. The 2.6.2 libk61269 has a known regression on the
> CVE-2026-98260 g5fd/g242 profiles and did not complete 3/3 validation.
> Other-device test notes below are retained for history and are not part of
> this test build's scope.

**Test build: OPPO Find X9 Ultra (CPH2841) — ColorOS 17, kernel `6.12.69-android16-6-gb1d12d482d76-ab16966461-4k`.**

- New CPH2841 chain for CVE-2026-99491 6.12.69, with the manager's late-load
  handoff. KernelSU is the verified default. KernelSU Next is selectable and
  completed CPH2841 verification after release (see below).
- Three separate clean cold boots (one One-Click per boot) reached
  `uid=0(root)` with `context=u:r:ksu:s0`, loaded the KernelSU module,
  restored SELinux to Enforcing, and restored `kptr_restrict=2`. One run
  needed the automatic CapBnd handoff retry and still succeeded; the fastest
  measured History was 6.0 s.
- The gb1d CPH2841 profile is no longer experimental-only and is enabled in
  this test build.
- PMA110 shares this kernel profile but has not separately completed the 3/3
  test. Use one run per clean boot; the chain is a use-after-free trigger and
  can panic the kernel, so cold reboot before retrying.

### Other devices and changes

- OnePlus 15 / Find X9 Pro (g5fd), OnePlus 16 (PYB110), and vivo X300 Ultra
  (17.1.7.6) remain supported. The shared v2562 runner was rebuilt from the
  same Rust source after the CPH2841 additions and its CI pin was updated;
  the X300 Ultra chain logic is unchanged.
- OP12 CVE-2026-98260 6.1.157: FinaSU 1.8.3 manager handoff fixed. The stage
  resolves the official `libksud.so`, keeps the `libsud.so` fallback for
  repacked APKs, and falls back to `/data/app` when `pm path` is empty.
  Verified 3/3 clean boots with `ksud 1.8.3 (uapi: 6)` and the FinaSU manager
  starting. This is specific to FinaSU 1.8.3.
- About: removed the Telegram community link. New-device requests stay closed.

### Post-release verification (2026-12-15)

- KernelSU Next: three separate user-requested clean boots on CPH2841 with
  the final engine (ksud 3.4.2, uapi 5) reached `uid=0(root)`, loaded the
  KernelSU Next module, restored SELinux Enforcing, and restored
  `kptr_restrict=2`. One run needed the automatic CapBnd retry and still
  succeeded. PMA110 remains at 3/3 pending.
- OnePlus 15T (PLZ110) / gb1d: three separate user-requested clean boots on
  the final engine (20623, KernelSU 3.3.2) reached `uid=0(root)`, loaded the
  KernelSU module, restored SELinux Enforcing, and restored
  `kptr_restrict=2`. KernelSU Next has not been separately tested on this
  device.

versionCode 20602.

## What's new in 2.6.0

**Stable: OnePlus 16 (PYB110), ColorOS 17.0.2.301.**

- Kernel `6.18.21-android17-5-g5489049a8442-ab16881216-4k`.
- New upstream `CVE-2026-99491-6.18 real_cred` engine via `libk61821r.so`.
- Three consecutive cold-boot runs reached `uid=0(root)` with
  `context=u:r:ksu:s0`; `late-load rc=0` and KernelSU module loaded.
- SELinux is restored to Enforcing after the handoff.
- No bootloader re-lock and no partition writes are performed by the app.

``text
versionCode 20600
``
## What's new in 2.5.27

**Stable fix: Redmi K80 (zorn) is enabled again in stable builds.**

- 2.5.26's stable build disabled every profile behind
  `ALLOW_EXPERIMENTAL_PROFILES`. K80 was still listed in that gate even though
  it had been promoted to stable in 2.5.23, so the stable APK mapped the kernel
  and then reset it to `UNSUPPORTED`.
- K80 is no longer gated. Its profile, native runner, and manager path are
  unchanged; other unverified profiles remain gated.
- Existing K80 validation: 3/3 separate clean boots on `2.5.22-exp`, promoted
  to stable `2.5.23` with `uid=0(root)` and `context=u:r:ksu:s0`.
- K80 uses KernelSU. One One-click per clean boot; no flashing is required.
- On 2026-12-07, three separate 2.5.27 clean boots completed with
  `root confirmed`, `exploit exit=0`, and `KernelSU module loaded`, with no
  reboot. The logs show SELinux `Permissive` and no `context=u:r:ksu:s0` line;
  K80 remains stable from 2.5.23, so this is a gate-only regression fix rather
  than a new stable promotion.

```text
versionCode 20527
```

## What's new in 2.5.26

**Stable: vivo X300 Ultra (V2562), OriginOS 16 / 17.**

- Kernel `6.12.58-android16-6-g09eda8c8505a-ab15950084-4k` (SM8750).
- Final build completed **10/10 app-driven cold boots** (5.5-7.8 s from tap to
  `kernelsu module live`, 10-13 s until `su` answered).
- Separate `v2562` chain: vivo blocks `ksud late-load`, so the chain clears the
  vendor hooks/notifier, loads the selected manager's own LKM directly, and
  restores SELinux. KernelSU-Next stays the default. Every manager was proven
  on-device on 2026-12-06 with the wide table: 3/3 cold boots each, plus one
  app-driven run each (FinaSU last).
- The adb soak had 27/30 roots; 3 landed zero-write plants panicked in
  `release_task`. This is a known class documented in `ports/v2562/README.md`;
  cold reboot before retrying.
- The existing V2502 (X300 Pro) stable chain was retested on the merged runner:
  3/3 clean cold boots on 2026-12-05, canonical `libv2502.so`
  `8614b7d4…`. No pending V2502 retest remains.
- No flashing required. One One-click per clean boot.

```text
versionCode 20526
APK SHA-256
b486884fb4d19acad505b152e8cf1a4cde9bc734314366b6652561d285be2b59
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.25

**Profile-identity release: OnePlus 12 PJD110 and OnePlus 13 regional aliases.**

- OnePlus 12 CPH2573: 3/3 separate clean boots on 9032
  (`RESULT=SUCCESS`, `uid=0 ... context=u:r:ksu:s0`, `Enforcing`).
- OnePlus 12 PJD110: the CP2A.260605.016 boot image was extracted from the
  full OTA and compared with CPH2573. All derived offsets, call sites and data
  symbols match, so PJD110 maps to the same `CVE61157` profile. Its own 3/3
  run is still pending.
- OnePlus 13 PJZ110: `6.6.118-android15-8-gb1422e39c313-abogki552867473-4k`
  matches the existing `CVE66118` profile. 3/3 pending.
- OnePlus 13 CPH2653 GLO/EU: both boot images share the same kernel Image
  SHA-256 as CPH2649; treated as one profile alias.
- OnePlus 15 CPH2745 / CPH2747: GLO and EU builds use the already mapped
  g5fd and g242 profiles; the GLO 17.0.1.201 boot image is identical to
  CPH2745, and EU 17.0.0.102 matches g242.
- OPPO Find X9 Ultra CPH2841 IN/MY: g5fd profile; both boot images share the
  same Image SHA-256.
- OnePlus 16 PYB110 and Find X9 Ultra PMA110 remain on their existing
  K61821 / K61269 profiles; no new offsets were introduced.
- Region/model aliases are accepted only after boot-image and profile
  comparison. No offsets are borrowed from a model name alone.

```text
versionCode 1073
APK SHA-256
E10E839015C24AD3640066824D251BDF65ED409F3CE72E044C0F6AA576AEAFDF
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.24

**Stable: Redmi Note 14 4G (tanzanite), HyperOS 3 OS3.0.303.0.WOGMIXM.**

- Kernel `6.12.30-android16-5-g6e872b4863d6-ab13847919-4k`: 3/3 separate
  clean boots (5, 6, 7) with `RESULT=SUCCESS`, `exploit exit=0`,
  `uid=0(root)`, `context=u:r:ksu:s0`, KernelSU late-load, and SELinux
  Enforcing. No reboot, hang, or post-run crash.
- The profile was derived from the exact boot image extracted from the
  official recovery ROM:
  - ROM MD5 `8fd3c45ff687d38ff884deef46aa762c`
  - boot.img SHA-256
    `A5DB10906AA5790720C099EB4E5DD7399DCE8D6D0092CE3E56038BECDBF926D9`
- Uses the dedicated 6.12.30 profile with `task.cred=0x900`,
  `cred.uid=0x8`, and `k_itimer.it=0x78`.
- No flashing required.

```text
versionCode 1072
APK SHA-256
ACCD0402796F68017E40344579A014708F1F57DD32586ECE105BD0C17D013249
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.23

**Stable: Redmi K80 (zorn), HyperOS 4 OS4.0.3.0.XOKCNXM.**

- Kernel `6.1.157-android14-11-g2de7246565ac-mi`: 3/3 separate clean boots
  with `RESULT=SUCCESS`, `exploit exit=0`, `uid=0(root)`,
  `context=u:r:ksu:s0`, KernelSU late-load, and SELinux Enforcing. No reboot,
  hang, or post-run crash.
- K80 uses the dedicated `CVE61157_K80` profile. It was derived from the
  exact boot image extracted from the official full OTA, not reused from
  another 6.1.157 device.
- No flashing required.

```text
versionCode 1071
APK SHA-256
B16D8FA74E821AF6756920FA0B4DA22D098E92AA8351477CE2BD845E811A5787
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.22

**Stable: POCO F7 (onyx), HyperOS 4 OS4.0.2.0.XOLMIXM.**

- Kernel `6.6.118-android15-8-g0908354dac1b-ab16143355-4k`: 3/3 separate
  clean boots with `RESULT=SUCCESS`, `exploit exit=0`, `uid=0`,
  `u:r:ksu:s0`, KernelSU late-load, and SELinux Enforcing. No reboot, hang,
  or post-run crash.
- F7 uses the `CVE66118_F7` variant. It shares the kernel string with the
  POCO X7 Pro but remains a separate device and was verified separately.
- No flashing required.

```text
versionCode 1070
APK SHA-256
2F0D77DBE8ECAA84568915D7C3F84CB22E65370838789BC967C09EAE5D805A17
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.21

**Stable: POCO M8 Pro 5G (flourite), HyperOS 3.0.308.0.WPRMIXM.**

- Kernel `6.1.157-android14-11-g78a0a76cd7b7-ab15497637`: 3/3 separate
  clean boots with `RESULT=SUCCESS`, `exploit exit=0`, `uid=0`, KernelSU
  late-load, and SELinux Enforcing after the handoff. No reboot, hang, or
  post-run crash.
- This is a **different build** from the OS4.0.9.0 flourite profile already
  supported; the two kernels do not share call sites and are mapped
  separately.
- Wait about **2 minutes after boot** before One-click. The successful 3/3
  runs were made in Airplane mode with Wi-Fi enabled and no background apps.
- Boot image recovered from the official full OTA
  `flourite_global-ota_full-OS3.0.308.0.WPRMIXM-user-16.0-41559f4835.zip`
  (SHA-256 `B20FB818BC245C72B8D44F6B993756A8CCB62A943598A121BB35B7F999718879`).
- No flashing required.

```text
versionCode 1069
APK SHA-256
8098FEE5B22F07C04A3C753E37BE92DC096ACFF9DC6FA0DEC25476C93B0B0AC2
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```

## What's new in 2.5.20

**Stable: Redmi Note 14 Pro 5G / POCO X7 (malachite).**

- Kernel `6.1.157-android14-11-g22bc711aead3-ab15897457`: 3/3 separate
  clean boots with `RESULT=SUCCESS`, `exploit exit=0`, KernelSU late-load,
  `uid=0`, and SELinux Permissive during handoff.
- Wait about **2 minutes after boot** before One-click. Running immediately
  after boot previously froze one attempt; all delayed attempts succeeded.
- No flashing required.

```text
versionCode 1068
APK SHA-256
584725AD5D64F2296B2743BFD0748D99B47ACF473BFF1C03F8D20E992DDF835C
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```
## What's new in 2.5.19

**Stable: OPPO Find X9 OPG07 (Japanese au model).**

- Find X9 OPG07, `OPG07_16.0.10.601(EX01)`, kernel
  `6.12.58-android16-6-g925a103d123c-ab15898589-4k`: 3/3 separate clean
  boots with `uid=0(root)`, `u:r:ksu:s0`, KernelSU Next late-load,
  SELinux Enforcing, no reboot/hang.
- Profile constants were recovered from the device's own boot image
  (`Image` SHA-256 `6dda1af5...`), not from a sibling model.
- OnePlus 15/15R/global Find X9 share the uname string but are **not covered**
  by this profile; each needs its own extraction.

```text
versionCode 1067
APK SHA-256
5640011804CE5883E4C6B8BB1C8C7BBFF9268D1A0E5454E706BF103324430124
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```
## What's new in 2.5.18

**Stable: Xiaomi 15 (dada).**

- Xiaomi 15, kernel
  `6.6.118-android15-8-ge56cf6b09cca-ab15511674-4k`: 3/3 separate clean
  boots on the 2.5.17 stable APK with `RESULT=SUCCESS`, `exploit exit=0`,
  `uid=0(root)`, `u:r:ksu:s0`, BakaSU manager, no reboot/hang.
- The kernel string is shared with the POCO C75, but this validation is for
  the Xiaomi 15 only; the C75 remains a separate device.

```text
versionCode 1066
APK SHA-256
14E82D5875268F93DE4D1E1197F99119F6D0AA8C6FEFDB6827698CF575667E76
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```
## What's new in 2.5.17

**Stable: Xiaomi 14T Pro (rothko).**

- Xiaomi 14T Pro, kernel
  `6.1.157-android14-11-g0baf70f2581d-ab15659624`: 3/3 separate clean
  boots with `uid=0(root)` / `u:r:ksu:s0`, KernelSU late-load, SELinux
  Enforcing, no hang or reboot during the run.

```text
versionCode 1065
APK SHA-256
B8FA6CFB569CC528C8C12F2DE6318CEFB226FEA59333480681918DFFB87DFA96
Signer certificate SHA-256
46beebf04ca1e4675b4a1db9f00a8eadcce82450362750d46efba3a6e2bf02c1
```
## What's new in 2.5.16

**Stable: Redmi Note 15 Pro 5G (lapis).**

- Redmi Note 15 Pro 5G, kernel
  `6.1.157-android14-11-gb3d4cdadf339-ab16160610`:
  3/3 separate clean boots with `uid=0(root)` / `u:r:ksu:s0`, KernelSU
  late-load, SELinux Enforcing, no hang or reboot during the run.
## What's new in 2.5.15

**Stable: REDMAGIC 12 Pro (NX819J).**

- REDMAGIC 12 Pro, kernel
  `6.18.21-android17-5-gedb80646c73d-ab16663371-4k`:
  6/6 separate clean boots with `uid=0(root)` / `u:r:ksu:s0`, KernelSU
  late-load, SELinux Enforcing, no hang or reboot during the run.
- Removes the shared OnePlus 12 / 13R `g00d` mapping from 2.5.14; 13R remains
  unsupported on that build.
## What's new in 2.5.14

**Hotfix: remove the OnePlus 12 `g00d81d97d759` mapping from stable.**

- That kernel string is shared with the OnePlus 13R, so the 2.5.13 mapping
  selected the OP12 profile on a 13R and failed with a profile mismatch.
- 2.5.14 no longer maps this kernel in the stable build. The vivo X300 Pro
  support from 2.5.13 is unchanged.
## What's new in 2.5.13

**Stable: vivo X300 Pro (V2502A).**

- vivo X300 Pro, kernel
  `6.12.58-android16-6-g7dd0640b94c9-abogki583693127-4k`:
  3/3 clean boots with `uid=0(root)` / `u:r:ksu:s0`, KernelSU Next LKM live,
  SELinux Enforcing, no hang or reboot during the run.
- Dedicated `v2502` chain, separate from the OPlus 6.12.58 profiles.
  The bundled KernelSU-Next LKM is patched on-device for the target vermagic;
  see `ports/v2502/LKM-PROVENANCE.md`.
- After root, open KernelSU Next and soft reboot once to activate modules.
## What's new in 2.5.12

**Stable: POCO M8 5G.**

- POCO M8 5G (`gc4127`), kernel
  `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k`:
  3/3 clean boots succeeded with `uid=0(root)` / `u:r:ksu:s0` and
  `exploit exit=0` (13.8 s, 13.9 s, 29.6 s).
- Accept a derived KASLR slide of 0 instead of treating it as a failure.
- Extend the reliability spray from 3 to 6 rounds after a page-free hit.
## What's new in 2.5.11

**Stable: POCO M8 Pro 5G.**

- POCO M8 Pro 5G (`flourite`), kernel
  `6.1.157-android14-11-g14047afecd8b-ab16012876`:
  3/3 clean boots succeeded with One-click once per boot and no soft reboot
  during the run. `uid=0(root)` / `u:r:ksu:s0`, SELinux Enforcing.
- The `flourite` kernel is shared with the Redmi Note 15 Pro+ 5G, but only
  the POCO M8 Pro result is claimed here. The Redmi sibling remains untested.
## What's new in 2.5.10

**Stable: Realme 15 Pro 5G.**

- Realme 15 Pro 5G (`RMX5101`), kernel
  `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k`:
  3/3 clean boots succeeded with `uid=0(root)` / `u:r:ksu:s0` and
  `exploit exit=0` (10.9 s, 11.8 s, 13.1 s).
- This device shares the 6.6.118 family profile but was tested separately;
  no other device inherits this result.

## What's new in 2.5.9

**Stable: Redmi Turbo 5 Max.**

- Redmi Turbo 5 Max (`dash`), kernel
  `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`:
  3/3 clean boots succeeded with KernelSU late-load (5.0 s, 5.3 s, 6.2 s).
- Enabled the 6.6.118 reliability mode for this build after the first
  attempts failed in the reclaim stage.
- POCO X8 Pro Max reports the same firmware target but is a separate device
  and remains experimental; only Redmi Turbo 5 Max is enabled by this release.

## What's new in 2.5.8

**Stable: Redmi Note 15 4G and POCO F8 Pro.**

- Redmi Note 15 4G (`spinel`), kernel
  `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k`:
  3/3 clean boots succeeded with `uid=0(root)` / `u:r:ksu:s0`.
- POCO F8 Pro (`annibale`), kernel
  `6.6.118-android15-8-g0908354dac1b-ab16143355-4k`:
  3/3 clean boots succeeded with KernelSU late-load.
- POCO F7, Xiaomi Pad 8, and POCO X8 Pro Max remain separate experimental
  devices and are still hidden in this stable build.
- Redmi K90 shares the `annibale` firmware target but has not been tested
  separately; only POCO F8 Pro is enabled by this release.

## What's new in 2.5.7

**Stable: OnePlus Ace5 support.**

- Ace5 (`PKG110_17.0.0.105`, kernel `6.1.157-android14-11-o-g7cdd565ce1ed`)
  verified 3/3 cold boots with KernelSU v3.3.1 and Wireless ADB:
  8.3 s, 7.1 s, 7.4 s.
- OnePlus 13R and POCO X7 Pro remain stable.
- POCO F7, POCO X8 Pro Max, and Redmi Note 15 4G remain experimental/test and
  are disabled in this stable build.

## What's new in 2.5.6-exp1

**Redmi Note 15 4G (spinel) tester build.**

- Added the 6.12.69 profile
  `6.12.69-android16-6-g014ca48a80ee-ab15889839-4k` (HyperOS 3.0.302.0.WPGIDXM).
- Offline analysis from the official OTA boot image reports the vulnerable
  98260 stale-node path.
- Not yet tested on hardware; this profile is disabled in stable builds.
- Test once on a clean boot and attach the full Logs export.

## What's new in 2.5.6

- Kept **POCO X7 Pro** stable.
- Split the **POCO X8 Pro Max** from the OnePlus 13 profile. It reports the
  same `g4127` kernel string, but it is a different device; its fake-cred test
  failed, so it is disabled in the stable build (experimental only).
- **POCO F7** remains separate and disabled in stable; use exp1 for F7 tests.
- No other device behavior changed.

## What's new in 2.5.5

**Stable: POCO X7 Pro support.**

- Added the POCO X7 Pro (`rodin`) 6.6.118 profile for
  `6.6.118-android15-8-g0908354dac1b-ab16143355-4k`, HyperOS 4
  `OS4.0.1.0.XOJEUXM`.
- Verified on-device: 3/3 cold boots (5.6 s, 4.9 s, 9.5 s), KernelSU
  late-load, `uid=0 ... u:r:ksu:s0`, SELinux Enforcing.
- **POCO F7 is kept separate.** It reports the same kernel string but is a
  different device and remains unverified; the stable build therefore disables
  the F7 profile. Test builds are available as workflow artifacts, not releases.
- The OnePlus 13R, OnePlus 12 6.1, and previous profiles are unchanged.

## What's new in 2.5.4-exp1

**POCO X7 Pro / F7 HyperOS 4 tester build.**

- Added the 6.6.118 profile
  `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` to `libk66118.so`.
- The profile was derived from the POCO X7 Pro `OS4.0.1.0.XOJEUXM` boot image;
  `timer-extract` reports the vulnerable 98260 stale-node path.
- **Verified on the POCO X7 Pro:** KernelSU late-load rc=0,
  `kernelsu 180224 1 - Live`, `uid=0(root) context=u:r:ksu:s0`, SELinux
  Enforcing, 3/3 runs (5.6 s, 4.9 s, 9.5 s).
- POCO F7 reports the same kernel string but has not reported separately.
- This experimental profile is disabled in stable builds; use this pre-release
  to test. Ace5 remains test-only as well.
- Please attach the full Logs export and report success/reboot/hang.

## What's new in 2.5.4

**Log export for testers.**

- Added a **Share / Export log** action to the top-right of the Logs tab.
  It exports the complete live log as `shark-en-live-log-*.txt` through the
  system share sheet.
- History entries already support export by swiping the entry to the left.
- No device profile or root behavior changed from 2.5.3. The OnePlus 13R
  remains verified (3/3 cold boots); Ace5 remains disabled in the stable build.

## What's new in 2.5.3

**Stable release: OnePlus 13R support.**

- Added the OnePlus 13R (CPH2691) 6.1.157 profile for firmware
  **CPH2691_17.0.0.105**, kernel
  `6.1.157-android14-11-o-gaf313efe1149`.
- Verified on-device with KernelSU v3.3.1: `Working [Jailbreak mode]`,
  SELinux Enforcing, **3/3 successful cold boots** (7.2 s, 8.4 s, 8.2 s).
- Fixed the exp1 packaging bug where the Ace5/13R build accidentally shipped
  the PD2571 runner. Stable 2.5.3 ships the corrected `libkace5.so`.
- **Ace5 remains experimental.** It is not enabled in the stable build; use
  test builds are available as workflow artifacts until a hardware report exists.
- The OnePlus 12 6.1 profile and the previous 6.6/6.12/6.18 profiles remain
  included.

## What's new in 2.5.3-exp2

**Tester build — OnePlus Ace5 / 13R, 6.1.157.** This is a pre-release, not a
stable device recommendation.

> **exp2 fix:** exp1 accidentally shipped the PD2571 runner
> (`profile pd2571-6.1.145`). Use exp2 for Ace5/13R. Exp1 cannot load KSU on
> either device.

- Added a separate `6.1.157` runner for:
  - OnePlus Ace5 (PKG110), firmware **PKG110_17.0.0.105**,
    kernel `6.1.157-android14-11-o-g7cdd565ce1ed`
  - OnePlus 13R (CPH2691), firmware **CPH2691_17.0.0.105**,
    kernel `6.1.157-android14-11-o-gaf313efe1149` — **verified on-device**
    with KernelSU v3.3.1 (`Working [Jailbreak mode]`, SELinux Enforcing);
    tester reported 3/3 successful runs (7.2–8.4 s)
- **Firmware is exact.** Only testers already on ColorOS 17 with
  `PKG110_17.0.0.105` or `CPH2691_17.0.0.105` are needed. Other builds are
  out of scope for this round.
- Both boot images were analyzed with `timer-extract`; both are vulnerable
  (`posix_cpu_timer_del` stale-node path), with the same task/cred layout as
  the OP12 6.1 chain. The Ace5 and 13R timer/copy-process constants are
  identical to each other and differ from the OP12, so they use `libkace5.so`.
- The OP12 mapping is unchanged.
- The OnePlus 13R build is verified on-device with KernelSU v3.3.1. The Ace5
  is still awaiting a hardware report. Use a clean boot, install KernelSU,
  start Shizuku, run One-click root, and attach the full log.
- Do not run this build on OP12 or any other kernel. A failed fake plant can
  require a reboot.
- Tester reports and logs: <https://github.com/kpgc10kai/Shark-en/issues/19>

## What's new in 2.5.2


- **Renamed the project and app to Shark-en.** The repository, app label and
  release naming now use `Shark-en`.
- **OnePlus 12 (CPH2573) 6.1 support**: the `6.1.157-android14-11-o-g3d5d51510424`
  chain is verified on-device with KernelSU late-load. This is a separate 6.1
  runner; the profile and validation notes are in `ports/op12-61157/`.
- **Community links now use Telegram**:
  <https://t.me/kpgc10kai>
- **Feedback** now points to the Shark-en GitHub page:
  <https://github.com/kpgc10kai/Shark-en>
- **Donation links and QR assets were removed.**
- The previous en.8 device support remains included (OnePlus 13, Xiaomi 18 Pro
  Max, HONOR 600, and the existing 6.6/6.12/6.18 profiles).

## Fork features

- **Wireless ADB pairing** (experimental): pair from Settings, auto-grant
  `WRITE_SECURE_SETTINGS`, and run the root flow over the loopback ADB
  connection — no PC or separate Stellar/Shizuku app
- **Auto root on boot** with an English UI
- All upstream kernel profiles, including the Xiaomi 18 Pro / 18 Fold builds

## Supported devices

### 6.1.157 (Android 16)
- OnePlus 12 (CPH2573) — experimental 6.1 chain, verified on-device
- OnePlus Ace5 (PKG110) — **tester build**, not yet verified
- OnePlus 13R (CPH2691) — **verified on-device**, experimental 6.1 chain

### 6.18.21 (Android 17)
- OnePlus 16 (PYB110)
- Xiaomi 18 Pro Max (madrid) — verified on-device
- Xiaomi 18 Pro (M610BB)
- Xiaomi 18 Fold (lhasa) — experimental, offsets taken from upstream and not verified against the matching firmware
- Xiaomi Pad 7S Pro (violin) — experimental, offsets taken from upstream 2.5.1
- Xiaomi Pad 9 Pro Max (yingtian) — experimental, offsets taken from upstream 2.5.1
- OPPO Find X10 Pro Max (PMX110)

### 6.12.69 (Android 16)
- OnePlus 15 (PLK110), OnePlus 15T (PLZ110)
- OnePlus Ace7 Pro (PMS110), OnePlus Ace7 (PYF110)
- OnePlus Ace6T (PLR110), OnePlus Ace6 Ultra (PMB110)
- OnePlus Pad3 Pro (OPD2513)
- OPPO Find X9 Ultra (PMA110), Find X9 Pro (PLG110), Find X9 (PLJ110)
- OPPO Find X9s Pro (PME110EX), Find X10 (PMW110)
- OPPO Pad Mini (OPD2515), OPPO Pad 5 Pro (OPD2511)
- Realme GT8 Pro (RMX5200), Realme Neo8 (RMX8899)

### 6.12.58 / 6.12.38 (Android 16)
- OnePlus Pad3 Pro (OPD2513), OPPO Pad Mini (OPD2515)
- OnePlus Ace6T (PLR110), Realme Neo8 (RMX8899)
- vivo X300 Ultra (V2562) — **verified 10/10 app-driven cold boots, stable**;
  separate `v2562` chain because vivo blocks `ksud late-load`. The adb soak had
  3/30 zero-write plant panics, documented in `ports/v2562/README.md`.

### 6.6.118 (Android 15)
- OnePlus 13 (CPH2649) — verified on-device
- OnePlus Ace6 (PLQ110), OnePlus Ace5 Pro (PKR110)
- OnePlus Pad2 Pro (OPD2413)
- OPPO Find X8 Ultra (PKJ110), OPPO Find N5 (PKH110)
- OPPO Pad4 Pro (OPD2409)
- Realme GT8 (RMX6699)
- OPPO K13 Turbo Pro (PLE110)
- HONOR 600 (VKJ-NX9) — MagicOS 11 / Android 17, verified on-device

The complete kernel-version table is in the
[README](https://github.com/kpgc10kai/Shark-en#supported-devices).

## Release policy

Starting with `2.5.1-en.6`, published APKs are retained as release assets. Older superseded or intermediate builds keep a notice page as a pre-release with the APK removed, so old links point to https://github.com/kpgc10kai/Shark-en/releases/latest.
