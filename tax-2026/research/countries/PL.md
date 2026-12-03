# Poland (PL) — Warsaw, 2026

- Country: Poland · City of calculation: Warsaw (no local income surtax in Poland) · Currency: PLN
- FX: 1 USD = 4.0819 PLN (NBP average rate, table 228/A/NBP/2026 of 24.11.2026). Source: https://api.nbp.pl/api/exchangerates/rates/a/usd/2026-11-20/2026-11-24/?format=json (web page). VERIFIED. Cross-check: ECB 23.11.2026 PLN 4.4588 / USD 1.0939 per EUR → 4.0761 PLN/USD (https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml).

## Parameter table

| parameter | value | source URL | status | note |
|---|---|---|---|---|
| FX PLN per USD | 4.0819 (24.11.2026, table 228/A/NBP/2026); 23.11: 4.0601 | https://api.nbp.pl/api/exchangerates/rates/a/usd/2026-11-20/2026-11-24/?format=json | VERIFIED | NBP official average rate |
| PIT scale (art. 27 PIT Act) | 12% of tax base minus 3,600 PLN (tax-reducing amount) up to 120,000 PLN; above: 10,800 PLN + 32% of the excess; tax-free amount 30,000 | https://taxsummaries.pwc.com/poland/individual/taxes-on-personal-income | SECONDARY (PwC, last reviewed 11.08.2026) | PwC sample calculation for 2026 uses the same (12% × 83,290 − 3,600 = 6,394.80): https://taxsummaries.pwc.com/poland/individual/sample-personal-income-tax-calculation. Official podatki.gov.pl blocked |
| Solidarity levy (danina solidarnościowa) | 4% on income above 1,000,000 PLN in the tax year; separate return by 30 April | same | SECONDARY | income = scale-taxed (and flat/business) income after deducting social ZUS — income definition UNVERIFIED at official text |
| Employee costs of earning (koszty uzyskania przychodu) | 250 PLN/month = 3,000/yr (one contract, local); 300/month = 3,600/yr for commuters | https://taxsummaries.pwc.com/poland/individual/deductions | SECONDARY | 3,000 used |
| Employee ZUS 2026 | pension 9.76%, disability 1.50% (both up to the annual cap), sickness 2.45% (no cap) = 13.71% | https://taxsummaries.pwc.com/poland/individual/sample-personal-income-tax-calculation ; https://taxsummaries.pwc.com/poland/individual/other-taxes | SECONDARY | deductible from the PIT base |
| Employer ZUS 2026 | pension 9.76%, disability 6.50% (both up to the cap), accident 1.67% (≤ 9 insured / foreign employers; 0.67–3.33% by sector for larger firms), Labour Fund (incl. Solidarity Fund) 2.45%, FGŚP 0.10% | same + https://taxsummaries.pwc.com/poland/corporate/other-taxes | SECONDARY | total 19.48–22.14% (PwC); 20.48% used (accident 1.67%). Above the cap the employer still pays accident + FP + FGŚP (PwC: 3.22–5.88%) |
| ZUS annual cap 2026 (pension + disability base) | 282,600 PLN | same | SECONDARY | = 30 × forecast average wage 9,420 PLN/month (relation not stated by PwC — calculation) |
| Health contribution (składka zdrowotna), employees | 9% of (gross − employee social ZUS), no cap, not deductible from tax for scale taxpayers | https://taxsummaries.pwc.com/poland/individual/other-taxes | SECONDARY | paid to the public health fund (NFZ) → treated as an employee social contribution (tax), as in OECD Taxing Wages practice |
| Health contribution, entrepreneurs | flat 19%: 4.9% of income, deductible up to 14,100 PLN (2026); scale: 9% of income, min 432.54 PLN/month (Feb 2026–Jan 2027); ryczałt: 498.35 / 830.58 / 1,495.04 PLN/month by revenue (≤60k / 60–300k / >300k) — PwC labels these "2023 values" | same | SECONDARY (ryczałt amounts stale: UNVERIFIED for 2026) | ryczałt: 50% of health contributions deductible from the tax base |
| Self-employed social ZUS | lump-sum on base = 60% of forecast average monthly wage; start-ups: 0 for first 6 months, then "preferential" for 24 months | same | SECONDARY | base 2026 = 0.60 × 9,420 = 5,652 PLN (calculation from the cap). Rates for the self-employed = sum of employee + employer rates (pension 19.52, disability 8.00) + accident 1.67 + Labour Fund 2.45 = 31.64%; sickness 2.45% voluntary, excluded — rates for the self-employed UNVERIFIED (inferred) |
| Lump-sum (ryczałt) rates | 12% for certain designated IT services; 14% for professionals (medicine, architecture, engineering, specialist design) | https://taxsummaries.pwc.com/poland/individual/income-determination | SECONDARY | |
| Flat tax for business (podatek liniowy) | 19% (option instead of the scale) | https://taxsummaries.pwc.com/poland/individual/taxes-on-personal-income | SECONDARY | |
| Joint filing of spouses (art. 6(2)-(3) PIT Act) | available to resident spouses married all year with joint property; tax = twice the tax on half of the joint income; also when one spouse has no income | https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf (consolidated PIT Act, Dz.U. 2026 poz. 592) | VERIFIED | CORRECTED status 25.11.2026 (method was UNVERIFIED) |
| Child relief (ulga na dzieci, art. 27f) | 92.67 PLN/month per child for 1st and 2nd child (1,112.04/yr each); 3rd 166.67/month; 4th+ 225/month; the 112,000 PLN (56,000 unmarried) income limit applies only to a taxpayer with ONE child (art. 27f(2)(1)) | https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf | VERIFIED | P2: 2 × 1,112.04 = 2,224.08 |
| "Rodzina 800+" (świadczenie wychowawcze) | 800.00 PLN per child per month, not means-tested (art. 5(1)); foreigners qualify with a residence card marked "dostęp do rynku pracy" (or Blue Card / ICT permit) living with the children in Poland (art. 1(2)(2)(c)-(e)), if professionally active in Poland in the previous month (art. 1(2a)); payment is suspended if the children's preschool/school obligation in Poland is not confirmed (art. 23(3a)) | https://api.sejm.gov.pl/eli/acts/DU/2026/508/text.pdf (consolidated act on state help in raising children, Dz.U. 2026 poz. 508) | VERIFIED | CORRECTED 25.11.2026: now INCLUDED in main P2 (19,200 PLN = 4,704 USD) |
| P3 "ulga na powrót" (art. 21(1)(152), (43), (44) PIT Act) | 85,528 PLN/yr of employment (and some business) income exempt for 4 consecutive years from the year of the move (or the next). Conditions, art. 21(43): (1) the move makes the person an unlimited-liability Polish resident; (2) no Polish residence in the 3 calendar years before the year of the move and in that year before the move; (3)(a) Polish citizenship, Karta Polaka, or citizenship of another EU/EEA state or Switzerland, OR (3)(b) continuous residence for that period in an EU/EEA state, Switzerland, Australia, Chile, Israel, Japan, Canada, Mexico, New Zealand, South Korea, the UK or the USA, or at least 5 calendar years of Polish residence before that period; (4) certificate of residence or other proof; (5) relief not used before | https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf | VERIFIED | CORRECTED 25.11.2026: a Russian citizen moving from Russia meets neither (3)(a) nor (3)(b) → P3 = P1; the "if eligible" computation is kept as a variant |
| VAT | 23% standard; 8% (pharma, passenger transport, social housing); 5% (books, journals, unprocessed and basic food); exempt: certain financial, insurance, education services | https://taxsummaries.pwc.com/poland/corporate/other-taxes | SECONDARY (11.08.2026) | basket: food 5% |
| VAT on residential rent | exempt | — | UNVERIFIED | would be confirmed by VAT Act art. 43(1)(36); rent bucket → 0 |
| Residency test | centre of personal or business interests (centre of vital interests) in Poland, or > 183 days in the tax year | https://taxsummaries.pwc.com/poland/individual/residence | SECONDARY | |
| Worldwide taxation | residents taxed on worldwide income; credit method (no DTT) or treaty exemption; abolition relief capped at 1,360 PLN | https://taxsummaries.pwc.com/poland/individual/foreign-tax-relief-and-tax-treaties | SECONDARY | PwC still lists Russia among DTT countries |
| Russia DTT | Poland–Russia Agreement of 22.05.1992: Russia suspended arts. 4–20 and 22 (Decree No. 585 of 08.08.2023, appendix item 1) | https://www.zakonrf.info/ukaz-prezident-rf-585-08082023/ | VERIFIED (decree text on legal-text site; official portal blocked) | art. 4 (residence) is also suspended |

