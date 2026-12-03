# CY — Cyprus (Limassol), tax year 2026

Currency: EUR. FX: ECB euro reference rate 24.11.2026: 1 EUR = 1.0963 USD → 0.912159 EUR per 1 USD (https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml, opened with curl). VERIFIED.

## Parameter table
| Parameter | Value | Source URL | Status | Note |
|---|---|---|---|---|
| Personal income tax 2026 (residents, chargeable income) | €0–22,000: 0%; 22,001–32,000: 20%; 32,001–42,000: 25%; 42,001–72,000: 30%; over 72,000: 35% (from 01.01.2026) | https://taxsummaries.pwc.com/cyprus/individual/taxes-on-personal-income ; https://www.ey.com/en_cy/services/tax/cyprus-tax-facts | SECONDARY (two Big-4/PwC sources agree) | PwC last reviewed 04.08.2026. Official law/Tax Dept page: not yet opened |
| Basis of taxation | residents taxed on worldwide income; non-residents only on certain Cyprus-source income; SDC only for resident AND domiciled; non-domiciled residents exempt from SDC; deemed domicile after 17 of last 20 years resident | https://taxsummaries.pwc.com/cyprus/individual/taxes-on-personal-income | SECONDARY | |
| Tax residency | >183 days in the tax year; OR 60-day rule (≥60 days, business/employment/office in Cyprus, permanent residence in Cyprus, not resident elsewhere, not >183 days elsewhere) | https://www.ey.com/en_cy/services/tax/cyprus-tax-facts | SECONDARY | EY page summarises the 60-day test; full conditions per PwC residence page (not opened) |
| Child deduction 2026 | €1,000 1st, €1,250 2nd, €1,500 3rd+ dependent child; granted to EACH biological/adoptive parent ("σε κάθε γονέα παρέχεται έκπτωση €2.250" for two children); child dependent if under 18 at 31 Dec (or student <24 etc.); single parents get double | https://www.businessincyprus.gov.cy/wp-content/uploads/2026/01/Επεξηγηματικός-oδηγός-εφαρμογής-της-φορολογικής-μεταρρύθμισης-για-φυσικά-πρόσωπα-που-είναι-φορολογικοί-κάτοικοι-Κύπρου_0901.pdf (Tax Department explanatory guide, sections 7–9) | VERIFIED | resolves the "split between parents" question: no split, each parent gets the full amount; the non-earning spouse's deduction is lost (no income) |
| Income criteria for the new personal deductions | gross family income (all members, before exemptions/deductions) ≤ €100,000 for families with 0–2 children; €150,000 for 3–4; €200,000 for 5+; single persons ≤ €40,000 | same guide, section 7 | VERIFIED | P2 gross €91,216 → eligible; P1 at USD 50k = €45,608 → single person over €40,000 → not eligible |
| Rent / mortgage-interest deduction | up to €2,000 to each spouse (or single person) for rent of a primary residence in Cyprus (paid by bank transfer/card), or interest on a performing primary-residence loan; same income criteria; capped by actual expense | same guide, section 10 | VERIFIED | used in P2 (family rents per the basket): €2,000 for the earner; the non-earning spouse's €2,000 is unusable. Not available to P1 (income > €40,000) |
| Green deduction | up to €1,000 per spouse/single person for energy upgrades of primary residence or EV purchase | same guide, section 11 | VERIFIED | not used (not standard spending) |
| Deductibility of employee social contributions | employee social insurance + GESY (+ pension/provident, life insurance, medical fund) deductible together up to 1/5 of chargeable income | https://taxsummaries.pwc.com/cyprus/individual/deductions | SECONDARY | PwC last reviewed 04.08.2026; never binding in our profiles |
| Social insurance 2026: rates | employer 8.8%, employee 8.8% on insurable earnings up to the cap; self-employed 16.6% | https://kpmg.com/cy/en/home/insights/2026/1/amendment-to-the-maximum-amount-of-insurable-earnings-for-2026.html | SECONDARY | KPMG 07.01.2026, citing Social Insurance Services announcement of 22.12.2025 |
| Social insurance 2026: maximum insurable earnings | €1,325/week, €5,742/month, €68,904/year | same KPMG page | SECONDARY | resolves the open point in sources.md: €66,612 was the 2025 cap (5,551×12); 2026 = €68,904. Official SIS announcement not opened |
| Employer funds 2026 | Redundancy Fund 1.2% (capped at insurable earnings), Human Resource Development (Training) 0.5% (capped), Social Cohesion Fund 2.0% on actual earnings (no cap); employer total 12.5% | same KPMG page | SECONDARY | resolves "employer fund ceilings": Redundancy and HRDF use the SI cap, Social Cohesion uncapped. Holiday Fund (8%) applies only to employers not exempted from it — excluded (most employers granting paid leave directly are exempt; UNVERIFIED) |
| Social insurance (PwC cross-check) | employee 8.8%, employer 8.8% from 01.01.2024 for the next five years; self-employed 16.6%; max annual insurable emoluments from 01.01.2026 €68,904 | https://taxsummaries.pwc.com/cyprus/individual/other-taxes | SECONDARY | agrees with KPMG. Two Big-4 sources agree; official SIS page not opened → status SECONDARY |
| GESY / General Health System contributions | employees 2.65%, employers 2.90%, self-employed 4.00% (from 01.07.2020); maximum income on which GHS is imposed €180,000 | https://www.mof.gov.cy/mof/TAX/taxdep.nsf/All/C858F987BBC522B1C2258997003F3864/$file/Guidance%20for%20GHS%202023.pdf (Tax Department guidance 12.04.2023) ; https://taxsummaries.pwc.com/cyprus/individual/other-taxes (2026, same rates and cap) | VERIFIED | classified as a TAX-type social contribution (statutory % levy collected by the state for the public health system), not a non-tax premium |
| P3: 50% exemption (main regime) | 50% of remuneration from first employment in Cyprus exempt; employment started after 01.01.2022; remuneration > €55,000 per year; not Cyprus tax resident for ≥15 consecutive tax years before (and no salaried services in Cyprus in that period); once in a lifetime, 17 years | https://taxsummaries.pwc.com/cyprus/individual/income-determination | SECONDARY | PwC last reviewed 04.08.2026; no 2026 change (EY TaxLegi 26.02.2026 lists none). Russian citizen never resident in Cyprus → qualifies at USD 100k+ (€91,216 > €55,000) |
| Alternative: 20% exemption | 20% of remuneration, max €8,550/yr; first employment after 26.07.2022; not resident ≥3 consecutive years; previously employed abroad by a non-resident employer; 7 years from the year after start; not combinable with 50%/25% | https://taxsummaries.pwc.com/cyprus/individual/income-determination | SECONDARY | listed, not computed (50% is better above €55,000) |
| Alternative: 25% exemption (2025–2030) | 25% up to €25,000/yr; for people who WERE Cyprus residents earlier but not in the 7 years before; income > €30,000; degree + 36 months or 84 months abroad; 7 years | https://taxsummaries.pwc.com/cyprus/individual/income-determination | SECONDARY | requires earlier Cyprus residence → not for a first-time relocant |
| 50%/20% exemption: law reference | Income Tax Law 118(I)/2002, Art. 8(23A) (50% exemption) | KPMG alert titles "amending law on article 8 23a" (https://kpmg.com/cy/en/insights/tax-alerts/amending-law-on-article-8-23a.html) — search snippet only | UNVERIFIED (snippet) | 20% exemption article number (8(21A)) not confirmed; would be confirmed by the consolidated Income Tax Law on cylaw.org |
| VAT rates (from 01.11.2026) | standard 19%; 9% (accommodation, restaurants, some transport); 5% foodstuffs and pharmaceuticals; 3% books, cultural, some services; 0% exports and, temporarily 01.01–31.12.2026 (R.A.A. 337/2025), bread, milk, eggs, children's food, diapers and hygiene products (basic-goods categories incl. some meat and vegetables) | https://taxsummaries.pwc.com/cyprus/corporate/other-taxes | SECONDARY | PwC last reviewed 04.08.2026. Basket: food at 5% (upper bound; part of groceries is 0% in 2026 — exact share not measurable) |
| VAT: residential rent | "The leasing of residential dwellings is exempt from VAT" | https://taxsummaries.pwc.com/cyprus/corporate/other-taxes | SECONDARY | rent bucket → 0 |
| VAT registration threshold | €15,600 turnover in preceding 12 months (or next 30 days); no threshold for intra-Community supplies or non-established persons | https://taxsummaries.pwc.com/cyprus/corporate/other-taxes | SECONDARY | P4: B2B services to foreign clients are outside the scope of Cyprus VAT (place of supply = customer) — standard EU rule, not separately sourced (UNVERIFIED for Cyprus) |
| Self-employed contributions (P4) | social insurance 16.6% of income; GESY 4.00% (cap €180,000) | https://taxsummaries.pwc.com/cyprus/individual/other-taxes ; https://cy.andersen.com/news/cyprus-news-cyprus-tax-reform-updates-effective-from-2026-2/ | SECONDARY | whether the €68,904 maximum insurable earnings also caps the self-employed base is NOT stated in any source opened (KPMG, Andersen, Eurofast) → UNVERIFIED; we apply the cap and show the uncapped sensitivity. Minimum insurable income by occupational category not opened (non-binding at this income) |
| SI rate path | 8.8% from 01.01.2024; 9.3% from 01.01.2029; 9.8% 2034; 10.3% 2039 (each side) | https://eurofast.eu/wp-content/uploads/2026/02/PayrollGuide-2026-Cyprus-1.pdf | cross-check only (advisory firm) | 2026 = 8.8% |
| P4 permit for a Russian citizen: Digital Nomad Visa | non-EU nationals employed by a foreign employer or self-employed serving clients abroad, remotely; net income ≥ €3,500/month; 1 year, renewable; holders >183 days in a tax year are Cyprus tax residents if not resident elsewhere | https://www.moi.gov.cy/MOI/CRMD/crmd.nsf/All/9207F50B0EEC8F87C2258921002C8333/$file/DIGITAL%20NOMAD%20VISA%20SCHEME%20-%20E%CE%9D.pdf | VERIFIED (Civil Registry and Migration Dept) | social-insurance status of DNV holders not addressed in the document (UNVERIFIED). Ordinary self-employment permits for third-country nationals not researched |
| Universal child benefit? | NO — child benefit is means-tested: gross annual household income ≤ €49,000 (1 child), €59,000 (2 children), +€5,000 per extra child; assets ≤ €1.2m; ≥5 years legal continuous residence in Cyprus (EU residence counts) | https://en.politis.com.cy/news/economy/1017933/millionaires-still-qualify-for-child-and-single-parent-benefits (press, 09.07.2026) | UNVERIFIED (press only; official Grants and Benefits Service page not opened) | P2 family income €91,216 > €59,000 and no 5-year residence → does not qualify; not included. Conclusion holds by a wide margin |
| Local (Limassol) income tax | none — no municipal income tax in Cyprus; PIT is national | https://taxsummaries.pwc.com/cyprus/individual/taxes-on-personal-income | SECONDARY | PwC page describes only national PIT |

## Method notes and assumptions
- Employer layer (all statutory charges on salary): social insurance 8.8%, Redundancy Fund 1.2%, Human Resource Development 0.5% (these three on earnings up to €68,904), Social Cohesion Fund 2% (no cap), GESY 2.9% (cap €180,000). Holiday Fund (8%) left out: applies only to employers not exempted from it (UNVERIFIED that a typical private employer is exempt). No voluntary provident fund.
- Employee layer: social insurance 8.8% (cap €68,904) and GESY 2.65% (cap €180,000). GESY is treated as a social contribution (a tax): statutory percentage levy collected by the state for the public health system.
- Income tax: national only (no municipal income tax in Limassol). Chargeable income = gross − 50% exemption (P3 only) − employee SI and GESY (within the 1/5-of-income cap) − 2026 personal deductions (only if gross income criteria met). Method validated against PwC's 2025 sample computation (engine reproduces €10,722 exactly).
- 12 equal monthly payments assumed (the monthly cap €5,742 × 12 = €68,904; no 13th salary).
- P2: individual taxation, no joint filing or splitting. Gross family income €91,216 ≤ €100,000 → the earner claims child deduction €1,000 + €1,250 and rent deduction €2,000 (rent paid for the primary residence by bank transfer; the basket assumes the family rents). The spouse's own equal deductions are lost because she has no income. Child benefit is means-tested (2 children: €59,000 family income, 5 years' residence) → not received.
- P3: 50% exemption (Art. 8(23A)), the main regime for a first-time relocant earning > €55,000. Applies to income tax only; contributions on full salary. Not available at USD 50k (€45,608 < €55,000). Other regimes listed in the parameter table (20% exemption up to €8,550; 25% for returning former residents; non-dom SDC exemption on passive income).
- VAT basket: rent exempt (0); food 5% (upper bound: some basics 0% in 2026); other 19%; exempt services 0. VAT share of net spending = 0.15×5/105 + 0.40×19/119 = 7.10%.
- P4: no simplified/presumptive regime exists for self-employed professionals in Cyprus (none found in PwC/EY pages; UNVERIFIED as an explicit statement). Computed as a tax-resident self-employed person on the Digital Nomad Visa (self-employed with clients abroad, net income ≥ €3,500/month): profit = 90% of revenue; SI 16.6% (cap €68,904 assumed), GESY 4%; PIT on profit after contributions; services B2B to foreign clients outside Cyprus VAT scope.
- Non-tax mandatory payments: none identified (no mandatory private pension or health premium; GESY is counted as a tax). Occupational provident funds are voluntary.

