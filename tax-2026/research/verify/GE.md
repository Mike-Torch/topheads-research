# Verification: Georgia (GE) — checker's file (independent check, 2026-11-25)

Researcher file: countries/GE.md / .json.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX GEL/USD | 2.5926 (rate valid on 24.11.2026, set 20.11) | NBG API for 2026-11-24 returns USD 2.5926, validFromDate 2026-11-21 (the rate set on 24.11, valid 25.11, is 2.5922 per the file; difference 0.015%) | https://nbg.gov.ge/gw/api/ct/monetarypolicy/currencies/en/json/?date=2026-11-24 | OK (VERIFIED) |
| Funded pension: newcomer without permanent residence | not covered → 0 | Law "On Funded Pension" art. 1(4): applies to «c) aliens permanently residing in Georgia and stateless persons, except for non-resident natural persons»; art. 3(2) mandatory for employees within that scope. Lawyer summary (commersant.ge): scheme covers "foreigners with permanent residence permits". So a Russian on a work/temporary residence permit is outside, even after becoming tax resident; with a permanent residence permit he joins (2% + 2%, state 2%/1% up to GEL 60,000) | https://matsne.gov.ge/en/document/view/4280127 (consolidated list up to 16/09/2026) ; https://commersant.ge/en/news/society/who-is-eligible-for-a-pension-scheme-in-georgia-recommendations-of-lawyer-gvantsa-zhorzholiani | OK (VERIFIED). Nuance to add: even citizens/permanent residents are excluded while they are tax non-residents (art. 1(4)(b),(c)) |
| Pension rates (participant) | employer 2%, employee 2%, state 2% ≤ GEL 24,000 / 1% to 60,000 / 0 above | same, art. 3(6)(a)–(d) | same matsne page | OK (VERIFIED) |
| PIT 20% | 20% (art. 81(1)) | «A natural person's taxable income shall be taxed at the rate of 20%, unless otherwise provided for by this Code.» (Tax Code, consolidated 15.10–28.10.2026) | https://matsne.gov.ge/en/document/view/1043717 (offset 200000) | OK (VERIFIED) |
| Pension contribution exempt from PIT | art. 82(1)(b³) | same wording found | same | OK |
| VAT 18% | art. 166 | «The VAT rate shall be 18%.» | same (offset 400000) | OK (VERIFIED) |
| Small business 1% / 3%, GEL 500,000 | art. 88(3), 90 | same wording found | same (offset 200000) | OK (VERIFIED) |
| Small-business eligibility of consulting, foreigners | UNVERIFIED (Andersen) | not re-checked (Gov. Resolution 415 annex behind paywall) | — | UNCLEAR (stays UNVERIFIED) |
| P3 = International Company employee 5% | computed as P3 | 5% PIT for employees of an International Company is an EMPLOYER-status regime (IT/maritime), not a regime for newly arrived foreigners; brief: "If none, say none" | brief.md | WRONG (method): P3 should be "none" for Georgia; keep the 5% IC case only as a listed alternative/variant, otherwise the guide will show Georgia with a 13% "newcomer regime" that a relocant does not get by arriving |
| Child benefit | none universal | not re-checked | — | not re-checked |

## Recomputation (independent recalculation), USD
| profile | item | file | mine | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | income tax / VAT / total to state | 20,000 / 6,712 / 26,712 | 20,000 / 6,712 / 26,712 | 0 | 0 (26.71%) |
| P1 200k | total to state | 53,424 | 53,424 | 0 | 0 |
| P2 100k | total to state | 26,712 | 26,712 | 0 | 0 |
| P1 100k pension participant (variant) | total to state | 26,345 (file variant) | 26,178 | −167 | see note |
Note on the participant variant: the file computes VAT on net = gross − PIT (80,400), i.e. it treats the employee's 2% pension as spendable; consistent with the other countries (net after non-tax mandatory savings, as in KZ/AM) the spendable net is 78,400 and VAT 6,578, total 26,178. Variant only; main case unaffected.

JSON: shape and sums consistent. P4 state share on revenue in .json (8.47%) vs revenue − costs in .md (9.4%) — label consistently.

## Required corrections
1. P3: set Georgia's P3 to "none" (no regime for newly arrived foreigners); move the International Company 5% case to "other regimes" / a variant, clearly labelled as depending on the employer's status. Comp Check `regime` should then be null or explicitly named as an employer-status variant.
2. Pension note: add that the scheme covers citizens and aliens permanently residing in Georgia (permanent residence permit) and only while tax resident; the main-case relocant on a temporary permit is outside.
3. Participant variant: compute VAT on net after the 2% employee pension (non-tax), as for KZ/AM (−USD 167 at 100k).
