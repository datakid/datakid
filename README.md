<a href="https://datakid.github.io/datakid/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/grid-dark.svg">
<img src="assets/grid-light.svg" alt="A grid of bars. A patch of them lines up as it passes." width="100%">
</picture>
</a>

Tools for spreadsheets, text and files. Most run in the browser; Contact Flow is an Android app and PS Tools a Windows program. None sends the contents of a file to a server.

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

### [Floe](https://polars-desktop-demo.vercel.app)

Cleans and reshapes Excel, CSV, JSON, Parquet and Arrow files in replayable steps, and exports Excel, CSV, Parquet, Arrow or a Polars Python script.

- Network: none. The Content Security Policy limits requests to the app's own origin, and the libraries are bundled.
- Storage: files in IndexedDB, or in the browser's private storage when large. File handles and recent files in IndexedDB. The project, theme and layout in localStorage.
- Limits: previews of large CSVs decode only the first 4 MB. Integers above 2^53 are exact only when they arrive typed as integers, such as an int64 Parquet column. The `floe` command line runs on the built-in JavaScript engine; a native one is not built. The Content Security Policy allows `'unsafe-eval'` because Custom SQL steps use AlaSQL.
- Checked 2026-11-29: `tests.html` passes 135 of 135, and `tests-ui.html` runs to its end with no failure, in headless Chromium.
- Not checked: the desktop installers on a Windows PC. A real phone.
- Source: [datakid/floe](https://github.com/datakid/floe)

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

### [Veritas Lens](https://pattern-recognition-sooty.vercel.app)

Checks files, text and number lists on the device: C2PA content credentials, a writing check, camera matching by sensor noise, and rules in number lists.

- Network: loads Google Fonts. Files are not uploaded.
- Storage: the theme choice in localStorage.
- Limits: it uses no trained model, so it misses many clean generated images that trained classifiers catch. C2PA revocation is not checked, and the trust list is a snapshot refreshed by hand. SynthID cannot be decoded in the browser. Rules are fitted on the first 1,000 values of a list or column and checked on all of them.
- Checked 2026-11-29: `node tests/run.mjs` passes 143 of 143.
- Not checked: `tests/patterns.html` in a browser.
- Source: [datakid/pattern-recognition-](https://github.com/datakid/pattern-recognition-)

### [Nadir](https://solver-clone.vercel.app)

Solves linear, integer and nonlinear optimisation models, with guided setup and sensitivity analysis.

- Network: none. The code names no external host.
- Storage: the current model, the model library, settings and custom presets in localStorage. A service worker caches the app for offline use.
- Limits: the linear solver is single-threaded JavaScript, and about 10,000 rows takes seconds. Nonlinear results are not proven global optima. Sensitivity for integer models holds with the whole-number decisions fixed at their best values, and nonlinear results have no ranging. iOS cannot install the app from a web page directly.
- Checked 2026-11-29: `engine-check.html` passes 52 of 52 in headless Chromium.
- Not checked: `index.html?test`, the suite that includes the interface.
- Source: [datakid/solver-clone](https://github.com/datakid/solver-clone)

### [LX Parser](https://lx-parser.vercel.app)

Reads Arabic and English pharmacy inventory sheets: finds the header row and the layout, and repairs quantities typed by hand.

- Network: fetches three published Google Sheets from docs.google.com, fonts from fonts.googleapis.com and fonts.gstatic.com, and PapaParse from cdnjs.cloudflare.com.
- Storage: the bytes of each local file opened, a cache of each remote sheet, prices, pharmacies, alias rules, saved views, sync history and preferences.
- Limits: no server and no sync; the data lives in one browser. The remote sheets and the default pharmacies are fixed in `js/core/config.js`.
- Checked 2026-11-28: `tests/parser.test.html` passes 111 of 111 in headless Chromium.
- Not checked: a run outside headless Chromium.
- Source: [datakid/lx-parser](https://github.com/datakid/lx-parser)

### [Contact Flow](https://github.com/datakid/contact-flow)

Android app that imports and exports phone contacts as vCard, CSV, Excel, Numbers and JSON, with fuzzy search in English, Arabic and Chinese.

- Network: none. No internet permission is declared, and the app makes no network calls.
- Permissions: read and write contacts. The full edition also reads the call log, only when the Calls tab opens; the lite edition has no call log access.
- Storage: the Files library, the undo journal, tags and ignored numbers, on the phone. They are excluded from Google Drive backup.
- Limits: an old `.xls`, a PDF, an image, an empty file and a sheet with no phone or email column are explained, not imported. `.numbers` is exported as a spreadsheet that Numbers opens, because Apple's native format is undocumented. Reinstalling or restoring a backup starts with an empty library; Move my data exports contacts, tags and ignored numbers in one file.
- Checked 2026-11-14: the CI run on the current commit passed `tool/verify.sh`: formatting, `flutter analyze --fatal-infos`, and `flutter test` including the performance tests.
- Not checked: the error screen on a device. A run outside CI.
- Source: [datakid/contact-flow](https://github.com/datakid/contact-flow)

### [PS Tools](https://github.com/datakid/ps-tools-)

Windows program, one `.exe` with no installer, that adds actions to the Explorer right-click menu.

- Network: only from actions the user starts. The download-link action fetches the copied address. There is no background process.
- Storage: `%LOCALAPPDATA%\PSTools\` holds settings, run history, undo data and the actions folder. Registry keys under `HKCU\Software\Classes` hold the menu, and the Explorer hidden-files and extensions values change only if used.
- Limits: Windows only. The `.exe` is not code-signed, so SmartScreen may warn on first run. Administrator actions show their script first and need UAC. Recipes chain only actions that finish without a window or a question.
- Checked 2026-11-30: the CI run on the current commit passed every step: the build with the .NET Framework compiler, the self-test, the action tests with golden files, the PowerShell 5.1 parse checks, the UI Automation scenarios, the visual diff and the footprint check.
- Not checked: a run outside CI.
- Source: [datakid/ps-tools-](https://github.com/datakid/ps-tools-)

### [Draw](https://draw-gold.vercel.app)

Charts a CSV, XLSX, JSON or Parquet file, and arranges up to 12 charts as a dashboard.

- Network: the libraries are bundled. One that fails to load is fetched from cdn.jsdelivr.net.
- Storage: the loaded dataset in IndexedDB. The dashboard, saved views and remembered formulas in localStorage.
- Limits: a share link holds the data in the URL when it is under about 120 KB, and the charts only above that. Column names cannot contain `[` or `]`. Columns that are not formulas cannot be renamed.
- Checked: nothing. The repository has no tests.
- Source: [datakid/draw](https://github.com/datakid/draw)

### [Perfect Cell](https://github.com/datakid/perfect-cell)

An offline, single-file solver that reads plain lines: equations, goals and limits in, answers out.

- Network: none stated. The original sheet opens from disk or as a static page; the draft preview is served from the project directory over local HTTP.
- Storage: the original editor keeps its data in browser-local keys `pc.sheet`, `pc.prev`, `pc.theme` and `pc.skin`; the draft does not change those keys, migrate data or publish the site. The draft preview does not use browser storage.
- Limits: the `draft/` folder is an untested, unintegrated implementation handoff, not a release branch. The preview page does not read or write saved sheets and is not the final disk build or PWA. `solveSheet` needs Node 20+. Known gaps: `x(y+1)` is read as a call to an unknown function, a name that appears only on a display line becomes an unknown showing `0`, and root bounds must be dyadic, so `x between 0.1 and 2` is unsupported.
- Checked: nothing. The review pass was a read-only code review with focused fixes; no tests or phase gates were run for it, and nothing was deployed.
- Source: [datakid/perfect-cell](https://github.com/datakid/perfect-cell)

---

The code is written with AI models. The Checked and Not checked lines state how far each tool was verified.

[All repositories](https://github.com/datakid?tab=repositories) · Second account: [nickburser122](https://github.com/nickburser122)
