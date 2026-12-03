# Verification — Serbia (RS), Belgrade — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| P3 newly settled taxpayer (art. 15v PIT Law) | salary-tax base (salary − non-taxable amount) cut by 70%; 5 years; not predominantly in Serbia in the 24 months before the contract; indefinite contract with an unrelated resident employer; salary > 439,692 RSD/month | confirmed word for word: base of art. 15a(2) "umanjena za 70%"; 24-month test (or <40 + studying abroad 12 months, threshold 293,128); qualified employer = resident, not related to previous employer; must become resident by centre of vital interests and treaty residence; 5 years from the contract, regardless of employer changes; starts from the month the proof is obtained | https://www.paragraf.rs/propisi_download/zakon-o-porezu-na-dohodak-gradjana.pdf (curl, art. 15v, 12a) | OK |
| P3 contributions | employee AND employer contribution base = salary −70% | confirmed: art. 15a Contributions Law "Osnovica doprinosa za zaposlene i za poslodavce … je zarada umanjena za 70%" | https://www.paragraf.rs/propisi_download/zakon-o-doprinosima-za-obavezno-socijalno-osiguranje.pdf | OK |
| P3 thresholds 439,692 / 293,128 | as above | art. 12a: = 3 and 2 average monthly salaries (Sept–Aug); 3 × 146,564 = 439,692 — consistent with the average behind the max base | same PIT PDF | OK |
| P3 in annual PIT | exempt 70% left out of annual income (assumption, sensitivity shown) | art. 87(2)(1) counts "zarada iz čl. 15a do 15v"; neither the law nor the MoF explanation of 30.03.2026 says whether the 70% part is included | same PIT PDF; https://www.neobilten.com/wp-content/uploads/2026/04/Objasnjenje-u-vezi-sa-godisnjim-porezom-na-dohodak-gradjana-za-2025.-godinu.docx | UNCLEAR (file flags it correctly) |
| Max monthly contribution base 2026 | 732,820 RSD (press + derivation) | 732,820 RSD for 1.1–31.12.2026, Sl. glasnik RS 112/2025 (legal portal table); = 5 × 146,564, consistent with art. 12a thresholds | https://www.pravniportal.com/?p=13712 | OK (legal portal, gazette ref; official MoF notice itself not opened) |
| "Minimum base 51,297 RSD (VERIFIED)" | general minimum base | the notice opened is for artists, clergy and farmers (art. 25–27 ZDOSO), not employees; used only to derive the average wage, so harmless | https://www.neobilten.com/wp-content/uploads/2025/12/Iznos-najnize-mesecne-osnovice-doprinosa-za-obavezno-socijalno-osiguranje-za-osiguranike-iz-cl.-25-26-i-27.-ZDOSO-Sl.gl_.112-25.pdf | OK (label imprecise) |
| Annual PIT (art. 87–89) | threshold 3 × AAS; deductions 40% AAS + 15% AAS per dependant, ≤ 50%; 10% to 6 × AAS, 15% above | confirmed (art. 88: 40% / 15%, cap 50% of income for taxation; art. 89 rates) | same PIT PDF | OK |
| Non-taxable amount 34,221 | 2026 | not re-opened (file opened MoF docx); consistent with PwC | — | OK (accepted) |
| Contribution rates 19.9% / 15.15% | PIO 14+10, health 5.15+5.15, unemployment 0.75 | not re-read line by line; file cites art. 44 of the same PDF | — | OK (accepted) |
| FX | 107.8174 RSD/USD | 107.8174 (NBS list no. 224, 24.11.2026) | https://webappcenter.nbs.rs/ExchangeRateWebApp/ExchangeRate/CurrentMiddleRate | OK |
| Child allowance (P2) | means-tested, not eligible | not re-opened | — | UNCLEAR (plausible) |

## Recomputation (independent recalculation)
| profile | file total to state / share | mine | diff |
|---|---|---|---|
| P1 100k | $45,372 / 40.38% | $45,372 / 40.38% | 0 |
| P1 200k | $70,981 / 33.43% | $70,981 / 33.43% | 0 |
| P2 100k | $45,076 / 40.12% | $45,076 / 40.12% | 0 |
| P3 100k | $20,720 / 19.82% | $20,720 / 19.82% | 0 |
| P3 200k | $41,545 / 19.87% | $41,545 / 19.87% | 0 |

## Arithmetic / shape / method
- .md = .json; JSON shape OK. Annual PIT included (good), age 40+ assumption stated, AAS 2025 used for 2026 (stated). VAT basket OK; no local tax (art. 1). Method followed.

## Required corrections
None to the numbers. Optional: relabel the 51,297 notice (artists/clergy/farmers), cite Sl. glasnik 112/2025 for the max base, and keep the P3 annual-PIT caveat visible in the article (up to $13k at $200k).
