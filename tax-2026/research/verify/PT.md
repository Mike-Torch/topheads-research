# Verification — Portugal (PT), Lisbon mainland — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| IRS general scale 2026 (art. 68 CIRS) | 12.5 / 15.7 / 21.2 / 24.1 / 31.1 / 34.9 / 43.1 / 44.6 / 48% (PwC, 03.10.2026) | Decreto-Lei 212/2026 of 4.11.2026 (DR 214/2026) cut the first six rates to 12.20 / 15.20 / 20.70 / 23.60 / 30.60 / 34.60 (43.10 / 44.60 / 48.00 unchanged, same limits 8,342 … 86,634). Text: "A redução aplica-se aos rendimentos obtidos em 2026, produzindo efeitos desde 1 de janeiro." The file's scale is the Lei 73-A/2025 wording in force until November 2026 | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs68.aspx ; https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Decreto-Lei-212-2026.pdf ; previous wording https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/ra/Pages/irs68ra-202611.aspx (curl) | WRONG (outdated for 2026 income; small effect) |
| Solidarity surcharge (art. 68-A) | 2.5% on 80,000–250,000; 5% above; marginal slices; joint: on half × 2 | same, text confirms slices (170,000 at 2.5%, excess over 250,000 at 5%) and the half × 2 rule for joint filing | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs68a.aspx | OK (now VERIFIED) |
| Specific deduction cat. A (art. 25) | 4,587.09 € or SS if higher | 8.54 × IAS, or total mandatory SS if higher (art. 25(1)(a), 25(2)); SS is higher at every income here, so IAS value does not matter | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs25.aspx | OK |
| Dependants credit (art. 78-A) | 600 € each + 300 € for 2nd+ dependant aged ≤ 6 → 1,500 € | 600 € each (78-A(1)(a)); +300 € for the second and following dependants not over 6 at 31 Dec, regardless of the first one's age (78-A(3)) → 1,500 € | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs78a.aspx | OK |
| General family expenses credit | "art. 78-C", 35% max 250 € per taxpayer | 35%, max 250 € per sujeito passivo — but it is art. 78-B (78-C is health) | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs78b.aspx | OK (label wrong: 78-B) |
| Overall credit cap (art. 78(7)) | assumed not to cover dependants / general expenses | cap covers only items c)–h), k), m) of art. 78(1); a) dependants and b) general expenses are outside | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs78.aspx | OK (assumption confirmed) |
| TSU employee / employer | 11% / 23.75%, no ceiling | 11% / 23.75% (34.75%) for for-profit employers; contributions on gross remuneration, no maximum mentioned | https://eportugal.gov.pt/en-GB/servicos/obter-informacoes-sobre-as-contribuicoes-para-a-seguranca-social-pagamento-de-entidade-empregadora-por-trabalhador-por-conta-de-outrem (seg-social.pt blocked/JS) | OK (official portal) |
| VAT | 23% / 6% food | 6% List I, 13% List II, 23% other (art. 18 CIVA) | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/civa_rep/Pages/iva18.aspx | OK |
| IFICI (art. 58-A EBF) | 20% flat on net cat. A/B income, 10 years, not resident in previous 5 years, eligible activity | confirmed: not resident in any of the 5 previous years; activities a)–g) (higher education/research, qualified jobs in tax-incentive or ≥50%-export companies with Portaria-defined highly qualified professions, AICEP/IAPMEI-recognised entities, R&D staff, certified startups); 20% on net income of categories A and B for 10 consecutive years; registration with FCT/AICEP/AT/IAPMEI/ANI/Startup Portugal | https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/bf_rep/Pages/ebf58a.aspx | OK (now VERIFIED). Note for the article: an ordinary job at an ordinary local employer does NOT qualify |
| Solidarity surcharge on IFICI income | applied | not settled by the articles opened | — | UNCLEAR |
| FX | 1.0963 USD/EUR | 1.0963 (ECB, 24.11.2026) | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml | OK |
| Abono de família (P2) | none at this income (means-tested) | not re-opened | — | UNCLEAR (plausible: reference income ≈ 30,400 € per member is far above the top band) |

## Recomputation (independent recalculation; DL 212/2026 scale)
| profile | item | file | mine | diff |
|---|---|---|---|---|
| P1 100k | IRS | $30,198 | $30,010 | −$188 |
| P1 100k | total to state / share of employer cost | $69,845 / 56.44% | $69,673 / 56.30% | −$172 / −0.14 pp |
| P1 200k | IRS | $74,940 | $74,752 | −$188 |
| P1 200k | total to state / share | $153,023 / 61.83% | $152,851 / 61.76% | −$172 / −0.07 pp |
| P2 100k | IRS | $19,638 | $19,279 | −$359 |
| P2 100k | total to state / share | $60,165 / 48.62% | $59,835 / 48.35% | −$329 / −0.27 pp |
| P3 100k / 200k | (flat 20%, scale not used) | $58,510 / $119,030 | same | 0 |
With the old (file) scale the recalculation reproduces the file to within $0.30, so the file's arithmetic is right; only the scale is outdated.

## Arithmetic / shape / method
- .md tables = .json; JSON shape OK (9 profiles, comp_check standard + regime, unverified list).
- Method OK: VAT basket (rent exempt, food 6%), work-accident insurance listed as non-tax (not quantified), no municipal surtax (Lisbon IRS participation refund not applied — noted).

## Required corrections
1. Replace the IRS scale with the DL 212/2026 rates (12.2 / 15.2 / 20.7 / 23.6 / 30.6 / 34.6 / 43.1 / 44.6 / 48%), which apply to all 2026 income from 1 January; note the change (old Lei 73-A/2025 scale in force until 4.11.2026). Effect: IRS −$188 (P1 100k/200k/400k), −$359 (P2); Comp Check standard rate about −0.2 pp at 100k.
2. Upgrade IRS scale, 68-A, 25, 78-A, 78-B, 78(7), CIVA 18, EBF 58-A and TSU to VERIFIED with the URLs above; relabel the general-expenses credit as art. 78-B.
3. P3 text: state clearly that IFICI needs a qualifying activity/employer (art. 58-A(1) a–g) and registration; a newcomer at an ordinary local employer pays the standard scale.
