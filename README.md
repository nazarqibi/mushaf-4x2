# Mushaf 4×2 Page Sheets

A standalone, browser-based tool that creates **landscape PNG sheets** containing up to **8 Mushaf pages per sheet**, arranged in **right-to-left (RTL)** reading order. No Python installation or local server is required.

---

## Features

* **Zero Setup**: Runs directly in any modern web browser via HTML, CSS, and JavaScript.
* **Right-to-Left 4×2 Grid Layout**: Places up to 8 pages into a 4-column by 2-row landscape sheet in natural right-to-left reading order:
  * **Top row (right to left)**: 1st page (far right) → 2nd → 3rd → 4th (far left)
  * **Bottom row (right to left)**: 5th page (far right) → 6th → 7th → 8th (far left)
* **Live Sheet Preview**: Updates automatically as you change the starting or ending page, showing which pages appear on the first sheet and how many total PNG sheets will be generated.
* **Quick Page Presets**: One-click shortcuts for common page ranges, including full Mushaf ranges.
* **Individual & Batch Downloads**: Preview each generated sheet right in the browser and download PNGs individually or all at once.

---

## How to Use

1. Save the HTML file (for example, as `index.html`) on your computer.
2. Double-click `index.html` to open it in your web browser (or serve it from any static web host or local preview server).
3. Enter your **Start Page** and **End Page** (or click one of the preset buttons).
4. Click **Create PNG Sheets** and wait for the progress bar to finish.
5. Click **Download PNG** on any sheet card, or click **Download All PNGs** to save every generated sheet.

---

## Output File Naming

Generated sheets are named sequentially by sheet index and page span, for example:

```text
mushaf_sheet_001_p1-p8.png
mushaf_sheet_002_p9-p16.png
