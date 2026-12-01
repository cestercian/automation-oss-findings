# misc 2026-12-01 midday

## Existing PRs
- saltstack/salt #70993 (3007.x fire_event_async) CLOSED by dwoz: 3007.x is out of maintenance, re-open against 3008.x if still applicable. 3008.x already awaits publish() (ea5287d407), so nothing to re-open.
- partiql-lang-kotlin #2027 MERGED (approved by xd1313113).
- prisma #31199: CodeRabbit round 3 (external pool error listener, encoded db key) already answered in 8322bf28 (Dec 1 03:35Z), CI green.
- mattermost #39313: approved by lieut-data, still waiting on Yash signing the CLA.
- No other new human reviews on recently updated PRs. Red CI list unchanged (dagster #34469/#34359/#34341, rclone #10391, salt #70633, mermaid #8609/#8549, etc.).

## New picks
- saltstack/salt: PICKED #70988 (ws transport sends master IP as the Host header). Claim: https://github.com/saltstack/salt/issues/70988#issuecomment-7303580188 . PR #70998 (base 3008.x, head 47660a2c, verified). Fix passes headers={"Host": "<master>:<port>"} to aiohttp ws_connect in ws PublishClient and RequestClient when master is a hostname resolved to the connection target; unset for IP/list/ipc. Agent create said "Resource not accessible by integration" but the PR appeared (same as #70993). Pre-Commit and both Lint jobs green.
  - lint-salt/lint-tests pre-commit hooks need Python 3.14 locally.
- NousResearch/hermes-agent: PICKED #162259 (hooks doctor smoke test ignores hook exit code). Claim: https://github.com/NousResearch/hermes-agent/issues/162259#issuecomment-7303580504 . Branch cestercian:fix/hooks-doctor-exit-code, head 56b18e7f (verified). Upstream create failed ("Resource not accessible by integration") and the PR did NOT appear. Compare: https://github.com/NousResearch/hermes-agent/compare/main...cestercian:fix/hooks-doctor-exit-code?expand=1
  - Rules: tests only via scripts/run_tests.sh, `scripts/hermes-python scripts/check --base upstream/main`, 1-2 behaviour tests red on base, new config/slash commands need docs. Open PRs #130003/#120410 already change doctor's process exit status (avoid overlap).
  - `gh pr list --head <branch>` on hermes matches other forks' same-named branches (#130003 by craig-ds); check author.

## Skipped
- salt #70996 (reporter has a patch, opening PR against 3006.x).
- rclone #10424 (already fixed by #10330).
- video.js #9867 (Beehtrix claimed), #9812 (P2 roadmap, lifecycle design).
- rails #60074 (RactorsTest under RACK=head, needs Ruby 4 + rack head and a design call on the eager_load=false test), #60066 (big PG adapter change).
- payload #20052 (four-part template issue), cline session-rebuild issues (bot-style batch), playwright (assignment required).
