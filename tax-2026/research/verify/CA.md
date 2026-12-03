# Verification: Canada (CA), Toronto — checked 2026-11-25

Researcher file: countries/CA.md (canada.ca was unreachable for the researcher; Big-4 + Justice Laws). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX CAD/USD | 1.4296 (BoC 24.11.2026) | 1.4296 for 2026-11-24 | https://www.bankofcanada.ca/valet/observations/FXUSDCAD/json?start_date=2026-11-24&end_date=2026-11-25 (curl) | OK |
| Federal brackets 2026 | 14% to 58,523; 20.5% to 117,045; 26% to 181,440; 29% to 258,482; 33% | identical (CRA T4032, effective 1.1.2026) | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032oc-jan/t4032oc-january-general-information.html | OK — upgrade to VERIFIED |
| Federal BPA 2026 | 16,452 max / 14,829 min | 16,452 max, 14,829 min | same | OK — VERIFIED |
| Canada employment amount | 1,500 (credit 210) | 1,501, credit max 210.14 | same | WRONG (trivial, $0.10) — use 1,501 |
| CPP 2026 | 5.95% (4.95+1.00) between 3,500 and YMPE 74,600 (derived); max 4,646.45 incl. CPP2 | 3,500 exemption; YMPE 74,600; 5.95%; max 4,230.45; CPP2 4% up to YAMPE 85,000, max 416 → 4,646.45 | same | OK — VERIFIED (YMPE/YAMPE no longer "derived") |
| EI 2026 | 1.63%, MIE 68,900 (derived), max 1,123.07; employer ×1.4 | employee 1.63%, employer 2.282%, MIE 68,900, max employee 1,123.07, employer 1,572.30 | same | OK — VERIFIED |
| Ontario brackets 2026 | 5.05/9.15/11.16/12.16/13.16% at 53,891/107,785/150,000/220,000 (derived from EY) | identical (CRA T4032ON effective 1.1.2026) | https://www.canada.ca/en/revenue-agency/services/forms-publications/payroll/t4032-payroll-deductions-tables/t4032on-jan/t4032on-january-general-information.html | OK — VERIFIED |
| Ontario BPA 2026 | ≈12,989 (derived) | 12,989 | same | OK — VERIFIED |
| Ontario surtax | 20% over 5,818; 36% over 7,446 | identical | same | OK — VERIFIED |
| Ontario Health Premium | bands from KPMG 2025 | identical schedule (0 ≤20k … 900 >200,600) | same | OK — VERIFIED |
| Ontario tax reduction | 300 basic → 0 at these incomes | 300 basic | same | OK |
| Ontario spouse amount | ≈11,031 (derived) | not on the T4032ON page | — | UNCLEAR (low impact: ±$100 changes tax by ~$5) |
| Canada Child Benefit, P2 | LOWER BOUND from unindexed statute: C$1,696 | July 2026–June 2027: max C$6,883 per child aged 6–17; thresholds 38,237 / 82,847; for 2 children reduction = 6,022 + 5.7% of AFNI over 82,847 → AFNI 141,833: 13,766 − 9,384.20 = **C$4,381.80** | https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit/how-much.html | WRONG — file understates the benefit by C$2,686 ($1,879) |
| CCB eligibility of a newcomer | not mentioned | parent/spouse must be citizen, PR, protected person, or a temporary resident who has lived in Canada for the previous 18 months and holds a valid permit in the 19th month | https://www.canada.ca/en/revenue-agency/services/child-family-benefits/canada-child-benefit-overview/canada-child-benefit-before-you-apply.html | ADD NOTE — a relocating family on a work permit gets no CCB for the first 18 months (P2 then = C$0 benefit, state share 35.0%) |
| EHT 1.95% (large employer), HST 13%, food zero-rated, rent exempt | as file | not re-opened (researcher opened ontario.ca and the ETA; EHT model choice is stated) | — | not re-checked |
| P3 none | none (PwC, absence inferred) | no evidence of a regime found; not re-checked | — | OK as stated |

## Recomputation (independent recalculation, FX 1.4296, all parameters from CRA T4032/T4032ON 2026 + CCB 2026–27)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 39,345.20 | 39,345.11 | −0.09 (CEA 1,501) | 37.01% | 37.01% | 0.00 |
| P1 200k | 92,409.72 | 92,409.62 | −0.10 | 44.37% | 44.37% | 0.00 |
| P2 100k | 36,096.87 | 34,304.20 | −1,792.67 (CCB $3,065.05 instead of $1,186.01, minus HST on the extra spending) | 33.96% | 32.27% | −1.69 |
| P2 100k, newcomer < 18 months (no CCB) | — | 37,228.21 | — | — | 35.02% | — |
Employee-side rate P1 100k: 29.82% (file 29.82%). Federal and Ontario engines agree with the file to the cent once the CEA is 1,501.

## Method / shape checks
- JSON shape OK; income_tax_usd = federal, local_tax_usd = Ontario (incl. surtax and OHP) — consistent with total.
- CCB counted as negative tax: right approach, wrong amount (unindexed statute used as lower bound).
- EHT on full salary (large-employer model) is a stated choice; ok.
- 2026 rules used; no mid-year change on the CRA pages.

## Required corrections
1. P2: replace CCB lower bound C$1,696 with C$4,381.80 (CRA, benefit year July 2026–June 2027, AFNI = taxable income 141,833). P2 total to state → $34,304, state share 32.3%, net $75,469.
2. Add the CCB status rule: a newcomer temporary resident qualifies only after 18 months in Canada (CRA "Who can apply"). Show P2 without CCB as the relocation case (35.0%).
3. Upgrade to VERIFIED with the CRA T4032 / T4032ON URLs: federal and Ontario brackets, BPAs, surtax, OHP, CPP/CPP2, EI (no longer "derived").
4. Canada employment amount 1,501 (not 1,500) — $0.10.
5. Ontario spouse amount 11,031 remains derived (not on T4032ON); keep flagged.
Verdict: tax engine correct; P2 benefit materially wrong (−1.7 pp).
