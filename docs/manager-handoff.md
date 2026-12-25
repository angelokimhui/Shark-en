# Manager handoff package selection

The 6.1 timer core (`experiments/ic-timer-lpe/core/timer98260.c`) launches the
root manager after the KernelSU late-load handoff.

## Problem

The original code hard-coded `me.weishu.kernelsu` for `am force-stop` and
`am start`. KernelSU Next, SukiSU, FinaSU and the other managers use different
package names, so `am force-stop` returned rc=5120 and the core aborted the
handoff even though root and `kernelsu.ko` were already live (#35).

## Required behavior

1. Read the selected package from `PYB110_MANAGER_PKG`.
2. Fall back to `KSU_PKG` (`me.weishu.kernelsu`) when it is unset.
3. Run `am force-stop '<pkg>'`.
4. Do not fail the handoff when the stop fails; log it and continue.
5. Launch with
   `monkey -p '<pkg>' -c android.intent.category.LAUNCHER 1`.
6. Only fail when the launch itself fails.

The Android app must export the selected manager package:

```kotlin
"PYB110_MANAGER_PKG=${initialManager.pkg}"
```

## Verified test build

#35 Reno16F, APK SHA-256
`E811518C2F7E0FED8998423DDE4550A044458F80A321CE36F8084A6C2C962BCF`:
the APK contains `oppo-reno16f-6.1.157`, `PYB110_MANAGER_PKG`, and the
`am force-stop failed ... trying manager launch anyway` fallback string.

Do not reuse this fix as evidence that the Reno16F profile is stable; its
post-run SELinux context crash is still under investigation.

## Supported manager packages

| Manager | Package |
|---|---|
| KernelSU | `me.weishu.kernelsu` |
| KernelSU Next | `com.rifsxd.ksunext` |
| FinaSU | `me.yuki.fina` |
| BakaSU | `com.resukisu.resukisu` |
| SukiSU Ultra | `com.sukisu.ultra` |
| YukiSU | `org.rouyashiki.yukisu` |
| SukiSU Nova | `com.sukisu.nova` |

The app passes the selected package as `PYB110_MANAGER_PKG`. The core must not
assume that every manager uses `me.weishu.kernelsu`.

## Arbitrary / custom manager

There are two different cases:

1. **Same manager flavor, different package name** (renamed or spoofed APK,
   such as a YukiSU build whose package is not `org.rouyashiki.yukisu`).
   Keep the matching manager type selected in the Root manager dropdown, then
   set its package on Home under **Manager package**. The app stores the
   override per manager flavor and sends the flavor in `PYB110_MANAGER`
   (`yukisu`, `next`, `bakasu`, `finasu`, ...) and the effective package in
   `PYB110_MANAGER_PKG`. The native Rust wrappers read
   `PYB110_MANAGER_PKG` (validated as a plain Android package token) and use
   the flavor for manager-specific behavior: YukiSU `ksud` detection,
   Next/YukiSU/FinaSU LKM selection, BakaSU module parameters, and
   SukiSU-family crowning. The C plants already consume
   `PYB110_MANAGER_PKG`. All Rust runners were rebuilt from the updated
   wrappers. A custom package override always triggers the
   **Untested manager** warning, confirmation before One-click root, and
   skips auto-root-on-boot. The app declares `QUERY_ALL_PACKAGES` so Android
   package visibility does not hide the custom manager package from
   preflight, launch, or hot-switch.
2. **A new manager flavor or a different manager implementation** is not
   auto-detected. Adding one requires its exact package, launcher activity,
   `libksud.so` (or ksud binary) path, version/UAPI, and confirmation that
   its late-load interface matches the loaded KernelSU driver. Without those,
   the manager opens with a dead driver handle and support cannot be claimed.
   Collect the APK/link and the details before adding a new flavor.

Provenance is mandatory. Do not adopt a manager from an unknown upload, a
re-uploaded APK, or a link without a verifiable official source. Require the
official repository/release page, the source commit/tag, and the signing
certificate; if those cannot be established, decline the request. A manager
APK runs with root and can silently replace the payload, so an unverifiable
APK is not a test candidate.

The Android app passes the effective package:

```kotlin
"PYB110_MANAGER=${initialManager.manager}"
"PYB110_MANAGER_PKG=${effectiveManagerPkg(initialManager)}"
```

## CVE61157 OnePlus 12 validated manager options

The base OnePlus 12 (CPH2573) 6.1.157 CVE-2026-98260 variant was validated
with KernelSU, FinaSU, and BakaSU (formerly ReSukiSU).  For BakaSU the
package is `com.resukisu.resukisu`; its own `libksud.so late-load` was run
via `ksu_stage.sh` with the derived KMI `android14-6.1`.

Validation used BakaSU v1.0.0 (35341) and a Shark-en 2.6.4 test build
(20605): 3/3 separate clean-boot app-UI runs reached root, Enforcing,
a live kernelsu module, and BakaSU Manager Working/LKM/Jailbreak mode.
The option is in main for the next release; it is not part of the 2.6.4
release.  Other 6.1.157 variants and older ReSukiSU-branded builds have
not been validated with this option.

**Do not infer support from the app passing `PAYLOAD_CMD`.** On
2026-12-23, #232 showed that selecting FinaSU on Redmi Turbo 3
(`CVE61157_FLOURITE`) still ran KernelSU's `ksud 3.3.2`. Inspection of
the embedded scripts found:

- Only generic `libk61157.so` reads its package argument
  (`PKG=${1:-${PYB110_MANAGER_PKG:-me.weishu.kernelsu}}`).
- `libflourite.so`, `libflourite308.so`, `libk61157k80.so`,
  `libkace5.so`, `liblapis.so`, `libnote14pro.so`,
  `libpadgo2.so`, `libxiaomi14tpro.so`, and `libop12g00d.so` embed
  `PKG=me.weishu.kernelsu` and ignore the selection.

The correction keeps the original verified KernelSU runner on those nine
variants and adds separate manager-aware runners for non-KernelSU choices.
They are rebuilt from `experiments/ic-timer-lpe/core/timer98260.c` (HEAD
`84b821e` plus the local profile definitions) with the package argument in
`write_ksu_script()` and FinaSU `libsud.so` handling. Their JNI names end
in `_mgr.so`; `managerAwareRunner()` selects them only when
`manager != KERNELSU`. CPH2841 and other profiles without a manager-aware
runner stay at their verified choices. Before exposing a manager on any
profile, verify that the native script reads the selected package (not
merely that Kotlin puts it in the environment). The reported FLOURITE
2.6.8 runs are KernelSU results, not FinaSU validation.
