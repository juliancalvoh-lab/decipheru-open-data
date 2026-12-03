# Changelog

Value-level changes for each dataset are also logged inside its JSON file (`changelog`), where the dataset has one.

## 2.1.0, 2026-12-03

- Certification renewal requirements, compared: updated from decipheru.com.
- Licensing and certification exam facts: updated from decipheru.com.
- Cost and time to get licensed, by state and license: updated from decipheru.com.
- AI rules status register, dated and sourced: added.

## 2.0.0, 2026-12-02

- Files moved into one folder per dataset: `data/<dataset>/<dataset>.csv`, `.json` and `DATA-DICTIONARY.md`. The 2026-11-17 files at the repository root are replaced.
- Added `datapackage.json` (Frictionless Data Package v2) with a table schema for every CSV, byte counts and SHA-256 hashes.
- Added the full CC BY 4.0 legal code as `LICENSE`.
- Certification renewal requirements, compared: added, 280 rows (20 credentials, read 2026-11-13 to 2026-12-01).
- Licensing exam facts: 41 rows (the 2026-11-17 copy had 30).
- Cost and time to get licensed: unchanged, 63 rows.

## 1.0.0, 2026-11-17

- First snapshot: licensing exam facts (30 rows) and cost and time to get licensed (63 rows).
