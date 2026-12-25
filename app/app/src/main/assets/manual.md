# Shark-en User Manual

Shark-en drives the on-device 98260 exploit as shell through Stellar or Shizuku to load the manager LKM. On first use, complete authorization first, then jailbreak with one tap.

> Shark-en matches the exact full `uname -r` to a known exploit profile. Device names are not an allowlist. The README's verified-device table records tested configurations; other devices or regional variants sharing a mapped kernel may try that profile **at their own risk**. Known untested collisions show an **Untested device profile** warning and require confirmation before One-click root. Unknown kernel releases remain unsupported. New device-specific validation is not offered.

> The seven manager options are app-wide; availability is profile-specific. All CVE61157-family profiles can attempt untested managers with warning: the generic OnePlus 12 helper consumes its package argument, and the nine device-specific variants use separate manager-aware runners for non-KernelSU choices. KernelSU keeps the original verified runner on those nine variants. The generic profile's verified set is KernelSU/FinaSU/BakaSU; other CVE61157 variants are verified with KernelSU only. An untested choice shows **Untested manager**, requires confirmation before One-click root, and skips auto-root-on-boot. A combination is promoted to verified only after three consecutive clean-boot successes are reported with per-boot logs, manager version/backend, and Shark-en version. Shark-en 2.6.8 had a defect where these variant choices still ran KernelSU; use KernelSU on those profiles with 2.6.8. CPH2841 remains KernelSU/KernelSU Next only; the older X300 Pro `CVE61258_X300PRO` chain remains bundled KernelSU-Next only; Dynamic Switching remains limited to supported kernels.
>
> If your manager APK is renamed or spoofed (for example, a YukiSU build with a different package name), keep the matching manager type selected in **Root manager**, then tap **Manager package** on Home and enter that APK's package name. Leave it blank to use the default package. A custom package override always shows the **Untested manager** warning and requires confirmation; use only a KSU manager APK whose provenance and compatibility you trust.

## Quick Start

1. Install the ROOT manager of your choice first (KernelSU / FinaSU / KernelSU Next / BakaSU / SukiSU Ultra / SukiSU Nova / YukiSU); **KernelSU Next CI builds are not supported yet**.
2. Start and activate the **Stellar (recommended)** or **Shizuku** service through **wireless debugging or adb**, and grant Shark-en the permission.
3. Return to the Shark-en home page and tap "One-Tap Jailbreak", then wait for the success log; consider it successful when you see `DONE`, `SU_ID_RC=0` and `uid=0(root)`.
4. On success the manager is launched automatically; when the corresponding switches are enabled it also disables security pop-ups and loads **SUSFS** (6.18/6.12 branches; 6.12 uses `libsusfs_guard_lkm_612.so`) or **VFS** (6.18.21 only).
5. If the log shows **MODULE NOT LOADED**, there is no need to reboot the device — just try the jailbreak again.
6. Every time you enter the app it checks for updates automatically: Gitee Releases first, GitHub as fallback; when a new version is found a dialog appears, and you can download it directly and hand it to the system installer. You can also tap "Check for updates" manually on the "About" page.

## Wireless ADB Pairing (no PC)

Shark-en can use Android's Wireless debugging as the privileged backend, so no PC, Stellar, or Shizuku is required after pairing.

1. Make sure **Wireless debugging** is enabled in Developer options.
2. In Shark-en, tap **Wireless ADB**. If prompted, enable the **Shark-en pairing helper** under Accessibility.
3. In Settings, tap **Pair device with pairing code** and leave the pairing dialog visible.
4. With the pairing helper enabled, Shark-en reads the six-digit code from the Settings dialog and submits it automatically. If the helper is disabled, expand the **Pairing service found** notification and enter the code there instead.
5. Keep the pairing dialog in the foreground until Shark-en returns to the app. The pairing notifications disappear after success.

The pairing helper only observes `com.android.settings`. It does not read other apps or open a network port.

## Wired ADB Activation (PC)

If USB debugging is available, a PC can start the privileged shell without Wireless debugging pairing.

1. Connect USB, enable **USB debugging**, and authorize the PC.
2. Keep Shark-en installed; the app may stay in the background.
3. From the Shark-en repository, run `tools/wired-adb.sh`.
4. Open Shark-en. The status card changes to **Shizuku authorized**, and One-click root works over the wired connection.

The script runs `ShellServer` as the shell user through `app_process`. It is a normal shell process and does not write partitions.

## Permissions and Preparation

- **Stellar first, Shizuku as fallback**: when both are available Stellar is used; only when Stellar is unavailable does it fall back to Shizuku.
- **The manager must be installed first**: ksud is not bundled; at runtime it is executed in place from `lib/arm64` of the manager APK.
- **Running it after a clean boot is recommended**; 6.18.21, 6.12.69, 6.12.38, 6.12.58, 6.12.23, 6.6.118 and 6.6.127 are separate entry points, and the app selects exactly by the full `uname -r`.

## One-Tap Jailbreak Flow

