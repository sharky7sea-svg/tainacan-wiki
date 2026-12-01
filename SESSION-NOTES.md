# Session Notes — Tainacan Wiki Japanese Edition

## Current checkpoint
- Batch 12 fix3 is deployed and verified. Batches 13 through 16 are complete: 23 translated pages (22 complete developer articles and one upstream placeholder), dedicated navigation, entry links and a source manifest. This checkpoint is included in the cumulative Batches 13–16 commit requested by the user on 2026-12-01; use Git history and origin/japanese-translation for its final commit identity. No Xserver upload has been performed for these batches.
- Working directory: `C:\GitHub\tainacan-wiki`; branch: `japanese-translation`.
- Commit `072d5270f93a41a443ee2c1babcc408ce67b066d` was committed and pushed to `origin/japanese-translation` on 2026-11-30. No agent upload was performed.
- This note was previously excluded by `.git/info/exclude`; on 2026-11-29 the user explicitly requested that the accumulated record be committed and pushed, and it is now tracked.

## Fix3 and deployed verification (2026-11-30 to 2026-12-01)
- Fix3 restored Docsify's standard Markdown renderer with `marked.setOptions({ renderer: renderer });`, resolved footer asset URLs against the Wiki base, and included h1 in the TOC plugin's heading selection.
- Output prepared on 2026-11-30: `C:\GitHub\tainacan-wiki-deploy-patch12-fix3\index.html`. Detailed local verification: `.temp/patch12-fix3/verification-report.txt` (ignored by Git).
- On 2026-12-01, a no-cache HTTP GET of `https://tainacan-test.kudocopy.com/` returned 200 and 31,729 bytes. The response bytes and local `index.html` shared SHA-256 `1B9564ACEEBFD6011A78A720A14A71C7E2E16E93DE2FF578057FA1F269200F44`.
- Live Chrome: opened `/#/ja/`, checked the rendered Japanese Wiki link, and clicked the button. The URL remained `/#/ja/README?id=tainacan-wiki`; Japanese body content and sidebar loaded.
- Clicked the sidebar's basic-concepts link, then the right-hand TOC's metadata link. The URL gained `?id=メタデータ`, and the metadata heading scrolled into view. The TOC included the leading h1 and h3 tutorial headings.
- Opened `/#/dev/` directly and verified the official English developer content, developer sidebar, TOC, and visible FUNARTE/IBRAM footer logos. Left the verification tab on `/#/ja/README`.
- Scope: these were representative deployed checks. No complete Network/Console capture, all-language/all-article sweep, video playback test, or Xserver upload was performed on 2026-12-01. No site-code changes were needed.

