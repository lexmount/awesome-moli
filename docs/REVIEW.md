# Source review log

The initial review covered **55 named repositories** from the supplied research, including 52 main-list entries and three backlog additions. Later reviews covered three suggested forks and downstream projects, then the e2e testing framework. The complete dataset behind the original 185 historical records was unavailable.

On 2026-11-19 the seven editions listed **52 projects** across seven categories. The review covered **59 repositories**, with seven held for further evidence.

The 2026-11-23 addition of sessfork brought the directory to **53 projects** and **60 repositories reviewed**. [sessfork review snapshot](../data/review-2026-11-23-sessfork.json)

The 2026-12-08 addition of Browser4 brought the directory to **54 projects** and **61 repositories reviewed**. [Browser4 review snapshot](../data/review-2026-12-08-browser4.json)

The 2026-12-09 update brings the directory to **61 projects** across eight categories, with **68 unique repositories reviewed**. [December ecosystem review snapshot](../data/review-2026-12-09-ecosystem.json)

The four new documentation entries demonstrate repeatable Moli workflows published by the projects. The MCP servers category follows PR #12 and contains the existing sessfork entry. [MCP category proposal](https://github.com/lexmount/awesome-moli/pull/12)

## Method

- Retrieved repository metadata to resolve names, stable repository IDs, and default branches.
- Used GitHub code search to locate Moli references. Empty or rate-limited searches were followed by file-tree inspection and targeted source or documentation reads.
- Read sources at a fixed commit and recorded repository IDs, paths, blob SHAs, and retrieval times. [Initial 55 repositories](../data/review-2026-11-19.json) · [Three forks and downstream projects](../data/review-2026-11-19-additions.json) · [e2e framework adapter](../data/review-2026-11-19-e2e.json)
- Kept optional backends, packaging, prototypes, and development tests distinct. No stars, forks, downloads, or author-reported performance claims are used to rank entries.
- Performed a static review. No third-party project was installed or executed; CI, benchmarks, production deployments, active users, and payments were not independently verified.

The commit timestamp is not an adoption date. A repository returning 404 may have been renamed, made private, removed, or become inaccessible to the reader. Cached search pages cannot establish its current state.

## Included projects

The table follows the current README categories and links to the exact revisions reviewed. The dated snapshots retain the categories used at the time of each review.

