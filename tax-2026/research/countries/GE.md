# Georgia (GE) — tax burden 2026

- Country: Georgia
- City of calculation: Tbilisi (no local income tax in Georgia)
- Currency: GEL
- FX: 2.5926 GEL per 1 USD — NBG official rate valid on 24.11.2026 (set 20.11.2026, valid from 21.11.2026; 23.11 was a holiday). The rate set on 24.11 (valid 25.11) is 2.5922. Source: https://nbg.gov.ge/gw/api/ct/monetarypolicy/currencies/en/json/?date=2026-11-24 (fetched with curl) — VERIFIED

## Parameter table

| parameter | value | source URL | status | note |
|---|---|---|---|---|
| Personal income tax | flat 20% | https://taxsummaries.pwc.com/georgia/individual/taxes-on-personal-income (last reviewed 02.09.2026) | SECONDARY | official Tax Code art. 81 — to confirm on matsne.gov.ge |
| Territorial scope | "Resident individuals are exempt from tax on income that does not have a Georgian source." | same PwC page | SECONDARY | |
| Funded pension: who | law applies to employers, citizens of Georgia, and "foreign citizens having permanent residence permits and stateless persons having permanent residence permits in Georgia" (art. 1(4)); mandatory for employees (art. 3(2)); self-employed may join voluntarily (art. 3(3)); those 40+ at entry into force could opt out (art. 22) | https://matsne.gov.ge/en/document/view/4280127 (Law of Georgia "On Funded Pension", consolidated 26.06.2025–16.09.2026) | VERIFIED | art. 1(4)(c) in the consolidated text: «aliens permanently residing in Georgia and stateless persons, except for non-resident natural persons» — i.e. permanent-residence holders, and only while tax resident (citizens too are excluded while non-resident). A newly arrived Russian citizen on a temporary/work residence permit is NOT covered → no pension contributions |
| Funded pension: rates | employer 2% of taxable salary (own expense); employee 2% (withheld by employer); state 2% on first GEL 24,000 of annual salary and 1% on 24,000–60,000, nothing above 60,000; self-employed participant 4% (art. 3(6)) | same | VERIFIED | individual defined-contribution accounts, inheritable → classified as NON-TAX mandatory payment (brief layer 6); not added to taxes |
| VAT | standard 18% | https://taxsummaries.pwc.com/georgia/individual/other-taxes (last reviewed 02.09.2026) | SECONDARY | no reduced food rate — to confirm |
| Tax Code: PIT rate | "A natural person's taxable income shall be taxed at the rate of 20%, unless otherwise provided for by this Code." (art. 81(1)); 5% for certain rental income (81(2)–(3)) | https://matsne.gov.ge/en/document/view/1043717 (Tax Code of Georgia, consolidated 15.10.2026–28.10.2026) | VERIFIED | upgrades the PwC line above |
| Tax Code: residency | resident for the tax year if "has actually stayed in the territory of Georgia for 183 or more days in any continuous 12-calendar-month period" (art. 34(2)); Minister of Finance may grant residency to a high net worth individual (art. 34(6)) | same | VERIFIED | |
| Tax Code: foreign-source income | exempt: "income (including gain) received by a resident natural person, which does not belong to Georgian source income" (art. 82(1)(u)); residents' gross income includes income from sources inside and outside Georgia (art. 100(1)) but foreign-source part is exempt; non-residents only Georgian-source (art. 100(2)) | same | VERIFIED | salary for work in Georgia ≤30 calendar days paid by a non-resident employer exempt (art. 82(1)(y)) |
| Tax Code: pension contributions | exempt: "a pension contribution made to the individual pension account of a participant of the funded pension scheme" (art. 82(1)(b³)) | same | VERIFIED | applies to employee's 2% → PIT base = 98% of gross for a participant. Cross-check Eurofast Payroll Guide 2025 example: 2,000 gross − 40 pension → base 1,960 → PIT 392 → net 1,568 (https://eurofast.eu/wp-content/uploads/2025/02/PayrollGuide2025_Georgia.pdf) |
| Personal allowances | none; GEL 3,000 exemption only for listed groups (certain veterans, single parents, adoptive parents…) (art. 82(2)(a)); "Employees are not entitled to claim deductions" | same; https://taxsummaries.pwc.com/georgia/individual/deductions | VERIFIED | no child allowance in tax for a two-parent family with one earner (UNVERIFIED that no other rule applies — the GEL 3,000 list was not read in full) |
| Small business status (IE) | for an entrepreneur natural person (art. 88(1)); limit GEL 500,000 gross income per calendar year (art. 88(3)); tax 1% of gross income, 3% once gross income exceeds GEL 500,000 (art. 90(1)–(2)); the Government may prohibit activities (art. 88(2)) | https://matsne.gov.ge/en/document/view/1043717 | VERIFIED | list of prohibited activities — see next lines |
| Micro business status | individual without hired labour, gross income ≤ GEL 30,000/yr, pays no income tax (art. 84(1), 86) | same | VERIFIED | not relevant at USD 100k |
| Small business: who and what | "non-residents can also register as Individual Entrepreneurs" and may apply; 1% applies "only to income that is considered to originate from Georgia" (services performed in Georgia are Georgian-source); ineligible activities include tax/audit consulting, medical, architectural, legal/notarial, advisory and financial services, gambling, excise goods, staffing, licensed activities | https://ge.andersen.com/1-tax-regime/ (Andersen Georgia, 22.09.2026) | UNVERIFIED (Andersen is not Big-4; official list is the annex of Government Resolution No. 415 of 29.12.2010, https://matsne.gov.ge/ru/document/view/1164635 — body behind paywall) | P4 assumes an eligible activity (e.g. software development/design), not consulting |
| Small business procedure changes 2026 | Minister of Finance Order N38 (published 06.02.2026, in force 30 days later): status takes effect from the application date; reapplication only from next tax year after cancellation; monthly declarations mandatory; no change to 1% / GEL 500,000 reported | https://eurofast.eu/?p=34972 | UNVERIFIED (Eurofast, not Big-4) | no effect on the P4 numbers |
| VAT on services to foreign clients | B2B services to foreign clients are generally outside Georgian VAT (place of supply) and excluded from the GEL 100,000 registration threshold; registration compulsory above GEL 100,000 turnover in any 12 months | https://ge.andersen.com/1-tax-regime/ | UNVERIFIED (Andersen; Tax Code VAT chapter not read) | P4: no VAT on sales assumed |
| VAT rate | "The VAT rate shall be 18%." (art. 166) — single rate, no reduced food rate | https://matsne.gov.ge/en/document/view/1043717 (offset 400k, arts. 158–179) | VERIFIED | food bucket at 18% |
| VAT exemptions (basket) | medical services (art. 170(1)(a)), education by an educational institution (170(1)(e)), financial services (171(1)(a)) exempt without deduction right | same | VERIFIED | insurance not named separately in the chunk read; treated as exempt bucket per brief |
| Residential rent | no exemption found in arts. 158–179; landlords are usually private individuals taxed at 5% PIT on residential rent (art. 81(2)) and not VAT-registered → rent bucket VAT = 0 | same | UNVERIFIED (assumption; would be confirmed by the remaining VAT exemption articles of the Tax Code) | |
| FX GEL/USD | 2.5926 (valid 24.11.2026); cross-check via CBR: 82.1488 RUB/USD ÷ 31.6859 RUB/GEL = 2.5926 | https://nbg.gov.ge/gw/api/ct/monetarypolicy/currencies/en/json/?date=2026-11-24 ; https://www.cbr.ru/scripts/XML_daily.asp?date_req=24/11/2026 | VERIFIED | EUR 2.8423, RUB 3.1542 per 100, AMD 7.1871 per 1,000 |
| Double tax treaty with Russia | none in force: Russia is not among the 58 treaty countries in PwC's Georgia WHT table | https://taxsummaries.pwc.com/georgia/corporate/withholding-taxes (last reviewed 02.09.2026) | SECONDARY | therefore Georgia is not affected by RU decree № 585; foreign-source income is exempt in Georgia anyway |
| Foreign tax relief | "Georgia does not tax resident individuals on their foreign-source income." | https://taxsummaries.pwc.com/georgia/individual/foreign-tax-relief-and-tax-treaties | SECONDARY | |
| International Company status (sector regime) | a Georgian enterprise providing listed services abroad (software development, IT and computer servicing, web hosting, supply of images/text/information, certain maritime services), income solely from those activities; 5% CIT on distributions; "Salary from employment in the company is subject to 5% WHT" (PIT) | https://taxsummaries.pwc.com/georgia/corporate/tax-credits-and-incentives (last reviewed 02.09.2026) | SECONDARY | NOTE ONLY, not P3 (after the 25.11.2026 check): it depends on the employer, not on the person |
| Residence (PwC) | resident if "actually located in Georgia for 183 days or more" in a continuous 12-month period ending in the tax year | https://taxsummaries.pwc.com/georgia/individual/residence | SECONDARY | consistent with Tax Code art. 34 |
| Employer social contributions | none besides the funded pension 2% (no social tax) | https://taxsummaries.pwc.com/georgia/individual/other-taxes (only pension listed under social security) | SECONDARY | |
| Universal child benefit | none known; child support exists only within means-tested targeted social assistance | — | UNVERIFIED (would be confirmed on ssa.gov.ge / moh.gov.ge) | P2 benefits = 0 |
| Healthcare / state pension financing | Universal Healthcare Programme and the flat state old-age pension are financed from the state budget (general taxes), no earmarked contribution | — | UNVERIFIED (from general knowledge; not opened) | |