**preflight** (kernel release / trace channel) → **98260 UAF** (fake cred / SELinux zero write) → **one-shot ksud late-load from a cred child process** → wait for the module and su → **finalization** (ksud install, remove kernel protections, SUSFS, VFS, screenshot restore, launch the manager).

Each kernel version has its own K source file and `libk<version>.so`; there is no source-level reuse, and the shared engine lives in `plant_core.inc`.

- **Fast path**: plant takes about 2–3 seconds and the full flow about 4–9 seconds; when reclaim misses it takes a few seconds longer, which is normal fluctuation.
- **After any chain failure**: the pages held by plant are handed over to a holder, and you can tap again directly in the same boot; do not manually kill or reap the holder.

## Features

- **Home**: ROOT manager dropdown, flow switches (VFS is shown on 6.18 only; 6.6.118 and the vivo X300 Pro do not show SUSFS/VFS/hot switching); the info card shows the kernel version and the automatically selected exploit method.
- **Log**: live streaming log of the current run. Use the top-right **Share / Export log** action to send the complete live log as a text file.
- **History**: one `.log` is saved per run; tap an entry to see the full text, swipe left on an entry to reveal the "Export" button and share it with other apps.
- **About**: version number, check for updates, source code / join the community / report an issue entries, as well as the dependency list generated by AboutLibraries (shows the version and license per library, tap to see details) and the full text of the open-source licenses bundled offline in the APK (GPL-3.0, NOTICE, Apache-2.0, MIT, GPL-2.0, MPL-2.0).
- **Extended features -> Droidspaces support** (6.18.21 only): tapping "Download module" fetches the latest release of `Droidspaces-LKM` on GitHub, and after confirmation downloads the module zip; the file is saved to `Download/Shark-en/`, after which you go to the KernelSU manager under "Modules -> Install" and select that file to flash. The module is not bundled in the APK.
- **ROOT manager -> Dynamic Switching** (6.18.21 / 6.12.69 / 6.12.38 / 6.12.58 / 6.12.23; not supported on 6.6.118, 6.6.127 or the vivo X300 Pro / X300 Ultra chains): once selected, run once on a clean boot and `libksud_universal.so` loads the universal KSU LKM (initially KernelSU, embedding both the 6.18/6.12 KMI KOs). After loading, the "Manager hot switching" item appears in extended features, where you can switch among KernelSU / KernelSU-Next / BakaSU / SukiSU / SukiSU Nova / YukiSU / FinaSU without rebooting or re-jailbreaking; reopen the target manager app after switching.

## Troubleshooting

| Log | Action |
| --- | --- |
| `PROBE_FAIL` / `kernel mismatch` | The current kernel is not in the supported list (matching is by exact `uname -r` only, against the supported 6.18.21 / 6.12.69 / 6.12.58 / 6.12.38 / 6.12.23 / 6.6.118 / 6.6.127 / 6.1.157 (OnePlus 12)). |
| `MANAGER` / `KSUD_MISSING` | Install the corresponding manager APK before running. |
| `STALE_PLANT` | The previous plant is still running; wait for it to turn into a holder, then retry. **On the vivo X300 Pro and X300 Ultra, reboot instead** — a failed plant never reaps and a reaped node panics this kernel. |
| `FAIL=stage-lkm` | The vivo chain could not extract the manager LKM and the bundled image is missing or unreadable. Install a KernelSU-Next-family manager and rerun after a clean boot. |
| `PLANT_FAIL` | plant keeps the holder and exits; you can retry directly in the same boot. |
| `FAIL=fake-cred` / `FAIL_EXIT=fake-cred` (often exit 13) | The race missed and a holder/zombie remains. Wait 5-10 seconds and retry once; if it fails again or `STALE_PLANT` appears, reboot before retrying. |
| `FAIL=selinux` / `FAIL_EXIT=selinux` (exit 13) | The SELinux write missed and the holder/zombie stays parked. Retry once after 5-10 seconds; if the retry logs the **same `target=` / `etid=` values** (the holder was reused) or `STALE_PLANT`, reboot first. |
| Two or more consecutive failures | Reboot before the next attempt. A clean boot is more reliable than repeated retries. |
| `LATE_LOAD_FAIL` | The module did not appear within the time limit; check the ksud output in the log, confirm the manager version matches, then retry directly. |
| `EXIT=13` (`page event ids not found` / `votes=0`) | Turn off every toggle under Developer options -> **System trace**, reboot, then run again. The ftrace ring buffer was too busy to find the page-event pairs. |
| `[calib] timers=0` / `PROBE_SLIDE ... aligned=0` | The build predates the KASLR-alignment fix for Issue #6. Update to 2.5.1-en.3 or newer; it is not an unsupported-device error. |
| Wireless ADB pairing shows no code field | Enable notifications for Shark-en. The code input is a notification; if notifications or the `Pairing code` channel are disabled, Shark-en shows a settings prompt instead. |
| High memory use after a run | The probe trace can leave ftrace enlarged. The app restores `tracing_on=0` / `buffer_size_kb=1` after a successful run; if it was skipped, do it manually with root. |
| Kernel panic/reboot | An inherent risk of the 98260 race; reboot and run again. |
| Manager does not see root after a successful run, or a Zygisk/mount module is not active | Enable **Soft reboot after rooting** once. This restarts Android's zygote/userspace while keeping the kernel module loaded, so temporary root survives. Leave it off otherwise. |

