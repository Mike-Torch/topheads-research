# Canada (CA) — Toronto, Ontario — tax year 2026

Currency: CAD. FX: 1 USD = 1.4296 CAD (Bank of Canada daily average exchange rate FXUSDCAD, 24 Nov 2026). Source: https://www.bankofcanada.ca/valet/observations/FXUSDCAD/json?start_date=2026-11-18&end_date=2026-11-25 (read with curl) — VERIFIED. Cross-check: BoE 23 Nov 1.8718 CAD/GBP ÷ 1.3025 = 1.4371 vs BoC 23 Nov 1.4369.

## Parameter table
| parameter | value | source URL | status | note |
|---|---|---|---|---|
| Federal income tax rates (ITA s.117(2)) | 14% / 20.5% / 26% / 29% / 33% on base thresholds $57,375 / 114,750 / 177,882 / 253,414, indexed annually | https://laws-lois.justice.gc.ca/eng/acts/I-3.3/section-117.html (Justice Laws, official consolidated ITA) | VERIFIED (read with curl; canada.ca/CRA unreachable) | lowest rate 14% in the statute text |
| Federal brackets 2026 | 14% to $58,523; 20.5% to 117,045; 26% to 181,440; 29% to 258,482; 33% above | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html (CRA T4032, effective 1.1.2026) ; https://taxsummaries.pwc.com/canada/individual/taxes-on-personal-income | VERIFIED | consistent with ITA base × 1.020 indexation |
| Federal basic personal amount 2026 | $16,452 max / $14,829 min; additional part clawed back between net income 181,440 and 258,482 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html ; EY PDF (note 7) | VERIFIED (max/min, CRA); clawback range from ITA s.118(1.1) + bracket thresholds | statute structure: https://laws-lois.justice.gc.ca/eng/acts/I-3.3/section-118.html |
| Federal spouse amount | = basic personal amount, reduced by the spouse's income (PwC: "Married 2,076 to 2,303"; EY: spousal credit reduced when spouse's income over $0) | PwC https://taxsummaries.pwc.com/canada/individual/other-tax-credits-and-incentives ; EY PDF above | SECONDARY | P2 spouse income 0 → full amount |
| Canada employment amount | $1,501, max credit $210.14 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html | VERIFIED | |
| CPP/EI base credit | 14% of base CPP contributions + EI premiums (max credit $650); enhanced and additional CPP contributions are deductible | PwC credits page; https://taxsummaries.pwc.com/canada/individual/other-taxes | SECONDARY | |
| CPP 2026 | basic exemption $3,500; YMPE $74,600; 5.95% (base 4.95% + first additional 1.00%), max $4,230.45 each for employee and employer; CPP2 4% between YMPE and YAMPE $85,000, max $416 → total $4,646.45; self-employed double ($9,292.90) | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html | VERIFIED | |
| EI 2026 | employee 1.63%, maximum insurable earnings $68,900, max premium $1,123.07; employer 2.282% (1.4×), max $1,572.30 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html | VERIFIED | |
| Ontario brackets 2026 | 5.05% to $53,891; 9.15% to 107,785; 11.16% to 150,000; 12.16% to 220,000; 13.16% above | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html (CRA T4032ON, effective 1.1.2026) | VERIFIED | also consistent with the EY combined table |
| Ontario basic personal amount 2026 | $12,989 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html | VERIFIED | |
| Ontario spouse amount 2026 | ≈ $11,031 (credit 869 at top surtax: 869 / 1.56 / 0.0505), reduced when spouse's income > $1,103 | EY PDF (credits page) | SECONDARY (derived, ±$1) | P2 |
| Ontario surtax 2026 | 20% of Ontario tax over $5,818 + 36% of Ontario tax over $7,446 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html | VERIFIED | |
| Ontario non-refundable credit rate | 5.05% (CPP/EI credit 7.88% incl. top surtax = 5.05 × 1.56) | EY PDF | SECONDARY | no Ontario employment credit |
| Ontario Health Premium | $0 to $20,000; lesser of $300 or 6% over 20,000 (to 36,000); lesser of $450 or 300 + 6% over 36,000 (to 48,000); lesser of $600 or 450 + 25% over 48,000 (to 72,000); lesser of $750 or 600 + 25% over 72,000 (to 200,000); lesser of $900 or 750 + 25% over 200,000 | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html ; https://www.ontario.ca/page/health-premium | VERIFIED | counted as provincial income tax (collected as part of Ontario income tax) |
| Ontario low-income credits | LIFT credit max $875 single, reduced by 5% of net income over $32,500 → 0 for all profiles; Ontario tax reduction $300 basic → 0 at these incomes | EY PDF notes 6–7 (credits page) | SECONDARY | |
| Toronto local income tax | none (provincial tax only; Toronto levies property and land-transfer taxes) | PwC individual other-taxes | SECONDARY | |
| Employer Health Tax (Ontario) | 1.95% of total Ontario remuneration for payrolls over $400,000; eligible private employers with payroll < $5M exempt on the first $1,000,000 | https://www.ontario.ca/document/employer-health-tax-eht | VERIFIED (read with curl) | MODEL: large employer (payroll > $5M) → 1.95% on the full salary, no exemption. For a small eligible employer the marginal EHT would be 0 (P1 $100k: −CAD 2,788) |
| Canada Child Benefit, benefit year July 2026 – June 2027 | max $6,883 per child aged 6–17 ($8,157 under 6); AFNI thresholds $38,237 / $82,847; two children: reduction 13.5% of AFNI over 38,237, above 82,847: $6,022 + 5.7% of the excess. P2 (AFNI 141,833): 13,766 − 9,384.20 = C$4,381.80 | https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit/how-much.html ; statute structure https://laws-lois.justice.gc.ca/eng/acts/I-3.3/section-122.61.html | VERIFIED | based on 2025 AFNI in practice; modelled with the same income. Used for the whole of 2026 (Jan–Jun 2026 amounts not checked) |
| Canada Child Benefit — who can get it | parent or spouse must be a citizen, permanent resident, protected person, or a temporary resident who has lived in Canada for the previous 18 months and holds a valid permit in the 19th month; resident for tax purposes; lives with and cares for the child | https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit-overview/canada-child-benefit-before-you-apply.html | VERIFIED | a family arriving on a work permit gets no CCB for the first 18 months → P2 relocation case: benefit 0, state share 35.0% (calc) |
| Ontario Child Benefit | up to $1,760 per child, for "low-income to moderate-income families" | https://www.ontario.ca/page/ontario-child-benefit | VERIFIED (max) | phase-out not verified; assumed 0 at ~CAD 140k family income (UNVERIFIED) |
| HST Ontario | 13% = GST 5% (ETA s.165(1)) + Ontario 8% (ETA Schedule VIII) | https://laws-lois.justice.gc.ca/eng/acts/E-15/FullText.html (current to 2026-10-29); PwC: Ontario HST 13% | VERIFIED | |
| HST food | basic groceries zero-rated (ETA Sch. VI Part III s.1: food for human consumption except alcohol, carbonated drinks, certain juices, snacks, etc.) | ETA full text | VERIFIED | basket food at 0% (taxable snacks/drinks not quantified) |
| HST residential rent | exempt: lease of a residential unit for occupancy as a residence for at least one month (ETA Sch. V Part I s.6) | ETA full text | VERIFIED | → 0 |
| HST exempt services | most health care, educational and financial services exempt | PwC individual other-taxes | SECONDARY | insurance not named on the opened page; bucket 0 anyway |
| P4: HST registration | small-supplier threshold CAD 30,000; "most exports of goods and services" zero-rated | PwC individual other-taxes | SECONDARY | P4 must register (revenue > 30,000) but services to foreign clients are zero-rated → no HST on his sales (assumption: exported services qualify) |
| P4: self-employed CPP | both halves: up to $9,292.90; deduct half of base + all enhanced/additional; rest gets the credit; no EI unless opted in | PwC individual other-taxes | SECONDARY | |
| P3: special regime | none: no reduced tax rate or exemption for new arrivals on Canadian employment income; only a cost-base step-up for capital gains on assets held on arrival | https://taxsummaries.pwc.com/canada/individual/income-determination | SECONDARY (absence inferred: no regime described in the PwC individual summary) | P3 = P1 |
| Tax residence | residential ties (dwelling, spouse/dependants); deemed resident if sojourning 183+ days in a calendar year; part-year residents taxed on worldwide income for the resident period | https://taxsummaries.pwc.com/canada/individual/residence ; PIT page | SECONDARY | |
| Worldwide taxation | "Individuals resident in Canada are subject to Canadian income tax on worldwide income" | PwC PIT page | SECONDARY | |
| DTT with Russia | CA–RU agreement of 05.10.1995: Russia suspended arts. 5–22, 24, 28 and the Protocol (598-FZ, item 16) | https://www.consultant.ru/document/cons_doc_LAW_464788/ ; https://pravo.ru/news/247940/ | SECONDARY | |

