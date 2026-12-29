# Pending Manual Push

- **Status**: ✅ CLEARED — 2026-12-29 cron (08:00 AM + 13:00 PM slots), ribbonbow123.
  All articles published and live (HTTP 200); LOCAL-ONLY = 0; nothing pending.

## 2026-12-29 cron run (AM + PM slots)

- **Articles published**:
  - AM `blog-private-label-ribbon-oem-custom-packaging-programme-brief-to-shipment-sample-ladder-artwork-approval-moq-lead-time-brand-procurement-guide-2026-12-29-am.html`
    — "Private Label Ribbon and OEM Custom Packaging: A Practical Brief-to-Shipment Programme Guide for Brand Buyers" (~6,789 words, 8 FAQ)
  - PM `blog-ribbon-landed-cost-analysis-unit-price-comparison-material-decorations-freight-duty-supplier-selection-total-cost-of-ownership-brand-procurement-guide-2026-12-29-pm.html`
    — "Ribbon Cost Analysis and Supplier Selection: How to Compare Quotes on Total Cost Rather Than Unit Price" (~6,420 words, 8 FAQ)
- Topic separation: AM = private label / OEM custom packaging programme (12-field brief, sample ladder, artwork vs colour approval gates, MOQ & lead-time interaction, change control, shipment documentation). PM = cost analysis / supplier selection (7-element landed cost model, duty & classification, selection criteria beyond price, MOQ vs amortised setup, value engineering, sourcing records). Both distinct from the 12-28 PM thickness-gauge article and the 12-25 PM supplier-RFQ article.
- `publish_guard.py check` → 960 html scanned, **0 error**; sitemap 958 locs / 958 unique / 1 host.
- `publish_guard.py push --from-status` → **ok=6 skipped=0 failed=0** (both articles + blog.html + en-blog.html + index.html + sitemap.xml).
- `publish_guard.py verify` → both blobs present on remote tree; live initially 404 → **Pages deploy lock / CDN propagation lag** (same root cause as the 11-24 → 11-30 series). Fix: queue-drain wait → single `workflow_dispatch` of `deploy.yml` on `ref: main` → both articles HTTP 200. Tool: `/workspace/tools/rb_pages_rebuild_1229.py`.
- `reconcile_remote.py` → **LOCAL-ONLY = 0** (REMOTE-ONLY = 785 legacy `_backup_*` / `_body_*` build artifacts, harmless).
- Live verification: both article URLs HTTP 200; `blog.html` / `en-blog.html` / `index.html` / `sitemap.xml` HTTP 200 and each contains both 2026-12-29 slugs.
- Generators: `/workspace/tools/gen_rb_2026-12-29-am.py`, `/workspace/tools/gen_rb_2026-12-29-pm.py`; wiring: `/workspace/tools/wire_rb_2026-12-29.py`.
- Remote commit: `d0a5d298e2` — "Add 2026-12-29 B2B articles: private label OEM packaging programme (AM) and ribbon landed cost analysis / supplier selection (PM)…"

## 2026-11-29 cron run (AM + PM slots)

- **Articles published**:
  - AM `blog-ribbon-oem-pilling-fuzzing-surface-abrasion-resistance-pile-float-yarn-separation-martindale-ici-brush-rub-flex-test-specification-brand-procurement-guide-2026-11-29-am.html`
    — "Ribbon Pilling, Fuzzing and Surface Abrasion Resistance Specification" (~4,799 words, 9 FAQ)
  - PM `blog-ribbon-oem-heat-seal-bonding-seal-temperature-window-dwell-time-pressure-peel-strength-sealed-seam-blocking-ultrasonic-heat-stake-compatibility-brand-procurement-guide-2026-11-29-pm.html`
    — "Ribbon Heat-Seal and Bonding Performance Specification" (~5,007 words, 9 FAQ)
- Topic separation: AM = pilling / fuzzing / surface abrasion of the ribbon base (Martindale,
  ICI, flex, snag methods). PM = heat-seal & bonding performance (seal temperature window,
  dwell, pressure, peel strength, seal blocking, ultrasonic). Both are new angles not covered
  by the 11-10 → 11-28 series.
