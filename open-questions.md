# Open Questions

Format: ID · question · owner · status. When closed, record the answer and link where it's documented. Never renumber.

| ID | Question | Owner | Status |
|---|---|---|---|
| Q-001 | Exact S140 version used by QPTag Gen2, and is its Nordic listing (likely 138767) still accepted in Qualification Workspace? | Tyson / Chad | Open |
| Q-002 | Exact SDC version pulled in by `nrf-sdc` for Gen3, and does Nordic have a qualified controller DN for nRF54LM20A at that version? | Tyson | Open |
| Q-003 | Does a draft Gen3 project with only the GAP Broadcaster role pass the Workspace consistency check without pulling in L2CAP/ATT/GATT/SMP? | Chad | Open |
| Q-004 | How many Designs will the SIG count across Gen2, Gen3, Grain Bin, Tank Monitor? (Email SIG support with SoC + stack versions.) | Chad | Open |
| Q-005 | Which legal entity (Seedbox Solution vs Trace Engineering) should own Bluetooth listings, and who is authorized to accept the SIG license agreements? | Chad / legal | **Closed 2026-12-10:** P2 Services, LLC (Seedbox Solution is its DBA) is the SIG member and owns the listings; Chad is Primary Contact. See docs/01 §4, D-007. |
| Q-006 | Did any Gen2 units ship to customers with older firmware that enabled connectable mode / DIS, and is Gen2 already in the field unqualified? | Chad / Tyson | Open |
| Q-007 | Adopter vs Associate (small) membership — depends on Q-004 Design count. | Chad | Open |
| Q-008 | QPTag Gen3: will A3 (Taoglas PCS.26.A, 54.6 × 13 × 3 mm FR4, est. ~3–4 g on ~58 mm² of pads) stay on during the inverted second reflow, or must it be bonded / soldered after? Need real weight from Taoglas and assembler's call. See docs/02 §8. | Chad / assembler | Open |
| Q-009 | Fanstel BM15C spec §7 says "No opposite side re-flow is allowed due to module weight." Confirm with Fanstel that this means the module must not be reflowed while inverted (so U15's side goes last), and whether adhesive is acceptable. See docs/02 §8. | Chad | Open |
| Q-010 | BM15C reflow peak temperature / time at peak — only shown in the §7 profile figure. Read it off the figure (BM20C spec: 260 °C, 30 s). See docs/02 §8. | Chad | Open |
| Q-011 | Tank Monitor: final LTE match values (R80 / C52 / C51 / L6) after pigtail tuning in the enclosure with 4 cells and radar hardware installed. See docs/03 §4. | Chad | Open |
| Q-012 | Tank Monitor: does PCS.26.A peak gain per band (on the longer v2 board, after retuning) stay within the nRF9151 grant's antenna-gain limits? Check against chamber data. See docs/03 §6. | Chad | Open |
| Q-013 | Which host PLMN and band do our 1NCE devices use at Goodhope (`AT+COPS?`, `AT%XMONITOR`)? Drives provider-specific booster config. See docs/04 §7. | Chad | Open |
| Q-014 | Will 1NCE register provider-specific consumer boosters with its US host network(s) and obtain consent? Which host(s)? Can they get blanket consent for industrial boosters or steer SIMs to a specific host? See docs/04 §2, §7. | Chad | Open |
| Q-015 | Keep, retune, or remove the Fusion5s (wideband consumer, personal-use only) at Goodhope pending a compliant replacement? See docs/04 §1. | Chad | Open |
| Q-016 | Real installed quotes for Cel-Fi GO G41 and G43 (antennas, cable, install); $7k–$10k per G43 site is an estimate. See docs/04 §5. | Chad | Open |
| Q-017 | Confirm the Cel-Fi QUATRA 4000c equipment class on fccid.io (provider-specific consumer vs other). See docs/04 §5. | Chad | Open |
| Q-018 | Have an RF regulatory consultant confirm: wideband personal-use restriction still in force; provider-specific booster via MVNO (1NCE) registration is acceptable for customer-site deployments. See docs/04 §3. | Chad | Open |
| Q-019 | For cellular industrial boosters (e.g. Force8), is FCC Class B registration required, or only carrier consent under §20.21(c)? See docs/04 §3. | Chad / integrator | Open |
| Q-020 | Which SIG company field (Business name, Legal name, or DBA) appears on public Qualified Product listings? If Business name, request a change to "Seedbox Solution" via SIG support (legal name stays P2 Services, LLC). See docs/01 §4. | Chad | Open |
| Q-021 | ULTI CAM drills NPTH 0.06–0.075 mm over drawing (Tag-Connect 0.991→1.05 and 2.375→2.45 mm; 2.489→2.55 mm). Confirm finished NPTH sizes will meet the drawing, or accept. Also confirm OK with U8 8 mil vias at 0.30 mm drill. See docs/02 §9. | Chad / ULTI | Open |
| Q-022 | Seed study FTIR source (via J.J. Wilbur): quote and rental terms (minimum, shipping, support), model, availability dates, can the ~1 month be extended to match a 1–2 month run, detection limits for low-level VOCs, heated cell? See docs/05 §2, §8. | Chad / J.J. Wilbur | Open |
| Q-023 | Is CO2 measured on that FTIR (per Erik, J.J. Wilbur), and which multipoint sampler and inline O2 sensor pair with it? See docs/05 §2. | Chad / J.J. Wilbur | Open |
| Q-024 | Does J.J. Wilbur's offer of application support and setup help still apply with the new FTIR source, or who provides it? See docs/05 §2. | Chad | Open |
| Q-025 | Thermocouple logger: 4× Pico TC-08 (~$2.5k–3.7k est.) or Campbell CR1000Xe + AM25T (~$4.8k–7k est., recommended for reliability)? Get quotes incl. 28 Type T TCs. See docs/05 §2.2. | Chad | Open |
| Q-026 | Beck's site: floor space for the enclosure, power, internet, and overnight minimum temperature (sizes the heater). See docs/05 §5. | Chad / Beck's | Open |
| Q-027 | Enclosure type and price: foam-wrapped grow tent, modular panel room, or insulated container; plus heater and humidifier. Must allow probe headroom. See docs/05 §5. | Chad | Open |
| Q-028 | What do control vs DUT mean for each crop, and what seed moisture targets? See docs/05 §2. | Chad / team | Open |
| Q-029 | SoDak Labs: turnaround for weekly pulls, and do they run mycotoxin tests? If not, add a mycotoxin lab. See docs/05 §6. | Chad | Open |
| Q-030 | Which partitioned probe (Certified MTP 72 in/12-opening, 63 in/10-opening, or Fisher NC1795006) — price and fit for a ~62 in Gen250? See docs/05 §6. | Chad | Open |
| Q-031 | Will a 1–2 month run show measurable vigor decline? If not, raise seed moisture/temperature or add accelerated-aging jars. See docs/05 §2. | Chad / team | Open |
| Q-032 | Add occasional sorbent tubes to GC-MS at quality pulls for ppb mold/lipid markers and low ethylene that FTIR misses? See docs/05 §3. | Chad | Open |
