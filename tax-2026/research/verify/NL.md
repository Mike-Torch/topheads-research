# Verification — Netherlands (NL), Amsterdam — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| Child budget (kindgebonden budget) 2026 — phase-out threshold for couples and rate | €39,141; 7.60% (rate VERIFIED as bill, threshold UNVERIFIED) | Kamerstuk 36923 nr. 3, table 1 "WKB-parameters 2026": 1st phase-out threshold couples €39,141, singles €29,736, rate 7.60%; the 7.60% from 1.1.2026 is enacted law (Stb. 2024, 433, art. I B(3): art. 3(5)(a) WKB) | https://zoek.officielebekendmakingen.nl/kst-36923-3.html ; https://zoek.officielebekendmakingen.nl/stb-2024-433.pdf | OK (now VERIFIED) |
| Child budget 2026 — maximum per child | €2,580 per child under 12 (consumer association, UNVERIFIED) | enacted base: €2,511 per child in 2025 (Stb. 2024, 433: art. 2(2) "€ 2.436 → € 2.511"); for 2026 the law adds indexation + €66 (art. 3(7)(a)) and a separate reduction step (art. 3(6), €69) whose date I could not read; the 2026 SZW notice and wetten.overheid.nl (blocked) were not opened. A second non-official site (bruto-netto.nl) gives an old first/second-child structure (€1,336 / €1,065) — not credible for 2026 | https://zoek.officielebekendmakingen.nl/stb-2024-433.pdf ; https://www.bruto-netto.nl/kindgebonden-budget-2026/ ; wetten.overheid.nl/BWBR0022751 blocked | UNCLEAR (±€70 per child moves P2 by ±$150, ±0.1 pp) |
| Kinderbijslag | €362.35/quarter for age 6–11 from 1.7.2026 (×4); Jan 2026 €358.30 | Jan 2026 amounts confirmed (€295.07 / €358.30 / €421.53) in the SZW notice of 17.12.2025; July amounts not re-opened | https://zoek.officielebekendmakingen.nl/stcrt-2025-44508.pdf | OK |
| Employer premiums 2026 | AWf 2.74%, Aof 7.63%, max premium wage €79,409; Wko 0.50% assumed inside Aof | confirmed 2.74% / 7.63% (6.27% small) / €79,409. The regulation sets the childcare surcharge 0.50% in a separate article (VII) as "een opslag op de premie voor het Aof"; whether 7.63% already contains it is not stated there | https://zoek.officielebekendmakingen.nl/stcrt-2025-42324.pdf | OK for rates; Wko UNCLEAR (if on top: +€397 = +$435 employer cost, +0.2 pp) |
| Box 1, credits, Zvw 6.10%, Whk 1.52% | VERIFIED in file | not re-opened (official Belastingdienst/Staatscourant URLs in file); the independent recalculation with these parameters reproduces the file to the cent | — | OK (accepted) |
| 30% ruling | 30%, cap €78,600, salary norm €48,013 | not re-opened | — | OK (accepted) |
| FX | 1.0963 USD/EUR | 1.0963 (ECB 24.11.2026) | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml | OK |

## Recomputation (independent recalculation)
| profile | file total to state / share | mine | diff |
|---|---|---|---|
| P1 100k | $56,425 / 48.78% | $56,425 / 48.78% | 0 |
| P1 200k | $112,789 / 52.30% | $112,789 / 52.30% | 0 |
| P2 100k (kgb €2,580/child) | $52,297 / 45.22% | $52,297 / 45.22% | 0 |
| P2 sensitivity kgb €2,511 / €2,650 per child | — | 45.34% / 45.09% | +0.12 / −0.13 pp |
| P3 100k / 200k (30% ruling) | $38,742 / 34.41%; $85,177 / 39.50% | same | 0 |

## Arithmetic / shape / method
- .md = .json; JSON shape OK. Nominal health premium shown as non-tax (correct classification); Zvw income-related levy counted as tax (correct). Kinderbijslag counted at the rate in force on 1.11.2026 (rule of the brief) with the true 2026 total noted. Means-tested child budget included because the family still qualifies — stated. Method followed.

## Required corrections
None that change the result materially. Upgrade the child-budget threshold/rate to VERIFIED (Kamerstuk 36923 nr. 3 table 1; Stb. 2024, 433). Keep the per-child €2,580 marked UNVERIFIED until the SZW 2026 notice/wetten.overheid.nl is opened (legal 2025 base €2,511). Keep the Wko caveat.
