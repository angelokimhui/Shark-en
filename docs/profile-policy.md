# Profile-based access and self-risk policy

Updated: 2026-12-24. The device-profile policy is included since Shark-en
2.6.7; the corrected manager-aware policy is included in Shark-en 2.6.9
(2.6.8 exposed manager choices that its old variant libs did not honor).
Shark-en 2.6.10 adds the verified OnePlus 12 CPH2581 6.1.118 profile.

Shark-en matches the **exact full kernel release** (`uname -r`) to a known
exploit profile. Device names are not an allowlist. The device table in the
README records configurations that have been tested; its rows are test
records, not the set of devices permitted to run.

## Verified configurations

Only configurations listed in the README as verified (3/3 or 4/4 etc.) have
the stated test history. "Verified" applies to that device, firmware and
backend combination, not to every device that happens to share a kernel
release string.

## Known profile, untested device

If the exact kernel release maps to a known profile but the device or
regional variant is not verified:

- the app selects that profile instead of turning the match into
  `Unsupported device`;
- for known collisions and newly mapped but untested profiles, the Home
  screen displays **Untested device profile**, One-click root requires an
  explicit risk confirmation, and auto-root-on-boot is skipped;
- the user proceeds at their own risk. Crashes, kernel panics, auto-reboots,
  data loss, or an unbootable device are possible. No support, recovery
  method, stability guarantee or ETA is offered;
- use one attempt per clean boot; after a failure or reboot, cold-reboot
  first. Do not retry in the same boot.

Known examples of untested collisions: non-V2562 devices sharing a V2562
kernel release (V2514 has a different timer/cred layout and has been reported
to panic); kunzite-family devices other than the verified POCO M8 5G global
configuration (including `kunzite_p_eea`, and Redmi Note 15 5G with reported
lag/reboots); and OnePlus 13R CPH2691 `17.0.1.200` / kernel
`6.1.157-android14-11-o-gf068d80bf43b`, which statically matches the generic
OP12 `k61157` profile. It has a first user-reported success on 2.6.7
(one success, 10229ms, after one attempt ended in an automatic soft-reboot);
that is not a clean 3/3 validation, so it remains in the untested/self-risk
category.

When a single kernel release has several device-dependent engines, the app
still uses device identifiers to choose among them. That heuristic is not a
validation of the device-profile pair. Profiles marked experimental in the
README remain behind the experimental build flag; this policy does not
enable those.

## Root manager selection

Only a manager whose package the native handoff for that exact profile
actually consumes may be offered. Where it is not in the verified set,
Home shows **Untested manager**, One-click root requires an explicit risk
confirmation, and auto-root-on-boot is skipped. The user proceeds at their
own risk; no support is promised.

Selectable sets in Shark-en 2.6.10:

- generic OnePlus 12 `CVE61157`: verified KernelSU, FinaSU, BakaSU; untested
  selectable additions are KernelSU Next, SukiSU Ultra, SukiSU Nova, YukiSU;
- other CVE61157 variants: verified with KernelSU only, **except
  `CVE61157_FLOURITE`, which is also verified with FinaSU** after three
  consecutive fresh-boot successes on the manager-aware 20616 test build
  (19559 / 19535 / 22352 ms; all used `pkg=me.yuki.fina`, ksud2.1.1,
  uid0, Enforcing, module resident, fresh late-load; FinaSU screenshot
  shows Working/Jailbreak mode/LKM). The other manager choices remain
  untested. The verified KernelSU path keeps the original runner;
  non-KernelSU choices use separate manager-aware runners. In 2.6.8 the
  old variant libs hard-coded `PKG=me.weishu.kernelsu`: #232 showed that
  selecting FinaSU on FLOURITE actually ran KernelSU's ksud;
- CPH2841: KernelSU, KernelSU Next only;
- `CVE61258_X300PRO`: KernelSU Next only because that chain still loads a
  bundled KernelSU-Next image only; no other manager option is exposed.
- OnePlus 12 CPH2581 GLO, kernel `6.1.118-android14-11-o-g64180ab070e5`
  (`CVE61118_OP12`): **verified with KernelSU Next only** after three
  consecutive clean-boot successes on test build 20620 (09:44:28 /
  10:15:40 / 10:19:19; each run: fresh late-load rc=0, uid0, resident
  module, exit0, Working manager). The other six real managers remain
  selectable with the untested warning and confirmation. Fresh installs
  default to KernelSU Next; SUSFS is disabled for this profile.

`Dynamic Switching` is not a normal manager; it uses the universal KernelSU
LKM and remains restricted to supported kernels. Profiles that already
expose all managers keep their existing choices.

**2.6.8 regression and correction:** that release offered untested manager
choices on device-specific CVE61157 variants and CPH2841 without
confirming that their native handoff consumed the package. For FLOURITE,
its old embedded script set `PKG=me.weishu.kernelsu` unconditionally.
CPH2841 is back to its verified choices only. For the nine device-specific
CVE61157 variants, 2.6.9 keeps the original verified KernelSU
runner and uses separately rebuilt manager-aware runners only for
non-KernelSU choices. The untested warning, confirmation and promotion
rule apply to those other choices. The original 2.6.8 runs reported in
#232 were KernelSU handoff results, not FinaSU validation, and did not
count. The later 20616 runs did use FinaSU and met the promotion rule for
`CVE61157_FLOURITE` + FinaSU only.

**Promotion rule:** an untested manager/profile combination becomes
officially verified and loses its warning when a report supplies three
consecutive clean-boot successes for the same profile and manager with
per-boot logs, exact device/kernel, Shark-en version/versionCode, manager
APK version, and backend. A user report that does not meet this bar does
not change the verified set. The old per-profile lists above are the
starting verified set.

## Unknown kernel

An unknown full kernel release remains **Unsupported** because no exploit
profile/offsets have been derived for it. It is not guessed from a model
name or a similar kernel string.

## Issue policy

New device families/profiles and per-device validation are not offered. New
device-support requests will be closed. Future kernel updates and
additional verification are limited to the original list: **OnePlus 12,
OnePlus 13, OnePlus 15, OnePlus 16, and Find X9 Ultra**. A report for one of
these families on an unmapped kernel is **not** a new-device request and
must not be closed by that rule. If the reporter is willing to test a
dedicated build and provide complete clean-boot logs, a test build may be
considered. No success, compatibility, support or ETA is promised. No other
device is added to verification.

A user success report for an unverified device or manager combination is a
user report, not validation, and does not change the stable table. For an
untested manager/profile combination, the promotion rule above requires
three consecutive clean-boot successes with logs. Bug reports with the
required details on verified configurations remain welcome; reports on
unverified combinations are at the reporter's own risk and no fix is
promised.

An open issue with no new comment for **48 hours** since its last comment
(regardless of author or label; use creation time if there are no comments)
is closed as not planned with a short English note. This is measured in
Japan Standard Time.
