# Find X9 Ultra — can the bootloader be unlocked without EFISP?

Research date: 2026-12-25 JST. Scope: **assume the entire unlock flow must avoid
EFISP/GBL entirely** — no `efisp` write, no GBL-loaded EFI chain. Use local
X9U firmware/dumps, repo history, and public code. Static/offline research only:
no device write, flash, reboot, exploit execution, or secret extraction.

## Answer

**No complete EFISP-free X9U unlock is publicly demonstrated in the material
reviewed.** The only public end-to-end X9U route still writes an EFI payload to
`efisp`. There are, however, two serious research directions which do not need
EFISP:

1. **Modify the TZ-loaded `keymaster` TA so it changes the RPMB-backed
   `is_unlocked` state.** OP16 research states that TZ has a TA-verification
   fail-open allowing non-PIL keymaster/UefiSecApp code changes while keeping
   the hash segment. This is not yet shown on X9U/SM8850.
2. **Modify `uefisecapp` so UEFI BootNext/BootOrder loads a custom EFI from a
   non-EFISP location (for example `qmcs`), then use that EFI to write
   DeviceInfo or inject a ram-only patched LinuxLoader.** Also not yet shown
   on X9U.

Both are **research hypotheses**, not ready unlock methods. The X9U images
have different TA layouts from the public OP16/SM8975 targets, and the public
patchers reject them. Even if either route works, X9U has a separate
`fastboot_unlock_verify` RSA-token gate, so "TA reports unlocked", "fastboot
usable", and "bootloader persistently unlocked" must be proven separately.

## What is already known vs. what this investigation added

### Available temporary root is not the missing piece

- Public X9U preload (CVE-2026-43499) works on 6.12.58 `g7704...` builds.
- Public X9U GBL app v0.4.2 uses CVE-2026-98260 on 6.12.69 `g242...`, and a
  pinned Shark-en backend on 6.12.69 `g5fd...`.
- Local CPH2841 IN 17.0.2.300 verification documents a successful
  CVE-2026-99491 root path in README; it also documents
  `oplus_secure_guard_new` interference with another path.
- Therefore "obtain enough privilege to write a block partition" is already
  achievable on several X9U firmware builds. The hard question is what writes
  the boot chain/security state will accept without EFISP.

### Local material inspected

```text
D:\...\default-workspace\pma110-in-20261214\   CPH2841 IN 17.0.2.300(EX01) root dump
  images\abl_a.img / abl_b.img                  raw 1 MiB partition dumps (same SHA)
  getprop.txt, device-info.txt, by-name.txt
D:\...\default-workspace\pma110-200\payload.bin CN 17.0.1.200 full payload
D:\...\default-workspace\pma110-300\payload.bin CN 17.0.2.300 full payload
D:\Users\...\Downloads\PMA110domestic_11_16.0.6.103CN01_...zip   early CN ROM
  RADIO/{abl,keymaster,uefisecapp,oplusreserve1}.img
D:\...\default-workspace\efisp-analysis\X9U-NOTES.md, REPORT.md
D:\...\default-workspace\op16-keymaster-analysis.md
D:\...\default-workspace\op16-unlock-paths.md
D:\...\default-workspace\pma110-in-20261214\README.md
```

Partition symlinks from the CPH2841 dump:

```text
abl_a        /dev/block/sdf8
abl_b        /dev/block/sdf53
efisp        /dev/block/sdf90
devinfo      /dev/block/sdf91
oplusreserve1 /dev/block/sde2
frp          /dev/block/sda5
keymaster_a  /dev/block/sdf10
uefisecapp_a /dev/block/sdf17
qmcs         /dev/block/sdf25
```

So X9U does have all the components used by OP16-style alternative unlock
research: `keymaster`, `uefisecapp`, `qmcs`, `devinfo`, `frp`, `oplusreserve1`.
Material presence proves the possible interfaces exist, not that the
modifications pass secure boot or that state writes are accepted.

## Evidence from the X9U binaries

### A. Latest X9U bootloader and token gate