### Soft reboot after rooting

**Soft reboot** runs `setprop ctl.restart zygote`. It restarts Android's
userspace, not the kernel, so KernelSU and the temporary root stay loaded.
There is no separate button: enable the switch, then run One-click root; Shark-en
restarts zygote automatically after a successful run (or after the configured
delay).

Enable it only when:

- the root manager does not recognize root immediately after late-load;
- a Zygisk, overlayfs, mount, or hide module needs a framework restart;
- SUSFS/VFS or mount changes are not visible to apps yet;
- you want a clean framework state without losing the temporary root.

Do **not** enable it for ordinary rooting. A soft reboot closes running apps
and can drop the Wireless ADB connection; use the 1-3 minute delay if you need
to finish setup first. If a full reboot is acceptable, prefer a normal reboot
instead — it also clears stale plant holders.

## Diagnostics

The native runner has a `probe` subcommand that prints the calibration values
without running the root chain. It is useful when reporting a device that is
rejected during calibration:

```bash
adb shell "cd /data/app/*/com.shark.kty-*/lib/arm64 && ./libk66118.so probe"
```

Use the library that matches the kernel (`libk61269.so`, `libk61258.so`,
`libk61238.so`, or `libk66118.so`). The output includes `PROBE_SLIDE`,
`low_adj`, timer records, and the cred/task diagnostics. `--help` lists the
other subcommands.

## Run Modes

- **6.18.21** → `libk61821.so`; **6.12.69** → `libk61269.so` (the two OTA builds select the call site by uname).
- **6.12.38 (PLR110)** → `libk61238.so`; **6.12.58 (PLZ110 / Find X9 OPG07)** → `libk61258.so` (the two OTA builds select the call site by uname).
- **6.6.118 (PKJ110 / PKH110 / Pad, etc.)** → `libk66118.so` (the two OTA builds select the call site by uname); KMI android15-6.6.
- **vivo X300 Ultra (V2562), verified 10/10 app-driven cold boots** → `libv2562.so`; single release `6.12.58-android16-6-g09eda8c8505a-ab15950084-4k`. vivo blocks `ksud late-load`, so this chain wipes the vendor hooks/notifier and calls `finit_module` on a symbol-baked LKM with `allow_shell=1`. It loads the installed manager's own android16-6.12 LKM, so every manager is selectable; KernelSU-Next stays the default, and only Next and YukiSU fall back to their own bundled image. Every manager was verified on this device on 2026-12-06 with the wide table: 3/3 cold boots each from the runner, and one app-driven run each (FinaSU last). SUSFS and the Oplus-only toggles are not exposed on this chain. One run per boot; about 1 in 10 adb-soak cold boots panics and hard-resets the phone, so cold reboot before retrying.
- **vivo X300 Pro (PD2502), verified 3/3** → `libv2502.so`; single release `6.12.58-android16-6-g7dd0640b94c9-abogki583693127-4k` (OriginOS 7 `17.1.13.6`). The chain plants root through the posix-cpu-timer UAF, clears `hooks_defend`'s notifier head, disables module signature enforcement, and finits the bundled KernelSU-Next 6.12 LKM with the 232-entry x300p symbol table (227 imports plus five extras). KernelSU-Next is the only manager. SUSFS and the Oplus-only toggles are not exposed; one run per boot. Verified on-device across 3/3 cold boots on 2026-12-02. It does **not** replay KernelSU boot stages automatically: after root, open KernelSU Next and soft reboot once (or enable "Soft reboot after rooting") to activate Vector, Zygisk and module mounts.
- All of the above match by **exact `uname -r`**; a known kernel is not rejected merely because the device name is not listed. When the device or regional variant is untested for the matched profile, the Home screen shows a warning and One-click root requires an explicit risk confirmation; auto-root-on-boot is skipped for that combination. An unknown kernel remains unsupported.
- All entry points run in place directly from the app's native libraries (`nativeLibraryDir`); the child process's cwd/HOME/TMPDIR are all in the app filesDir, and no tools or files are deployed to `/data/local/tmp` — except the vivo chains, which stage their LKM (and, on the X300 Pro, the symbol table) under `/data/local/tmp` (the fake-cred child pre-opens it before any tamper) and mirror `ksud` there for the post-load SELinux restore. ksud otherwise runs in place from the installed manager APK. SUSFS is supported on the 6.18/6.12 branches (6.12 uses `libsusfs_guard_lkm_612.so`) and not on 6.6.118 / 6.6.127, the 6.12.58 OS7 build, or the vivo chains; the VFS switch is exposed only for the 6.18 entry point.
- For system research on your own devices only.
