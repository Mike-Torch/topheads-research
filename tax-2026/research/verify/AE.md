# Verification: United Arab Emirates (AE, Dubai) — checker's file (independent check, 2026-11-25)

Researcher file: countries/AE.md / .json.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX AED/USD | 3.6725 | 3.6725 (CBUAE table "Last updated: Tuesday 24 November 2026 06:05:15 PM", US Dollar 3.6725) | https://centralbank.ae/umbraco/Surface/Exchange/GetExchangeRateAllCurrencyDate?dateTime=2026-11-24 | OK (VERIFIED) |
| VAT 5%, residential exempt, food standard | 5%; rent exempt; food 5% | «introduced … on 1st January 2018 at a standard rate of 5%»; «supplies of residential properties are generally exempt»; zero-rated list has no food (education/healthcare, exports, new residential, etc.) | https://mof.gov.ae/en/public-finance/tax/vat/ | OK (VERIFIED) |
| No PIT; no social security for non-GCC expats | 0 / 0 (PwC) | not re-opened (no official "none" page to open); consistent with GPSSA covering nationals | — | OK (SECONDARY accepted) |
| ILOE premium | AED 60/120 per yr, non-tax | not re-opened | — | not re-checked (non-tax, tiny) |
| Dubai housing fee 5% of rent | described, not counted | method-consistent (methodology.md: property levies described in words). Size at the basket: 1.5% of net = USD 1,500 at 100k, more than half of the VAT figure | methodology.md | OK, but the article should mention it next to the VAT line |
| End-of-service gratuity as "non-tax mandatory" | 5.833% of salary (upper bound) | an employer liability paid to the employee, not a premium or saving the brief lists; acceptable as a documented choice | brief.md layer 6 | UNCLEAR (method choice; keep labelled "upper bound, deferred wage") |
| P3 | none | agreed | — | OK |

## Recomputation (independent recalculation), USD
| profile | item | file | mine | diff |
|---|---|---|---|---|
| P1 100k | VAT = total to state | 2,619 | 2,619 | 0 (2.62%) |
| P1 200k | total to state | 5,238 | 5,238 | 0 |
| P2 100k | total to state | 2,619 | 2,619 | 0 |
Non-tax P1 100k re-added: 120 + 700 + 21,422.92 = AED 22,242.92 (file 22,243) — OK.

JSON: P1/P2/P4 consistent. P3 objects carry only gross_usd + notes (no null, no full profile) — cosmetic, same pattern as AM/RU.

## Required corrections
None that change numbers. Optional: show the Dubai housing fee (≈1.5% of spending at the basket) next to VAT in the article text; make the P3 JSON shape match the other countries (null or a documented "none" object).