- CPH2841 IN 17.0.2.300 raw dumped `abl_a.img`:
  1,048,576 bytes, SHA-256
  `7c2698b0464a9056582fbc02013e3ca2bf5ea7f1047049708b1957c93a39e0cb`.
  The first part unwraps to a 770,048-byte PE32+ (AArch64) image, SHA-256
  `cd1fc9494df6ba4f37f0d2760fc3d5c9dc287233b38c461d7787d616a70b4c75`.
  The remaining 770,048 bytes of the partition dump are zero.
- CN OTA 17.0.2.300 and 17.0.1.200 stock ABLs (278,528 bytes each, extracted
  and unwrapped independently from `payload.bin`) contain the unlock-token
  string but **not** the GBL loader strings (`Starting GBL app`, `efisp`).
  The India root dump's ABL contains those GBL strings. Since the IN dump was
  collected while rooted (and provenance is not a clean signed-OTA
  extraction), this difference may be regional stock or a prior modification.
  Do not claim "17.0.2.300 universally reintroduced GBL" without comparing an
  official IN OTA hash. Either way, GBL is excluded under this task's premise.
- Ghidra analysis of the dumped 17.0.2.300 ABL (base 0):
  - `FUN_00004e3c` is the main LinuxLoader flow. It calls the GBL loader at
    around `0x54xx` in the decompile (logs `Loading GBL app`, then
    `Starting GBL app`) when it finds the `efisp` partition. That path is the
    excluded mechanism.
  - Immediately before "Launching fastboot" the main path calls
    `FUN_0003cf00`; nonzero returns to the error path logging
    `fastboot_unlock_verify error and reboot.` The function is therefore the
    unlock verifier.
  - `FUN_0003cf00` first calls `ReadSecurityState`; if secure boot is off it
    returns success. With secure boot on it has several branches:
    engineering_cdt/ODT-style data with RSA verification, an OCDT project
    whitelist, then `oplusreserve1` handling.
  - In the normal path it reads `oplusreserve1`, obtains the board serial
    from the chip/HAL interface, copies/checks data, and invokes
    `FUN_0003c7d0`. `FUN_0003c7d0` performs `VerifyHashWithRSASignature` and
    calls the Qualcomm `SecRSAVerifySig` with modulus/exponent from the
    signed data. The ABL logs include both success/failure strings of this
    RSA verify. Changing a few stored bytes or serial alone does not forge
    that signature.
  - `IsAllowUnlock` is read from a byte of the FRP partition. It is a
    separate allow bit from `fastboot_unlock_verify` and from the
    `is_unlocked` state. `frp` is readable/writable in principle from a
    root context, but setting the allow bit does not satisfy the later RSA
    verification, and does not by itself write the unlocked state.
  - `FUN_000268cc` (`VBRwDeviceState`) changes a DeviceInfo byte and calls
    `FUN_00017858`. That function invokes the EFI `VB` protocol instead of
    writing a file/blocks directly. On the read side, `FUN_00034010` issues
    a command, obtains up to 0x400 bytes of boot info, and checks a digest at
    `param_1+0x7c` (`FUN_00034290`). This is the RPMB/Keymaster-backed device
    state, not an unauthenticated raw `devinfo` block read.
  - Strings also include `VBRwDeviceState Returned error`,
    `KeyMasterSendRotAndBootState`, `KeyMasterSetRotAndBootState`,
    `ReadDeviceState`-related failures, `KEYMASTER_MILESTONE`, etc.
- **Conclusion from code:** raw `devinfo` editing or FRP flip has no credible
  path from this static evidence. The token is cryptographically checked; no
  reusable signing key or verification bug was identified in the reviewed
  local artifacts. A genuine exploit of the verifier remains a theoretical
  research target, not a result.

### B. Keymaster/TA path — most plausible EFISP-free hypothesis

Why it is considered:

- `qc-hawi-customloader`/`qc-hawi-customloader-op16` (XingChenRS, public;
  AGPL-3.0 for the clean source tree) documents a TZ fail-open on OP16:
  if the hash segment is unchanged, modified code in a non-PIL TA such as
  `keymaster`/`uefisecapp` is still accepted. The patcher's output is claimed
  to write RPMB `is_unlocked`/`is_unlock_critical`.
- `op16-keymaster-analysis.md` (local, earlier work) documents public
  Keymaster unlock images and the keymaster-patcher workflow. It explicitly
  says: **not loaded on a device** for the OP16 candidates, permanent test
  changes RPMB and is not fully reversible by restoring the TA partition,
  and an unsafe image can remove both ADB and fastboot recovery.
