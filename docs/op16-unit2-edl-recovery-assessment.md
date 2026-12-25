# OnePlus16 unit2 brick — EDL recovery feasibility assessment

Date: 2026-12-25 JST. Requested by owner: judge whether EDL flash can recover
unit2, what non-flashed state could remain damaged, and whether it may still
fail to boot. Static/document review only. No device access, write, flash,
reboot, or exploit execution was performed.

## Bottom line

**EDL recovery is promising but not guaranteed.** The most probable failure is
that the 302 boot path rejected the modified UefiSecApp before Android. If so,
restoring the matching stock 302 boot-chain partitions through an authorized
EDL full stock flash should allow boot. The direct cause was not proven and no
EDL recovery attempt has been recorded, so this is a conditional judgment.

The decisive practical condition is authorization, not SW mode: **9008
enumeration proves reachability, not permission to write.** No signed 302
SM8975 firehose/programmer or authorized 302 EDL service session is verified
locally. Without OPPO/service authorization, EDL cannot be counted as a
usable recovery route.

## What happened to unit2

From the owner's reports and the 2026-12-22 audits:

- After a local update to `PYB110_17.0.2.302(CN01)`, before rebooting, the
  owner ran gbl-root-hawi 1.1.28 **Patch Other Slot** (the slot containing
  302) with **Update qmcs** enabled. Optional first-stage and vendor_boot
  patches were not selected. The module displayed patch success.
- This was from temporary root via Shark-en + KernelSU. The same
  configuration had worked earlier on 301.
- After reboot: black screen, no visible button response, no ADB/fastboot.
  The PC first saw Qualcomm HS-USB Diagnostics 900E, then after owner action
  QDLoader 9008. 9008 is reachable; actual write authorization was never
  tested or granted.
- Root cause is not proven. The best current hypothesis is TZ rejecting the
  modified UefiSecApp under the 302 TZ change (`.3` → `.5`): the patched
  executable LOAD segment hash is not in the untouched signed hash segment
  (measured on both 301 and 302, same result). This was not mapped to one
  instruction in stripped TZ. ARB index stayed 0 (301 and 302); no evidence
  of a fuse/ARB increment.
- gbl-root-hawi 1.1.28 writes the target `uefisecapp`, qmcs BDS files, and
  persist's `efisp/boot.efi`; the failed attempt did not select optional
  first-stage/vendor_boot. It did not write the `uefi` partition. The module
  does not back up partitions by default.

Relevant prior docs: `Shark/docs/op16-302-brick-firmware-analysis.md`,
`op16-302-compatibility.md`, `op16-edl-wipe-targets.md`, and workqueue
2026-12-22 11:30–12:46 JST entries.

## EDL coverage measured from the local OP16 OFP

Package inspected for coverage rules (older 17.0.0.152 CN OFP; **not a
substitute for a 302-matched package**):
`PYB110domestic_11_17.0.0.152CN01_...zip` -> `IMAGES/rawprogram*.xml`.
The same wipe-target pattern was previously compared against .133/.152.

