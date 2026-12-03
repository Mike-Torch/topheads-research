# Turkey (TR) — Istanbul — tax burden 2026

- Country: Türkiye; city of calculation: Istanbul (no local income tax in Turkey)
- Currency: TRY
- FX: 1 USD = TRY 50.5376 (CBRT indicative rate, ForexBuying, 24.11.2026, bulletin 2026/221; ForexSelling 50.6286). Source: https://www.tcmb.gov.tr/kurlar/202611/24112026.xml (downloaded with curl; the web page returned a site error). Cross-check via ECB: 55.5029 TRY/EUR ÷ 1.0963 USD/EUR = 50.627. VERIFIED

## Parameter table
| parameter | value | source URL | status | note |
|---|---|---|---|---|
| Income tax brackets 2026, employment income (GVK art. 103) | 15% to TRY 190,000; 20% to 400,000 (28,500 + 20%); 27% to 1,500,000 (70,500 + 27%); 35% to 5,300,000 (367,500 + 35%); 40% above (1,697,500 + 40%) | https://taxsummaries.pwc.com/turkey/individual/taxes-on-personal-income | SECONDARY | last reviewed 09.09.2026; annual cumulative wage base |
| Income tax brackets 2026, non-employment income | as above but the 27% band ends at TRY 1,000,000 (232,500 + 35% to 5,300,000; 1,737,500 + 40% above) | same | SECONDARY | used for P4 |
| Local income tax | none ("There are no local taxes on personal income in Turkey") | same | SECONDARY | |
| Scope for residents | worldwide income; a foreign-income exemption regime for certain individuals introduced by Law No. 7582 | same | SECONDARY | see P3 |
| FX TRY per USD | 50.5376 (ForexBuying, 24.11.2026) | https://www.tcmb.gov.tr/kurlar/202611/24112026.xml | VERIFIED | downloaded (curl); selling 50.6286 |
| SSC base limits 2026 (monthly) | floor TRY 33,030.00, ceiling TRY 297,270.00 (from 1.1.2026) | https://taxsummaries.pwc.com/turkey/individual/other-taxes | SECONDARY | last reviewed 09.09.2026; ceiling = 9 × floor; annual ceiling 3,567,240 |
| SSC employee | 14% (pension + health) + unemployment 1% = 15% up to ceiling | same | SECONDARY | component split (9% pension, 5% health) not shown by PwC — UNVERIFIED |
| SSC employer | 21.75% (short-term 2.25 + pension MYÖ 12 + health GSS 7.5) + unemployment 2% = 23.75% up to ceiling (main case, no incentive) | https://www.resmigazete.gov.tr/eskiler/2025/12/20251219-1.htm (Law 7566, RG 19.12.2025, art. 23, in force January 2026) ; split: https://kpmgvergi.com/pratik-bilgiler/4/2 | VERIFIED (law) | CORRECTED 25.11.2026 (was 20.75% = 2025 rate); state adds 1% unemployment (not counted) |
| Employer SSC incentive | from January 2026: 2 points for non-manufacturing employers (21.75% → 19.75%), 5 points for manufacturing (→ 16.75%) | Law 7566 art. 23 (5510 art. 81(1)(ı) "dört" → "iki"), same URL ; https://kpmgvergi.com/pratik-bilgiler/4/2 | VERIFIED (law) | CORRECTED 25.11.2026 (was 4 points → 16.75%); conditions (e.g. no overdue SSC/tax debt) UNVERIFIED. Shown as a variant only |
| Gross minimum wage 2026 | TRY 33,030.00 per month (= SSC floor) | same | SECONDARY (inferred) | by law the SSC floor is the minimum wage — rule UNVERIFIED |
| Stamp tax on wages | 0.759% of gross salary (local payroll) | https://taxsummaries.pwc.com/turkey/individual/other-taxes ; https://taxsummaries.pwc.com/turkey/corporate/other-taxes | SECONDARY | self-filers: fixed filing fee TRY 1,189.50 for 2026 instead of stamp duty |
| Minimum-wage exemption (income tax and stamp tax on the minimum-wage portion of every wage) | income tax that would fall on the minimum wage (base 33,030 × 85% × 12) and stamp tax on 33,030 × 12 are exempt for all employees | GVK art. 23/18, DVK — NOT OPENED (gib.gov.tr blocked; PwC pages do not mention it) | UNVERIFIED | applied in the main calculation because it applies to every wage earner; variant without it is shown. Would be confirmed by GİB (Gelir Vergisi Kanunu md. 23/18) |
| Income tax base for wages | gross − employee SSC and unemployment contribution | not opened (GVK art. 63) | UNVERIFIED | standard payroll rule |
| Personal / family allowances | none ("There are no personal allowances in Turkey"); employees get no business deductions | https://taxsummaries.pwc.com/turkey/individual/deductions | SECONDARY | so P2 has no splitting, no child credits |
| Special regime for new residents (Law No. 7582) | individuals not resident or taxed in Turkey in the preceding 3 years: 20-year exemption of FOREIGN-SOURCE income (no declaration); inheritance transfers in the period at 1% | https://taxsummaries.pwc.com/turkey/individual/significant-developments ; https://taxsummaries.pwc.com/turkey/individual/income-determination | SECONDARY | does NOT cover salary from a Turkish employer for work in Turkey → P3 (local hire) = standard |
| Other wage exemptions (sector-specific) | Qualified Service Centers: part of salaries exempt up to 3× gross minimum wage (5× in Istanbul Financial Center / designated zones); technology-zone / R&D-centre wage exemptions exist | https://taxsummaries.pwc.com/turkey/individual/significant-developments | SECONDARY (QSC); technopark/R&D UNVERIFIED (not on PwC pages) | not computed (sector/employer specific) |
| VAT | 20% general; 10% (List II, incl. "basic food stuffs"); 1% (List I, e.g. some agricultural products); banking/insurance exempt (BITT instead) | https://taxsummaries.pwc.com/turkey/corporate/other-taxes | SECONDARY | basket uses 10% for food; some staples (e.g. bread) may be 1% — UNVERIFIED; residential rent by individuals assumed VAT-free — UNVERIFIED |
| Residence test | legal residence/intent to settle, or > 6 months in a calendar year (temporary-project exception) | https://taxsummaries.pwc.com/turkey/individual/residence | SECONDARY | |
| DTT with Russia | in force; Russia is in PwC's treaty list; Turkey is NOT among the 38 states of Russian Decree 585 (2023) | https://taxsummaries.pwc.com/turkey/individual/foreign-tax-relief-and-tax-treaties ; https://investmentpolicy.unctad.org/investment-policy-monitor/measures/4431/russian-Federation-partially-suspends-double-tax-treaties-with-38-countries | SECONDARY | foreign tax credit capped at Turkish tax on that income |

