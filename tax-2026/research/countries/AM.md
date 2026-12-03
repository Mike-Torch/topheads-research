# Armenia (AM) — tax burden 2026

- Country: Republic of Armenia
- City of calculation: Yerevan (no local income tax)
- Currency: AMD
- FX: 360.47 AMD per 1 USD — Central Bank of Armenia rate for 24.11.2026 (CBA web service api.cba.am/exchangerates.asmx, ExchangeRatesByDate 2026-11-24, fetched with curl) — VERIFIED

## Parameter table

| parameter | value | source URL | status | note |
|---|---|---|---|---|
| Personal income tax, employment | 20% flat on gross (Tax Code art. 150 p.1: «2023 թվականի հունվարի 1-ից 20 տոկոս»); no deduction for the funded-pension payment (SRC worked example: salary 550,000 → PIT 110,000) | https://www.arlis.am/DocumentView.aspx?DocID=143894 ; SRC leaflet (see health premium row) ; https://taxsummaries.pwc.com/armenia/individual/taxes-on-personal-income | VERIFIED | arlis edition opened carries amendments to mid-2020; PwC 2026 agrees no later change |
| Scope | "Residents are liable for tax on their worldwide income." "Non-residents are liable for tax only on their Armenian-source income." | https://taxsummaries.pwc.com/armenia/individual/taxes-on-personal-income | SECONDARY | worldwide, not territorial |
| Funded pension ("social payment"): who | mandatory "for both Armenian and foreign citizens" born on or after 1 Jan 1974; employees, notaries and individual entrepreneurs (from 1 July 2018) | https://taxsummaries.pwc.com/armenia/individual/other-taxes (last reviewed 30.06.2026) | SECONDARY | relocant assumed born after 1974 → covered |
| Funded pension: rates (from 1 Jan 2023) | 5% of monthly gross salary if ≤ AMD 500,000; above: 10% of monthly gross (capped at the maximum base) minus AMD 25,000; maximum base 15 × minimum monthly salary (75,000) = AMD 1,125,000 → max AMD 87,500/month | https://www.arlis.am/en/acts/216323 (Law on Funded Pensions art. 6 p.2(1), p.6) | VERIFIED (formula); minimum wage 75,000 SECONDARY (wageindicator) | own account → NON-TAX mandatory payment; PIT on gross (verified) |
| Stamp duty (employee, monthly) | from December 2025: AMD 1,000 if monthly gross ≤ AMD 1,000,000; AMD 15,000 if > AMD 1,000,000. IE: AMD 12,000/yr if base ≤ 12m, AMD 120,000/yr above | https://www.arlis.am/en/acts/229557 (law on compensation to servicemen, art. 12, as amended by HO-477-N of 17.12.2025) | VERIFIED | compulsory, unrequited → employee contribution (tax) |
| VAT | standard 20% (Tax Code art. 63 p.1) | https://www.arlis.am/DocumentView.aspx?DocID=143894 | VERIFIED | no reduced food rate in art. 63–64 |
| Universal health insurance premium (from Dec 2025) | Law HO-459-N of 17.12.2025: employees with salary at one employer ≥ AMD 200,001: AMD 4,800/month (≤ 500,000) or AMD 10,800/month (≥ 500,001) for Dec 2025 and 2026; ≤ 200,000 from 2027. Calculated and withheld by the employer from the salary and transferred to the state budget. IE/notaries with prior-year turnover ≥ AMD 2.4m: AMD 129,600/yr | https://src.am/storage/File_Link_Uploade/%D4%BB%D6%80%D5%A1%D5%A6%D5%A5%D5%AF%D5%B4%D5%A1%D5%B6%20%D5%A9%D5%A5%D6%80%D5%A9%D5%AB%D5%AF_694cddf322847.docx (SRC information leaflet) ; https://www.ey.com/en_am/technical/tax-and-law-alerts/implementation-of-the-universal-health-insurance-system | VERIFIED (SRC) | WHO PAYS: the employee (withheld by the employer as tax agent). CLASS: employee social contribution (tax) — compulsory, flat, collected by the SRC into the state budget, finances the state health package; not a premium to a private insurer, so not layer 6. Foreign employees covered only with a right of residence (https://armenian-lawyer.com/immigration/mandatory-health-insurance-in-armenia-from-2026-expected-impact-on-salaried-employees/, secondary) — the locally hired relocant is assumed to hold a residence permit |
| Personal allowances | none listed (deductions page lists only exempt benefit types) | https://taxsummaries.pwc.com/armenia/individual/deductions (30.06.2026) | SECONDARY | |
| FX AMD/USD | 360.47 (CBA, 24.11.2026); cross-check via CBR 82.1488 RUB/USD ÷ 0.227969 RUB/AMD = 360.35 | https://api.cba.am/exchangerates.asmx (SOAP ExchangeRatesByDate, date 2026-11-24) ; https://www.cbr.ru/scripts/XML_daily.asp?date_req=24/11/2026 | VERIFIED | EUR 394.39, RUB 4.399 |
| Turnover tax (simplified regime) | eligibility: income of the previous year not above AMD 115 million; replaces CIT and VAT; rates: trading 10% (9.5% deduction of purchases, min 1%), production 7%, rental/interest/royalties 10%, high-tech activities on the government list 1.0%, public food 12%, other catering 20%, "Income on other type of activities": 10% | https://taxsummaries.pwc.com/armenia/corporate/other-taxes (last reviewed 30.06.2026) | SECONDARY | P4 (services) = 10%; 1% only for government-listed high-tech activities (conditions UNVERIFIED) |
| Micro-entrepreneurship | exempt from main taxes unless annual turnover exceeds AMD 24 million | https://taxsummaries.pwc.com/armenia/corporate/taxes-on-corporate-income | SECONDARY | USD 100k = AMD 36m > 24m → not available for P4 |
| VAT exemptions | "most financial and education services are VAT-exempt" | https://taxsummaries.pwc.com/armenia/corporate/other-taxes | SECONDARY | residential lease, medical not mentioned → rent bucket 0 assumed (private landlords pay 10% tax on rent income, not VAT) — UNVERIFIED |
| Significant developments | "There have been no significant corporate tax developments in Armenia during the past year." | https://taxsummaries.pwc.com/armenia/corporate/significant-developments (30.06.2026) | SECONDARY | |
| Tax residence | resident if physically present 183+ days in the calendar year, OR centre of vital interests in Armenia, OR in the civil service of Armenia | https://taxsummaries.pwc.com/armenia/individual/residence (30.06.2026) | SECONDARY | a relocant with family and work in Armenia can be resident before 183 days |
| Foreign tax relief | "Tax residents are allowed to credit foreign taxes paid on income received abroad against their Armenian tax liabilities", limited to the Armenian tax on that income | https://taxsummaries.pwc.com/armenia/individual/foreign-tax-relief-and-tax-treaties | SECONDARY | |
| Double tax treaty with Russia | in force (Russia is in Armenia's treaty table: dividends 5/10%, interest 10%, royalties 0%); Armenia is NOT on the list of RU decree № 585 | https://taxsummaries.pwc.com/armenia/corporate/withholding-taxes (30.06.2026); RU_treaty_suspension.md | SECONDARY (treaty) / VERIFIED (not on decree list) | Georgia also in the table |
| Incentives touching salaries (2025–2031 IT/high-tech package) | "Certified researchers benefit from a reduced PIT rate of 10%"; "Employers can recover 60% of wage income tax for new hires and labour migrants" (employer benefit); high-tech turnover tax 1% requires High-Tech Registry and >90% of revenue from high-tech operations | https://taxsummaries.pwc.com/armenia/corporate/tax-credits-and-incentives (30.06.2026) | SECONDARY | no regime that lowers the relocant employee's own tax → P3 = none; the 60% refund goes to the employer (conditions/caps UNVERIFIED) |
| Universal child benefit / child tax allowance | none known for children aged 6 and 10 | — | UNVERIFIED (would be confirmed on mlsa.am) | P2 benefits = 0 |
| Employer social contributions | none (PwC lists none; the funded pension is paid from the employee's salary) | https://taxsummaries.pwc.com/armenia/individual/other-taxes | SECONDARY | |

## Method notes and assumptions
- Source quality: after the independent check (25.11.2026) PIT, VAT, funded pension, stamp duty and the health premium
  rest on official texts (arlis.am, SRC); turnover tax and residence/treaty lines remain PwC (SECONDARY).
- Yerevan: no local income tax. PIT 20% flat on gross employment income, no allowances.
- PIT base = gross (the funded-pension payment does not reduce the base — VERIFIED, SRC example).
- Employee "contributions" layer = stamp duty AMD 15,000/month (monthly gross > AMD 1m at every profile) + universal
  health insurance premium AMD 10,800/month (salary > AMD 500,000) = AMD 309,600/yr; both compulsory payments to the
  state, treated as tax.
- Funded pension (social payment): mandatory for Armenian and foreign citizens born after 1974; at these salaries the
  payment hits the cap of AMD 87,500/month (10% × 1,125,000 − 25,000) = AMD 1,050,000/yr. It goes to the person's own
  pension account → non-tax mandatory payment, shown separately (net take-home is before it; "cash after pension"
  shown too). VAT is computed on net take-home, as for all countries.
- No employer social contributions.
- P2: no joint filing, no child allowance, no universal child benefit known for children 6 and 10 → same as P1 100k.
- P3: none. Related measures (not computed): certified researchers 10% PIT; employers in the IT/high-tech package
  (2025–2031) recover 60% of wage income tax for new hires and labour migrants — an employer benefit whose caps and
  conditions were not verified.
- P4: individual entrepreneur on turnover tax, 10% ("other type of activities"); turnover tax replaces PIT and VAT;
  limit AMD 115m (USD 100k = AMD 36.0m). Micro-business (≤ AMD 24m) not possible. Alternative 1% for High-Tech
  Registry members with >90% high-tech revenue. Funded pension for IE shown as non-tax at the cap. Foreigners' right to
  register an IE: UNVERIFIED (widely used by relocants, but not opened). IE stamp fee AMD 120,000/yr and
  IE health premium AMD 129,600/yr (steady state: payable when the previous year's turnover ≥ AMD 2.4m) are counted as
  contributions (tax).
- VAT basket: rent 0 (assumption), food 20% (no reduced rate known), other 20%, exempt 0.
  Effective VAT on net = 0.55 × 20/120 = 9.167%.

## Results (AM model output)

### P1 / P2 (AMD; USD in brackets)

| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k |
|---|---|---|---|---|---|
| Gross | 18,023,500 (50,000) | 36,047,000 (100,000) | 72,094,000 (200,000) | 144,188,000 (400,000) | 36,047,000 (100,000) |
| Employer contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Total employer cost | 18,023,500 (50,000) | 36,047,000 (100,000) | 72,094,000 (200,000) | 144,188,000 (400,000) | 36,047,000 (100,000) |
| Employee contributions (stamp duty + health premium) | 309,600 (859) | 309,600 (859) | 309,600 (859) | 309,600 (859) | 309,600 (859) |
|   of which health insurance premium | 129,600 (360) | 129,600 (360) | 129,600 (360) | 129,600 (360) | 129,600 (360) |
| Income tax (national) | 3,604,700 (10,000) | 7,209,400 (20,000) | 14,418,800 (40,000) | 28,837,600 (80,000) | 7,209,400 (20,000) |
| Local tax | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Child benefits | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Net take-home | 14,109,200 (39,141) | 28,528,000 (79,141) | 57,365,600 (159,141) | 115,040,800 (319,141) | 28,528,000 (79,141) |
| VAT on spending | 1,293,343 (3,588) | 2,615,067 (7,255) | 5,258,513 (14,588) | 10,545,407 (29,255) | 2,615,067 (7,255) |
| Total to the state | 5,207,643 (14,447) | 10,134,067 (28,113) | 19,986,913 (55,447) | 39,692,607 (110,113) | 10,134,067 (28,113) |
| Net after VAT | 12,815,857 (35,553) | 25,912,933 (71,887) | 52,107,087 (144,553) | 104,495,393 (289,887) | 25,912,933 (71,887) |
| Non-tax: funded pension (employee) | 1,050,000 (2,913) | 1,050,000 (2,913) | 1,050,000 (2,913) | 1,050,000 (2,913) | 1,050,000 (2,913) |
| Cash after pension | 13,059,200 (36,228) | 27,478,000 (76,228) | 56,315,600 (156,228) | 113,990,800 (316,228) | 27,478,000 (76,228) |
| State share of employer cost | 28.9% | 28.1% | 27.7% | 27.5% | 28.1% |
| Share of gross kept after tax | 78.3% | 79.1% | 79.6% | 79.8% | 79.1% |

### P4 freelancer, IE on turnover tax (AMD; USD)

| item | other services 10% (main) | High-Tech Registry 1% (alternative) |
|---|---|---|
| Revenue | 36,047,000 (100,000) | 36,047,000 (100,000) |
| Costs 10% | 3,604,700 (10,000) | 3,604,700 (10,000) |
| Turnover tax | 3,604,700 (10,000) | 360,470 (1,000) |
| IE stamp fee + health premium | 249,600 (692) | 249,600 (692) |
| Net | 28,588,000 (79,308) | 31,832,230 (88,308) |
| VAT on spending | 2,620,567 (7,270) | 2,917,954 (8,095) |
| Total to the state | 6,474,867 (17,962) | 3,528,024 (9,787) |
| Non-tax: IE funded pension (at cap) | 1,050,000 (2,913) | 1,050,000 (2,913) |
| State share of (revenue − costs) | 20.0% | 10.9% |
| Within turnover-tax limit (AMD 115m)? | True | True |
| Micro-business possible (≤ AMD 24m)? | False | False |

### Comp Check anchors (employee side / gross)

| gross USD | PIT + stamp duty + health premium (standard) | PIT only | incl. funded pension (non-tax) |
|---|---|---|---|
| 50,000 | 21.72% | 20.00% | 27.54% |
| 100,000 | 20.86% | 20.00% | 23.77% |
| 150,000 | 20.57% | 20.00% | 22.51% |
| 200,000 | 20.43% | 20.00% | 21.89% |
| 300,000 | 20.29% | 20.00% | 21.26% |
| 500,000 | 20.17% | 20.00% | 20.75% |
| 1,000,000 | 20.09% | 20.00% | 20.38% |

P3: none (see method notes).

## Comp Check anchors
Standard = (PIT + stamp duty + health premium) / gross: 21.72% (50k), 20.86% (100k), 20.57% (150k), 20.43% (200k),
20.29% (300k), 20.17% (500k), 20.09% (1m). Comp Check today ("yerevan"): 20.0% flat — understates by 1.7 pp at 50k,
0.9 pp at 100k. If the calculator wants the employee's total deductions, add the funded pension (non-tax): 27.5% at
50k, 23.8% at 100k (table above). Regime: none.

## Relocation notes
- Residency: 183+ days in the calendar year, or centre of vital interests in Armenia, or Armenian civil service
  (PwC, SECONDARY).
- Worldwide taxation: "Residents are liable for tax on their worldwide income" — so salary from a foreign employer
  while living in Armenia is taxable at 20% (credit for foreign tax up to the Armenian tax) (PwC, SECONDARY).
  How it is declared (annual return) — UNVERIFIED.
- Treaty with Russia: in force (PwC treaty table); Armenia is not on Russia's decree № 585 list.
- Healthcare: universal health insurance premium from Dec 2025 (AMD 4,800/10,800 a month, counted as a tax); state pension (solidarity) financed from the budget, plus the
  funded pension for those born after 1974 — financing statements UNVERIFIED.

## Cross-check
- No official calculator opened. Cross-check of the PIT rate: PwC quick chart "Armenia 20". P1 at USD 100k:
  PIT = 20% × 36,047,000 = AMD 7,209,400 (USD 20,000); stamp duty 180,000; health premium 129,600; pension 1,050,000 (non-tax).
- FX cross-check: CBR-implied 360.35 vs CBA 360.47 (−0.03%).

## Open questions / unverified
- Still open: turnover-tax rate for services in the current Tax Code edition (2020 edition: 5%; PwC 2026: 10%); IE
  registration by foreigners; child benefits; minimum wage 75,000 on the official law.

## Corrections after independent check (25.11.2026)
| what | before | after | source |
|---|---|---|---|
| Universal health insurance premium (employee) | missing | AMD 10,800/month = 129,600/yr (USD 360) at every profile; paid by the employee (withheld by the employer), to the state budget → employee social contribution (tax) | https://src.am/storage/File_Link_Uploade/%D4%BB%D6%80%D5%A1%D5%A6%D5%A5%D5%AF%D5%B4%D5%A1%D5%B6%20%D5%A9%D5%A5%D6%80%D5%A9%D5%AB%D5%AF_694cddf322847.docx |
| P1 100k / P2 100k | total to state 27,787; state share 27.8% | 28,113; 28.1% | own rerun of the AM model |
| P1 200k | 55,120; 27.6% | 55,447; 27.7% | own rerun |
| Comp Check standard | 21.00 / 20.50 / 20.25% (50k/100k/200k) | 21.72 / 20.86 / 20.43% | own rerun |
| P4 IE | turnover tax only; total 17,333 | + IE stamp fee 120,000 + IE health premium 129,600 (USD 692); total 17,962 | https://www.arlis.am/en/acts/229557 ; SRC leaflet |
| Status: PIT 20% on gross, VAT 20%, funded-pension formula, stamp duty | SECONDARY / UNVERIFIED | VERIFIED | https://www.arlis.am/DocumentView.aspx?DocID=143894 ; https://www.arlis.am/en/acts/216323 ; https://www.arlis.am/en/acts/229557 |
