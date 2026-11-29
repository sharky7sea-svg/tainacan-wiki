# Session Notes — Tainacan Wiki Japanese Edition

## Current checkpoint
- Batch 12 content work is complete, but the Xserver cover-page link error remains open. Batch 13 developer-document translation has not started.
- Working directory: `E:\GitHub\tainacan-wiki`; branch: `japanese-translation`.
- Commit `c51448f77d89f3e1a5087656ea11cfb5eaaf3fc8` is pushed to `origin/japanese-translation`. The user manually uploaded it to Xserver; no agent upload was performed.
- This note was previously excluded by `.git/info/exclude`; on 2026-11-29 the user explicitly requested that the accumulated record be committed and pushed, and it is now tracked.

## Batch 12 changes
- Retained Docsify v5 migration and official Wiki updates already present at baseline `1535421`.
- Added route-based localized footer loading for Japanese, Spanish and Portuguese routes, including future `/ja/dev/`; preserved footer markup, logos and links.
- The initial Batch 12 contained hash-style language links. Commit `c51448f` changed Markdown links to `/path#heading` and Japanese developer links to `/dev/` following upstream Markdown style. The cover-page button still navigates to a server path on Xserver; this issue is not fixed.
- Added Spanish image fallback entries and fixed cover logo URL to be relative for subdirectory hosting.
- Updated `index.html` for localized last-updated labels and route-aware footer rendering.
- Archived batch8–10 ZIP files and `batch10-index-diff.txt` to `E:\GitHub\_archive\tainacan-wiki-batch8-10\`; no overwrite. SHA-256 values matched the recorded move verification.

## Verification performed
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
- Site-code HEAD before this record-only commit: `c51448f77d89f3e1a5087656ea11cfb5eaaf3fc8`, verified on `origin/japanese-translation`.
- Follow-up investigation and a tested patch are still required before any further code commit/push.
- Batch 13 plan: establish Japanese developer-doc infrastructure under `ja/dev/`, keep English `/#/dev/`, use source repository `https://github.com/tainacan/tainacan/tree/develop/docs`, pin and record source commit before translating.
- Do not begin Batch 13 until separately requested.

## Follow-up: cover-page link routing (2026-11-29)
- After deploying `c51448f`, the user reported that direct `https://tainacan-test.kudocopy.com/#/ja/README` displays the Japanese article, while clicking the Japanese cover button navigates to `https://tainacan-test.kudocopy.com/ja/README#tainacan-wiki` and returns HTTP 500.
- The current `index.html` has no explicit `routerMode`; Docsify's documented default is `hash`. A Markdown-only correction was already attempted and did not resolve the cover-page navigation.
- The user explicitly stopped the next browser inspection before a cover button click or rendered `a.href` could be captured. No fix2 source changes, commit, or `tainacan-wiki-deploy-patch12-fix2` output were made.
- Next: inspect Docsify v5's cover-specific link rendering and the rendered anchor `href`; use Playwright or another supported browser route if available. Test the Japanese and other-language cover buttons, URL after click, and rendered page body. Verify both root and GitHub Pages subdirectory deployments. Only implement/commit/push a fix after browser verification passes; if unavailable, report the blocker without claiming success.

## Translation terms and policy
- Collection = コレクション; Item = アイテム; Metadata = メタデータ; Metadata Type = メタデータタイプ; Metadata Section = メタデータセクション; Taxonomy = タクソノミー; Term = ターム; Filter = フィルター; Repository = リポジトリ; Importer = インポーター; Exporter = エクスポーター; Exposer = エクスポーザー; Faceted Search = ファセット検索; View Mode = 表示モード; Capabilities = 権限; Hook = フック.
- Keep technical identifiers, code, API names, links and Markdown structure intact. Translate faithfully without omissions, summaries or added technical claims.
