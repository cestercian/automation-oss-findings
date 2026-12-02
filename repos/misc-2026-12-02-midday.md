# misc 2026-12-02 midday

## Existing PRs
- No unanswered human change requests found. undici #6248 (mcollina) and rtk #4499 (KuSh) were already answered with pushes.
- Red CI not ours: mermaid #8549 (e2e-required gate needs the "run pr tests" label), continue #13418 (jetbrains-tests), rclone #10391 (linux_386 cache backend test, unrelated), omnigent #8312 infra flakes.
- 10:20 IST upkeep merges (black, rails, payload, temporal, anime) not redone. Nothing pushed to existing PRs this run.

## New picks
- rolldown/rolldown: PICKED #12035 (inlineConst pass 2 drops a side effect of the module declaring the inlined constant). Claim: https://github.com/rolldown/rolldown/issues/12035#issuecomment-7337725726 . PR #12049 (head d266a524, verified). Agent create got "Resource not accessible", PR opened from box gh. Rust fixture + fix in inclusion pass; cargo test -p rolldown --test integration inline_const passes.
- bigskysoftware/htmx: PICKED #4219 (hx-sse not restarted on visibility show). Claim: https://github.com/bigskysoftware/htmx/issues/4219#issuecomment-7337726220 . PR #4247 (base four-dev, head d55f5f55, verified), opened by the agent. npm test 1847 passed.
- honojs/hono: PICKED #5691 (Set-Cookie in the headers record argument replaces earlier cookies). Claim: https://github.com/honojs/hono/issues/5691#issuecomment-7337820456 . Branch fix/newresponse-headers-record-set-cookie, head 2a634d8d (verified). Agent create 403 and box gh CreatePullRequest denied (no PR). Compare: https://github.com/honojs/hono/compare/main...cestercian:hono:fix/newresponse-headers-record-set-cookie?expand=1 . No AI policy in CONTRIBUTING, no AGENTS.md, no CLA.

## Skipped / notes
- hermes-agent #162259 (our branch cestercian:fix/hooks-doctor-exit-code never became a PR): teknium1 opened #162587 for the same bug on Dec 1 evening. Drop our branch.
- symfony #68653 and #68644 already have PRs (#68661, #68660). litellm fresh bugs (#55463, #54968, #54967, #54907, #54893, #55581, #54848) all have PRs; #55499 is a design call, #54951 has #55038.
- undici #6184 has three PRs, #6187 has #6191; #6299 (h2 fetch spin) is native/nghttp2 level.
- rails #59792 has #59632. pm2 #6182 fixed on development in c21c1815.
- ollama fresh bugs are hardware/cache behaviour, not reproducible on the box.
- Lesson: hono and rolldown still have genuinely unclaimed bugs; big automation repos are saturated within hours.

## Next pick
- Next: pulumi #25822/#25823 (unbounded reads of remote template archive and CLI input files, needs-triage, check a maintainer wants it first). Backup: vite #24262 (config reload leaks previous config module), hono #5632 (needs a reproduction first).
