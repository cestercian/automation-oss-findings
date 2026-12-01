# misc 2026-12-01 evening

## Existing PRs
- prisma #31199 MERGED (2026-12-01 ~1:29 PM IST).
- salt #70998 (ws Host header): no reviews yet, all checks green (89 success, 8 skipped).
- rtk #4499: KuSh's Nov 28 change request already answered Nov 29; waiting on him.
- No new unanswered human reviews found since midday; notifications quiet apart from prisma merge.

## New picks
- saltstack/salt: PICKED #70990 (postgres_database.present owner_recurse=True: owner_to writes str to a binary NamedTemporaryFile, so TypeError on Python 3; the same function also uses p.proisagg, removed in PG 11, and alters system schemas). Base 3008.x. Claim: https://github.com/saltstack/salt/issues/70990#issuecomment-7315394512 . Agent bc-cdc571df (grok-4.7 high). PR #71001 (base 3008.x, head 2ecbb32b, verified): text-mode temp file, prokind in ('f','w') / 'a' / separate `alter procedure` for 'p' on PG >= 11 (first version used prokind <> 'a', which also picks procedures and aborts the script), system schemas skipped. 124 unit tests pass; real repro on PG 16 in the agent VM. Agent create said 'Resource not accessible by integration' but the PR appeared; body replaced from the box.
- partiql/partiql-lang-kotlin: PICKED #2021 (SqlDialect unary minus over a negative literal prints `--`, a SQL comment; injection downstream via scribe). Claim: https://github.com/partiql/partiql-lang-kotlin/issues/2021#issuecomment-7315788804 . Agent bc-2433f9cc (composer-2.5). PR #2033 (head 8638055e, verified): SqlDialect + CLI PrettyPrinter parenthesize a negative numeric literal under unary minus (-(-1)), matching -(-NULL). Agent also opened fork PR cestercian/partiql-lang-kotlin#1 (closed from box); upstream PR appeared despite the 403, body replaced to drop the Cursor footer.

## Skipped / new rules
- python/mypy: CONTRIBUTING "LLM-assisted contributions" says PRs from new contributors that are mostly LLM-generated get closed. SKIP.
- psf/requests: GitHub only lets collaborators open PRs (per #7653 comments). SKIP.
- gradio-app/gradio: CONTRIBUTING says outside PRs are paused (maintainers point their own agents at issues). SKIP.
- atuinsh/atuin: AGENTS.md requires an AI disclosure line on PRs. SKIP.
- grafana/loki: agent PRs must append a robot marker to the title (AI disclosure). SKIP.
- quarkusio/quarkus: AI_POLICY.md bans agents opening PRs without human authorship. SKIP for agent runs.
- zellij-org/zellij: CONTRIBUTING asks not to use LLMs for issue/PR descriptions. Risky, not picked.
- hatchet-dev/hatchet and triggerdotdev/trigger.dev: vouch required before PRs (trigger auto-closes).
- semantic-release: code moved to semantic-release/core; #4372/#4373/#4375 already have PRs there (#73-#75).
- twbs/bootstrap v6 issues #43500-#43516 all have PRs by lazerg within hours.
- pulumi #25745/#25705/#25876/#25600/#25847 all have open PRs (not linked, search by number). #25788 is C#/Java codegen, which lives in pulumi-dotnet / pulumi-java, not pulumi/pulumi.
- podman #30406 has PR #30407. tokio #8851 has #8852. anime #1209 has #1210. salt #70981/#70982 have reporter PRs #70987/#70986. dagster #34405 has #34406. mermaid #8701 has #8702, #8948 has #8947.
- rclone #10474: reporter has the gofakes3 fix PR (rclone/gofakes3#26), only a dep bump left.
- payload #20058: reporter has a local fix; we already have 3 open payload PRs.
- litellm #55486/#55476 claimed. n8n fresh bugs are in-linear/team-assigned. celery #11194 and kombu #2901: reporters have patches.
- Lesson: `-linked:pr` misses most PRs; always also `gh pr list --search <issue number>`.
- keycloak/keycloak: AGENTS.md requires a one-sentence AI-agent disclosure in PRs. SKIP.
- backstage/backstage: CONTRIBUTING asks to mark largely AI-generated PRs. SKIP.