## Method notes and assumptions
- Sources: CRA T4032 / T4032ON payroll tables effective 1.1.2026 (federal and Ontario brackets, BPAs, surtax, Ontario Health Premium, CPP/CPP2, EI) and the CRA CCB pages were opened in the independent check of 25.11.2026; Justice Laws (ITA, Excise Tax Act), ontario.ca and Bank of Canada were opened by the researcher. PwC / EY / KPMG remain as cross-checks; the Ontario spouse amount (≈ 11,031) is still derived from EY.
- Tax year 2026 (calendar). Toronto has no municipal income tax.
- Employer layer: CPP (= employee), EI 1.4 × employee premium, Ontario Employer Health Tax 1.95% assuming a large employer (Ontario payroll > $5M, no $1M exemption). Small eligible employers pay no EHT on the first $1M of payroll (for one more hire their marginal EHT is usually 0). WSIB workplace-insurance premiums (mandatory in most industries, rate by industry) are not included — insurance-type, not verified.
- Employee layer: CPP 5.95% to YMPE $74,600 (after $3,500 exemption) + CPP2 4% to YAMPE $85,000; EI premium (max $1,123.07). Enhanced/additional CPP is deducted from income; base CPP and EI get 14% federal and 5.05% Ontario credits.
- Income tax: federal (national) and Ontario (local column: basic tax + 20%/36% surtax + Ontario Health Premium, which is collected as part of Ontario income tax). Credits: basic personal (federal BPA clawed back above $181,440), Canada employment amount, CPP/EI; P2 spouse amounts. No joint filing in Canada.
- P2: spouse with no income → federal spouse amount = BPA, Ontario spouse amount ≈ $11,031 (derived). Children: no federal/Ontario non-refundable child credit modelled. Canada Child Benefit is income-tested; this family qualifies: benefit year July 2026 – June 2027 amounts (CRA), 2 × 6,883 − (6,022 + 5.7% × (141,833 − 82,847)) = C$4,381.80, counted as negative tax. A newcomer family qualifies only after the status/residency condition (temporary resident: 18 months in Canada and a valid permit in the 19th month) — before that the benefit is 0 and P2 state share is 35.0% instead of 32.3%. Ontario Child Benefit assumed 0 (low/moderate income only; phase-out not verified). GST/HST credit not modelled (income-tested, presumably 0 at this income — not verified).
- P3: no special regime → P3 = P1.
- P4: sole proprietor, no simplified regime; tax on profit (revenue − 10%). CPP both halves (max $9,292.90), deduction of half the base + all enhanced, credit on the other half of base; no EI. Must register for HST above $30,000 but exported services are zero-rated → no HST on his sales (assumption). Immigration status needed to be self-employed (e.g. permanent residence or an open work permit) — not verified.
- VAT basket: rent exempt (ETA Sch. V Pt I s.6) → 0; basic groceries zero-rated → 0; other 40% at HST 13% → 13/113; exempt services 0. HST = 4.602% of spending.
- Non-tax mandatory payments: none. Health care (OHIP) is financed from taxes (including the Ontario Health Premium and EHT, which are taxes and counted above). CPP is a statutory payroll contribution and is counted as a contribution (tax-like), like other countries' state pension contributions.

