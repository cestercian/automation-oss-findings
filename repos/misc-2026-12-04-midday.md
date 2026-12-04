# misc 2026-12-04 midday

## Opened (box gh, branches pushed signed by cloud agents)
- saltstack/salt #71018 (fixes #70996): file.managed test=True skips get_diff when show_changes is False. Base 3008.x (3006 security-only, 3007 finished as of Dec 2026). Head 7a12a2d6 verified.
- nrwl/nx #38185 (fixes #38181): @nx/gradle Windows fileset/output paths normalized to forward slashes in the Kotlin project-graph plugin plus TS createNodes fallback. Head 1f023c81 verified.
- symfony/symfony #68704 (fixes #68686): DoctrineBridge AbstractUidType rejects UID objects getUidClass() cannot read back. Retargeted to 7.4. Heads ccc0c2c9, 4fc614d9 verified. Old 6.4 branch cursor/fix-uid-type-object-class-check-3baa left unused.

## Dropped
- twbs/bootstrap #43549: Kwinzz already opened #43555. Our branch cursor/nav-tabs-wrap-borders-3ba3 left unused.
- videojs/video.js #9911: CONTRIBUTING now says they don't accept PRs from outside the core team (external PRs are closed). Branch cursor/fix-empty-src-error-a5d7 left unused.
- Already covered: apprise #1951 (merged #1952), hermes-agent #163915 (#163948), payload #20019 (#20036), prefect #24153 (#24155), rclone #10474 (fix lives in rclone/gofakes3 #26).

## Rules learned
- videojs/video.js: SKIP. No external PRs accepted (core team only). Our open #9833 and #9834 may get closed.
- symfony: 6.4 is security-only now (symfony.com/releases.json); bug fixes go to 7.4.
- salt: bug fixes go to 3008.x (oldest line still taking bugfixes).
- Cloud agents: tell them to push only and open PRs with box gh; that avoids 403s and stray fork PRs.