## Batch 12 changes
- Retained Docsify v5 migration and official Wiki updates already present at baseline `1535421`.
- Added route-based localized footer loading for Japanese, Spanish and Portuguese routes, including future `/ja/dev/`; preserved footer markup, logos and links.
- The initial Batch 12 contained hash-style language links. Commit `c51448f` changed Markdown links to `/path#heading` and Japanese developer links to `/dev/` following upstream Markdown style. The cover-page error remained at that checkpoint and was subsequently resolved by fix3.
- Added Spanish image fallback entries and fixed cover logo URL to be relative for subdirectory hosting.
- Updated `index.html` for localized last-updated labels and route-aware footer rendering.
- Archived batch8–10 ZIP files and `batch10-index-diff.txt` to `E:\GitHub\_archive\tainacan-wiki-batch8-10\`; no overwrite. SHA-256 values matched the recorded move verification.

## Earlier verification (2026-11-29)
- Local HTTP root preview (port 8769): index, Japanese README/footer, four home card images, cover logo, FUNARTE/IBRAM logos and a representative article GIF returned HTTP 200.
- Strict subdirectory preview at `/tainacan-wiki/` (port 8768): same asset set and Japanese files returned HTTP 200; paths outside the prefix are rejected by the preview server.
- Scanned 67 Japanese Markdown files and 254 local image references: zero unresolved references (prior verification).
- Japanese sidebar links: 34 local routes, zero missing (prior verification).
- All 5 inline JavaScript blocks passed `node --check`; `git diff --check` passed.
- The preview server returned a `Last-Modified` header for `ja/README.md`.
- Rendered browser DOM `a.href` and click behavior remain unverified. The browser host reported unavailable in the earlier session. In the 2026-11-29 follow-up, browser inspection was stopped at the user request before any cover-page click; do not treat the routing fix as verified.
- An earlier FFFTP launch attempt timed out at the Computer Use approval layer. The user later manually uploaded `c51448f`; no automated Xserver upload was performed.

## Official upstream Wiki commits already incorporated
- `66371a7d25058f0b8278b76e2a2c01643f9bcd0c` — Docsify v5
- `9cf09d470b86ec0cd8aac24de1e495d82696ec52` — v5 fixes
- `af7e7ea50eda4b8ac1b6f2f6f6472832cb640b08` — TOC/zoom fix
- `95cd74817f17381efb92dfe2992c2f3eb26581ef` — developer relative links

## Remaining / next work
- Baseline before Batches 13–16: `072d5270f93a41a443ee2c1babcc408ce67b066d`; representative deployed verification passed on 2026-12-01 as recorded above. Batches 13 through 16 are complete and included in this checkpoint commit at the user's explicit request on 2026-12-01.
- The cover-page, footer-image and TOC fixes need no further patch based on these checks.
- Batch 16 is complete as recorded below. Use its cumulative package, which includes Batches 13 through 16.
- The pinned source contains 26 other Markdown files awaiting translation. Their filenames are recorded in `ja/dev/TRANSLATION-SOURCES.json`. Suggested next group: exporting/exposing, mapping standards and exposers. The translated filter-type page remains an upstream TODO, not a complete guide.
- Browser follow-up: clicking a search-result excerpt sometimes changed the URL without scrolling to the heading. Clicking the result title or the TOC did scroll correctly. This was observed during Batch 15 and has not been fixed or isolated to a specific upstream cause; do not claim every search-result click path passed.

## Batch 16: metadata types and custom Vue components (2026-12-01)
- Reused pinned source commit `dc6a670dc75d0b23a65a2ee5e98b8048073d1599` and verified the three new source Git blobs. Fully translated `creating-metadata-type.md` and `registering-custom-vue-components.md`; translated the existing upstream TODO in `creating-filters-type.md` and marked all inbound Japanese links as upstream-unwritten.
- Cumulative totals: 23 translated pages = 22 complete articles plus one upstream placeholder; 91 unchanged fenced code blocks (17 new), with 26 source Markdown files remaining.
- Updated 13 prior links to Japanese targets. Corrected two malformed Vue homepage URLs to `https://vuejs.org/` and removed stray source punctuation from prose. No code or technical identifiers changed.
- Static verification passed: source SHA-256/Git blobs, all fences and inline identifiers, heading hierarchy, structural markers, 152 Japanese links and 101 English links. Japanese fragments resolve. All five inline scripts and `git diff --check` passed.
- HTTP verification passed: 66 resources across root and strict subdirectory layouts matched local bytes. Local log: 135 requests, 134 successful and one deliberate prefix-outside 404; no unexpected local non-200 responses.
- Chrome checks: Japanese developer navigation and all three new route labels; search-result title click to metadata registration with heading scrolling and PHP code; subdirectory Vue article and Japanese links; filter TODO/unwritten notice; Japanese footer and both logos. The previously recorded search-excerpt scrolling caveat remains unresolved.
- No runtime changes: `index.html`, `ja/README.md`, `ja/_sidebar.md`, and `ja/dev/_navbar.md` match Batch 15 byte for byte. No documentation-example execution or exhaustive external Network/Console/browser sweep.
- Cumulative package: `.temp/tainacan-wiki-deploy-batch16.zip`, 29 site files including Batches 13–16; expanded copy `.temp/tainacan-wiki-deploy-batch16/`; instructions and report in `.temp/batch16/`. All 29 ZIP entry SHA-256 hashes matched `package-manifest.json`; ZIP SHA-256: `DD67AFC30B1CD8392518FEE94C490E4A74279F443BDF93330BAF3706AA2FD4CB`. Preview session `6499`, ports 8799 (root) and 8798 (strict subdirectory).
- Final staged diff review reported 62 trailing-whitespace notices, all inside original fenced code examples; retained them to preserve exact source code. Earlier unstaged diff checks did not cover then-untracked ja/dev files. No prose whitespace errors.
- Translation checkpoint commit: `42bf819` (30 files); final remote push is verified in the accompanying completion message.
- User explicitly requested committing and pushing all work so far because the usage limit was approaching. This supersedes the earlier local-only status for Batches 13–16. No Xserver upload requested or performed.

