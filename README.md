# Flowda · Test Sets

This repository holds the latest gold-labelled test sets for the Flowda `/extract` API, with a description of each.

## Layout

```
testsets/
├── README.md
├── general-1000/
│   ├── general-1000.csv   # Current version, used for every full test run
│   └── README.md          # Fields, composition, selection criteria, scoring, maintenance, replacement log
├── anti-bot/
│   ├── anti-bot.csv       # Current version, grouped by captcha type
│   └── README.md
└── platform/
    ├── platform.csv       # Current version, grouped by platform
    └── README.md
```

## Versioning

- Each test set keeps one current file. Maintenance updates that file in place; earlier versions are tracked in the git history.
- Before each full test run, freeze the current version and state in the report which date's version was used, e.g. "general-1000, 2026-12-16 version".
- A replacement sample must come from the same group and be of similar difficulty. Every replacement is logged in the "Replacement log" of that set's README: which sample was removed, why, and which sample replaced it.

## Maintenance

All three test sets are checked every Friday morning. The check only produces lists; it never edits a test set automatically. Removing, replacing or updating gold labels is done during maintenance, after a person confirms each change. See each test set's README for the details.
