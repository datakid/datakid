<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
<img src="assets/hero-light.svg" alt="datakid: software for spreadsheets, text and files, and for pharmacy and insurance work" width="100%">
</picture>
</p>

Web, Windows and Android tools. Each entry states what the tool does, what it does not do, and how far it has been checked.

<p align="center"><a href="#featured">Featured</a> · <a href="#more-tools">More tools</a> · <a href="#everything-else">Everything else</a> · <a href="#how-these-are-built">How these are built</a> · <a href="#elsewhere">Elsewhere</a></p>

## Featured

### Quoin

<a href="https://power-query-manager.vercel.app"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/quoin-dark.svg">
<img src="assets/quoin-light.svg" alt="Quoin showing the M code of a query, its steps and the result grid" width="100%">
</picture></a>

Runs the Power Query inside an `.xlsx` or `.xlsm` in a browser tab: 511 of 545 library functions are fully supported. VBA is edited, never run.  
`no network` `works offline` `tests in repo` · [Open](https://power-query-manager.vercel.app) · [Source](https://github.com/datakid/Quoin)

**Checked** (run 2026-11-16): 767 unit tests pass, 5 skipped. Three Excel-saved workbooks read and rebuild byte for byte when nothing is edited. Edited workbooks are accepted by `openpyxl` and a headless LibreOffice conversion. Query results for three Excel-authored workbooks match the tables Excel cached, apart from time-dependent columns.  
**Not checked:** the 10 manual checks in real Excel, so an edited file is not confirmed to open in Excel. Firefox and WebKit. Printing.

### Duckbench

<a href="https://duckbench2.vercel.app"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/duckbench-dark.svg">
<img src="assets/duckbench-light.svg" alt="Duckbench showing the ribbon of visual steps and a data grid with column profiles" width="100%">
</picture></a>

Cleans, reshapes and joins CSV, Excel, JSON and Parquet files by visual steps or SQL. Files over 1 GiB open in DuckDB, and steps that cannot be translated to SQL then run on the first 1,000,000 rows.  
`CDN on load` `calls extensions.duckdb.org` `tests in repo` · [Open](https://duckbench2.vercel.app) · [Source](https://github.com/datakid/duckbench-2)

**Checked** (run 2026-11-16): `tests.html` passes 129 of 129 in headless Chromium. A step that ran on the first 1,000,000 rows carries a `preview` badge and a warning.  
**Not checked:** `parity.html`, which compares the SQL translation with the JavaScript engine, was not run. A file over 1 GiB was not opened.

### Weft

<a href="https://data-cleaner-coral.vercel.app"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/weft-dark.svg">
<img src="assets/weft-light.svg" alt="Weft showing a pasted table next to suggested fixes for dates and duplicate rows" width="100%">
</picture></a>

Turns pasted text or a file into a table, one undoable step at a time: 7 kinds of input, from CSV to server logs. When the format guess is wrong, other readings are offered.  
`no network` `tests in repo` · [Open](https://data-cleaner-coral.vercel.app) · [Source](https://github.com/datakid/Weft)

**Checked** (run 2026-11-16): `tests.html` passes 1,127 of 1,127. The code registers 16 readers; the page lists 7 kinds of input.  
**Not checked:** `ui-test.html` passed 309 of 313 in headless Chromium. The 4 failures are issue detection, the repeated-header fix, an amount filter and the pinned-column shadow; the cause has not been found. It has not been run in a desktop browser.

## More tools

### Data, text and files

**Sluice.** Chains 110 text tools into pipelines that can be saved and re-run. Text only, no binary formats.  
`no network` `tests in repo` · [Open](https://text-tools-kohl.vercel.app) · [Source](https://github.com/datakid/Sluice)

**Seam.** Repairs damaged `.docx`, `.xlsx` and `.pptx` files in the browser and lists every change and loss. Older binary formats, PDF and password-protected files are detected and explained, not repaired. Checking repaired files in Office is listed as pending in its README.  
`no network` `tests in repo` · [Open](https://seam-pink.vercel.app) · [Source](https://github.com/datakid/seam)

**Nadir.** Optimisation solver: linear and integer models by simplex and branch and bound, nonlinear ones by ALM with L-BFGS or Differential Evolution. Nonlinear results are not proven global optima.  
`no network` `works offline` `self-test page` · [Open](https://solver-clone.vercel.app) · [Source](https://github.com/datakid/solver-clone)

**Veritas Lens.** File forensics in the browser, including C2PA manifests. There is no trained classifier, so many generated images without tags report Inconclusive.  
`CDN on load` `tests in repo` · [Open](https://pattern-recognition-sooty.vercel.app) · [Source](https://github.com/datakid/pattern-recognition-)

### Pharmacy and insurance

**LX Parser.** Reads messy Arabic and English inventory sheets and detects headers and layout. All data stays in the browser, with no server and no sync.  
`calls docs.google.com` `CDN on load` `tests in repo` · [Source](https://github.com/datakid/lx-parser)

<details>
<summary>How LX Parser reads quantity cells: 17 cases</summary>

What [LX Parser](https://github.com/datakid/lx-parser) does with quantity cells typed by hand. Each row is a case in its test file, `tests/parser.test.js`; the full suite is 111 checks, 111 passed, 0 failed.

| Cell as typed | What it is | Read as | Status |
| --- | --- | --- | --- |
| `12` | plain number | 12 | read as is |
| `١٢` | Arabic-Indic digits | 12 | read as is |
| `۱۵` | Persian digits | 15 | read as is |
| `1,234` | thousands comma | 1234 | read as is |
| `1.234,5` | European format | 1234.5 | corrected |
| `12,5` | decimal comma | 12.5 | corrected |
| `٣٫٥` | Arabic decimal separator | 3.5 | corrected |
| `5 علب` | trailing unit word | 5 | corrected |
| `3+2` | tally sum | 5 | corrected |
| `عشرة` | Arabic number word | 10 | corrected |
| `x3` | multiplier | 3 | corrected |
| `150 ج.م` | currency | 150 | corrected |
| `10-12` | range takes the first | 10 | corrected |
| `#REF!` | spreadsheet error | none | error, flagged |
| `-` | dash | none | empty |
| `لا يوجد` | "none" in Arabic | none | empty |
| `abc` | garbage | none | unparseable |

</details>

**Lx Search.** Formulary lookup over 1,261 medications. The data is a built-in snapshot, and Refresh reads `data/formulary.json`.  
`CDN on load` `works offline` `tests in repo` · [Open](https://lx-search-kappa.vercel.app) · [Source](https://github.com/datakid/lx-search-)

**Alembic.** Pharmacy dashboard over one fixed Google Sheet, read as CSV. It has no file upload.  
`calls docs.google.com` `CDN on load` `unverified` · [Open](https://dashboard2-iota.vercel.app) · [Source](https://github.com/datakid/dashboard2)

### Android and Windows

**Tacit.** Keyboard-first Android launcher with Arabic-aware search. Nothing has been measured on a real phone.  
`Android` `no network` `tests in repo` · [Source](https://github.com/datakid/tacit)

**PS Tools.** Windows right-click toolkit in one exe, with no installer. Administrator actions show their script first and need UAC, and the download-link action fetches the copied address.  
`Windows` `tests in repo` · [Source](https://github.com/datakid/ps-tools-)

**Contact Flow.** Contact import and export for Android, with search in Arabic, English and Chinese. `.numbers` is exported as a spreadsheet.  
`Android` `no network` `tests in repo` · [Source](https://github.com/datakid/contact-flow)

## Everything else

46 more, by group.

<details>
<summary>Pharmacy and insurance · 19</summary>

| Tool | What it does, and its limit | Checked and network |
| --- | --- | --- |
| [LX Search 5.5](https://github.com/datakid/newlist) | Medicine search with a pricing calculator for several models. The tray holds at most 30 calculations. | `CDN on load` `self-test page` |
| [Lx Search F4](https://github.com/datakid/searchbar) | Lookup over 1,106 medication records in one file. Two Acetyl Salicylic Acid variants still match weakly when spelled phonetically. | `CDN on load` `unverified` |
| [Tally](https://github.com/datakid/slippery-form-2.2) | External-tickets report tool with two entry flows, casual and typist. There is no cloud sync or multi-device sharing. | `no network` `works offline` `tests in repo` |
| [Daftar](https://github.com/datakid/daftar) | Ledger reports from dispensing sheets in Excel or CSV, printed onto A4 forms. Inline cell editing is not built. | `no network` `self-test page` |
| [Monthly drug-group statement](https://github.com/datakid/pharmacy-drug-report) | Monthly drug-group totals by category, with bulk file upload. Submission uses `no-cors`, so receipt is never confirmed. | `calls workers.dev` `CDN on load` `tests in repo` |
| [Dashboard Arena](https://github.com/datakid/dashboard-yearly) | Superseded by Alembic. Reads one fixed Google Sheet as CSV. | `calls docs.google.com` `CDN on load` `unverified` |
| [Drug protocols](https://github.com/datakid/experimental) | 59 drug entries with search. The page states that its content is AI-generated and not for actual use. | `CDN on load` `unverified` |
| [al-Khitta](https://github.com/datakid/plan-maker) | Plans inspection visits: picks the facilities that are due, spreads them across workdays and balances the teams. | `CDN on load` `works offline` `tests in repo` |
| [Lx Folio](https://github.com/datakid/slippery-form) | Logs pharmacy lines from a typed name and quantity, and counts units and external lines. Submits to a remote endpoint. | `calls workers.dev` `CDN on load` `unverified` |
| [Bayan Alkharji](https://github.com/datakid/datakid2) | Inventory entry form by pharmacy ID, region and month, with undo. Submits to a remote endpoint. | `calls workers.dev` `CDN on load` `unverified` |
| [Insurance Covered](https://github.com/datakid/slippery-form-0.78) | Legacy. Entry form for units sold by class, region, pharmacy and month, using IDs such as `a21`. Submits to a remote endpoint. | `calls workers.dev` `CDN on load` `unverified` |
| [LX Database](https://github.com/datakid/database) | Explorer for sales records from two remote feeds: filter by pharmacy, region, month and method, and export CSV. Needs a connection to sync. | `calls workers.dev` `CDN on load` `unverified` |
| [Kashf](https://github.com/datakid/threaded-list) | Arabic register of names in labelled groups, with duplicate flags, CSV, JSON and TXT import and export, and 16 themes. | `CDN on load` `unverified` |
| [LX Index](https://github.com/datakid/lx-index) | Printable A4 index sheets, covers, registry volumes and monthly review tables. Browser only. | `CDN on load` `unverified` |
| [Health Insurance Guide](https://github.com/datakid/lx-book) | Arabic reader for a 127-page guide, with search, an index and bookmarks. | `CDN on load` `unverified` |
| [Insurance protocols](https://github.com/datakid/protocols) | Searchable contents list of 41 guide sections. Each entry opens its page in an online flipbook. | `CDN on load` `unverified` |
| [LX Search P2.2](https://github.com/datakid/paid_list) | Price search over 151 items with unit and source filters. The data is embedded in the page. | `CDN on load` `unverified` |
| [LX Search P1.5](https://github.com/datakid/paid-list-calculator) | Price search over 151 items by form, pack size and source. The data is embedded in the page. | `CDN on load` `unverified` |
| [ROI Express](https://github.com/datakid/roi-calc-express) | Bilingual calculator for returns on shortage cases. Runs in the client. | `CDN on load` `unverified` |

</details>

<details>
<summary>Data and files · 9</summary>

| Tool | What it does, and its limit | Checked and network |
| --- | --- | --- |
| [Floe](https://github.com/datakid/floe) | Data preparation for web and desktop, with Parquet read by row group. The native Rust command line is not built; the `floe` CLI runs on the JS engine. | `no network` `works offline` `tests in repo` |
| [bugvert](https://github.com/datakid/bugvert) | Unit and price converter for messy pharmacy and inventory sheets. Choosing which sheets to merge is not built. | `CDN on load` `unverified` |
| [Draw](https://github.com/datakid/draw) | Charts from a CSV, XLSX, Parquet or JSON file. Column names cannot contain `[` or `]`. | `CDN on load` `unverified` |
| [Rubric](https://github.com/datakid/ranking-builder-demo) | Weighted ranking workbench with 12 value functions and 4 weighting methods. It ranks from the criteria and weights entered and shows how close the ranking is to flipping. | `no network` `unverified` |
| [Harvest Studio](https://github.com/datakid/harvest-studio) | Harvests favicons, traces glyphs and exports icon sets for LinkExpress. Blocked pages are reported as blocked and not converted. | `calls its fetch proxy` `tests in repo` |
| [Duckbench for Windows](https://github.com/datakid/duckbench-tauri) | Duckbench on Tauri 2 and DuckDB. The release workflow does not sign installers or publish `latest.json`. | `Windows` `unverified` |
| [Meridian Studio](https://github.com/datakid/facilities-demo) | Builds a ranking from your options and criteria, with a breakdown of every score. | `CDN on load` `tests in repo` |
| [Lx Data Converter](https://github.com/datakid/drug-list-json-maker) | Moves drug records between `.xlsx`, JSON and the HTML files the apps read. | `CDN on load` `unverified` |
| [Data Dispatch](https://github.com/datakid/josn) | Sends rows from a CSV, Excel or JSON file to a Google Apps Script endpoint. Header names are fixed. | `calls script.google.com` `CDN on load` `unverified` |

</details>

<details>
<summary>Launchers and workspace · 7</summary>

| Tool | What it does, and its limit | Checked and network |
| --- | --- | --- |
| [LinkExpress](https://github.com/datakid/linkexpress) | Bilingual launchpad driven by `links.json`. Icons that are not bundled are fetched from jsDelivr. | `calls cdn.jsdelivr.net` `works offline` `tests in repo` |
| [Fihrist](https://github.com/datakid/fihrist) | Keyboard-first index of the tools above. It lists only the tools in `fihrist.json`. | `CDN on load` `works offline` `tests in repo` |
| [Lx Workspace](https://github.com/datakid/Lx-Workspace) | Window manager, command palette and dock for 7 tools. The tool list is fixed in `index.html`. | `calls each tool's site` `works offline` `unverified` |
| [Shelf](https://github.com/datakid/static-store) | Download store for Windows, macOS, Linux and Android apps. Reads releases live from GitHub; an app is listed only if a release carries a real installer. | `calls api.github.com` `works offline` `unverified` |
| [Mīnā](https://github.com/datakid/goldEdition) | Arabic launcher page listing 17 tools, with search and an English switch. Each entry opens the tool's own site. | `CDN on load` `unverified` |
| [Portal](https://github.com/datakid/menu2) | Start screen with three options: new draft, active workspace, end session. | `CDN on load` `unverified` |
| [LX Menu v1.5](https://github.com/datakid/menu) | Start page with two actions, new form and load form, each opening in a new tab. | `CDN on load` `unverified` |

</details>

<details>
<summary>Utilities and reference · 11</summary>

| Tool | What it does, and its limit | Checked and network |
| --- | --- | --- |
| [Raqam](https://github.com/datakid/lx-id) | Egyptian national ID, retirement and date toolkit. The check digit algorithm is not public, so the checksum shown is a heuristic. | `CDN on load` `works offline` `tests in repo` |
| [gitlink](https://github.com/datakid/gitlink) | Maps a GitHub account's follow graph: mutuals, followers, following, fans. Hidden or suspended accounts can leave lists shorter than the profile counts. | `calls api.github.com` `tests in repo` |
| [Survival Mirror](https://github.com/datakid/survival-mirror) | Population survival curves from age, sex, country and lifestyle answers. Death rates are held at today's values. | `no network` `unverified` |
| [Pillbug](https://github.com/datakid/Pillbug) | Pharmacy inventory demo with no backend. Data lives in `localStorage` in one browser. | `CDN on load` `tests in repo` |
| [Qisma](https://github.com/datakid/shareholders) | Fair distribution of incentive pools to the piastre, in Arabic. Review rows are built eagerly, so the first render at 1M+ rows allocates a row object per row. | `CDN on load` `works offline` `self-test page` |
| [Pandas and Polars tutorial](https://github.com/datakid/pandas-polars-basic-tutorial) | 21 sections of paired code for Pandas 3.0 and Polars 1.42. The code is shown, not run. | `CDN on load` `unverified` |
| [Contact Flow Web](https://github.com/datakid/contact-flow-web) | Contact manager in the browser: SQLite on the Origin Private File System, export in 5 formats, Arabic and Chinese search. There is no sync, and clearing site data deletes the contacts. | `no network` `works offline` `tests in repo` |
| [Lawha](https://github.com/datakid/lawha) | Arabic-first announcement studio: purpose, words, typesetting, paper proof and print, from 7 starting briefs. Its README lists printer output, Safari, Firefox and offline use as not verified. | `CDN on load` `tests in repo` |
| [Lull](https://github.com/datakid/reaction-time) | Reaction-time and input-timing practice with neutral analytics. No scores. | `no network` `works offline` `unverified` |
| [platen](https://github.com/datakid/platen) | Typing trainer for code, one short idiomatic block at a time. Work in progress. Its scripts check the snippet packs, not the page. | `CDN on load` `tests in repo` |
| [Credential Forge](https://github.com/datakid/firebase-json-extractor) | Turns three Firebase service-account JSON files into Cloudflare Worker secrets, read in the tab. | `CDN on load` `unverified` |

</details>

## How these are built

The code in these repositories is written with AI models. Each entry states how far its tool has been checked, as one of `tests in repo`, `self-test page`, `manual checks` or `unverified`.

**Records.** Quoin keeps three files in `docs/`: `QUOIN_SPEC.md`, the specification it follows; `decisions.md`, each place the build differs from it, with the reason; and `observations.md`, what has been checked against real Excel and what is still waiting. Weft, Sluice, Duckbench, Fihrist and Contact Flow keep a `CHANGELOG.md`. LinkExpress, Floe, Harvest Studio, al-Khitta, PS Tools and Meridian Studio have a `docs/` folder with plans, notes or baselines. The other tools have no such records.

**Counts.** Of the 59 tools listed here, 25 are `tests in repo`, 4 are `self-test page`, 0 are `manual checks` and 30 are `unverified`.

<details>
<summary>Tag legend</summary>

| Tag | Meaning |
| --- | --- |
| `no network` | Makes no network requests. |
| `CDN on load` | Loads fonts or libraries from a CDN. |
| `calls <host>` | Requests that host. |
| `works offline` | Caches the app with a service worker. |
| `Windows` `Android` | Not a web page: an app for that system. |
| `tests in repo` | A test command or page exists. |
| `self-test page` | The app runs its own checks. |
| `manual checks` | Set only by the owner. |
| `unverified` | No tests were found. |

</details>

## Elsewhere

More tools are on the alternate account, [nickburser122](https://github.com/nickburser122). Forks in this account (tacit, roi-calculator, entity-tracker, To-Do) come from that account. winget-pkgs is an upstream fork.
