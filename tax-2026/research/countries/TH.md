# Thailand (TH) — Bangkok — tax burden 2026

Researched on 25.11.2026.
Parameters: PwC Worldwide Tax Summaries, Thailand, last reviewed 24 Aug 2026 (SECONDARY), upgraded after the
independent check of 25.11.2026: PIT scale and the LTR 17% base/conditions from Revenue Department pages (VERIFIED);
SSF ceiling from the 2025 Ministerial Regulation (press reports). BOI (LTR visa) pages could not be opened.

- Currency THB; FX 33.9296 THB per USD (ECB reference rates 24.11.2026: THB/EUR 37.197 ÷ USD/EUR 1.0963),
  https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml — VERIFIED (file downloaded)
- No city income tax in Bangkok.

## Parameters
| Parameter | Value | Source | Status | Note |
|---|---|---|---|---|
| PIT scale (net income, THB) | 0–150k exempt; 150–300k 5%; 300–500k 10%; 500–750k 15%; 750k–1m 20%; 1–2m 25%; 2–5m 30%; >5m 35% | https://www.rd.go.th/59670.html ; https://taxsummaries.pwc.com/thailand/individual/taxes-on-personal-income | VERIFIED | Revenue Department: scale for tax year 2560 onward (first band exempt, Royal Decree 470); PwC "significant developments" (rev. 24.08.2026) lists no later change |
| Employment expense deduction | 50%, cap THB 100,000 | https://taxsummaries.pwc.com/thailand/individual/deductions | SECONDARY | |
| Personal allowance | THB 60,000 | same | SECONDARY | |
| Spouse allowance | THB 60,000 if spouse does not file | same | SECONDARY | |
| Child allowance | THB 30,000 per child; +30,000 for 2nd child onward born 2018 or later | same | SECONDARY | P2: older child born 2016 → 30k, younger born 2020 → 60k |
| Social security | employee 5% of wage, wage base THB 1,650–17,500/month for 1.1.2026–31.12.2028 → max THB 875/month; employer equal amount; deductible for PIT | https://taxsummaries.pwc.com/thailand/individual/other-taxes ; https://www.thebangkokinsight.com/news/politics-general/general/1591608/ ; https://www.thairath.co.th/money/economics/thai_economics/2899435 | SECONDARY | Ministerial Regulation on min/max wage base for s.33 insured persons B.E. 2568, signed 11.12.2025, published in the Royal Gazette (Gazette PDF not opened); ceiling rises to 20,000 in 2029 and 23,000 in 2032 |
| Other employer payroll taxes | none besides social security | https://taxsummaries.pwc.com/thailand/corporate/other-taxes | SECONDARY | |
| VAT | 7% applied; statutory 10%; reduction until 30.09.2027 | https://taxsummaries.pwc.com/thailand/corporate/other-taxes | SECONDARY | |
| VAT on food / rent | food at 7% in the basket (upper bound: PwC lists "basic groceries" as exempt; processed food 7%); residential rent 0% ("leasing of immovable property" exempt) | https://taxsummaries.pwc.com/thailand/corporate/other-taxes | SECONDARY | with 0% on food VAT at P1 100k would be $2,044 instead of $2,811 |
| Foreign income | resident taxed on foreign income earned from 1.1.2024 when remitted to Thailand | https://taxsummaries.pwc.com/thailand/individual/taxes-on-personal-income | SECONDARY | no later change mentioned on the page |
| P3: LTR highly-skilled professional — base | 17% of assessable income from employment; that income is not added to the normal PIT computation (no expense deduction, no allowances) | https://rd.go.th/67605.html (Revenue Department ruling กค 0702/637, 4.2.2025, citing Royal Decree No. 743 ss.3–4) | VERIFIED | computed as 17% of gross |
| P3: LTR — conditions | employer must be a company or juristic partnership carrying on a TARGET-INDUSTRY business (investment-promotion / EEC laws); employer notifies the area Revenue Department by the end of the first tax year (benefit starts on receipt of the notice); employee files PND 95; employee holds the LTR visa meeting BOI criteria; in force from 1.9.2022. In the ruling the 17% was refused because the employer was not in a target industry | https://rd.go.th/67605.html ; https://thailand.go.th/event-detail/007_051 | VERIFIED (RD conditions) / UNVERIFIED (BOI visa criteria: salary floor, experience; https://ltr.boi.go.th/ blocked) | an employee of a non-target-industry employer pays the normal scale (= P1). Whether the 17% is elective is not verified, so the regime anchors below USD 100k may be ineligible or worse than standard |
| P4 freelancer | not computed: a foreigner needs a work permit to work in Thailand; rules not researched | — | UNVERIFIED | |
| Russia treaty | not on Russia's Decree 585 list | countries/RU_treaty_suspension.md | SECONDARY | |

