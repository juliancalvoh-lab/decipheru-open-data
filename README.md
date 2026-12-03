# DecipherU open data

Reference tables from [decipheru.com](https://decipheru.com/data), free to reuse under [CC BY 4.0](LICENSE). Every value carries the page it comes from and the day it was read. A blank is never a zero; each data dictionary says what a blank means.

The live files on decipheru.com are the source of truth. This repository is a dated copy, with a data dictionary and a [Frictionless Data](https://datapackage.org/) descriptor (`datapackage.json`) so the tables load straight into data tools.

| Dataset | Rows | Files | Page |
| --- | --- | --- | --- |
| Certification renewal requirements, compared | 266 | [CSV](data/certification-renewals/certification-renewals.csv), [JSON](data/certification-renewals/certification-renewals.json), [dictionary](data/certification-renewals/DATA-DICTIONARY.md) | https://decipheru.com/data/certification-renewals |
| Licensing and certification exam facts | 129 | [CSV](data/exam-facts/exam-facts.csv), [JSON](data/exam-facts/exam-facts.json), [dictionary](data/exam-facts/DATA-DICTIONARY.md) | https://decipheru.com/data/exam-facts |
| Cost and time to get licensed, by state and license | 62 | [CSV](data/licensing-costs/licensing-costs.csv), [JSON](data/licensing-costs/licensing-costs.json), [dictionary](data/licensing-costs/DATA-DICTIONARY.md) | https://decipheru.com/data/licensing-costs |
| AI rules status register, dated and sourced | 16 | [CSV](data/ai-rules-status/ai-rules-status.csv), [JSON](data/ai-rules-status/ai-rules-status.json), [dictionary](data/ai-rules-status/DATA-DICTIONARY.md) | https://decipheru.com/data/ai-rules-status |

## Datasets

### Certification renewal requirements, compared

Renewal cycle, continuing education per cycle, annual minimum, fees, what counts and grace period for security, AI and cloud certifications and some US state licences. One row per credential and field.

- **Files:** [`data/certification-renewals/certification-renewals.csv`](data/certification-renewals/certification-renewals.csv), [`.json`](data/certification-renewals/certification-renewals.json), [data dictionary](data/certification-renewals/DATA-DICTIONARY.md). 266 rows: 19 credentials times 14 fields.
- **Page on decipheru.com:** https://decipheru.com/data/certification-renewals
- **Live files:** https://decipheru.com/data/certification-renewals.csv and https://decipheru.com/data/certification-renewals.json
- **Read dates in this copy:** 2026-11-13 to 2026-12-01.
- **Sources:** 16 source sites, including assets.contentstack.io, aws.amazon.com, certnexus.com, cloud.google.com, databricks.com, edge.sitecorecloud.io, flsenate.gov, insurance.ca.gov, isc2.org, learn.microsoft.com, mortgage.nationwidelicensingsystem.org, myfloridacfo.com and others. Each row links its own source.

**Method**

- Each value comes from the credential owner's own page (or the state regulator's page for a licence). The row names the page, links it, and gives the day it was read.
- A blank is never a zero. Status `not-stated` means we read the owner's page and it does not state that field; the row links the page we checked. Status `not-applicable` means the field does not apply, for example credit hours for a certification renewed by exam, with the page that shows why.
- Value changes are recorded in the changelog inside the JSON file. On the site, a test fails when a published value moves without a changelog line.

**Limits**

- Owners change rules, often on a set date, and decide individual cases. Confirm with the owner before you pay a fee or let a date pass.
- Some values are restated from the owner's wording (for example a period in months written as days). The `note` column says so where it applies.
- Facts for planning, not legal or professional advice. DecipherU is not affiliated with any certification body or regulator named in the data.

**Update cadence:** Owner pages are read again when DecipherU updates the table; each value change gets a dated changelog line in the JSON file. The `read_on` column gives the day each value was last read.

**Cite:** DecipherU. (2026). Certification renewal requirements, compared [Data set]. https://decipheru.com/data/certification-renewals

### Licensing and certification exam facts

Questions, time allowed, passing standard, exam fee and retake rule for the exams DecipherU covers, one row per fact, each with the owner's page and the date it was read.

- **Files:** [`data/exam-facts/exam-facts.csv`](data/exam-facts/exam-facts.csv), [`.json`](data/exam-facts/exam-facts.json), [data dictionary](data/exam-facts/DATA-DICTIONARY.md). 129 rows covering 22 exams.
- **Page on decipheru.com:** https://decipheru.com/data/exam-facts
- **Live files:** https://decipheru.com/data/exam-facts.csv and https://decipheru.com/data/exam-facts.json
- **Read dates in this copy:** 2026-10-07 to 2026-12-03.
- **Sources:** 17 source sites, including assets.contentstack.io, aws.amazon.com, certnexus.com, cloud.google.com, databricks.com, docs.aws.amazon.com, dre.ca.gov, iapp.org, insurance.ca.gov, isc2.org, learn.microsoft.com, mortgage.nationwidelicensingsystem.org and others. Each row links its own source.

**Method**

- Each fact is read on the exam owner's own page (the regulator, licensing system or certification body). The row names and links that page and gives the day it was read.
- A fact we have not confirmed is left out of the file, never filled in. A figure the owner says it does not publish is kept with that wording.
- `value_number` is filled only from one plain owner figure (scored question count, minutes, US dollar fee).

**Limits**

- Exam owners change formats, fees and vendors. Check the owner's page before you book.
- Not legal advice. DecipherU is not affiliated with any exam owner named in the data.

**Update cadence:** Facts are read again when DecipherU updates the table. The `as_of` column gives the day each fact was last read.

**Cite:** DecipherU. (2026). Licensing and certification exam facts: questions, time, passing standard and fee [Data set]. https://decipheru.com/data/exam-facts

### Cost and time to get licensed, by state and license

Exam, application and first-license fees, required training hours, a time in months only where the owner states one, minimum age and criminal record policy, by state where the board sets its own rules.

- **Files:** [`data/licensing-costs/licensing-costs.csv`](data/licensing-costs/licensing-costs.csv), [`.json`](data/licensing-costs/licensing-costs.json), [data dictionary](data/licensing-costs/DATA-DICTIONARY.md). 62 rows covering 35 licences and certifications.
- **Page on decipheru.com:** https://decipheru.com/data/licensing-costs
- **Live files:** https://decipheru.com/data/licensing-costs.csv and https://decipheru.com/data/licensing-costs.json
- **Read dates in this copy:** 2026-09-26 to 2026-11-05.
- **Sources:** 42 source sites, including aswb.org, aws.amazon.com, barbercosmo.ca.gov, bcb.az.gov, cert.eccouncil.org, dfs.ny.gov, dmv.ca.gov, dmv.ny.gov, dos.ny.gov, dps.texas.gov, dre.ca.gov, eccouncil.org and others. Each row links its own source.

**Method**

- Each figure comes from the state board's or certification owner's page. The row lists the pages and the day the entry was last checked.
- Only verified fields appear. A blank means not verified, never zero. Required hours are not converted into months.

**Limits**

- Fees leave out courses, tuition, state-added fees and renewal unless `source_note` says otherwise.
- Not legal advice. DecipherU is not affiliated with any board or owner named in the data.

**Update cadence:** Entries are checked again when DecipherU updates the table. The `as_of` column gives the day each entry was last checked.

**Cite:** DecipherU. (2026). Cost and time to get licensed, by state and license [Data set]. https://decipheru.com/data/licensing-costs

### AI rules status register, dated and sourced

Where AI laws, executive orders, agency memos, supervisory guidance and frameworks in the EU and the US stand, one entry per instrument: a one-word status, what the primary text says now, the sources read, the day they were read and the day they must be read again.

- **Files:** [`data/ai-rules-status/ai-rules-status.csv`](data/ai-rules-status/ai-rules-status.csv), [`.json`](data/ai-rules-status/ai-rules-status.json), [data dictionary](data/ai-rules-status/DATA-DICTIONARY.md). 16 entries.
- **Page on decipheru.com:** https://decipheru.com/data/ai-rules-status
- **Live files:** https://decipheru.com/data/ai-rules-status.csv and https://decipheru.com/data/ai-rules-status.json
- **Read dates in this copy:** 2026-11-14 to 2026-12-01.
- **Sources:** 12 source sites, including ai-act-service-desk.ec.europa.eu, cppa.ca.gov, docs.modulos.ai, eur-lex.europa.eu, federalreserve.gov, govinfo.gov, iso.org, leg.colorado.gov, nvlpubs.nist.gov, nyc.gov, storage.courtlistener.com, whitehouse.gov. Each row links its own source.

**Method**

- Each entry is written from the primary text: the Official Journal, the Federal Register, the state session law, the agency's own page or the court filing. The `sources` column names each source, links it and says which part was read.
- Every entry has a read day and a read-again day. On the site, a test fails the day any read-again date passes, so a stale entry cannot stay published unnoticed.
- Corrections made before publication are listed in the changelog inside the JSON file.

**Limits**

- Educational, not legal advice. Status words are a summary; the `statement` column and the linked text are what count.
- ISO/IEC 42001 is sold by ISO and was not read; the entry says so.
- Court orders and agency dates change quickly. One entry (the Colorado enforcement stipulation) says the court's order was not read; check the docket.

**Update cadence:** Each entry has its own `recheck_by` date. Entries are read again by that date and any change is logged in the JSON changelog.

**Cite:** DecipherU. (2026). AI rules status register, dated and sourced [Data set]. https://decipheru.com/data/ai-rules-status

## Licence and attribution

All data in this repository is licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may copy, share and adapt it, including for commercial use, if you give credit. Attribution text: **"DecipherU, decipheru.com"**, with a link to the dataset's page on decipheru.com.

Quoted sentences from third-party documents (for example SEC filings or an owner's web page) remain the words of their authors; the licence covers DecipherU's compilation.

## How to cite

Cite the dataset you use:

- DecipherU. (2026). Certification renewal requirements, compared [Data set]. https://decipheru.com/data/certification-renewals
- DecipherU. (2026). Licensing and certification exam facts: questions, time, passing standard and fee [Data set]. https://decipheru.com/data/exam-facts
- DecipherU. (2026). Cost and time to get licensed, by state and license [Data set]. https://decipheru.com/data/licensing-costs
- DecipherU. (2026). AI rules status register, dated and sourced [Data set]. https://decipheru.com/data/ai-rules-status

`CITATION.cff` gives the citation for the whole repository; GitHub shows it under "Cite this repository".

## Load the data

```python
# pip install frictionless
from frictionless import Package
package = Package("https://raw.githubusercontent.com/juliancalvoh-lab/decipheru-open-data/main/datapackage.json")
rows = package.get_resource("certification-renewals-csv").read_rows()
```

```r
x <- read.csv("https://raw.githubusercontent.com/juliancalvoh-lab/decipheru-open-data/main/data/certification-renewals/certification-renewals.csv")
```

## Corrections and contact

Found an error? Use https://decipheru.com/corrections or write to support@decipheru.com. Corrections are made on decipheru.com first and reach this repository with the next refresh; see [CHANGELOG.md](CHANGELOG.md).

DecipherU is not affiliated with any certification body, regulator, exam owner or company named in the data. Nothing here is legal or professional advice.
