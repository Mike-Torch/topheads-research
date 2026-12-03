# AE — United Arab Emirates (Dubai), tax year 2026

Currency: AED (UAE dirham). FX: 3.6725 AED per 1 USD, Central Bank of the UAE table "Last updated: Tuesday 24 November 2026 06:05:15 PM" (https://centralbank.ae/umbraco/Surface/Exchange/GetExchangeRateAllCurrency?lang=en and the dated query ...GetExchangeRateAllCurrencyDate?dateTime=2026-11-24, both opened with curl; the web page itself showed no rows). VERIFIED. The dirham is pegged to the USD at this rate.

## Parameter table
| Parameter | Value | Source URL | Status | Note |
|---|---|---|---|---|
| Personal income tax (employees) | none (no federal or emirate-level PIT) | https://taxsummaries.pwc.com/united-arab-emirates/individual/taxes-on-personal-income | SECONDARY | PwC last reviewed 09.09.2026 |
| Social security, non-GCC expats | not subject to social security in the UAE (employer 0%, employee 0%) | https://taxsummaries.pwc.com/united-arab-emirates/individual/other-taxes | SECONDARY | UAE nationals: 20% (employee 5%, employer 12.5%, govt 2.5%); not used — profiles are Russian citizens |
| Unemployment insurance (ILOE) | employee pays AED 5/month if basic salary ≤ AED 16,000, AED 10/month above; from 01.01.2023, Emirati and foreign workers | https://taxsummaries.pwc.com/united-arab-emirates/individual/other-taxes | SECONDARY | classified as non-tax mandatory insurance premium (see notes) |
| Dubai housing fee | 5% of annual rental value of residential property, paid by tenants | https://taxsummaries.pwc.com/united-arab-emirates/individual/other-taxes | SECONDARY | municipal levy on rent; not counted in totals per methodology (property levies described in words) |
| Individual running a business: corporate tax | 9% UAE CT applies to a natural person's business if business turnover > AED 1 million; wages, personal investment and real-estate income do not count | https://taxsummaries.pwc.com/united-arab-emirates/individual/taxes-on-personal-income | SECONDARY | confirm in Cabinet Decision 49/2023 |
| Corporate tax on natural persons in business (Cabinet Decision No. 49 of 2023) | individuals are subject to CT and registration "only if their combined turnover exceeds AED1 million in a calendar year"; personal income from employment, investments and real estate not subject to CT | https://mof.gov.ae/en/news/ministry-of-finance-announces-issuance-of-uae-cabinet-decision-on-treatment-of-natural-persons-undertaking-a-business-or-business-activity/ | VERIFIED | MoF announcement 17.05.2023; CT rate 9% above AED 375,000 of taxable income (rate not needed: P4 below threshold) |
| VAT standard rate | 5% since 01.01.2018 | https://mof.gov.ae/en/public-finance/tax/vat/ | VERIFIED | |
| VAT: residential property | "supplies of residential properties are generally exempt from VAT" | https://mof.gov.ae/en/public-finance/tax/vat/ | VERIFIED | rent bucket → 0 |
| VAT: zero-rated | exports of goods and services outside the GCC; essential/designated education; essential/designated healthcare | https://mof.gov.ae/en/public-finance/tax/vat/ | VERIFIED | food is not in the zero-rated list → standard 5% for the food bucket (no reduced rate) |
| VAT registration thresholds | mandatory AED 375,000 of taxable supplies and imports (previous 12 months or next 30 days); voluntary AED 187,500 | https://tax.gov.ae/en/taxes/Vat/vat.topics/registration.for.vat.aspx | VERIFIED | P4 revenue USD 100,000 = AED 367,250 → below mandatory threshold |
| End-of-service gratuity (Federal Decree-Law No. 33 of 2021, Art. 51) | after ≥1 year of service: 21 days' basic salary per year for the first 5 years, 30 days per year beyond 5; on last basic salary only (no allowances); total capped at 2 years' wage; paid within 14 days of contract end | https://beta.government.ae/information-and-services/jobs/end-of-service-benefits-for-employees-in-the-private-sector | VERIFIED | classified NON-TAX (deferred wage paid to the employee, not to the state). Annual accrual used: 21/30 of a monthly basic salary per year = 5.833% of annual basic (calculation; page gives no daily-wage formula). Upper bound: assumes all cash salary is "basic" |
| Optional savings scheme (alternative to gratuity) | voluntary for private employers (mainland and free zones), fixed monthly contribution, supervised by MoHRE and SCA | https://beta.government.ae/information-and-services/jobs/end-of-service-benefits-for-employees-in-the-private-sector | VERIFIED | not used |
| Dubai mandatory health insurance | Dubai Health Insurance Law No. 11 of 2013: sponsors and company owners must insure their employees and dependants; essential package price "fixed between Dh550 and Dh700", designed for salaries under Dh4,000 | https://www.dha.gov.ae/en/media/news/419 | VERIFIED | classified NON-TAX (premium to a private insurer). At P1–P2 salaries the employer buys a market plan whose price is not regulated: we show the essential-package ceiling AED 700 per insured person as the legal-minimum reference; real cost higher (UNVERIFIED) |
| Dubai health insurance: who pays | employer covers the employee; if cover excludes family, the employee as sponsor must insure dependants | https://gulfnews.com/living-in-uae/health/who-is-responsible-for-providing-health-insurance-in-the-uae-1.500281916 | cross-check only (press, updated 25.09.2025) | EBP premium "typically Dh550 to Dh650" |
| Unemployment insurance (ILOE), official | mandatory for federal-government and private-sector employees from 01.01.2023; paid by the worker: basic salary ≤ AED 16,000/month → AED 5/month (AED 60/yr); above → AED 10/month (AED 120/yr); policy subject to VAT; investors/business owners managing own business exempt | https://beta.government.ae/en/information-and-services/jobs/unemployment-insurance-scheme | VERIFIED | Cabinet Resolution 97/2022, Ministerial Resolution 604/2022. Classified NON-TAX: premium to an insurance pool paying the worker up to AED 10,000/20,000 a month on job loss. P1 50k: AED 15,302/month → AED 60; others AED 120 (ex-VAT) |
| Tax residency of individuals (Cabinet Decision No. 85 of 2022, from 01.03.2023) | resident if ANY: (1) usual/primary place of residence and centre of financial and personal interests in UAE; (2) physically present ≥183 days in a consecutive 12-month period; (3) ≥90 days in 12 months AND UAE/GCC national or valid UAE residence permit AND permanent place of residence or employment/business in UAE | https://taxsummaries.pwc.com/united-arab-emirates/individual/residence | SECONDARY | PwC last reviewed 09.09.2026 |
| Russia's 2023 treaty suspension | UAE is NOT among the 38 states in Federal Law No. 598-FZ of 19.12.2023 (Cyprus is; Israel is not) | http://publication.pravo.gov.ru/document/0001202312190008 (official publication, title/date opened) ; list: https://www.consultant.ru/document/cons_doc_LAW_464788/ | VERIFIED | follows Presidential Decree No. 585 of 08.08.2023 |
| Russia–UAE tax treaty | NEW comprehensive income-tax agreement signed Abu Dhabi 17.02.2025 (official text on UAE MoF site). Art. 31: in force on the later diplomatic notification; has effect for taxes from 1 January of the year after entry into force; the 2011 investment-income agreement terminates from that date | https://mof.gov.ae/wp-content/uploads/2026/02/UAE-Russia-DTA.pdf | VERIFIED (text) | entry into force 18.07.2025 → effect from 01.01.2026: per https://uppersetup.com/en/blog/the-russia-uae-tax-treaty-from-1-january-2026-10-on (blog, cross-check only; cites Russian MinFin notice of 03.12.2025 and ratification law 189-FZ of 07.07.2025) — UNVERIFIED in an official source; would be confirmed by the MinFin notice on minfin.gov.ru |
| Freelance route (P4): GoFreelance permit (Dubai, TECOM free zones) | sectors tech, media, education, design; "AED 7,520" for the freelance package, renewable annually; optional visa AED 4,600 (1 yr) / AED 5,042 (2 yr); Establishment Card AED 2,000; valid medical insurance required for visa; VAT registration optional AED 187,500–375,000, mandatory above AED 375,000 | https://dubaiindustrialcity.ae/en/offerings/gofreelance | VERIFIED (licensing free-zone operator's own page) | fees are government/free-zone fees, not taxes; whether AED 7,520 is per year is not explicit (page: licence "renewable on an annual basis") |

## Method notes and assumptions
- Profiles are Russian citizens hired by a Dubai mainland employer (non-GCC expats). UAE nationals' GPSSA pension contributions do not apply to them.
- Layer 1–3: all zero. There is no PIT, no social security for non-GCC expats, no payroll tax (PwC). Employer statutory charges included: none exist that go to the state as a % of pay. Work-permit and visa fees paid by the employer are flat government fees, not shown.
- Layer 5 (VAT 5%): rent 30% → exempt (residential); food 15% → 5% (no reduced rate); other 40% → 5%; exempt services 15% → 0 (health/education zero-rated, financial services/insurance treated as exempt per basket). VAT share of spending = 0.55 × 5/105 = 2.619% of net.
- Layer 6 (non-tax, shown separately, NOT added to taxes):
  - ILOE unemployment insurance premium paid by the employee (AED 60/120 a year): a premium to an insurance pool that pays the worker on job loss — insurance, not a tax.
  - Dubai mandatory health insurance, paid by the employer (and by the employee as sponsor for dependants): premium to a private insurer. Shown at the DHA essential-package ceiling AED 700 per person as a legal-minimum reference; a real plan at these salaries costs more (not verified).
  - End-of-service gratuity accrual (employer): 21 days of basic salary per year of service (first 5 years) = 5.833% of annual basic; deferred wage paid to the employee, not to the state. Upper bound because we treat the whole cash salary as basic; in practice basic is often a lower share of the package.
- Dubai housing fee (5% of annual rent, paid by tenants via the utility bill) is a municipal levy on housing; per methodology it is described, not added. At the basket (30% of spending on rent) it would equal 1.5% of net (P1 100k: AED 5,509 ≈ USD 1,500).
- P2: no joint filing, no child allowances, no universal child benefit for expats → same tax as P1 100k. Means-tested benefits: none for expats. Dependants' health insurance is the sponsor's legal duty if the employer plan excludes family.
- P3: none — there is no income tax to relieve.
- P4: Dubai freelance permit (e.g. GoFreelance in a TECOM free zone: tech, media, education, design) plus a residence visa sponsored by the permit. Revenue USD 100,000 = AED 367,250: below AED 1,000,000 → the person is not subject to UAE corporate tax (Cabinet Decision 49/2023); below AED 375,000 → VAT registration not mandatory (services exported outside the GCC would be zero-rated anyway if registered). No social contributions for expat self-employed. Costs 10% = AED 36,725; licence + visa + insurance (≈AED 12,820) assumed to sit inside those costs.

## Results (AE model output)
| Profile | Gross AED | Employer contrib | Employee contrib | Income tax | Net | VAT on spending | Total to state | Employer cost | State share | Kept after tax | Non-tax mandatory |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 50k | 183,625 ($50,000) | 0 | 0 | 0 | 183,625 ($50,000) | 4,809 ($1,310) | 4,809 ($1,310) | 183,625 | 2.62% | 100.0% | 11,471 ($3,124) |
| P1 100k | 367,250 ($100,000) | 0 | 0 | 0 | 367,250 ($100,000) | 9,618 ($2,619) | 9,618 ($2,619) | 367,250 | 2.62% | 100.0% | 22,243 ($6,057) |
| P1 200k | 734,500 ($200,000) | 0 | 0 | 0 | 734,500 ($200,000) | 19,237 ($5,238) | 19,237 ($5,238) | 734,500 | 2.62% | 100.0% | 43,666 ($11,890) |
| P1 400k | 1,469,000 ($400,000) | 0 | 0 | 0 | 1,469,000 ($400,000) | 38,474 ($10,476) | 38,474 ($10,476) | 1,469,000 | 2.62% | 100.0% | 86,512 ($23,557) |
| P2 100k | 367,250 ($100,000) | 0 | 0 | 0 | 367,250 ($100,000) | 9,618 ($2,619) | 9,618 ($2,619) | 367,250 | 2.62% | 100.0% | 24,343 ($6,628) |

Non-tax breakdown (AED):
- P1 50k: {'iloe_employee': 60.0, 'health_employer_ref': 700.0, 'health_dependants_ref': 0.0, 'gratuity_accrual_employer': 10711.46} ; Dubai housing fee (info, not in totals) 2,754
- P1 100k: {'iloe_employee': 120.0, 'health_employer_ref': 700.0, 'health_dependants_ref': 0.0, 'gratuity_accrual_employer': 21422.92} ; Dubai housing fee (info, not in totals) 5,509
- P1 200k: {'iloe_employee': 120.0, 'health_employer_ref': 700.0, 'health_dependants_ref': 0.0, 'gratuity_accrual_employer': 42845.83} ; Dubai housing fee (info, not in totals) 11,018
- P1 400k: {'iloe_employee': 120.0, 'health_employer_ref': 700.0, 'health_dependants_ref': 0.0, 'gratuity_accrual_employer': 85691.67} ; Dubai housing fee (info, not in totals) 22,035
- P2 100k: {'iloe_employee': 120.0, 'health_employer_ref': 700.0, 'health_dependants_ref': 2100.0, 'gratuity_accrual_employer': 21422.92} ; Dubai housing fee (info, not in totals) 5,509

P4 freelancer: {'revenue_aed': 367250.0, 'costs_aed': 36725.0, 'profit_aed': 330525.0, 'ct_aed': 0.0, 'vat_registration_required': False, 'social_aed': 0.0, 'net_aed': 330525.0, 'vat_aed': 8656.61, 'total_to_state_aed': 8656.61, 'non_tax_total_aed': 12820.0, 'fees_aed': 12120.0, 'state_share_of_revenue': 0.023571428571428566, 'net_after_vat_aed': 321868.39}
P4 in USD: net 90,000, VAT 2,357, non-tax 3,491, state share of revenue 2.36%
VAT share of net spending: 2.619 %

P3: none (no personal income tax in the UAE; source PwC, last reviewed 09.09.2026).

### P4 freelancer, USD 100,000 revenue
| Item | AED | USD |
|---|---|---|
| Revenue | 367,250 | 100,000 |
| Costs (10%) | 36,725 | 10,000 |
| Profit | 330,525 | 90,000 |
| Corporate tax (natural person, turnover < AED 1m) | 0 | 0 |
| Output VAT (not registered, < AED 375,000) | 0 | 0 |
| Social contributions | 0 | 0 |
| Net | 330,525 | 90,000 |
| VAT on spending net | 8,657 | 2,357 |
| Total to state | 8,657 | 2,357 (2.36% of revenue) |
| Non-tax (permit 7,520 + visa 4,600 + health 700, inside costs) | 12,820 | 3,491 |

Sensitivity: at revenue just above AED 375,000 (USD 102,110) VAT registration becomes mandatory; exports of services to clients outside the GCC are zero-rated, so mostly-foreign clients would bear little output VAT. Above AED 1m (USD 272,294) turnover the person must register for corporate tax (9% on taxable income above AED 375,000; rate from MoF CT pages, not opened → UNVERIFIED).

## Comp Check anchors (employee-side effective rate, single filer)
| Gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1,000k |
|---|---|---|---|---|---|---|---|
| Standard | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |
| Regime | none | | | | | | |
Matches compcheck_rates.json (AE = 0 at all anchors). ILOE premium (AED 120) is classed as non-tax and is excluded.

## Relocation notes
- Tax residency: Cabinet Decision 85/2022 — resident if centre of interests in UAE, or ≥183 days in 12 months, or ≥90 days with a residence permit plus home or job in UAE (PwC residence page, reviewed 09.09.2026). Matters mainly for treaty access and residency certificates; there is no PIT either way.
- Worldwide vs territorial: no personal income tax at all, so neither UAE nor foreign employment income, nor foreign investment income, is taxed in the UAE. A natural person's business income counts toward the AED 1m corporate-tax turnover test (wages, personal investment and real-estate income excluded).
- Treaty with Russia: a new comprehensive DTA signed 17.02.2025 (text on UAE MoF site) replaces the 2011 investment-income agreement; per a secondary source it entered into force 18.07.2025 and applies from 01.01.2026. The UAE is NOT on Russia's 2023 suspension list (Federal Law 598-FZ of 19.12.2023). Note: Russia taxes its own tax residents on worldwide income; a person who stays a Russian tax resident is not helped by the UAE having no PIT.
- Healthcare and pension: not financed through taxes for expats. Healthcare in Dubai through mandatory private insurance (employer for the employee, sponsor for dependants). No state pension for non-GCC expats; instead the employer's end-of-service gratuity (or the optional savings scheme).

## Cross-check
No tax-authority salary calculator exists because there is no PIT. Cross-checked the zero employee-side rate against PwC Worldwide Tax Summaries (no PIT; non-GCC expats not subject to social security) and against Comp Check (0%): difference 0.

## Open questions / unverified
- Market price of employer health insurance for salaried expats (only the AED 550–700 essential-package price is official).
- Gratuity daily-wage formula and the basic-salary share of a typical package.
- Official confirmation (minfin.gov.ru) of the 2025 treaty's entry into force (18.07.2025) and effect from 01.01.2026.
- Whether the GoFreelance AED 7,520 fee recurs every year; other freelance routes (Dubai DET permits, other free zones) not compared.
- Corporate tax rate structure for natural persons above AED 1m (not needed at USD 100k).