## Results (TH model output, rerun 25.11.2026 after the independent check — numbers unchanged)
```
P1_50k   gross $   50,000 tax $    7,265 ssf $   309 net $   42,426 vat $  1,527 state 18.7%
P1_100k  gross $  100,000 tax $   21,566 ssf $   309 net $   78,124 vat $  2,811 state 24.9%
P1_200k  gross $  200,000 tax $   53,947 ssf $   309 net $  145,744 vat $  5,244 state 29.9%
P1_400k  gross $  400,000 tax $  123,947 ssf $   309 net $  275,744 vat $  9,922 state 33.6%
P2_100k  gross $  100,000 tax $   20,240 ssf $   309 net $   79,450 vat $  2,859 state 23.6%
P3_100k  gross $  100,000 tax $   17,000 ssf $   309 net $   82,691 vat $  2,975 state 20.5%
P3_200k  gross $  200,000 tax $   34,000 ssf $   309 net $  165,691 vat $  5,962 state 20.3%
P3_400k  gross $  400,000 tax $   68,000 ssf $   309 net $  331,691 vat $ 11,935 state 20.1%
employee rate std: {'50000': 0.1515, '100000': 0.2188, '150000': 0.2458, '200000': 0.2713, '300000': 0.2975, '500000': 0.3185, '1000000': 0.3343}
employee rate LTR: {'50000': 0.1762, '100000': 0.1731, '150000': 0.1721, '200000': 0.1715, '300000': 0.171, '500000': 0.1706, '1000000': 0.1703}
employee rate LTR: ~17.0–17.6% (only for a target-industry employer that notified the Revenue Department; BOI visa criteria unverified)
```
Comp Check (bangkok) for comparison: 150k 25.8%, 300k 30.4%, 1m 33.6% — within 1 pp at those points.
P4 (freelancer): not computed — a foreigner needs a work permit; rules not verified.

## Open questions
BOI criteria of the LTR visa (salary floor, experience) and whether the 17% is elective; Royal Gazette text of
the 2026 social-security ceiling; share of exempt basic groceries in the food bucket; freelancer route.

## Corrections after independent check (25.11.2026)
Numbers did not change (independent recomputation matched to the cent). Changed statuses and conditions:
- PIT scale: SECONDARY → VERIFIED, Revenue Department https://www.rd.go.th/59670.html.
- LTR 17%: base VERIFIED (17% of assessable employment income, outside the normal computation, no allowances) and
  conditions stated — target-industry employer, notification to the Revenue Department, PND 95, LTR visa:
  https://rd.go.th/67605.html ; https://thailand.go.th/event-detail/007_051. BOI visa criteria remain UNVERIFIED.
- SSF ceiling THB 17,500/month for 2026–2028 sourced (Ministerial Regulation B.E. 2568, signed 11.12.2025):
  https://www.thebangkokinsight.com/news/politics-general/general/1591608/ ; removed from the unverified list.
- Residential rent VAT-exempt and basic groceries exempt: SECONDARY (PwC https://taxsummaries.pwc.com/thailand/corporate/other-taxes);
  food bucket kept at 7% as an upper bound (+$767 at P1 100k vs 0%).
- FX: ECB cross rate kept; Bank of Thailand page could not be opened (stated).
- P4: still not computed (work-permit rules not verified).

## Checked against the primary source (25.11.2026), BOI LTR site
| Parameter | Official source opened | Result |
|---|---|---|
| LTR "Highly-skilled professional": professionals or experts in targeted industries working for business entities, higher-education institutes, research centres, training institutions in Thailand or Thai government agencies; minimum average personal income USD 80,000/yr over the past two years (USD 40,000–80,000 allowed with a master's degree or higher in science and technology); employed by contract in a Thai or foreign company in the targeted industries, or proof of expertise in BOI fields; health insurance of at least USD 50,000 (or Thai social security, or a USD 100,000 deposit) | https://ltr.boi.go.th/ | VERIFIED (BOI page); the 17% itself and the employer notification rule: Revenue Department ruling https://rd.go.th/67605.html (checked by the verifier) |
