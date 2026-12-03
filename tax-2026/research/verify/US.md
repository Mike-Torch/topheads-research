# Verification: United States (US) — NYC resident and Austin TX — checked 2026-11-25

Researcher file: countries/US.md (mostly VERIFIED by the researcher). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| Federal brackets 2026 single / MFJ | 10% to 12,400 … 37% over 640,600; MFJ 24,800 … 768,700 | identical (Rev. Proc. 2025-32 Tables 1 and 3) | https://www.irs.gov/irb/2025-45_IRB (curl) | OK |
| Standard deduction 2026 | 16,100 / 32,200 | 16,100 / 32,200 | same | OK |
| Child Tax Credit 2026 | 2,200; refundable 1,700 | 2,200; refundable 1,700 | same | OK |
| NY State brackets 2026, single | 3.9/4.4/5.15/5.4/5.9/6.85/9.65/10.3/10.9% at 8,500/11,700/13,900/80,650/215,400/1,077,550/5M/25M | identical — official 2026 rate schedule | https://www.tax.ny.gov/pdf/2026/inc/it2105i_2026.pdf (IT-2105-I 2026, p.10; curl) | OK — now VERIFIED from the 2026 schedule itself |
| NY State brackets 2026, MFJ | 17,150/23,600/27,900/161,550/323,200/2,155,350/5M/25M, same rates; "2026 assumed unchanged" | identical: 3.90% to 17,150; 669 + 4.40%; 953 + 5.15%; 1,174 + 5.40% to 161,550; 8,391 + 5.90% to 323,200; 17,928 + 6.85% to 2,155,350; 9.65%; 10.3%; 10.9% | same | OK — upgrade from "assumed" to VERIFIED |
| NY recapture 2026 | single (568.25, 2,046.30), (2,614.55, 30,171.40); MFJ (332.5, 807.75), (1,140.25, 3,070.40) — derived | official: single WS 8: 567 / 2,047; WS 9: 2,614 / 30,172; MFJ WS 2: 333 / 807; WS 3: 1,140 / 3,071; flat 5.90% (single, TI ≤ 215,400) / 5.40% (MFJ, TI ≤ 161,550) once NYAGI ≥ 157,650 | same | OK (≤ $1.25 rounding difference; use the official constants) |
| NY standard deduction / dependent exemption | 8,000 / 16,050; 1,000 per dependent | 8,000 / 16,050; $1,000 × dependents (2026) | same | OK |
| NYC resident rates 2026 | single 3.078/3.762/3.819/3.876% at 12k/25k/50k; MFJ at 21.6k/45k/90k | identical (2026 NYC schedule) | same | OK |
| NYC school tax credit | fixed 63 / 125 if income ≤ 250k; rate-reduction .171% then 21 (single) / 37 (MFJ) + .228%, ≤ 500k | identical in the 2026 instructions | same | OK — now 2026-verified (file said "assumed unchanged") |
| NY UI wage base 2026 | 17,600 (SECONDARY, EY) | "Current Rate (2026): $17,600"; from 2026 indexed to 18% of state average wage | https://dol.ny.gov/nys-45-quarterly-reporting (curl) | OK — upgrade to VERIFIED |
| NY UI new-employer rate 2026 | 4.1% (range 1.7–9.5%) | "New Employer rate: 4.1%", lowest 1.7%, highest 9.5% | https://dol.ny.gov/unemployment-insurance-rate-information (curl) | OK |
| MCTMT employer, Zone 1 | from 1.7.2025 by quarterly payroll: 0.055% / 0.115% / 0.60% / 0.895% (> $2.5M) (SECONDARY, EY) | Table 1b, quarters from 1.7.2025: ≤375k 0.055%; 375–437.5k 0.115%; 437.5k–2.5M 0.60%; > 2.5M 0.895%; employer subject only if MCTD payroll > $312,500 in the quarter | https://www.tax.ny.gov/bus/mctmt/emp.htm (curl) | OK — upgrade to VERIFIED |
| MCTMT self-employed | 0.60% Zone 1 over $150,000 net SE earnings (SECONDARY) | IT-2105-I 2026: no MCTMT if Zone 1 net SE earnings ≤ $150,000; rate 0.60% | IT-2105-I 2026 p.11 | OK — VERIFIED |
| FUTA credit reduction 2026 | only California 1.5% (UNVERIFIED, payroll.org) | DOL final list (updated 10.11.2026): California 1.5%; US Virgin Islands repaid → 0; no other state | https://oui.doleta.gov/unemploy/docs/final_credit_states_2026.xlsx (linked from https://oui.doleta.gov/unemploy/futa_credit.asp) | OK — upgrade to VERIFIED; NY and TX FUTA 0.6% |
| OASDI wage base, Medicare, Add. Medicare, TX UI, sales tax rates, PFL/DBL, ESCC | as in file (VERIFIED by researcher) | not re-opened (official URLs already in file; my calculation reproduces them) | — | not re-checked |
| Residential rent sales tax | none (UNVERIFIED) | not checked | — | still UNVERIFIED (low impact: basket rent is 0 anyway in most countries) |
| CTC for a newly arrived family | assumes parents and children have SSNs | not verified: whether dependants on H-4/L-2 visas can get an SSN valid for work (if not, the 2025-law CTC of $4,400 is lost; Schedule 8812 rule cited by the researcher) | — | UNCLEAR — add a relocation caveat or verify (P2 federal tax would rise by up to $4,400) |