## Method notes and assumptions
- Tbilisi: no local income tax in Georgia; PIT 20% flat on gross employment income, no allowances.
- Main case = the relocant (Russian citizen, work/temporary residence, no permanent residence permit) → outside the
  funded pension scheme (law applies to citizens and permanent-residence holders). A variant for a pension participant
  is shown: employee 2% + employer 2% go to the person's own account (non-tax, shown separately); the employee's 2%
  is exempt from PIT (art. 82(1)(b³)), so PIT = 19.6% of gross; VAT is computed on cash after the 2% pension (as for KZ/AM). The state also adds 2%/1% up to GEL 60,000 (840 GEL
  at these incomes) — a transfer into the person's account, not counted.
- Employer cost = gross (no employer social tax). For a participant the employer's 2% pension is an extra non-tax cost.
- P2: no joint filing, no child allowance in PIT for this family, no universal child benefit → identical to P1 100k.
- P3: none — Georgia has no tax regime for newly arrived foreigners (P3 profiles = "none"). Note only, not P3: an
  employee of an International Company (IT/maritime services abroad) pays 5% PIT; this depends on the employer's status,
  not on the person. Other status for individuals: High Net Worth Individual residency (art. 34(6)) — gives residency,
  no salary tax relief.
- P4: individual entrepreneur with small business status: 1% of gross income up to GEL 500,000 (USD 100k = GEL 259,260).
  Foreigners can register as IE (Andersen). The activity must not be on the excluded list (consulting, legal, audit,
  medical, architecture…): we assume software development/design. No VAT on B2B services exported to foreign clients
  (place of supply) and they don't count toward the GEL 100,000 VAT threshold. No mandatory social contributions.
