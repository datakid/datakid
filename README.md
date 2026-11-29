<a href="https://datakid.github.io/datakid/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/grid-dark.svg">
<img src="assets/grid-light.svg" alt="A grid of bars. A patch of them lines up as it passes." width="100%">
</picture>
</a>

Tools for spreadsheets, text and files. They run in the browser, and none uploads a file.

### [Quoin](https://power-query-manager.vercel.app)

Opens an `.xlsx` or `.xlsm`, shows its Power Query and VBA, runs the queries, and saves a workbook that differs only where it was edited.

- Network: none. The Content Security Policy limits requests to the app's own origin.
- Storage: the theme choice. A service worker caches the app for offline use.
- Limits: VBA is shown and edited, never run. Of 545 entries in the M function library, 511 run in full, 2 in part, and 32 stop with an error. The data model is not read. `.xls`, `.xlsb` and password-protected workbooks are refused.
- Checked 2026-11-28: 767 unit tests pass, 5 skipped. The DataMashup of three Excel-saved workbooks rebuilds byte for byte when nothing is edited.
- Not checked: an edited workbook opened in Excel. Firefox. WebKit. A physical printer.
- Source: [datakid/Quoin](https://github.com/datakid/Quoin)

### [Duckbench](https://duckbench2.vercel.app)

Cleans, reshapes, joins and exports CSV, Excel, JSON and Parquet files, by visual steps or SQL.

- Network: loads DuckDB-WASM and the Parquet libraries from cdn.jsdelivr.net. Opening an Excel file with DuckDB also loads its Excel extension from extensions.duckdb.org. No file data is sent.
- Storage: the session and small files in IndexedDB. Preferences in localStorage. Large files as file handles in Chromium, or as copies in the browser's private storage in Firefox and Safari.
- Limits: on a file opened with DuckDB, a step with no exact SQL translation runs on the first 1,000,000 rows and is marked `preview`. `.xls` and `.ods` are import only. A share link carries the steps, including column names and values typed into them.
- Checked 2026-11-28: `tests.html` passes 148 of 148 in headless Chromium.
- Not checked: `parity.html`, which compares the SQL translation with the JavaScript engine. A file over 1 GiB.
- Source: [datakid/duckbench-2](https://github.com/datakid/duckbench-2)

### [Weft](https://data-cleaner-coral.vercel.app)

Turns pasted text or a file into a table, then cleans it in undoable steps that save as a recipe.

- Network: none. The Content Security Policy sets `connect-src 'none'`.
- Storage: the recipe, saved recipes and settings. The data itself only when "Remember my data" is on, up to 50 MB.
- Limits: the format is guessed by 16 detectors, and other readings are offered when the guess is wrong. Column filters reset when the page is reloaded. A formula is one line.
- Checked 2026-11-28: `tests.html` passes 1,137 of 1,137 and `ui-test.html` passes 354 of 354 in headless Chromium.
- Not checked: a run outside headless Chromium.
- Source: [datakid/Weft](https://github.com/datakid/Weft)

### [Sluice](https://text-tools-kohl.vercel.app)

Applies 110 text tools one at a time, or chained into a pipeline that can be saved and run again.

- Network: none. The Content Security Policy limits requests to the app's own origin.
- Storage: the input draft, saved workflows, run history, favourites and preferences.
- Limits: text only. Input over 256 KB previews on a sample. No streaming for input above about 50 MB. The `script` step runs JavaScript written by the user, in a worker with network APIs removed.
- Checked 2026-11-28: `tests.html` passes 291 of 291 and `e2e.html` passes 38 of 38 in headless Chromium.
- Not checked: a run outside headless Chromium.
- Source: [datakid/Sluice](https://github.com/datakid/Sluice)

### [Seam](https://seam-pink.vercel.app)

Repairs damaged `.docx`, `.xlsx` and `.pptx` files, and lists every change and every loss.

- Network: none. The fonts and the one library are files in the repository.
- Storage: the theme choice. No file contents.
- Limits: password-protected, older binary (`.doc`, `.xls`, `.ppt`), PDF and RTF files are identified and explained, not repaired. "Repaired" means the output passed Seam's own structural checks. Up to 50 files of 200 MB each.
- Checked 2026-11-28: the page at `/tests/` passes 243 of 243 in headless Chromium.
- Not checked: a repaired file opened in Microsoft Office or LibreOffice. Firefox. Safari.
- Source: [datakid/seam](https://github.com/datakid/seam)

### [Draw](https://draw-gold.vercel.app)

Charts a CSV, XLSX, JSON or Parquet file, and arranges up to 12 charts as a dashboard.

- Network: the libraries are bundled. One that fails to load is fetched from cdn.jsdelivr.net.
- Storage: the loaded dataset in IndexedDB. The dashboard, saved views and remembered formulas in localStorage.
- Limits: a share link holds the data in the URL when it is under about 120 KB, and the charts only above that. Column names cannot contain `[` or `]`. Columns that are not formulas cannot be renamed.
- Checked: nothing. The repository has no tests.
- Source: [datakid/draw](https://github.com/datakid/draw)

### [LX Parser](https://lx-parser.vercel.app)

Reads Arabic and English pharmacy inventory sheets: finds the header row and the layout, and repairs quantities typed by hand.

- Network: fetches three published Google Sheets from docs.google.com, fonts from fonts.googleapis.com and fonts.gstatic.com, and PapaParse from cdnjs.cloudflare.com.
- Storage: the bytes of each local file opened, a cache of each remote sheet, prices, pharmacies, alias rules, saved views, sync history and preferences.
- Limits: no server and no sync; the data lives in one browser. The remote sheets and the default pharmacies are fixed in `js/core/config.js`.
- Checked 2026-11-28: `tests/parser.test.html` passes 111 of 111 in headless Chromium.
- Not checked: a run outside headless Chromium.
- Source: [datakid/lx-parser](https://github.com/datakid/lx-parser)

---

The code is written with AI models. The Checked and Not checked lines state how far each tool was verified.

[All repositories](https://github.com/datakid?tab=repositories) · Second account: [nickburser122](https://github.com/nickburser122)
