# Age verification laws for adult websites

Where the law requires adult websites to check that a visitor is 18 or over, by country and US state, with the law's name, the date it took effect and a source.

- **Live version, checked daily:** [pornsleuth.com/age-verification-laws](https://pornsleuth.com/age-verification-laws)
- **This file:** `age-verification-laws.csv`, a snapshot of the same table. The live page is always newer.
- **Examples:** [`EXAMPLES.md`](EXAMPLES.md): Cloudflare WAF rules and a JSON list built from the CSV.

## Columns

| Column | Meaning |
|---|---|
| `place` | Country or US state |
| `country` | ISO 3166-1 code |
| `region` | US state code, empty for a country |
| `status` | Age check required · Law passed, not yet in force · Adult sites prohibited · No age-check law |
| `law` | The law's name or number |
| `effective_from` | Date the law itself sets for taking effect (YYYY-MM-DD), if known |
| `source` | The source the row was first taken from |
| `verified` | `yes` once confirmed against an official source |
| `last_changed` | Date of the row's latest logged change (YYYY-MM-DD), empty if none |
| `primary_source` | The law's own text or the regulator's page, where we have read it |
| `citation` | Where the law sits in the code |
| `enforcer` | Who enforces it |
| `scope` | Which sites it covers |
| `court_status` | Court rulings that affect enforcement, including the date enforcement began where a court delayed it |
| `court_source` | Source for the court status |

## Use and credit

Free to use, share and adapt under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit it as:

> PornSleuth, "Age verification laws for adult sites, by country and US state", https://pornsleuth.com/age-verification-laws

This is general information, not legal advice. Spotted a mistake? Open an issue, or use the [corrections form](https://pornsleuth.com/contact).

## About

Published by PornSleuth, an adult film catalogue. This repository and the tracker page are safe for work: no images, no ads.
