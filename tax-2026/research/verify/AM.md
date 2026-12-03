# Verification: Armenia (AM) — checker's file (independent check, 2026-11-25)

Researcher file: countries/AM.md / .json (all tax parameters SECONDARY, PwC only).

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX AMD/USD 24.11.2026 | 360.47 | 360.47 (CBA SOAP ExchangeRatesByDate 2026-11-24, CurrentDate 2026-11-24) | https://api.cba.am/exchangerates.asmx | OK (VERIFIED) |
| PIT rate employment | 20% flat (SECONDARY) | 20% «2023 թվականի հունվարի 1-ից 20 տոկոս» — Tax Code art. 150 p.1 (arlis official incorporation; edition carries amendments to mid-2020, schedule 23→22→21→20% already enacted) | https://www.arlis.am/DocumentView.aspx?DocID=143894 (→ /hy/acts/143894) | OK (official text; current edition not opened, PwC 2026 agrees) |
| PIT base: is the funded-pension payment deducted? | assumed PIT on gross (UNVERIFIED) | PIT on gross: SRC worked example — salary 550,000 → PIT 110,000 (=20% of gross), social payment 30,000, stamp 1,000, premium 10,800; art. 147 deductions list has no social-payment item | https://src.am/storage/File_Link_Uploade/%D4%BB%D6%80%D5%A1%D5%A6%D5%A5%D5%AF%D5%B4%D5%A1%D5%B6%20%D5%A9%D5%A5%D6%80%D5%A9%D5%AB%D5%AF_694cddf322847.docx (SRC leaflet on HO-459-N) | OK (now VERIFIED) |
| Funded pension (social payment) | 5% ≤500k; 10% − 25,000 above; cap 15 × min wage = 1,125,000 → max 87,500/month | same: Law on Funded Pensions art. 6 p.2(1) and p.6 «15 times the amount prescribed by … "On minimum monthly salary"» (edition with changes to HO-31-N of 12.02.2025) | https://www.arlis.am/en/acts/216323 | OK (VERIFIED); min wage AMD 75,000 in 2026 only from wageindicator.org (secondary) → cap 1,125,000 plausible |
| Stamp fee (employee) | 1,000 if ≤1m/month, 15,000 above | same: «In case of calculation base AMD 1.000.001 and more AMD 15000» (law as amended by HO-477-N of 17.12.2025, applies to salaries from 1.12.2025); SRC leaflet same | https://www.arlis.am/en/acts/229557 ; SRC leaflet above | OK (VERIFIED) |
| Universal health insurance premium (employee) | NOT IN FILE | Law HO-459-N of 17.12.2025: employees with salary ≥200,001 pay 4,800/month (≤500,000) or **10,800/month (≥500,001)** for Dec 2025 and 2026, withheld by employer and paid **to the state budget**; IE/notaries with 2025 turnover ≥2.4m pay 129,600/yr. Secondary: foreign employees covered only with a right of residence (armenian-lawyer.com) | SRC leaflet above; https://www.ey.com/en_am/technical/tax-and-law-alerts/implementation-of-the-universal-health-insurance-system ; https://armenian-lawyer.com/immigration/mandatory-health-insurance-in-armenia-from-2026-expected-impact-on-salaried-employees/ | WRONG (missing): AMD 129,600/yr = USD 360 per employee profile; paid to the state budget → I classify it as an employee social contribution (tax-like) |
| IE stamp fee (P4) | not in file | AMD 120,000/yr when base > 12m (art. 12 p.1(2)) | https://www.arlis.am/en/acts/229557 | WRONG (missing in P4): USD 333 |
| VAT 20% | 20% (SECONDARY) | 20% — Tax Code art. 63 p.1 | arlis Tax Code above | OK (VERIFIED) |
| VAT on residential rent / food | rent 0, food 20% | no reduced food rate in art. 63–64; no residential-lease exemption found in art. 64; private landlords pay 10% PIT on rent (art. 150 p.7), not VAT | arlis Tax Code above | OK as "private landlord" assumption |
| Turnover tax for services (P4) | 10% ("other activities", PwC 2026) | the 2020 edition I could open says 5% for «Այլ գործունեությունից»; PwC 2026 says 10% — the current edition was not opened | arlis Tax Code above (old edition) | UNCLEAR (official current text needed) |
| Child benefit (P2) | none | not checked further | — | not re-checked |

## Recomputation (independent recalculation), USD
| profile | item | file | mine (with health premium) | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | employee contrib (stamp + premium) | 499 | 859 | +360 | |
| P1 100k | income tax | 20,000 | 20,000 | 0 | |
| P1 100k | net | 79,501 | 79,141 | −360 | |
| P1 100k | VAT | 7,288 | 7,255 | −33 | |
| P1 100k | total to state | 27,787 | 28,113 | +326 | state share 27.79% → 28.11% (+0.33 pp) |
| P1 200k | total to state | 55,120 | 55,447 | +327 | 27.56% → 27.72% (+0.16 pp) |
| P2 100k | total to state | 27,787 | 28,113 | +326 | +0.33 pp |
| Comp Check | employee rate 100k / 200k | 20.50% / 20.25% | 20.86% / 20.43% | | +0.36 / +0.18 pp |
Without the premium the recalculation reproduces the file to the dollar (arithmetic OK).

JSON: P1/P2/P4 shape and sums OK (total, cost, share, net_after_vat match). P3 objects are `{"regime":"none","notes":…}` instead of `null` or a full profile — harmless but differs from other countries (KZ uses null).

## Required corrections
1. Add the universal health insurance premium (Law HO-459-N, 17.12.2025): AMD 10,800/month = 129,600/yr (USD 360) for salaries ≥ AMD 500,001, withheld by the employer and paid to the state budget (SRC leaflet). Treat as employee social contribution (or, if classified otherwise, as non-tax mandatory, but it cannot be absent). Note: for foreigners only with a right of residence (secondary). Update Comp Check: 100k 20.86%, 200k 20.43%, 50k ≈21.7%.
2. Upgrade to VERIFIED: PIT 20% on gross (Tax Code art. 150; SRC example), VAT 20% (art. 63), funded-pension formula and 15× min-wage cap (Law on Funded Pensions art. 6), stamp fee 15,000 (law on servicemen compensation art. 12, HO-477-N).
3. P4: add IE stamp fee AMD 120,000/yr (USD 333) and, from the second year, the IE health premium AMD 129,600/yr; the 10% turnover-tax rate for services still needs the current Tax Code edition (the 2020 edition says 5%).
4. Minimum wage 75,000 for the pension cap: confirm on the official "On minimum monthly salary" law.