## Results (CY model output)
Method check vs PwC 2025 sample: tax on 59,456 with 2025 bands = 10,722 (PwC: 10,722)

### P1 single employee
| Profile | Gross EUR (USD) | Employer contrib | Employer cost | Employee contrib | Taxable income | Income tax | Net | VAT on spending | Total to state | State share of employer cost | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 50k | 45,608 ($50,000) | 7,024 ($7,700) | 52,632 ($57,700) | 5,222 ($5,725) | 40,386 | 4,096 ($4,491) | 36,289 ($39,784) | 2,577 ($2,825) | 18,919 ($20,741) | 35.9% | 79.6% |
| P1 100k | 91,216 ($100,000) | 11,704 ($12,832) | 102,920 ($112,832) | 8,481 ($9,297) | 82,735 | 17,257 ($18,919) | 65,478 ($71,783) | 4,649 ($5,097) | 42,092 ($46,146) | 40.9% | 71.8% |
| P1 200k | 182,432 ($200,000) | 16,104 ($17,654) | 198,535 ($217,654) | 10,834 ($11,877) | 171,598 | 48,359 ($53,016) | 123,239 ($135,107) | 8,751 ($9,594) | 84,047 ($92,141) | 42.3% | 67.6% |
| P1 400k | 364,864 ($400,000) | 19,752 ($21,654) | 384,616 ($421,654) | 10,834 ($11,877) | 354,030 | 112,211 ($123,016) | 241,820 ($265,107) | 17,171 ($18,825) | 159,967 ($175,372) | 41.6% | 66.3% |

