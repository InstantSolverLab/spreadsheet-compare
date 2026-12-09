# Spreadsheet Compare

**Compare two spreadsheets cell by cell, privately, in your browser.** See every changed value, inserted or deleted row and column, and changed formula. Free, open source, and it works offline. Your files are never uploaded.

### ▶ [Open Spreadsheet Compare](https://instantsolverlab.github.io/spreadsheet-compare/)

No account, no install, no sign-up. Open the link in any modern browser (Chrome, Edge, Firefox or Safari) and drop in two files.

---

## Contents

- [Quick start](#quick-start)
- [Use it offline](#use-it-offline)
- [Features](#features)
- [Supported files](#supported-files)
- [Options](#options)
- [Reading the results](#reading-the-results)
- [Exporting the results](#exporting-the-results)
- [Privacy](#privacy)
- [Limitations](#limitations)
- [For developers](#for-developers)
- [License](#license)

## Quick start

1. Go to **https://instantsolverlab.github.io/spreadsheet-compare/**
2. Drop the older file on **Original** and the newer file on **Changed**, or click each box to choose a file. You can also drop both files on **Original** at once.
3. Click **Compare**.

Want to try it first? Click **Try sample files** in the top corner to compare two built-in example price lists.

## Use it offline

Spreadsheet Compare is a single HTML file with everything built in. Once it's loaded, it doesn't need the internet at all.

To keep a copy you can open any time, even in airplane mode:

- **From the website:** open the link and press **Ctrl + S** (or **⌘ + S** on a Mac) to save the page. Double-click the saved file to open the tool.
- **From this repository:** download [`index.html`](index.html) and double-click it.

Nothing else is needed: no installer, no server and no extra files.

## Features

- **Cell-by-cell comparison** of values, with changed cells highlighted side by side.
- **Inserted and deleted rows** are detected, so one added row doesn't make every row below it look changed.
- **Inserted and deleted columns** are detected by matching columns on their contents.
- **Formula changes** are shown, even when the result is the same. References are adjusted for inserted rows and columns first, so a formula that only moved isn't flagged.
- **Every sheet in the workbook** is compared. Sheets are paired by name, and sheets that exist in only one file are labelled.
- **Match rows by a key column**, such as an ID, SKU or invoice number, when the rows were sorted differently.
- **Choose which sheets to compare** with **Compare with**, if two sheets have different names.
- **Jump between changes** with **Prev / Next**, or the **N** and **P** keys.
- **Show only rows with differences** to hide unchanged rows.
- **A full list of differences**, filterable by type. Click any entry to jump to that cell.
- **Export** a highlighted Excel report or a CSV, or print the results.

## Supported files

| Format | Extensions |
|---|---|
| Excel workbooks | `.xlsx`, `.xlsm`, `.xltx`, `.xltm` |
| OpenDocument spreadsheets (LibreOffice, OpenOffice) | `.ods`, `.ots` |
| Text files | `.csv`, `.tsv`, `.txt` |

The two files don't have to be the same format. For example, you can compare a workbook with a CSV export of one of its sheets.

CSV files can use commas, semicolons, tabs or pipes; the separator is detected automatically. UTF-8, UTF-16 and Windows-1252 text are all read correctly.

## Options

Open **Options** above the **Compare** button to decide what counts as a difference:

| Option | What it does | Default |
|---|---|---|
| Find inserted and deleted rows | Lines up rows by content instead of only by position | On |
| Find inserted and deleted columns | Lines up columns by content instead of only by position | On |
| Show formula changes, even when the value is the same | Reports cells where only the formula changed | On |
| Treat numbers stored as text as numbers | `"1,200"` typed as text matches the number `1200` | On |
| Ignore extra spaces | Ignores leading, trailing and repeated spaces | On |
| Ignore upper and lower case | `Toronto` matches `TORONTO` | Off |
| Ignore number differences up to … | Treats numbers within this amount as equal, e.g. `0.01` to ignore rounding | Off |

Changing an option re-runs the comparison straight away.

## Reading the results

| Colour | Meaning |
|---|---|
| 🟨 Yellow | The value changed |
| 🟩 Green | Added (a new cell, row or column) |
| 🟥 Red | Removed |
| 🟪 Purple | The formula changed but the value is the same |
| Striped grey | Not in this file (the other file has a row or column here) |

A small purple triangle in a cell's corner marks a cell that contains a formula.

Click any highlighted cell to see the cell addresses in both files, with the original and changed values and formulas.

If most rows on a sheet look changed, the rows were probably sorted differently. Choose a **Key column** under **Match rows by** to match rows by that column instead.

## Exporting the results

- **Download report (.xlsx):** a workbook with:
  - a **Summary** sheet of totals for each sheet,
  - a **Differences** sheet listing every change, with old and new values and formulas,
  - a highlighted **Compared** copy of each sheet that changed.
- **CSV:** the full list of differences, for use in any other tool.
- **Print:** a printable summary and list of differences.

## Privacy

Spreadsheet Compare runs entirely in your browser. Your browser reads the files on your own device, and nothing is ever sent to a server.

This is enforced, not just promised. The page sets a strict Content Security Policy (`default-src 'none'`), which stops it from making any network requests. There are no analytics, no trackers, no cookies and no external scripts or fonts.

## Limitations

- **Old binary Excel files (`.xls`, Excel 97–2003) and `.xlsb`** aren't supported. Open them in Excel or LibreOffice and save as `.xlsx` first.
- **Apple Numbers files** aren't supported. In Numbers, choose **File › Export To › Excel**.
- **Password-protected files** can't be read. Remove the password and save the file again.
- **Formatting isn't compared**: colours, fonts, borders, comments, charts and images are ignored. Only what the cells hold is compared.
- **Formulas are compared as written** and aren't recalculated. Values come from the last time the file was saved in its spreadsheet app.
- **Very large or very different sheets** may fall back to matching rows by position.

## For developers

The whole app is one self-contained file, [`index.html`](index.html), with no build step and no dependencies to install. To work on it, edit the file and open it in a browser.

The file has four parts:

- **Readers** for `.xlsx`, `.ods` and CSV files, which turn each sheet into a grid of cells
- **The comparison engine**: column alignment by content similarity, row alignment with a Myers diff, and formula reference mapping
- **A small `.xlsx` writer** for the report and the sample files
- **The page**: file slots, the side-by-side grid, the differences list and the exports

Zip files are read and written with [fflate](https://github.com/101arrowz/fflate) (MIT License), which is included in the file.

Issues and pull requests are welcome.

## License

[MIT](LICENSE) © 2026 Instant Solver Lab

Includes fflate, © Arjun Barrett, under the MIT License.