## Results (CA model output; rerun 25.11.2026 after the independent check)
P3_100k/200k/400k = P1_100k/200k/400k (no regime).

FX 1.4296 CAD per USD (2026-11-24); VAT (HST) share of spending 4.602%
| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k | P4_100k |
|---|---|---|---|---|---|---|
| Gross (P4: revenue) | C$71,480 / $50,000 | C$142,960 / $100,000 | C$285,920 / $200,000 | C$571,840 / $400,000 | C$142,960 / $100,000 | C$142,960 / $100,000 |
| Employer contributions (CPP+EI+EHT) | C$7,011 / $4,904 | C$9,006 / $6,300 | C$11,794 / $8,250 | C$17,370 / $12,150 | C$9,006 / $6,300 | C$0 / $0 |
| Employer cost | C$78,491 / $54,904 | C$151,966 / $106,300 | C$297,714 / $208,250 | C$589,210 / $412,150 | C$151,966 / $106,300 | C$142,960 / $100,000 |
| Employee contributions (CPP+EI) | C$5,168 / $3,615 | C$5,770 / $4,036 | C$5,770 / $4,036 | C$5,770 / $4,036 | C$5,770 / $4,036 | C$9,293 / $6,500 |
| Income tax federal | C$7,568 / $5,294 | C$23,472 / $16,418 | C$65,022 / $45,482 | C$159,375 / $111,482 | C$21,168 / $14,807 | C$18,914 / $13,230 |
| Income tax Ontario (incl. surtax, health premium) | C$3,986 / $2,788 | C$13,383 / $9,361 | C$41,535 / $29,054 | C$100,233 / $70,113 | C$12,514 / $8,753 | C$10,173 / $7,116 |
| Child benefit (CCB 2026-27) | C$0 / $0 | C$0 / $0 | C$0 / $0 | C$0 / $0 | C$4,382 / $3,065 | C$0 / $0 |
| Net take-home | C$54,758 / $38,303 | C$100,336 / $70,185 | C$173,594 / $121,428 | C$306,462 / $214,369 | C$107,890 / $75,469 | C$90,284 / $63,153 |
| HST on spending | C$2,520 / $1,763 | C$4,617 / $3,230 | C$7,988 / $5,588 | C$14,103 / $9,865 | C$4,965 / $3,473 | C$4,155 / $2,906 |
| Total to the state | C$26,253 / $18,364 | C$56,248 / $39,345 | C$132,109 / $92,410 | C$296,850 / $207,646 | C$49,041 / $34,304 | C$42,535 / $29,753 |
| Net after HST | C$52,238 / $36,540 | C$95,719 / $66,955 | C$165,605 / $115,840 | C$292,359 / $204,504 | C$102,925 / $71,996 | C$86,129 / $60,247 |
| Non-tax mandatory | C$0 / $0 | C$0 / $0 | C$0 / $0 | C$0 / $0 | C$0 / $0 | C$0 / $0 |
| State share of employer cost | 33.5% | 37.0% | 44.4% | 50.4% | 32.3% | 29.8% |
| Net as share of gross | 76.6% | 70.2% | 60.7% | 53.6% | 75.5% | 63.1% |

