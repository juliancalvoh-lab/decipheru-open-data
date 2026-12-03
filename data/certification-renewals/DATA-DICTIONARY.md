# Data dictionary: Certification renewal requirements, compared

Files: `certification-renewals.csv` and `certification-renewals.json`. 266 rows: 19 credentials times 14 fields. Source of truth: https://decipheru.com/data/certification-renewals (CSV https://decipheru.com/data/certification-renewals.csv, JSON https://decipheru.com/data/certification-renewals.json).

CSV: UTF-8, comma separated, double-quoted where a cell holds a comma, a quote or a line break, CRLF line ends, header row. An empty cell means no value; the column notes say why a value can be empty. Primary key: `credential_slug` + `field`.

## CSV columns

| Column | Type | Description | Allowed values |
| --- | --- | --- | --- |
| `credential_slug` | string | DecipherU's identifier for the credential. Also the anchor of its row on the web page. |  |
| `credential` | string | Credential name as the owner writes it. |  |
| `credential_type` | string | `certification` (owned by a certification body) or `licence` (a US state licence). | `certification`, `licence` |
| `body` | string | Owner of the credential: the certification body or the regulator. |  |
| `jurisdiction` | string | `INTL` for a certification, `US-NMLS` for the NMLS mortgage licence, or the two-letter state code of a state licence. |  |
| `field` | string | Which renewal fact the row holds (14 per credential). | `cycle`, `cycle_start`, `ce_per_cycle`, `ce_required_topics`, `annual_minimum`, `what_counts`, `renewal_method`, `renewal_opens`, `renewal_window`, `grace`, `renewal_fee`, `yearly_fee`, `late_fee`, `renewal_discount` |
| `field_label` | string | Plain-English label of `field`, as shown on the web page. |  |
| `status` | string | `stated`: the owner's page states it. `not-stated`: the page we read does not state it. `not-applicable`: the field does not apply to this credential. | `stated`, `not-stated`, `not-applicable` |
| `value` | string | The value as shown on the page. For `not-stated` and `not-applicable` rows it holds that wording, never a guess. |  |
| `value_number` | number | The value as a plain number, only when the owner states one plain figure (months, credits, hours, days, percent or US dollars). Empty otherwise. |  |
| `unit` | string | Unit of `value_number`, for example `months`, `CPE credits`, `hours`, `days`, `percent`, `USD`. |  |
| `note` | string | What the owner's page says, in short, and any restatement we made. |  |
| `source_name` | string | Name of the page the value comes from. |  |
| `source_url` | string (URL) | Link to that page (or, for `not-stated`, the page we checked). |  |
| `page_read` | string | Title of the page read, where it differs from `source_name`. |  |
| `read_on` | date (YYYY-MM-DD) | Day the page was read (YYYY-MM-DD). |  |
| `table_url` | string (URL) | Link to the credential's row on decipheru.com. |  |

## JSON file

| Key | Holds |
| --- | --- |
| `name, description` | Dataset title and description. |
| `license, license_url` | CC-BY-4.0 and the licence link. |
| `cite_as` | Suggested citation. |
| `page, last_read, credentials` | Web page, newest read day, number of credentials. |
| `columns` | Column names of the CSV, in order. |
| `changelog[]` | Dated value changes: `date`, `kind`, `note`. |
| `rows[]` | The same rows as the CSV, with the same keys. |

Licence: CC BY 4.0. Attribution: "DecipherU, decipheru.com", with a link to https://decipheru.com/data/certification-renewals.
