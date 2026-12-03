# Verification: Cyprus (CY) — checker's file (independent check, 2026-11-25)

Researcher file: countries/CY.md / .json.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX USD per EUR 24.11.2026 | 1.0963 | 1.0963 (ECB reference rate XML, Cube time="2026-11-24") | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml | OK (VERIFIED) |
| PIT bands 2026 | 0% to 22,000; 20% to 32,000; 25% to 42,000; 30% to 72,000; 35% above | same (Tax Department explanatory guide to the 2026 reform, table «από €0 μέχρι €22.000 … 35% από €72.001 και άνω», tax year 2026 onwards) | https://www.businessincyprus.gov.cy/wp-content/uploads/2026/01/Επεξηγηματικός-oδηγός-εφαρμογής-της-φορολογικής-μεταρρύθμισης-για-φυσικά-πρόσωπα-που-είναι-φορολογικοί-κάτοικοι-Κύπρου_0901.pdf | OK (now VERIFIED; file had SECONDARY) |
| Child deduction / income criteria / rent deduction | €1,000 + €1,250; family ≤ €100,000 (0–2 children), single ≤ €40,000; rent up to €2,000 per spouse, capped by actual rent | same (guide lines on «€1.000 για το πρώτο … €1.250 για το δεύτερο», «€100.000», «€40.000», «έκπτωση μέχρι €2.000 σε κάθε σύζυγο … δεν ξεπερνά την πραγματική δαπάνη») | same guide | OK (VERIFIED) |
| SI 2026 ceiling | €68,904/yr (€5,742/month, €1,325/week), SECONDARY (KPMG) | CLEISS (French public social-security liaison body): «1 325 € par semaine (5 742 € par mois)», 1.1–31.12.2026; 5,742 × 12 = 68,904 (weekly × 52 = 68,900, difference €4) | https://www.cleiss.fr/docs/cotisations/chypre.html | OK (public-body confirmation; Cypriot SIS page itself not reachable: mlsi.gov.cy timed out) |
| SI rates | 8.8% / 8.8%, self-employed 16.6% | same (CLEISS) | CLEISS page | OK |
| Redundancy 1.2% and HRDF 0.5% (capped), Social Cohesion 2% (uncapped) | as file | same: «même plafond» for redundancy and training; cohesion 2% «sans plafond» | CLEISS page | OK |
| GESY rates | employee 2.65%, employer 2.90%, self-employed 4.00%, cap €180,000 | Tax Department GHS guidance: «Employees 2,65%», «Employers 2,90%», «Self-employed 4,00%», «maximum income … €180000». (CLEISS shows 2.90% for the employee too — I treat that as a CLEISS error, the Cypriot official document wins) | https://www.mof.gov.cy/mof/TAX/taxdep.nsf/All/C858F987BBC522B1C2258997003F3864/$file/Guidance%20for%20GHS%202023.pdf | OK (VERIFIED) |
| P3 50% exemption (art. 8(23A)), > €55,000, 15 years non-resident | SECONDARY (PwC) | official consolidated law not reachable (cylaw.org 403) | — | not re-checked (SECONDARY stands) |
| VAT 19% / food 5% / rent exempt | SECONDARY (PwC) | not re-opened | — | not re-checked |
| Child benefit means-tested | not received | not re-opened | — | not re-checked |

## Recomputation (independent recalculation), USD
| profile | item | file | mine | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | employer / employee / income tax | 12,832 / 9,297 / 18,919 | 12,832 / 9,297 / 18,919 | 0 | |
| P1 100k | total to state | 46,146 | 46,146 | 0 | 0 |
| P1 200k | total to state | 92,141 | 92,141 | 0 | 0 |
| P2 100k | income tax / total to state | 17,288 / 44,631 | 17,288 / 44,631 | 0 | 0 |
| P3 100k / 200k | total to state | 31,912 / 59,627 | 31,912 / 59,627 | 0 | 0 |
Using the weekly ceiling × 52 (€68,900) instead of monthly × 12 changes P1 100k by USD 1. Arithmetic and JSON (shape, sums, cost, shares, net_after_vat) are consistent.

## Required corrections
None that change numbers. Status upgrades: PIT bands → VERIFIED (Tax Department guide); SI ceiling and fund rates → confirmed by CLEISS (public body); keep P3 50% exemption and VAT as SECONDARY until cylaw / Tax Department pages open. Optional: note that the 2026 food VAT is partly 0% (basket upper bound) — already in the file.
