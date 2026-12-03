# United Kingdom (GB) — London, England — tax year 2026/27

Currency: GBP. FX: 1 GBP = 1.3025 USD (Bank of England spot rate XUDLUSS, 23 Nov 2026 — the latest published day; 24 Nov not yet in the BoE database on 25 Nov) → 0.767754 GBP per USD.
FX source: https://www.bankofengland.co.uk/boeapps/database/_iadb-fromshowcolumns.asp?csv.x=yes&Datefrom=17/Nov/2026&Dateto=25/Nov/2026&SeriesCodes=XUDLUSS&CSVF=TN&UsingCodes=Y&VPD=Y&VFD=N (VERIFIED)

## Parameter table
| parameter | value | source URL | status | note |
|---|---|---|---|---|
| Personal allowance 2026/27 | £12,570 | https://www.gov.uk/government/publications/rates-and-allowances-income-tax/income-tax-rates-and-allowances-current-and-past | VERIFIED | |
| PA taper | PA reduced £1 per £2 of adjusted net income above £100,000, to zero (zero at £125,140) | same | VERIFIED | |
| Basic rate 20% | taxable income £0–37,700 | same | VERIFIED | England/Wales/NI |
| Higher rate 40% | taxable £37,701–125,140 | same | VERIFIED | |
| Additional rate 45% | taxable over £125,140 | same | VERIFIED | |
| Employee Class 1 NIC (cat. A) | 0% below PT £12,570; 8% PT–UEL (£12,570–50,270); 2% above UEL £50,270 | https://www.gov.uk/guidance/rates-and-thresholds-for-employers-2026-to-2027 | VERIFIED | annualised thresholds (PT £242/wk, UEL £967/wk) |
| Employer Class 1 NIC (secondary) | 15% above Secondary Threshold £5,000/yr (£96/wk), no upper cap | same | VERIFIED | rate 15% and ST £5,000 since 6 Apr 2025 (was 13.8% / £9,100) — VERIFIED at https://gov.uk/government/publications/changes-to-the-class-1-national-insurance-contributions-secondary-threshold-the-secondary-class-1-national-insurance-contributions-rate-and-the-empl |
| Employment Allowance | £10,500 per employer per year | same | VERIFIED | NOT applied: per-employer relief, not per-employee; we model a large employer |
| Apprenticeship Levy | 0.5% of annual pay bill, allowance £15,000 (i.e. only pay bills > £3m) | same | VERIFIED | INCLUDED: we model a large employer (as for Ontario EHT in CA.md), so the levy adds 0.5% of each salary at the margin; a small employer would pay 0 (and could claim the Employment Allowance) |
| Child Benefit 2026/27 | £27.05/wk eldest child; £17.90/wk each other child → 2 children £44.95/wk = £2,337.40/yr (52 wks) | https://www.gov.uk/child-benefit/what-youll-get ; https://data.parliament.uk/DepositedPapers/Files/DEP2025-0883/HMRC_administered_benefit_rates_for_26-27.pdf | VERIFIED | gov.uk live page shows these rates (page updated 2026-11-09); HMRC deposited paper lists them as 2026-27 (2025-26 was £26.05/£17.25). Universal, not means-tested, clawed back by HICBC |
| High Income Child Benefit Charge | 1% of child benefit per £200 of adjusted net income above £60,000; 100% at £80,000; based on the individual's (higher earner's) income, not household | https://www.gov.uk/child-benefit-tax-charge | VERIFIED | |
| Marriage Allowance | transfer £1,260 of PA to spouse only if the recipient pays tax at basic rate (income ≈ £12,571–50,270) | https://www.gov.uk/marriage-allowance | VERIFIED | NOT available to P2 (earner is higher-rate). No joint filing in UK |
| Universal Credit (means-tested) | — | — | not modelled | P2 at ~£75k single earning is far above UC taper; assumed not eligible at this income — UNVERIFIED (would be confirmed by the gov.uk UC calculator / taper rules) |
| VAT standard rate | 20% ("most goods and services"); reduced 5% (e.g. home energy); zero 0% (most food, children's clothes) | https://www.gov.uk/vat-rates | VERIFIED | |
| VAT on food for home | 0%: "Food and drink for human consumption is usually zero-rated"; standard-rated: catering, alcohol, confectionery, crisps, hot food, ice cream, soft drinks | https://www.gov.uk/guidance/rates-of-vat-on-different-goods-and-services | VERIFIED | basket uses 0% for food bucket (standard-rated items inside a food basket not quantified → small understatement) |
| VAT on residential rent | exempt ("grant, or licence, to occupy land or buildings") | same | VERIFIED | → 0 in basket |
| Health / education / insurance / finance | exempt (qualifying medical care; education by eligible body other than private schools; insurance; credit) | same | VERIFIED | → 0 in basket (note: the exemption excludes "a private school") |
| P3: special regime for new arrivals | 4-year foreign income and gains (FIG) regime, from 6 Apr 2025 (replaced the remittance basis / non-dom rules): 100% relief on FOREIGN income and gains for the first 4 tax years of UK residence after ≥10 consecutive years of non-residence | https://www.gov.uk/government/publications/tax-changes-for-non-uk-domiciled-individuals/reforming-the-taxation-of-non-uk-domiciled-individuals ; https://www.gov.uk/guidance/check-if-you-can-claim-the-4-year-foreign-income-and-gains-regime | VERIFIED | covers foreign trade profits, overseas property, non-UK dividends, foreign interest, foreign gains; foreign earnings excluded (except OWR) |
| FIG claim: cost | claimant loses personal allowance (ss. 845E, 845G ITTOIA 2005) and CGT annual exempt amount (s. 1K(6)(b) TCGA 1992) for that year | https://www.gov.uk/hmrc-internal-manuals/residence-and-fig-regime-manual/rfig43000 | VERIFIED | also loses Marriage Allowance / MCA |
| Overseas Workday Relief | extended to 4 years; cap = lower of £300,000 or 30% of employment income; relieves only earnings for duties performed OUTSIDE the UK | https://www.gov.uk/government/publications/tax-changes-for-non-uk-domiciled-individuals/reforming-the-taxation-of-non-uk-domiciled-individuals | VERIFIED (cap, duration); "duties outside UK": https://www.gov.uk/hmrc-internal-manuals/employment-income-manual/eim43580 ("qualifying foreign employment income", example: bonus "which relates to duties performed outside the UK") VERIFIED | P3 profile works fully in London for a UK employer → OWR = 0 |
| P3 conclusion | no regime lowers tax or NIC on UK employment income → P3 = P1 | derived from rows above | calc | regime_name "none for UK employment income" |
| P4: Class 4 NIC (self-employed) 2026/27 | 6% on profits £12,570–50,270; 2% above £50,270 | https://www.gov.uk/self-employed-national-insurance-rates | VERIFIED | |
| P4: Class 2 NIC | £3.65/wk, but treated as paid (not payable) when profits ≥ £7,105 | same | VERIFIED | → 0 for P4 |
| P4: simplified regime | none: sole trader pays normal income tax + Class 4 on profits (no flat/turnover regime) | — | UNVERIFIED as a formal statement (no gov.uk page opened saying "no simplified regime"); confirmed indirectly: gov.uk self-employed NIC + income tax pages describe only profit-based tax | trading allowance £1,000 irrelevant at this size (not opened) |
| P4: VAT registration | compulsory when taxable turnover > £90,000 | https://www.gov.uk/how-vat-works/when-you-must-register | VERIFIED | B2B services to foreign business clients are generally outside the scope of UK VAT (place-of-supply rule) — UNVERIFIED here; P4 VAT on his own sales not modelled; his spending VAT is in the basket |
| P4: residence permit | Global Talent visa allows being "an employee, self-employed and a director" | https://www.gov.uk/global-talent-digital-technology | VERIFIED | Skilled Worker visa ties you to a sponsoring employer — self-employment not allowed (UNVERIFIED, not opened) |
| Immigration Health Surcharge (non-tax) | £1,035/yr per adult visa applicant; £776/yr for under-18s and students | https://www.gov.uk/healthcare-immigration-application/how-much-pay | VERIFIED | paid up-front with the visa; counted as NON-TAX mandatory (a charge for NHS access tied to immigration status, not a tax on income). P1/P3/P4: £1,035; P2: 2×1,035 + 2×776 = £3,622 |
| Workplace pension auto-enrolment | min. 8% of qualifying earnings £6,240–50,270 (employer ≥3%, employee 5%) | https://www.gov.uk/workplace-pensions/what-you-your-employer-and-the-government-pay | VERIFIED | NOT included: the employee may leave the scheme (opt-out — gov.uk links a page "If you want to leave your workplace pension scheme"), so it is not a compulsory payment; shown only as a note |
| Tax residence | resident if ≥183 days in the tax year, or only home in UK ≥91 days, or full-time work in UK for 365 days (Statutory Residence Test) | https://gov.uk/tax-foreign-income/residence | VERIFIED | |
| Worldwide taxation | "Residents normally pay UK tax on all their income, whether it's from the UK or abroad" (FIG regime: 4-year exemption of foreign income/gains for new arrivals) | same | VERIFIED | |
| DTT with Russia | UK–Russia Convention of 15.02.1994: Russia suspended arts. 5–21, 23, 24 and paras a–f of the exchange of notes (Decree No. 585 of 08.08.2023; Federal Law No. 598-FZ of 19.12.2023, item 8). The convention is not terminated; the suspended articles include employment income, dividends/interest, the elimination of double taxation and non-discrimination | https://www.consultant.ru/document/cons_doc_LAW_464788/ ; official publication of 598-FZ: http://publication.pravo.gov.ru/document/0001202312190008 (opened by the AE/CY/IL researcher, shared note) | SECONDARY (law text via ConsultantPlus; the official portal page was blocked for me) | which article is which topic: UNVERIFIED for this treaty (standard OECD numbering assumed only in this note) |
| Healthcare / pension financing | NHS financed mainly from taxes, free at point of use for ordinarily resident people; State Pension and some benefits earned through NICs | https://eurohealthobservatory.who.int/monitors/health-systems-monitor/countries-hspm/section-detail/hspm-united-kingdom-2022/financing/overview-of-the-statutory-financing-system ; https://www.gov.uk/national-insurance | VERIFIED (WHO Observatory; gov.uk) | |

## Method notes and assumptions
- Tax year 2026/27 (6 Apr 2026 – 5 Apr 2027), England rates (London has no local income tax; council tax is a property-based local tax, not modelled).
- Gross converted at 0.767754 GBP/USD. Annual thresholds used as if pay were even through the year (PAYE uses weekly/monthly periods; NIC is per pay period — same annual result for steady pay).
- Employer layer: Class 1 secondary NIC 15% above £5,000, no cap, plus Apprenticeship Levy 0.5% of pay (large employer with pay bill > £3m; same large-employer convention as Ontario EHT in CA.md). Not applied: Employment Allowance (£10,500 per employer — a small-employer relief). Not included: auto-enrolment pension (employee can leave the scheme). For a small employer, employer cost at $100k would be £384 (0.5% × £76,775) lower.
- Employee layer: Class 1 primary NIC 8% / 2%.
- Income tax: PA £12,570 tapered above £100,000 (zero at £125,140); 20/40/45%. No local tax.
- P2: UK has no joint filing or income splitting. Marriage Allowance is not available because the earner pays 40%. Child Benefit for 2 children £2,337.40/yr is universal but clawed back by the HICBC: at £76,775 adjusted net income the charge is 83% (floor((76,775−60,000)/200) = 83), so the family keeps £397. Shown as "benefits" = Child Benefit minus HICBC (the HICBC is not added to income tax). Universal Credit is means-tested and assumed not payable at this income (not verified).
- P3: no UK regime reduces tax or NIC on UK employment income. The 4-year FIG regime (from 6 Apr 2025, replaced the non-dom remittance basis) exempts only foreign income and gains for people with ≥10 years of prior non-residence, and a claim costs the personal allowance for that year. Overseas Workday Relief covers only work done outside the UK. P3 = P1.
- P4: sole trader; no simplified regime. Income tax + Class 4 NIC on profit = revenue − 10% costs. Class 2 is treated as paid above £7,105 profit (nothing to pay). VAT registration is compulsory above £90,000 taxable turnover; B2B services to foreign business clients are normally outside the scope of UK VAT (not verified), so no VAT on his sales is modelled. Immigration: Global Talent visa allows self-employment (verified).
- VAT basket: rent exempt → 0; food for home zero-rated → 0 (a real basket has some standard-rated items: sweets, soft drinks, alcohol — small understatement); other 40% at 20% → 20/120; exempt services 15% → 0. VAT = 6.667% of spending. VAT is applied to net take-home (incl. Child Benefit) before non-tax payments.
- Non-tax mandatory: Immigration Health Surcharge, £1,035 per adult per year (£776 per child), paid up-front with the visa by people on a UK visa. It is a charge for NHS access tied to immigration status, not a tax on income → shown separately. There is no mandatory health-insurance premium (NHS) and no mandatory private pension.

## Results (GB model output)
P3_100k/200k/400k = P1_100k/200k/400k (no regime for UK employment income).

FX 0.767754 GBP per USD (1.3025 USD per GBP, 2026-11-23); VAT share of spending 6.667%
| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k | P4_100k |
|---|---|---|---|---|---|---|
| Gross (P4: revenue) | £38,388 / $50,000 | £76,775 / $100,000 | £153,551 / $200,000 | £307,102 / $400,000 | £76,775 / $100,000 | £76,775 / $100,000 |
| Employer contributions | £5,200 / $6,773 | £11,150 / $14,523 | £23,050 / $30,023 | £46,851 / $61,023 | £11,150 / $14,523 | £0 / $0 |
| Employer cost | £43,588 / $56,773 | £87,926 / $114,523 | £176,601 / $230,023 | £353,952 / $461,023 | £87,926 / $114,523 | £76,775 / $100,000 |
| Employee contributions (NIC) | £2,065 / $2,690 | £3,546 / $4,619 | £5,082 / $6,619 | £8,153 / $10,619 | £3,546 / $4,619 | £2,639 / $3,437 |
| Income tax (national) | £5,164 / $6,726 | £18,142 / $23,630 | £55,301 / $72,029 | £124,399 / $162,029 | £18,142 / $23,630 | £15,071 / $19,630 |
| Local income tax | £0 / $0 | £0 / $0 | £0 / $0 | £0 / $0 | £0 / $0 | £0 / $0 |
| Child benefit (net of HICBC) | £0 / $0 | £0 / $0 | £0 / $0 | £0 / $0 | £397 / $518 | £0 / $0 |
| Net take-home | £31,159 / $40,584 | £55,087 / $71,751 | £93,168 / $121,352 | £174,550 / $227,352 | £55,485 / $72,269 | £51,388 / $66,933 |
| VAT on spending | £2,077 / $2,706 | £3,672 / $4,783 | £6,211 / $8,090 | £11,637 / $15,157 | £3,699 / $4,818 | £3,426 / $4,462 |
| Total to the state | £14,506 / $18,894 | £36,511 / $47,556 | £89,644 / $116,761 | £191,039 / $248,828 | £36,140 / $47,072 | £21,136 / $27,529 |
| Net after VAT | £29,082 / $37,879 | £51,415 / $66,968 | £86,957 / $113,262 | £162,914 / $212,195 | £51,786 / $67,451 | £47,962 / $62,471 |
| Non-tax mandatory (IHS) | £1,035 / $1,348 | £1,035 / $1,348 | £1,035 / $1,348 | £1,035 / $1,348 | £3,622 / $4,718 | £1,035 / $1,348 |
| State share of employer cost | 33.3% | 41.5% | 50.8% | 54.0% | 41.1% | 27.5% |
| Net as share of gross | 81.2% | 71.8% | 60.7% | 56.8% | 72.3% | 66.9% |

Detail (GBP):
P1_50k {"gross_gbp": 38387.72, "personal_allowance": 12570.0, "income_tax": 5163.54, "ee_nic": 2065.42, "er_nic": 5008.16, "apprenticeship_levy": 191.94}
P1_100k {"gross_gbp": 76775.43, "personal_allowance": 12570.0, "income_tax": 18142.17, "ee_nic": 3546.11, "er_nic": 10766.31, "apprenticeship_levy": 383.88}
P1_200k {"gross_gbp": 153550.86, "personal_allowance": 0.0, "income_tax": 55300.89, "ee_nic": 5081.62, "er_nic": 22282.63, "apprenticeship_levy": 767.75}
P1_400k {"gross_gbp": 307101.73, "personal_allowance": 0.0, "income_tax": 124398.78, "ee_nic": 8152.63, "er_nic": 45315.26, "apprenticeship_levy": 1535.51}
P2_100k {"gross_gbp": 76775.43, "personal_allowance": 12570.0, "income_tax": 18142.17, "ee_nic": 3546.11, "er_nic": 10766.31, "apprenticeship_levy": 383.88, "child_benefit_gross": 2337.4, "HICBC_percent": 83, "HICBC": 1940.04, "child_benefit_net": 397.36}
P4_100k {"revenue_gbp": 76775.43, "costs_gbp": 7677.54, "profit_gbp": 69097.89, "class4_nic": 2638.56, "class2_nic": 0.0, "income_tax": 15071.16}

Comp Check employee-side rate (income tax + employee NIC) / gross:
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| standard | 18.83% | 28.25% | 35.47% | 39.32% | 41.88% | 43.93% | 45.46% |

### Comp Check anchors vs topheads.ai Comp Check (compcheck_rates.json, key "london")
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| this research | 18.83% | 28.25% | 35.47% | 39.32% | 41.88% | 43.93% | 45.46% |
| Comp Check now | 36.32% | 36.32% | 36.32% | 39.94% | 42.29% | 44.18% | 45.59% |
| diff (pp) | -17.5 | -8.1 | -0.9 | -0.6 | -0.4 | -0.3 | -0.1 |

Comp Check appears to apply one flat rate (36.32%) up to $150k: at $50k and $100k it overstates the UK employee burden by 17.5 and 8.1 pp. Above $150k it is within 1 pp. P3 regime: none (regime = null).

## Relocation notes
- Residence: Statutory Residence Test — resident if 183+ days in the tax year, or only home in the UK for 91+ consecutive days, or full-time work in the UK for 365 days (gov.uk/tax-foreign-income/residence) — VERIFIED.
- Worldwide taxation: residents pay UK tax on all income, UK and foreign. New arrivals after ≥10 years abroad can claim the 4-year FIG regime: foreign income and gains (incl. foreign dividends, interest, foreign gains) exempt for 4 years, at the cost of the personal allowance and CGT annual exempt amount. A foreign employer paying a person who works in the UK: the pay is for UK duties → taxable in the UK as employment income (FIG excludes foreign earnings) — VERIFIED (gov.uk FIG guidance: "Foreign earnings ... are excluded").
- Russia treaty: the UK–Russia convention of 15.02.1994 is in the Russian suspension list (Decree No. 585 of 08.08.2023; Federal Law No. 598-FZ of 19.12.2023): Russia suspended arts. 5–21, 23, 24 — SECONDARY (ConsultantPlus text of the law).
- Healthcare: NHS, financed mainly from general taxation, free at the point of use for ordinarily resident people; visa holders pay the Immigration Health Surcharge up-front. State Pension and contributory benefits are earned through NICs.

## Cross-check
- P1 at $100k (£76,775): HMRC's own take-home estimator is interactive (not fetchable). Cross-checked at £80,000 with reed.co.uk calculator (2025/26 — employee parameters PA, bands, 8%/2% NIC are the same in 2026/27 per the gov.uk 2026/27 tables): income tax £19,432, NIC £3,610.60, net £56,957.40 (https://www.reed.co.uk/tax-calculator/80000-annually). The GB model at £80,000 gives IT 7,540 + 11,892 = £19,432 and NIC 3,016 + 594.60 = £3,610.60 → difference £0.
- payslipiq.co.uk (2026/27) for £80,000: IT £18,551.40, NIC £3,610.60 — the IT difference (£880.60 = 40% of £2,201.50) is a default 5% auto-enrolment pension on qualifying earnings (5% × (50,270 − 6,240) = £2,201.50) deducted with tax relief; NIC identical (https://payslipiq.co.uk/take-home/80000).
- Employer NIC not cross-checked against a calculator (simple formula 15% × (gross − 5,000) from gov.uk).

## Open questions / unverified
- Universal Credit for P2 assumed zero (not checked).
- UK–Russia treaty: article topics not read; official Russian portal page blocked (ConsultantPlus used).
- P4: place-of-supply rule (B2B services abroad outside UK VAT scope) and Skilled Worker restriction on self-employment not opened.
- Food basket at 0% VAT is a slight understatement (standard-rated confectionery, soft drinks, alcohol).
- BoE rate for 24 Nov 2026 not yet published at the time of work; 23 Nov used.
