# Verification: Thailand (TH), Bangkok — checked 2026-11-25

Researcher file: countries/TH.md (all SECONDARY, PwC). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX THB/USD 24.11.2026 | 33.9296 (ECB cross 37.197/1.0963) | 37.197 / 1.0963 = 33.9296 in ECB file (Cube time 2026-11-24) | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml (downloaded) | OK (but ECB cross, not Bank of Thailand rate as the brief asks; BOT page https://www.bot.or.th/en/statistics/exchange-rate.html blocked) |
| PIT scale | 0–150k exempt, 5/10/15/20/25/30/35% | same table, "tax year 2560 onward", first band exempt under RD No. 470; no later change on PwC "significant developments" (rev. 24.08.2026) | https://www.rd.go.th/59670.html (Revenue Department, official); https://taxsummaries.pwc.com/thailand/individual/significant-developments | OK — upgrade to VERIFIED |
| Employment expense deduction | 50%, cap 100,000 | 50%, cap THB 100,000 | https://taxsummaries.pwc.com/thailand/individual/deductions (rev. 24.08.2026) | OK (SECONDARY; RD pages 60579/61117/67894 failed to load) |
| Personal allowance | 60,000 | 60,000 | same PwC page | OK (SECONDARY) |
| Spouse allowance | 60,000 if spouse does not file | 60,000 "provided the spouse does not file own return" | same | OK (SECONDARY) |
| Child allowance | 30,000/child; +30,000 for 2nd+ child born 2018+ | same wording; P2 = 30k (born 2016) + 60k (born 2020) applied correctly | same | OK (SECONDARY) |
| SSF wage ceiling 2026 | 875/month cap; ceiling 17,500 "implied", 2026 change UNVERIFIED | Ministerial Regulation on min/max wage base for s.33 insured persons B.E. 2568, signed 11.12.2025, published in Royal Gazette: base 1,650–17,500 THB/month for 1.1.2026–31.12.2028 (then 20,000 from 2029, 23,000 from 2032); 5% → max 875/month | https://www.thebangkokinsight.com/news/politics-general/general/1591608/ ; https://www.thairath.co.th/money/economics/thai_economics/2899435 ; PwC other-taxes | OK — value right; source is press reporting the Gazette (Gazette PDF not opened) |
| Employer SSF | equal 875/month; no other payroll taxes | "Employers and employees each pay this amount"; no other payroll taxes listed | https://taxsummaries.pwc.com/thailand/corporate/other-taxes | OK (SECONDARY) |
| VAT | 7% (statutory 10%) until 30.09.2027 | "standard rate 10%, currently reduced to 7% until 30 September 2027" | same | OK (SECONDARY) |
| VAT on food | 7% on whole food bucket ("small overstatement") | "basic groceries" are VAT-exempt; processed food 7% | same | UNCLEAR — 7% on all food overstates; with 0% on food VAT at P1 100k is $2,044 not $2,811 (−$767, −0.8 pp of employer cost). Pick one and say so |
| VAT on residential rent | 0% (UNVERIFIED) | "leasing of immovable property" exempt | same | OK — upgrade to SECONDARY |
| Local income tax Bangkok | none | not contradicted (PwC lists PIT only) | PwC taxes-on-personal-income | OK |
| LTR 17% — base | 17% of gross Thai employment income (UNVERIFIED) | Royal Decree No. 743 ss.3–4: 17% "of assessable income received" from employment; that income is NOT added to the normal PIT computation (so no allowances) | https://rd.go.th/67605.html (RD ruling กค 0702/637, 4.2.2025) | OK on base |
| LTR 17% — who qualifies | "if eligible" | employer must be a company/juristic partnership carrying on a TARGET-INDUSTRY business (investment-promotion / EEC laws); the ruling refused 17% because the employer was not; employer must notify the RD; employee files PND 95; also needs LTR visa meeting BOI criteria; effective 1.9.2022 | https://rd.go.th/67605.html ; https://thailand.go.th/event-detail/007_051 | file is silent — must state the target-industry employer condition. BOI criteria (salary floor, experience) NOT verified: https://ltr.boi.go.th/ blocked |
| LTR elective? | regime anchors 50k = 17.6% (above standard 15.2%) | not verified whether it is elective; BOI highly-skilled salary floor (believed USD 80k) not verified | — | UNCLEAR — regime anchor at 50k/100k is meaningless if the person is below the BOI salary floor; flag |
| P4 freelancer | null | — | — | WRONG vs brief: P4 object missing (brief requires it or an explicit reason in the profile) |

## Recomputation (independent recalculation, same FX 33.9296)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 24,996.30 | 24,996.30 | 0 | 24.92% | 24.92% | 0.0 |
| P1 200k | 59,809.87 | 59,809.87 | 0 | 29.86% | 29.86% | 0.0 |
| P2 100k | 23,717.74 | 23,717.74 | 0 | 23.64% | 23.64% | 0.0 |
| P3 100k (LTR) | 20,594.24 | 20,594.24 | 0 | 20.53% | 20.53% | 0.0 |
Arithmetic and .md ↔ .json agree. Only sensitivity: food VAT 0% instead of 7% → P1 100k total −$767 (−0.8 pp).

## Method / shape checks
- JSON shape: OK except `P4_100k: null` (brief wants an object; at least put a profile with notes explaining why not computed).
- P2: no universal child cash benefit in Thailand assumed (not stated in file — add one line; the state child support grant is means-tested).
- Non-tax mandatory payments: 0, fine (no mandatory health premium; SSF is counted as tax — consistent with OECD).
- .md is missing required sections: relocation notes (residency 180 days, remittance rule is there only in the table), cross-check against a calculator, Comp Check anchors are only in the model output.

## Required corrections
1. P3 LTR: state the condition verified in the RD ruling — 17% applies only to employment income from a company carrying on a BOI/EEC target-industry business that has notified the Revenue Department; otherwise normal scale. Cite https://rd.go.th/67605.html and Royal Decree No. 743. Upgrade base to VERIFIED; keep BOI visa criteria (salary floor, experience) UNVERIFIED.
2. Comp Check regime anchors at 50k (17.6%) and 100k: mark "not applicable below BOI salary floor (unverified)" or use min(standard, regime) only if election is confirmed.
3. VAT on food: PwC says basic groceries exempt — state the choice; 7% is an upper bound (+$767 at P1 100k).
4. Residential rent exempt — now SECONDARY (PwC), not UNVERIFIED.
5. SSF ceiling 17,500/month for 2026–2028 is now sourced (Ministerial Regulation B.E. 2568, signed 11.12.2025) — remove from unverified list.
6. PIT scale: VERIFIED from Revenue Department page 59670.
7. FX: brief asks for the central-bank rate; ECB cross used — say so (BOT page could not be opened).
8. Add P4 object (or explicit "not computed: work permit needed" in the profile notes) and the missing relocation/cross-check sections.

Verdict: numbers reproduce exactly; parameters correct where checkable; needs fixes in P3 conditions and labels, not in arithmetic.
