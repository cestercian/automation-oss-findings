# misc 2026-11-30 evening

## Existing PRs
- No new human reviews since 07:10Z. No cestercian PR merged or closed since the morning.
- reflex #8024: maintainer FarhanAliRaza pushed 2 commits to our branch (2b9a5297, fef24248, unsigned, his) moving the tests and editing the news fragment, and labeled it "on deck". Nothing to do.
- pulumi #25810: iwahbe assigned. Nothing to do.
- Red CI list unchanged from before (mattermost #39313 CLA, dagster #34359/#34469/#34341, mermaid #8609, rails #58954, etc.). None of them were updated today.

## New picks
- saltstack/salt: PICKED #70992 (3007.x `SaltEvent.fire_event_async` calls `self.pusher.publish(msg)` without awaiting it when an io_loop is set, so "coroutine 'PublishServer.publish' was never awaited" and the event is dropped). 3008.x already fixed this in ea5287d407 (the FD leak work), so the fix targets 3007.x. Claim: https://github.com/saltstack/salt/issues/70992#issuecomment-7282512320 . PR #70993 (base 3007.x, b16ee8ab verified). Lint/Pre-Commit green. The agent's gh create got "Resource not accessible by integration" but the PR appeared anyway (same as rclone).
  - Box testing: worktree from /workspace/salt (origin = upstream) plus /workspace/salt-3008/venv (py3.13) works for unit tests: `pytest -p no:system-statistics tests/pytests/unit/utils/event/`. Async tests use the `io_loop` fixture, no marker needed.
- partiql/partiql-lang-kotlin: PICKED #1992 (CAST AS ARRAY INTERNAL_ERROR, filed by maintainer XuechunHHH). RexConverter had no DataType.ARRAY case; parser threw PartiQLParserException for ARRAY<T>/STRUCT<...> in CAST/IS, and `parse()` wraps any non-PRuntimeException as INTERNAL_ERROR. Fix: ARRAY -> PType.array(); the parser now reports FEATURE_NOT_SUPPORTED (SYNTAX) through the listener. Claim: https://github.com/partiql/partiql-lang-kotlin/issues/1992#issuecomment-7282634275 .
  - SYMBOL and SEXP are parsed but still hit the RexConverter fallback (no PType). Mentioned in the PR as a possible follow-up.
  - Box: /workspace/merge-partiql-1976 has someone's uncommitted changes, so use `git worktree add` from it. The submodule clone needs ssh (fails), but the parser/eval/planner tests do not need it. The full parser+eval+planner+ktlint run takes about 10 min.
  - All 4 of our earlier partiql PRs (#1976-#1979) are merged.

## Skipped / swarmed (all have PRs or claims)
- salt #70953 (PR #70955), anime #1209 (PR #1210 Sophran-fbj), webdriverio #16415/#16416 (PRs open, and the repo is 9.9k stars), dagster #34405 (PR #34406), vuetify #23429 (PR #23440), undici #5999 (mcollina PRs).
- htmx: we already have 6 open PRs, so no new one. #4219 and #4180 are free.
- rclone #10467: the fix belongs in rclone/Proton-API-Bridge, not rclone.
- aider #6044: the traceback is from non-aider files (bot-style report).
- dagster #34488: intermittent DA race with no repro, too big.
- rtk #5364 is the OpenCode plugin (avoided). #5259 is a design-level security change.
- temporal sdk-typescript #2668: packaging/peer-deps design, needs maintainer input.
- n8n issues are team-assigned/in-linear.

## Results
- salt #70993 (Fixes #70992), base 3007.x, b16ee8ab (verified). Lint/Pre-Commit/16 checks green, rest pending at last check.
- partiql #2027 (Fixes #1992), base main, 79faa3ac (verified). Agent create said "Resource not accessible by integration" but the PR appeared. No checks yet; fork CI waits on maintainer approval.
