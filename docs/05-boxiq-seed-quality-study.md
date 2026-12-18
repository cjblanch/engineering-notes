# 05 — BoxIQ seed quality study: gas and temperature monitoring

Summary as of 18 Dec 2026 of the planning work (8–18 Dec 2026) for the Seedbox Solutions (SBS) seed quality study. Working detail, option research and cost tables live in the recommendation doc "Seed respiration monitoring: options, costs and recommendation" (Claude Doc, see Sources). Most prices are **estimates** (vendors don't publish); items marked as sourced have a link in Sources. Decisions D-008–D-016, questions Q-022–Q-032.

## 1. Goal

- Age corn and soybean seed in real Gen250 seed boxes under heat and humidity and find gases whose levels track seed vigor decline (Chad, 10 Dec 2026).
- Use the correlations to market the grain bin system and **QPTag** / BoxIQ (seed box sensor). The SBS study outline "BoxIQ Seed Quality Study" (Sept 2026, shared in Slack) also aims to validate the BoxIQ model of internal box conditions.
- More gas data is better: VOC, stress and background gases are wanted, not just CO2/O2 (D-008). CO2 bin sensing already exists commercially (OPI Grain Quality Sensor), so broader markers are what would differentiate.
- Host: Beck's (customer) provides seed and space; SBS owns the boxes. No seed or box cost.

## 2. Current plan (as of 18 Dec 2026)

| Area | Plan | Ref |
|---|---|---|
| Layout | 4 Gen250 boxes: corn + soybean × (control, DUT). QPTag sensors in boxes beside reference instruments. | D-010 |
| Boxes | Unmodified: no liner, gasket or tape. Sample lines and cables through small grommeted lid holes. | D-011 |
| Run length | 1–2 months (cut from 3–6 months). | D-010, Q-031 |
| Gas | Rented FTIR for ~1 month, sourced via J.J. Wilbur's contact (not J.J. Wilbur's own unit). Inline O2 sensors (FTIR can't see O2). CO2 possibly on the FTIR (per Erik, J.J. Wilbur). One analyzer + multipoint sampler serves 4 boxes + an ambient line; heated sample lines. | D-012, Q-022–Q-024 |
| Temperature | 28 Type T thermocouples, 7 per box: top, bottom, core, 2 edges, headspace, ambient outside the lid. Logger: 4× Pico TC-08 or Campbell CR1000Xe + AM25T (open). | D-013, Q-025 |
| Environment | Insulated enclosure inside Beck's space at ~85–90 °F, 60–75 % RH; analyzer, sampler and logger outside via a pass-through panel. | D-014, Q-026, Q-027 |
| Seed pulls | Partitioned grain probe; baseline pull before start, then weekly. | D-015, Q-030 |
| Seed lab | SoDak Labs (used before). | D-016, Q-029 |

### 2.1 Why "unmodified boxes" changes the analysis

- Boxes breathe, so gas levels sit below sealed-box levels and move with enclosure air. The **ambient line is essential**: seed signal = box minus ambient. No flushing.
- Optional: a one-time CO2 decay test per box (raise CO2, watch it fall) to measure natural air exchange. That converts concentrations to emission rates that carry over to other box and bin sizes.
- Seed moisture drifts toward enclosure RH, so enclosure RH helps set the aging rate. Hold it steady (~70–75 % RH keeps corn near 13–14 % moisture, estimate), log enclosure T/RH, and measure seed moisture every pull.

### 2.2 Thermocouple logger options (estimates)

| Option | Est. cost incl. TCs | Notes |
|---|---|---|
| 4× Pico TC-08 (8 ch each) on a PC | ~$2.5k–3.7k | Cheapest; depends on PC staying up |
| Campbell CR1000Xe + AM25T mux | ~$4.8k–7k | Standalone; can also log Modbus sensors (e.g. O2). Recommended for reliability |
| NI cDAQ | ~$5k–5.7k | Considered, not preferred |

## 3. Gases to measure

Full list confirmed by Chad on 10 Dec 2026 (D-008):

| Group | Gases | Why |
|---|---|---|
| Respiration | CO2, O2, H2O | Respiration rate; CO2/O2 ratio (RQ) flags anaerobic stress |
| Fermentation / aging | Ethanol, acetaldehyde, methanol, acetic acid, ethyl acetate, acetone | Early aging markers, often before germination drops |
| Stress | Ethylene, methane | Ethylene at low ppb; methane = anaerobic microbial activity |
| Background | CO, NH3, N2O | Mostly read on the ambient line |

- Also discussed: lipid oxidation (hexanal, pentane) and mold volatiles (3-methyl-1-butanol, 1-octen-3-ol, 3-octanone, geosmin). These are ppb-level and below FTIR range; only GC-MS (sorbent tubes) reaches them (Q-032).
- Expected levels in a *sealed* box (**estimates**, order of magnitude; real unsealed levels will be lower): CO2 +2,000–20,000 ppm/day; ethanol/methanol 0.1–50 ppm; acetaldehyde/acetone 0.01–5 ppm; acetic acid/ethyl acetate ppb–1 ppm; ethylene 1–100 ppb (below most FTIR limits); methane ~2 ppm; CO 0.1–few ppm; NH3 ppb–low ppm; N2O ~0.33 ppm. Check FTIR detection limits against the low end (Q-022).

## 4. Instruments considered and why they were dropped

| Option | Outcome | Date |
|---|---|---|
| Gasmet GT5000 portable FTIR (boss's original suggestion) | Not suited to months of unattended, always-on use: needs zero/cal after power-down; sustained humidity risks the optics (Equipco engineer). Usable only in attended "campaign mode". | 8 Dec |
| ASTEC Q2 | Measures O2 uptake of individual germinating seeds; destructive, lab-based; weak vigor correlation in sweetcorn per ISTA review. Complement, not substitute. | 10 Dec |
| NDIR CO2 + O2 only | Robust and cheap (~$17k–42k est.) but respiration gases only; rejected once the full gas list was wanted. | 10 Dec |
| Fixed FTIR (Gasmet CEMS II e) purchase | ~$107k–231k est.; sized for stacks. | 10 Dec |
| Photoacoustic (Gasera ONE PULSE + 12-inlet sampler; Innova 1512/1412i; PAS Sense 1314i) | Was Chad's preference (15 Dec). J.J. Wilbur app engineer, via a Gasera chemist: can't separate the overlapping VOCs (only CO2, CO + one other). Ruled out. Gasera rentals: 6-month minimum. | 16 Dec (D-009) |
| CO2/O2 + PID total-VOC + weekly sorbent tubes to GC-MS (~$10k–25k est.) | Interim recommendation 16 Dec; superseded by the FTIR rental. | 16–18 Dec |
| SIFT-MS / online TD-GC-MS / PTR-TOF-MS | Reach ppb mold markers but $150k–600k est. Not pursued. | 11 Dec |

- Gasera model note: the right model for multigas work is **ONE PULSE** (filters, up to 9 gases + H2O). ONE GHG (laser) measures only CH4/N2O/H2O.
- Rental search (14–15 Dec): no public rental listings for photoacoustic multigas analyzers. Contacts made: Gasera, WSU ACSC, J.J. Wilbur, Envea, Avensys, Equipco.

## 5. Enclosure and environment

- Beck's space is small and can't guarantee >70 °F / 70 % RH (Chad, 17 Dec), so the boxes need their own enclosure.
- Gen250 (from SBS product page; page contradicts itself in places): outside ~57 × 45.5 in, inside 54 × 42.5 in, ~62 in tall with lid, 58.3 cu ft, ~303–320 lb empty, 2,500 lb load → plan **57 × 46 × 62 in, ~2,800–2,900 lb loaded**. 4 boxes in 2×2 ≈ 114 × 92 in before walkway.
- Targets: 85–90 °F, 60–75 % RH. 95 % RH was rejected as impractical (condensation); control aging via seed moisture instead. 90 °F is fine but needs real heat in winter.
- Options reviewed (all **estimates**):
  - 10×10 ft grow tent (VEVOR, Gorilla) wrapped in foam board on an XPS + plywood floor pad, built around the boxes after they're placed: ~$600–1.8k. Tents are ~R-1 (not insulated); with 1–2 in foam wrap a 1.5 kW 120 V heater has 2–5× headroom at a 30 °F rise. Grow tents have built-in ports. Gorilla extends to ~95–107 in tall (helps probe headroom).
  - Modular insulated panel room (Lowe Rental) or DIY polyiso room: ~$800–1.5k DIY.
  - Insulated / reefer container (Conexwest, United, Sunbelt, WillScot): ~$1.5k–5k for 1–2 months incl. heater + humidifier. Partition an equipment room inside, or put equipment in a heated NEMA enclosure outside.
  - Walk-in chambers (VT Center for Unit Load Design, Iowa State / Purdue seed centers, KWIPPED Luwa rental with a 36 in door that a Gen250 won't fit).
- Pass-through panel: bulkhead tube fittings (¼ in stainless or PTFE, ~12–16 for 4 boxes) + cable glands.
- Before loading seed: run the empty enclosure 24–48 h with heater on a power meter, including a cold night.

## 6. Seed sampling and quality testing

- **Probe:** partitioned grain probe so each pull gives seed from several depths (D-015). Candidates, not yet checked for price or fit: Certified MTP brass partitioned dual-tube 72 in / 12 openings (reaches the bottom of a Gen250); 63 in / 10 openings; Fisher 63 in brass partitioned probe (NC1795006). Buried mesh bags were dropped; no source was found showing they are standard practice, so don't claim it.
- Probe right after a gas cycle (lid opening lets air in) and log the time so the next readings can be flagged. Keep away from TCs, QPTag and sample lines; new spot each pull. Probe goes in from above → enclosure needs an opening roof panel or headroom.
- **Schedule:** baseline pull before start + one per week → 5 pulls/box over 4 weeks or 9 over 8 weeks; 20–36 panels across 4 boxes.
- **Panel:** germ, cold test, accelerated aging, moisture, mold/mycotoxin. SoDak Labs lists corn and soybean cold and AA vigor tests; mycotoxin testing not found on their site (Q-029). Reference prices from Iowa State / Purdue ADDL put a full panel ~$245/sample.
- Independent third-party lab results are easier to defend to customers.

## 7. History of plan changes

| Date | Change | Source |
|---|---|---|
| 2026-12-18 | Seed lab = SoDak Labs | Chad |
| 2026-12-18 | Pull schedule: baseline + weekly | Chad |
| 2026-12-18 | J.J. Wilbur doesn't have the FTIR; connecting SBS to another company/lab with one available ~1 month | Chad |
| 2026-12-18 | Partitioned grain probe instead of mesh bags | Chad |
| 2026-12-18 | No added sealing on boxes (measure real-world build-up) | Chad, doc comment |
| 2026-12-18 | Pitch to team: TCs on Pico or Campbell; FTIR + inline O2; CO2 maybe on FTIR | Chad |
| 2026-12-17 | Beck's space can't hold temp/RH → own enclosure | Chad |
| 2026-12-16 | Photoacoustic ruled out for VOCs | J.J. Wilbur / Gasera chemist |
| 2026-12-15 | 4 boxes total (2 crops × control/DUT); run 1–2 months; Gasera ONE PULSE preferred (later dropped) | Chad |
| 2026-12-12 | Greenhouse instead of environmental chamber; weekly seed samples (Sept SBS outline had 4 boxes/crop, chamber, baseline/1 wk/2 wk) | Chad |
| 2026-12-11 | Greenhouse at customer site; Gen250 boxes instead of jars | Team |
| 2026-12-10 | Full gas list; goal = vigor/gas correlations for marketing | Chad |
| 2026-12-08 | Equipco: GT5000 not suited to unattended months-long use | Equipco engineer |

## 8. Next steps (as of 18 Dec 2026)

1. Get the FTIR source's quote and details via J.J. Wilbur: model, availability dates, extension, detection limits, heated cell, CO2 on FTIR, sampler and O2 sensor (Q-022–Q-024).
2. Pick the TC logger and get quotes for it + 28 Type T TCs (Q-025).
3. Confirm site with Beck's: floor space, power, internet, overnight minimum temperature (Q-026).
4. Choose and price the enclosure, heater and humidifier (Q-027).
5. Define control vs DUT per crop and seed moisture targets (Q-028).
6. Book SoDak Labs; confirm weekly turnaround and mycotoxin capability (Q-029).

## Sources

- Recommendation doc (Claude Doc, rev 52, 18 Dec 2026): "Seed respiration monitoring: options, costs and recommendation" — https://claude.ai/artifact/6tV7skKvnzkX4n9GCUxSh5 (full option research, cost tables and literature sources: Gasmet FAQ/brochures, ISTA Q2 review, Vaisala GMP252, LI-850, SUNY ESF rates, Iowa State and Purdue ADDL prices, seed-volatile papers, Kiaitsi et al. 2025, OPI)
- SBS "BoxIQ Seed Quality Study" outline (Sept 2026), shared in Slack
- Gen250 specs — https://seedboxsolution.com/gen250-seed-box/
- SoDak Labs — https://sodaklabs.com/ ; corn AA https://sodakfrontend.azurewebsites.net/corn/corn-vigor-accelerated-aging-aa ; soybean AA https://sodakfrontend.azurewebsites.net/soybean/soybean-vigor-accelerated-aging-aa
- Certified MTP partitioned probes — https://certifiedmtp.com/brass-partitioned-dual-tubed-probe-12-openings-72in ; https://certifiedmtp.com/brass-partitioned-dual-tubed-probe-10-openings-63in
- Grow tents — Gorilla 10×10 https://hydrobuilder.com/products/gorilla-grow-tent-10-x-10-heavy-duty-grow-tent ; VEVOR 10×10 (Home Depot)
- Vendor conversations (not published): Equipco engineer (8 Dec), J.J. Wilbur app engineer + Gasera chemist (16 Dec), Erik at J.J. Wilbur (CO2 on FTIR, 18 Dec)