## Batch 15: admin extension guides (2026-12-01)
- Reused pinned source commit `dc6a670dc75d0b23a65a2ee5e98b8048073d1599` and verified the Git blobs for three complete additional articles: `admin-form-hooks.md`, `creating-options-in-the-settings-page.md`, and `creating-tainacan-admin-pages.md`.
- Preserved all 29 new code blocks verbatim, including PHP/HTML, JavaScript, SCSS, JSON, Bash and the plugin directory tree. Cumulative totals: 20 articles and 74 unchanged code blocks.
- Updated 10 existing links to the new Japanese articles and removed the corresponding English labels. The three source screenshots use immutable URLs at the pinned commit, preserving original size/class directives; source asset blob/size metadata is recorded in the manifest.
- Static verification passed: source SHA-256/Git blobs, code blocks, inline identifiers, heading hierarchy including the prior contribution formatting adaptation, structural markers, 116 Japanese links and 111 English links. Japanese fragments resolve and English targets exist in the pinned tree. All five inline scripts and `git diff --check` passed.
- HTTP verification passed: 60 root/subdirectory resources matched local bytes. Final local log after browser/HTTP checks: 123 requests, 122 successes and one deliberate prefix-outside 404. No unexpected local non-200 responses.
- Chrome checks: Japanese navigation to the form-hook guide, original screenshot and placement table, Japanese section jump; subdirectory settings guide and original screenshot; settings input/data-type list, option-prefix explanation and PHP code; custom-admin-page guide and screenshot; search title click to the settings heading; next-article link; Japanese footer and both logos. Narrow and wide windows were inspected. See the search-excerpt caveat above.
- No runtime changes: `index.html`, `ja/README.md`, `ja/_sidebar.md`, and `ja/dev/_navbar.md` match the Batch 14 package byte for byte. Limits: no complete external Network/Console capture, no execution of documentation examples, and no exhaustive browser traversal. No commit, push or Xserver upload.
- Cumulative deployment package: `.temp/tainacan-wiki-deploy-batch15.zip`, 26 site files including Batches 13 and 14. Expanded copy: `.temp/tainacan-wiki-deploy-batch15/`; instructions/report: `.temp/batch15/DEPLOY.txt` and `verification-report.txt`. Preview server: unified exec session `68632`, root port 8789 and strict subdirectory port 8788.

## Batch 14: architecture and plugin development (2026-12-01)
- Reused source commit `dc6a670dc75d0b23a65a2ee5e98b8048073d1599`. Fetched and verified the Git blobs for six additional complete articles: `architecture.md`, `plugin-development-guidelines.md`, `hooks.md`, `CONTRIBUTING.md`, `admin-ui-options.md`, and `reloading-the-item-editing-form.md`.
- Updated 14 existing links in the translated articles/sidebar to open the new Japanese guides and removed their English labels. Remaining untranslated guides retain explicit English labels and the existing `/dev/` route.
- Preserved all eight new fenced code blocks and all inline technical identifiers. Cumulative totals: 17 translated articles and 45 unchanged code blocks.
- The architecture flowchart uses its original PNG at an immutable URL in the pinned source commit. Recorded its original Git blob and 59,498-byte size in `TRANSLATION-SOURCES.json`; browser display and image zoom passed. No generated/redrawn chart is used.
- Browser verification found that the upstream contribution guide starts at h2 and leaves the previous page's TOC visible with the current TOC plugin. Promoted all Japanese contribution headings by one level, preserving their relative hierarchy, and recorded `heading_level_offset: -1` in the source manifest. Reloaded in Chrome, verified the correct TOC, and clicked its regeneration section to confirm scrolling and the original Bash examples.
- Cumulative static verification passed: source SHA-256/Git blobs, all code blocks and inline identifiers, heading hierarchy (including the recorded contribution adaptation), tabs/callouts/HTML markers, 95 Japanese links and 119 English links. All Japanese fragments resolve; English targets exist in the pinned source tree. All five inline scripts and `git diff --check` passed.
- HTTP verification passed: 54 root/subdirectory resources matched local bytes. A deliberate prefix-outside request returned 404. The local request log contained 160 entries after browser/HTTP checks: 159 successful requests and that one intentional 404, with no unexpected errors.
- Real Chrome checks covered all six new article bodies across root and subdirectory configurations: architecture sidebar navigation, numeric Japanese chapter TOC, original flowchart/zoom, search for `部分的な再読み込み` and result navigation to the new event guide, plugin guidelines, PHP code in admin UI options, link to existing Japanese admin appearance, contribution TOC/commands, hooks and Japanese footer logos.
- No further runtime change was needed: `index.html`, `ja/README.md`, `ja/_sidebar.md`, and `ja/dev/_navbar.md` are byte-identical to the Batch 13 deployment copies. Limits remain: no complete external Network/Console capture, no execution of documentation examples, and no exhaustive link traversal. No commit, push or Xserver upload was performed.
- Cumulative deployment package: `.temp/tainacan-wiki-deploy-batch14.zip`, 23 site files, including all Batch 13 files. Expanded copy: `.temp/tainacan-wiki-deploy-batch14/`; instructions/report: `.temp/batch14/DEPLOY.txt` and `verification-report.txt`. Preview server: unified exec session `78004`, root port 8779 and strict subdirectory port 8778.

