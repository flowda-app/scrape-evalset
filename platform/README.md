# /extract Platform Test Set

Current version: **2026-12-17**, **200** samples, in [platform.csv](platform.csv).

This test set measures whether `/extract` returns usable main content across the many page types of major e-commerce platforms. The focus is on pages that are not a single article, such as category, search-result and store pages: product titles and descriptions should be kept, while filter bars, recommendation slots and footers should be dropped. Ordinary web pages and captchas are covered by the separate [general-1000](../general-1000/) and [anti-bot](../anti-bot/) test sets and are out of scope here.

## 1. Fields

The CSV is UTF-8 without a BOM and has five columns:

| Field | Meaning |
|---|---|
| `case_id` | Sample ID, numbered `case_1` to `case_200` with no gaps; never reordered within a version |
| `url` | Target URL for `/extract`; an absolute `http(s)` URL |
| `truth_text` | The core content the page should yield (the gold label); used for mean recall |
| `lie_text` | Noise that must not end up in the main content, such as navigation, footers, filter bars and recommendation slots; used for the noise hit rate |
| `platform` | The platform the URL belongs to; values are listed in section 2 |

Double-clicking the file in Excel garbles non-ASCII text. Use Data → From Text/CSV and choose UTF-8 encoding instead.

## 2. Composition

Eight international e-commerce platforms with 25 samples each: Amazon, eBay, Walmart, Etsy, AliExpress, Best Buy, Target and Wayfair. Only pages viewable without logging in are included.

Each platform's 25 samples are spread across page types, with at most 3 product detail pages per platform. Totals across the set:

| Page type | Samples |
|---|---:|
| Category listing | 38 |
| Store / brand page | 28 |
| Search results | 23 |
| Promotion | 23 |
| Help / policy page | 22 |
| Product detail | 21 |
| Best-seller list / buying guide | 17 |
| Other regional site | 12 |
| Home page | 8 |
| Reviews | 8 |
| **Total** | **200** |

- AliExpress product detail pages only return a login page, so this version has none.
- When a platform lacks a page type (for example, Amazon review pages require login and Target category pages would not load), its slots go to other non-detail page types on the same platform rather than to more detail pages.

## 3. Selection criteria

1. **Content is visible without logging in**: the gold label comes from the real page content, not a login page, challenge page or country-selection page.
2. **At most 3 product detail pages per platform.**
3. **No content in the gold label that changes daily**: prices, stock levels, countdowns, "x bought" counters and rating numbers are excluded.
4. **No URLs from the general-1000 or anti-bot test sets.**

## 4. Scoring

The five metrics and their algorithms are the same as section 4 of the [general-1000 README](../general-1000/README.md), with these additions:

- **Success rate**: a response that is a challenge page, login wall, or country/region redirect page does not count as a success.
- **Breakdown by platform**: every metric is reported in total and again per `platform`. P50 and P95 latency are reported in total only.

## 5. Maintenance

Listing, search and promotion pages change quickly, so their gold labels go stale sooner than in general-1000.

**Every Friday morning**: check all 200 samples one by one and produce two lists, site defects and stale gold labels. The check only produces the lists; it never edits the test set automatically.

**During maintenance**:

- Site defect: remove the sample and replace it with a new one from the same platform and page type.
- Stale gold label: redraft it, have a person review it, then replace it.
- The new sample keeps the `case_id` of the one it replaces and is logged in the replacement log below.

## 6. Replacement log

| Date | case_id | Removed URL | Reason | New URL |
|---|---|---|---|---|
| — | — | — | First version; no replacements yet | — |
