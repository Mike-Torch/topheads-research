# Verification: Singapore (SG) — checked 2026-11-25

Researcher file: countries/SG.md (marked PRELIMINARY). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX SGD/USD 24.11.2026 | 1.2899 (ECB cross 1.4141/1.0963) | ECB file: SGD 1.4141, USD 1.0963 on 2026-11-24 → 1.28988 | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml (downloaded) | OK as cross rate (MAS rate not yet tried — see below) |
| FX source | ECB cross (MAS not opened) | MAS API answered with a maintenance page; data.gov.sg daily USD series ends 2015-10-19 | https://eservices.mas.gov.sg/api/action/datastore/search.json (maintenance page); https://data.gov.sg/api/action/datastore_search?resource_id=d_046ff8d521a218d9178178cfbfc45c2c | UNCLEAR — keep ECB cross, but the .md/.json still call it a "PLACEHOLDER"/"1.30" in several places: fix the labels |
| Resident PIT rates YA 2024+ | 0/2/3.5/7/11.5/15/18/19/19.5/20/22/23/24% bands | identical table (first $1m → $199,150) | https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/tax-residency-and-tax-rates/individual-income-tax-rates | OK |
| Non-resident employment income | higher of 15% flat or resident rates | same | same | OK |
| CPF for Employment Pass holders | none (UNVERIFIED) | CPF Board: exempt — "Foreigners. Persons who are not Singapore Citizens or Permanent Residents"; MOM: since 2003 foreigners are not allowed to contribute | https://www.cpf.gov.sg/service/article/who-is-exempted-from-receiving-cpf-contributions ; https://www.mom.gov.sg/newsroom/parliament-questions-and-replies/2021/0726-written-answer-to-oral-pq-on-cpf-con-for-ep-holders | OK — upgrade to VERIFIED |
| Skills Development Levy | excluded (UNVERIFIED) | 0.25% of monthly wages, max S$11.25/month (wages > S$4,500), applies to ALL employees incl. foreigners (paid to SWDA) → S$135/yr | https://www.cpf.gov.sg/service/article/how-do-i-calculate-and-pay-the-skills-development-levy-sdl | WRONG (omission) — statutory employer levy, must be in employer contributions: S$135/yr ≈ $104.66 |
| GST rate | 9% | 9% since 2024 | https://mof.gov.sg/policies/taxes/goods-and-services-tax | OK |
| GST on food | 9%, no reduced rate (UNVERIFIED) | MOF: basic necessities are NOT exempted (support is via GST Voucher) | same MOF page | OK — upgrade to VERIFIED |
| GST-exempt: residential lease, financial services | exempt (UNVERIFIED) | MOF lists "the sale and lease of residential properties" and "provision of financial services" as exempt; IRAS page meta: financial services, digital payment tokens, residential properties | MOF page; https://www.iras.gov.sg/taxes/goods-services-tax-(gst)/charging-gst-(output-tax)/when-is-gst-not-charged/supplies-exempt-from-gst | OK — VERIFIED |
| Health/education | "mostly standard-rated" (UNVERIFIED) | MOF: Government absorbs GST on publicly subsidised education and healthcare (so private ones are taxable) | MOF page | OK (basket bucket kept at 0 per brief; file's sensitivity line is right to mention it) |
| Qualifying Child Relief | S$4,000/child; foreign-parent eligibility UNVERIFIED | S$4,000/child; child unmarried, <16 or full-time student, income ≤ S$8,000; no citizenship condition for child or claimant on the page (YA 2026) | https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/tax-reliefs-rebates-and-deductions/tax-reliefs/qualifying-child-relief-(qcr)-child-relief-(disability) | OK — upgrade to VERIFIED |
| Spouse Relief | exists, amount UNVERIFIED → not applied | S$2,000; spouse living with/supported by you and income ≤ S$8,000 (from YA 2025) | https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/tax-reliefs-rebates-and-deductions/tax-reliefs/spouse-relief-spouse-relief-(disability) | WRONG (omission) — apply S$2,000 in P2: tax −S$230 (−$178) |
| NOR scheme (P3) | lapsed (UNVERIFIED) | "The NOR scheme has ceased"; last NOR status valid YA 2020–YA 2024; no replacement mentioned | https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/special-tax-schemes/not-ordinarily-resident-(nor)-scheme | OK — P3 "none" now VERIFIED |
| Earned Income Relief, PIT rebate none in YA 2026, EP salary floor | as in file (VERIFIED by researcher) | not re-opened (low impact; IRAS example 2 reproduces to the dollar in the recalculation) | — | not re-checked |

## Recomputation (independent recalculation, FX 1.28988; adds SDL S$135 and Spouse Relief S$2,000)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 11,311.52 | 11,416.18 | +104.66 (SDL) | 11.31% | 11.40% | +0.09 |
| P1 200k | 32,809.14 | 32,913.80 | +104.66 (SDL) | 16.40% | 16.45% | +0.05 |
| P2 100k | 10,423.75 | 10,358.20 | −65.55 (SDL +104.66, income tax −178.31 from spouse relief, GST +8.09) | 10.42% | 10.35% | −0.08 |
Without the two corrections the recalculation reproduces the file exactly (P1 100k 11,311.52; P2 10,423.75), and the IRAS worked example (S$234,100 → S$27,629).

## Method / shape checks
- JSON shape OK (extra keys `net_share_of_gross`, `PRELIMINARY` are harmless; `PRELIMINARY` text is now wrong — FX is the ECB cross, not a placeholder).
- Stale text: SG.md method notes still say "the SG model uses 1.30 SGD per USD as a placeholder"; the cross-check paragraph says "at the placeholder FX"; the SG model prints "(PLACEHOLDER)". All three must say "ECB cross rate 1.2899".
- Benefits: Child LifeSG credits/Baby Bonus/CDC vouchers for citizens only — correct to leave at 0 (researcher opened the Budget statement).
- Non-tax mandatory: 0 for an EP holder — consistent with CPF exemption (now verified).

## Required corrections
1. Add Skills Development Levy to employer contributions: S$11.25/month = S$135/yr per employee for all P1/P2/P3 levels (CPF Board page above).
2. P2: apply Spouse Relief S$2,000 (IRAS) — P2 income tax S$7,719 instead of S$7,949.
3. Upgrade to VERIFIED and drop from `unverified`: CPF exemption for EP holders, GST treatment (food 9%, residential lease and financial services exempt), QCR conditions, NOR ceased.
4. Remove every "placeholder / 1.30 / PRELIMINARY" label; the rate in use is ECB 24.11.2026 cross 1.28988 (MAS service was down — say so).
Verdict: arithmetic right; two small omissions (SDL, Spouse Relief), each < 0.1 pp; labels need cleaning.