- VAT basket: rent 0 (private landlords, assumption), food 18% (no reduced rate), other 18%, exempt 0.
  Effective VAT on net = 0.55 × 18/118 = 8.390%.

## Results (GE model output)

### P1 / P2 (GEL; USD in brackets); P3: none

| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k |
|---|---|---|---|---|---|
| Gross | 129,630 (50,000) | 259,260 (100,000) | 518,520 (200,000) | 1,037,040 (400,000) | 259,260 (100,000) |
| Employer contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Total employer cost | 129,630 (50,000) | 259,260 (100,000) | 518,520 (200,000) | 1,037,040 (400,000) | 259,260 (100,000) |
| Employee contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Income tax (national) | 25,926 (10,000) | 51,852 (20,000) | 103,704 (40,000) | 207,408 (80,000) | 51,852 (20,000) |
| Local tax | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Child benefits | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Net take-home | 103,704 (40,000) | 207,408 (80,000) | 414,816 (160,000) | 829,632 (320,000) | 207,408 (80,000) |
| VAT on spending | 8,701 (3,356) | 17,401 (6,712) | 34,802 (13,424) | 69,605 (26,847) | 17,401 (6,712) |
| Total to the state | 34,627 (13,356) | 69,253 (26,712) | 138,506 (53,424) | 277,013 (106,847) | 69,253 (26,712) |
| Net after VAT | 95,003 (36,644) | 190,007 (73,288) | 380,014 (146,576) | 760,027 (293,153) | 190,007 (73,288) |
| Non-tax: employee pension 2% | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Non-tax: employer pension 2% | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| State share of employer cost | 26.7% | 26.7% | 26.7% | 26.7% | 26.7% |
| Share of gross kept after tax | 80.0% | 80.0% | 80.0% | 80.0% | 80.0% |

