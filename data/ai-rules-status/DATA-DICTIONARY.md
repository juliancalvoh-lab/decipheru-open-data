# Data dictionary: AI rules status register, dated and sourced

Files: `ai-rules-status.csv` and `ai-rules-status.json`. 16 entries. Source of truth: https://decipheru.com/data/ai-rules-status (CSV https://decipheru.com/data/ai-rules-status.csv, JSON https://decipheru.com/data/ai-rules-status.json).

CSV: UTF-8, comma separated, double-quoted where a cell holds a comma, a quote or a line break, CRLF line ends, header row. An empty cell means no value; the column notes say why a value can be empty. Primary key: `id`.

## CSV columns

| Column | Type | Description | Allowed values |
| --- | --- | --- | --- |
| `id` | string | Stable identifier of the entry. Also its anchor on the web page. |  |
| `instrument` | string | The law, order, memo, guidance or framework, with its official reference. |  |
| `jurisdiction` | string | Where it applies, in words (for example `European Union`, `United States, state`). |  |
| `status` | string | Status code. See `status_label` and the JSON `status_words`. | `in-force`, `applies-from-date`, `amended`, `delayed`, `superseded`, `revoked`, `voluntary`, `paywalled-not-read` |
| `status_label` | string | Status in words: In force, Applies from a set date, Amended, Enforcement held, Superseded, Revoked, Voluntary framework, Text sold, not read. |  |
| `statement` | string | What the primary text says now, in plain words, with dates. |  |
| `read_on` | date (YYYY-MM-DD) | Day the sources were read (YYYY-MM-DD). |  |
| `recheck_by` | date (YYYY-MM-DD) | Day by which the entry must be read again (YYYY-MM-DD). |  |
| `sources` | string | Sources, separated by ` ; `. Each is `name <url> (read: what was read)`. |  |
| `row_url` | string (URL) | Link to the entry on decipheru.com. |  |

## JSON file

| Key | Holds |
| --- | --- |
| `name, description, license, license_url, cite_as, page, last_read, entries` | Dataset metadata. |
| `status_words` | Status code to label. |
| `changelog[]` | Dated changes: `date`, `kind`, `note`. |
| `rows[]` | One per entry. Same content as the CSV, keys in camelCase (`jurisdictionLabel`, `statusLabel`, `readOn`, `recheckBy`); `jurisdiction` is a code (`EU`, `US-federal`, `US-state`, `US-local`, `International`) and `sources[]` is a list of `{name, url, read}`. |

Licence: CC BY 4.0. Attribution: "DecipherU, decipheru.com", with a link to https://decipheru.com/data/ai-rules-status.
