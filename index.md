# Engineering Notes — Index

Durable notes, research findings, and decisions for Seedbox / Trace Engineering hardware work.

## Core files

- [decisions.md](decisions.md) — decisions log (D-###)
- [open-questions.md](open-questions.md) — open questions (Q-###)

## Docs

| # | Doc | Covers | Status |
|---|---|---|---|
| 01 | [Bluetooth SIG Qualification](docs/01-bluetooth-sig-qualification.md) | SIG membership, fees, enforcement, Nordic QDIDs/DNs, Gen2/Gen3 qualification scope, PTS setup | Active |
| 02 | [QPTag Gen3 Rev 1 release review](docs/02-qptag-gen3-rev1-release-review.md) | Variants (V1/V2/Prototype), R89 LTE feed change, board/RF/variant consistency checks, BM15C pin check, open items | Active |
| 03 | [Tank Monitor LTE antenna network](docs/03-tank-monitor-lte-antenna-network.md) | nRF9151 → PCS.26.A feed, R80/C52/C51/L6 match, J1 removal, pigtail tuning at R80, pigtail ground pads, OTA+RSE cert path | Active |
| 04 | [Warehouse cellular boosters](docs/04-warehouse-cellular-boosters.md) | Fusion5s compliance (wideband consumer = personal use only), 47 CFR 20.21 booster types, 1NCE registration, industrial vs provider-specific options, Cel-Fi GO G41/G43 bands and pricing, band fit | Active |
| 05 | [BoxIQ seed quality study](docs/05-boxiq-seed-quality-study.md) | Goal (gas vs vigor correlations for grain bin + QPTag), current plan (4 unsealed Gen250 boxes, rented FTIR + O2, 28 TCs, insulated enclosure, partitioned probe, weekly SoDak pulls), gas list, instruments ruled out (GT5000, photoacoustic), enclosure options, history | Active |

## Conventions

- Docs are numbered `NN-slug.md` and never renumbered.
- Reference sections as `docs/NN §N` (e.g. `docs/01 §6`).
- Decisions and questions get permanent IDs; supersede rather than delete.
- Cite sources at the bottom of each doc.
