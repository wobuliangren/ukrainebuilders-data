# Ukraine Builders — Ukraine Reconstruction: Open Tenders and Signed Contracts — Snapshot of 30 December 2026

A dated snapshot of public procurement data for Ukraine's reconstruction, collected and structured by [Ukraine Builders](https://ukrainebuilders.com), an independent information service. The live dataset is updated daily on the source site; this deposit is the citable snapshot of **30 December 2026**.

## Contents

| File | Records | Description |
|---|---|---|
| `open-tenders.json` / `open-tenders.csv` | 1,120 | Tenders open on 30 December 2026 (Prozorro 1,104 · EU TED 15 · World Bank 1) |
| `contracts.json` / `contracts.csv` | 12,945 | Contracts signed via Prozorro, UAH-denominated total about UAH 861.5 billion |

**Inclusion thresholds:** competitive tenders with an estimated value of at least UAH 500,000; signed contracts of at least UAH 5,000,000, in reconstruction-relevant CPV categories. This is a curated selection, not a mirror of all Ukrainian procurement.

## Fields

**Tenders:** `id, title, buyer, budget, currency, deadline, published, region, regionName, sector, sectorName, source, sourceName, official` (link to the official notice), `url` (record page on ukrainebuilders.com).

**Contracts:** as published by Prozorro, including `signed` (date), `title`, `buyer`, `supplier`, `amount, currency, cpv, sector` and the official record link where present.

## Sources and terms

Every record links to its official source notice. The underlying data remains governed by each source's terms:

- **Prozorro** (Ukraine's public e-procurement system): reusable, including commercially, under the Law of Ukraine "On Access to Public Information", with attribution to Prozorro and the contracting authority.
- **EU Tenders Electronic Daily (TED)**: reusable under Commission Decision 2011/833/EU on the re-use of Commission documents.
- **World Bank** datasets: CC BY 4.0.

Records originating solely from EBRD procurement channels are **not** included in this deposit, because the EBRD's terms do not permit redistribution. (Most EBRD-financed procurement in Ukraine is executed through Prozorro and is included as Prozorro data.)

Ukraine Builders' own contribution — the selection, normalisation, CPV/sector/region classification and this compilation — is released under **CC BY 4.0**. Attribution: "Ukraine Builders (ukrainebuilders.com), from Prozorro, EU TED and World Bank data".

## Machine access

The live dataset is queryable by AI clients through the Ukraine Builders MCP server — see https://ukrainebuilders.com/developers

## Caveats

Data is republished from official notices; verify individual records against the linked official source before relying on them. Amounts are as published by the source, in UAH unless `currency` states otherwise.

## Cite this dataset

Ukraine Builders. *Ukraine Builders — Ukraine Reconstruction: Open Tenders and Signed Contracts* (daily snapshot series). Zenodo concept DOI: [10.5281/zenodo.24547121](https://doi.org/10.5281/zenodo.24547121) — cite the concept DOI for the series, or the version DOI of the snapshot you used. Official site and live data: https://ukrainebuilders.com/developers

Contact: alerts@ukrainebuilders.com · Licensing (API, feeds, redistribution): https://ukrainebuilders.com/developers

Daily Pro alerts: https://ukrainebuilders.com/alerts · Managed screening (US$500/month, sample first): https://ukrainebuilders.com/managed
