# PicCalc — V92（2026-12-19）第二批长尾查量改标题：剩余 22 图片工具页按 seodata.dev 美国月量（jpg to pdf 20.1万、color palette generator 11万、image upscaler 4.95万、qr code reader 3.31万、image cropper 2.22万等）标题改 Free+核心词≤60、描述≤160带核心词，og同步；中文页/URL未动。

# PicCalc — V91（2026-12-19）

- 修复 V90 正则误吞 head：5 页从 V89 原版恢复后以安全正则重做标题/描述，首页卡片重排保留，逐文件核对。

---

# PicCalc — V90（2026-12-19）

- 按搜索量×CPC优化：QR code generator、image resizer、image compressor、image converter 标题改 Free+核心词，描述带核心词；首页工具卡按价值重排（QR/resize/compress/convert/icon 在前），锚文本改确切工具名；version.txt 升 V90。

---

# PicCalc — V89（2026-12-19）

- SEO 标题优化（免费工具审计）：英文长标题 18 页压缩至 60 字符内、Contact 短标题补长，og 同步；图 alt 全站本就齐全（审计误报为 JS 变量）。

---

# PicCalc — V88（2026-12-17）

- 修带尾斜杠旧地址 404：剥尾斜杠后复查退役表，icc-profile 中英带斜杠版 301 到 colour-gamut-srgb（同类退役地址一并修）。

---

# PicCalc — V80（2026-12-09）

- HTML 响应改 must-revalidate，避免旧缓存挡住互链/审核标记更新。

---

# PicCalc — V79 AdSense 整改第一批（2026-12-09）

- Worker 统一注入 AdSense 审核标记（全站 200 HTML 每页恰好一份，不新增广告脚本/广告位）与页脚姐妹站 Doviren 互链（中英对应）。
- About 中英增加姐妹站与联系邮箱用途说明。
- glossary 页已有指南/工具内链，本批不凑字数扩写，列入下一批逐页扩写。

---

# PicCalc — V78 FULL PACKAGE (brand sync + pre-review full-site audit)

BUILD_ID: V78-PICCALC-FINAL-AUDIT   |   2026-11-21   |   baseline: TRAE main-2

Adds the reference hub (examples, need index, glossary, privacy evidence),
site-wide search, dedicated 404 pages, a three-step quickstart with a real
screenshot on all 26 tool pages, and the PicCalc rename. Sitemap: 138 URLs.

## Deploy (one command, from THIS directory)
    npx wrangler login        # skip if already logged in
    npx wrangler deploy

It uploads `src/index.js` AND every file under `public/` (HTML, images,
specimens, sitemap, ads.txt, robots.txt, version.txt). Do NOT paste JS into
the Cloudflare editor and do NOT just push to GitHub — neither uploads assets.

## Prove the live site is THIS package
    python3 docs/VERIFY_ONLINE.py https://piccalc.com
Or simply open `https://piccalc.com/version.txt` — V70.10 returns 404.

## What changed
See `docs/CHANGE_VS_V70.10.csv` (per-file sha256 before/after) and
`docs/RESCAN_REPORT.md`. Unchanged: `src/index.js`, `wrangler.toml`,
`ads.txt`, `robots.txt`, `_headers`, ad slots, URL structure, canonical,
hreflang, zh/ pages, the original 10 guides.

## Contents
    wrangler.toml  package.json  src/  public/  docs/
docs/ is documentation only — Wrangler uploads `public/` only.


---

## V78 · 2026-11-21

Baseline is the complete TRAE-revised repository pulled from
`lindong668/TK-bj@main-2` (243 files). Nothing from TRAE was removed.

- Brand synced to **PicCalc** everywhere, including the 58 `picstudio-*` sample
  references inside the long-form guides; six `piccalc-*` samples added and the
  six legacy `picstudio-*` files kept for zero-404 compatibility.
- Fixed: duplicate canonical + conflicting robots on 404 and privacy-evidence
  pages, 31 pages of copied share metadata, non-canonical language-switch
  targets on the guides index pages (`/guides/index`, `/guides//`), two Chinese
  strings left on the English examples page, narrow-screen horizontal overflow.
- `src/index.js`, `wrangler.toml`, `ads.txt`, `robots.txt`, `_headers`,
  `sitemap.xml` (138 URLs), all page URLs, canonical rules, hreflang clusters
  and the ad slot are **byte-identical** to the baseline.

See `docs/CHANGELOG_V78.md` for the full audit and `docs/★一步部署与核对.txt`
for the one-step deploy.
