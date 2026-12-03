# Verification: Kazakhstan (KZ) — checker's file (independent check, 2026-11-25)

Researcher file: countries/KZ.md / .json. Nothing below is copied from it without re-opening the source.

## Parameter check
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX KZT/USD 24.11.2026 | 455.12 | 455.12 (NBK RSS, USD description 455.12) | https://nationalbank.kz/rss/get_rates.cfm?fdate=24.11.2026 | OK |
| PIT scale 2026 | 10% up to 8,500 MCI/yr, 15% above | same: «жылына 8500 АЕК-ға дейінгі табысқа – 10%; 8 500 АЕК-дан асатын табыс бөлігіне – 15%» (KGD East-Kazakhstan, gov.kz, 11.06.2026) | https://www.gov.kz/memleket/entities/kgd-vko/press/article/details/236115 | OK (now VERIFIED, official) |
| Basic deduction | 30 MCI/month, max 360 MCI/yr | same, official example 129,750/month, 1,557,000/yr | same gov.kz page | OK (VERIFIED) |
| MCI 2026 | 4,325 (derived) | 4,325 stated on the official page | same gov.kz page | OK (VERIFIED) |
| Social tax rate | 6%, not reduced by social contributions | 6% from 2026, «исключена необходимость уменьшать сумму социального налога на сумму социальных отчислений» (KGD Kostanay, 14.01.2026) | https://www.gov.kz/memleket/entities/kgd-kostanay/press/news/details/1141317?lang=ru | OK (VERIFIED) |
| Social tax BASE | gross (6% × gross); file flags as unconfirmed | gross − OPV − VOSMS (Tax Code 2026 art. 556 p.2 exclusions, art. 558; worked example: 100,000 → OPV 10,000, VOSMS 2,000 → SN = 88,000 × 6% = 5,280); Kaspi guide: «(доход работника – ОПВ – ВОСМС) х 6%», min 14 MRP | https://pro1c.kz/news/zakonodatelstvo/stavka-sotsialnogo-naloga-snizhena/ ; https://guide.kaspi.kz/partner/ru/tax/conditions/general-mode/q2759 | WRONG (two secondary sources agree; official text of art. 556 not opened). Effect: social tax at 100k USD 5,346 not 6,000; at 200k 11,274 not 12,000 |
| OPV employee 10%, cap 50 MZP/month | 10%, cap KZT 4,250,000 base | 10%, max 425,000/month (= 50 × 85,000 × 10%) | https://guide.kaspi.kz/partner/ru/tax/conditions/general-mode/q2759 | OK (secondary, consistent) |
| OPVR employer 3.5% | 3.5%, base 1–50 MZP | 3.5%, 2,975–148,750/month (= 1 and 50 MZP) | same Kaspi page | OK (secondary) |
| VOSMS employee 2%, cap 20 MZP | 2%, cap 1,700,000 | 2%, max 34,000/month | same Kaspi page | OK (secondary) |
| OOSMS employer 3%, cap 40 MZP | 3%, cap 3,400,000 | 3%, max 102,000/month | same Kaspi page | OK (secondary) |
| SO employer 5%, cap 7 MZP | 5% on gross, cap 595,000 | 5%, 4,250–29,750/month; base is income − OPV (pro1c example (100,000 − 10,000) × 5%) | Kaspi + pro1c | OK at all profile incomes (cap binds; base detail irrelevant above 7 MZP) |
| MZP 2026 | 85,000 | 85,000 implied by every cap above (425,000/10%/50; 29,750/5%/7) | Kaspi page | OK (secondary, consistent) |
| VAT standard 2026 | 16% | «16% — базовая ставка НДС»; 5% medicines/medical services (10% from 2027); 10% domestic periodicals; no reduced food rate on the page (KGD, 19.12.2025) | https://www.gov.kz/memleket/entities/kgd/press/news/details/1128796?lang=ru | OK (VERIFIED) |
| VAT food | 16% (no reduced rate) | no food rate in the official list of reduced rates | same KGD page | OK |
| VAT on residential rent | "exemption not confirmed (assumed exempt)" | the exemption is ABOLISHED from 2026: «С 2026 года отменяется освобождение от НДС - реализация или сдача в аренду жилого помещения и квартир» (KGD deputy chairman); KGD page lists rent of a residential building as non-VAT only for pre-2026 lease-with-buyout contracts | https://www.nur.kz/nurfin/economy/2289873-usloviya-oplaty-nds-za-arendu-kvartir-peresmotryat-s-2026-goda/ (news, quotes KGD) ; KGD page above | UNCLEAR → note WRONG: keeping rent at 0 is defensible only as "private landlord below the VAT registration threshold"; the file must say rent from a VAT-registered landlord now carries 16% (sensitivity: +30%×16/116 = +4.14 pp of spending) |
| P3 regime | none | not re-checked beyond PwC (no official "none" statement exists to open); Astana Hub employee exemptions are employer-specific | — | OK (accepted, SECONDARY) |
| Child benefits (P2) | none universal for ages 6/10 | not found either; note: the "National Fund for Children" credits an annual amount to every child's savings account (usable at 18) — not cash to the family, amount for 2026 not verified, so not counted | — | OK (accepted), add a note |
| P4 simplified regime | not computed (UNVERIFIED) | base rate of the simplified-declaration regime 4% in 2026, akimat/maslikhat may move it ±50% (2–6%); reduced in Almaty, Almaty figure not confirmed | https://mybuh.kz/news/ponizhennye-stavki-na-snr-uproshchenka-v-2026-godu/ | UNCLEAR (P4 still missing; official Almaty decision not opened) |
| Local income tax Almaty | none | none (no local PIT in the official KGD PIT page either) | gov.kz kgd-vko page above | OK |
| DTT RU–KZ, not suspended | not on Decree 585 list | not re-opened (shared note); accepted | — | OK (not re-checked) |