Did not open: podatki.gov.pl, zus.pl, gov.pl (800+), assets.kpmg.com TIES-Poland. Only the NBP API (official) and PwC Worldwide Tax Summaries (SECONDARY) were reachable, so Polish tax parameters are SECONDARY.

## Method notes and assumptions
- FX 4.0819 PLN/USD (NBP). Warsaw: no local income surtax in Poland (municipalities get a share of PIT revenue, not an extra rate).
- Employer charges included (all statutory): pension 9.76% + disability 6.50% up to 282,600 PLN; accident 1.67% + Labour Fund 2.45% + FGŚP 0.10% on all pay = 20.48% below the cap. Not included: FEP (only for special-conditions jobs), PPK employer 1.5% (auto-enrolment with opt-out → not mandatory; UNVERIFIED).
- Employee: pension 9.76% + disability 1.50% up to the cap, sickness 2.45% uncapped, plus the health contribution 9% of (gross − social ZUS), uncapped. The health contribution goes to the public NFZ fund and is counted as an employee contribution (not a non-tax payment).
- PIT: base = gross − employee social ZUS − 3,000 costs; tax = 12% × base − 3,600 up to 120,000, then 10,800 + 32% of the excess; solidarity levy 4% of income above 1,000,000 PLN (hits only P1 USD 400k and the 500k/1M anchors).
- P2: joint filing with the non-earning spouse (2 × tax on half the base, art. 6(2)), child relief 2 × 1,112.04 PLN (no income limit for two children, art. 27f(2)(2)). Main figures INCLUDE the universal "Rodzina 800+" benefit (800 PLN × 2 children × 12 = 19,200 PLN = 4,704 USD, counted as negative tax): an employed foreigner with a work-based residence card qualifies (conditions in the parameter table). Without it the state share would be 46.5% — row P2_100k_without_800plus.
- P3: Poland has no newcomer regime open to a Russian citizen moving from Russia → P3 = P1 (standard rules). The relief for return ("ulga na powrót", art. 21(1)(152)) requires Polish/EU/EEA/Swiss citizenship or a Karta Polaka, or 3 years' continuous prior residence in the EU/EEA/Switzerland or one of 11 listed countries (art. 21(43), see table). For a person who does qualify (e.g. a Russian who lived 3 years in Israel, the UK or the EU before the move) it is computed as a variant (rows P3_*_ulga_if_eligible; JSON key p3_ulga_if_eligible): 85,528 PLN of salary exempt from PIT per year, ZUS and health unchanged, all ZUS assumed deductible from the taxed part (UNVERIFIED detail). Other regime: "ulga dla młodych" (under 26) — age-based, not computed.
- VAT basket: rent exempt (UNVERIFIED), food 5%, other 23%, exempt services 0 → 8.19% of net spending.
- P4: B2B sole trader (JDG). Main = podatek liniowy 19% (all inputs 2026-dated): social ZUS on the standard base 5,652 PLN/month (60% of 9,420) at 31.64% (pension 19.52 + disability 8.00 + accident 1.67 + Labour Fund 2.45; voluntary sickness excluded) = 21,460 PLN/yr; health 4.9% of income (16,950), of which 14,100 deductible; tax 19%. Alternative = ryczałt 12% for designated IT services (tax on revenue less social ZUS less 50% of health; costs not deductible) — cheaper (26.4% vs 30.2% of revenue to the state) but its health contribution uses PwC's stale 2023 amount (1,495.04 PLN/month for revenue > 300k) → UNVERIFIED for 2026. Start-up reliefs (6 months without social ZUS, 24 months preferential ZUS) not applied (steady state). Status for a Russian citizen: a residence permit that allows running a business in Poland and registration in CEIDG — not verified.

