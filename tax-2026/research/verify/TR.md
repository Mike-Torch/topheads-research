# Verification — Turkey (TR), Istanbul — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| Wage income tax tariff 2026 (GVK 103) | 15% ≤190,000; 20% ≤400,000; 27% ≤1,500,000 (wage); 35% ≤5,300,000; 40% above; cumulative 28,500 / 70,500 / 367,500 / 1,697,500 | same: 190,000 / 400,000 / 1,000,000 (wage 1,500,000) / 5,300,000; cumulative 28,500; 70,500; 232,500 (wage 367,500); 1,737,500 (wage 1,697,500) | https://www.resmigazete.gov.tr/eskiler/2025/12/20251231M5-30.pdf (GVK Genel Tebliği Seri No 332, RG 31.12.2025 no 33124 5th suppl., art. 3(3); read as rendered page image) | OK (now VERIFIED official, was SECONDARY) |
| Non-wage tariff (P4) | 27% band ends at 1,000,000 | same | same | OK |
| Employer SSC 2026 (4/a) | 20.75% + 2% unemployment = 22.75% | 21.75% + 2% unemployment = 23.75%: Law 7566 art. 23 raised the employer MYÖ (pension) share from 11% to 12% from January 2026 (short-term 2.25% + MYÖ 12% + GSS 7.5%) | https://www.resmigazete.gov.tr/eskiler/2025/12/20251219-1.htm (Law 7566, RG 19.12.2025, art. 23 + art. 38(ç) entry into force Jan 2026); split table https://kpmgvergi.com/pratik-bilgiler/4/2 | WRONG (file uses the 2025 rate) |
| Employer incentive variant | 4 points → 16.75% | from Jan 2026 the incentive is 2 points for non-manufacturing (→19.75% + 2% UI), 5 points only for manufacturing | Law 7566 art. 23 ("dört" → "iki" in 5510 art. 81(1)(ı)); https://kpmgvergi.com/pratik-bilgiler/4/2 | WRONG (variant only) |
| SSC ceiling 2026 | 297,270/month (9 × floor) | 297,270.00/month; ×9 multiplier from Law 7566 art. 24 (was 7.5) | Law 7566 art. 24 (same URL); SGK Genelge 2026/2 text at https://www.lexpera.com.tr/resmi-gazete/metin/prime-esas-kazanclar-alt-ve-ust-sinirlari-ile-bazi-islemlere-esas-tutarlar-konulu-07-01-2026-tarihli | OK |
| SSC floor / gross minimum wage 2026 | 33,030/month | 33,030.00/month; SGK circular: daily minimum wage TRY 1,101 (×30 = 33,030) | SGK Genelge 2026/2 (lexpera copy, same URL) | OK |
| Employee SSC | 14% + 1% UI = 15% | 9% MYÖ + 5% GSS + 1% UI = 15% (Law 7566: MYÖ total 21% of which employer 12% → employee 9%) | Law 7566 art. 23; https://kpmgvergi.com/pratik-bilgiler/4/2 | OK |
| Minimum-wage income-tax exemption | applied: annual exempt tax = tariff(33,030×0.85×12) = 57,881.20; stamp exempt 3,008.37 (file: UNVERIFIED) | exists in 2026: monthly exemption 4,211.33 (= 15% × 28,075.50) and stamp exemption 250.70; GİB announcement: from 1 July 2026 the exemption is 4,537.75 — exactly the cumulative-base amount when the minimum wage's cumulative base crosses 190,000 in July, so the annual sum 57,881.20 is right and the minimum wage did not change mid-year | https://kpmgvergi.com/pratik-bilgiler/3/4 (SECONDARY); GİB notice reproduced at https://www.alomaliye.com/2026/08/04/muhsgk-asgari-ucret-istisna-gv-tutarinin-guncellenmesine-iliskin-duyuru/ ; GVK text at mevzuat.gov.tr was blocked | OK (SECONDARY + official notice via reproduction; legal text not opened) |
| Stamp tax on wages | 0.759% | 0.759% consistent with KPMG's exemption 250.70 = 0.759% × 33,030 | https://kpmgvergi.com/pratik-bilgiler/3/4 | OK (SECONDARY) |
| Child benefit (P2, children 6 and 10) | none | official monthly support (1,500 TRY 2nd child, 5,000 TRY 3rd+) is only for children born from 1.1.2025 and paid until age 5 → this family gets nothing | https://aile.gov.tr/haberler/ekim-ayi-dogum-yardimi-odemeleri-hesaplara-yatirildi/ | OK (now VERIFIED) |
| FX | 50.5376 TRY/USD (CBRT ForexBuying 24.11.2026) | 50.5376 (bulletin 2026/221) | https://www.tcmb.gov.tr/kurlar/202611/24112026.xml (curl) | OK |
| VAT | 20% / food 10% | not re-opened (PwC only in file); 10% food is a reasonable middle (bread etc. 1%) | — | UNCLEAR (not changed) |
| P3 (Law 7582) | no regime for local salary → P3 = P1 | not re-opened | — | UNCLEAR (logic plausible) |

## Recomputation (independent recalculation, FX 50.5376)
| profile | item | file | mine | diff |
|---|---|---|---|---|
| P1 100k | employer contrib | $16,058 | $16,764 | +$706 |
| P1 100k | employee contrib / income tax / net | $10,588 / $27,732 / $61,680 | same | 0 |
| P1 100k | total to state | $59,331 | $60,037 | +$706 |
| P1 100k | state share of employer cost | 51.12% | 51.42% | +0.30 pp |
| P1 200k | total to state | $104,136 | $104,842 | +$706 |
| P1 200k | state share | 48.20% | 48.37% | +0.17 pp |
| P2 100k | same as P1 100k | 51.12% | 51.42% | +0.30 pp |
Employee-side Comp Check rates are unaffected (employer rate only).

## Arithmetic / shape / method
- .md tables match .json (P1_100k employer ₺811,547 = $16,058.28; total $59,331.18). JSON shape as in the brief (all 9 profiles, comp_check, unverified). OK.
- VAT basket, no non-tax payments, no local tax, benefits = 0: method followed. OK.

## Required corrections
1. Employer SSC for 2026 = 21.75% + 2% UI = 23.75% (Law 7566 art. 23, employer pension share 11%→12% from Jan 2026). Fix ER_SSC 0.2075 → 0.2175 everywhere (P1, P2, P3; employer cost, total to state, shares). P1 100k/200k/400k and P2: +TRY 35,672 (+$706) employer contribution.
2. Employer incentive variant: 2 points for non-manufacturing from 2026 (→ 19.75% + 2%), 5 points only for manufacturing; the "4 points → 16.75%" text is the 2025 rule.
3. Upgrade the tariff line to VERIFIED with the Resmi Gazete source (GVK Genel Tebliği 332), and the SSC ceiling/floor to the SGK circular 2026/2 + Law 7566 art. 24.
4. Child benefit: cite aile.gov.tr (support only for children born from 2025, to age 5) instead of "UNVERIFIED".
5. P4 (not in my scope, noted): SGK circular 2026/2 gives the 4/1(b) rate as 35.75% in 2026 (MYÖ 20%→21% per Law 7566); the file's Bağ-Kur assumption (34.75% less 5 points) should be rechecked.
