# Verification: United Kingdom (GB), London (England) — tax year 2026/27 — checked 2026-11-25

Researcher file: countries/GB.md (VERIFIED on gov.uk). Verifier did not write it.

## Parameters
| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| FX USD per GBP | 1.3025 (BoE XUDLUSS 23.11.2026; 24.11 not yet published) | BoE series still ends at 23 Nov 2026 = 1.3025 when I read it | https://www.bankofengland.co.uk/boeapps/database/_iadb-fromshowcolumns.asp?csv.x=yes&Datefrom=17/Nov/2026&Dateto=25/Nov/2026&SeriesCodes=XUDLUSS&CSVF=TN&UsingCodes=Y&VPD=Y&VFD=N (curl) | OK (last business day available; note ECB 24.11 cross 1.0963/0.837 = 1.3098, +0.56% — re-run when BoE publishes 24.11) |
| Personal allowance, bands England | £12,570; 20% to 37,700; 40% to 125,140; 45% above | identical for 2026/27 (England and NI / Wales tables) | https://www.gov.uk/guidance/rates-and-thresholds-for-employers-2026-to-2027 (curl, last updated 1.9.2026) | OK |
| Employee Class 1 NIC | 8% PT £12,570 – UEL £50,270; 2% above | PT £12,570/yr, UEL £50,270/yr; category A 0% / 8% / 2% | same | OK |
| Employer Class 1 NIC | 15% above ST £5,000, no cap | ST £96/wk, £417/month, £5,000/yr; category A 15% | same | OK |
| Apprenticeship Levy (included, large employer) | 0.5% of pay bill, allowance £15,000 | "Apprenticeship Levy allowance £15,000; charge 0.5%"; pay bill > £3m | same | OK (stated large-employer convention, consistent with CA EHT) |
| Employment Allowance (not applied) | £10,500 per employer | £10,500 | same | OK |
| Child Benefit 2026/27 | £27.05 eldest, £17.90 other | "Eldest or only child £27.05; Additional children £17.90 per child" | https://www.gov.uk/child-benefit/what-youll-get (curl) | OK |
| HICBC | 1% per £200 over £60,000, all at £80,000, individual income | identical | https://www.gov.uk/child-benefit-tax-charge (curl) | OK |
| Child Benefit for a newcomer on a visa | not mentioned | Home Office "Public funds" guidance lists Child Benefit among public funds; Skilled Worker visa: "You cannot: apply for most benefits (public funds)" | https://www.gov.uk/government/publications/public-funds--2/public-funds ; https://www.gov.uk/skilled-worker-visa (curl) | ADD NOTE — a relocating family on a Skilled Worker visa (NRPF) gets no Child Benefit (P2 benefit £397 → 0; state share 41.10% → 41.52%) |
| 4-year FIG regime, OWR, P3 = P1 | as file (VERIFIED by researcher on gov.uk / HMRC manuals) | not re-opened | — | not re-checked; conclusion (no relief on UK employment income) consistent with the cited rules |
| VAT 20%, food 0%, rent exempt, IHS £1,035 / £776 | as file (VERIFIED by researcher) | not re-opened | — | not re-checked |

## Recomputation (independent recalculation, FX 1/1.3025)
| profile | file total to state $ | mine $ | diff $ | file state share | mine | diff pp |
|---|---|---|---|---|---|---|
| P1 100k | 47,555.51 | 47,555.51 | 0 | 41.52% | 41.52% | 0.00 |
| P1 200k | 116,761.46 | 116,761.46 | 0 | 50.76% | 50.76% | 0.00 |
| P2 100k | 47,072.46 | 47,072.46 | 0 | 41.10% | 41.10% | 0.00 |
| P2 100k, newcomer with NRPF (no Child Benefit) | — | 47,555.51 | +483 | — | 41.52% | +0.42 |

## Method / shape checks
- JSON shape OK; tax year 2026/27 as the brief requires.
- Child Benefit net of HICBC counted as negative tax — correct mechanics.
- IHS shown as non-tax — reasoned; auto-enrolment pension correctly excluded (opt-out allowed).
- Large-employer convention (levy on, Employment Allowance off) stated.

## Required corrections
1. P2: add the relocation caveat — Child Benefit is a public fund; Skilled Worker visa holders (no recourse to public funds) cannot claim it, so for a newcomer family P2 = no benefit (+$518 to the state, +0.4 pp).
2. FX: re-run with the BoE 24.11.2026 rate once published (or say ECB cross 1.3098 if consistency with the ECB date is preferred); impact ≈ 0.5% on GBP amounts.
Verdict: OK — numbers reproduce to the cent; one missing relocation caveat.
