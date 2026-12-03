# Data dictionary: Licensing and certification exam facts

Files: `exam-facts.csv` and `exam-facts.json`. 129 rows covering 22 exams. Source of truth: https://decipheru.com/data/exam-facts (CSV https://decipheru.com/data/exam-facts.csv, JSON https://decipheru.com/data/exam-facts.json).

CSV: UTF-8, comma separated, double-quoted where a cell holds a comma, a quote or a line break, CRLF line ends, header row. An empty cell means no value; the column notes say why a value can be empty. Primary key: `exam_slug` + `fact`.

## CSV columns

| Column | Type | Description | Allowed values |
| --- | --- | --- | --- |
| `exam_slug` | string | DecipherU's identifier for the exam. |  |
| `exam` | string | Exam name. |  |
| `state` | string | Two-letter state code of a state licence exam, `US` for a national licence exam, empty for a certification exam. |  |
| `owner` | string | Body that owns or runs the exam. |  |
| `fact` | string | Which fact the row holds. | `Questions`, `Time allowed`, `Passing standard`, `Exam fee`, `Retake rule`, `Delivered by`, `Exam version` |
| `value` | string | The fact as the owner states it, or a short restatement of the owner's sentence. |  |
| `value_number` | number | The value as a plain number, only when the owner states one plain figure (scored questions, minutes or US dollars). Empty otherwise. |  |
| `unit` | string | Unit of `value_number`. | `questions`, `minutes`, `usd` |
| `as_of` | date (YYYY-MM-DD) | Day the owner's page was read (YYYY-MM-DD). |  |
| `source_name` | string | Name of the owner's page. |  |
| `source_url` | string (URL) | Link to the owner's page. |  |
| `license_page` | string (URL) | DecipherU page for that licence. Empty for certification exams. |  |
| `exam_type` | string | `license` or `certification`. | `license`, `certification` |
| `free_practice` | string (URL) | DecipherU free practice page for a certification exam. Empty for licence exams and retired exams. |  |

## JSON file

| Key | Holds |
| --- | --- |
| `name, description` | Dataset title and description. |
| `license` | CC-BY-4.0. |
| `cite_as, page, last_read` | Suggested citation, web page, newest read day. |
| `columns` | Column names of the CSV, in order. |
| `rows[]` | The same rows as the CSV, with the same keys. |

Licence: CC BY 4.0. Attribution: "DecipherU, decipheru.com", with a link to https://decipheru.com/data/exam-facts.
