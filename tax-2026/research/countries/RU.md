# Russia (RU) — tax burden 2026

- Country: Russian Federation
- City of calculation: whole country (no regional income tax)
- Currency: RUB
- FX: 82.1488 RUB per 1 USD, CBR official rate set for 24.11.2026 (ValCurs Date="24.11.2026"), https://www.cbr.ru/scripts/XML_daily.asp?date_req=24/11/2026 — VERIFIED

## Parameter table

| parameter | value | source URL | status | note |
|---|---|---|---|---|
| NDFL resident scale (income from 01.01.2025, incl. 2026) | 13% up to 2.4m RUB; 312k + 15% on 2.4–5m; 702k + 18% on 5–20m; 3,402k + 20% on 20–50m; 9,402k + 22% above 50m (marginal, only on the excess) | https://www.nalog.gov.ru/html/sites/www.rn54.nalog.ru/deklar/stavki_NDFL_2025.pdf | VERIFIED | FNS regional site, art. 224 НК РФ; title "полученных с 01.01.2025"; no change for 2026 found |
| NDFL non-resident, general | 30% on all income not covered by exceptions | same PDF; also https://www.consultant.ru/law/podborki/stavka_nerezidenta/ ("В общем случае ставка … нерезидента - 30% (п. 3 ст. 224 НК РФ)") | VERIFIED | |
| NDFL non-resident, exceptions taxed on resident scale | employment under patent, ВКС (highly qualified specialist), state resettlement programme, refugees/temporary asylum, crews of RU-flagged vessels, certain remote work and IP-related services (п. 3, 3.1 ст. 224) | same PDF | VERIFIED | EAEU employees not listed in PDF (separately art. 73 EAEU treaty) — not needed for our profiles |
| Tax residency test | individuals actually present in RF ≥183 calendar days within 12 consecutive months (п. 2 ст. 207 НК РФ); short trips abroad <6 months for treatment/study do not interrupt | https://www.consultant.ru/law/podborki/183_dnej_nk_rf/ | VERIFIED | consultant.ru quotes the article text. Final annual status is fixed by results of the calendar year (consultant commentary: "статус утрачивается при нахождении физлица в России менее 183 дней в году") |
| Employer insurance contributions (ОПС+ОМС+ОСС, единый тариф) | 30% within the single base limit; 15.1% above it | https://zakonrf.info/nk/425 (text of п. 3 ст. 425 НК РФ, current edition) | VERIFIED | law text reproduced on a legal-text site; same numbers on kontur.ru/articles/4261 (cross-check). Reduced SME tariffs ignored (we assume a large employer / not SME) |
| Single base limit 2026 | 2,979,000 RUB per person, cumulative from 1 Jan 2026 | https://www.kontur-extern.ru/info/normativ/document/1/502533-postanovlenie-pravitelstva-rf-ot-31-10-2025-n-1705 (Постановление Правительства РФ от 31.10.2025 № 1705, full text) | VERIFIED | |
| Employee social contributions | none — contributions are paid by the employer (payer = employer, ст. 419 НК РФ) | ст. 419/425 НК РФ via sources above | VERIFIED (by construction of ch. 34: payer is the employer) | no withholding from employee for social insurance in RF |
| Employer accident insurance (НС и ПЗ), 2026 | tariffs of 179-ФЗ kept for 2026–2028 by Federal Law 28.11.2025 № 434-ФЗ; class I (office work, lowest risk) = 0.2% of payroll, no cap; up to 8.5% (class XXXII) | https://www.v2b.ru/documents/federalnyy-zakon-ot-28-11-2025-434-fz/ ; https://pravo.ppt.ru/fz/179-fz-22180 | VERIFIED | law texts on legal-text sites. We use class I 0.2% (office employer). It is a mandatory employer contribution to the Social Fund (СФР) |
| FX RUB/USD | 82.1488 (CBR, date 24.11.2026) | https://www.cbr.ru/scripts/XML_daily.asp?date_req=24/11/2026 | VERIFIED | same file: EUR 90.2815, GEL 31.6859, AMD 22.7969 per 100 |
| Standard child deduction (from 2025, valid 2026) | per month per parent: 1,400 RUB 1st child, 2,800 RUB 2nd, 6,000 RUB 3rd+, 12,000 RUB disabled child; applies only until the month in which the cumulative main tax base from 1 Jan exceeds 450,000 RUB | https://www.zakonrf.info/nk/218/ (text of пп. 4 п. 1 ст. 218 НК РФ) | VERIFIED | P2 (one earner, 684,573 RUB/month): limit exceeded in January → deduction = 0. Each parent has own right; spouse has no income → no use |
| Basic personal allowance | none for general taxpayers (п. 1 ст. 218 deductions of 500/3,000 RUB only for listed categories) | https://www.zakonrf.info/nk/218/ | VERIFIED | |
| Family tax payment (семейная налоговая выплата), from 2026 | refund of NDFL paid above 6% for the previous year; parents with 2+ children under 18 (23 if full-time students); family average per-capita income ≤ 1.5 × regional subsistence minimum (previous year); property limits (one car ≤250 hp, housing area caps, land ≤0.25 ha city); parents employed and RF tax residents; no child-support arrears; apply 1 June–1 October of the following year | https://xn--h1alcedd.xn--d1aqf.xn--p1ai/news/kto-mozhet-oformit-semeynuyu-nalogovuyu-vyplatu/ (Госуслуги, 12.09.2025, updated 11.11.2026) | VERIFIED | means-tested. P2: per-capita income 8,214,880/4/12 = 171,143 RUB/month vs threshold 1.5 × 18,939 = 28,409 RUB (national PM) → does NOT qualify |
| Subsistence minimum 2026 (national, per capita) | 18,939 RUB/month from 1 January 2026 | https://xn--90aivcdt6dxbc.xn--p1ai/articles/news/prozhitochnyy-minimum-v-rossii-sostavit-18-939-rubley-s-1-yanvarya/ (объясняем.рф) | VERIFIED (snippet, title only) | used only to show P2 is far above the means test; regional PM (e.g. Moscow) is higher but P2 still ~4–6× above any regional threshold |
| Universal cash child benefit | none: the единое пособие is means-tested (per-capita income below 1 PM); maternity capital is a one-off certificate, not annual income | — | UNVERIFIED (not opened; would be confirmed by sfr.gov.ru page on единое пособие) | P2 benefits = 0 either way, because the family is far above any means test |
| VAT standard rate 2026 | 22% from 1 Jan 2026 (was 20%), Federal Law 28.11.2025 № 425-ФЗ | https://www.nalog.gov.ru/html/sites/www.rn61.nalog.ru/ufns/11176.pdf (FNS letter "О переходе с НДС 20% на 22% с 1 января 2026 года"); https://zakonrf.info/nk/164/ (п. 3 ст. 164: "по налоговой ставке 22 процента") | VERIFIED | |
| VAT reduced rate (food) | 10% on listed food: meat, dairy, eggs, oils, sugar, salt, grain, bread, cereals, flour, pasta, most fish, baby food, vegetables, fruit (п. 2 ст. 164) | https://zakonrf.info/nk/164/ | VERIFIED | basket: food bucket at 10% (the list covers basic food; delicacies at 22% ignored) |
| Residential rent | VAT exempt: "услуг по предоставлению в пользование жилых помещений в жилищном фонде всех форм собственности" (пп. 10 п. 2 ст. 149 НК РФ) | https://www.consultant.ru/law/podborki/pp_10_p_2_st_149/ | VERIFIED | rent bucket VAT = 0 |
| ИП fixed insurance contributions for self, 2026 | 57,390 RUB for income up to 300,000 RUB; plus 1.0% of income above 300,000 RUB; the 1% part capped at 321,818 RUB for 2026 (2025: 53,658 / 300,888; 2027: 61,154 / 342,923) | https://www.zakonrf.info/nk/430/ (п. 1.2 ст. 430 НК РФ) | VERIFIED | for УСН "доходы" the income for the 1% is revenue (ст. 346.15), costs not deducted (п. 9 ст. 430) |
| УСН "доходы" rate | 6% of revenue (п. 1 ст. 346.20); regions may set 1–6% only for activities/criteria set by the Government (edition 04.08.2026) | https://www.kontur-extern.ru/info/normativ/document/1/508469-nalogovyy-kodeks-rossiyskoy-federatsii-chast-vtoraya?pieceId=a346.20 | VERIFIED | P4 uses 6% (no regional reduction assumed) |
| УСН tax reduced by own insurance contributions (ИП without employees) | tax reduced by the full amount of fixed contributions paid, without the 50% limit (п. 3.1 ст. 346.21) | https://www.consultant.ru/document/cons_doc_LAW_190527/439376799049816f213e9f031e678a7e46d6ba11/ (Письмо Минфина 07.12.2015 № 03-11-09/71357) | VERIFIED (Minfin letter; 2015 — the rule is still in п. 3.1 ст. 346.21, cross-check kontur.ru/elba) | the 1% contribution also reduces the tax |
| VAT for УСН payers, 2026 | exempt in 2026 if 2025 income ≤ 20m RUB; the 20m threshold also applies in 2027 and 2028 (law 228-ФЗ of 04.07.2026, art. 145 НК РФ, cancelled the planned cut to 15m and 10m); optional special VAT 5% (income 20–250m in 2025) / 7% (250–450m); indexed 2026 switch points 272.5m / 490.5m | https://www.nalog.gov.ru/html/sites/www.rn35.nalog.ru/fils/doc/metodich_nds26.pdf (FNS "Методические рекомендации по НДС для УСН'2026") ; https://www.garant.ru/hotlaw/federal/2154941/ (228-ФЗ) | VERIFIED | P4 revenue 8.2m RUB < 20m → no VAT. |
| НПД (self-employed) | 4% on income from individuals, 6% from legal entities and ИП; annual income limit 2.4m RUB; available to citizens of RF, EAEU and Ukraine without employees; pension insurance voluntary | https://www.nalog.gov.ru/html/sites/www.rn10.nalog.ru/informmaterial/2026/NPD100626.pdf (FNS Karelia, 2026 leaflet; 422-ФЗ) | VERIFIED | P4 revenue 8.2m RUB > 2.4m → НПД not available; income from foreign clients — rule not on this page (UNVERIFIED) |

