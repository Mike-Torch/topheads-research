# Verification — Germany (DE), Berlin, no church tax — checked 2026-11-25

| parameter | file says | you found | source URL you opened | verdict |
|---|---|---|---|---|
| Income tax tariff 2026 (§32a(1) EStG) | Grundfreibetrag €12,348; zones to 17,799 / 69,878 / 277,825 with the 2026 formulas | identical, "ab dem Veranlagungszeitraum 2026" | https://www.gesetze-im-internet.de/estg/__32a.html (web page) | OK |
| SolZ Freigrenze | €20,350 single / €40,700 joint | identical (§3(3) SolZG; start year not printed on the page) | https://www.gesetze-im-internet.de/solzg_1995/__3.html | OK |
| Kindergeld | €259 per child per month | "Das Kindergeld beträgt monatlich für jedes Kind 259 Euro" (§66(1)) | https://www.gesetze-im-internet.de/estg/__66.html | OK |
| Child allowances (§32(6)) | €9,756 per child for a jointly assessed couple | €3,414 + €1,464 per parent, doubled for joint assessment = €9,756 | https://www.gesetze-im-internet.de/estg/__32.html | OK |
| Contribution ceilings 2026 | RV/AV €101,400; KV/PV €69,750; compulsory GKV limit €77,400 | identical (€8,450 / €5,812.50 per month; €6,450 per month) | https://www.bundesregierung.de/breg-de/aktuelles/beitragsbemessungsgrenzen-2386514 | OK |
| Rates RV 18.6%, AV 2.6%, KV 14.6% + 2.9% avg, PV 3.6% (+0.6 childless; 1.55% employee with 2 children), U2 0.44%, U3 0.15%, accident 1.08% (cap assumed) | VERIFIED in file (DRV, TK, BAnz, DGUV) | not re-opened; the recalculation with these rates reproduces the file to the cent | — | OK (accepted); accident-insurance cap still an assumption (small) |
| FX | 1.0963 USD/EUR | 1.0963 (ECB 24.11.2026) | https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml | OK |
| P3 | none → = P1 | not re-opened (PwC) | — | OK (accepted) |

## Recomputation (independent recalculation: annual assessment, 4% Krankengeld cut, §10(4) cap, Günstigerprüfung)
| profile | file total to state / share | mine | diff |
|---|---|---|---|
| P1 100k | $65,647 / 54.55% (income tax+SolZ $21,834) | $65,647 / 54.55% | 0 |
| P1 200k | $117,213 / 52.87% | $117,213 / 52.87% | 0 ($0.01 rounding in tax) |
| P2 100k | $51,405 / 42.72% (Kindergeld $6,815 kept, allowances not better) | $51,405 / 42.72% | 0 |

## Arithmetic / shape / method
- .md = .json; JSON shape OK. Method followed: GKV contributions as social contributions (not non-tax), Kindergeld as negative tax, VAT basket with rent exempt and food 7%, church tax excluded, U1 excluded with reason.

## Required corrections
None. Optional: replace the assumed accident-insurance cap with the VBG statute value; open §10c EStG for the €36/€72 flat (effect ≤ €17).
