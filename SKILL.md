---
name: har-media-extractor
description: >-
  Extract images, videos, reviews, and structured JSON data from HAR capture files
  (exported via Reqable, Fiddler, Charles, Proxyman, or browser DevTools). Supports
  first-class Kuaituantuan (快团团) review/showcase extraction (晒单图片、视频、文案、团购主图文)
  as well as general-purpose media and API data extraction from WeChat Mini Programs,
  mobile apps, and web pages. Use when the user asks to scrape or extract assets from
  a Mini Program link (e.g. #小程序://...), Kuaituantuan (快团团), or a .har file, or
  asks how to capture traffic with Reqable.
---

# HAR Media & Data Extractor

Extract media assets (images, videos) and structured data (reviews, product listings, JSON API responses) from standard `.har` files captured via Reqable or any other proxy/DevTools.

## Workflow

### Case 1: User provides a Mini Program link (e.g. `#小程序://...`) or has no `.har` file yet
1. Explain briefly that Mini Program short links cannot be opened directly outside WeChat.
2. Guide the user to capture a `.har` file using Reqable. Read [Reqable Capture Guide](./references/reqable-guide.md) and share the concise steps (or full steps if they are a first-time user).
3. Wait for the user to provide the exported `.har` file path.

### Case 2: User provides a `.har` file path
1. **Inspect first** to see what endpoints and media exist in the HAR:
   ```bash
   python "<skill_dir>/scripts/har_extract.py" inspect "<har_path>"
   ```
2. **Choose the extraction mode** based on inspection output and user goal:
   * **Kuaituantuan (`comments_page_v2` / `query_single_feed` detected)**:
     ```bash
     python "<skill_dir>/scripts/har_extract.py" ktt "<har_path>" "<output_dir>"
     ```
     Outputs `00_团购主图文/`, `01_晒单图片/`, `晒单汇总.csv` (Excel-ready UTF-8-SIG), and `晒单文案汇总.txt`.
   * **General media extraction (any Mini Program / App / Website)**:
     ```bash
     python "<skill_dir>/scripts/har_extract.py" media "<har_path>" "<output_dir>" --min-kb 10
     ```
     Downloads deduplicated images/videos from HAR responses and JSON-embedded media URLs, skipping small tracking pixels/icons.
   * **Structured JSON dump (for custom analysis or CSV conversion)**:
     ```bash
     python "<skill_dir>/scripts/har_extract.py" json "<har_path>" "<output_dir>" --filter "<keyword>"
     ```
     Saves pretty-printed JSON responses for further parsing, deduplication, or custom spreadsheet generation.
3. **Verify results**: Check the printed summary (`Downloaded/existing` vs `Failed`) and confirm output files exist.
4. **Privacy reminder**: Remind the user they can safely delete the `.har` file after extraction, as `.har` files may contain session headers/cookies.

## Notes
* Zero external Python dependencies (uses Python 3 standard library only).
* On Windows, if the `.har` file is on Desktop or downloads need network access, run the script outside the sandbox when required.
* Always respect platform rules, copyright, and buyer privacy when using extracted assets.
