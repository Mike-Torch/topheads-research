# Verification — Montenegro (ME), Podgorica — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| Pension contribution cap 2026 | EUR 75,453 (2025 value used as proxy; blog 68,765 conflicting) | Law art. 14(3)-(4): max annual base is re-set every year "prema kretanju prosječne zarade u Crnoj Gori u prethodnoj kalendarskoj godini", by act of the Ministry of Finance. Test of that rule on MONSTAT annual gross averages: 68,765 × 1,083 (2024) / 987 (2023) = 75,453.39 (≈ the 75,453 cap), so 68,765 was the 2024 cap and 75,453 the 2025 cap. Same rule for 2026: 75,453 × 1,206 (2025) / 1,083 (2024) = **EUR 84,022** | https://amrrs.gov.me/wp-content/uploads/2026/03/Zakon-o-doprinosima-za-obavezno-socijalno-osiguranje-1.pdf (art. 14, 15, 18); https://www.monstat.org/uploads/files/zarade/2025/12/RAD_CG_Decembar_2025.pdf (2025 avg gross 1,206); https://www.monstat.org/uploads/files/zarade/2024/12/RAD_CG_Decembar_2024.pdf (1,083); https://www.monstat.org/uploads/files/zarade/2023/12/RAD_CG_Decembar_2023.pdf (987). The Ministry's 2026 act itself was not found | WRONG (likely; calculation from verified inputs, ≈ EUR 84,022) |
| Pension 10% employee / 0% employer; unemployment 0.5% + 0.5%; no health contribution | as file | confirmed (art. 15, 18; health art. 6 deleted, health rates only transitional 2008–09) | amrrs.gov.me law PDF (same URL) | OK |
| Child allowance | EUR 30/month per child to age 18, universal | confirmed: art. 42(1)(1), art. 44(1)(1) EUR 30.00; foreigners with approved temporary or permanent stay may exercise the rights (art. 5) | https://www.zzzcg.me/wp-content/uploads/2025/08/Zakon-o-socijalnoj-i-djecjoj-zastiti-2.pdf (consolidated to Sl. list 33/2026; 52/2026 not in it) | OK |
| PIT brackets 0/9/15% (700 / 1,000 gross per month) | SECONDARY + MONSTAT cross-check | not re-opened in law; the only 2026 PIT amendment I opened (Sl. list, promulgated 19.05.2026) changes only art. 10(1)(4) to 12% for one income type in art. 12(2)(10) — not salary | https://www.sluzbenilist.me/propisi/394390/download | OK (no 2026 change to salary brackets found) |
| Surtax Podgorica 15% | 15% | not re-opened | — | UNCLEAR (supported indirectly by the file's MONSTAT net reproduction) |
| FX | 1.0963 USD/EUR | 1.0963 (ECB 24.11.2026) | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml | OK |
| P3 | none for local hires | not re-opened | — | OK (accepted; JSON has null for P3 keys) |

## Recomputation (independent recalculation)
| profile | item | file (cap 75,453) | mine (cap 84,022) | diff |
|---|---|---|---|---|
| P1 100k | employee contrib | $8,772 | $9,711 | +$939 |
| P1 100k | total to state / share | $30,670 / 30.52% | $31,535 / 31.38% | +$865 / +0.86 pp |
| P1 200k | total to state / share | $55,437 / 27.58% | $56,302 / 28.01% | +$865 / +0.43 pp |
| P2 100k | total to state / share | $29,943 / 29.79% | $30,808 / 30.66% | +$865 / +0.87 pp |
With the file's cap the recalculation reproduces the file exactly ($30,670.12; $55,437.16; $29,943.33).

## Arithmetic / shape / method
- .md = .json. JSON shape OK except P3_* are null (acceptable as "none", but the brief asks for objects — say "none" in notes).
- Method OK: benefit as negative tax; no health premium (budget-financed); food at 7% (file says this understates VAT, fair note).

## Required corrections
1. Pension contribution cap 2026: replace the 2025 proxy 75,453 with ≈ 84,022 EUR (rule of art. 14(3) applied to MONSTAT averages; the same rule reproduces 2025 from 2024 to within €0.39), mark it "calculation", and drop the 68,765 conflict (it is the 2024 cap). Effect: employee contributions +$939 at P1/P2 ≥ $100k; Comp Check rate +0.9 pp at 100k, +0.5 pp at 200k.
2. Optionally cite the law PDF and MONSTAT for the cap rule; ideally find the Ministry of Finance act for 2026 to replace the calculation.