### P2 family (one earner USD 100k, two children)
| Profile | Gross EUR (USD) | Employer contrib | Employer cost | Employee contrib | Taxable income | Income tax | Net | VAT on spending | Total to state | State share of employer cost | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P2 100k | 91,216 ($100,000) | 11,704 ($12,832) | 102,920 ($112,832) | 8,481 ($9,297) | 78,485 | 15,770 ($17,288) | 66,965 ($73,414) | 4,755 ($5,213) | 40,710 ($44,631) | 39.6% | 73.4% |
P2 deductions: contributions 8,481, child + rent 4,250; tax saving vs P1 100k: 1,488 EUR ($1,631); child benefit 0

### P3 50% exemption
| Profile | Gross EUR (USD) | Employer contrib | Employer cost | Employee contrib | Taxable income | Income tax | Net | VAT on spending | Total to state | State share of employer cost | Kept after tax |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P3 100k | 91,216 ($100,000) | 11,704 ($12,832) | 102,920 ($112,832) | 8,481 ($9,297) | 37,127 | 3,282 ($3,598) | 79,453 ($87,105) | 5,642 ($6,185) | 29,109 ($31,912) | 28.3% | 87.1% |
| P3 200k | 182,432 ($200,000) | 16,104 ($17,654) | 198,535 ($217,654) | 10,834 ($11,877) | 80,382 | 16,434 ($18,016) | 155,164 ($170,107) | 11,018 ($12,079) | 54,389 ($59,627) | 27.4% | 85.1% |
| P3 400k | 364,864 ($400,000) | 19,752 ($21,654) | 384,616 ($421,654) | 10,834 ($11,877) | 171,598 | 48,359 ($53,016) | 305,671 ($335,107) | 21,705 ($23,795) | 100,650 ($110,343) | 26.2% | 83.8% |