### Variant: pension participant (citizen or permanent resident)

| item | P1_50k_pension_participant | P1_100k_pension_participant | P1_200k_pension_participant | P1_400k_pension_participant |
|---|---|---|---|---|
| Gross | 129,630 (50,000) | 259,260 (100,000) | 518,520 (200,000) | 1,037,040 (400,000) |
| Employer contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Total employer cost | 129,630 (50,000) | 259,260 (100,000) | 518,520 (200,000) | 1,037,040 (400,000) |
| Employee contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Income tax (national) | 25,407 (9,800) | 50,815 (19,600) | 101,630 (39,200) | 203,260 (78,400) |
| Local tax | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Child benefits | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Net take-home | 104,223 (40,200) | 208,445 (80,400) | 416,890 (160,800) | 833,780 (321,600) |
| VAT on spending | 8,527 (3,289) | 17,053 (6,578) | 34,106 (13,155) | 68,213 (26,311) |
| Total to the state | 33,934 (13,089) | 67,868 (26,178) | 135,736 (52,355) | 271,472 (104,711) |
| Net after VAT | 93,103 (35,911) | 186,207 (71,822) | 372,413 (143,645) | 744,827 (287,289) |
| Non-tax: employee pension 2% | 2,593 (1,000) | 5,185 (2,000) | 10,370 (4,000) | 20,741 (8,000) |
| Non-tax: employer pension 2% | 2,593 (1,000) | 5,185 (2,000) | 10,370 (4,000) | 20,741 (8,000) |
| State share of employer cost | 26.2% | 26.2% | 26.2% | 26.2% |
| Share of gross kept after tax | 80.4% | 80.4% | 80.4% | 80.4% |

Pension participant: state top-up to the account (not a tax, not counted): 50k 840 GEL, 100k 840 GEL, 200k 840 GEL, 400k 840 GEL

### P4 freelancer, IE with small business status (GEL; USD)

| item | value |
|---|---|
| Revenue | 259,260 (100,000) |
| Costs 10% | 25,926 (10,000) |
| Small business tax 1% | 2,593 (1,000) |
| Social contributions | 0 (0) |
| Net | 230,741 (89,000) |
| VAT on spending | 19,359 (7,467) |
| Total to the state | 21,951 (8,467) |
| State share of (revenue − costs) | 9.4% |

### Comp Check anchors (income tax / gross)