## Recomputation (independent recalculation), USD
| profile | item | file | mine (social tax on gross − OPV − VOSMS) | diff USD | diff pp |
|---|---|---|---|---|---|
| P1 100k | employer tax-like contrib | 9,474 | 8,820 | −654 | |
| P1 100k | income tax | 8,814 | 8,814 | 0 | |
| P1 100k | net cash | 80,290 | 80,290 | 0 | |
| P1 100k | VAT | 6,091 | 6,091 | 0 | |
| P1 100k | total to state | 25,275 | 24,621 | −654 | state share 22.37% → 21.92% (−0.45 pp) |
| P1 200k | total to state | 52,464 | 51,738 | −726 | 23.91% → 23.66% (−0.25 pp) |
| P2 100k | total to state | 25,275 | 24,621 | −654 | −0.45 pp |
With the file's own assumption (6% on gross) the recalculation reproduces every file number to the dollar, so the arithmetic is right; only the social-tax base differs. Employee-side Comp Check rates (PIT + VOSMS) are unaffected: 9.71% at 100k, 12.26% at 200k — match.

JSON: shape OK (all keys present; P3/P4 null on purpose); total_to_state, employer cost (includes non-tax OPVR, documented), state share and net_after_vat match the .md within USD 1.

## Required corrections
1. Social tax base: use gross − OPV − VOSMS (Tax Code 2026 art. 556 p.2 / art. 558, per pro1c worked example and Kaspi guide), min 14 MRP/month. Total to state −USD 654 at 100k, −726 at 200k, state share −0.45 pp / −0.25 pp. Ideally confirm on the official code text (adilet requires auth; try online.zakon.kz or a KGD explanation).
2. Upgrade PIT scale, basic deduction and MRP 4,325 to VERIFIED with the gov.kz KGD page (11.06.2026); VAT 16% / 5% / 10% to VERIFIED with the KGD page of 19.12.2025.
3. Rewrite the rent note: the VAT exemption for residential rent was abolished from 2026; rent stays at 0 only on the assumption of a private landlord below the VAT threshold; say so.
4. P4 still missing: base 4% simplified-declaration rate (2–6% by region), Almaty reduced rate to be confirmed from the Almaty decision; IE social self-payments; registration needs a residence permit (to be verified).
5. Optional note on the National Fund for Children (non-cash, not counted).
