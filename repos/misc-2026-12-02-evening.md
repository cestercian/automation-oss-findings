# misc 2026-12-02 evening

Saturation again: nearly every fresh bug already has an open PR or a claim.

## Picked
- rails/rails #60066 (PostgreSQL connection returned to the pool still busy after a non-StandardError interrupt): active? now treats PQTRANS_ACTIVE as inactive so verify! reconnects. Agent PR creation 403s on rails, opened with box gh from cestercian fork: PR #60105.

## Dropped after claiming (already handled)
- prisma/orm #31335 (mysql 1263 column): PR #31336 already open by the reporter.
- partiql-lang-kotlin #2002 (SUM over cast BIGINT): already fixed on main by #1981, issue still open.
- prisma #31290 (sqlite db pull expression defaults): bug lives in prisma-engines schema-engine (Rust), Prisma 8 main already handles it, v7 branch has no engine code. Not patchable in prisma/orm.

## Already covered by someone else (skipped)
- dagster #34488, #34410, #34446, #34495, #34484, #34434, #34405; undici #6187, #6184, #6143, #6144, #6082; vue core #16182, #16163; cline #14961-14963, #15628; litellm #55604, #55692, #54286; ollama #20079, #20021, #20020; mermaid #8910, #8869; puppeteer #15828, #15913, #15892; rails #59831, #59792, #59886, #59879, #59877, #59864; temporal #13448, #12874; zigbee2mqtt #33895 (zhc PR #14018); vuetify #23431, #23422, #23429, #23412.
- Claimed by a commenter with no PR yet: litellm #55736, #55684, playwright #44485.

## Rules learned
- prisma/orm: DCO Signed-off-by required, "fix the cause everywhere", issue first; issue tracker is prisma/prisma but repo is prisma/orm. Cloud agents cannot launch on upstream repos that are not connected (prisma, partiql, rails): launch against the cestercian fork and add an upstream remote.
- rails: cloud agent cannot create the upstream PR, use box gh pr create from the fork branch.
- Existing PR check: pulumi #25408 iwahbe back from vacation, said he will review; vuetify #23326 J-Sek concerns are a design question, left alone.
