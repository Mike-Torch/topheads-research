# Verification: Switzerland (CH), city of Zurich — checked 2026-11-25

Researcher file: countries/CH.md (mostly VERIFIED; engine cross-checked against the ESTV calculator). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX CHF/USD | 0.8411 (SNB 11:00, 24.11.2026) | "0.8411 CHF = 1 USD 2026-11-24 Daily rates (11:00)" | https://www.snb.ch/public/en/rss/exchangeRates (curl) | OK (ECB cross would be 0.9183/1.0963 = 0.8376; SNB is the right source per brief) |
| DBST 2026 single tariff | 15,200→0 / 0.77 … 185,100→10,936.55 / 13.20; from 794,000 11.5% | identical | https://www.estv.admin.ch/dam/de/sd-web/vFK3ntWLQ4s4/2-215-D-2025-d.pdf (curl + pdftotext) | OK |
| DBST 2026 married tariff, child credit 263 | 29,700→0 … 941,400 11.5%; 263 per child | identical; also "Steuerbeträge unter 25 Franken werden nicht erhoben" | same | OK |
| DBST deductions | child 6,800; insurance 3,700 / 1,800 (+700 per child); married 2,800; other professional costs 3%, min 2,000, max 4,000 | identical | same | OK |
| ESTV calculator, single CHF 84,110, 8001 Zürich, 2026 | fed 1,010 / canton 3,380 / city 4,234 / personal 24 (= 8,648); BVG 2,883 | identical: 1,010 / 3,380 / 4,234 / 24, total 8,648; BVG 2,883; NBU 336 (0.4%); simple tax 3,558 → 95% canton, 119% city | https://swisstaxcalculator.estv.admin.ch (API_calculateDetailedTaxes, queried by me with curl) | OK — confirms Steuerfüsse and my engine (I reproduce 1,010 / 3,380 / 4,234 at its net wage) |
| BVG 2026 thresholds | entry 22,680; coordination 26,460; max insured 90,720; min coordinated 3,780 ("derived from calculator") | BSV key figures 2026: 22,680 / 26,460 / 90,720 / 3,780 (2027: 23,040 / 26,880 / 92,160 / 3,840) | https://www.bsv.admin.ch/dam/de/sd-web/GZplHByBJoFc/Internet_Masszahlenarticles_25_26_d.pdf (curl) | OK — upgrade to VERIFIED (official BSV) |
| BVG classification | NON-TAX (own pension account) | consistent with the brief ("mandatory private pension savings" → separate) | brief | OK |
| KVG premium classification | NON-TAX (compulsory insurance from competing insurers) | consistent with the brief (Switzerland named as the example) | brief | OK |
| KVG premium level | unweighted mean of insurers, region ZH-1: adult 605.24 (no accident), 645.95 (with), child 151.60 | not re-opened (BAG premium PDF) | — | not re-checked; it is non-tax, so it does not move any tax share |
| NBU | 1.0% (ESTV QST basis) vs calculator 0.4% — non-tax | ESTV calculator indeed uses 0.4% (NBU 336 on 84,110) | ESTV API above | OK as disclosed; with 0.4% taxes rise by $119 at P1 100k (+0.11 pp of employer cost) |
| Family allowances ZH | 215/month per child to 12th birthday, 268 from 12 to 16 | ZH "215/268 (first to the 12th birthday, second from 12 to 16)"; leaflet Stand 1.1.2025 already lists 2026 changes for AG, GR — none for ZH | https://www.ahv-iv.ch/p/6.08.d (curl) | OK (2025 edition; ZH 2026 unchanged per its footnotes) |
| Family allowances taxable | assumed (UNVERIFIED) | ESTV Wegleitung Lohnausweis 2026, Ziffer 1: salary includes "sämtliche Zulagen (z. B. Geburts-, Kinder- oder andere Familienzulagen …)" | https://www.estv.admin.ch/dam/de/sd-web/afP1GDFr8gE3/dbst-form-lohna-wegleitung-2026-de.pdf (curl) | OK — upgrade to VERIFIED |
| Means-tested health-premium subsidy (IPV) for P2 | "not modelled" | not checked; a one-earner family with 2 children at CHF 84k gross may qualify in ZH (would cut the non-tax KVG line and is a means-tested benefit) | — | UNCLEAR — brief requires: include if the family qualifies, and say so |
| AHV/ALV/FAK, VAT 8.1/2.6%, rent exempt | as file (VERIFIED by researcher) | not re-opened; my calc reproduces | — | not re-checked |
| P3 none (ExpaV only for temporary secondees) | UNVERIFIED | not checked | — | UNCLEAR (unchanged) |

## Recomputation (independent recalculation, FX 0.8411, tariffs from ESTV circular 215 and the ZH tariffs, Steuerfüsse from the ESTV API)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 26,805.44 | 26,805.44 | 0 | 24.95% | 24.95% | 0.00 |
| P1 200k | 67,514.39 | 67,514.39 | 0 | 31.46% | 31.46% | 0.00 |
| P2 100k | 14,498.86 | 14,498.86 | 0 | 13.50% | 13.50% | 0.00 |
| P1 100k with NBU 0.4% (ESTV default) | — | 26,920.83 | +115.39 | — | 25.06% | +0.11 |
Non-tax mandatory P1 100k $16,489 / P2 $30,031 — same as file.

## Method / shape checks
- JSON shape OK; `income_tax_usd` = federal only, `local_tax_usd` = canton + city + personal tax (same convention as CA/US; Spain differs).
- Child allowances counted as negative tax and added to taxable income — correct (now verified).
- BVG, KVG, NBU kept out of taxes and shown separately — matches the brief.
- Compensation-fund administrative costs and employer BU premium excluded — stated; small.

## Required corrections
1. BVG thresholds: cite BSV key figures 2026 (official) instead of "derived from the calculator".
2. Family-allowance taxability: VERIFIED by the ESTV Lohnausweis guide 2026 (Ziffer 1).
3. P2: check and state whether the family qualifies for the Zurich premium subsidy (IPV); if it does, show it (means-tested, reduces the KVG line).
4. Optional: note that the official calculator uses NBU 0.4%; the file's 1.0% lowers taxes by CHF 100 at P1 100k.
Verdict: OK — numbers reproduce to the cent; classification of BVG and KVG as non-tax is right per the brief.
