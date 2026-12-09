# 03 — Tank Monitor LTE antenna network (nRF9151 → Taoglas PCS.26.A)

Circuit summary of the LTE feed on the Tank Monitor board (v2, longer board, 4 cells, A121 moved to the top side). Snapshot of the schematic as of 9 Dec 2026. The match values are starting values until the board is tuned in its enclosure (Q-011).

## 1. Signal path

nRF9151 ANT (pin 35) → 50 Ω trace → **R80** (series, 0 Ω) → 50 Ω → node (**C52** shunt) → **C51** (series) → 50 Ω → node (**L6** shunt) → **A1** pin 1 (feed).

- A1 = Taoglas PCS.26.A. Pin 2 = GND. Pins 3 and 4 are mechanical pads with no electrical connection ("MEC NC").
- Every segment is drawn as 50 Ω controlled impedance.

## 2. Components

| Ref | Value | Position | Role |
|---|---|---|---|
| R80 | 0 Ω (fitted) | Series, modem side | Production jumper. Also the break point for a tuning pigtail (§4), and a spare series tuning position (L or C) if the match needs one. |
| C52 | 2.7 pF, DNI | Shunt, after R80 | First shunt position of the pi network. Kept on the layout as a tuning option. |
| C51 | 8.2 pF | Series | Series element of the pi network. |
| L6 | 6.8 nH | Shunt at antenna feed | Second shunt position. Also gives the feed a DC path to GND, which helps with ESD. |

As fitted, the network is a series-C / shunt-L L-section. With C52 and R80 available, there are four tuning positions in total: series, shunt, series, shunt. This is the same chain used on QPTag Gen3 Rev 1 with R89 (docs/02 §2).

## 3. J1 removed

An earlier draft had a Murata MM8130-2600RA2 switch connector (J1) with R80's footprint nested inside it. J1 was removed (D-005):

- An SWF switch connector is meant to have IN on the RF-circuit side, and the mated probe looks into the transceiver. As drawn, it would have been a conducted port into the modem, not a way to tune the antenna. *(Inferred from Murata's intended use. The Murata catalog does not state the IN/OUT orientation in text; see Sources.)*
- Conducted testing is not needed for certification (D-006), so a permanent conducted port has no use in production.
- Tuning is done with a pigtail at the R80 pads (§4), with the measurement reference at the same point where R80 sits on production boards.

## 4. Tuning procedure (pigtail at R80)

1. Leave R80 unfitted. Solder the pigtail center conductor to the **antenna-side** R80 pad (toward C52/C51/L6/A1). Solder the shield to the exposed ground next to R80 (§5). The modem-side pad stays open.
2. Calibrate the VNA at the end of the pigtail (SOL), or calibrate at the cable connector and add port extension for the pigtail length.
3. Choke cable currents. Below about 1 GHz the PCS.26.A uses the board ground as part of the radiator, so current on the outside of the cable shield shifts the readings. Put ferrite sleeves or clip-on ferrites along the cable starting close to the board, and run the cable away from the board at right angles from the end opposite the antenna. Check by touching or moving the cable: if the trace moves, the choking is not good enough.
4. Tune in the finished assembly: enclosure, all four cells, A121 and radar hardware in place. The board is unpowered (or at least the modem is not transmitting).
5. Target bands: LTE-M/NB-IoT low band (about 700–960 MHz), mid band (about 1.7–2.2 GHz), and the Skylo NTN L-band (about 1.5–1.66 GHz). *(Band edges approximate; confirm against the final band list.)*
6. Adjust C52 / C51 / L6 (and R80 if a series element is needed). Then fit R80 and confirm with radiated TRP/TIS, because S11 alone does not show efficiency.

## 5. Layout: pigtail ground pads

*Estimates / layout guidance, not a vendor requirement.*

- An exposed-copper (no soldermask) ground strip on each side of the trace at R80. Each strip is about 1–1.5 mm wide and runs from about 1 mm before R80 to 2–3 mm past it in both directions. That covers an antenna-side pigtail for tuning and a modem-side pigtail if a conducted spot check is ever needed.
- Keep the same gap to the trace as the rest of the coplanar ground (about 50 Ω). Removing the soldermask over a few millimeters shifts the impedance by only a few ohms, which is negligible at these frequencies.
- 3–4 vias per strip at about 1 mm pitch to the reference plane, placed along the edge facing the trace.
- Keep tall parts out of a cable-width corridor behind R80 so the pigtail can lie flat along the trace (toward the modem side, which is unused during tuning).
- Strip width suits 1.13 mm micro-coax or 0.047" semi-rigid (UT-047, about 1.2 mm OD). For 0.085" semi-rigid, make the strips about 2 mm wide.
- Strips with several vias soak up heat. Preheat the board or use a large iron tip for the shield joint, and strain-relieve the cable.

## 6. Certification

- The nRF9151 is already certified. The previous product needed only OTA (TRP/TIS) and RSE testing, with no conducted tests (Chad, 9 Dec 2026). The Tank Monitor follows the same path (D-006).
- OTA and RSE samples are standard production builds with R80 fitted.
- The PCS.26.A peak gain per band must stay within the antenna-gain limits of the nRF9151 grant. The longer board and the retuned match can raise peak gain slightly, so check this against chamber data (Q-012).

## 7. Still open

- Final match values after tuning in the enclosure (Q-011).
- PCS.26.A peak gain vs the nRF9151 grant limits (Q-012).
- No factory per-unit conducted RF check is possible. Production test relies on functional/OTA checks (attach, RSSI).

## Sources

- Tank Monitor schematic, LTE Matching Network sheet (screenshots, 9 Dec 2026): J1 version and R80-only version.
- Murata Microwave Coaxial Connectors catalog (Cat. O30E), switch connectors overview (p. 4) and SWF / MM8130-2600 (p. 8) — https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/13/Microwave_Coaxial_Conn_Cat030E.pdf
- Taoglas PCS.26.A datasheet — https://www.taoglas.com/datasheets/PCS.26.A.pdf
- Certification path: Chad's experience with the previous nRF9151 product (OTA + RSE only).
