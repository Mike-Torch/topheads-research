# Verification: Spain (ES), Madrid — checked 2026-11-25

Researcher file: countries/ES.md (mostly VERIFIED, AEAT/BOE). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX EUR per USD | 0.912159 (1/1.0963, ECB 24.11.2026) | ECB 2026-11-24 USD 1.0963 | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml (curl) | OK |
| IRPF state scale 2026 / personal and descendant minimums / "otros gastos" 2,000 | state 9.5–24.5% on 12,450/20,200/35,200/60,000/300,000; minimum 5,550; descendants 2,400/2,700/4,000/4,500; 2,000 | AEAT 2026 withholding algorithm: combined scale 19/24/30/37/45/47 on the same brackets (= state ×2), minimum 5,550, descendants 2,400/2,700/4,000/4,500, otros gastos 2,000 | https://www3.agenciatributaria.gob.es/static_files/Sede/Programas_ayuda/Retenciones/2026/ALGORITMO_2026.pdf | OK — 2026 confirmed by an official 2026 document (file relied on 2025 manual + PwC) |
| Mid-2026 change | none mentioned | the algorithm is labelled "1 January – 9 September 2026"; the change from 10.9.2026 is RDL 23/2026 (La Palma residence deduction only) | https://communityhub.sage.com/es/sage-despachos-connected/f/laboral/274047/nuevo-algoritmo-irpf-a-partir-del-10-de-septiembre-de-2026 (quotes RDL 23/2026, BOE 9.9.2026) | OK — no effect on Madrid; worth one line in the file |
| SS 2026: max base, CC split, MEI, solidarity | 5,101.20/month; CC 23.60/4.70; MEI 0.75/0.15; solidarity 0.96/0.19, 1.04/0.21, 1.22/0.24 | identical (Orden PJC/297/2026 arts. 3, 4, 16, 17) | https://boe.es/buscar/pdf/2026/BOE-A-2026-7296-consolidado.pdf (curl) | OK |
| Unemployment / FOGASA / FP / AT-EP 1.50% | 5.50/1.55; 0.20; 0.60/0.10; 1.50% office | not re-read line by line (same BOE order mentions them; AT/EP points to DA 61ª LGSS) | same | not re-checked (my calc reproduces file with these values) |
| Madrid regional scale and minimums | 8.5–20.5%; 5,956.65; 2,575.85/2,897.83 | not re-opened (BOCM consolidated + Hacienda 2026 compendium cited by researcher) | — | not re-checked |
| Beckham scale | 24% to 600,000, 47% above; no regional part | identical ("Up to 600,000 → 24; from 600,000.01 → 47"); page updated 17.03.2026 | https://sede.agenciatributaria.gob.es/Sede/en_gb/ayuda/manuales-videos-folletos/manuales-practicos/irpf-2025/c15-calculo-impuesto-determinacion-cuotas-integras/regimen-fiscal-especial-aplicable-trabajadores.html (curl) | OK |
| Beckham base — is employee SS deducted? | NO: 24% on gross; SECONDARY (Andersen); "would be confirmed by art. 24.1 TRLIRNR" | (1) AEAT Renta 2025 cuadro resumen: the debt "se determina conforme a las normas del IRNR" with listed specialities (all employment income deemed Spanish-source; no offsets; two scales; credits only for donations, withholding, foreign tax) — no expense deduction among them; (2) AEAT non-residents manual, employment income: "la base imponible estará constituida por el importe íntegro, es decir, sin deducción de gasto alguno" (the exception is only for residents of another EU/EEA state); (3) Modelo 151 instructions list no deduction for employment income | https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/irpf-2025/c02-irpf-cuestiones-generales/sujecion-irpf-aspectos-personales/regimen-fiscal-especial-aplicable-trabajadores-desplazados/cuadro-resumen.html ; https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/manual-tributacion-no-residentes/capitulo-03-tributacion-rentas-comunes-nr/otros-rendimientos/rendimientos-trabajo.html ; https://sede.agenciatributaria.gob.es/Sede/eu_es/todas-gestiones/impuestos-tasas/impuesto-sobre-renta-personas-fisicas/modelo-151-decla_____los-trabajadores-desplazados-espanol_/instrucciones-cumplimentacion-ejercicio-2023-siguientes.html | OK — file is right; upgrade to VERIFIED (official AEAT chain). Statute text art. 24.1 TRLIRNR itself not opened |
| Beckham conditions / duration / family | 5 prior years non-resident; contract, director, entrepreneur, highly qualified; year of move + 5; family from 2023 | identical in the 2025 cuadro resumen | same cuadro resumen | OK |
| VAT 21% / food 10% / rent exempt | as file (VERIFIED by researcher, AEAT) | not re-opened | — | not re-checked |

## Recomputation (independent recalculation, FX 0.912159)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 61,364.26 | 61,364.26 | 0 | 50.33% | 50.33% | 0.00 |
| P1 200k | 110,442.69 | 110,442.69 | 0 | 49.50% | 49.50% | 0.00 |
| P2 100k (joint) | 58,939.85 | 58,939.85 | 0 | 48.35% | 48.35% | 0.00 |
| P3 100k Beckham | 56,286.65 | 56,286.65 | 0 | 46.17% | 46.17% | 0.00 |
| P3 200k Beckham | 88,037.73 | 88,037.73 | 0 | 39.46% | 39.46% | 0.00 |

## Method / shape checks
- JSON shape OK. Note a cross-country convention problem: here `income_tax_usd` = state + Madrid (29,537.54) and `local_tax_usd` (14,092.96) is the Madrid part again; in CA and US files `income_tax_usd` is the national part only. Anyone summing income_tax + local_tax across files will double-count Spain. Pick one convention for all files.
- P2 joint return chosen as the better option (stated); no universal child benefit — fine.
- Non-tax mandatory 0 — fine.
- VAT basket uses 10% for food (4% for basics noted as sensitivity) — fine.

## Required corrections
1. Beckham base: replace the Andersen (SECONDARY) line with the AEAT chain above → VERIFIED: 24% of gross employment income, employee SS not deductible.
2. Cite the 2026 AEAT withholding algorithm for the 2026 state scale and minimums (instead of "2025 manual + PwC").
3. Add one line: the only 2026 mid-year IRPF change found (RDL 23/2026, from 10.9.2026) concerns La Palma and does not affect Madrid.
4. Harmonise `income_tax_usd` meaning with other countries (national only, or say "incl. regional" in a field note).
Verdict: OK — numbers reproduce to the cent; no material error.
