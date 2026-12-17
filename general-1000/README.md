# /extract General Test Set (1000 samples)

Current version: **2026-12-16**, **1000** samples, in [general-1000.csv](general-1000.csv).

This test set measures whether `/extract` returns usable main content from ordinary web pages. Anti-bot handling and major platforms are covered by the separate [anti-bot](../anti-bot/) and [platform](../platform/) test sets and are out of scope here.

## 1. Fields

The CSV is UTF-8 without a BOM and has four columns:

| Field | Meaning |
|---|---|
| `case_id` | Sample ID, numbered `case_1` to `case_1000` with no gaps; never reordered within a version |
| `url` | Target URL for `/extract`; an absolute `http(s)` URL |
| `truth_text` | The core content the page should yield (the gold label); used for mean recall |
| `lie_text` | Noise that must not end up in the main content, such as navigation, footers and cookie banners; used for the noise hit rate |

Double-clicking the file in Excel garbles non-ASCII text. Use Data → From Text/CSV and choose UTF-8 encoding instead.

## 2. Composition

| Item | Value |
|---|---|
| Total samples | 1000 |
| https / http | 930 / 70 |
| Home pages / inner pages | 118 / 882 |
| Top-level domains | 567 on .com; the rest spread across .org, .de, .io, .jp, .net, .edu, .fr and others |

## 3. Selection criteria

Every sample meets all of the following:

1. **The site works**: the domain resolves, the certificate is valid, the page opens normally without redirecting to another page or domain, and the domain is not parked for sale.
2. **At most one sample per registered domain.**
3. **No pages that change daily**: news home pages; market, price, fuel-price, weather, lottery and live-score pages; booking and schedule tables; and lists that roll over by date. Gold labels on these pages go stale within days.
4. **No adult, gambling or VPN sites, and no URLs that point straight at a file** (images, PDFs, archives and the like).
5. **No samples from the anti-bot or platform test sets.** URLs from the eight platforms Amazon, eBay, Walmart, Etsy, AliExpress, Best Buy, Target and Wayfair are excluded from this set.
6. **Home pages to inner pages at roughly 1:7.**

## 4. Scoring

The five metrics are success rate, mean recall, noise hit rate, P50 latency and P95 latency.

- **Success rate**: the share of samples for which `/extract` returns a successful response with non-empty content.
- **Success-rate denominator**: 1000 samples in this version, frozen before the run starts. Failures, timeouts, unknown states and samples not run after the freeze all stay in the denominator.
- **Tokenization**: apply NFKC normalization and lowercase; each CJK unified ideograph is one token, and every other token is a run of letters and digits; counts are taken as multisets. Recall is `R = Σmin(count_T, count_P) ÷ |T|` and the noise hit is `N = Σmin(count_L, count_P) ÷ |L|`, both averaged with equal weight per URL.
- **Latency**: P50 and P95 over all requests that were sent and have a measured latency, including failures and timeouts.

## 5. Maintenance

**Every Friday morning**: check all 1000 samples one by one and produce two lists, site defects and stale gold labels. The check only produces the lists; it never edits the test set automatically.

**During maintenance**:

- Site defect: remove the sample and replace it with a new one.
- Stale gold label: redraft it, have a person review it, then replace it.
- Replacements must come from the same group and be of similar difficulty. The new sample keeps the `case_id` of the one it replaces and is logged in the replacement log below.

## 6. Replacement log

| Date | case_id | Removed URL | Reason | New URL |
|---|---|---|---|---|
| — | — | — | First version; no replacements yet | — |
