# /extract Anti-Bot Test Set

Current version: **2026-12-17**, **200** samples, in [anti-bot.csv](anti-bot.csv).

This test set measures whether `/extract` can get past a captcha and return the real page content. Every URL shows a captcha when opened in an ordinary browser. Ordinary web pages and major platforms are covered by the separate [general-1000](../general-1000/) and [platform](../platform/) test sets and are out of scope here.

## 1. Fields

The CSV is UTF-8 without a BOM and has five columns:

| Field | Meaning |
|---|---|
| `case_id` | Sample ID, numbered `case_1` to `case_200` with no gaps; never reordered within a version |
| `url` | Target URL for `/extract`; an absolute `http(s)` URL |
| `truth_text` | The core content the page should yield once past the captcha (the gold label); used for mean recall |
| `lie_text` | Noise that must not end up in the main content, such as navigation, footers and cookie banners; used for the noise hit rate |
| `captcha_type` | The kind of captcha this URL shows; values are listed in section 2 |

Double-clicking the file in Excel garbles non-ASCII text. Use Data → From Text/CSV and choose UTF-8 encoding instead.

## 2. Composition

Only captcha types supported by the captcha-bypass platform are included.

| `captcha_type` | Samples |
|---|---:|
| `cloudflare` | 72 |
| `datadome` | 68 |
| `perimeterx` | 40 |
| `google-v2` | 12 |
| `shein_auto` | 3 |
| `yandex_auto` | 3 |
| `tiktok_slide_auto` | 1 |
| `shopee_rotate_slide` | 1 |
| **Total** | **200** |

- 117 domains, at most 3 samples per domain.
- `shein_auto`, `yandex_auto`, `tiktok_slide_auto` and `shopee_rotate_slide` appear only on their own sites, so they have few samples.
- The supported list also includes `temu_auto`, `oocl_slide` and `ozon_slide_simple`. This version has no samples for them: no page was found that both shows the captcha reliably and yields real content.
- 7 of the `google-v2` samples are captcha-solver demo pages. They show the captcha every time and serve as a control group.

## 3. Selection criteria

1. **The captcha appears reliably**: opening the same URL 3 times shows the expected captcha type at least 2 times.
2. **Real content behind the captcha**: the gold label is the page content after the captcha, not a challenge page or login page, and the page does not redirect elsewhere.
3. **At most 3 samples per domain.**
4. **No URLs from the general-1000 or platform test sets.**

## 4. Scoring

The five metrics and their algorithms are the same as section 4 of the [general-1000 README](../general-1000/README.md), with these additions:

- **Success rate**: a response that is a challenge page, block page or login page does not count as a success.
- **Breakdown by captcha type**: every metric is reported in total and again per `captcha_type`. Types with few samples are for reference only.
- `case_166` (`shopee_rotate_slide`) shows a captcha as soon as the page loads and then redirects to a login page, so there is no content to label. Its `truth_text` and `lie_text` are empty: it counts toward success rate only, not toward recall or noise hit rate.

## 5. Maintenance

**Every Friday morning**: open every sample and produce three lists: captcha no longer shown, site defects, and stale gold labels. The check only produces the lists; it never edits the test set automatically.

**During maintenance**:

- Captcha no longer shown, or site defect: remove the sample and replace it with a new one of the same captcha type.
- Stale gold label: redraft it, have a person review it, then replace it.
- The new sample keeps the `case_id` of the one it replaces and is logged in the replacement log below.

## 6. Replacement log

| Date | case_id | Removed URL | Reason | New URL |
|---|---|---|---|---|
| — | — | — | First version; no replacements yet | — |