- `qc-hawi-customloader-op16/TEST-MATRIX.md` says all tested devices were
  already bootloader-unlocked. It does not record a successful locked-device
  RPMB unlock. The README itself says the persistent unlock mode applies to
  devices without a second-stage unlock check (e.g. Xiaomi/OnePlus); X9U
  has `fastboot_unlock_verify` as an additional gate.
- The public upstream is for **SM8975 “Hawi” / same-generation devices**, not
  explicitly SM8850 X9U. Its GitHub issue/PR search showed no SM8850 port.

Critical offline compatibility tests performed against unmodified copies:

| Target image | Size | Result |
|---|---:|---|
| X9U 17.0.1.200 CN `keymaster.img` | 3,354,624 | `keymaster-patcher.py`: **signed ELF header digest mismatch** |
| X9U 17.0.2.300 CN `keymaster.img` | 3,354,624 | same **digest mismatch** |
| X9U 16.0.6.103 CN `RADIO/keymaster.img` (older layout) | 3,141,720 | same **digest mismatch** |
| X9U 17.0.1.200 CN `uefisecapp.img` | 208,896 | `uefisecapp-patcher.py`: **expected one executable, TA metadata, hash, and dynamic segment** mismatch |
| X9U 17.0.2.300 CN `uefisecapp.img` | 208,896 | same segment-layout rejection |
| X9U 16.0.6.103 CN `RADIO/uefisecapp.img` | 204,888 | same segment-layout rejection |

These are not proofs that the TZ flaw or a write state is impossible on X9U.
They prove that **the public OP16/SM8975 patchers are not drop-in tools for
the X9U TA images** and that a new per-image reverse engineering/port is
required. X9U Keymaster is a 3.35MB Rust KeyMint ELF (strings mention
KeyMint, `bootloader_state`, and `Boot state must be set through UEFI`);
the public Keymaster patch was built around a different TA layout. The legacy
`READ_KM_DEVICE_STATE` / `WRITE_KM_DEVICE_STATE` names were not present in
the reviewed X9U keymaster image. This weakens the old AVB-exploit route
(below) but does not rule out a custom TA code patch.

### C. AVB milestone / renamed-vbmeta Keymaster PoC — weak for X9U

