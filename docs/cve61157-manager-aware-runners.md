# CVE61157 manager-aware runners

Status: **FLOURITE + FinaSU** was validated with three consecutive
fresh-boot successes on the 20616 test build and is promoted to the
verified manager set. All other combinations using these rebuilt runners
remain untested. The verified KernelSU path keeps its original JNI
libraries.

## Why

Shark-en 2.6.8 passed the selected manager package to all CVE61157
variants, but the device-specific native libraries embedded an older
`ksu_stage.sh` with `PKG=me.weishu.kernelsu`. On Redmi Turbo 3
(`CVE61157_FLOURITE`), selecting FinaSU therefore still ran KernelSU's
`ksud 3.3.2` (#232). Passing an environment variable or script argument
does not make a choice work; the native script must consume it.

## Rebuilt binaries

The nine libraries named `lib*_mgr.so` under
`app/app/src/main/jniLibs/arm64-v8a/` were built from
`experiments/ic-timer-lpe/core` (local checkout HEAD `84b821e`, including
the local `core/profiles.h` definitions). Their embedded script reads
`PKG=${1:-${PYB110_MANAGER_PKG:-me.weishu.kernelsu}}` and retains the
FinaSU `libsud.so`/`libksud.so` handling. Build inputs:

- `timer98260.c` SHA-256
  `058B4266409C467A87E72A3CC93D0D5544602893E3208D868D54D07C6A4EF31C`
- `profiles.h` SHA-256
  `B443D8B8BCD4A2BCB4262BEEF5D9F0D43851363770FAF75DF2C1F01A837B285F`
- NDK `27.0.12077973`, compiler
  `aarch64-linux-android29-clang.cmd`
- command: `ANDROID_NDK_HOME=<ndk> ./core/build.sh <out.so> <profile>`
  (run from `experiments/ic-timer-lpe`)

| Profile argument | Packaged library | SHA-256 |
|---|---|---|
| `flourite_61157` | `libflourite_mgr.so` | `267351C67C4FED304D4F8CAF4C5E77D9B048FF1F3CA137768935C36C46C2FA9A` |
| `flourite_308_61157` | `libflourite308_mgr.so` | `1D39EA830D2D01972946B98DF575D92B7BC6A79C145DC80EB73D9590632A31FD` |
| `k80_61157` | `libk61157k80_mgr.so` | `5CAE94B116BB7FF24C5E8FC72160DB482382C04DDA46067B393BA6C34AEF5E4F` |
| `ace5_61157` | `libkace5_mgr.so` | `27EB54620CAE7F283786BF103EC6E907904B4A765B336FEB8935BBC4F94D8C06` |
| `lapis_61157` | `liblapis_mgr.so` | `42A013B87685A134BEBC747B0D58AA4736BA2F1A9E220D0B656CD24173249DEC` |
| `note14pro_61157` | `libnote14pro_mgr.so` | `6420211B09A9C8E5E037838585DFE947142D5D2682C1C9C827D6125ADF5DC2ED` |
| `padgo2_61157` | `libpadgo2_mgr.so` | `CF3BD8E71721626B677B3FA86840DFC00FCABAD1279A4CAC5AC64DFAB6859DAE` |
| `xiaomi14tpro_61157` | `libxiaomi14tpro_mgr.so` | `C99281F1BFB0CF149BA40F122DCF0B20F1A9EE3BBE97ABB5F9D4E823B4E45EF8` |
| `op12_g00d_61157` | `libop12g00d_mgr.so` | `3A69A3857224E6DD6582DA8A1FBB3A75F022306F8F15C02D7E863274DFD10ED2` |

Each output contains the package-argument line, no unconditional
`PKG=me.weishu.kernelsu` line, its exact target kernel string, and both
FinaSU candidate library names. The arm64 ELF type is retained.
`app/app/build.gradle.kts` keeps these `_mgr.so` files' debug symbols so
the packaged bytes match the built files.

## Routing and limits

- The generic OnePlus 12 `libk61157.so` already consumes the selected
  manager package and is unchanged.
- For the nine variants, KernelSU continues to run the original verified
  `lib*.so`. A non-KernelSU selection runs the corresponding
  `lib*_mgr.so` via `managerAwareRunner()`.
- These rebuilt libraries include other newer timer-core changes (for
  example environment preservation and spray tuning). Except for the
  FLOURITE + FinaSU promotion below, they remain untested for these
  devices. The Home warning, One-click confirmation and auto-root-on-boot
  skip remain in force for those other choices. A successful run is not a
  promotion until the three-clean-boot rule in `docs/profile-policy.md`
  is met.
- CPH2841 is not covered by these rebuilds and stays restricted to its
  verified KernelSU/KernelSU Next choices. `CVE61258_X300PRO` stays
  bundled-Next only and Dynamic Switching stays restricted.
- **FLOURITE + FinaSU promotion (20616):** three History entries at
  06:49:59 / 06:52:27 / 06:54:58 all show `RESULT=SUCCESS`, durations
  19559 / 19535 / 22352 ms. Every run used `pkg=me.yuki.fina`,
  ksud2.1.1/uapi7, version33448/v2.1.1-19ab34b1@HEAD, uid0, Enforcing
  and a resident module. Each log contains a fresh `late-load` and no
  `already resident` line. The FinaSU screenshot at 06:55 shows
  Working/Jailbreak mode/LKM, Superuser1, Module1, and the matching
  kernel `6.1.157-android14-11-g14047afecd8b-ab16012876`. This combination
  loses the warning in the next build.
- For all other device/manager combinations, hardware validation is
  still required. Do not remove the **Untested manager** warning or claim
  a manager works from a code-only check.
