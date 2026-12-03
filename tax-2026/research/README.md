# TOPHEADS tax research, November 2026 (21 countries, 22 points)

The research behind Comp Check data v2 and behind Mike Torchinsky's article on payroll tax burden.
2026 rules, amounts in USD at central-bank / ECB reference rates of 23–24.11.2026 (`fx_date` in each JSON).
This public copy holds the results, sources and verification notes. The calculation scripts are not included.

## Layout
- `countries/<CC>.json` — the computed profiles plus `unverified` (what the model assumes without a primary source).
- `countries/<CC>.md` — sources and reasoning, line by line.
- `countries/RU_treaty_suspension.md`, `_shared_ru_treaty_note.txt` — Russia's tax treaties: Decree 585 and
  partner-side suspensions.
- `verify/<CC>.md` — the independent second pass ("confirmed / corrected / unclear").
- `factcheck/` — the article's final fact-check (report, Russia sources, regime sources, claims, numbers).
  The Numbeo section of `report.md` is shortened in this copy: Numbeo data is not included (licence).
- `methodology.md` — the method in Russian. `sources.md` — the source list.

## Profiles (keys in `profiles`; the US file has `profiles_nyc` and `profiles_tx`)
- `P1_50k`, `P1_100k`, `P1_200k`, `P1_400k` — single employee, no children, locally hired, standard rules.
- `P2_100k` — couple, one earner at $100K, two children aged 6 and 10; universal child benefits included.
- `P3_100k`, `P3_200k`, `P3_400k` — the P1 person under the country's newcomer regime, where one exists.
  Where none exists the entry holds only `notes` (and `regime`), or is `null` (KZ, ME).
- `P4_100k` — freelancer / sole trader, revenue $100K, 10% business costs, the country's simplified regime
  where one exists. `null` for KZ and TH. AM also has `P4_100k_hitech_alternative`.

## Fields (USD; `local_currency` repeats them in the local currency)
`gross_usd`, `employer_contrib_usd`, `employer_cost_usd`, `employee_contrib_usd`, `income_tax_usd`,
`local_tax_usd`, `benefits_usd`, `net_usd`, `vat_usd` (estimated VAT/sales tax on spending the whole net, one
basket for all countries), `total_to_state_usd`, `state_share_of_employer_cost`, `net_after_vat_usd`,
`non_tax_mandatory_usd`, plus country-specific detail.

Do not assume one accounting identity. Measured on 25.11.2026 over all 179 numeric profiles:
- Spain: `income_tax_usd` already includes the Madrid part that `local_tax_usd` shows. Adding both double counts.
- Kazakhstan: `net_usd` is after the mandatory 10% pension (OPC); `net_before_mandatory_pension_usd` is before it.
  `non_tax_mandatory_usd` holds the employee OPC and the employer OPVR 3.5%; `employer_cost_usd` includes OPVR.
- Switzerland: `net_usd` is before the mandatory private payments; `non_tax_mandatory_usd` mixes employee-side
  (KVG, employee BVG, NBU: $13,062.04 at $100K) and employer-side (employer BVG). The split is not in the JSON.
- UAE: `non_tax_mandatory_usd` is employer-side (health insurance, gratuity accrual) apart from a tiny ILOE.
- Freelancers: `net_usd` is after the 10% business costs, so it is $10,000 below gross minus taxes.
- Serbia and Montenegro: $1 rounding differences.
