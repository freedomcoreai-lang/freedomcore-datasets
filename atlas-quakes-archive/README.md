# Atlas Quakes daily editions

The download contains **4,968 entries across 48 daily editions**, from [29 October](https://atlas.freedomcore.io/quakes/2026-10-29/) through [15 December 2026](https://atlas.freedomcore.io/quakes/2026-12-15/). The last day reflects the public edition at 14:02 UTC. See [Atlas Quakes](https://atlas.freedomcore.io/quakes/) for later changes.

There are **2,173 distinct IDs**. An item can appear in more than one edition. Use `edition_date` with `quake_id` to count appearances, or group by `quake_id` to count distinct items. The export keeps one row per item per edition.

| Entry type | Rows | How to read the date |
| --- | ---: | --- |
| Company | 3,324 | Date of the cited item |
| Archive | 156 | Date of an earlier cited item |
| Move | 1,275 | Day of the price observation |
| Coverage | 213 | No source date supplied. The field stays blank. |

Open `edition_url` to read the item in context. The 578 distinct `canonical_stock_url` destinations responded with HTTP 200 on 15 December. `listing_key` matches the case used in the [Atlas register](https://atlas.freedomcore.io/datasets/atlas-symbol-coverage/). Only company and archive entries carry external source links.

CSV SHA-256 `d0152366bee1b625298c780a1aca692490c87ea52ad7bb93db73aea0e349992f`

[Download the CSV](atlas-quakes-editions-2026.csv) · [Column definitions](schema-editions-2026.json) · [Snapshot counts](atlas-quakes-editions-2026-summary.json) · [Hugging Face archive](https://huggingface.co/datasets/freedomcoreai/atlas-quakes-archive)

## July archive

The separate files `atlas-quakes-archive.json` and `schema.json` preserve the 20 July 2026 edition. The November maintenance notes below apply to that historical file.

## What changed on 10 November 2026

- The folder and its data file took the product's current name. Earlier states remain in this repository's history (commit `69ef1bae3c20`).
- 17 of the 20 item links pointed at company pages that no longer exist. Those links now point at the live Atlas Quakes page. The 3 working links (GE, UNH, ELV) are unchanged.
- `dataset_id` matches the new name, and `content_hash` was recomputed for the edited payload. The value published on 20 July is kept as `archive_maintenance.original_content_hash`.
- Nothing else in the edition was changed: tickers, names, dates, snippets, source counts and states are as published. Field names and schema identifiers are kept from the original file format.

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute FreedomCore Atlas and link to [Atlas Quakes](https://atlas.freedomcore.io/quakes/).