| gross USD | standard (relocant, no pension) | pension participant (PIT only; +2% non-tax pension) | note: International Company employee 5% (employer status, not P3) |
|---|---|---|---|
| 50,000 | 20.0% | 19.6% | 5.0% |
| 100,000 | 20.0% | 19.6% | 5.0% |
| 150,000 | 20.0% | 19.6% | 5.0% |
| 200,000 | 20.0% | 19.6% | 5.0% |
| 300,000 | 20.0% | 19.6% | 5.0% |
| 500,000 | 20.0% | 19.6% | 5.0% |
| 1,000,000 | 20.0% | 19.6% | 5.0% |

P3: none (no regime for newly arrived foreigners; International Company 5% shown only as a note).

## Relocation notes
- Residency: 183+ days in Georgia in any continuous 12-month period ending in the tax year (Tax Code art. 34(2)),
  https://matsne.gov.ge/en/document/view/1043717 — VERIFIED. High Net Worth Individual residency by decision of the
  Minister of Finance (art. 34(6)).
- Territorial: foreign-source income of a resident individual is exempt (art. 82(1)(u)) — VERIFIED. Salary for work
  physically performed in Georgia is Georgian-source even if the employer is foreign (Andersen: services are
  Georgian-source "when performed within Georgian territory") — so a remote employee of a foreign company living in
  Georgia owes 20% on that salary in principle; the source article (art. 104) was not read → UNVERIFIED detail.
  Exception: work in Georgia ≤30 days for a non-resident employer is exempt (art. 82(1)(y)) — VERIFIED.
- Treaty with Russia: none in force (Russia absent from PwC's list of 58 treaty partners) — SECONDARY. Not affected
  by Russia's decree № 585.
- Healthcare and state pension: financed from the general budget (UNVERIFIED); the funded pension 2%+2%+state is a
  personal savings account, not a tax.

## Cross-check
- No official Georgian salary calculator opened. Method cross-checked with the Eurofast Payroll Guide 2025 example
  (GEL 2,000 gross → pension 40 → PIT base 1,960 → PIT 392 → net 1,568): our formula gives exactly the same (asserted
  in the GE model). P1 at USD 100k: PIT = 20% × 259,260 = GEL 51,852 (USD 20,000); difference 0.
- Comp Check (compcheck_rates.json, key "tbilisi") has 20.0% at every anchor = our standard figure (difference 0).
  Regime: none. Optional note in the calculator: International Company employee 5.0% (employer status); pension
  participant 19.6% PIT + 2% non-tax pension.

## Open questions / unverified
- Universal child benefit: assumed none (means-tested TSA only) — not opened.
- Residential rent VAT: assumed 0 — remaining VAT exemption articles of the Tax Code not read.
- Small business excluded activities: official annex of Resolution № 415 behind paywall; Andersen list used.
- Items marked UNVERIFIED above could not be checked online.

## Corrections after independent check (25.11.2026)
| what | before | after | source |
|---|---|---|---|
| P3 | International Company employee 5% PIT computed as P3 (state share 13.0%) | P3 = "none" (no regime for newly arrived foreigners); International Company 5% kept only as a note; Comp Check regime = null, the 5% rates moved to `note_international_company_employee_5pct` | brief.md (P3 definition: "If none, say none"); https://taxsummaries.pwc.com/georgia/corporate/tax-credits-and-incentives (IC regime depends on the employer) |
| Funded-pension scope note | "foreign citizens having permanent residence permits" | wording of the consolidated law: aliens permanently residing in Georgia, except tax non-residents | https://matsne.gov.ge/en/document/view/4280127 |
| Pension-participant variant (not a main profile) | VAT on net before the 2% employee pension; total to state at 100k 26,345 | VAT on cash after the pension (method as KZ/AM); total 26,178 | own rerun of the GE model |
| P1, P2, P4, Comp Check standard | unchanged | unchanged (P1/P2 100k state share 26.7%; 20.0% at 100k) | — |