Contribution breakdown (EUR):
- P1 50k: employer {si 4,013, redundancy 547, hrdf 228, cohesion 912, gesy 1,323}; employee {si 4,013, gesy 1,209}; exempt 0
- P1 100k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 1,824, gesy 2,645}; employee {si 6,064, gesy 2,417}; exempt 0
- P1 200k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 3,649, gesy 5,220}; employee {si 6,064, gesy 4,770}; exempt 0
- P1 400k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 7,297, gesy 5,220}; employee {si 6,064, gesy 4,770}; exempt 0
- P3 100k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 1,824, gesy 2,645}; employee {si 6,064, gesy 2,417}; exempt 45,608
- P3 200k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 3,649, gesy 5,220}; employee {si 6,064, gesy 4,770}; exempt 91,216
- P3 400k: employer {si 6,064, redundancy 827, hrdf 345, cohesion 7,297, gesy 5,220}; employee {si 6,064, gesy 4,770}; exempt 182,432

### P4 freelancer, USD 100,000 revenue
| Item | EUR | USD |
|---|---|---|
| revenue | 91,216 | 100,000 |
| costs | 9,122 | 10,000 |
| profit | 82,094 | 90,000 |
| si | 11,438 | 12,540 |
| gesy | 3,284 | 3,600 |
| contrib_ded | 14,722 | 16,140 |
| taxable | 67,372 | 73,860 |
| tax | 12,112 | 13,278 |
| net | 55,261 | 60,582 |
| vat | 3,924 | 4,302 |
| total | 30,758 | 33,720 |
| net_after_vat | 51,337 | 56,280 |
| state share of revenue | 33.7% | |
Sensitivity, SI uncapped: SI 13,628, tax 11,603, net 53,580 EUR ($58,740), state share 35.4%

