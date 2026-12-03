# Verification: Israel (IL) — checker's file (independent check, 2026-11-25)

Researcher file: countries/IL.md / .json.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX ILS/USD 24.11.2026 | 3.345 | 3.345 (BOI SDMX, RER_USD_ILS, 2026-11-24) | https://edge.boi.gov.il/FusionEdgeServer/sdmx/v2/data/dataflow/BOI.STATISTICS/EXR/1.0/RER_USD_ILS?startperiod=2026-11-18&endperiod=2026-11-25&format=csv | OK (VERIFIED) |
| P3 olim 2026 law (Circular 07/2026) | exemption of personal-exertion income produced in Israel, ceilings 600k/1m/1m/350k/150k (2026–2030), pro-rated 2026, above ceiling taxed from the lowest bracket with credit points, residents from 05.11.2025–31.12.2026, olim or senior returning residents | same: circular of 05.07.2026, ss.2–4, 11 («תקרת הפטור … 2026 600,000 … 2030 150,000»; «שיעורי מס המתחילים במדרגת המס הנמוכה לזיכויים ולנקודות זיכוי»; example 1: 750,000 salary → 600,000 exempt, 150,000 taxed by s.121 brackets with resident and oleh credit points) | https://www.gov.il/BlobFolder/service/tax-relief-new-immigrants/he/IncomeTax_hozer-7-2026-acc.pdf | OK (VERIFIED). Note: example 1 says the oleh also gets **oleh credit points** on the taxable part — the file omits them (affects P3 400k only) |
| Income-tax brackets 2026 (after widening) | 10% to 84,120; 14% to 120,720; 20% to 228,000; 31% to 301,200; 35% to 560,280; 47% to 721,560; +3% above | Official gazette: Economic Efficiency Law 2026, ch. 3, s.5 = Ordinance amendment No. 288: s.121(b)(1)(c) 20% «עד 228,000», (d) 31% «מ־228,001 … עד 301,200», s.121(a) 35% «מ־301,201 … עד 560,280»; s.6: in force from 01.01.2026 for income from that date (Sefer HaChukim 3511, 31.03.2026). Lower and upper bands: Knesset RIC 09.02.2026 monthly 7,010 / 10,060 / 46,690 / 60,130 (= 84,120 / 120,720 / 560,280 / 721,560 yr) | https://www.malam-payroll.com/wp-content/uploads/2026/07/horaatshaa310326.pdf (scan of Sefer HaChukim 3511, pp. 414–415) ; https://fs.knesset.gov.il/globaldocs/MMM/a4622f6b-9905-f111-a13e-005056aa7c52/2_a4622f6b-9905-f111-a13e-005056aa7c52_11_21431.pdf (cited in file, not re-opened) | OK (now VERIFIED with the gazette text) |
| Olim definition | olim under the Law of Return or senior returning residents | gazette s.9 «"עולה" - יחיד שבידו אשרת עולה או תעודת עולה לפי חוק השבות … או מי שנמנה עם סוג בני אדם … שזכאים לסל קליטה» | same gazette PDF p. 415 | OK |
| NI + health, salaried 2026 | employee 4.27% / 12.17%; employer 4.51% / 7.6%; thresholds 7,703 and 51,910 per month | same (BTL "For salaried workers", rates as of 01.01.2026) | https://www.btl.gov.il/English%20Homepage/Insurance/Employers/IsraeliResident/Pages/Ratesofinsurancecontributionsforsalariedworkers.aspx | OK (VERIFIED) |
| Universal child allowance (P2) | excluded, "UNVERIFIED (BTL page blocked)" | BTL, from 01.01.2026: first child NIS 173/month, 2nd–4th 219, 5th+ 173 (universal, not means-tested; supplement only for income-support recipients). Two children = 392/month = **NIS 4,704/yr = USD 1,406** | https://www.btl.gov.il/benefits/children/Pages/%D7%A9%D7%99%D7%A2%D7%95%D7%A8%D7%99%20%D7%94%D7%A7%D7%A6%D7%91%D7%94.aspx ; https://www.btl.gov.il/About/news/Pages/ArchiveFolder/2026/hadasaidkonkitzva2026.aspx | WRONG (missing): must be counted as negative tax in P2. ("Savings for every child" deposits go to a child account, not cash — note only.) English BTL child-rates URL in the file returns 404 |
| Credit point 2026 | 242/month, 2.25 points resident | not re-opened (Knesset RIC doc cited by file); consistent with PwC | — | OK (not re-checked) |
| VAT 18% | 18% (SECONDARY) | 18% from 01.01.2025 — only secondary/press pages in search results (Herzog law firm, Sovos, vatcalc), no ITA page opened | search results only | OK (SECONDARY). Note: Israel zero-rates fresh fruit/vegetables and exempts residential rent — food bucket at 18% slightly overstates VAT; not verified |
| Mandatory pension (non-tax) | not computed (null) | not verified either | — | UNCLEAR: brief requires non-tax mandatory payments to be shown; still missing |

## Recomputation (independent recalculation), USD
| profile | item | file | mine | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | employer NI / employee NI+health / income tax | 6,746 / 9,987 / 17,950 | 6,746 / 9,987 / 17,950 | 0 | |
| P1 100k | total to state | 40,729 | 40,729 | 0 | 0 |
| P1 200k | total to state | 100,921 | 100,921 | 0 | 0 |
| P2 100k | child benefit | 0 | 1,406 (NIS 4,704) | +1,406 | |
| P2 100k | net | 73,800 | 75,206 | +1,406 | |
| P2 100k | VAT | 6,192 | 6,310 | +118 | |
| P2 100k | total to state | 39,138 | 37,850 | −1,288 | state share 36.66% → 35.46% (−1.21 pp) |
| P3 100k / 200k | total to state | 24,285 / 48,841 | 24,285 / 48,841 | 0 | 0 |
Income-tax engine, NI bands and VAT share reproduce the file exactly; only the child allowance is missing.

JSON: shape OK; all sums, cost, shares and net_after_vat consistent with the .md.

## Required corrections
1. P2: add the universal child allowance NIS 173 + 219 = 392/month = 4,704/yr (USD 1,406) as benefits_usd (BTL, from 01.01.2026). P2 total to state 37,850, state share 35.5%.
2. Upgrade brackets to VERIFIED with the official gazette (Sefer HaChukim 3511, 31.03.2026, Ordinance amendment 288: 20% to 228,000, 31% to 301,200, 35% to 560,280; in force from 01.01.2026).
3. P3 400k: the circular's example 1 says the oleh gets resident AND oleh credit points on the taxable part above the ceiling; add oleh points (s.35) or say they are omitted. Also say clearly the regime needs Law-of-Return eligibility and that the 2026 ceiling is pro-rated by days for 2026 arrivals (a person arriving in late 2026 gets most benefit in 2027–2028, ceiling 1,000,000).
4. Replace the dead English BTL child-rates URL with the Hebrew page above.
5. Non-tax mandatory pension still not computed (expansion order rates/ceiling to verify).