- `publish_guard.py check` → 904 html scanned, **0 error**; sitemap 903 locs / 903 unique / 1 host.
- `publish_guard.py push --from-status` → **ok=6 skipped=0 failed=0** (both articles + blog.html +
  index.html + en-blog.html + sitemap.xml).
- `publish_guard.py verify` → both blobs present on remote tree, but live 404 →
  **Pages deploy lock contention** (occurrence #30, same root cause as 11-24, 11-27, 11-28).
  Fix: queue-drain wait → single `workflow_dispatch` of `deploy.yml` on `ref: main` → both articles HTTP 200.
  Tool: `/workspace/tools/rb_pages_rebuild_1129.py`.
- `reconcile_remote.py` → **LOCAL-ONLY = 0** (REMOTE-ONLY = 30 legacy `_body_*` build artifacts, harmless).
- Live verification: both article URLs HTTP 200; `blog.html` / `en-blog.html` / `index.html` /
  `sitemap.xml` HTTP 200 and each contains both 2026-11-29 slugs exactly once.
- Generators: `/workspace/tools/gen_rb_2026-11-29-am.py`, `/workspace/tools/gen_rb_2026-11-29-pm.py`;
  wiring: `/workspace/tools/wire_rb_2026-11-29.py --slot both`.

## 2026-11-28 15:00 slot (PM2) — additional publish

- Article: `blog-ribbon-oem-static-blocking-anti-static-finishing-crease-set-recovery-surface-resistance-dust-attraction-hygiene-handling-brand-procurement-guide-2026-11-28-pm2.html`
  — "Ribbon Static, Blocking and Anti-Static Handling Specification" (~4,736 words, 8 FAQ)
- `publish_guard.py check` → 902 html scanned, **0 error**; sitemap 901 locs / 901 unique / 1 host; sitemap XML parses OK.
- Push note: the first `publish_guard.py push` invocation reported 5× HTTP 404 on the Contents API PUT.
  Root cause was **transient**, not a script defect — a subsequent identical PUT for the article returned **201**.
  The `publish_guard` retry loop treats a non-409, non-200/201 response as terminal, so a transient failure
  aborts the whole batch. **Mitigation used:** `/workspace/tools/push_rb_1128_pm2.py` — retries the PUT
  (up to 4 attempts, 2–4 s backoff) and then verifies every file's bytes against the remote `main` tree.
  Result: `ok=4 skipped=1 failed=0`, all 5 files **MATCH** on remote.
- Live verification: article HTTP 200; `index.html` / `blog.html` / `en-blog.html` / `sitemap.xml` HTTP 200
  and each contains the new slug exactly once.
- Generators: `/workspace/tools/gen_rb_2026-11-28-pm2.py`; wiring: `/workspace/tools/wire_rb_2026-11-28-pm2.py`.
- **Wiring gotcha fixed**: `en-blog.html` uses a bare `<ul>` inside `<nav>`, not `<ul class="nav-links">`
  like `index.html`. The first wire run failed with "en-blog.html: no nav-links anchor found" *after*
  already writing blog.html and index.html — i.e. it left the repo half-wired. `wire_rb_2026-11-28-pm2.py`
  now tries both anchor shapes and is idempotent, so a re-run completes the missing page.

## 2026-11-28 cron run (AM + PM slots)

- **Articles published**:
  - AM `blog-ribbon-oem-selvage-edge-trimming-cut-edge-finishing-fraying-linting-hem-sealing-edge-tape-woven-edge-tape-brand-procurement-guide-2026-11-28-am.html`
    — "Ribbon Selvage and Edge Trimming Quality Specification" (~4,845 words, 8 FAQ)
  - PM `blog-ribbon-oem-lab-dip-and-production-sample-approval-gates-why-colour-approvals-fail-designer-brand-approval-workflow-sign-off-tolerance-limits-brand-procurement-guide-2026-11-28-pm.html`
    — "Lab Dip and Production Sample Approval: Why Colour Approvals Fail" (~5,002 words, 8 FAQ)
- `publish_guard.py check` → 901 html scanned, **0 error**; sitemap 900 locs / 900 unique / 1 host.
- `publish_guard.py push --from-status` → AM **ok=5 failed=0**, PM **ok=5 failed=0**.
- `publish_guard.py verify` → both present on remote tree, but live 404 →
  **Pages deploy lock contention** (occurrence #28 / #29, same root cause as 11-24, 11-27).
  Fix: queue-drain wait → single `workflow_dispatch` of `deploy.yml` on `ref: main` → both articles HTTP 200.
  Tools: `/workspace/tools/rb_pages_rebuild_1128_am.py`, `/workspace/tools/rb_pages_rebuild_1128_pm.py`.
- `reconcile_remote.py` → **LOCAL-ONLY = 0** (REMOTE-ONLY = 28 legacy `_body_*` build artifacts, harmless).
- Live verification: both article URLs HTTP 200; `blog.html` / `en-blog.html` / `index.html` / `sitemap.xml` HTTP 200
  and each contain the 2026-11-28 slugs.
- Generators: `/workspace/tools/gen_rb_2026-11-28-am.py`, `/workspace/tools/gen_rb_2026-11-28-pm.py`;
  wiring: `/workspace/tools/wire_rb_2026-11-28.py --slot am|pm`.


## 2026-11-27 15:00 slot (additional publish)

- Article: `blog-ribbon-oem-colour-fastness-washing-shrinkage-dimensional-stability-performance-specification-brand-procurement-guide-2026-11-27-pm2.html`
  — "Ribbon Colour Fastness and Shrinkage Performance Specification" (~4,436 words, 8 FAQ)
- `publish_guard.py check` → 899 html scanned, **0 error**; sitemap 898 locs / 898 unique / 1 host.
- `publish_guard.py push --from-status` → **ok=5 skipped=0 failed=0**.
- `reconcile_remote.py` → **LOCAL-ONLY = 0**.
- Live verification: article HTTP 200; `blog.html` / `en-blog.html` / `index.html` / `sitemap.xml` HTTP 200
  and each contain the new slug.
- Local git commit: `886d5ad`.
- Transient: article returned 404 for ~1 min right after push (Pages deploy lock contention,
  occurrence #27) while the blob was already on the remote tree; resolved itself, `verify` confirmed live 200.

## 2026-11-27 cron run

- **Articles published**:
  - AM `blog-ribbon-oem-woven-ribbon-weaving-defect-taxonomy-broken-picks-weft-bars-floats-snags-misses-inspection-specification-brand-procurement-guide-2026-11-27-am.html`
    — "Woven Ribbon Weaving Defect Taxonomy and Inspection Specifications" (~5,000 words, 8 FAQ)
  - PM `blog-ribbon-oem-winding-core-roll-format-specification-automated-feeding-bow-machine-packaging-line-jam-reduction-roll-changeover-brand-procurement-guide-2026-11-27-pm.html`
    — "Ribbon Winding, Core and Roll Format Specification for Automated Feeding" (~4,770 words, 8 FAQ)
- `publish_guard.py check` → 898 html scanned, **0 error**; sitemap 897 locs / 897 unique / 1 host.
- `publish_guard.py push --from-status` → **ok=6 skipped=0 failed=0** (2 articles + blog.html +
  en-blog.html + index.html + sitemap.xml).
- `publish_guard.py verify` → both files present on remote tree, but live 404 →
  **Pages deploy lock contention** (occurrence #26, same root cause as 11-24).
  Fix: queue-drain wait → **single `workflow_dispatch` of `deploy.yml` on `ref: main`**
  → both articles HTTP 200 on first poll.
  Tool: `/workspace/tools/rb_pages_rebuild_1127.py`.
- `reconcile_remote.py` → **LOCAL-ONLY = 0** (REMOTE-ONLY = 28 legacy `_body_*` build artifacts, harmless).
- Live verification: both article URLs HTTP 200; `blog.html` / `en-blog.html` / `index.html` HTTP 200
  and each contain both slugs; live `sitemap.xml` = 897 `<loc>`, 2× `<lastmod>2026-11-27</lastmod>`.
- Local git commit: `db269f3`.

## ⚠️ sitemap.xml corruption repaired (2026-11-27) — pre-existing, not caused by this run

The `sitemap.xml` inherited from the 2026-11-26 rebase merge had **two structural defects that
were already committed in HEAD** (`b5785b6`) and were being **served live**:

1. A stray merge-conflict marker `<<<<<<< HEAD` on line 2 (the `=======` / `>>>>>>>` halves had
   been resolved away, but the opening marker survived).
2. **No `</urlset>` closing tag** — the file was truncated XML.

Consequence: the entire 895-URL sitemap was **not parseable as XML** by any strict parser, so
search engines could not process it — despite every individual URL returning HTTP 200.

Every committed version going back to `f35cc48` carried the marker, and none had the closing tag;
the last clean sitemap in history was `b5d5564` (63 URLs). The rebase merge on 2026-11-26
produced this.

**Repair** (`/workspace/tools/fix_rb_sitemap_xml.py`, idempotent): strip the conflict-marker line,
append the missing `</urlset>`, keep all 895 `<loc>` entries unchanged. Verified:
`xml.etree.ElementTree.fromstring()` parses OK; 897 locs / 897 unique; 1 host; 0 conflict markers.
**Live sitemap now parses correctly** with 897 `<loc>` entries.

*Note for future slots:* `publish_guard.py check` does **not** validate sitemap XML well-formedness
— only loc uniqueness, host, and future-dates. It passed clean while the sitemap was invalid XML.
Consider adding an `ET.fromstring()` assertion to `check_sitemap()`.

## Historical

- **Last successful push**: 2026-11-26 cron (08:00 AM + 13:00 PM slots), ribbonbow123.
- Articles published (2026-11-26):
  - AM `blog-ribbon-oem-backing-substrate-materials-solid-organza-metallic-film-nonwoven-decoration-method-construction-tradeoffs-brand-procurement-guide-2026-11-26-am.html`
  - PM `blog-ribbon-oem-decoration-durability-foil-adhesion-rub-fastness-print-abrasion-resistance-metallic-film-transfer-testing-brand-procurement-guide-2026-11-26-pm.html`
- Publish path: `publish_guard.py push --from-status` → ok=6 skipped=10 failed=0. `publish_guard.py
  verify` → both files present on remote tree but live 404 → Pages deploy lag → single
  `workflow_dispatch` of `deploy.yml` on `ref: main` after queue drain → both articles HTTP 200.
- Live verification: both article URLs HTTP 200; `blog.html` / `en-blog.html` / `index.html` each
  contain both slugs; `sitemap.xml` 891 locs / 891 unique, 2× `<lastmod>2026-11-26</lastmod>`.
- `reconcile_remote.py` → LOCAL-ONLY = 0.
- `publish_guard.py check` → 895 html scanned, 0 error.
- Local git commit: `3e50349`.
- **Last successful push**: 2026-11-24 cron (08:00 AM + 13:00 PM slots), ribbonbow123.
- **Re-verified 2026-11-24 (13:00 slot re-entry)**: reconcile LOCAL-ONLY = 0; both article
  URLs HTTP 200; live sitemap carries 2× `<lastmod>2026-11-24</lastmod>` and 885 `<loc>`;
  live blog.html / en-blog.html / index.html all link both articles. `publish_guard.py check`
  → 888 html, 0 error. Local git history now records both articles (commit `74c268d`).
  → **No new push was needed**; the 13:00 slot was already published by the earlier run.
- Articles published:
  - AM `blog-ribbon-oem-scrap-yield-waste-material-efficiency-trim-loss-setup-waste-colour-change-waste-defective-roll-cost-recovery-brand-procurement-guide-2026-11-24-am.html`
  - PM `blog-ribbon-oem-supplier-risk-assessment-business-continuity-dual-sourcing-financial-health-warning-signs-exit-plan-dependency-map-brand-procurement-guide-2026-11-24-pm.html`
- Live verification: both article URLs return HTTP 200; sitemap.xml contains both `<loc>` entries with `<lastmod>2026-11-24</lastmod>`.
- `reconcile_remote.py` → LOCAL-ONLY = 0.
- `publish_guard.py check` → 888 html scanned, 0 error; sitemap 885 locs / 885 unique / 1 host.

## Pages deploy incident (2026-11-24, historical same root cause, occurrence #25)

- `publish_guard.py push` uploads one file per Contents API call → **6 consecutive commits** in ~20 s.
- GitHub Actions `Deploy to GitHub Pages` runs then failed **in a batch**, all at the
  `Deploy to GitHub Pages` step (`Setup Pages` / `Upload artifact` = success).
- Result: remote tree contained every file (LOCAL-ONLY = 0) but the site served the older
  tree — AM article 404, PM article 404, live sitemap stale (883 locs vs remote 885).
- `actions/runs` rerun of the failed run **also failed** — a rerun does not clear the Pages
  deployment lock.
- **Fix that worked** (matches the 11-23 playbook): wait for the workflow queue to drain
  (`busy == 0`), then **one single `workflow_dispatch` of `deploy.yml` on `ref: main`** →
  serial rebuild → success → both articles HTTP 200.
- Tooling: `/workspace/tools/rb_pages_rebuild_1124.py` (queue-drain wait + single dispatch + live 200 verify).
- Note: the `seo-sitemap-submit.yml` workflow rerun returned **403** (token cannot rerun that
  workflow). GSC sitemap submission for 2026-11-24 may therefore be missing — harmless for
  crawl discovery (the sitemap is served live and linked from robots.txt) but worth a manual
  GSC ping if the next slot reports a stale `last seen`.

## 2026-11-28 07:00 slot — SEO daily learning + site diagnosis

### Site diagnosis
- `ribbonbow123.com`: full 869-article local audit → 0 missing title / description /
  canonical / og:title / JSON-LD / H1!=1. **1 issue found: 6 pairs of live pages shared
  identical `<title>` (keyword cannibalization).**
- `smithribbon.com`: 717-article local audit → 0 issues (no duplicate titles).
- `www.yesribbon.com` (WordPress): head complete, 12 schema types, hreflang en/zh-CN/x-default,
  24/24 images with alt. No `<link rel="sitemap">` — expected for WP (Yoast/RankMath index),
  not a defect.

### Fix applied
- Differentiated `<title>` + `og:title` + `twitter:title` on the second page of each of the
  6 duplicate-title pairs. Canonical + H1 untouched (self-referencing / already distinct).
- Post-fix audit: **remaining duplicate titles = 0** across 869 articles.

### Deploy
- Commit `f56ed08` → merge `62cec29` → push `b8ec07e..62cec29`.
- `Deploy to GitHub Pages` workflow triggered on `62cec29` and completed successfully.
- **Live verified 6/6** — new titles served, `last-modified: 2026-11-28 23:12:46`.
- Note: during the deployment window the site served a **mixed revision** (og:title new,
  `<title>` old). This is the normal Pages/CDN propagation lag, **not** a push failure —
  wait for the workflow to complete before re-checking.

### Outstanding (pre-existing, NOT introduced by this push)
- `seo-sitemap-submit.yml` fails on **every** push, including the previously successful
  deploy `b8ec07e`. Likely `GCS_SERVICE_ACCOUNT_KEY` secret expired/invalid.
  Impact: automatic sitemap ping to Google Search Console is broken — crawl discovery
  relies on the served sitemap + robots.txt instead. Worth a separate fix; would speed up
  indexing of new articles.
- `smithribbon.com` sitemap lists `https://smithribbon.com/index.html` as a separate URL
  alongside the bare domain. Minor duplicate-URL risk; left unchanged (low impact,
  change risk > benefit).
