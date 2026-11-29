# 2026-11-29 evening run

Scanned puppeteer, playwright, temporal, dagster, apprise, hermes-agent, mermaid, vuetify, symfony, rails, undici, anime, ollama, rtk, payload, nx, black, rclone, salt, video.js, crawlee, webdriverio, bullmq, n8n. Most fresh bugs were filed together with a PR by the reporter within minutes (apprise #1927/#1931/#1932/#1935, puppeteer #15889/#15892, temporal #13336/#13355/#13373, crawlee #4513, rails #60027, undici #6273/#6275, nx #38076).

- symfony: PICKED #68555 (importmap:require --no-esm only follows imports of the last extra file per round). Claim https://github.com/symfony/symfony/issues/68555#issuecomment-7257830339 . PR template uses "Fix #N" in the Issues row; bug fixes target lowest maintained branch (7.4/8.1/8.2). #68550 (throwAt deprecation with custom bitmask) is a design question, skipped.
- hermes-agent: PICKED #161487 (held worktree spawn error should not burn failure_limit). Claim https://github.com/NousResearch/hermes-agent/issues/161487#issuecomment-7257830522 .
- vuetify #23436 (caret in disabled field inside v-dialog): J-Sek called it a Chrome bug already fixed in Chromium (issues.chromium.org 581932200). Fork branch cursor/fix-vdialog-disabled-caret-2864 left unopened; workaround PR not wanted.
- rclone #10474 (serve s3 InitiateMultipartUploadResult root): fix belongs in rclone/gofakes3, PR #27 there already.
- ollama: both our past PRs closed unmerged; #19997 is a registry model template, not repo code. Deprioritize.
- payload #20034 (localizeStatus writes [object Object] on Postgres): deep 4.0 beta design, skipped.
- bullmq still under 10k (9.6k). #5241 cluster reconnect race free but skipped.
- partiql: upstream moved to changie (#2018). Approved PRs need main merged and the CHANGELOG.md hunk turned into a .changes/unreleased/Fixed-*.yaml fragment (custom Author: cestercian). Done for #1977/#1978 this run via merge commit, no rebase.
- traefik #14011: jnoordsij asked us to stop repeated ping comments. Do not nudge again.

## Results
- symfony: opened #68556 (Fix #68555), branch fix-68555-importmap-no-esm-extra-files, 36509d3a (verified), base 8.2. Agent create 403'd, box gh pr create worked. Unit Tests (8.4) red only on Config ResourceCheckerConfigCacheTest same-second timing flake; AssetMapper 700 tests green.
- hermes-agent: branch fix/kanban-held-worktree-non-counting e91c23ff (verified) on fork. Upstream PR create FAILED for both the agent token and box gh ("cestercian does not have the correct permissions to execute CreatePullRequest", REST POST 404), while other outside users opened PRs the same hour and repo pull_request_creation_policy is "all". Looks like a per-account restriction on cestercian. Compare: https://github.com/NousResearch/hermes-agent/compare/main...cestercian:fix/kanban-held-worktree-non-counting . Hold off on new hermes work until Yash checks.
- partiql #1977 (903b3de7) and #1978 (1308a3ec): main merged, changie fragments, both MERGEABLE, signed. Replied on #1979: https://github.com/partiql/partiql-lang-kotlin/pull/1979#issuecomment-7258099874