- Public [atlas4381/qualcomm_avb_exploit_poc](https://github.com/atlas4381/qualcomm_avb_exploit_poc)
  (also copied under Hypxiel): renaming `vbmeta` in GPT makes
  `Is_VERIFIED_BOOT_2()` return FALSE; the `NO_AVB` path skips
  `KEYMASTER_MILESTONE_CALL`; legacy Keymaster then permits
  `READ_KM_DEVICE_STATE`/`WRITE_KM_DEVICE_STATE`, letting a PoC set
  `is_unlocked`/`is_unlock_critical` in RPMB. Requires GPT write, TWRP,
  QSEE `qseecomd`, and vulnerable ABL/Keymaster.
- Qualcomm's public fix makes the verified-boot decision a compile-time
  constant (`VERIFIED_BOOT_ENABLED`) instead of trusting GPT contents, and
  removes the runtime-rename bug. X9U ABL is recent (December 2026 firmware)
  and contains `KEYMASTER_MILESTONE_CALL` diagnostics, but that string
  presence alone does not show whether the compile-time fix is present.
- X9U ships Rust KeyMint with different interfaces than the old Keymaster TA
  used by this PoC; there is no TWRP for X9U in the local inventory and no
  evidence that the vulnerable legacy command pair is exposed.
- `mahirburaktekin/avb` (Dec 2026) still calls AAVB unlock “in progress,”
  notes that newer devices removed qseecom and need smcinvoke and a physical
  address to pass the TA, and points to another unreviewed "reload UEFI
  chain" approach. It is not a validated X9U method.
- Verdict: **low feasibility / no evidence for current X9U**; would require
  several independent unverified conditions.

### D. UefiSecApp→qmcs/other custom boot chain — plausible but no X9U proof

- OP16 research has a public customloader flow: a patched `uefisecapp`
  changes BootNext/BootOrder; UEFI starts a custom EFI from `qmcs`; the EFI
  can modify boot policy or provide a custom fastboot. This path uses no
  EFISP but relies on the same claimed TZ fail-open for UefiSecApp.
- X9U has `uefisecapp` and `qmcs` partitions. Its stock `uefisecapp` is an
  AArch64 ELF sharing many OPLUS strings with OP16 stock
  (Attestation CA, SecureBoot, variable services), but the public patcher
  rejects its program-header shape for all three local versions tested.
- No X9U `qmcs` dump was found in the local corpus or in the CN OTA payload
  list. Its size/content/role and whether it contains required calibration
  data are not established here. Writing another device's qmcs image is
  unsafe and cannot be assumed to work.
- Even if custom pre-OS code execution is obtained, a separate way is
  needed to make the persistent bootloader state truly unlocked. OP16
  candidate `A1`/`A2`/`B` were not device-tested against a locked unit.
- Verdict: **second-priority research experiment**, after/alongside TA
  patch; needs an X9U-specific image port and a recovery path.

### E. EDL / other alternatives

- Local inventory has generic/old OnePlus firehose loaders and firehose
  finder collections, but no identified signed SM8850 X9U programmer.
- `XingChenRS/qc-hawi-customloader` issue #2 is an SM8850 EDL question and
  its only response is that exploit methods are not provided. It is not a
  solution.
- X9U notes already identify EDL as requiring an authenticated signature
  loader; without it, it does not provide an additional write route.
- Any other TZ/BootROM vulnerability or vendor-service exploit was not found
  as a concrete public X9U unlock chain in this review.

## Practical priority if research continues (no writes yet)

1. **P1 — Determine whether X9U TZ accepts a modified TA with unchanged hash
   segment.** This is the central unknown inherited from the OP16 research.
   Without a signed test loader or a recovery route, do not experiment on a
   locked daily phone. A static comparison of X9U's UEFI/TZ loader policies
   and TA metadata would be the next offline step. This is not something to
   assume from another SoC.
2. **P1/P2 — Reverse engineer X9U KeyMint's DeviceInfo/bootstate interface
   and the X9U UefiSecApp BootNext patch.** Public SM8975 patchers fail at
   parsing before any use. An X9U-specific port would be a substantial new
   project, not a config change.
3. **P2 — Assess whether `is_unlocked` set by a modified Keymaster actually
   opens stock fastboot on X9U.** Even in OP16 docs these are separate gates.
   A one-shot test would need an accepted modified TA and a verified recovery
   path; no such write is authorized here.
4. **P3 — Monitor TA/AVB research and X9U firmware changes.** If a public
   SM8850/X9U customloader port or a fixed recovery appears, re-evaluate.
5. **Do not prioritize:** raw devinfo edit, FRP-only flip, EDL without an
   authenticated loader, or hoping the public old-Keymaster AVB PoC works
   on a KeyMint X9U. None clears the observed gates.

## Risk and requirements before any device experiment

- A wrong `keymaster` / `uefisecapp` / `qmcs` image can prevent Android,
  recovery and/or fastboot startup. No-EDL OPPO devices may have no local
  recovery path; local notes explicitly call EDL authentication a blocker.
- A modified Keymaster that writes RPMB permanently changes unlock state;
  restoring the TA partition does not restore RPMB. That is a one-way
  security-state change until a valid relock path is proven.
- `qmcs` may contain device calibration (OP16 notes explicitly warn against
  using the generic 30 MiB image on a 128 MiB calibration partition); do not
  use any other model's image there on X9U.
- EFISP-free does not mean harmless. All paths above still involve modifying
  trusted boot components. This document is a static feasibility assessment,
  not permission to write those partitions.
- Local assessment artefacts: `unlock-research-work/` (Ghidra logs, extracted
  OTA images, offline patcher stderr); source firmware/dumps were read-only.

## Bottom line

The strongest EFISP-free concept is **not a SIM lock/unlock token trick, but
patching a TZ-loaded TA so it updates/returns the bootloader state**, with
UefiSecApp/BootNext/qmcs as a parallel candidate. Both are supported only by
OP16/SM8975 research today. On the actual X9U images the public patchers
fail before code modification, and an independent X9U RSA token gate remains.
So the answer is **possible in principle, unproven in practice; no safe,
ready, EFISP-free unlock procedure is known from the evidence available.**
