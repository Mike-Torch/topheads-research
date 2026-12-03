# IL — Israel (Tel Aviv), tax year 2026

Currency: ILS (new shekel). FX: Bank of Israel representative rate 24.11.2026: 3.345 ILS per 1 USD (https://edge.boi.gov.il/FusionEdgeServer/sdmx/v2/data/dataflow/BOI.STATISTICS/EXR/1.0/RER_USD_ILS?startperiod=2026-11-18&endperiod=2026-11-25&format=csv, opened with curl; series RER_USD_ILS, OF00). VERIFIED. Cross-check via ECB cross rate 3.6618/1.0963 = 3.340.

## Parameter table
| Parameter | Value | Source URL | Status | Note |
|---|---|---|---|---|
| Income tax brackets 2026 (individual, annual ILS) | 10% to 84,120; 14% to 120,720; 20% to 228,000; 31% to 301,200; 35% to 560,280; 47% to 721,560; 50% above (47% + 3% surtax) | https://www.malam-payroll.com/wp-content/uploads/2026/07/horaatshaa310326.pdf (scan of Sefer HaChukim 3511, 31.03.2026: Economic Efficiency Law 2026 ch. 3, s.5 = Ordinance amendment No. 288: s.121(b)(1)(c) 20% to 228,000, (d) 31% 228,001–301,200, s.121(a) 35% 301,201–560,280; s.6 in force from 01.01.2026) ; Knesset RIC doc (other bands) | VERIFIED | official gazette text; PwC cumulative column is stale, cumulative tax recomputed from the thresholds |
| Surtax (additional tax, s.121B) | 3% on annual taxable income above ILS 721,560 (2026); plus 2% more on capital-source income above the same threshold | https://taxsummaries.pwc.com/israel/individual/taxes-on-personal-income | SECONDARY | capital 2% not relevant |
| Credit point value 2026 | ILS 242 per month per point (= 2,904/yr, calculation); residents minimum 2.25 points; foreign residents not entitled | https://taxsummaries.pwc.com/israel/individual/other-tax-credits-and-incentives | SECONDARY | PwC last reviewed 29.06.2026; same 242 in sources.md lead (davar1) |
| P3: 2026 olim / senior returning residents benefit | for new immigrants and senior returning residents who become Israeli tax residents between 05.11.2025 and 31.12.2026: Israeli employment or business income in tax years 2026–2030 generally exempt, up to ceilings ILS 600,000 (2026), 1,000,000 (2027), 1,000,000 (2028), 350,000 (2029), 150,000 (2030); income from relatives capped at ILS 140,000 for 2026–2029; exemption cancelled retroactively if the person ceases to be resident in 2028/2029 and spends < 75 days in Israel in one of those years | https://taxsummaries.pwc.com/israel/individual/other-tax-credits-and-incentives | SECONDARY | applies ONLY to people entitled to immigrate under the Law of Return (olim) or senior returning residents. Whether the exempt slice is the bottom or the top of income, and whether NI/health are affected: to be checked |
| P3: 2026 olim law — official | Temporary provision "חוק עידוד עלייה לישראל וחזרה אליה (הוראת שעה), התשפ"ו–2026", sections 8–9 of the Economic Efficiency Law (budget 2026), in force 31.03.2026. Exempts income from personal exertion (business, profession, employment, s.2(1)/2(2)) produced in Israel. Ceilings: 2026 ILS 600,000 (pro-rated by days from becoming resident to 31.12 / 365), 2027 1,000,000, 2028 1,000,000, 2029 350,000, 2030 150,000. Income above the ceiling is taxed at the regular rates "starting from the lowest bracket", with credit points. Beneficiary: became Israeli resident 05.11.2025–31.12.2026 as an "oleh" (oleh visa/certificate under the Law of Return) or senior returning resident (≥10 years abroad). Day test for in-year relief: ≤90 days in Israel in each of 2016–2025 (limited exceptions). Not for income from relatives above ILS 140,000; income from transparent entities where a substantial shareholder excluded | https://www.gov.il/BlobFolder/service/tax-relief-new-immigrants/he/IncomeTax_hozer-7-2026-acc.pdf (Income Tax Circular 07/2026, 05.07.2026) | VERIFIED | in addition to existing olim benefits (s.14 foreign-income exemption, olim credit points). Circular covers income tax only; no NI/health exemption found → contributions apply on full pay (inference) |
| National insurance + health insurance, salaried (from 01.01.2026) | employee: NI 1.04% + health 3.23% = 4.27% up to NIS 7,703/month; NI 7% + health 5.17% = 12.17% from 7,703 to 51,910/month; employer: NI 4.51% up to 7,703, 7.6% above, to 51,910; no employer health contribution | https://www.btl.gov.il/English%20Homepage/Insurance/Employers/IsraeliResident/Pages/Ratesofinsurancecontributionsforsalariedworkers.aspx | VERIFIED | annual: 92,436 and 622,920 (×12, assumes 12 equal monthly wages). Health insurance contribution is a statutory levy collected by NII for the health funds → counted as a tax (social contribution) |
| National + health insurance, self-employed (from 01.01.2026) | NI 4.47% + health 3.23% = 7.70% up to NIS 7,703/month; NI 12.83% + health 5.17% = 18.00% above, to NIS 51,910/month; minimum income NIS 3,442/month | https://www.btl.gov.il/English%20Homepage/Insurance/Ratesandamount/Pages/Selfemployedperson.aspx | VERIFIED | P4 |
| Monthly brackets as of January 2026 (before the March 2026 widening) | 10% to 7,010; 14% to 10,060; 20% to 16,150; 31% to 22,440; 35% to 46,690; 47% to 60,130; 50% above 60,131 (incl. 3% surtax) | https://fs.knesset.gov.il/globaldocs/MMM/a4622f6b-9905-f111-a13e-005056aa7c52/2_a4622f6b-9905-f111-a13e-005056aa7c52_11_21431.pdf (Knesset Research and Information Center, 09.02.2026, citing ITA payroll table for January 2026) | VERIFIED | the doc analyses the proposal (Economic Efficiency Law 2026, ch. 5, ss. 10–11) to widen brackets; the adopted widening (20% to 19,000, 31% to 25,100, retroactive to January) per Globes 31.03.2026 and PwC thresholds. RULE USED: widened 2026 brackets (in force on 01.11.2026) |
| Credit points 2026 (official) | point = ILS 242/month, 2,904/yr; every resident 2.25 points (ILS 6,534/yr); women +0.5 | same Knesset document, s.1.2 | VERIFIED | |
| Child credit points 2026, married parents | per child: birth year 2.5 (man) / 2.5 (woman); age 1–2: 4.5/4.5; age 3: 3.5/3.5; age 4–5: 2.5/2.5; age 6–17: 1 (man) / 2 (woman); age 18: 0/0.5 | same Knesset document, table 2 (citing ITA guide to tax benefits for parents) | VERIFIED | P2 children aged 6 and 10 → earner gets 2 points if the earner is the father, 4 if the mother. We take the earner as the FATHER (state it); mother-earner variant in notes |
| Pension deposit tax credit (s.45A) | employee pension deposits: credit of 35% of the deposit up to ILS 658/month (credit up to 230.3/month); employer deposits not treated as wage up to 2,582/month (employer part) and 3,800/month (severance) | same Knesset document, s.1.5 | VERIFIED | included as a standard credit because employee pension deposits are mandatory (see mandatory pension row); annual credit 230.3×12 = 2,763.6 |
| VAT standard rate | 18% ("The current rate of VAT is 18%") | https://taxsummaries.pwc.com/israel/individual/other-taxes ; https://taxsummaries.pwc.com/israel/corporate/other-taxes | SECONDARY | PwC last reviewed 29.06.2026; raised from 17% from 01.01.2025 per press headlines (search snippets: vatupdate.com, sovos.com) |
| VAT zero rate / exemptions | PwC: exports of goods and certain services zero-rated; certain transactions exempt; banks/financial institutions pay VAT-equivalent tax on payroll and profits (18%), non-profits 7.5% wage tax | https://taxsummaries.pwc.com/israel/corporate/other-taxes | SECONDARY | fresh fruit & vegetables (zero rate) and residential lease (exempt) NOT confirmed in any page opened → UNVERIFIED; basket treats rent as exempt (0) and food at 18% (no reduced rate assumed; if fresh produce is zero-rated, real food VAT is lower) |
| Property tax (arnona) | property taxes generally imposed on the occupier, set by the municipality | https://taxsummaries.pwc.com/israel/individual/other-taxes | SECONDARY | described in words, not counted (methodology) |
| Employer payroll tax | no separate payroll tax for ordinary employers; employer charge is NI (4.51% / 7.6%) | https://taxsummaries.pwc.com/israel/individual/other-taxes | SECONDARY | |
| Tax residency | "centre of life" test; presumptions: ≥183 days in the tax year, or ≥30 days in the year and ≥425 days over that year and the two previous; new immigrants and returning residents (10 years abroad) may elect a one-year "acclimation period" (not resident for income tax), request within 90 days of arrival | https://taxsummaries.pwc.com/israel/individual/residence | SECONDARY | PwC last reviewed 29.06.2026. Note: per Circular 07/2026 electing the acclimation year does not change the date of becoming resident for the 2026 olim exemption |
| Russia–Israel tax treaty | Russia listed among treaty countries "in force" (dividends/interest/royalties 10/10/10) | https://taxsummaries.pwc.com/israel/corporate/withholding-taxes | SECONDARY | Israel is NOT on Russia's 2023 suspension list (Federal Law 598-FZ, see _shared_ru_treaty_note.txt) → VERIFIED for the suspension point |
| Universal child allowance (קצבת ילדים, National Insurance) | from 01.01.2026 per month: first child NIS 173, second to fourth 219 each, fifth and later 173; universal (not means-tested; a supplement only for income-support recipients). P2 (two children): 392/month = NIS 4,704/yr | https://www.btl.gov.il/benefits/children/Pages/%D7%A9%D7%99%D7%A2%D7%95%D7%A8%D7%99%20%D7%94%D7%A7%D7%A6%D7%91%D7%94.aspx ; https://www.btl.gov.il/About/news/Pages/ArchiveFolder/2026/hadasaidkonkitzva2026.aspx | VERIFIED | counted in P2 as a benefit (negative tax). The NII "savings for every child" deposit goes to a child account, not cash → not counted |
| Mandatory pension (צו הרחבה לפנסיה חובה) | employee and employer deposits required (rates often quoted as 6% employee, 6.5% employer + 6% severance on wage up to the average wage) | lead from sources.md (skillsmp, secondary blog) only | UNVERIFIED | NON-TAX (savings in the worker's own pension account). Not computed: rates/ceiling not confirmed in an official source |
| Olim credit points (s.35 Ordinance) | additional credit points for new immigrants exist; amount/duration NOT verified | — | UNVERIFIED | not included in P3; matter only for income above the 2026 exemption ceiling |
| Osek patur (VAT-exempt small trader) ceiling | NOT verified (gov.il page blocked) | — | UNVERIFIED | P4 revenue ILS 334,500 assumed above it → osek murshe (VAT-registered); services exported to foreign clients zero-rated (PwC: "exports of goods and certain services" zero-rated) |
| Self-employed NI deduction (52% of NI deductible for income tax) | NOT verified | — | UNVERIFIED | not applied in P4 (slightly overstates P4 income tax) |
| Work/residence status for P4 | a Russian citizen can run an Israeli business freely only as a citizen (oleh) or with a permit; we assume an oleh | — | UNVERIFIED (immigration rules not researched) | |
| Tel Aviv local income tax | none; income tax is national | https://taxsummaries.pwc.com/israel/individual/taxes-on-personal-income | SECONDARY | arnona (municipal property tax on occupier) not counted |

## Method notes and assumptions
- Employer layer: National Insurance 4.51% up to NIS 7,703/month and 7.6% up to NIS 51,910/month (the only statutory employer charge on ordinary employers; no payroll tax). Mandatory employer pension and severance deposits are non-tax and NOT computed (rates unverified).
- Employee layer: NI + health insurance 4.27% / 12.17% on the same thresholds. Health insurance is a statutory levy collected by NII → counted as a tax.
- Income tax: national only (no Tel Aviv income tax). 2026 brackets after the March 2026 widening (retroactive to January; rule in force on 01.11.2026). Cumulative tax recomputed from the thresholds because PwC's cumulative column is stale. Credits: 2.25 resident points (ILS 6,534) + pension-deposit credit 35% × ILS 658/month (ILS 2,763.60/yr), assuming the employee makes the usual mandatory pension deposit; without it the employee-side rate rises by 0.1–1.7 pp (see sensitivity line). Credits are non-refundable (tax floored at 0). 12 equal monthly wages assumed for the NI thresholds.
- Engine check against the Knesset Research Center example (ILS 8,000/month: tax 839.6 before credits, 295.1 after basic points): our bracket engine gives 839.6 and 295.1.
- P1 is a man (a woman gets +0.5 point = ILS 1,452/yr less tax).
- P2: individual taxation, no splitting. Earner = father (children 6 and 10 → 1 point each = 4.25 points); a mother-earner variant is shown (2 points per child → 6.75). No credit for a non-working spouse assumed (UNVERIFIED). The universal NII child allowance (NIS 173 + 219 per month = 4,704/yr) is counted as a benefit: it raises net and spending (VAT) and is subtracted from total to state.
- P3 (only for people entitled to immigrate under the Law of Return, or senior returning residents): 2026 temporary law — Israeli employment/business income exempt up to ILS 600,000 for 2026 (pro-rated by days for arrivals during 2026; we model a full year), 1,000,000 in 2027–2028, 350,000 in 2029, 150,000 in 2030. Income above the ceiling is taxed from the lowest bracket with credit points. NI and health insurance are charged on the full salary (the law and circular concern income tax only — inference). Olim credit points (s.35) not added (unverified). A Russian citizen WITHOUT a right of return gets no special regime in Israel (none found).
- VAT 18%: rent → exempt (assumed, UNVERIFIED); food 18% (no reduced rate assumed; fresh fruit/vegetables zero rate not verified); other 18%; exempt services 0. VAT share of net spending = 0.55 × 18/118 = 8.39%.
- P4: no simplified income-tax regime. Oleh (citizen) registered as osek murshe; services to foreign clients zero-rated, so no output VAT. Profit = 90% of revenue; NI+health self-employed 7.70% / 18.00%; income tax on full profit with 2.25 points (52% NI deduction not applied — UNVERIFIED; no pension credit). Variant with the 2026 olim exemption shown.
- Non-tax mandatory payments: mandatory pension (employee and employer; also for self-employed) exists but is not computed (rates unverified). JSON field set to null.

## Results (IL model output)
Cumulative tax at bracket tops (recomputed): {84120: 8412, 120720: 13536, 228000: 34992, 301200: 57684, 560280: 148362, 721560: 224164}

### P1 single employee (man)
| Profile | Gross ILS (USD) | Employer NI | Employer cost | Employee NI+health | Taxable | Credit points | Income tax | Child allowance | Net | VAT on spending | Total to state | State share | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 50k | 167,250 ($50,000) | 9,855 ($2,946) | 177,105 ($52,946) | 13,052 ($3,902) | 167,250 | 2.25 | 13,544 ($4,049) | 0 ($0) | 140,654 ($42,049) | 11,801 ($3,528) | 48,252 ($14,425) | 27.2% | 84.1% |
| P1 100k | 334,500 ($100,000) | 22,566 ($6,746) | 357,066 ($106,746) | 33,406 ($9,987) | 334,500 | 2.25 | 60,041 ($17,950) | 0 ($0) | 241,052 ($72,064) | 20,224 ($6,046) | 136,237 ($40,729) | 38.2% | 72.1% |
| P1 200k | 669,000 ($200,000) | 44,486 ($13,299) | 713,486 ($213,299) | 68,507 ($20,480) | 669,000 | 2.25 | 190,163 ($56,850) | 0 ($0) | 410,330 ($122,670) | 34,426 ($10,292) | 337,581 ($100,921) | 47.3% | 61.3% |
| P1 400k | 1,338,000 ($400,000) | 44,486 ($13,299) | 1,382,486 ($413,299) | 68,507 ($20,480) | 1,338,000 | 2.25 | 523,086 ($156,378) | 0 ($0) | 746,407 ($223,141) | 62,622 ($18,721) | 698,701 ($208,879) | 50.5% | 55.8% |

### P2 family: one earner USD 100k, spouse no income, children 6 and 10
| Profile | Gross ILS (USD) | Employer NI | Employer cost | Employee NI+health | Taxable | Credit points | Income tax | Child allowance | Net | VAT on spending | Total to state | State share | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P2 100k (father earns) | 334,500 ($100,000) | 22,566 ($6,746) | 357,066 ($106,746) | 33,406 ($9,987) | 334,500 | 4.25 | 54,233 ($16,213) | 4,704 ($1,406) | 251,564 ($75,206) | 21,106 ($6,310) | 126,607 ($37,850) | 35.5% | 75.2% |
| P2 100k (mother earns) | 334,500 ($100,000) | 22,566 ($6,746) | 357,066 ($106,746) | 33,406 ($9,987) | 334,500 | 6.75 | 46,973 ($14,043) | 4,704 ($1,406) | 258,824 ($77,376) | 21,715 ($6,492) | 119,956 ($35,861) | 33.6% | 77.4% |
P2 vs P1 100k tax saving: ILS 5,808 (father) / 13,068 (mother); child allowance NIS 4,704/yr included in P2

### P3 2026 olim exemption
| Profile | Gross ILS (USD) | Employer NI | Employer cost | Employee NI+health | Taxable | Credit points | Income tax | Child allowance | Net | VAT on spending | Total to state | State share | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P3 100k | 334,500 ($100,000) | 22,566 ($6,746) | 357,066 ($106,746) | 33,406 ($9,987) | 0 | 2.25 | 0 ($0) | 0 ($0) | 301,094 ($90,013) | 25,261 ($7,552) | 81,233 ($24,285) | 22.8% | 90.0% |
| P3 200k | 669,000 ($200,000) | 44,486 ($13,299) | 713,486 ($213,299) | 68,507 ($20,480) | 69,000 | 2.25 | 0 ($0) | 0 ($0) | 600,493 ($179,520) | 50,380 ($15,061) | 163,373 ($48,841) | 22.9% | 89.8% |
| P3 400k | 1,338,000 ($400,000) | 44,486 ($13,299) | 1,382,486 ($413,299) | 68,507 ($20,480) | 738,000 | 2.25 | 223,086 ($66,692) | 0 ($0) | 1,046,407 ($312,827) | 87,792 ($26,246) | 423,870 ($126,718) | 30.7% | 78.2% |

### P4 freelancer, USD 100,000 revenue (standard | with 2026 olim exemption)
| Item | ILS | USD | ILS (olim) | USD (olim) |
|---|---|---|---|---|
| revenue | 334,500 | 100,000 | 334,500 | 100,000 |
| costs | 33,450 | 10,000 | 33,450 | 10,000 |
| profit | 301,050 | 90,000 | 301,050 | 90,000 |
| ni_health | 44,668 | 13,354 | 44,668 | 13,354 |
| exempt | 0 | 0 | 301,050 | 90,000 |
| taxable | 301,050 | 90,000 | 0 | 0 |
| tax | 51,104 | 15,278 | 0 | 0 |
| net | 205,278 | 61,369 | 256,382 | 76,646 |
| vat | 17,223 | 5,149 | 21,510 | 6,430 |
| total | 112,994 | 33,780 | 66,178 | 19,784 |
| net_after_vat | 188,056 | 56,220 | 234,872 | 70,216 |
| state share of revenue | 33.8% | | 19.8% | |

### Comp Check anchors (employee-side rate = (income tax + NI + health) / gross, single man)
| Gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| Standard | 15.9% | 27.9% | 34.4% | 38.7% | 42.3% | 45.4% | 47.7% |
| 2026 olim regime | 7.8% | 10.0% | 10.7% | 10.2% | 15.2% | 27.4% | 38.7% |
Sensitivity without the pension-deposit credit (standard): {50000: 17.6, 100000: 28.8, 150000: 34.9, 200000: 39.1, 300000: 42.6, 500000: 45.5, 1000000: 47.8}
VAT share of net spending: 8.39 %

## Relocation notes
- Tax residency: centre-of-life test with 183-day and 30/425-day presumptions; new immigrants may elect a one-year acclimation period (PwC, reviewed 29.06.2026).
- Worldwide vs territorial: worldwide taxation of residents is NOT stated in any page opened (UNVERIFIED). Employment income is sourced where the work is performed (PwC income determination) — so salary from a foreign employer for work done in Israel is Israeli-source. Circular 07/2026 says the 2026 benefit is in addition to existing olim benefits "such as sections 14 and 97(b)" of the Ordinance (the long-standing foreign-income relief for olim; its terms were not verified here).
- Treaty with Russia: in force (PwC withholding-tax table lists Russia 10/10/10); Israel is not on Russia's 2023 suspension list (Federal Law 598-FZ).
- Healthcare: national health insurance financed by the health insurance contribution (counted here as tax) plus the state budget; care through the health funds. State old-age pension: National Insurance (counted here). On top of that, mandatory occupational pension savings (non-tax, not computed).

## Cross-check
No official calculator could be opened (gov.il pages blocked). Checks done: (1) the bracket engine reproduces the Knesset Research Center's worked example exactly (ILS 8,000/month); (2) NI/health rates and thresholds are the official BTL figures; (3) P1 USD 100k by hand: tax before credits = 34,992 + 31% × (301,200 − 228,000) + 35% × (334,500 − 301,200) = 34,992 + 22,692 + 11,655 = 69,339; minus credits 9,297.6 = 60,041 (matches the model).
Comp Check (compcheck_rates.json) uses 37.9% flat at 50k–150k; ours 15.9% (50k), 27.9% (100k), 34.4% (150k), 38.7% (200k), 42.3% (300k), 45.4% (500k), 47.7% (1m). Comp Check overstates strongly at 50k–150k (−22.0 pp at 50k), and has no olim regime.

## Open questions / unverified
- Official ITA 2026 bracket table after the March widening (only PwC thresholds + press).
- Mandatory pension rates/ceilings (non-tax) and therefore the pension-deposit credit assumption.
- VAT treatment of fresh fruit/vegetables and residential leases.
- Olim credit points (s.35), s.14 foreign-income relief, worldwide-taxation statement.
- Whether NI/health are reduced for olim under the 2026 law (assumed not).
- P4 details: osek patur ceiling, 52% NI deduction, self-employed mandatory pension, immigration status.

## Corrections after independent check (25.11.2026)
| what | before | after | source |
|---|---|---|---|
| Universal child allowance in P2 | excluded (BTL page blocked) | NIS 173 + 219 per month = 4,704/yr (USD 1,406) counted as benefit | https://www.btl.gov.il/benefits/children/Pages/%D7%A9%D7%99%D7%A2%D7%95%D7%A8%D7%99%20%D7%94%D7%A7%D7%A6%D7%91%D7%94.aspx |
| P2 100k (father earns) | net 73,800; VAT 6,192; total to state 39,138; state share 36.7% | net 75,206; VAT 6,310; total 37,850; 35.5% | own rerun of the IL model |
| P2 100k (mother earns, variant) | total 37,150; 34.8% | 35,861; 33.6% | own rerun |
| Income-tax brackets status | SECONDARY (PwC + press) | VERIFIED (official gazette, amendment No. 288) | https://www.malam-payroll.com/wp-content/uploads/2026/07/horaatshaa310326.pdf |
| P1, P3, P4, Comp Check | unchanged | unchanged (27.9% at 100k) | — |
Still open (not changed here): oleh credit points above the P3 ceiling (Circular 07/2026 example 1 says the oleh gets them), mandatory pension (non-tax).
