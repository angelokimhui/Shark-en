# Shark-en work queue

Own-side tasks only. Pick the first executable item; do not end a patrol with
only a status report while an item below is executable.

## Active

1. **#41 Redmi Note 14 Pro 5G** — profile copy-site confirmed at `0xa9b00`;
   tester's `0xab948` does not match this boot. Need the full SHA-256 or
   boot.img before changing the profile.
2. **#58 PR vivo X300 Pro** — merged and released as **2.5.13**. APK
   `7D4B1339D311DC542DA5E24444429D7E99F63C00700B49B59A2741DD5816ED9A`.
3. **Closed:** #65 POCO M8 5G released as 2.5.12; #45 Lenovo (2/4), #51 X300
   (0/6), #56 myron profile request, #52, #54, #55, #60, #62, #63 are closed.

## Waiting on tester

- #39 Xiaomi 14T Pro: 1/3, needs two more clean boots.
- #42 REDMAGIC 12 Pro: retry structure unclear.
- #51 vivo X300: fake_cred succeeded but selinux stage missed after 6 rounds; testing stopped. #62 closed as duplicate.
- #54 OPPO A6 5G: test build caused a reboot; stopped.
- #50 / #53: OTA or boot.img. #66 boot.img received; corrected OP12 test `46764662296` posted after fixing the profile guard. 2.5.14 hotfix removes the shared g00d mapping from stable (#75).
- #46 Redmi 15C 5G: provided patched boot is an old Android 8 image, not the
  current `g73d8` build; needs the current stock boot/OTA and full log.
- #26 iQOO 15: exact OTA through AppShare.
- #69 Xiaomi Pad Mini: reported kernel has `g909...`; need exact `adb shell uname -r` and log.
- #73 Redmi Turbo 4: full CN OTA extracted; boot `095BCCFB...`, rodin profile
  built and test `46751727813` posted.
- PR #68 Find X9: CI absent and only one cold boot; needs 3/3.
- PR #58 X300 Pro: CI green and 3/3 logs documented; holding the large merge
  for explicit maintainer approval.

## Rules

- Exact `uname -r` only; no offset reuse across builds or sibling devices.
- Stable requires 3/3 separate clean boots, one One-click per boot, no reboot.
- Test builds are Actions artifacts, never GitHub Releases.
- Reply to Issues with the required information only.













