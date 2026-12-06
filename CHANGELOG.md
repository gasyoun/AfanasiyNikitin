_Created: 19-05-2026 · Last updated: 06-12-2026_

# CHANGELOG

All notable changes to the Afanasiy Nikitin Interactive Atlas are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
These versions track the **atlas (site)**. The **dataset** is versioned separately in `datapackage.json` / `CITATION.cff` / `.zenodo.json` and only bumps when `data/` changes — see [data/README.md](https://github.com/gasyoun/AfanasiyNikitin/blob/main/data/README.md#versioning-dataset-vs-site).

---

## [Unreleased]
<!-- entries land in changelog_queue/ -- appended via tools/changelog_queue_consume.py, consumed by cut_release.py at release-cut (H3355); direct bullets here are hook-blocked -->

### Fixed
- **`tools/data_quality.py` no longer destroys `data/QUALITY.md`'s doc contract** — the generator rebuilt the report from scratch and dropped the `_Created: 14-06-2026_` header, the `_Dr. Mārcis Gasūns_` byline and the full blob URL for its own source (downgraded to `../tools/`), so the documented `python tools/build_all.py` silently re-committed a contract regression on every data change. It now carries the creation date over, bumps `Last updated`, emits the canonical blob URL and ends with the byline — regeneration is idempotent (second run byte-identical). Found by the nightly bug hunt, finding F1; see [BUGHUNT-FINDINGS-AfanasiyNikitin-06.12.2026.md](https://github.com/gasyoun/AfanasiyNikitin/blob/main/BUGHUNT-FINDINGS-AfanasiyNikitin-06.12.2026.md).

## [1.9.6] - 2026-10-12
### Added
- **`static/atlas/index.html`** — the atlas root index the breadcrumbs and Escape handlers of every `afanasy_*.html` page pointed at but which did not exist: all 31 (now 32) atlas pages catalogued in the six tiers of `VISUALIZATIONS_PLAN.md`, with plan-item numbers where applicable ([H5742](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H5742-OxAlpha_AfanasiyNikitin_atlas-index-and-updates_03.10.26.md); executor GLM-5.3-Flash, ox-alpha).
- **`static/atlas/afanasy_three_manuscripts.html`** — plan item 16: the three manuscript traditions (Letopisnaya RNB F.IV.144, Troitskaya RGB F.304/III No. 24, the unused Sukhanovskaya) and the two-gap proof — each ~1160-char lacuna equals exactly two lost leaves of the shared proto-source, fixing its leaf capacity at ~580 chars. Links to `afanasy_manuscripts.html` for the word-level diff.

### Changed
- **`static/atlas/afanasy_economics_prices.html`** — plan item 15 update: a futun↔ruble block with the implied rate (100 rubles ÷ 68 futuns ≈ 1.47 rub/futun, an upper bound since the sale was a loss) and the pointer to Khrustalev (2026), p. 230 fn, for the coin's full discussion.
- **`VISUALIZATIONS_PLAN.md`** — Phase 5 status block: 15 and 16 and the index closed; the honest residual named (item 4, the v8_text_map Chapter-4 precise-date pass — the Ch.4 table is not extractable from the repo).

---

## [1.9.5] - 2026-09-02

Locale-aware browser-title suffix ([H3875](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H3875-Sonnet_AfanasiyNikitin_en-browser-title-suffix-localization_02.09.26.md)); executor Sonnet 5 (`claude-sonnet-5`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Fixed
- **English pages appended the Russian site name to every `<title>` tag.** `docusaurus.config.mjs`'s top-level `title`/`tagline` were hardcoded Russian strings, so every EN page's browser-title suffix read `| Афанасий Никитин — Атлас` regardless of locale — noted as a cosmetic observation in [1.9.4]. Docusaurus builds each locale as a separate pass and sets `DOCUSAURUS_CURRENT_LOCALE` for its duration (documented per-locale-config technique); `docusaurus.config.mjs` now reads that env var to pick an EN or RU `title`/`tagline` pair, so `npm run build` (used by CI and the existing deploy pipeline) picks up the fix with no workflow changes.
- **The homepage's own page title leaked Russian into the EN build too.** `src/pages/index.js` passed a hardcoded Russian string to `<Layout title=… description=…>`; changed to `translate()` calls against two new keys (`landing.meta.title`, `landing.meta.description`) added to `i18n/en/code.json`.

### Added
- **`scripts/check-locale-titles.mjs`**, wired as `npm test` (picked up automatically by the existing `js-lint` CI job's `npm test --if-present`). Builds both `ru` and `en` locales to a temp dir, reads the `<title>` tag off four representative pages, and asserts the EN suffix carries no Cyrillic while the RU suffix still does. Verified as a real regression guard, not a tautology: reverting the `docusaurus.config.mjs` locale read makes it fail (Cyrillic leaking into all four EN suffixes); restoring the fix returns it to green.

## [1.9.4] - 2026-08-26

Дорожка A (agent-doable) строк 7.1 / 8.4 / 8.5 из статус-проверки H3003, исполнено по [H3558](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H3558-Opus_multi_stale-roadmap-s5-lane-a-residuals_26.08.26.md); executor Opus 5 (`claude-opus-5`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Fixed
- **Три из пяти строк курсовой врезки в [`static/atlas/afanasy_trade_guide_v4.html`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/static/atlas/afanasy_trade_guide_v4.html) были статической разметкой, которую скрипт никогда не переписывал.** Дата, цена золота за грамм и `USD/RUB` стояли в HTML буквально, а `id` имели только `r-usd` и `r-rub`. Поэтому рефреш [1.9.2] (27-07-2026) обновил константы, а посетитель продолжал видеть `14.05.2026 / $151.18/г / ₽73.51 / ₽38 896` — цифры мая, рядом с пересчитанными по июльским константам золотыми. Это не «старое число», а класс расхождения: разметка и константы расходились молча и расходились бы дальше при каждом рефреше. Теперь у всех трёх строк есть `id` (`r-date`, `r-gold`, `r-usdrub`), и все пять значений врезки выводятся из одной строки констант.

### Changed
- **Курс золота и валюты обновлён** (ROADMAP 7.1, каденция Weekly, отставание ~30 дней). `GOLD_GRAM_USD` 131.54 → **148.76**, `USD_RUB` 78.11 → **84.46**, `RATES_DATE` «27 июля 2026» → «26 августа 2026». Производные `ZOL_USD` / `ZOL_RUB` пересчитываются формулами виджета: 460 → **521**, 35 931 → **44 004** (+13,3 % в долларах). Источники, оба без ключа и проверяемые с любой машины: ЦБ РФ [cbr-xml-daily.ru](https://www.cbr-xml-daily.ru/daily_json.js) — `USD 84.4635` на 26-08-2026 11:30 MSK; [api.gold-api.com/price/XAU](https://api.gold-api.com/price/XAU) — `$4627.100098` за унцию на 26-08-2026 13:53 UTC, делитель тройской унции 31.1034768 → `$148.76/г`. Перекрёстная проверка Swissquote XAU/USD bid 4623.301 / ask 4623.959 — расхождение ~0,08 %.
- **Устаревшие цифры курса вычищены из документации**: [`CLAUDE.md`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/CLAUDE.md), [`README.md`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/README.md), [`index.md`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/index.md), [`ARCHITECTURE.md`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/ARCHITECTURE.md). `CLAUDE.md` держал доh1508-овские `$151.18/г` и называл не тот файл (`afanasy_trade_marshruttnik.html`, где констант курса нет вообще); теперь там сказано, что единственное место с цифрами — `afanasy_trade_guide_v4.html`, названы оба источника и делитель. Историю (`CHANGELOG.md`, `.ai_state.md`, `GEMINI_FLASH_HANDOFF.md`) не трогали — она описывает то, что действительно вышло.

### Notes
- **ROADMAP 8.4 «broad hardcoded-color review» закрыта замером, а не правкой** — по собственному критерию строки «avoid churn unless a real theme/readability issue appears». Замер по 33 виджетам: 449 цветовых литералов против 2113 обращений `var(--…)`; из 449 **304** стоят внутри определений `--var:` (это и есть механизм палитры) и 145 применены напрямую в свойстве; из этих 145 только **6** дублируют переменную, определённую в том же файле — все шесть в [`afanasy_event_timeline.html`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/static/atlas/afanasy_event_timeline.html) как список цветов по категориям, остальные **139** одноразово-декоративные без переменной-эквивалента. Тёмная тема не «отсутствует у виджетов»: она централизована в общем [`static/atlas/css/atlas.css`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/static/atlas/css/atlas.css), который подключают **33 из 33**; `[data-theme="dark"]` переопределяет там 52 переменные напрямую и 70 суммарно через цепочки `var()`, а `js/atlas-theme.js` (32 из 33; исключение — `afanasy_map_spine.html`) ставит сам атрибут. Единственный правдоподобный механизм тихой поломки — переопределение любой из этих 70 переменных в локальном `:root` виджета — проверен и равен **нулю виджетов**.
- **ROADMAP 8.5 «full live GitHub Pages smoke test» исполнена против живого сайта**, кроме консольной ноги. Проверено 26-08-2026: лендинг 200 (13 765 Б, `Docusaurus v3.6.3`), canonical и `og:url` совпадают, hreflang `ru`/`en`/`x-default`; четыре бандла (`styles.e9963d43.css`, `runtime~main.f40d2f6e.js`, `main.c2fa8456.js`, `img/favicon.svg`) — 200; JSON-LD `Dataset` версии 1.1.0 и обе его `DataDownload` (`/datapackage.json`, `/downloads/places.lpf.geojson`) — 200; двери `/put`, `/atlas`, `/data`, локаль `/en/` и `/sitemap.xml` — 200; **все 33 виджета — 200, ни одного не-200**; общие ассеты `/atlas/css/atlas.css` (27 644 Б) и `/atlas/js/atlas-theme.js` (20 482 Б) — 200; все пять путей, которые виджеты действительно запрашивают (`atlas/data/places.csv`, `atlas/data/itinerary.csv`, `atlas/data/editions.csv`, `atlas/data/citations.csv`, `atlas/lib/countries-110m.json`) — 200.
- **Консольная нога 8.5 не исполнима с этой машины и переклассифицирована в дорожку B (нужен человеческий браузер).** Замер: встроенный браузер харнесса блокирует подгрузку подресурсов на стороне клиента — `net::ERR_BLOCKED_BY_CLIENT` на четырёх URL и на лендинге, и на странице виджета, тогда как `curl` тянет ровно те же четыре URL с кодом 200 (74 242 / 6 558 / 438 082 / 296 Б). То есть это ограничение инструмента, а не дефект сайта, и «консоль чиста» отсюда нельзя ни подтвердить, ни опровергнуть.
- Косметическое наблюдение, в дефекты не заведено: `<title>` лендинга рендерится удвоенным — «Афанасий Никитин — Атлас | Афанасий Никитин — Атлас» (столкновение title и tagline в Docusaurus).

## [1.9.3] - 2026-08-26

Documentation truth-pass against the working tree ([H3003](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H3003-Opus_multi_stale-roadmap-s5-dh-narrative-ask-replan_17.08.26.md), slice 5 of the stale-roadmap `/ask` batch); executor Opus 5 (`claude-opus-5`). Docs-only release — no site code, no `data/` change, dataset version stays 1.1.0.

### Fixed
- **`ROADMAP.md` claimed a PWA that had been deleted nine weeks earlier.** Commit `f54d64d` (10-07-2026, [PR #34](https://github.com/gasyoun/AfanasiyNikitin/pull/34), H486) removed `sw.js`, `manifest.json`, `index.html` and `check_sw.html` in the Docusaurus rebuild, and nothing replaced them — `package.json` carries no `@docusaurus/plugin-pwa`. Six roadmap statements were silently falsified by that one commit and are now corrected against the tree: 1.3 (hand-written card hub) and 4.1/4.2 (Service Worker, installable manifest) → ❌ Removed with the deleting commit cited; 4.5 (real-device PWA validation), which had stood as the file's single 🔴 «do next» item, → ❌ Not executable; 5.1 (full-text search) → ❌ Regressed — `docusaurus.config.mjs` has no Algolia block and `package.json` no local-search plugin, so category browsing survives as the `/atlas/` IA but site-wide search exists nowhere; 8.5's «Service Worker» smoke-test leg dropped. Phase 4's header is ❌ Removed, Phase 5's 🟡 4-of-5, and the `## Priority Summary` no longer promotes a dead item to High priority.
- **Stale counts corrected in `ROADMAP.md`, `CLAUDE.md` and `README.md`.** «29 interactive visualizations» → **33** (the tree carries 33 widget pages under `static/atlas/`; this CHANGELOG already records the climb 29 → 31 → 32 → 33), and «9 FAIR datasets» → **18 declared resources** = 12 CSV datasets + 6 derived exports per `datapackage.json`. Both were accurate when written and simply never bumped — `legs`/`events`/`edges` landed in `80986b8` on 2026-06-01, the same date as the snapshot line they aged out of.
- **`ROADMAP.md` 7.3 pointed at a filename that has never existed** in this repository (`afanasy_citations_stats.html`); the real citation widget is [`afanasy_citations_v2.html`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/static/atlas/afanasy_citations_v2.html).
- **Phase 6's ⬜ Planned header contradicted its own three 🟢 rows** and is now ✅ Complete; Phase 7's header is 🟡 Ongoing.

### Added
- **`ROADMAP.md` «Status check 26-08-2026 (H3003)»** — a falsification table (row · claim · what the tree shows · evidence), a «verified still true» list so a later pass does not re-audit 4.3/4.4/5.2–5.5/6.1–6.3/8.1–8.4, and a lane table re-sorting every open item by **who can unblock it**: agent-doable now (7.1 rate refresh, 8.4 colour review, 8.5 live smoke test) · waiting on an artefact (7.2 Khrustalev errata, 7.3 new publications) · needing a human ruling (restore offline support or record the PWA abandoned; restore site-wide search or record it dropped; 4.5, which needs both).

### Notes
- ROADMAP 7.1's gold/currency rate is ~30 days stale against its own «Weekly» cadence (`RATES_DATE` «27 июля 2026»), and `CLAUDE.md` still quotes the pre-[1.9.2] $151.18/g. Refreshing a live rate is a product update, not roadmap hygiene — H3003 recorded the staleness and deliberately did not execute it.
- Historical entries below that reference `index.html` or the `afanasy-atlas-v13`/`v14` Service Worker caches describe releases that really shipped and were **not** rewritten. This file is append-only.

## [1.9.2] - 2026-07-27

Gold/currency rate refresh in the trade widget ([H1508](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H1508-Sonnet_AfanasiyNikitin_afanasiynikitin-gold-rate-refresh_22.07.26.md)); executor Sonnet 5 (`claude-sonnet-5`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Changed
- **Stale gold/currency conversion rates refreshed** in `static/atlas/afanasy_trade_guide_v4.html` (line 163) — `RATES_DATE` had sat at "14 мая 2026" (~10 weeks stale). `GOLD_GRAM_USD` 151.18 → 131.54 (spot gold ≈ $4,090.57/oz on 27 July 2026, per TradingEconomics/Fortune), `USD_RUB` 73.51 → 78.11 (TradingEconomics, 27 July 2026), `RATES_DATE` → "27 июля 2026". Derived `ZOL_USD`/`ZOL_RUB` recompute automatically from the `Math.round(...)` formulas already in the widget (460 / 35 931); no other markup or logic touched.

## [1.9.1] - 2026-07-12

Concordance-page restoration + a Minimal design mockup ([H832](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H832-Opus_AfanasiyNikitin_concordance-index-minimal-mockup_12.07.26.md), part of the [H563](https://github.com/gasyoun/Uprava/blob/main/handoffs/H563-Fable_Uprava_dashboard-redesign-4-directions_11.07.26.md) org-wide dashboard/index redesign fan-out); executor Opus 4.8 (`claude-opus-4-8`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Fixed
- **`static/atlas/afanasy_concordance_index.html` was completely non-functional and is now restored.** The H486 Docusaurus rebuild ([1.6.0], commit `f54d64d`, where the file was first added) left it corrupted in two places, so the entire ~1024-line inline script never executed — **no toponym/person list, no search, no detail cards**, standalone *and* in the iframed `<AtlasFigure>` widget. (1) The floating theme-toggle `<button style="…">` was truncated mid-value at `box-sh`, its quote/`>` never closed, and the `</button>` + the `<script src="js/atlas-data.js">` / `js/atlas-theme.js` includes + the inline `<script>` opener were all dropped (the whole script was swallowed as an unterminated button attribute — `document.scripts` was empty). Restored from the healthy sibling `afanasy_gantt.html`. (2) A duplicated 123-line block of detail-render code had been spliced past the real IIFE close (`})();m: 8px;">…`), introducing a `SyntaxError`; removed (the truncated script is validated by `node --check`, and every function it calls is defined once before the close). The page now renders the real 25 toponyms + 15 historical figures from `js/atlas-data.js`, with working search and detail cards. It was the **only** one of the 33 atlas pages affected.

### Added
- **Minimal design-direction mockup for the concordance index** — [`static/atlas/mockups/minimal.html`](https://github.com/gasyoun/AfanasiyNikitin/blob/main/static/atlas/mockups/minimal.html), a non-destructive restyle of the (now-working) concordance page into the H563 **Minimal** direction: paper-white surfaces, one restrained indigo accent, hairline rules, near-flat shadows, sans (Inter) title, plus a Minimal dark-mode remap. Implemented as a token-override layer over `css/atlas.css`'s primitive ramps, so the page's markup and full inline script stay **byte-identical** to the live page (verified by `diff`); a `<base href="../">` lets it live one folder down while keeping the original relative asset/nav paths. The live page is untouched — a human picks the winning direction per H563.

## [1.9.0] - 2026-07-12

Citation-export feature ([PR #42](https://github.com/gasyoun/AfanasiyNikitin/pull/42), [H766](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H766-Fable_AfanasiyNikitin_citation-export-54_12.07.26.md)); executor Opus 4.8 (`claude-opus-4-8`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Added
- **Citation ("Цитировать") button on every atlas figure** (ROADMAP 5.4, [H766](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H766-Fable_AfanasiyNikitin_citation-export-54_12.07.26.md)) — a "Цитировать" control now sits in both citation surfaces: the widget export toolkit (`static/atlas/js/atlas-export.js`, next to SVG/PNG/Встроить) and the `<AtlasFigure>` toolbar (next to "⧉ Embed"). It opens a modal with two ready-to-copy blocks: a **BibTeX** `@misc` record (`author = {Gasūns, Mārcis}`, widget title, `year = {2026}`, `howpublished = {\url{…}}`, note with site name + CC-BY-4.0 + access date) and a **GOST-style Russian reference** (`Гасунс М. <виджет> // Афанасий Никитин — интерактивный атлас. 2026. URL: … (дата обращения: DD.MM.YYYY)`). Both point at the canonical published URL (`https://gasyoun.github.io/AfanasiyNikitin/atlas/<widget>.html` — from `useDocusaurusContext().siteConfig.url` in React, hard-coded canonical base in the widget toolkit), never the dev host; the access date is computed at open time. Rights-clear (RIGHTS.md): inputs are the project's own CC-BY-4.0 metadata — page title/URL + `CITATION.cff` author — no in-copyright text. Widget-toolkit copy falls back to `document.execCommand('copy')` and the React modal to `window.prompt` where the async Clipboard API is unavailable.

## [1.8.0] - 2026-07-12

Release cut for the H719 embed-button work landed in [PR #39](https://github.com/gasyoun/AfanasiyNikitin/pull/39) (11-07-2026); promoted to a release by Fable 5 (`claude-fable-5`). Site-only release — no `data/` change, dataset version stays 1.1.0.

### Added
- **Embed-code button on every atlas figure** (ROADMAP 6.2, [H719](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H719-Fable_AfanasiyNikitin_fair-lod-next-rights-clear_11.07.26.md)) — `<AtlasFigure>`'s toolbar now has a "⧉ Embed" button next to fullscreen/"Открыть отдельно" that copies a ready-to-paste `<iframe>` snippet pointing at the canonical published widget URL (`https://gasyoun.github.io/AfanasiyNikitin/atlas/<widget>.html`, via `useDocusaurusContext().siteConfig.url` so it's correct regardless of dev/preview host), for reuse on other websites or DH platforms per RIGHTS.md (the widgets are the project's own CC-BY-4.0 analytical layer — no in-copyright text involved). Falls back to a `window.prompt` with the snippet if `navigator.clipboard.writeText` is unavailable. Single component change covers all 33 atlas pages.

## [1.7.0] - 2026-07-10

MG's rulings on H486/H490's three open `@DECIDE` items ([H498](https://github.com/gasyoun/Uprava/blob/main/handoffs/archive/H498-Sonnet_AfanasiyNikitin_decide_followup_i18n_tools_split_10.07.26.md)). Executor: Sonnet 5 (`claude-sonnet-5`).

### Added
- **English (`en`) locale content** — the site declared `locales: ['ru', 'en']` since H486 but shipped no translated content (the `en` build silently fell back to Russian strings). Now populated per MG's ruling (**captions + data docs, not the narrative**): all 32 themed atlas pages + the new tools page (title, `<AtlasFigure>` caption/trust-block), the six theme + one tools sidebar category labels, the `/atlas/` and `/data/` landing pages, all three `/data/` docs pages (model, provenance), and UI chrome (navbar, footer, landing-page `<Translate>` strings) under `i18n/en/`. `/put/` (the narrative) deliberately stays Russian-only. `scripts/generate-atlas-mdx.mjs` now generates RU and EN atlas content from one shared data table so the two languages can't drift apart structurally.

### Changed
- **`afanasy_video_export.html` moved out of the atlas gallery into its own "Инструменты"/"Tools" section** (`atlas-docs/instrumenty/`), per MG's ruling and the design spec's own §4.1 recommendation ("belongs behind a tools divider, not in the gallery proper") — previously it sat inside "Метод и историография" with only an inline note distinguishing it. The six analytical themes go from 33 combined pages to 32; the new tools section holds the 33rd.
- Internal `/atlas/` cross-links switched from root-relative (`/atlas/...`) to file-relative MDX paths (`./theme/slug.mdx`) so they resolve correctly under both the `ru` and `en` locale prefixes.

### Notes
- Build green in both locales, zero broken links.
- Narrative-timing `@DECIDE` closed by superseding event: H490 had already shipped the full 7-chapter spine before the ruling landed, satisfying "launch now" — `put-docs/` untouched this pass.
- Known residual: the browser-tab `<title>` suffix (site name/tagline from `docusaurus.config.mjs`) still renders in Russian on `en` pages — Docusaurus doesn't localize `config.title` per-locale out of the box. Each page's own title segment (e.g. "Atlas", "Video Export") is correctly translated; only the trailing site-name suffix is not.

## [1.6.0] - 2026-07-10

On top of the H486 Docusaurus rebuild ([PR #34](https://github.com/gasyoun/AfanasiyNikitin/pull/34), which predates this entry and was not separately changelogged). Executor: Fable 5 (`claude-fable-5`), handoff H490.

### Added
- **`/put/` narrative spine** — seven chapters + intro in `put-docs/`, organized by the medieval text's own three-seas structure (Русь · Каспий и Персия · Ормуз—Индия · Индия · вера и календарь · возвращение · судьба текста). Rights-safe by construction (RIGHTS.md): keyed to the public-domain «Хожение» (quoted with attribution, incl. the project's own CC-BY renderings from `ATLAS.PASSAGES`) and the project dataset; Khrustalev (2026) cited for dated facts only, never restated as structure. Each chapter embeds 2–3 `<AtlasFigure>` figures with real per-figure trust blocks.
- **`/data/` documentation** — `intro` rewritten + new `model` (12 tables, keys, epistemic/certainty conventions) and `provenance` (sources & rights, reconciliation method, computable chronology, quality report, dataset-vs-site versioning) pages, digesting `data/README.md` for the site.

### Changed
- **§5 design system finalized** (the pass H486 deferred): primitive palette re-drawn in `static/atlas/css/atlas.css` — true parchment surface ramp (no pure white), warm sepia ink ramp with a de-saturated border step, and **киноварь (cinnabar) as the single accent** replacing amber; dark mode remaps the same ramps. Type rule applied: **PT Serif for narrative/content, Inter for chrome**, tabular figures for compared numbers; `src/css/custom.css` rebuilt to mirror the same tokens on the Docusaurus side (parchment background, serif content, rubric-styled «Хожение» blockquotes).
- **All 33 atlas MDX pages carry real trust blocks** — `scripts/generate-atlas-mdx.mjs` now holds per-visualization `source` metadata (actual artifact, n, date; counts audited against `data/*.csv`), replacing the generic placeholder; `video_export` is marked as a tool, not a finding (spec §4.1).

### Notes
- Build green in both locales, zero broken links; verified no gitignored in-copyright file (Khrustalev PDF/précis/article draft) enters `build/`.
- Open questions parked as `@DECIDE` in the Uprava GTD hub: narrative staging (shipped complete in RU as the conservative default), EN-locale scope (currently fallback, no translation authored), `video_export` retention (kept, behind a tool note).

## [1.5.0] - 2026-06-14

### Added
- **New widget `afanasy_lod_coverage.html` (Связанные данные)** — a Linked-Open-Data coverage dashboard: KPI cards (29/41 reconciled to Wikidata; places 22/26 and people 7/15 confirmed; 2 honestly open), reconciliation-status stacked bars (places/people), authority-coverage bars (Wikidata / GeoNames 20/26 / Pleiades 2/26 / VIAF 3/15), and a filterable 41-entity table (all / places / people / open) linking out to each authority record. Spine-driven: recomputes from `data/places.csv` + `data/people.csv` at boot (`window.__LO_SOURCE`) with a bundled fallback. Wired into `index.html` (statistical category, card 32 — atlas now 32 widgets), `sitemap.xml`, the Service Worker cache (`afanasy-atlas-v14`), and `README.md`.
- **Data-quality report (`data/QUALITY.md` + `tools/data_quality.py`).** An informational completeness report over the spine: per-dataset row counts and per-column fill rates, plus focused coverage tables for `source_page` (page-level citations — currently 0% on places/itinerary/people/editions/citations, the book-companion rigor target), `name_en`, Wikidata reconciliation, and the epistemic/certainty mix. Regenerated by `tools/build_all.py`; linked from `data/README.md`.
- **CI widget-drift gate (`tools/validate_widgets.cjs`).** A browser-free Node check (wired into the `data-validate` workflow) that evals each spine widget's embedded `*_BUNDLED` fallback and compares the CSV-derived fields against `data/*.csv` — so a `data/` edit that isn't mirrored in a widget's offline fallback now fails CI. Covers all 6 spine widgets (people-network, citations, editions, event-timeline, epistemic-lens, lod-coverage).

### Fixed
- **People-network offline fallback miscoloured Дьяк Мамырев.** The bundled `NODES_BUNDLED` had `mamyrev` as `type:'help'` while `people.csv`/`edges.csv` say `indirect`; surfaced by the new drift gate. The live spine path was already correct — only the `file://`/offline fallback was affected. Now `indirect`.

### Changed
- **Shared spine loader (`js/atlas-spine.js`).** The 6 spine-driven widgets that read `data/*.csv` (people-network, citations, editions, event-timeline, epistemic-lens, lod-coverage) each carried an identical copy of the RFC4180 `parseCSV`; extracted it into one shared `window.AtlasSpine.parseCSV` (+ a `fetchText` helper), loaded in `<head>` and cached by the Service Worker (`afanasy-atlas-v15`). Bundled fallbacks unchanged — a missing/late script still degrades to bundled data. Verified in headless Edge: all 6 still activate the spine (correct row counts) and fall back under `file://`.

## [1.4.0] - 2026-06-14

### Added
- **New widget `afanasy_epistemic_lens.html` (Как мы это знаем)** — an epistemic breakdown of the atlas: per-dataset 100%-stacked bars by `epistemic` (text / reconstruction / localization / model / hypothesis) across all 9 epistemic-bearing datasets (286 rows; only 22 are directly text-attested), plus a 29-waypoint route strip coloured by each place's localization epistemic/certainty that surfaces the disputed stops (Aland, Kallur, Somali coast). Click a waypoint → detail with epistemic/certainty badges, a route-map link (`?wp=`), and Wikidata. Spine-driven: recomputes the aggregate from `data/*.csv` at boot (`window.__EL_SOURCE` reports `spine`/`bundled`) with a precomputed bundled fallback. Wired into `index.html` (statistical category, card 31 — atlas now 31 widgets), `sitemap.xml`, the Service Worker cache (`afanasy-atlas-v13`), and `README.md`.

## [1.3.0] - 2026-06-14

### Changed
- **Decoupled the dataset version from the site release.** `datapackage.json` / `CITATION.cff` / `.zenodo.json` / the `schema.org/Dataset` block now track the *data* only and are set back to **1.1.0** (the last release in which `data/` actually changed — the genadiy reconciliation); v1.2.0 was widget-only, so the dataset version no longer follows it. The two tracks and the DOI implication are documented in [data/README.md](https://github.com/gasyoun/AfanasiyNikitin/blob/main/data/README.md#versioning-dataset-vs-site).

## [1.2.0] - 2026-06-14

### Added
- **New widget `afanasy_event_timeline.html` (Хронология событий)** — an interactive timeline of the 12 key events of 1467–1475 (from [data/events.csv](https://github.com/gasyoun/AfanasiyNikitin/blob/main/data/events.csv)), spine-driven from day one: nodes are colour-coded by category, and clicking an event cross-links to its place on the route map (`?wp=`) and its actors in the people network (`?node=`), with `epistemic`/`certainty` badges and an accessible data table. Reads `data/events.csv` + places/people/itinerary at boot (dependency-free CSV parser; `window.__ET_SOURCE` reports `spine`/`bundled`) with a denormalised bundled fallback for offline/`file://`. Wired into `index.html` (chronological category, card 12 — atlas now 30 widgets), `sitemap.xml`, the Service Worker cache (`afanasy-atlas-v12`), and `README.md`.

## [1.1.0] - 2026-06-13

### Added
- **Discoverability** — `sitemap.xml` (31 pages) + `robots.txt`, and Open Graph / Twitter-card meta + a canonical link on `index.html` for social sharing and search engines.

### Changed
- **Reconciliation — 3 open items resolved.** **genadiy** → **Q4135475** (Геннадий Кожин, Bishop of Tver 1461–1477) confirmed and threaded into `data/people.csv`, `tools/reconcile.py` `PERSON_OVERRIDE`, and the RDF `owl:sameAs` (people now 7/15 confirmed). **mamyrev** and **kallur** investigated and deliberately left blank — no Wikidata record exists for the dyak Vasily Mamyrev, and the famous Kollur Mine (Q6427412) is 17th-century (anachronistic for 1470); rationale recorded in `data/reconciliation.md` + a `RESEARCH_NOTES` map in `reconcile.py` so it survives regeneration.
- **`CITATION.cff` / `.zenodo.json` author** — replaced the `gasyoun` username placeholder with the real author name (Mārcis Gasūns) ahead of the citable release / DOI.
- **`afanasy_citations_v2.html` migrated onto the data spine** — the 12-decade citation chart now reads its numbers (`total` / `ru` / `foreign` / `translations`) from [data/citations.csv](https://github.com/gasyoun/AfanasiyNikitin/blob/main/data/citations.csv) at boot (dependency-free CSV parser; bundled `DEC_BUNDLED` remains the presentation layer — labels, colour tokens, events/notes — and the hard fallback for `file://`/offline; `window.__CI_SOURCE` reports `spine`/`bundled`). Adds the accessible-data-table + `epistemic`/`certainty` badge pattern (canvas marked `role="img"` with `aria-describedby`) — the table makes explicit that these are `model` (estimated attention), not bibliometry. Verified in headless Edge: spine activates over HTTP with the chart numbers unchanged, falls back cleanly under `file://`, clean console.
- **`afanasy_editions_v3.html` migrated onto the data spine** — the cover shelf now merges structured edition metadata (`year` / `editor` / `place` / `publisher` / `kind`) from [data/editions.csv](https://github.com/gasyoun/AfanasiyNikitin/blob/main/data/editions.csv) at boot, joined by `edition_id` (bundled `EDS_BUNDLED` keeps the hand-drawn SVG covers, colours, tags, and c1/c2/q/disc narrative as the presentation layer + hard fallback; `window.__EW_SOURCE` reports `spine`/`bundled`). Adds an accessible data table (year / edition / editor / place / publisher / type) with the shelf marked `role="list"` + `aria-describedby`, and a `kind` badge in the detail panel. Verified in headless Edge: spine activates over HTTP with the covers and years unchanged, falls back cleanly under `file://`, clean console.

## [1.0.0] - 2026-06-13

### Added
- **FAIR data spine (`data/`)** — 9 machine-readable datasets (sources, places, itinerary, people, editions, citations, trade, 104 manuscript fragments, computed calendar) described by a Frictionless `datapackage.json`. Every row carries `epistemic` (text / reconstruction / localization / model / hypothesis) and `certainty` labels; data licensed **CC-BY-4.0** (`RIGHTS.md`).
- **Linked Open Data** — places & people reconciled to Wikidata / GeoNames / Pleiades / VIAF (`tools/reconcile.py`; audit + open-items in `data/reconciliation.md`). Gazetteer exported as **Linked Places Format** (`data/places.lpf.geojson`); route as GeoJSON + **Linked Traces** (`data/route.geojson`, `data/itinerary.lt.json`) for the World Historical Gazetteer (`SUBMISSION_WHG.md`).
- **Reproducible computus** (`tools/computus.py` → `data/calendar.csv`) — computes Orthodox Easter, Great Lent and Ramadan/Eid 1467–1475 and independently reproduces Khrustalev's dating anchors (Easter 1469/1474; Great Lent ∩ Ramadan in March 1470).
- **Spine-driven map PoC** `afanasy_map_spine.html` — renders the 29-point route directly from `data/*.csv` with click-through Wikidata links (no hardcoded coordinates).
- **`afanasy_people_network.html` migrated onto the data spine** — the social graph (15 people, 17 ties) now builds from `data/people.csv` + `data/edges.csv` at boot (dependency-free CSV parser; the bundled arrays remain the layout/narrative layer and the hard fallback for `file://`/offline). Added the accessible-data-table + `epistemic`/`certainty` badge + Wikidata-link pattern (canvas marked `role="img"` with `aria-describedby`), and **corrected the Bahmani sultan's name** from the atlas's erroneous «Махмуд III» to **Мухаммад III (Лашкари)** per the reconciled record. Verified in headless Edge: spine activates over HTTP, falls back cleanly under `file://`, clean console.
- **CI** `data-validate` workflow + tracked `tools/validate_data.py` / `tools/validate_lpf.py` — gate data integrity (BOM, PK/FK, controlled vocabularies, coordinate/citation sanity, the qid⟷confirmed invariant, LPF structure) on every push.
- **Citability** — `CITATION.cff`, `.zenodo.json`, and a `schema.org/Dataset` JSON-LD block in `index.html` (Google Dataset Search).
- **New widget `afanasy_prayer_interlinear.html`** — word-by-word interlinear of Afanasiy's polyglot prayers (Ф. 49, Ф. 50–51, Ф. 97, and the closing doxology Ф. 104), decoding the Cyrillic transcription as the Basmala, Shahada, Qur'an 59:22–24 and the chain of the Beautiful Names of Allah (28 identified). Three modes (Чтение / Подстрочник / 99 имен), per-word detail panel, language filter, Arabic-script toggle, and a stat bar; reuses the shared `--viz-language-*` palette and cross-links to the language map, manuscripts, and religious-crisis widgets. Raw text and lament glosses follow the 1986 academic edition via Khrustalev 2026; name identification follows the standard Asmā' al-ḥusnā. Wired into `index.html` (textual category, card 16), the overview, the Service Worker cache (`afanasy-atlas-v9`), `index.md`, and `README.md`.
- Added a local SVG favicon and linked it from all atlas HTML pages, the web app manifest, and the Service Worker cache.
- Cross-linked related widgets: calendar event details now open the matching route-map waypoint; Bidar economics entries open Bidar on the map; manuscript passages open a focused Gantt timeline period.
- `index.html`: added search, category filters, and a collapsible question/scenario section for navigating the current 21-widget atlas.
- Added PWA metadata and a Service Worker cache shell so the atlas can be installed and served from local cached assets when available.
- **Web fonts**: Inter (body/UI) + Playfair Display (headings) via Google Fonts `@import` in `atlas.css`.
- **Keyboard shortcuts** on all 22 pages: `Esc` → return to atlas, `D` → toggle dark/light theme.
- **Accessibility**: `aria-label` on all theme toggle buttons; global `:focus-visible` outline styles; `button:active` press feedback.
- **Hero gradient** on index.html header with animated radial glow pulse.
- **Sticky filter bar** on index.html (`position: sticky; backdrop-filter: blur(12px)`).
- **Page entry animation**: `fadeSlideIn` 0.35s ease-out on `.vis-container` and `.container`.
- **Type scale CSS variables**: `--text-xs` through `--text-2xl` in `atlas.css`.
- **Chart dark-mode variable**: `--color-chart-silence` for light/dark-safe chart fills.
- **Meta description** tag on index.html for SEO.
- Added compact `Атлас / текущая визуализация` breadcrumbs to all 21 widget pages.

### Changed
- `README.md`: added a "Данные и повторное использование (FAIR / Linked Open Data)" section; corrected the widget count 28 → 29 (added the live `afanasy_parvat.html` row).
- **Removed two in-copyright-derived files from the public repo** (`tetradi_hrustalev_2026.md`, `article_drevnyaya_rus_draft.md`) — kept locally, added to `.gitignore`; rationale in `RIGHTS.md`.
- Tightened the shared visualization shell spacing in `css/atlas.css`, bringing the map, Gantt, people network, and several compact widgets back within a 1366×768 viewport.
- `afanasy_trade_marshruttnik.html`: moved goods badges, legend outlines, and the trade-map Canvas palette onto shared atlas color tokens.
- `afanasy_borders_animation.html`: moved event accents, legend swatches, Canvas basemap colors, labels, active marker, and Ottoman expansion arrows onto shared atlas color tokens.
- `afanasy_borders_animation.html`: moved historical-state Canvas polygon fill/stroke colors into local CSS variables.
- `afanasy_editions_v3.html`: moved generated SVG book-cover colors and edition detail accents into local CSS variables while preserving the existing reconstructed cover palettes.
- `afanasy_v8_text_map.html`: moved the route-map Canvas basemap, route, waypoint, and passage-active colors onto shared world/accent/text tokens.
- `afanasy_video_export.html`: moved the video-export Canvas/HUD route palette into local CSS variables and aligned record/link accents with shared atlas tokens.
- `afanasy_video_export.html`: moved light/dark historical-state Canvas polygon colors into local `--ve-state-*` variables.
- `afanasy_bestiary.html`: moved generated SVG illustration colors into local CSS variables while preserving the existing bestiary artwork.
- `css/atlas.css`, `index.html`, `afanasy_v8_text_map.html`: added shared shadow tokens and moved the index/route-map theme-toggle shadow to `--shadow-floating-control`.
- `afanasy_gantt.html`, `afanasy_calendar_pascha_islam.html`, `afanasy_economics_prices.html`: moved theme-toggle shadows to the shared `--shadow-floating-control` token.
- `afanasy_citations_v2.html`, `afanasy_people_network.html`, `afanasy_religious_crisis.html`: moved theme-toggle shadows to the shared `--shadow-floating-control` token.
- `afanasy_language_map_v2.html`, `afanasy_historiography.html`, `afanasy_emotional_arc.html`: moved theme-toggle shadows to the shared `--shadow-floating-control` token.
- `afanasy_manuscripts.html`, `afanasy_speed_land_sea.html`, `afanasy_trade_guide_v4.html`: moved theme-toggle shadows to the shared `--shadow-floating-control` token.
- `three_travelers_comparison.html`, `afanasy_world_before_after.html`, `afanasy_trade_marshruttnik.html`: moved theme-toggle shadows to the shared `--shadow-floating-control` token.
- `css/atlas.css`, `afanasy_trade_guide_v4.html`, `khozheniye_composition_tree.html`: added shared popover/detail shadow tokens and moved the trade tooltip plus composition detail panel/theme toggle onto them.
- `check_sw.html`: moved the Service Worker/PWA utility page colors into local CSS variables.
- Updated `ROADMAP.md`, `AI_STATE.md`, and `GEMINI_FLASH_HANDOFF.md` for a new-chat handoff: current completed phases, pushed state, clean audit patterns, and next recommended work.
- Updated README/index/architecture documentation to describe bundled local atlas assets and the current 21-widget count.
- Extracted the shared visualization design system into `css/atlas.css`; all 13 existing widget HTML files now link to the shared stylesheet and keep only widget-specific CSS inline.
- Bundled D3 v7, TopoJSON 3, world-atlas 110m data, and Tabler Icons under `lib/`; all current HTML pages now reference local assets instead of external CDNs.
- Centralized the route map and Gantt timeline datasets into `js/atlas-data.js`; `afanasy_v8_text_map.html` and `afanasy_gantt.html` now consume shared `window.ATLAS` data.
- Extracted the repeated dark/light theme toggle script into `js/atlas-theme.js` for the index and 13 established visualization pages.
- **`--color-text-secondary`** darkened from `#6e5e54` to `#5e4e44` for WCAG AA contrast compliance.
- **`--font-sans`** updated to `'Inter', -apple-system, …` (was system-stack only).
- **`--font-display`** added: `'Playfair Display', Georgia, serif` — applied to all `h1`/`h2` headings.
- **Card hover effect** upgraded to parchment-tone glow shadow with `:active` press feedback and smooth cubic-bezier transition.
- **Theme toggle button**: removed inline `transition` from all 21 sub-pages (now CSS-driven with spring cubic-bezier + rotate on active).
- **Mobile responsive**: bestiary grid 2-col → 3-col; filter pills min-height 44px; emotional arc dims 4-col → 2-col.
- **Global**: `font-variant-numeric: tabular-nums`, `-webkit-font-smoothing: antialiased`, `scroll-behavior: smooth`.
- **Smooth scroll**: filter pill click on index.html now scrolls to first visible section.
- **Footer**: hardcoded `color: #bbb` → `var(--color-text-secondary)` for dark-mode compatibility.
- **ROADMAP.md**: marked Phases 2b, 3, 4 as complete; updated priority summary.
- **`afanasy_economics_prices.html`**: SVG region/economics fills now use shared `--viz-region-*` and `--viz-economic-*` variables instead of inline hex colors.
- **`afanasy_calendar_pascha_islam.html`**: holiday legend and SVG fills now use shared `--viz-calendar-*` variables instead of widget-local hex colors.
- **`afanasy_citations_v2.html`**: citation cards, series, wave markers, legends, and Canvas labels now resolve through shared `--viz-citation-*` tokens and redraw correctly after a theme toggle.
- **`afanasy_citations_v2.html`**: removed the remaining hardcoded Canvas color fallbacks; chart drawing now depends on resolved CSS variables only.
- **`afanasy_religious_crisis.html`**: religious concept cards, legend dots, SVG annotations, ratio shading, and detail badges now resolve through shared `--viz-religion-*` tokens.
- **`afanasy_historiography.html`**: timeline events, era bands, navigation accents, detail headers, and tags now resolve through shared `--viz-hist-*` tokens.
- **`afanasy_historiography.html`**: removed the remaining JS hex fallback table and manual `rgba(...)` alpha helper; dynamic accents now use `color-mix(...)` against shared CSS variables.
- **`afanasy_religious_crisis.html`**: removed the remaining JS color fallbacks and manual `rgba(...)` alpha helper; SVG/detail accents now use `var(...)` plus `color-mix(...)`.
- **`khozheniye_composition_tree.html`**: manuscript/chronological node colors now resolve through shared `--viz-comp-*` tokens with theme-aware SVG fills.
- **`khozheniye_composition_tree.html`**: removed the remaining JS hex fallback table and manual `rgba(...)` alpha helper; SVG node fills now use `color-mix(...)` against shared CSS variables.
- **`afanasy_people_network.html`**: relationship legend, Canvas node/edge palette, labels, and detail accents now resolve through shared `--viz-network-*` tokens.
- **`afanasy_people_network.html`**: removed the remaining hardcoded Canvas color fallbacks; node/edge drawing now depends on resolved CSS variables only.
- **`afanasy_language_map_v2.html`**: language highlights, cards, legends, and timeline/detail bars now resolve through shared `--viz-language-*` tokens.
- **`afanasy_speed_land_sea.html`**: stay markers, label arrows, and tooltip shadow now use shared atlas variables instead of widget-local colors.
- **`afanasy_manuscripts.html`**: manuscript-list colors and diff highlights now resolve through shared `--viz-manuscript-*` variables, including dynamic column headers and note outlines.
- **`afanasy_emotional_arc.html`**: emotional-dimension colors and the silence zone now resolve through shared atlas variables instead of widget-local color literals.
- **`afanasy_gantt.html`**: movement, region, event, duration-label, and tooltip colors now resolve through shared atlas variables.
- **`afanasy_world_before_after.html`**: before/after map labels, detail chips, and Canvas map palettes now resolve through shared `--viz-world-*` variables.
- **`three_travelers_comparison.html`**: Canvas basemap, shared-waypoint accents, legend, and timeline text now resolve through shared atlas/world-map variables.
- **`afanasy_trade_guide_v4.html`**: city selection states, price/margin/risk colors, route badges, and inline result fills now resolve through shared economic/region variables.

### Fixed
- `three_travelers_comparison.html`: bounded the route info panel and trimmed the Canvas display height so Mahmud Gavan solo mode stays within a 1366×768 viewport.
- `afanasy_gantt.html`: tightened the focused Gantt SVG height so `?focus=...` views remain within a 1366×768 viewport.
- `afanasy_emotional_arc.html`: added the missing pronoun/loneliness values for the final four route points, removing SVG `NaN` rendering errors when selecting "Одиночество"; slightly reduced chart height so the active detail view stays within 1366×768.
- `afanasy_citations_v2.html`, `afanasy_religious_crisis.html`, `afanasy_emotional_arc.html`, and `khozheniye_composition_tree.html`: constrained chart/detail heights so their primary interactions stay within 1366×768.
- `afanasy_video_export.html`: compacted the preview canvas, controls, status line, and note so playback/slider/theme interactions fit within 1366×768.
- `afanasy_trade_marshruttnik.html`: constrained the trade-map canvas and details panel so filter/map/theme interactions fit within 1366×768.
- `three_travelers_comparison.html`: compacted traveler cards and map height so four-traveler toggles fit within 1366×768.
- `afanasy_manuscripts.html`: switched the manuscript comparison to a two-column desktop layout with bounded proof/comparison panels so passage, note, Gantt-link, and theme interactions fit within 1366×768.
- `afanasy_bestiary.html`: compacted the illuminated-card grid and bounded the detail panel so card selection and theme interactions fit within 1366×768.
- `afanasy_borders_animation.html`: compacted the border-animation canvas and event list so event clicks and theme interactions fit within 1366×768.
- `afanasy_language_map_v2.html`: switched the language map to a two-column desktop layout with bounded passages and detail panels so filters, timeline clicks, and theme interactions fit within 1366×768.
- `afanasy_trade_guide_v4.html`: compacted the city pickers, rate/result panels, and made the goods table internally scrollable so filtering, row details, price tooltips, and theme interactions fit within 1366×768.
- `afanasy_video_export.html`: added theme-aware Canvas basemap, route, waypoint, marker, label, loading, and video HUD colors for light/dark mode.
- `afanasy_world_before_after.html`: added theme-aware Canvas palettes for both before/after maps, route, markers, labels, and active highlights in dark mode.
- `afanasy_trade_marshruttnik.html`: added theme-aware Canvas basemap, route, port, label, and legend colors for dark mode; replaced an invalid CSS-variable string used as a Canvas fill color.
- `afanasy_borders_animation.html`: added theme-aware Canvas basemap, labels, active traveler marker, and year overlay colors for dark mode.
- `three_travelers_comparison.html`: added theme-aware Canvas basemap, labels, shared Hormuz marker, and legend colors for dark mode; corrected the Mahmud Gavan/Bidar typo.
- Removed literal old-range chronology strings from the calendar widget and project handoff/reference docs; public wording now keeps Khrustalev's 1467–1475 dating as the only explicit range.
- `afanasy_v8_text_map.html`: removed the global dark-mode canvas inversion path for the main route map and added theme-aware Canvas colors for basemap labels, route lines, waypoint labels, and the loading state.
- `sw.js`: aligned the offline cache list with the current widget filenames and bundled icon font file.
- `khozheniye_composition_tree.html`: added a manuscript-order vs chronological-writing-order toggle for the composition tree.
- `afanasy_emotional_arc.html`: added the 1471–1472 silence zone and the loneliness/pronoun analysis dimension.
- `afanasy_manuscripts.html`: added the Khrustalev chapter 3 quantitative leaf-size proof, including the two ~1160-character gaps and 9-notebook reconstruction.
- `three_travelers_comparison.html`: added Mahmud Gavan as the fourth comparative route.
- Wrapped the eight newly added widget pages in the standard standalone atlas shell with shared CSS, local Tabler Icons, back navigation, and the shared theme toggle.
- `index.html`/`README.md`: reconciled the expanded atlas count to 21 HTML widgets and renumbered homepage cards 1–20 in display order.
- Removed explicit legacy journey-date range strings from README and the new historiography/editions widgets while preserving the note that Khrustalev corrected the older chronology.
- `afanasy_world_before_after.html`: replaced late-added CDN D3/TopoJSON/world-atlas references with bundled local assets.
- `index.html`: repaired the book-summary download link by pointing it at the existing `tetradi_hrustalev_2026.md` while preserving the Russian download filename.
- Reconciled public visualization counts around the 13 existing HTML widgets in `index.html`, `README.md`, `index.md`, and `tmp.md`.
- `index.html`: renumbered homepage visualization cards sequentially from 1 to 12.
- Replaced hardcoded `body { color: #333; }` with `var(--color-text-secondary)` across the 12 affected visualization pages.
- `afanasy_gantt.html`: expanded the Khrustalev timeline with Bidar phases, Gulbarga, Kallur, Dabhol, the 1474 Somalia/Maskat return, the Persian return chain, Black Sea stops, and dated event markers.
- `afanasy_v8_text_map.html`: added the missing Khrustalev route waypoints (Lar, Aland, Gulbarga, Kallur, Dabhol, Somalia, Erzinjan, Platana, Balaklava/Gurzuf), replaced the generic west-coast placeholder with Dabhol, and re-indexed Gantt deep links to the new 28-point route.
- `afanasy_calendar_pascha_islam.html`: added the eight Khrustalev Easter observations with parallel true/observed Pascha tracks, drift markers, the 1470 Ramadan/Lent annotation, and compact no-scroll layouts for all calendar tabs.
- `afanasy_economics_prices.html`: replaced estimated horse-loss values with the exact Khrustalev data: 100 rubles purchase, 68 futuns sale, one-year ownership, 2.5 altyns per day in Bidar, and ruble/altyn/dengi conversions.
- **`index.html`**: added missing `<link rel="stylesheet" href="lib/tabler-icons.min.css">` — theme toggle icon was invisible on the main page.
- **`index.html`**: replaced hardcoded `style="color: #bbb;"` in footer with `var(--color-text-secondary)` for dark-mode compatibility.

---

## [1.2.0] — 2026-05-19

### Added
- **Dark / Light theme toggle** — floating ☀/🌙 button on `index.html`; preference saved to `localStorage`; propagates to all 14 visualization pages via `postMessage`-style CSS variable injection
- **`scratch/theme_injector.py`** — automation script that injects unified CSS variable blocks and theme-toggle logic into all visualization pages in batch
- **URL deep-link support** — `afanasy_v8_text_map.html` now accepts `?wp=N` query parameter to jump directly to waypoint N on load (used by Gantt chart links)
- **Gantt → Map navigation** — city labels and timeline bars in `afanasy_gantt.html` are now clickable SVG links pointing to the corresponding waypoint on the main map
- **Back button** — every visualization page now has a «← Вернуться в атлас» button in a sticky top header

### Changed
- **`index.html`**: removed «↓ Перейти к визуализациям» jump button; publisher info merged onto one subtitle line; М.Ю. Гасунс credit added; video export card moved to «Скачиваемые файлы» section; dark-mode CSS variables added; count corrected to 14 (removed non-existent `afanasy_religious_crisis.html` card)
- **All 14 visualization pages**: unified CSS variable system (`--color-*`, `--font-*`, `--border-radius-*`); responsive `max-height: calc(100vh - 280px)` on all Canvas/SVG containers — no vertical scroll on 1920×1080 or 1366×768 screens
- **`afanasy_v8_text_map.html`**: city/state label font 6.5 px → 9.5 px; waypoint label font 7.5 px → 10 px; active circle radius 5 → 7; inactive circle radius 3 → 4.5
- **`three_travelers_comparison.html`**: toggle logic rewritten — click to solo traveler, click same traveler again to restore all three (previous code had no reset path)
- **`afanasy_trade_marshruttnik.html`**: stats panel layout changed from vertical sidebar to horizontal dashboard row — eliminates vertical scrolling with 19 ports
- **`afanasy_borders_animation.html`**: animation speed factor 0.0006 → 0.00012 (5× slower)
- **`afanasy_speed_land_sea.html`**: SVG chart width 660 → 860, height 320 → 370; right margin 12 → 85 (room for right-side labels); typography enlarged
- **`afanasy_calendar_pascha_islam.html`**: timeline SVG 640×260 → 900×380; convergence chart 660×340 → 900×460; text sizes and dot radii enlarged
- **`afanasy_emotional_arc.html`**: SVG label font sizes enlarged (7 px → 10 px; 8 px → 10.5 px; 7 px → 9.5 px)
- **`afanasy_economics_prices.html`**: region color palette aligned with site-wide scheme — India `#be3c28`, Hormuz `#e0a020`, Persia `#b97314`, Russia `#3770be`; legend dots updated to match
- **`afanasy_gantt.html`**: CSS hover states for `svg text.gnt-lbl`; source note updated to mention click-to-map navigation; `CITY_TO_WP` mapping object added
- **`afanasy_language_map_v2.html`**: base font 13 px → 15 px; sub-elements enlarged proportionally
- **`afanasy_manuscripts.html`**: base font 13 px → 15 px; sub-elements enlarged proportionally
- **`khozheniye_composition_tree.html`**: base font 13 px → 15 px; node boxes enlarged (root 180×36 → 210×42; branch nodes 120×46 → 142×56); label line height 11 → 13.5; `labelSize` values updated

### Fixed
- `afanasy_video_export.html`: fixed stray `<` character before `<div id="status">` causing broken HTML parse
- `index.html`: removed link to non-existent `afanasy_religious_crisis.html`

---

## [1.1.0] — 2026-05-19 (earlier session)

### Added
- `afanasy_video_export.html`: restyled with site-wide dark parchment theme and back button header

### Changed
- `index.html`: header and subtitle first unified pass (publisher info, credit)
- All visualization pages: first pass of shared CSS variable injection via `wrap_visualizations.py` (later revised in v1.2.0)

---

## [1.0.0] — 2026-05-18 (initial commit `b5a6652`)

### Added
- **14 interactive visualization pages** across 5 categories:
  - Cartographic (6): `afanasy_v8_text_map`, `afanasy_video_export`, `three_travelers_comparison`, `afanasy_trade_marshruttnik`, `afanasy_borders_animation`, `afanasy_world_before_after`
  - Chronological (4): `afanasy_gantt`, `afanasy_speed_land_sea`, `afanasy_calendar_pascha_islam`, `afanasy_emotional_arc`
  - Textual / Linguistic (2): `afanasy_language_map_v2`, `afanasy_manuscripts`
  - Characters & Structure (1): `khozheniye_composition_tree`
  - Economics (1): `afanasy_economics_prices`
- **`index.html`**: navigation hub listing all visualizations by category
- **Documentation set**: `README.md`, `CLAUDE.md`, `index.md`, `use_cases_and_guide.md`, `afanasy_geolocations.md`, `afanasy_journey_data.md`, `tetradi_hrustalev_2026.md`
- **Data files**: 19-waypoint route data, medieval city coordinates, GeoJSON exports
- **GitHub Pages** deployment at `https://gasyoun.github.io/AfanasiyNikitin/`

---

*Generated by Antigravity AI · Last updated 2026-05-19*

_Dr. Mārcis Gasūns_