## Results (PL model output)
```
VAT share of spending: 0.0819
| profile | gross | employer_contrib | employer_cost | employee_zus | health | pit | levy | benefits | net | vat | total_to_state | state share of cost | net/gross |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P1_50k PLN | 204,095 | 41,799 | 245,894 | 27,981 | 15,850 | 27,796 | 0 | 0 | 132,467 | 10,854 | 124,281 | 50.5% | 64.9% |
| P1_50k USD | 50,000 | 10,240 | 60,240 | 6,855 | 3,883 | 6,810 | 0 | 0 | 32,452 | 2,659 | 30,447 | 50.5% | 64.9% |
| P1_100k PLN | 408,190 | 63,176 | 471,366 | 41,821 | 32,973 | 88,678 | 0 | 0 | 244,717 | 20,052 | 246,701 | 52.3% | 60.0% |
| P1_100k USD | 100,000 | 15,477 | 115,477 | 10,246 | 8,078 | 21,725 | 0 | 0 | 59,952 | 4,912 | 60,438 | 52.3% | 60.0% |
| P1_200k PLN | 816,380 | 80,402 | 896,782 | 51,822 | 68,810 | 216,099 | 0 | 0 | 479,649 | 39,302 | 456,435 | 50.9% | 58.8% |
| P1_200k USD | 200,000 | 19,697 | 219,697 | 12,696 | 16,857 | 52,941 | 0 | 0 | 117,506 | 9,628 | 111,819 | 50.9% | 58.8% |
| P1_400k PLN | 1,632,760 | 114,853 | 1,747,613 | 71,823 | 140,484 | 470,940 | 22,317 | 0 | 927,195 | 75,974 | 896,392 | 51.3% | 56.8% |
| P1_400k USD | 400,000 | 28,137 | 428,137 | 17,596 | 34,416 | 115,373 | 5,467 | 0 | 227,148 | 18,612 | 219,602 | 51.3% | 56.8% |
| P2_100k PLN | 408,190 | 63,176 | 471,366 | 41,821 | 32,973 | 58,854 | 0 | 19,200 | 293,742 | 24,069 | 201,694 | 42.8% | 72.0% |
| P2_100k USD | 100,000 | 15,477 | 115,477 | 10,246 | 8,078 | 14,418 | 0 | 4,704 | 71,962 | 5,897 | 49,412 | 42.8% | 72.0% |
| P3_100k PLN | 408,190 | 63,176 | 471,366 | 41,821 | 32,973 | 88,678 | 0 | 0 | 244,717 | 20,052 | 246,701 | 52.3% | 60.0% |
| P3_100k USD | 100,000 | 15,477 | 115,477 | 10,246 | 8,078 | 21,725 | 0 | 0 | 59,952 | 4,912 | 60,438 | 52.3% | 60.0% |
| P3_200k PLN | 816,380 | 80,402 | 896,782 | 51,822 | 68,810 | 216,099 | 0 | 0 | 479,649 | 39,302 | 456,435 | 50.9% | 58.8% |
| P3_200k USD | 200,000 | 19,697 | 219,697 | 12,696 | 16,857 | 52,941 | 0 | 0 | 117,506 | 9,628 | 111,819 | 50.9% | 58.8% |
| P3_400k PLN | 1,632,760 | 114,853 | 1,747,613 | 71,823 | 140,484 | 470,940 | 22,317 | 0 | 927,195 | 75,974 | 896,392 | 51.3% | 56.8% |
| P3_400k USD | 400,000 | 28,137 | 428,137 | 17,596 | 34,416 | 115,373 | 5,467 | 0 | 227,148 | 18,612 | 219,602 | 51.3% | 56.8% |
| P2_100k_without_800plus PLN | 408,190 | 63,176 | 471,366 | 41,821 | 32,973 | 58,854 | 0 | 0 | 274,542 | 22,496 | 219,321 | 46.5% | 67.3% |
| P2_100k_without_800plus USD | 100,000 | 15,477 | 115,477 | 10,246 | 8,078 | 14,418 | 0 | 0 | 67,258 | 5,511 | 53,730 | 46.5% | 67.3% |
| P3_100k_ulga_if_eligible PLN | 408,190 | 63,176 | 471,366 | 41,821 | 32,973 | 61,309 | 0 | 0 | 272,086 | 22,295 | 221,575 | 47.0% | 66.7% |
| P3_100k_ulga_if_eligible USD | 100,000 | 15,477 | 115,477 | 10,246 | 8,078 | 15,020 | 0 | 0 | 66,657 | 5,462 | 54,282 | 47.0% | 66.7% |
| P3_200k_ulga_if_eligible PLN | 816,380 | 80,402 | 896,782 | 51,822 | 68,810 | 188,730 | 0 | 0 | 507,018 | 41,545 | 431,309 | 48.1% | 62.1% |
| P3_200k_ulga_if_eligible USD | 200,000 | 19,697 | 219,697 | 12,696 | 16,857 | 46,236 | 0 | 0 | 124,211 | 10,178 | 105,664 | 48.1% | 62.1% |
| P3_400k_ulga_if_eligible PLN | 1,632,760 | 114,853 | 1,747,613 | 71,823 | 140,484 | 443,571 | 18,896 | 0 | 957,985 | 78,497 | 868,125 | 49.7% | 58.7% |
| P3_400k_ulga_if_eligible USD | 400,000 | 28,137 | 428,137 | 17,596 | 34,416 | 108,668 | 4,629 | 0 | 234,691 | 19,230 | 212,677 | 49.7% | 58.7% |

P4 freelancer (PLN / USD):
  podatek liniowy 19% (main)
    revenue               408,190      100,000
    costs                  40,819       10,000
    social_zus             21,460        5,257
    health                 16,950        4,152
    tax_base              331,811       81,288
    income_tax             63,044       15,445
    net                   265,918       65,146
    vat                    21,789        5,338
    total_to_state        123,243       30,192
    net_after_vat         244,128       59,808
    state share of revenue 30.2%, of revenue less costs 33.5%
  ryczałt 12% IT (health = stale 2023 value)
    revenue               408,190      100,000
    costs                  40,819       10,000
    social_zus             21,460        5,257
    health                 17,940        4,395
    tax_base              377,760       92,545
    income_tax             45,331       11,105
    net                   282,640       69,242
    vat                    23,159        5,674
    total_to_state        107,891       26,431
    net_after_vat         259,480       63,569
    state share of revenue 26.4%, of revenue less costs 29.4%

Comp Check employee-side rate (PIT + levy + employee ZUS + health 9%) / gross:
| USD | standard (= P3 for a Russian citizen) | ulga na powrót (only if eligible under art. 21(43)) | standard without health |
|---|---|---|---|
| 50,000 | 35.10% | 24.86% | 27.33% |
| 100,000 | 40.05% | 33.34% | 31.97% |
| 150,000 | 40.85% | 36.38% | 32.54% |
| 200,000 | 41.25% | 37.89% | 32.82% |
| 300,000 | 42.17% | 39.65% | 33.62% |
| 500,000 | 43.84% | 42.33% | 35.20% |
| 1,000,000 | 45.09% | 44.34% | 36.38% |

PwC sample replication: ZUS 13710.00 (PwC 13,710.00), base 83290.00 (PwC 83,290.00), tax 6394.80 (PwC 6,394.80), after child relief 4170.72 (PwC 4,171.00), health 7766.10 (PwC 7,766.10), employer 20480.00 (PwC 20,380.00 + FGSP 100)
```