## Recomputation (independent recalculation, official 2026 schedules incl. NY rounded table bases and official recapture constants)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| NYC P1 100k | 39,322.93 | 39,323.65 | +0.72 (NY table base 4,191 vs exact 4,190.10) | 35.97% | 35.97% | 0.00 |
| NYC P1 200k | 88,248.35 | 88,248.18 | −0.17 | 40.69% | 40.69% | 0.00 |
| NYC P2 100k | 27,307.11 | 27,306.86 | −0.25 | 24.98% | 24.98% | 0.00 |
| Austin P1 100k | 29,961.90 | 29,961.90 | 0 | 27.76% | 27.76% | 0.00 |
| Austin P1 200k | 67,967.02 | 67,967.02 | 0 | 31.67% | 31.67% | 0.00 |
| Austin P2 100k | 20,183.26 | 20,183.26 | 0 | 18.70% | 18.70% | 0.00 |
Non-tax mandatory NYC (PFL 411.91 + DBL 31.20 = 443.11) — same as file.

## Method / shape checks
- JSON uses `profiles_nyc` / `profiles_tx` and `comp_check_employee_rate_nyc/_tx` instead of one `profiles` block. The aggregator handles it, but it is a deviation from the brief's shape — keep, but say so in the file.
- `local_tax_usd` = NY State + NYC (both shown separately as `state_tax_usd`, `city_tax_usd`) — consistent with totals.
- Sales-tax basket per the brief's US rule (half of the 40% bucket; groceries exempt in NY and TX) — correct.
- Credits (CTC, ESCC) inside income tax, benefits 0 — correct (no universal cash child benefit).
- PFL and DBL shown as non-tax — reasoned and consistent with the brief.
- Employer charges at new-employer UI rates and large-employer MCTMT — stated assumptions.

## Required corrections
1. Upgrade to VERIFIED with official URLs: NY 2026 single and MFJ schedules, NYC schedule and school credit, recapture constants (IT-2105-I 2026), NY UI wage base $17,600 (dol.ny.gov), MCTMT rates (tax.ny.gov/bus/mctmt/emp.htm), FUTA 2026 credit reductions (DOL final list). Drop the RSM "no change for 2026" line — the 2026 IT-2105-I now proves the rates.
2. Replace the self-derived recapture constants with the official ones (567/2,047; 2,614/30,172; MFJ 333/807; 1,140/3,071) — cents-level change.
3. P2 relocation caveat: the federal CTC needs SSNs valid for work for the child and a parent; check whether a newly arrived family's children can get one (if not, up to +$4,400 federal tax). Not verified by me.
Verdict: OK — numbers reproduce to under $1; no material error found.
