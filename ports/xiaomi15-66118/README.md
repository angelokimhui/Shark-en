# Xiaomi 15 (dada)

## Status

**Supported, stable.** Two kernel strings are registered:

| Firmware | Kernel | Profile |
|---|---|---|
| HyperOS 3 / Android 16 | `6.6.118-android15-8-ge56cf6b09cca-ab15511674-4k` | `CVE66118` |
| HyperOS 4 / Android 17 | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` | `CVE66118_XIAOMI15` (HyperOS 4) |

## HyperOS 4 / Android 17

```text
Xiaomi 15 Global / EEA
codename dada / 24129PN74G
HyperOS 4 OS4.0.8.0.XOCEUXM.D02
Android 17
Kernel 6.6.118-android15-8-g0908354dac1b-ab16143355-4k
```

The kernel is the same exact build as the vetted POCO X7 Pro/F7 HyperOS 4
port ([`ports/xiaomi-hyperos4-66118`](../xiaomi-hyperos4-66118/README.md)),
so Xiaomi 15 uses the same profile constants:

```text
timer_site          0xffffffc080195d50
timer_low21         0x195d50
copy_process_low21  0xab93c
selinux_state       0xffffffc08236a2e0
panic_on_warn       0xffffffc08211ae0c
root_user           0xffffffc08213f1e0
init_user_ns        0xffffffc08213ef50
init_ucounts        0xffffffc082140cb0
init_groups         0xffffffc082140740
off_task_cred       0x820
cred_uid_off        0x8
selinux_blob_off    0x8
```

The `libk66118.so` runner already contains this exact kernel profile. In
earlier builds Xiaomi 15 fell through to the generic experimental
`CVE66118_HYPEROS4` variant, which was converted to `UNSUPPORTED` in stable
builds by `ALLOW_EXPERIMENTAL_PROFILES=false` even though the experimental
build worked on-device. The app now matches the `dada` device identity to
its own `CVE66118_XIAOMI15` variant, which is enabled in stable builds and
runs the same `libk66118.so "run"` path. Generic HyperOS 4 stays
experimental, and other devices sharing this kernel (for example Xiaomi 15T,
Xiaomi Pad 8) do not become supported through this branch.

## HyperOS 3 / Android 16

```text
Xiaomi 15 Global
codename dada / 24129PN74G
BP2A.250605.031.A3
OS3.0.303.0.WOCMIXM
Android 16, security patch 2026-08-01
```

Kernel:

```text
6.6.118-android15-8-ge56cf6b09cca-ab15511674-4k
```

The kernel string is shared with the POCO C75 (#77), so the app selects the
existing `CVE66118` / lake profile. This is a kernel-string match, not a
Xiaomi 15-specific profile.

Three separate clean boots succeeded on the stable 2.5.17 APK (`b8fa6cfb...`)
with BakaSU:

```text
RESULT=SUCCESS
exploit exit=0
uid=0(root)
context=u:r:ksu:s0
SELinux Enforcing
KernelSU module loaded
```

## What is still missing

- No Xiaomi 15-specific `boot.img` for the HyperOS 3 build has been obtained
  yet; the public `OS3.0.303.0.WOCMIXM` package found so far is firmware-only
  (modem/dsp/abl). The profile remains the shared `CVE66118` one, validated
  on this device 3/3.
- POCO C75 is a separate device; its result does not validate this one, and
  vice versa. The same applies to POCO X7 Pro/F7 for the HyperOS 4 profile.
- Release: `Shark-en_2.5.18`, APK SHA-256
  `14E82D5875268F93DE4D1E1197F99119F6D0AA8C6FEFDB6827698CF575667E76`.

Custom manager package overrides are supported on Home → **Manager package**:
keep the matching manager type selected and enter the spoofed APK's package
name (for example a renamed YukiSU build). Custom package choices remain
untested and require confirmation. New manager flavors still require
verifiable provenance.