Detail (CAD):
P1_50k {"CPP_ee_base": 3365.01, "CPP_ee_enhanced": 679.8, "EI_ee": 1123.07, "CPP_er": 4044.81, "EI_er": 1572.3, "EHT_er": 1393.86, "taxable_income": 70800.2, "fed_before_credits": 10710.05, "fed_credits": 3141.75, "federal_tax": 7568.29, "bpa_used": 16452, "on_before_credits": 4268.69, "on_credits": 882.59, "on_basic_tax": 3386.09, "on_surtax": 0.0, "ohp": 600, "ontario_total": 3986.09, "CCB": 0.0}
P1_100k {"CPP_ee_base": 3519.45, "CPP_ee_enhanced": 1127.0, "EI_ee": 1123.07, "CPP_er": 4646.45, "EI_er": 1572.3, "EHT_er": 2787.72, "taxable_income": 141833.0, "fed_before_credits": 26635.11, "fed_credits": 3163.37, "federal_tax": 23471.74, "bpa_used": 16452, "on_before_credits": 11452.55, "on_credits": 890.39, "on_basic_tax": 10562.16, "on_surtax": 2070.65, "ohp": 750, "ontario_total": 13382.81, "CCB": 0.0}
P1_200k {"CPP_ee_base": 3519.45, "CPP_ee_enhanced": 1127.0, "EI_ee": 1123.07, "CPP_er": 4646.45, "EI_er": 1572.3, "EHT_er": 5575.44, "taxable_income": 284793.0, "fed_before_credits": 67957.74, "fed_credits": 2936.15, "federal_tax": 65021.59, "bpa_used": 14829, "on_before_credits": 29402.75, "on_credits": 890.39, "on_basic_tax": 28512.36, "on_surtax": 12122.76, "ohp": 900.0, "ontario_total": 41535.12, "CCB": 0.0}
P1_400k {"CPP_ee_base": 3519.45, "CPP_ee_enhanced": 1127.0, "EI_ee": 1123.07, "CPP_er": 4646.45, "EI_er": 1572.3, "EHT_er": 11150.88, "taxable_income": 570713.0, "fed_before_credits": 162311.34, "fed_credits": 2936.15, "federal_tax": 159375.19, "bpa_used": 14829, "on_before_credits": 67029.82, "on_credits": 890.39, "on_basic_tax": 66139.43, "on_surtax": 33193.92, "ohp": 900.0, "ontario_total": 100233.35, "CCB": 0.0}
P2_100k {"CPP_ee_base": 3519.45, "CPP_ee_enhanced": 1127.0, "EI_ee": 1123.07, "CPP_er": 4646.45, "EI_er": 1572.3, "EHT_er": 2787.72, "taxable_income": 141833.0, "fed_before_credits": 26635.11, "fed_credits": 5466.65, "federal_tax": 21168.46, "bpa_used": 16452, "on_before_credits": 11452.55, "on_credits": 1447.46, "on_basic_tax": 10005.1, "on_surtax": 1758.69, "ohp": 750, "ontario_total": 12513.79, "CCB": 4381.8}
P4_100k {"revenue": 142960.0, "costs": 14296.0, "profit": 128664.0, "CPP_self_total": 9292.9, "CPP_deduction": 5773.45, "taxable_income": 122890.55, "fed_before_credits": 21710.07, "fed_credits": 2796.0, "federal_tax": 18914.07, "bpa_used": 16452, "on_before_credits": 9338.58, "on_credits": 833.68, "on_basic_tax": 8504.9, "on_surtax": 918.58, "ohp": 750, "ontario_total": 10173.48}

