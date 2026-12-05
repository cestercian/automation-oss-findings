# misc 2026-12-05 midday

## Picked (claimed, cloud agents launched on forks; agents try upstream PR, else parent opens with box gh)
- mermaid-js/mermaid #8985: v13 rejects two front-matter blocks at column 0 (v12 rendered packet/gitGraph/radar/pie). Claim https://github.com/mermaid-js/mermaid/issues/8985#issuecomment-7433833745
- vuetifyjs/vuetify #23456: close-on-back misses Back when an earlier router guard is async (popped reset timer races the guard timer). Claim https://github.com/vuetifyjs/vuetify/issues/23456#issuecomment-7433834327
- nrwl/nx #38211: @nx/angular:stories hardcodes @storybook/angular even with @storybook/angular-vite. Claim https://github.com/nrwl/nx/issues/38211#issuecomment-7433834980

## Already covered by someone else (skipped)
- puppeteer #15913 (#15914), #15892 (#15893); symfony #68657 (#68658), #68744 (#68754), #68730, #68668, #68663, #68647, #68686, #68712; n8n #46328 (#46329), #46333 (#46334); temporal #13405 (#13406), #13538, #13397, #13355, #13336; #13542 asks to revive closed #13093 (someone else's diff); nx #38186 (claimed by mia03ther), #38206, #38188, #38130; undici #6279 (merged #6287), #6275, #6273, #6271; dagster #34525, #34497, #34495, #34488; ollama #20181, #20169; mermaid #8986, #8966; rails #60066; aider #6070; continue #13531; cline #15970, #15961.

## Rules learned
- Cloud agent launch on upstream URLs fails ("repository is not accessible"); launch on the cestercian fork URL and have the agent add upstream.
- windmill still skip (CONTRIBUTING: no outside contributions, CLA).