### Comp Check anchors (employee-side rate = (PIT + employee SI + GESY) / gross)
| Gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| Standard | 20.4% | 28.2% | 31.1% | 32.5% | 33.3% | 34.0% | 34.5% |
| 50% regime | 20.4% | 12.9% | 14.0% | 14.9% | 15.8% | 16.5% | 17.0% |
VAT share of net spending: 7.101 %

Note on P3 400k: with the 50% exemption the person still reaches the 35% band on the taxable half (€171,598 taxable).

## Relocation notes
- Tax residency: >183 days in the calendar year, or the 60-day rule (≥60 days, Cyprus employment/business/office, a permanent home in Cyprus, not tax resident elsewhere and not >183 days in another state) (EY Tax Facts; PwC residence page not opened).
- Worldwide taxation for residents; non-residents taxed only on Cyprus-source income (PwC). Non-domiciled residents are exempt from Special Defence Contribution on dividends, interest and rent for up to 17 of 20 years (PwC). A resident working for a foreign employer is taxed in Cyprus on that salary under the worldwide rule.
- Treaty with Russia: the 1998 Russia–Cyprus agreement is on Russia's suspension list — Federal Law 598-FZ of 19.12.2023 suspends Arts. 5–22, 24, 27 and 29 (http://publication.pravo.gov.ru/document/0001202312190008; list via https://www.consultant.ru/document/cons_doc_LAW_464788/). In practice Russia does not apply the treaty's income articles, including the elimination-of-double-taxation article. Russia taxes its own residents worldwide; a person who becomes Cyprus resident and Russian non-resident is taxed in Russia only on Russian-source income.
- Healthcare: financed by GESY contributions (counted here as taxes). State pension: Social Insurance Fund financed by social insurance contributions (counted here).

## Cross-check
Reference: Zeno Legal, "Cyprus take-home pay / net salary 2026" (https://www.zenolegal.com/resources/cyprus-take-home-pay-net-salary-2026, law-firm article with worked examples; no official tax-authority calculator found). At €100,000 gross the article gives SI €6,064, GESY €2,650, income tax ≈ €20,250, net ≈ €71,036; with the 50% exemption tax ≈ €4,322, net ≈ €86,964. Our engine at €100,000: tax €20,250.26, net €71,036.19; with exemption tax €4,321.61, net €86,964.84. Difference: €0 (rounding). Our P1 USD 100k case (€91,216) uses the same engine.
Comp Check (compcheck_rates.json) uses 24% flat at 50k–150k and 15% for the regime; our employee-side rates are 20.4% (50k), 28.2% (100k), 31.1% (150k); regime 12.9% (100k)–17.0% (1m). Comp Check understates at 100k–150k and overstates at 50k.

## Open questions / unverified
- Official Social Insurance Services announcement for the 2026 cap (€68,904) and employer fund rates (KPMG, PwC, Andersen agree).
- Whether the €68,904 cap limits self-employed SI (P4 sensitivity: uncapped SI adds ≈ USD 2,400 and net falls to USD 58,740).
- SI liability of Digital Nomad Visa holders; whether a DNV holder may register as self-employed with SI.
- Exact food VAT mix (0% basics vs 5%).
- Holiday Fund exemption assumption.
- Article number of the 20% exemption; official consolidated Income Tax Law not opened.