Comp Check employee-side rate (federal + Ontario tax incl. surtax and OHP + CPP + EI) / gross:
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| standard | 23.39% | 29.82% | 35.37% | 39.29% | 44.03% | 47.83% | 50.68% |

Cross-check vs EY 2026 Ontario combined table (tax after basic personal credits, no other credits, no OHP):
| taxable income | EY basic tax | this engine | diff |
|---|---|---|---|
| 53,892 | 7,307 | 7,307 | +0 |
| 94,902 | 19,166 | 19,166 | -0 |
| 117,046 | 26,570 | 26,570 | +0 |
| 150,001 | 40,876 | 40,876 | +0 |
| 181,441 | 55,014 | 55,015 | +1 |
| 220,001 | 73,625 | 73,625 | +0 |
| 258,483 | 92,798 | 92,799 | +1 |

### Comp Check anchors vs topheads.ai Comp Check (compcheck_rates.json, key "toronto")
| gross USD | 50k | 100k | 150k | 200k | 300k | 500k | 1000k |
|---|---|---|---|---|---|---|---|
| this research | 23.39% | 29.82% | 35.37% | 39.29% | 44.03% | 47.83% | 50.68% |
| Comp Check now | 37.65% | 37.65% | 37.65% | 40.87% | 45.09% | 48.47% | 51.00% |
| diff (pp) | -14.3 | -7.8 | -2.3 | -1.6 | -1.1 | -0.6 | -0.3 |

Comp Check applies a flat 37.65% up to $150k; the real Toronto employee burden is 23.4% at $50k and 29.8% at $100k. Above $200k the two converge (within 1.6 pp). P3 regime: none.