| Area | Normal rawprogram | WIPE variant | Residual / recovery implication |
|---|---|---|---|
| `uefisecapp_a` | stock `uefi_sec.mbn` written | zeroed | Core recovery target; matching 302 stock must replace the patched TA. Restores TZ acceptance chance. |
| `uefisecapp_b` | entry has empty filename | zeroed | Old OFP writes only A. If 302 is on B or a tool flashes one slot only, B may remain patched. Use a matching full 302 service flow that covers the intended slot(s). |
| `boot/init_boot/vendor_boot/dtbo/vbmeta`, `tz`, `keymaster`, `uefi`, `android_esp` | A-side stock images in this package; B-side entries blank | zeroed | Matching full flash should restore stock boot chain. Partial/A-only or wrong-version flashing is not proof of recovery. |
| `qmcs` | **empty filename — not rewritten** | **zeroed** | Normal EDL leaves the patched BDS/extra files in qmcs. Stock UefiSecApp should no longer select it, so it should be dormant; it is not a clean stock qmcs. **Do not choose WIPE**: zeroing qmcs destroys its original content/calibration. No X9U/OP16 calibration image substitute should be guessed. |
| `persist` | stock `persist.img` written | zeroed | Removes `efisp/boot.efi`, settings, backup loader. Also replaces unit-specific persist contents. Local OFP persist hash/diff is substantial vs the Dec7 unit2 dump (33,707,624 differing bytes); the dump/backup is not the same as the packaged stock image. Could lose calibration/state. |
| `oplusreserve1` | generic `emmc_fw.bin` written | zeroed | OFP emmc_fw SHA `f334a8b5…` is identical to the early 16.0.6 CN oplusreserve1 asset, not the unit2 dump (which is 8MiB vs 4MiB). Likely replaces device-specific reserve/unlock records. Could lose prior unlock information; boot-critical effect not established. |
| `uefivarstore`, `devinfo`, `frp`, `misc` | empty filename — left untouched | zeroed | Normal EDL leaves them. gbl-root-hawi spoofs UEFI variables at runtime rather than deliberately writing uefivarstore, so stale BootNext is not expected, but this is not independently checked. `misc` BCB should be checked if the unit got stuck in recovery. WIPE destroys devinfo/frp and is not appropriate. |
| `modemst1/2`, `fsg`, `fsc` | empty filename — preserved | zeroed | Normal flash retains them; WIPE zeroes them and can destroy modem calibration/IMEI-like state. Avoid WIPE. |
| fuses, RPMB, hardware health | not an EDL image operation | same | EDL cannot restore fuses/RPMB/board damage. No evidence from the 302 audit that these were changed; the patch operation targets boot-chain partitions, not fuses/RPMB. |

The bottom row is the key distinction: "not flashed by EDL" is not
automatically "damaged". The boot-critical corruption may be solved by
restoring the matching stock `uefisecapp` and boot chain; residual qmcs BDS
and generic persist/reserve data are state loss concerns rather than proven
causes of permanent unbootable status. Conversely, if the true failure is in
a fuse, RPMB, a TZ/load decision not changed by these images, or an unknown
write/update state, EDL may not fix it.

## What can still keep it unbootable after EDL

1. **Unauthorized/unsupported EDL** — no write occurs despite 9008.
2. **Wrong firmware or partial flash** — local .152 OFP predates 302; ARB0
   was static but signature/enforcement and slot placement are not a full
   guarantee. Need matching302 official/service EDL package.
3. **Wrong slot coverage** — old OFP's B-side files are blank. A 302 active
   B-slot device needs the service flow to restore the correct stock TA(s).
4. **WIPE chosen** — zeroes qmcs (calibration), devinfo, frp, modem
   calibration; can create new damage and may not be recoverable with
   generic images.
5. **Unknown/unproven cause** — if TZ rejects something other than the
   patched TA, or there is a hardware/UFS fault, risk remains.
6. **Data state** — normal EDL is not painless: persist/oplusreserve1 are
   overwritten and userdata may be wiped. Boot may recover while calibration
   or prior unlock record is lost.
7. **Interrupted write / power loss** can brick UFS/firmware further.

## Recommended decision stance (assessment only, no action performed)

- **Service-center route with an authorized matching 302 full stock flash is
  the most promising recovery route.** Ask for the non-WIPE/full-stock
  service procedure; restore stock UefiSecApp on the correct slot(s) plus the
  stock boot chain first. Do not relock or attempt exploit patches during
  recovery.
- Do **not** use the older local .152 OFP as a proven fix just because it is
  available; obtain a 302-matched authorized package/flow.
- Do **not** select WIPE_PARTITIONS. Avoid flashing arbitrary/generic qmcs,
  devinfo, modem calibration, or other device-specific data.
- The Dec7 unit2 dump and gbl backup exist as evidence/backup (including
  persist/qmcs), but restoring them through EDL requires authorization and a
  compatible plan; these are not a substitute for a matched stock boot chain.
- Do not promise boot success. Confidence is "good if the failure is the
  patched-TA/TZ rejection and the matched stock TA is restored"; no
  percentage is justified and no EDL attempt has been performed.
