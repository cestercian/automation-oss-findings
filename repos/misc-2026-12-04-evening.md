# misc 2026-12-04 evening

## Picked (claimed, cloud agents launched, push-only; parent opens PRs with box gh)
- bigskysoftware/htmx #4248: hx-preload reused promise ignores abort, so hx-sync replace lets the stale preload swap in.
- payloadcms/payload #20217: admin.disabled { field: true } also drops the list column (fieldIsHiddenOrDisabled used at column sites).
- PrefectHQ/prefect #24212: persist_result=True write failure still ends the task Completed. Forked PrefectHQ/prefect to cestercian/prefect.

## Already covered by someone else (skipped)
- undici #6328 (#6329), #6309 (#6312); rails #60112 (#60113), #60074 (#60101); puppeteer #15925 (#15926); prefect #24189 (#24191, #24192), #24187 (#24188), #24154 (#24155, #24156), #24205 (#24206); ollama #20121 (#20122), #20065 (#20069); payload #20122 (#20130, #20131), #20156 (#20157).

## Rules learned
- PrefectHQ/prefect: AI tools allowed (docs/contribute/dev-contribute.mdx) but contributor is responsible; issue first, for complex issues wait for maintainer OK on approach; maintainers may close low-effort or likely AI-generated PRs. Keep PRs focused, explain tradeoffs, behavior tests.
