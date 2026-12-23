# Ukraine Reconstruction: Open Tenders and Signed Contracts — Snapshot of 26 November 2026

A dated snapshot of public procurement data for Ukraine's reconstruction, collected and structured by [Ukraine Builders](https://ukrainebuilders.com), an independent information service. The live dataset is updated daily on the source site; this deposit is the citable snapshot of **26 November 2026**.

## Contents

| File | Records | Description |
|---|---|---|
| `open-tenders.json` / `open-tenders.csv` | 1,982 | Tenders open on 26 Nov 2026 (Prozorro 1,946 · World Bank 20 · EU TED 16) |
| `contracts.json` / `contracts.csv` | 5,220 | Contracts signed via Prozorro, total value UAH 271,610,151,237 |

**Inclusion thresholds:** competitive tenders with an estimated value of at least UAH 500,000; signed contracts of at least UAH 5,000,000, in reconstruction-relevant CPV categories. This is a curated selection, not a mirror of all Ukrainian procurement. Contract coverage runs from June 2026 and grows daily.

## Fields

**Tenders:** `id, title, buyer, budget, currency, deadline, published, region, regionName, sector, sectorName, source, sourceName, official` (link to the official notice), `url` (record page on ukrainebuilders.com).

**Contracts:** `id` (Prozorro contract id), `tenderId, signed` (date), `title` (English CPV headline), `titleOriginal` (Ukrainian original), `buyer / buyerOriginal / buyerId`, `supplier / supplierOriginal / supplierId`, `amount, currency, cpv, sector, url` (official tender page).

## Sources and terms

Every record links to its official source notice. The underlying data remains governed by each source's terms:

- **Prozorro** (Ukraine's public e-procurement system): reusable, including commercially, under the Law of Ukraine "On Access to Public Information", with attribution to Prozorro and the contracting authority.
- **EU Tenders Electronic Daily (TED)**: reusable under Commission Decision 2011/833/EU on the re-use of Commission documents.
- **World Bank** datasets: CC BY 4.0.

Records originating solely from EBRD procurement channels are **not** included in this deposit, because the EBRD's terms do not permit redistribution. (Most EBRD-financed procurement in Ukraine is executed through Prozorro and is included as Prozorro data.)

Ukraine Builders' own contribution — the selection, normalisation, CPV/sector/region classification and this compilation — is released under **CC BY 4.0**. Attribution: "Ukraine Builders (ukrainebuilders.com), from Prozorro, EU TED and World Bank data".

## Caveats

Data is republished from official notices; verify individual records against the linked official source before relying on them. Titles in `title` are standardised English CPV headlines, not translations of the original notice titles (see `titleOriginal`). Amounts are as published by the source, in UAH unless `currency` states otherwise.

Contact: alerts@ukrainebuilders.com · Licensing (API, feeds, redistribution): https://ukrainebuilders.com/developers

Daily Pro alerts: https://ukrainebuilders.com/alerts · Managed screening (US$500/month, sample first): https://ukrainebuilders.com/managed
