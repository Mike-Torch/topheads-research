# Executive take-home pay and tax burden in 22 cities, 2026 rules (TOPHEADS tax research)

**Author:** Mike Torchinsky, TOPHEADS (https://topheads.ai)
**Rules year:** 2026. **Exchange rates:** central-bank / ECB reference rates of 23–24 November 2026.
**Published in:** TOPHEADS Magazine No. 1, "How much does the state take from your salary?" https://topheads.ai/magazine/1/taxes
**Interactive tool:** https://topheads.ai/comp-check/move

## What this is
A model of what a senior employee, a family with one earner, and a freelancer keep from a gross salary of $50,000 to $1,000,000 a year in 22 locations across 21 countries. It covers employer and employee social contributions, income tax, universal child benefits, mandatory non-tax payments (health insurance, pensions), and an estimate of VAT or sales tax on spending. Where a country offers one, it also includes the newcomer tax regime (Cyprus 50%, Spain Beckham, Netherlands 30% ruling, Portugal IFICI, Serbia, Israel olim 2026, Thailand LTR).

Countries: AE, AM, CA, CH, CY, DE, ES, GB, GE, IL, KZ, ME, NL, PL, PT, RS, RU, SG, TH, TR, US (New York City; Austin, Texas).

## Files
- `executive_net_pay_2026.csv`: one row per location × series × gross salary (983 rows). All amounts are in USD per year. `state_share` is the share of the employer's total cost (for freelancers, of revenue) that goes to the state.
- `grid.json`: the same grid, plus per-location sources, unverified assumptions and verification notes.
- `research/`: the full research. It has the computed profiles per country (`<CC>.json`), line-by-line sources and reasoning (`<CC>.md`), an independent second-pass verification (`verify/`), the article fact-check (`factcheck/`), and the method (`methodology.md`, in Russian) with sources (`sources.md`).

## Series
- `employee_single`: single employee, no children, locally hired, standard rules.
- `employee_family2`: couple, one earner, two children aged 6 and 10.
- `freelancer`: sole trader under the country's simplified regime, with 10% business costs. Each series stops where the regime's limit is reached.
- `regime`: the single employee under the location's newcomer regime (column `regime`).

## What is not included
The calculation code (the country models and the grid builder) is not published. This repository holds the data, sources, verification notes and the method.

## Accuracy
The grid is generated from the country models, never edited by hand. Between anchor salaries it is refined until linear interpolation is within 0.3 percentage points of gross. The largest measured gap is 0.28 pp. 151 of the 983 cells are checked directly against the models' published profiles. Each model lists what it assumes without a primary source in `unverified`. Read these before quoting a figure.

## Limitations
Tax rules are modelled from public sources for a typical case and are not tax advice. Personal circumstances, local surcharges, treaties and deductions can change the result. VAT is estimated with one spending basket for every country.

## How to cite
Torchinsky, M. (2026). *Executive take-home pay and tax burden in 22 cities, 2026 rules.* TOPHEADS. Zenodo. https://doi.org/10.5281/zenodo.24803328

Article: https://topheads.ai/magazine/1/taxes. Author ORCID: https://orcid.org/0009-0006-0379-7379

## Licence
Creative Commons Attribution 4.0 International (CC BY 4.0). You may reuse the data with attribution to TOPHEADS / Mike Torchinsky and a link to the source.