## Method notes and assumptions
- Whole country: no regional or municipal income tax in Russia (NDFL is federal, split between budgets internally).
- Employee is a Russian tax resident (≥183 days). Employer is a large company (not SME, so no reduced 15% SME tariff),
  office work → accident insurance class I, 0.2%.
- Employer layer = единый тариф 30% up to 2,979,000 RUB + 15.1% above (covers pension ОПС, health ОМС, social ОСС) +
  0.2% НС и ПЗ. These are taxes in the OECD sense (compulsory, unrequited payments to government funds).
- Employee layer: none. NDFL is withheld by the employer.
- P2: Russia has no joint filing. Child deduction stops in the month cumulative income exceeds 450,000 RUB → zero at
  684,573 RUB/month. Family tax payment is means-tested → not available. No universal cash child benefit.
- P3: Russia is the origin country of the relocant; there is no special regime for a Russian citizen. For foreigners
  the ВКС (highly qualified specialist) regime taxes non-residents on the resident scale — not computed.
- P4: ИП on УСН 6% "доходы". НПД is not possible (limit 2.4m RUB). Fixed contributions 57,390 + 1% over 300k reduce the
  УСН tax in full (ИП without employees). No VAT on sales in 2026 (income ≤ 20m RUB). 10% costs reduce cash but not
  the УСН base. Russian ИП with foreign clients: income is taxed the same way (currency control rules aside).