"employee_zus" = social ZUS only; employee contributions in the JSON = social ZUS + health. "pit" excludes the solidarity "levy", the JSON income_tax includes it. Total to state = employer ZUS + employee ZUS + health + PIT + levy + VAT − benefits.

### Non-tax mandatory payments
None counted. PPK (employee capital plans, employer 1.5% / employee 2%) is auto-enrolment with the right to opt out, so not mandatory — UNVERIFIED (not opened).

## Comp Check anchors
See the table above. Comp Check holds 42.94% (USD 50k–150k) standard and 28.86% (50k) → 43.59% (1M) for ulga na powrót. Research: standard 35.1% (50k), 40.1% (100k), 40.9% (150k), 41.3% (200k), 45.1% (1M) incl. the 9% health contribution; without health 27.3%–36.4%. Comp Check is ~8 pp too high at USD 50k. Regime: none for a Russian citizen moving from Russia (JSON regime = null). Ulga na powrót only if eligible under art. 21(43): 24.9% (50k) → 44.3% (1M) (JSON regime_if_eligible); Comp Check should not offer it to Russians coming from Russia.

## Relocation notes
- Residency: centre of personal or business interests in Poland, or > 183 days in the tax year (SECONDARY, PwC). Residents are taxed on worldwide income; relief by credit or treaty exemption (SECONDARY).
- Salary from a foreign employer while living in Poland is taxable in Poland (worldwide principle); the foreign employer may need to register as a ZUS payer — UNVERIFIED detail.
- Treaty with Russia: Poland–Russia agreement of 22.05.1992; Russia suspended arts. 4–20 and 22 (Decree No. 585, item 1) — VERIFIED (decree text). PwC still lists Russia among Poland's treaty partners; unilateral credit under Polish law remains.
- Healthcare: financed by the 9% health contribution to NFZ (SECONDARY, PwC); pensions by ZUS pension/disability contributions.