## Batch 13: Japanese developer documentation (2026-12-01)
- Source: `tainacan/tainacan`, `develop`, fixed at `dc6a670dc75d0b23a65a2ee5e98b8048073d1599` (commit timestamp `2026-11-30T19:09:42Z`). Before translation, fetched the immutable source files and checked their Git blob hashes against the pinned directory listing.
- Translated 11 complete articles under `ja/dev/`: `README`, `setup-local`, `key-concepts`, `internal-api`, and `repository-{collections,metadata,items,item-metadata,filters,taxonomies,terms}`.
- Added a Japanese developer sidebar and Japanese/English developer navbar. Japanese Wiki home-card and sidebar entry links now open `/ja/dev/`. Untranslated articles and generated PHP references keep the English `/dev/` route and display an English label.
- Added `ja/dev/TRANSLATION-SOURCES.json`, recording original commit, per-file Git blob/SHA-256, translated paths, and remaining filenames. All 37 fenced code blocks, including comments and Mermaid labels, are preserved verbatim.
- `index.html` has one narrow addition: Japanese developer-page GitHub edit URLs point to this fork's `japanese-translation/ja/dev/` files. English aliases, Markdown renderer installation, existing image helpers and footer loading are unchanged.
- Static verification passed: source hashes, all code blocks and inline technical identifiers, heading levels, tabs/callouts/HTML markers, 65 Japanese links and 111 English links. All Japanese heading fragments resolve; all English targets exist in the pinned source tree. All five inline scripts passed syntax checks; `git diff --check` passed.
- HTTP verification passed: 42 root/subdirectory resource requests returned 200 and exactly matched local bytes. Included every new article, both navigation files, manifest, Wiki entry files, existing footer and logos. A deliberate request outside the strict `/tainacan-wiki/` prefix correctly returned 404.
- Real Chrome verification passed: Wiki home developer-card click; Japanese developer sidebar; internal API and Japanese TOC scrolling; Mermaid diagram; code-tab switching; search for `プリミティブ` and result navigation; subdirectory setup guide and key-concepts table; English architecture-link click; Japanese footer text and both logos. The local server log had no unexpected non-200 responses (one intentional 404 from the strict-prefix test).
- Limits: no complete external Network/Console capture, no PHP/Docker execution of documentation examples, and no exhaustive browser traversal of every translated article. No Xserver upload or Git commit/push was performed for Batch 13.
- Deployment package (17 site files, preserving paths): `.temp/tainacan-wiki-deploy-batch13.zip`; expanded copy: `.temp/tainacan-wiki-deploy-batch13/`. Instructions: `.temp/batch13/DEPLOY.txt`; verification details: `.temp/batch13/verification-report.txt`. Preview server runs in unified exec session `24214`, ports 8769 (root) and 8768 (strict subdirectory).

## Historical follow-up: cover-page link routing (2026-11-29; resolved by fix3)
- After deploying `c51448f`, the user reported that direct `https://tainacan-test.kudocopy.com/#/ja/README` displays the Japanese article, while clicking the Japanese cover button navigates to `https://tainacan-test.kudocopy.com/ja/README#tainacan-wiki` and returns HTTP 500.
- The current `index.html` has no explicit `routerMode`; Docsify's documented default is `hash`. A Markdown-only correction was already attempted and did not resolve the cover-page navigation.
- The user explicitly stopped the next browser inspection before a cover button click or rendered `a.href` could be captured. No fix2 source changes, commit, or `tainacan-wiki-deploy-patch12-fix2` output were made.
- The planned renderer investigation and local root/subdirectory checks were completed on 2026-11-30; see the fix3 report. The deployed Japanese cover-button check was completed on 2026-12-01 as recorded above. Other-language buttons were not clicked in those checks.

## Translation terms and policy
- Collection = コレクション; Item = アイテム; Metadata = メタデータ; Metadata Type = メタデータタイプ; Metadata Section = メタデータセクション; Taxonomy = タクソノミー; Term = ターム; Filter = フィルター; Repository = リポジトリ; Importer = インポーター; Exporter = エクスポーター; Exposer = エクスポーザー; Faceted Search = ファセット検索; View Mode = 表示モード; Capabilities = 権限; Hook = フック.
- Keep technical identifiers, code, API names, links and Markdown structure intact. Translate faithfully without omissions, summaries or added technical claims.
