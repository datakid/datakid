Tools for spreadsheets, text and files.

- [Quoin](https://power-query-manager.vercel.app) — runs Power Query inside an .xlsx in the browser
- [Duckbench](https://duckbench2.vercel.app) — cleans, joins and exports csv, xlsx, json and parquet
- [Weft](https://data-cleaner-coral.vercel.app) — builds a table from pasted text or a file
- [Sluice](https://text-tools-kohl.vercel.app) — chains text steps into a saved pipeline
- [Seam](https://seam-pink.vercel.app) — repairs a damaged docx, xlsx or pptx
- [Draw](https://draw-gold.vercel.app) — charts a csv, xlsx, json or parquet file
- [LX Parser](https://lx-parser.vercel.app) — finds headers and columns in inventory sheets

<details>
<summary>what they do not do</summary>

- Quoin runs 511 of 545 library functions; VBA is read, never run
- Weft, Sluice, Seam and Quoin make no network calls
- Duckbench, Draw and LX Parser load a library from a CDN
- LX Parser requests docs.google.com; Duckbench requests extensions.duckdb.org
- nothing is uploaded; each app is static files and runs in the tab
- Duckbench runs steps it cannot translate to SQL on the first 1,000,000 rows, marked preview
- Seam explains PDF, older binary and password-protected files instead of repairing them
- Draw is listed without recorded tests; column names cannot contain [ or ]
- checked 2026-11-16: Quoin 767 unit tests, Weft 1,127, Duckbench 129 of 129
- not checked: an edited Quoin file opened in real Excel; Firefox and WebKit; printing
</details>

<sub>[alt](https://github.com/nickburser122)</sub>