## Cross-check
PwC Poland 2026 sample calculation (PLN 100,000 gross, two children; https://taxsummaries.pwc.com/poland/individual/sample-personal-income-tax-calculation) replicated by the PL model: ZUS 13,710.00, base 83,290.00, tax 6,394.80, health 7,766.10 — identical; tax after child relief 4,170.72 vs PwC 4,171.00 (PwC rounds to whole PLN). Employer cost 20,480 vs PwC 20,380: PwC's sample omits FGŚP 0.10% (which PwC's own other-taxes page includes in the 19.48–22.14% range). No official (podatki.gov.pl) calculator reachable.

## Open questions
- Verify at official sources: 2026 PIT/ZUS parameters, joint-filing method, child relief income limit, 800+ amount and universality, ulga na powrót conditions for non-Polish citizens, self-employed ZUS 2026 amounts and ryczałt health contribution 2026.

## Corrections after independent check (25.11.2026)
- P3: the relief for return is NOT available to the P3 profile. Art. 21(43)(3) PIT Act requires Polish citizenship, a Karta Polaka or EU/EEA/Swiss citizenship, or 3 years' continuous prior residence in the EU/EEA/Switzerland, Australia, Chile, Israel, Japan, Canada, Mexico, New Zealand, South Korea, the UK or the USA (or 5 earlier years in Poland) — https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf. P3_100k/200k/400k now equal P1 (P3_100k state share 47.0% → 52.3%); the "if eligible" figures are kept as a variant (rows P3_*_ulga_if_eligible, JSON p3_ulga_if_eligible). comp_check regime set to null; the old regime rates moved to regime_if_eligible (33.34% at $100k).
- P2: "Rodzina 800+" is universal and open to employed foreigners with a work-based residence card (art. 1(2)(2)(c)-(e), 1(2a), 5(1)) — https://api.sejm.gov.pl/eli/acts/DU/2026/508/text.pdf. Now included in the main P2: benefits 19,200 PLN ($4,704); P2_100k state share 46.5% → 42.8%; net 67,258 → 71,962 USD.
- Status upgrades, no number change: PIT scale, costs, joint filing (art. 6(2)), child relief (art. 27f), solidarity levy (art. 30h) — same PIT Act URL; ZUS cap 282,600 PLN — https://api.sejm.gov.pl/eli/acts/MP/2025/1206/text.pdf; ZUS rate totals (art. 22 social insurance act) — https://api.sejm.gov.pl/eli/acts/DU/2025/350/text.pdf.
- Comp Check standard rates unchanged (40.05% at $100k).