## Relocation notes
- Residence: facts-and-circumstances test (dwelling, spouse/dependants, social and economic ties); a non-resident who sojourns 183+ days in a calendar year is deemed resident for the whole year (PwC, SECONDARY).
- Worldwide taxation of residents with foreign tax credits; part-year residents are taxed on worldwide income only for the resident period; new residents get a step-up in the cost base of assets held on arrival (PwC, SECONDARY). Salary from a foreign employer for work done in Toronto is employment income taxable in Canada (non-residents too are taxed on employment income from Canada — PwC).
- Russia treaty: the CA–RU agreement of 05.10.1995 is on the Russian suspension list; Russia suspended arts. 5–22, 24, 28 and the Protocol (598-FZ, item 16) — SECONDARY.
- Healthcare: OHIP, financed from provincial general revenue; the Ontario Health Premium ("helps fund Ontario's health services", ontario.ca) and EHT are part of it. Pension: CPP funded by the payroll contributions shown; Old Age Security from general revenue (not verified).

## Cross-check
- No official CRA calculator could be reached. Cross-checked the tax engine against the EY 2026 Ontario combined rate card ("basic tax" after basic personal credits at each bracket point): differences 0 to +$1 at all seven points (table above).
- Social contributions match PwC's 2026 maxima exactly: CPP employee 3,519.45 + 1,127.00 = $4,646.45; EI $1,123.07.
- P1 $100k (C$142,960): federal 23,472 + Ontario 13,383 (incl. surtax 2,071 and OHP 750) + CPP 4,646 + EI 1,123 = C$42,624 = 29.8% of gross.

## Open questions / unverified
- Ontario spouse amount 2026 (≈ 11,031, derived from EY; not on T4032ON).
- CCB for January–June 2026 (benefit year 2025–26) not checked; the 2026–27 amounts are used for the whole year.
- Ontario Child Benefit phase-out, GST/HST credit.
- WSIB premiums; P4 work-permit route and zero-rating of his specific services.

## Corrections after independent check (25.11.2026)
- P2 Canada Child Benefit: C$1,696 (lower bound from unindexed statute) → C$4,381.80, benefit year July 2026 – June 2027: max $6,883 per child 6–17, thresholds 38,237 / 82,847, reduction 6,022 + 5.7% above 82,847 — https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit/how-much.html. P2 total to the state $36,097 → $34,304; state share 34.0% → 32.3%; net $73,590 → $75,469.
- Added the CCB status rule for newcomers (temporary resident: 18 months in Canada and a valid permit in the 19th month) — https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit-overview/canada-child-benefit-before-you-apply.html. Relocation case without CCB: P2 state share 35.0%.
- Canada employment amount $1,500 → $1,501 (CRA T4032) — federal tax −C$0.14.
- Upgraded to VERIFIED with CRA T4032 / T4032ON (effective 1.1.2026): federal and Ontario brackets, BPAs, Ontario surtax, Ontario Health Premium bands, CPP/CPP2 (YMPE, YAMPE no longer derived), EI rate and MIE — https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html ; https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html.
- P1, P3 and Comp Check anchors unchanged (to the cent, except the C$0.14 CEA effect).

## Checked against the primary source (25.11.2026), canada.ca
| Parameter | Official source opened | Result |
|---|---|---|
| Federal 2026: 14% to 58,523; 20.5% to 117,045; 26% to 181,440; 29% to 258,482; 33% above | https://www.canada.ca/en/revenue-agency/services/tax/individuals/tax-rates-brackets/current-year.html | matches the CA model → VERIFIED |
| Ontario 2026: 5.05% to 53,891; 9.15% to 107,785; 11.16% to 150,000; 12.16% to 220,000; 13.16% above | same page, Ontario section | matches → VERIFIED |
| CPP 2026: YMPE 74,600, exemption 3,500, rate 5.95%, max 4,230.45 (employee) | https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/payroll/payroll-deductions-contributions/canada-pension-plan-cpp/cpp-contribution-rates-maximums-exemptions.html | matches → VERIFIED |
| EI 2026: max insurable 68,900, 1.63%, max employee 1,123.07, employer 1,572.30 | https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/payroll/payroll-deductions-contributions/employment-insurance-ei/ei-premium-rates-maximums.html | matches → VERIFIED |
| CPP2 ceiling (YAMPE) 85,000 | page not found at the guessed address | still SECONDARY |