- VAT basket: rent 30% → 0 (exempt, пп. 10 п. 2 ст. 149); food 15% → 10%; other 40% → 22%; exempt services 15% → 0.
  Effective VAT on net = 0.15×10/110 + 0.40×22/122 = 8.577%.
- No non-tax mandatory payments for an employee in Russia: ОМС is part of the employer tariff; no mandatory private
  pension saving by the employee (the freeze of the funded pension component is from memory — UNVERIFIED, but it
  would not add a payment in any case).

## Results (RU model output)

### P1 / P2 (RUB; USD in brackets)

| item | P1_50k | P1_100k | P1_200k | P1_400k | P2_100k |
|---|---|---|---|---|---|
| Gross | 4,107,440 (50,000) | 8,214,880 (100,000) | 16,429,760 (200,000) | 32,859,520 (400,000) | 8,214,880 (100,000) |
| Employer contributions (30%/15.1% + 0.2%) | 1,072,309 (13,053) | 1,700,748 (20,703) | 2,957,624 (36,003) | 5,471,378 (66,603) | 1,700,748 (20,703) |
| Total employer cost | 5,179,749 (63,053) | 9,915,628 (120,703) | 19,387,384 (236,003) | 38,330,898 (466,603) | 9,915,628 (120,703) |
| Employee contributions | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Child deduction used | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Income tax (NDFL, national) | 568,116 (6,916) | 1,280,678 (15,590) | 2,759,357 (33,590) | 5,973,904 (72,721) | 1,280,678 (15,590) |
| Local tax | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Child benefits | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| Net take-home | 3,539,324 (43,084) | 6,934,202 (84,410) | 13,670,403 (166,410) | 26,885,616 (327,279) | 6,934,202 (84,410) |
| VAT on spending | 303,559 (3,695) | 594,729 (7,240) | 1,172,476 (14,273) | 2,305,912 (28,070) | 594,729 (7,240) |
| Total to the state | 1,943,984 (23,664) | 3,576,155 (43,533) | 6,889,458 (83,866) | 13,751,194 (167,394) | 3,576,155 (43,533) |
| Net after VAT | 3,235,765 (39,389) | 6,339,472 (77,171) | 12,497,927 (152,138) | 24,579,704 (299,210) | 6,339,472 (77,171) |
| Non-tax mandatory payments | 0 (0) | 0 (0) | 0 (0) | 0 (0) | 0 (0) |
| State share of employer cost | 37.5% | 36.1% | 35.5% | 35.9% | 36.1% |
| Share of gross kept after tax | 86.2% | 84.4% | 83.2% | 81.8% | 84.4% |

