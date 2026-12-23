![ISPBenchmark US Broadband & BEAD Open Dataset](./ispbenchmark-github-banner.png)

# US Broadband Pricing, Fiber Coverage & NTIA BEAD Dataset (2026–2027)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25557642.svg)](https://doi.org/10.5281/zenodo.25557642)

Open, CC BY 4.0 dataset of audited US residential internet plans (FCC Broadband Consumer Labels, 47 CFR § 8.1), 24-month post-promotional true costs, and 51-state + DC FTTH fiber coverage and NTIA BEAD federal grant allocations.

Maintained by **[ISPBenchmark](https://ispbenchmark.com/)** — an independent US broadband audit & coverage portal.

## Included Files
- `fcc-broadband-truth-2026.csv` — Audited US ISP plans with promo vs. post-promo rates, mandatory router fees, activation charges, 24-month true monthly averages, speeds, latency, and data caps.
- `us-states-broadband-bead-2026.csv` — 50 US states + DC fiber/cable/5G coverage, average monthly bills, and NTIA BEAD allocations.

## Live REST JSON API (No API Key Required)
Query real-time ZIP code coverage or provider tariff audits directly:
- ZIP Lookup: `https://ispbenchmark.com/api/v1/facts/78701.json`
- Provider Audit: `https://ispbenchmark.com/api/v1/facts/att-fiber.json`

## Documentation & Interactive Tools
- [Open Data Center & API Docs](https://ispbenchmark.com/open-data)
- [24-Month True-Cost Scoring Methodology](https://ispbenchmark.com/methodology)
- [Interactive US National Broadband & Store Atlas](https://ispbenchmark.com/map)
- [Public Data Corrections & Changelog](https://ispbenchmark.com/changelog)

## License
Creative Commons Attribution 4.0 International (**CC BY 4.0**). Attribution required: link to [ISPBenchmark.com](https://ispbenchmark.com/open-data).
