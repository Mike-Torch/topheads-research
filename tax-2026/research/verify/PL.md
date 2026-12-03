# Verification — Poland (PL), Warsaw — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| PIT scale (art. 27) | 12% − 3,600 PLN to 120,000; 10,800 + 32% above | same text in the consolidated PIT Act | https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf (Dz.U. 2026 poz. 592, consolidated text of 17.04.2026; art. 27(1)) | OK (now VERIFIED) |
| Employee costs of earning | 250 PLN/month, max 3,000/yr | same (art. 22(2)(1)) | same PDF | OK |
| Solidarity levy | 4% above 1,000,000 PLN of income less social ZUS | 4% of the excess over 1,000,000 PLN of income under art. 27, 30b, 30c, 30f, reduced by social contributions (art. 30h(1)-(2)) | same PDF | OK |
| Joint filing (art. 6(2)) | 2 × tax on half the joint income (method UNVERIFIED) | confirmed: "w podwójnej wysokości podatku obliczonego od połowy łącznych dochodów małżonków"; art. 6(3): also when one spouse has no income | same PDF | OK (now VERIFIED) |
| Child relief (art. 27f) | 2 × 1,112.04 PLN; income limit only for one child (assumed) | 92.67 PLN/month per child for two children (= 1,112.04/yr each); the 112,000 PLN limit is only in pkt 1 (one child) | same PDF, art. 27f(2) | OK (assumption confirmed) |
| P3 "ulga na powrót" (art. 21(1)(152), (43), (44)) | computed as P3 main case "if eligible"; eligibility of a Russian citizen UNVERIFIED | NOT available to the P3 profile. Art. 21(43)(3): the taxpayer must (a) hold Polish citizenship, a Karta Polaka, or EU/EEA/Swiss citizenship, OR (b) have lived for the 3 preceding calendar years continuously in the EU/EEA/Switzerland, Australia, Chile, Israel, Japan, Canada, Mexico, New Zealand, Korea, UK or USA (or 5 years in Poland earlier). A Russian citizen moving from Russia meets neither. Limit 85,528 PLN/yr, 4 years — confirmed | same PDF, art. 21(1)(152), 21(43)-(44) | WRONG (P3 must equal P1; regime only for the "lived 3 years in EU/listed country" case) |
| "Rodzina 800+" (P2) | NOT in main P2 (UNVERIFIED), shown as alternative | 800.00 PLN per child per month, not means-tested (art. 5(1)); foreigners with a residence card marked "dostęp do rynku pracy" (or Blue Card / ICT permits) living with the children in Poland qualify (art. 1(2)(2)(c)-(e)) if professionally active in Poland in the previous month (art. 1(2a)) and the children's school/preschool obligation is confirmed (art. 1(3a)… wstrzymanie). An employed P2 earner qualifies → 19,200 PLN/yr | https://api.sejm.gov.pl/eli/acts/DU/2026/508/text.pdf (consolidated act on state help in raising children, Dz.U. 2026 poz. 508) | WRONG (must be in the main P2: benefits 19,200 PLN = $4,704) |
| ZUS cap 2026 | 282,600 PLN | 282,600 PLN (forecast average wage 9,420) | https://api.sejm.gov.pl/eli/acts/MP/2025/1206/text.pdf (M.P. 2025 poz. 1206) | OK (now VERIFIED) |
| ZUS rates | pension 19.52 (9.76+9.76), disability 8.00 (1.5+6.5), sickness 2.45 (employee), accident 1.67 (employer) + FP 2.45 + FGŚP 0.10 | art. 22(1): pension 19.52%, disability 8.00%, sickness 2.45%, accident 0.40–8.12% by risk class; split and FP/FGŚP not re-opened | https://api.sejm.gov.pl/eli/acts/DU/2025/350/text.pdf (art. 22) | OK (totals VERIFIED; split SECONDARY) |
| Health contribution 9% | 9% of gross − social ZUS, uncapped, counted as employee contribution | not re-opened | — | UNCLEAR (standard; PwC sample matches) |
| FX | 4.0819 PLN/USD (NBP 228/A/2026) | 4.0819 | https://api.nbp.pl/api/exchangerates/rates/a/usd/2026-11-20/2026-11-24/?format=json | OK |
| VAT | 23% / food 5% | not re-opened | — | UNCLEAR (not changed) |

## Recomputation (independent recalculation)
| profile | item | file | mine | diff |
|---|---|---|---|---|
| P1 100k | employer / employee (ZUS+health) / PIT / net | $15,477 / $18,323 / $21,725 / $59,952 | same | 0 |
| P1 100k | total to state / share | $60,438 / 52.34% | $60,438 / 52.34% | 0 |
| P1 200k | total to state / share | $111,819 / 50.90% | same | 0 |
| P2 100k | benefits | $0 | $4,704 (800+) | +$4,704 |
| P2 100k | net / total to state / share | $67,258 / $53,730 / 46.53% | $71,962 / $49,412 / 42.79% | +$4,704 / −$4,318 / −3.74 pp |
| P3 100k | total to state / share | $54,282 / 47.01% (ulga applied) | = P1: $60,438 / 52.34% | +$6,156 / +5.33 pp |
| P3 200k | share | 48.10% | = P1: 50.90% | +2.80 pp |
My P2 with 800+ equals the file's own alternative row "P2_100k_with_800plus" (42.8%).

## Arithmetic / shape / method
- .md = .json for P1/P2/P3; JSON shape OK. Health contribution counted as an employee contribution (to NFZ) — consistent with OECD practice, stated.
- Method: PPK excluded as opt-out (fine); no local surtax in Warsaw (fine).

## Required corrections
1. P3: the relief for return is not open to a Russian citizen who moves from Russia (art. 21(43)(3) PIT Act: Polish citizenship / Karta Polaka / EU-EEA-Swiss citizenship, or 3 years' prior residence in the EU/EEA/CH or one of 11 listed countries). Set P3_100k/200k/400k = P1 and regime = none for this profile; mention the regime only as "if you lived 3 years in the EU/UK/US/Canada/Israel… before the move" (85,528 PLN/yr exempt, 4 years). Comp Check regime column should not be used for Russians coming from Russia.
2. P2: include 800+ as a universal benefit (19,200 PLN = $4,704) in the main figures: state share 46.5% → 42.8%; note the foreigner conditions (work-based residence card, work in the previous month, children in Polish schooling).
3. Upgrade PIT scale, art. 6(2), 27f, 30h, 22(2), ZUS cap and ZUS totals to VERIFIED with the ELI/Monitor Polski URLs above.