### P4 freelancer, ИП on УСН 6% (RUB; USD in brackets)

| item | value |
|---|---|
| Revenue | 8,214,880 (100,000) |
| Costs (10%) | 821,488 (10,000) |
| ИП insurance contributions | 136,539 (1,662) |
| УСН 6% before reduction | 492,893 (6,000) |
| УСН tax payable | 356,354 (4,338) |
| Net | 6,900,499 (84,000) |
| VAT on spending | 591,839 (7,204) |
| Total to the state | 1,084,731 (13,204) |
| State share of (revenue − costs) | 14.7% |
| НПД available? | False |

### Comp Check anchors, employee-side effective rate (NDFL / gross; no employee contributions)

| gross USD | resident (standard) | non-resident general 30% |
|---|---|---|
| 50,000 | 13.83% | 30% |
| 100,000 | 15.59% | 30% |
| 150,000 | 16.39% | 30% |
| 200,000 | 16.79% | 30% |
| 300,000 | 17.57% | 30% |
| 500,000 | 18.54% | 30% |
| 1,000,000 | 20.05% | 30% |

P3: none (see method notes). Total to the state = employer contributions + NDFL + VAT − benefits.

## Comp Check anchors
See the last table above. Employee-side rate = NDFL / gross (no employee contributions in Russia).
Standard resident: 13.83% (50k), 15.59% (100k), 16.39% (150k), 16.79% (200k), 17.57% (300k), 18.54% (500k), 20.05% (1m).
Comp Check today (compcheck_rates.json, key "moscow"): 16.53% / 16.53% / 16.53% / 16.9% / 17.79% / 18.67% / 20.22% —
too high at 50k–150k by 2.7 / 0.9 / 0.1 pp (it looks like a flat value was used below 200k). Regime: none; for
reference a non-resident without an exception pays a flat 30%.

## Relocation notes
- Tax residency: ≥183 days in RF within 12 consecutive months (п. 2 ст. 207); the annual status is fixed by the
  calendar year. Residency is lost by spending fewer than 183 days in Russia in the year.
  Source: https://www.consultant.ru/law/podborki/183_dnej_nk_rf/ (VERIFIED).
- Worldwide vs territorial: residents are taxed on income "от источников в Российской Федерации и (или) от
  источников за пределами Российской Федерации"; non-residents only on Russian-source income (ст. 209).
  Source: https://www.zakonrf.info/nk/209/ (VERIFIED). A resident employed by a foreign employer declares the income
  himself (3-НДФЛ) and pays NDFL on the same scale — declaration mechanics UNVERIFIED (ст. 228).
- Non-residents: 30% general rate; exceptions on the resident scale include ВКС, patent workers, refugees and
  certain remote work for Russian organisations (FNS PDF above). So a Russian who leaves and keeps a Russian
  employer remotely may still pay 13–22% rather than 30% — check п. 3.1 ст. 224 for the exact remote-work wording.
- Treaties: for the 2023 suspension see RU_treaty_suspension.md (decree № 585, 38 states).
- Healthcare and state pension are financed through the employer tariff (ОМС and ОПС inside the 30%/15.1%), not
  paid separately by the employee.

## Cross-check
- NDFL function checked against worked examples in Kontur (https://kontur.ru/articles/5589): 6.6m → 990,000 RUB
  (exact); 36m → "6,6 млн" (ours 6,602,000); 60m → "11,6 млн" (ours 11,602,000). Difference 0 (rounding only).
- P1 at USD 100k: NDFL = 702,000 + 18% × (8,214,880 − 5,000,000) = 1,280,678 RUB, consistent with the FNS cumulative
  amounts ("702 тыс.руб. + 18% от суммы свыше 5 млн.руб."). No official FNS calculator page could be opened
  (nalog.gov.ru HTML pages returned client_error).

## Open questions / unverified
- единое пособие (means-tested) not opened on sfr.gov.ru; it does not change P2 (family far above any means test).
- ВКС contribution treatment not verified (not needed).
- НПД with foreign clients not verified (not usable at this income anyway).
- nalog.gov.ru HTML pages (news, tariffs) could not be fetched; FNS PDFs and law texts were used instead.
