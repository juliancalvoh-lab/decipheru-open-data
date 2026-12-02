# Data dictionary: Cost and time to get licensed, by state and license

Files: `licensing-costs.csv` and `licensing-costs.json`. 63 rows covering 36 licences and certifications. Source of truth: https://decipheru.com/data/licensing-costs (CSV https://decipheru.com/data/licensing-costs.csv, JSON https://decipheru.com/data/licensing-costs.json).

CSV: UTF-8, comma separated, double-quoted where a cell holds a comma, a quote or a line break, CRLF line ends, header row. An empty cell means no value; the column notes say why a value can be empty. Primary key: `credential_slug` + `jurisdiction`.

## CSV columns

| Column | Type | Description | Allowed values |
| --- | --- | --- | --- |
| `credential_slug` | string | DecipherU's identifier for the licence or certification. |  |
| `credential` | string | Licence or certification name. |  |
| `credential_type` | string | `license` or `certification`. | `license`, `certification` |
| `jurisdiction` | string | Two-letter state code, or `US` for a national default or a certification owner's price. |  |
| `jurisdiction_name` | string | Name of the jurisdiction as shown on the page. |  |
| `scope` | string | `state`: a state board rule. `default`: no single national rule; the entry used for states without their own. `owner`: a certification owner's price. | `state`, `default`, `owner` |
| `months_owner_stated` | number | A duration the owner states, such as a permit holding period. Blank when no owner states one. |  |
| `fees_usd` | number | Exam, application and first-license fees the board or owner lists, in US dollars. Leaves out courses, tuition, state-added fees and renewal. |  |
| `min_age` | number | Minimum age in years where the board or owner states one (it can be a median across states, so it can be fractional; `source_note` explains). |  |
| `criminal_record_policy` | string | `review` (the board decides case by case) or `restricted`, only where a board page says so. Blank means no rule was verified, not that none exists. | `review`, `restricted` |
| `hours_required` | number | Hours of instruction or supervised work the page states, as a number. Blank when the page gives none or gives a condition. |  |
| `hours_kind` | string | Kind of hours in `hours_required`. Compare only like kinds. | `instruction`, `supervised-work` |
| `hours_source_url` | string (URL) | Page that states the hours. |  |
| `as_of` | date (YYYY-MM-DD) | Day the entry was last checked against its sources (YYYY-MM-DD). |  |
| `source_note` | string | What the sources say, in short, and what the fee includes. |  |
| `source_urls` | string | Source pages, separated by ` \| `. |  |

## JSON file

| Key | Holds |
| --- | --- |
| `name, description, license, cite_as, url, last_updated` | Dataset metadata. |
| `fields` | Plain-English notes on the main columns. |
| `rows[]` | One entry per licence and jurisdiction; `sources[]` holds each page with its read day. |
| `funding[]` | Programs that can help pay for licensing, with source and date (JSON only, not in the CSV). |

Licence: CC BY 4.0. Attribution: "DecipherU, decipheru.com", with a link to https://decipheru.com/data/licensing-costs.