| Project | README section | Primary source |
| --- | --- | --- |
| [Spxg/limo](https://github.com/Spxg/limo) | Forks and derivatives | [Terminal Web APIs and DOM example](https://github.com/Spxg/limo/blob/73519b9ab71904c670917a93fcd54e756c69c570/README.md#L1-L42) |
| [Stravia-AI/moli-stealth](https://github.com/Stravia-AI/moli-stealth) | Forks and derivatives | [Network transport](https://github.com/Stravia-AI/moli-stealth/blob/65b76086fe98b890bbd4755899698c71bdcef1d7/README.md#L137-L144) · [Fetch dependency](https://github.com/Stravia-AI/moli-stealth/blob/65b76086fe98b890bbd4755899698c71bdcef1d7/moli-fetch/Cargo.toml#L21) |
| [WSAdam/pilot](https://github.com/WSAdam/pilot) | Forks and derivatives | [Fork history](https://github.com/WSAdam/pilot/blob/6db71df64b45f7652dc4e999aa900dd8b74ba719/FORK.md#L1-L12) · [Playwright and window guide](https://github.com/WSAdam/pilot/blob/6db71df64b45f7652dc4e999aa900dd8b74ba719/pilot/README.md) |
| [codeceptjs/CodeceptJS](https://github.com/codeceptjs/CodeceptJS) | Testing and QA tools | [docs/helpers/Moli.md](https://github.com/codeceptjs/CodeceptJS/blob/402fbb9d4bd4c033f8bf6642bc0362261706c356/docs/helpers/Moli.md) |
| [e2e-inc/e2e](https://github.com/e2e-inc/e2e) | Testing and QA tools | [Moli provider](https://github.com/e2e-inc/e2e/blob/402a6157ce4b61c6f4d173b0c1c4f6361bea0634/packages/moli/src/provider.ts#L22-L50) · [Merged PR #1843](https://github.com/e2e-inc/e2e/pull/1843) |
| [kmjtechno/kmj-codebridge](https://github.com/kmjtechno/kmj-codebridge) | Testing and QA tools | [scripts/browser-moli-fast.mjs](https://github.com/kmjtechno/kmj-codebridge/blob/d5c06c2028f90ec14734cef712fe86c6db298e66/scripts/browser-moli-fast.mjs) |
| [fastslack/mtw-e2e-runner](https://github.com/fastslack/mtw-e2e-runner) | Testing and QA tools | [Moli driver requirements](https://github.com/fastslack/mtw-e2e-runner/blob/00fb3f2277992b66ad4996588e604e8ce5a4f242/README.md?plain=1#L815-L825) · [v1.6.0 release](https://github.com/fastslack/mtw-e2e-runner/releases/tag/v1.6.0) |
| [getgauge/taiko](https://github.com/getgauge/taiko) | Testing and QA tools | [Experimental Moli walkthrough](https://github.com/getgauge/taiko/blob/6be073c3ac85ebcc8f146b4e6902e4bbb15465ac/packages/docs/src/content/docs/experimental-features.md?plain=1#L23-L68) · [Merged documentation PR](https://github.com/getgauge/taiko/pull/2836) |
| [rehantheorylab-pixel/browser-bridge-for-muse](https://github.com/rehantheorylab-pixel/browser-bridge-for-muse) | Browser automation and workflows | [core/backends/moli_backend.py](https://github.com/rehantheorylab-pixel/browser-bridge-for-muse/blob/aeb5a3bddc8fd0fbba01930e451a7ef6044d00c5/core/backends/moli_backend.py) |
| [ironpark/toolz](https://github.com/ironpark/toolz) | Browser automation and workflows | [cli/chatctl/README.md](https://github.com/ironpark/toolz/blob/ce825adf74e2b078b2eff4394deb97c70d341aef/cli/chatctl/README.md) |
| [leeguooooo/chrome-use](https://github.com/leeguooooo/chrome-use) | Browser automation and workflows | [Moli connection example](https://github.com/leeguooooo/chrome-use/blob/21ade9532e55a17c1b2cf9ab80305b77c1c435ae/README.md?plain=1#L326) · [v1.5.297 release](https://github.com/leeguooooo/chrome-use/releases/tag/v1.5.297) |
| [DevAnimecx/deltabrowser](https://github.com/DevAnimecx/deltabrowser) | Browser automation and workflows | [README.md](https://github.com/DevAnimecx/deltabrowser/blob/ecd9780fcf89012314bc1102763179c270024256/README.md) |
| [27painter/dsh-moli](https://github.com/27painter/dsh-moli) | Browser automation and workflows | [README.md](https://github.com/27painter/dsh-moli/blob/56a28721fc2977f450d3ada9f03acad50e9b97d4/README.md) |
| [huginn/huginn](https://github.com/huginn/huginn) | Browser automation and workflows | [Timetable walkthrough revision](https://github.com/huginn/huginn/wiki/Browser-Emulation-using-Moli/1b05c20dc352ec4ecfd3a25829777fe9a3081cd1) · [Wiki guide index](https://github.com/huginn/huginn/wiki#using-huginn) |
| [mcaupybugs/claude-job-apply-skill-moli](https://github.com/mcaupybugs/claude-job-apply-skill-moli) | Browser automation and workflows | [README.md](https://github.com/mcaupybugs/claude-job-apply-skill-moli/blob/4b04e9e4b8a2b912a6a1a6c2594c2c6edb2b9e0f/README.md) |
| [andrey-usa/navigera](https://github.com/andrey-usa/navigera) | Browser automation and workflows | [Real-time layout](https://github.com/andrey-usa/navigera/blob/47f850c9cb0ce425baff3af1c71acc16b1885579/CHANGELOG.md?plain=1#L224-L230) · [Experimental engine option](https://github.com/andrey-usa/navigera/blob/v0.19.0/CHANGELOG.md?plain=1#L435-L442) |
| [hardkoded/puppeteer-sharp](https://github.com/hardkoded/puppeteer-sharp) | Browser automation and workflows | [C# connection tutorial](https://github.com/hardkoded/puppeteer-sharp/blob/8699e9922d343c8d7bd3ddb6889ef72297b1d201/docfx_project/docs/ConnectToMoli.md?plain=1#L1-L29) · [Merged documentation PR](https://github.com/hardkoded/puppeteer-sharp/pull/3909) |
| [wasabihu/sessfork](https://github.com/wasabihu/sessfork) | MCP servers | [v0.6.1 MCP transports](https://github.com/wasabihu/sessfork/blob/87e5580b6af7828fa41d2bb9af697e1c96a3e7fb/rust/sessfork-mcp/README.md#L1-L5) · [Optional Moli backend](https://github.com/wasabihu/sessfork/blob/3958ccec05a9e67bedd27ab7a40f0ff9e31096ba/README.md#L180) |
| [tbdavid2019/888-url2md](https://github.com/tbdavid2019/888-url2md) | Web rendering and extraction | [Docker defaults and Chrome fallback](https://github.com/tbdavid2019/888-url2md/blob/e252e16fb6fc1290b571d2e3358a1891f9d1c622/README.md?plain=1#L172-L181) · [Author feedback](https://github.com/tbdavid2019/888-url2md/issues/4#issuecomment-7435418080) |
| [A3S-Lab/Search](https://github.com/A3S-Lab/Search) | Web rendering and extraction | [src/moli.rs](https://github.com/A3S-Lab/Search/blob/e09b62b9e918875315c3cd3c7e14b5a9f9180367/src/moli.rs) |
| [YuniqueUnic/brains](https://github.com/YuniqueUnic/brains) | Web rendering and extraction | [crates/client/src/url_import.rs](https://github.com/YuniqueUnic/brains/blob/84eb0cf863dd1947913034614596b24f5f34268e/crates/client/src/url_import.rs) |
| [platonai/Browser4](https://github.com/platonai/Browser4) | Web rendering and extraction | [Moli browser support](https://github.com/platonai/Browser4/blob/b79d436b5bce2d7cdcbe2d86d5e6381179de1946/docs/browser-kernel-support.md?plain=1#L83-L103) · [v4.17.5 retest](https://github.com/platonai/Browser4/issues/664#issuecomment-7539098768) |
| [7onez/cti-expert](https://github.com/7onez/cti-expert) | Web rendering and extraction | [intel_engine/WebPivot/tools/wp_moli.py](https://github.com/7onez/cti-expert/blob/407b444b899c4bf54cb38e4b85fe42821c7f157d/intel_engine/WebPivot/tools/wp_moli.py) |
| [u4399com-beep/heis](https://github.com/u4399com-beep/heis) | Web rendering and extraction | [go-backend/services/moli-bridge/main.go](https://github.com/u4399com-beep/heis/blob/cf6e46b0f575dc979ac07bd5740230cacead0346/go-backend/services/moli-bridge/main.go) |
| [Sucotasch/hermes-dev](https://github.com/Sucotasch/hermes-dev) | Web rendering and extraction | [webtools_bridge.py](https://github.com/Sucotasch/hermes-dev/blob/19b7c4323d1ce2ad1e6652d60283a86cd8f1d666/webtools_bridge.py) |
| [bysages/lens](https://github.com/bysages/lens) | Web rendering and extraction | [README.md](https://github.com/bysages/lens/blob/0ac9760c188575c8d156881745cac537e339b5a4/README.md) |
| [MistLoom/ModalPrism](https://github.com/MistLoom/ModalPrism) | Web rendering and extraction | [apps/modalprism-collector/subsystems/accessors-builtin/src/browser.rs](https://github.com/MistLoom/ModalPrism/blob/cfd53efca298db1bc9ab002b53aa8a1c1f832421/apps/modalprism-collector/subsystems/accessors-builtin/src/browser.rs) |
| [assistifyai405/moli-webonderzoek](https://github.com/assistifyai405/moli-webonderzoek) | Web rendering and extraction | [README.md](https://github.com/assistifyai405/moli-webonderzoek/blob/d7a218c60bc298a08f167198d6ffa3df09483ae5/README.md) |
| [7a6163/molisnap](https://github.com/7a6163/molisnap) | Web rendering and extraction | [src/render.rs](https://github.com/7a6163/molisnap/blob/6c2c305038adf283da2efdce360d9b25ec762866/src/render.rs) |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Web rendering and extraction | [crates/pagesift-cdp/src/engine.rs](https://github.com/YOLOW92/pagesift/blob/6aebf81523233b6ccc402546f0669ca1719d11d9/crates/pagesift-cdp/src/engine.rs) |
| [AllanSantos-DV/smart-tool-dist](https://github.com/AllanSantos-DV/smart-tool-dist) | Web rendering and extraction | [smart_tool_daemon.py](https://github.com/AllanSantos-DV/smart-tool-dist/blob/04f1ca4e8e0c07048aad2c43f31d218df4c1accf/smart_tool_daemon.py) |
| [jettapindika/stvdy](https://github.com/jettapindika/stvdy) | Web rendering and extraction | [crates/server/src/integrations/fetch.rs](https://github.com/jettapindika/stvdy/blob/4692865b0e4d21bdada2c6270715290c6c49d52a/crates/server/src/integrations/fetch.rs) |
| [easylearnfromtw/vanilla](https://github.com/easylearnfromtw/vanilla) | Web rendering and extraction | [services/weiguo/moli_engine.py](https://github.com/easylearnfromtw/vanilla/blob/d344aa51a664ab685892493794f921d99f97970e/services/weiguo/moli_engine.py) |
| [A3S-Lab/Code](https://github.com/A3S-Lab/Code) | Agent frameworks and workspaces | [core/src/moli_runtime.rs](https://github.com/A3S-Lab/Code/blob/cfaa22e8f1fca7ad1bfe132ac97ce7be930071f2/core/src/moli_runtime.rs) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | Agent frameworks and workspaces | [Moli guide](https://github.com/BlueTeam-OU/agent-fabric/blob/8264ac7b2e9ccaceb6e341010986a670fb554a40/docs/moli.md?plain=1#L3-L28) · [Author feedback](https://github.com/BlueTeam-OU/agent-fabric/issues/558#issuecomment-6816198005) |
| [adelvillar1/agnostic-router-kit](https://github.com/adelvillar1/agnostic-router-kit) | Agent frameworks and workspaces | [docs/features/browsing.md](https://github.com/adelvillar1/agnostic-router-kit/blob/7fd0aace60231a290a471e89d5b2e4d19afd9eca/docs/features/browsing.md) |
| [JayCRL/AION](https://github.com/JayCRL/AION) | Agent frameworks and workspaces | [crates/aion-services/src/tool/web.rs](https://github.com/JayCRL/AION/blob/6256b74992964f398c5fa946a5db442a13ab4e2f/crates/aion-services/src/tool/web.rs) |
| [arrow1031-dev/dsh-qq-bot](https://github.com/arrow1031-dev/dsh-qq-bot) | Agent frameworks and workspaces | [lib/tools/moli.js](https://github.com/arrow1031-dev/dsh-qq-bot/blob/3cf89268312a084160a2fb314c674a220b43ba29/lib/tools/moli.js) |
| [yeomyeonggeori/internkim](https://github.com/yeomyeonggeori/internkim) | Agent frameworks and workspaces | [internal/browser/runtime.go](https://github.com/yeomyeonggeori/internkim/blob/82bccd8ea7e995317f221029396b1b5d61880800/internal/browser/runtime.go) |
| [Andrea17982/Lumen](https://github.com/Andrea17982/Lumen) | Agent frameworks and workspaces | [docs/moli.md](https://github.com/Andrea17982/Lumen/blob/e940abe724ecdc7e61467cb926c2f2ec1da3d1f1/docs/moli.md) |
| [millianlmx/mem0-omp](https://github.com/millianlmx/mem0-omp) | Agent frameworks and workspaces | [Portainer browser services](https://github.com/millianlmx/mem0-omp/blob/a0c1f92e5336b77497e5a93cd5aa35fc2941c363/omp-harness/README.md?plain=1#L253-L269) · [Author feedback](https://github.com/millianlmx/mem0-omp/issues/457#issuecomment-6902406363) |
| [imxood/qianxun](https://github.com/imxood/qianxun) | Agent frameworks and workspaces | [src-tauri/src/tools/moli.rs](https://github.com/imxood/qianxun/blob/61b7158c6b63576df1ac58f4f72c66a91602522f/src-tauri/src/tools/moli.rs) |
| [arcwright42/Relay](https://github.com/arcwright42/Relay) | Agent frameworks and workspaces | [crates/relay-runtime/src/webfetch.rs](https://github.com/arcwright42/Relay/blob/62fd54ad3af8bde025d6e24e7b9733c439cc3cb8/crates/relay-runtime/src/webfetch.rs) |
| [webcoyote/sandvault](https://github.com/webcoyote/sandvault) | Agent frameworks and workspaces | [Browser options in sv2](https://github.com/webcoyote/sandvault/blob/823a1ed68814d1a3d5bbd01caff2486481e69553/README-SV2.md?plain=1#L371-L410) · [v1.44.0 release](https://github.com/webcoyote/sandvault/releases/tag/v1.44.0) |
| [yogasw/wick](https://github.com/yogasw/wick) | Agent frameworks and workspaces | [plugins/connector/playwright_browser/moli.go](https://github.com/yogasw/wick/blob/b8738a7331c9c2d9b6fca3ae32a72dba373f8949/plugins/connector/playwright_browser/moli.go) |
| [skingko/1panel_app](https://github.com/skingko/1panel_app) | Packaging and deployment | [apps/x-moli/README.md](https://github.com/skingko/1panel_app/blob/136be7b158e50a884334835770ce8a445761270e/apps/x-moli/README.md) |
| [A3S-Lab/CLI](https://github.com/A3S-Lab/CLI) | Packaging and deployment | [README.md](https://github.com/A3S-Lab/CLI/blob/d9287345624a2e71e6614268bec1563ac65a9a28/README.md) |
| [hoishing/homebrew-moli](https://github.com/hoishing/homebrew-moli) | Packaging and deployment | [README.md](https://github.com/hoishing/homebrew-moli/blob/282b619f499adee0efba4f9c02b2d2d70a4de1f5/README.md) |
| [mytecor/lattice](https://github.com/mytecor/lattice) | Packaging and deployment | [profiles/moli/README.md](https://github.com/mytecor/lattice/blob/d201e63693794feacffb497c090ac4725ae66abc/profiles/moli/README.md) |
| [sidalit/moli-snap](https://github.com/sidalit/moli-snap) | Packaging and deployment | [Packaging and bundled fonts](https://github.com/sidalit/moli-snap/blob/e370890d0bf7a96e25e94f73cc85460ae646422c/README.md?plain=1#L13-L53) · [Author feedback](https://github.com/sidalit/moli-snap/issues/9#issuecomment-6811061168) |
| [orbsh/nixos](https://github.com/orbsh/nixos) | Packaging and deployment | [modules/system/units/moli.nix](https://github.com/orbsh/nixos/blob/4d507d573270264ea35388eb0394646fc343af7c/modules/system/units/moli.nix) |
| [two-workspaces/moli](https://github.com/two-workspaces/moli) | Packaging and deployment | [README.md](https://github.com/two-workspaces/moli/blob/31839d12461a2d8403b81ff0d3bad75bf3f35019/README.md) |
| [pkmdev-sec/aveli](https://github.com/pkmdev-sec/aveli) | Development examples and evaluations | [aveli/moli.py](https://github.com/pkmdev-sec/aveli/blob/8c59e1d516cd7e0a42b332c105596fe189fd4e27/aveli/moli.py) |
| [chenxinma/govio-map](https://github.com/chenxinma/govio-map) | Development examples and evaluations | [docs/tasks/X11-settings-provider-name-input/smoke-browser-cdp.mjs](https://github.com/chenxinma/govio-map/blob/112df85b80b091be7faf867009691f7519833656/docs/tasks/X11-settings-provider-name-input/smoke-browser-cdp.mjs) |
| [juanpimg/hydradownloader](https://github.com/juanpimg/hydradownloader) | Development examples and evaluations | [scripts/verify-responsive-moli.mjs](https://github.com/juanpimg/hydradownloader/blob/6d369c6c0c7aa755c17fcda55f2847684e09c4c6/scripts/verify-responsive-moli.mjs) |
| [yepbro/laravel-domains](https://github.com/yepbro/laravel-domains) | Development examples and evaluations | [docs/questions/moli-render-engine.md](https://github.com/yepbro/laravel-domains/blob/63f46edf7c62ed2ace6304a4fa0e81272e13f1b0/docs/questions/moli-render-engine.md) |
| [yablokolabs/llama.rs](https://github.com/yablokolabs/llama.rs) | Development examples and evaluations | [scripts/browser_test.sh](https://github.com/yablokolabs/llama.rs/blob/d01d378b7003619c7c19ae712b337b27722f6bf3/scripts/browser_test.sh) |
| [0bifthenelse/master-maps](https://github.com/0bifthenelse/master-maps) | Development examples and evaluations | [scripts/moli/run-e2e.ts](https://github.com/0bifthenelse/master-maps/blob/a955c5eef0f36f48c0b16e79939a5eb2354e4712/scripts/moli/run-e2e.ts) |
| [A3S-Lab/Molifasi](https://github.com/A3S-Lab/Molifasi) | Development examples and evaluations | [README.md](https://github.com/A3S-Lab/Molifasi/blob/eac3ab32b310047fa89b44aedbac476cf004446e/README.md) |
| [yablokolabs/scopepay-ai](https://github.com/yablokolabs/scopepay-ai) | Development examples and evaluations | [docs/proof/hosted-approve.mjs](https://github.com/yablokolabs/scopepay-ai/blob/2daf1d45791f9a11b3a80275bd8d6ff7689de475/docs/proof/hosted-approve.mjs) |
| [naibarn/SmartSpecPro](https://github.com/naibarn/SmartSpecPro) | Development examples and evaluations | [apps/runner-app/src/moli_acceptance.rs](https://github.com/naibarn/SmartSpecPro/blob/ef8ddf3c2d3f05dfde5d38bb5bbb8a8571289e80/apps/runner-app/src/moli_acceptance.rs) |

The e2e maintainers merged the Moli adapter contributed by `ldm0` on 2026-11-17. The public npm registry returned 404 for `@e2e-dev/moli` on the review date. [Upstream PR](https://github.com/e2e-inc/e2e/pull/1843) · [Registry check](../data/review-2026-11-19-e2e.json)

The reported Browser4 v4.17.5 retest confirmed that a fresh backend collected two pages sequentially with Moli. After a Chrome session on the same backend, Chrome handled the subsequent batch that requested Moli. [Browser4 retest](https://github.com/platonai/Browser4/issues/664#issuecomment-7539098768)

## Held out of the README

| Repository | Review result |
| --- | --- |
| [Boom-Vitt/nose-erp](https://github.com/Boom-Vitt/nose-erp) | GitHub repository metadata returned 404; the public page also returned 404. Historical ERP integration could not be revalidated. |
| [EarlySalty/Deadlock-Twitch-Bot](https://github.com/EarlySalty/Deadlock-Twitch-Bot) | GitHub repository metadata returned 404. A cached public page was available, but current default-branch evidence could not be recovered. |
| [transparentCode/flipperAgent](https://github.com/transparentCode/flipperAgent) | GitHub repository metadata and the public page returned 404. The historical integration could not be revalidated. |
| [hamdansumedang/umroh-hpp-mvp](https://github.com/hamdansumedang/umroh-hpp-mvp) | Repository metadata and the full file tree were retrieved. Code search did not locate Moli, no Moli-named path was found, and .hermes.md did not mention it. The supplied integration claim remains unverified; this is not proof of absence. |
| [javedhamzabwn/muse-browser-automation](https://github.com/javedhamzabwn/muse-browser-automation) | GitHub repository metadata and the public page returned 404. No identity or deduplication with another Muse bridge is assumed. |
| [lyp88997/dsh-moli-browser](https://github.com/lyp88997/dsh-moli-browser) | GitHub repository metadata returned 404. A cached public page was available, but current default-branch evidence could not be recovered. |
| [ncdevshiv/NC-DSH](https://github.com/ncdevshiv/NC-DSH) | TOOLS-AUDIT.md mentions Moli providers, but the referenced packages/browser/browser-moli/src/index.ts and packages/web/web-fetch-moli/src/index.ts returned 404 and were absent from the captured default-branch tree. No current adapter was recovered; retained as a historical mention. [Audit document](https://github.com/ncdevshiv/NC-DSH/blob/3e779e64614e4f9f67b6727d2494e00d7fd93c25/TOOLS-AUDIT.md). |

## Changes from the historical classifications

- **Moli Web Research**, **chatctl in toolz**, and **A3S Search** have concrete Moli tooling or adapter evidence. Their earlier mention-only descriptions are not carried into the README.
- **Browser Bridge for Muse** is the canonical repository name returned for `rehantheorylab-pixel/muse-browser-automation`. The inaccessible `javedhamzabwn` repository is not assumed to be the same project.
- **Qianxun** is described narrowly as executable discovery and version checking, which is what the inspected module demonstrates.
- **SmartSpecPro** has a test-only Moli launcher excluded from default builds. It belongs with development examples.
- **laravel-domains** has a newer evaluation history covering subsequent versions and retests. The historical 1.1.23 report does not describe the current state of all Moli versions.
- **Aveli**, **govio-map**, **Hydra Downloader**, **llama.rs**, **Master Maps**, **Molifasi**, and **ScopePay AI** are listed as experimental or development examples, not evidence of production adoption.
- **Lumen** now has a dedicated browser integration document. Its inclusion describes the bundled tools, without inferring deployment scale or payment.

## Other unresolved names

**PapersFlow** and **ELITEA** were mentioned without concrete repository paths or original integration URLs. Public lookup did not recover an unambiguous Moli integration for this review. They remain leads for a future evidence-backed addition; failure to locate them is not evidence that no integration exists.

## Maintaining the list

Use the [contribution guidelines](../CONTRIBUTING.md). Keep future review snapshots as separate dated files. Updating a description or recovering a historical repository does not establish when adoption began.
