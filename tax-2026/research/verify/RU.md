# Verification: Russia (RU) — checker's file (independent check, 2026-11-25)

Researcher file: countries/RU.md / .json.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX RUB/USD 24.11.2026 | 82.1488 | 82,1488 (CBR XML, ValCurs Date="24.11.2026") | https://www.cbr.ru/scripts/XML_daily.asp?date_req=24/11/2026 | OK (VERIFIED) |
| NDFL resident scale | 13% / 312k+15% / 702k+18% / 3,402k+20% / 9,402k+22% at 2.4 / 5 / 20 / 50 m | same, FNS table «полученных с 01.01.2025» | https://www.nalog.gov.ru/html/sites/www.rn54.nalog.ru/deklar/stavki_NDFL_2025.pdf | OK (VERIFIED; no 2026 change found) |
| NDFL non-resident | 30% | 30% «Все доходы … за исключением указанных в абзацах 2-9 п.3 ст.224» | same PDF | OK |
| Contribution base 2026 | 2,979,000 | «не превышающую 2979000 рублей нарастающим итогом с 1 января 2026 г.» — Government Decree 31.10.2025 No. 1705 | https://www.kontur-extern.ru/info/normativ/document/1/502533-postanovlenie-pravitelstva-rf-ot-31-10-2025-n-1705 | OK (VERIFIED, decree text) |
| Employer single tariff | 30% within base, 15.1% above | same (art. 425 p.3, current edition on a legal-text site) | https://zakonrf.info/nk/425 | OK |
| Accident insurance 0.2% class I | 0.2% | not re-opened | — | not re-checked (small: 0.2% of gross) |
| Employee contributions | none | none (payer is the employer under ch. 34) | art. 425 above | OK |
| VAT 2026 | 22%, food 10% | 22% from 01.01.2026 under Federal Law 28.11.2025 No. 425-FZ (FNS letter); the letter is silent on 10% | https://www.nalog.gov.ru/html/sites/www.rn61.nalog.ru/ufns/11176.pdf | OK (22% VERIFIED; 10% accepted from the file's art. 164 p.2 source) |
| Child deduction | 1,400 / 2,800 / 6,000, stops after 450,000 cumulative | same (art. 218 p.1 pp.4 text) | https://www.zakonrf.info/nk/218/ | OK → P2 deduction 0 at this income |
| Family tax payment / единое пособие | means-tested, family not eligible | not re-opened; per-capita income ~171k RUB/month is several times any regional subsistence minimum, so conclusion is robust | — | OK (not re-checked) |
| P3 | none for a Russian citizen | agreed (origin country) | — | OK |

## Recomputation (independent recalculation), USD
| profile | item | file | mine | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | employer contrib / NDFL / VAT | 20,703 / 15,590 / 7,240 | 20,703 / 15,590 / 7,240 | 0 | |
| P1 100k | total to state | 43,533 | 43,533 | 0 | state share 36.07% (0) |
| P1 200k | total to state | 83,866 | 83,866 | 0 | 35.54% (0) |
| P2 100k | total to state | 43,533 | 43,533 | 0 | 0 |
P4 (УСН 6%) re-added by hand: contributions 57,390 + 1% × (8,214,880 − 300,000) = 136,539; УСН 492,893 − 136,539 = 356,354; total with VAT 1,084,732 RUB — matches.

JSON: P1/P2/P4 consistent. P3 objects are `{"regime":"none",…}` rather than null (cosmetic, same as AM). P4 `state_share_of_employer_cost` = 13.2% is on revenue, the .md shows 14.7% on revenue − costs: label both the same way.

## Required corrections
None that change numbers. Cosmetic: P3 as null or documented object; P4 state-share base stated consistently between .md (revenue − costs) and .json (revenue).
