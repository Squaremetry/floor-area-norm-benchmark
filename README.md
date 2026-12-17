# Open Floor Area Norm Benchmark (v1)

Reproducible open dataset comparing **six national residential floor area standards** on three identical fictional reference homes:

- **ANSI Z765 (GLA)** — United States
- **RICS GIA** — United Kingdom
- **NEN 2580 / BBMI Meetinstructie (GOW)** — Netherlands
- **WoFlV (Wohnfläche)** — Germany
- **Loi Carrez (Surface privative)** — France
- **Loi Boutin (Surface habitable)** — France

Live interactive tables and CSV download: **https://squaremetry.com/research/norm-benchmark/**
Side-by-side rule thresholds: **https://squaremetry.com/square-footage-rules/standards-compared/**

---

## Key findings (v1 — December 2026)

Measuring the **exact same house** under different national rules produces dramatically different headline areas:

### 1. Row house with sloped attic (`row-house`)
Two full `5.4 × 9.6 m` interior floors + finished sloped attic (`0.30 m` outer walls). Highlights exterior vs. interior boundary definitions and sloped-roof height cut-offs (`1.00 m`, `1.50 m`, `1.80 m`, `2.00 m`, `5 ft / 7 ft`).

| Standard | Country | Area (m²) | Area (sq ft) | vs. NEN 2580 | Rule set & status |
|---|---|---:|---:|---:|---|
| ANSI Z765 (GLA) | US | 170.6 | 1,837 | +19.6% | `us-ansi-z765-2021` 0.3.0 (Under review) |
| RICS GIA (full internal) | UK | 155.5 | 1,674 | +9.0% | `uk-gia` 0.1.0 (Proposal) |
| NEN 2580 / Meetinstructie (GOW) | NL | 142.6 | 1,535 | Baseline | `nl-meetinstructie-2019-07` 0.1.5 (Reviewed) |
| WoFlV (Wohnfläche) | DE | 142.0 | 1,529 | -0.4% | `de-woflv-2004` 0.3.0 (Proposal) |
| Loi Carrez (Privative) | FR | 139.3 | 1,500 | -2.3% | `fr-carrez-1996` 0.2.0 (Proposal) |
| Loi Boutin (Habitable) | FR | 139.3 | 1,500 | -2.3% | `fr-boutin-2009` 0.2.0 (Proposal) |

### 2. City apartment with 10 m² balcony (`city-apartment`)
Single `8.0 × 9.0 m` interior flat (`0.25 m` outer walls) + exclusive `10 m²` balcony + `5 m²` separate storage. Highlights WoFlV 25% balcony weighting vs. exclusion elsewhere, and exterior vs. interior measurement.

| Standard | Country | Area (m²) | Area (sq ft) | vs. NEN 2580 | Rule set & status |
|---|---|---:|---:|---:|---|
| ANSI Z765 (GLA) | US | 80.8 | 869 | +12.2% | `us-ansi-z765-2021` 0.3.0 (Under review) |
| WoFlV (Wohnfläche) | DE | 74.5 | 802 | +3.5% | `de-woflv-2004` 0.3.0 (Proposal) |
| NEN 2580 / Meetinstructie (GOW) | NL | 72.0 | 775 | Baseline | `nl-meetinstructie-2019-07` 0.1.5 (Reviewed) |
| RICS GIA (full internal) | UK | 72.0 | 775 | 0% | `uk-gia` 0.1.0 (Proposal) |
| Loi Carrez (Privative) | FR | 72.0 | 775 | 0% | `fr-carrez-1996` 0.2.0 (Proposal) |
| Loi Boutin (Habitable) | FR | 72.0 | 775 | 0% | `fr-boutin-2009` 0.2.0 (Proposal) |

### 3. Detached home with attached garage & basement (`detached-garage-basement`)
Single `10.0 × 8.0 m` ground level + `20 m²` integral unheated garage + `80 m²` basement (`0.30 m` outer walls). Highlights how UK GIA includes integral garages and basements while ANSI Z765, WoFlV, Loi Carrez and Loi Boutin separate or exclude them.

| Standard | Country | Area (m²) | Area (sq ft) | vs. NEN 2580 | Rule set & status |
|---|---|---:|---:|---:|---|
| RICS GIA (full internal) | UK | 180.0 | 1,938 | +95.7% | `uk-gia` 0.1.0 (Proposal) |
| ANSI Z765 (GLA above grade) | US | 105.4 | 1,134 | +14.6% | `us-ansi-z765-2021` 0.3.0 (Under review) |
| NEN 2580 / Meetinstructie (GOW) | NL | 92.0 | 990 | Baseline | `nl-meetinstructie-2019-07` 0.1.5 (Reviewed) |
| WoFlV (Wohnfläche) | DE | 80.0 | 861 | -13.0% | `de-woflv-2004` 0.3.0 (Proposal) |
| Loi Carrez (Privative) | FR | 80.0 | 861 | -13.0% | `fr-carrez-1996` 0.2.0 (Proposal) |
| Loi Boutin (Habitable) | FR | 80.0 | 861 | -13.0% | `fr-boutin-2009` 0.2.0 (Proposal) |

---

## Repository structure

- `data/norm-benchmark-v1.csv` — Machine-readable benchmark results (`18` rows: 3 homes × 6 standards).
- `homes/row-house.json` — Open geometric specification for Reference Home 1.
- `homes/city-apartment.json` — Open geometric specification for Reference Home 2.
- `homes/detached-garage-basement.json` — Open geometric specification for Reference Home 3.
- `CITATION.cff` — Citation metadata.
- `LICENSE` — Creative Commons Attribution 4.0 International (`CC BY 4.0`).

All homes use synthetic dimensions only (no real properties or personal data).

## How to cite

If you reference these numbers in an article, course, software test, or report, please link to:

> Squaremetry (2026). *Open Floor Area Norm Benchmark (v1): 6 National Standards on 3 Reference Homes*. https://squaremetry.com/research/norm-benchmark/

## License

Data and documentation in this repository are licensed under **CC BY 4.0** (free to use, share, and adapt with attribution to Squaremetry).
