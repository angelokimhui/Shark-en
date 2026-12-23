# gbl_root_hawi upstream watch

Added to the hourly Shark-en patrol on 2026-12-23 (owner request).
This file is the durable checkpoint; the scheduled patrol prompt says to
use the latest `docs/workqueue.md` record as the comparison baseline.

## Repositories

- Upstream: https://github.com/cvhhji/gbl_root_hawi
- Fork: https://github.com/kpgc10kai/gbl_root_hawi
- Default branch for both: `main`
- Local checkout (do not reset/checkout casually):
  `D:\Users\jntm1-2\Documents\deepseek-harness\default-workspace\gbl_root_hawi`
  is on branch `sync/upstream-1.1.16` at `72a5293` and has large
  pre-existing `submodules/uefi/edk2` working-tree changes. It is not
  the synchronization source of truth; the GitHub fork and its existing
  workflow are.

## Baseline: 2026-12-23 22:52 JST

- Upstream main: `d9a0f4b4d864d2e7e8ecf9ffff4d281ec06c56ff`
  (2026-12-14T11:29:05Z, "Read the default Hawi startup entry without
  mounting the settings disk")
- Upstream latest release: `1.1.28`, tag commit = same `d9a0f4b4d864...`,
  published 2026-12-14T12:25:17Z.
- Fork main: `c135862b95d887492ba6b6fcb81ca51ea418195e`
  (2026-12-15T23:20:35Z, "Merge remote-tracking branch 'upstream/main'").
  GitHub compare from upstream main to fork main: status `ahead`,
  ahead_by5, **behind_by0**, merge base = `d9a0f4b4d864...`. The fork's
  additional commits are fork-side history/merge, not missing upstream
  commits.
- Last scheduled `Sync upstream` workflow run:
  https://github.com/kpgc10kai/gbl_root_hawi/actions/runs/51307462480
  completed success at 2026-12-23T10:17:34Z on fork head `c135862b95d8`.
  The workflow is at `.github/workflows/sync-upstream.yml`, scheduled
  `17 3 * * *` and supports `workflow_dispatch`.
- No upstream update is waiting to be synced at this baseline.

## Patrol procedure (added to the hourly Shark-en schedule)

1. Read this file and the latest gbl_root_hawi workqueue entry.
2. Check upstream `main` head, latest release/tag and open PRs; read the
   fork `main` head and recent `Sync upstream` runs.
3. Compare upstream main with fork main (`behind_by == 0` means all
   upstream commits are already included; fork may be ahead).
4. If upstream has new commits and the fork is behind, dispatch the
   existing workflow:
   `gh workflow run sync-upstream.yml --repo kpgc10kai/gbl_root_hawi --ref main`
   then wait for completion and verify success and the new fork main SHA.
5. Do not resolve a merge conflict or force-push from the patrol. Report
   the conflict run URL and leave it for manual handling.
6. On success, record upstream/fork SHAs, release/tag and a short change
   summary in `docs/workqueue.md`. If no update, record that and the
   checked SHA. Never fold gbl_root_hawi changes into a Shark-en APK or
   release automatically, and never alter the dirty local gbl_root_hawi
   worktree.