## Method notes and assumptions
- Calendar 2026 rules. Wage tax computed on the annual cumulative base (gross − 15% employee SSC/UI, SSC capped at TRY 297,270/month), wage tariff. Stamp tax 0.759% of gross is counted as part of "income tax" (it is a payroll tax withheld from the employee). Then the minimum-wage exemption is subtracted: the income tax on the minimum wage's own base (33,030 × 0.85 × 12 = 336,906 → TRY 57,881.20) and the stamp tax on 33,030 × 12 (TRY 3,008.37). This exemption is a rule I could not open (gib.gov.tr blocked, PwC does not describe it) — UNVERIFIED; the variant without it is shown below (it changes the P1 $100k tax by TRY 60,890 ≈ $1,205).
- No local income tax in Istanbul (or anywhere in Turkey).
- Employer charges INCLUDED: SSC 21.75% + unemployment 2% = 23.75% up to the ceiling (Law 7566, from January 2026). Main case WITHOUT the employer incentive; variant with the 2-point reduction for non-manufacturing employers (19.75%) shown. The state's own 1% unemployment share is not counted (it is not a charge on the employer or employee).
- Non-tax mandatory: none counted. General health insurance (GSS) is inside SSC. Auto-enrolment private pension (BES) allows opt-out → treated as voluntary (rule not verified).
- P2: separate taxation of each person, no personal or family allowances (PwC Deductions) → the earner pays the same as P1 $100k. No universal cash child benefit counted (none identified; UNVERIFIED — would be confirmed by the Ministry of Family and Social Services). Spouse and children are covered as dependants under the earner's GSS (not verified).
- P3: none for a locally hired newcomer. Law No. 7582 gives new residents (not resident or taxed in Turkey in the previous 3 years) a 20-year exemption of FOREIGN-source income only (PwC significant developments); a Turkish salary stays fully taxable. Sector regimes, not computed: technology development zones (Law 4691) — 100% wage income-tax exemption for R&D, design and software staff until 31.12.2028, cap 40× gross minimum wage; R&D centres (Law 5746) — 80–95% exemption, same cap; Qualified Service Centers — exemption up to 3× (5× in IFC/zones) gross minimum wage (PwC corporate incentives / significant developments, SECONDARY).
- P4: self-employed professional (serbest meslek), several foreign clients, 10% costs; non-employment tariff (27% band ends at TRY 1,000,000). Bağ-Kur (4/b) contributions are an ASSUMPTION (29.75% of the minimum base TRY 396,360 = TRY 117,917, deductible) — UNVERIFIED. A services-export deduction for certain services to non-residents (as far as I know 80%, GVK art. 89/13) is NOT applied and not verified — if it applies, P4 income tax would fall sharply. Filing fee TRY 1,189.50 instead of stamp duty (PwC). Exports of services are VAT-exempt. A work/residence permit for independent work is needed for a Russian citizen (not checked).
- VAT basket: rent 0 (assumed VAT-free for residential lets by individuals — UNVERIFIED); food at 10% (PwC: "basic food stuffs" in List II) → 10/110; other 20% → 20/120; 15% exempt bucket → 0 (note: in Turkey private health and education are not necessarily VAT-exempt; the brief's fixed basket sets this bucket to 0). Effective VAT = 8.030% of spending.

## Results (TR model output)
P3_100k/200k/400k = P1_100k/200k/400k (no general regime).

FX: 50.5376 TRY per USD; VAT share of spending = 8.030%
Minimum-wage exemption: tax base 336,906.00; income tax exempt 57,881.20; stamp exempt 3,008.37

| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k | P4_100k |
|---|---|---|---|---|---|---|
| Gross | ₺2,526,880 / $50,000 | ₺5,053,760 / $100,000 | ₺10,107,520 / $200,000 | ₺20,215,040 / $400,000 | ₺5,053,760 / $100,000 | ₺5,053,760 / $100,000 |
| Employer contributions | ₺600,134 / $11,875 | ₺847,220 / $16,764 | ₺847,220 / $16,764 | ₺847,220 / $16,764 | ₺847,220 / $16,764 | ₺0 / $0 |
| Employer cost | ₺3,127,014 / $61,875 | ₺5,900,980 / $116,764 | ₺10,954,740 / $216,764 | ₺21,062,260 / $416,764 | ₺5,900,980 / $116,764 | ₺5,053,760 / $100,000 |
| Employee contributions (P4: Bağ-Kur, assumed) | ₺379,032 / $7,500 | ₺535,086 / $10,588 | ₺535,086 / $10,588 | ₺535,086 / $10,588 | ₺535,086 / $10,588 | ₺117,917 / $2,333 |
| Income tax + stamp tax (national) | ₺552,536 / $10,933 | ₺1,401,504 / $27,732 | ₺3,422,300 / $67,718 | ₺7,542,024 / $149,236 | ₺1,401,504 / $27,732 | ₺1,434,353 / $28,382 |
| Local income tax | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 |
| Child benefits | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 |
| Net take-home | ₺1,595,312 / $31,567 | ₺3,117,170 / $61,680 | ₺6,150,134 / $121,694 | ₺12,137,930 / $240,176 | ₺3,117,170 / $61,680 | ₺2,996,114 / $59,285 |
| VAT on spending | ₺128,108 / $2,535 | ₺250,318 / $4,953 | ₺493,874 / $9,772 | ₺974,713 / $19,287 | ₺250,318 / $4,953 | ₺240,597 / $4,761 |
| Total to the state | ₺1,659,811 / $32,843 | ₺3,034,128 / $60,037 | ₺5,298,480 / $104,842 | ₺9,899,042 / $195,875 | ₺3,034,128 / $60,037 | ₺1,792,867 / $35,476 |
| Net after VAT | ₺1,467,203 / $29,032 | ₺2,866,851 / $56,727 | ₺5,656,260 / $111,922 | ₺11,163,217 / $220,889 | ₺2,866,851 / $56,727 | ₺2,755,517 / $54,524 |
| Non-tax mandatory | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 | ₺0 / $0 |
| State share of employer cost | 53.1% | 51.4% | 48.4% | 47.0% | 51.4% | 35.5% |
| Net as share of gross | 63.1% | 61.7% | 60.9% | 60.0% | 61.7% | 59.3% |

Detail (TRY):
P1_50k {"ssc_base": 2526880.0, "income_tax_base": 2147848.0, "income_tax": 536365.6, "stamp_tax": 16170.65, "min_wage_tax_exempt": 57881.2, "min_wage_stamp_exempt": 3008.37}
P1_100k {"ssc_base": 3567240.0, "income_tax_base": 4518674.0, "income_tax": 1366154.7, "stamp_tax": 35349.67, "min_wage_tax_exempt": 57881.2, "min_wage_stamp_exempt": 3008.37}
P1_200k {"ssc_base": 3567240.0, "income_tax_base": 9572434.0, "income_tax": 3348592.4, "stamp_tax": 73707.7, "min_wage_tax_exempt": 57881.2, "min_wage_stamp_exempt": 3008.37}
P1_400k {"ssc_base": 3567240.0, "income_tax_base": 19679954.0, "income_tax": 7391600.4, "stamp_tax": 150423.78, "min_wage_tax_exempt": 57881.2, "min_wage_stamp_exempt": 3008.37}
P2_100k {"ssc_base": 3567240.0, "income_tax_base": 4518674.0, "income_tax": 1366154.7, "stamp_tax": 35349.67, "min_wage_tax_exempt": 57881.2, "min_wage_stamp_exempt": 3008.37}
P4_100k {"profit": 4548384.0, "bagkur": 117917.1, "income_tax_base": 4430466.9, "income_tax": 1433163.42, "filing_fee": 1189.5}

Comp Check employee-side rate (income tax + stamp + employee SSC) / gross:
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| standard | 36.87% | 38.32% | 38.62% | 39.15% | 39.69% | 40.12% | 40.44% |
| without min-wage exemption | 39.28% | 39.52% | 39.42% | 39.76% | 40.09% | 40.36% | 40.56% |

Variants (P1 100k):
  with employer 2-point incentive (non-manufacturing, 2026): employer contrib ₺775,875 ($15,352); state share 50.8%
  without min-wage exemption: income+stamp tax ₺1,462,394; net $60,475; state share 52.4%

### Comp Check anchors vs topheads.ai Comp Check (compcheck_rates.json, key "istanbul")
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| this research | 36.87% | 38.32% | 38.62% | 39.15% | 39.69% | 40.12% | 40.44% |
| Comp Check now | 37.00% | 37.00% | 37.00% | 38.00% | 39.00% | 40.00% | 40.00% |
| diff (pp) | −0.1 | +1.3 | +1.6 | +1.2 | +0.7 | +0.1 | +0.4 |
Close. Comp Check's 15% "R&D / technology zone" and "free zone" regimes are sector-specific (only for qualifying R&D/software staff in technoparks / R&D centres); they are not a general newcomer regime. The 15% figure would be roughly the employee SSC only (income tax fully exempt) — not recomputed here.

## Relocation notes
- Tax residency: legal residence (domicile) or intention to settle, or more than 6 months in Turkey in a calendar year (people on temporary projects stay non-resident) — https://taxsummaries.pwc.com/turkey/individual/residence (SECONDARY).
- Scope: residents taxed on worldwide income — https://taxsummaries.pwc.com/turkey/individual/taxes-on-personal-income (SECONDARY). New residents who were not resident/taxed in Turkey in the previous 3 years can exempt foreign-source income for 20 years under Law No. 7582 (no declaration needed) — https://taxsummaries.pwc.com/turkey/individual/significant-developments (SECONDARY). So a remote salary from a FOREIGN employer: whether it is "foreign-source" when the work is physically done in Turkey is not clear from the PwC text — UNVERIFIED; normally employment income is sourced where the work is performed.
- DTT with Russia: in force (PwC treaty list); Turkey is not among the 38 states whose treaties Russia partly suspended in 2023 (UNCTAD list). Foreign tax credit capped at the Turkish tax on that income.
- Healthcare and state pension: financed through SSC (general health insurance GSS and pension insurance are inside the 14% / 21.75% rates), plus the state budget. Not paid separately.

## Cross-check
- No official Turkish calculator could be reached (gib.gov.tr blocked). Bracket check against PwC's cumulative amounts: our tariff gives TRY 70,500 at 400,000, 367,500 at 1,500,000, 1,697,500 at 5,300,000 (wage) and 232,500 at 1,000,000, 1,737,500 at 5,300,000 (non-wage) — identical to PwC.
- Hand check P1 $100k (TRY 5,053,760): SSC base capped at 3,567,240 → employee 535,086 (15%); tax base 4,518,674 → 367,500 + 35% × 3,018,674 = 1,424,035.90; minus min-wage exemption 57,881.20 → 1,366,154.70; stamp 0.759% × 5,053,760 − 3,008.37 = 35,349.67.

## Open questions
- Confirm the minimum-wage income-tax and stamp-tax exemption and its 2026 amount (GİB).
- Confirm that the 2026 gross minimum wage equals the SSC floor TRY 33,030.
- Bağ-Kur 2026 rate and base for a freelancer; services-export deduction (GVK 89/13) for P4.
- VAT rate on food (1% vs 10% items) and on residential rent.
- Any universal child benefit in 2026.

## Corrections after independent check (25.11.2026)
- Employer social security raised from 20.75% + 2% UI = 22.75% to **21.75% + 2% UI = 23.75%**: Law 7566 art. 23 raised the employer pension (MYÖ) share from 11% to 12% from January 2026 — https://www.resmigazete.gov.tr/eskiler/2025/12/20251219-1.htm (art. 23, entry into force art. 38(ç)); split 2.25 / 12 / 7.5 per https://kpmgvergi.com/pratik-bilgiler/4/2. Effect: employer contributions +TRY 35,672 (+$706) at P1/P2/P3 ≥ $100k (+$500 at $50k); P1_100k state share 51.1% → 51.4%; P2_100k 51.1% → 51.4%.
- Employer incentive variant: from 2026 it is 2 points for non-manufacturing (19.75%), 5 points only for manufacturing (Law 7566 art. 23) — was "4 points → 16.75%".
- Confirmed in the check (no number change): 2026 wage tariff (GVK Genel Tebliği Seri No 332, RG 31.12.2025: https://www.resmigazete.gov.tr/eskiler/2025/12/20251231M5-30.pdf); SSC floor 33,030 / ceiling 297,270 (SGK Genelge 2026/2; ×9 multiplier Law 7566 art. 24); no child benefit for children aged 6 and 10 (support only for children born from 2025, to age 5: https://aile.gov.tr/haberler/ekim-ayi-dogum-yardimi-odemeleri-hesaplara-yatirildi/).
- Employee-side Comp Check rates unchanged (employer rate only).


## Checked against the primary source (25.11.2026)
| Parameter | Official source opened | Result |
|---|---|---|
| 2026 wage tariff: 15% to 190,000; 20% to 400,000; 27% to 1,500,000 (wages); 35% to 5,300,000; 40% above | GİB, GVK art. 103 (332 Seri No.lu GVGT): https://gib.gov.tr/mevzuat/kanun/433/madde/6937 | matches the TR model → VERIFIED |
| Minimum-wage income-tax exemption (GVK art. 23/18): wage up to the monthly gross minimum wage less employee SSC and UI is exempt; tax on the excess computed with the exempt amount counted in the brackets, then the tax on the exempt part deducted | https://gib.gov.tr/mevzuat/kanun/433/madde/7000 | matches the method in the TR model → VERIFIED |
| SGK 2026 earnings floor TRY 33,030/month, ceiling TRY 297,270/month (9 × floor) | SGK "Prime Esas Kazanç Miktarları" 2026: https://www.sgk.gov.tr/Content/Post/2e0c9e1a-2cfe-4456-af10-49d3de0c58ba/Prime-Esas-Kazanc-Miktarlari-2026-01-14-10-35-39 | matches the TR model → VERIFIED |
