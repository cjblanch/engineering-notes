# 02 — QPTag Gen3 Rev 1 release review (R89 snapshot, 4 Dec 2026)

Design review of the QPTag Gen3 CCA (1000-233, bare PCB 1000-235, Rev 1) as released from Altium on 2026-12-04 at 15:13 (Releaser `Snapshot\1`: Fabrication + Variant 1 / Variant 2 / Prototype Variant). Compared against the 2 Dec release (FAB 1.2 / SRC 1.5). Earlier reviews (24 Nov – 2 Dec) live in the claude.ai "QPTag Gen3" project.

## 1. Variants

| Variant | Drawing / BOM | Module (U15) | Contents | Placed parts |
|---|---|---|---|---|
| V1 | 1000-233-1 | Fanstel BM15C (nRF54L15) | Reduced build: no nRF7000, A121 or fuel gauge; Y3 32 kHz crystal | 122 |
| V2 | 1000-233-2 | Fanstel BM20C (nRF54LM20A) | Full build: nRF7000 (U8), A121 (U6), BQ35100 gauge (U2) | 196 |
| Prototype | 1000-233-PROTOTYPE | Fanstel BM15C | Full V2 feature set on BM15C: V1 config resistors (R42, R64, R67, R69, R71, R73, R75, R77, R79, R81) + Y3 instead of V2's R63–R82 (even) | 197 |

Never fitted in any variant: C8, C9, C12, C17, C18, C26, C77, J2, J4, J5, L21, R4, R26, R29, R48, R49.

## 2. Change in this release

- **R89 (0 Ω 0402, fitted in all variants)** added in series on the nRF9151 LTE antenna feed: U10 pin 35 (ANT) → R89 → node (C77 shunt, DNI; C22 8.2 pF series) → A3 (Taoglas PCS.26.A) with L6 6.8 nH shunt. The feed now has a full series–shunt–series–shunt matching chain.
- To make room, U10 (nRF9151) moved 0.79 mm toward the board centre, along with C23, C24, C25, R13, R14, R17, R21, R24, R48, R49, R57, R60, R61 and U4. C77 moved 0.25 mm. Routing around it was redone on all four layers (SIM, SWD, A121 and nRF7000 SPI, module config nets, L3 VDD_LP pour).

## 3. Board checks (from ODB++)

- 223 parts, 192 nets, 763 vias. No shorts, no opens.
- Min spacing 0.127 mm; annular ring ≥ 0.152 mm; hole-to-hole ≥ 0.432 mm; copper-to-edge ≥ 0.255 mm; hole-to-edge ≥ 0.457 mm.
- Altium DRC 0 violations / 0 warnings. Schematic vs PCB differences report: none.
- ERC: 5 "no driving source" warnings (acc_int_2, FUG_EN, i2c_scl, NRF7000_SCLK, WIFI_VBAT_EN; all reach the module only through the 0 Ω config resistors, benign) + 1 new "off-grid NetParameter" on Cellular.SchDoc (cosmetic).

## 4. RF

- New feed segments: U10 → R89 and R89 → C22 are 10.4 mil coplanar waveguide (CPWG). Gap to top GND 0.184 mm and 0.301 mm. L2 GND under 100 % and 89 % (the C22 end reaches the antenna clearance edge).
- GNSS feed (U10 pin 42 → C19) unchanged: 10.4 mil, 0.178–0.182 mm gap, solid L2.
- Impedance table on the fab drawing: 50 Ω ±10 %, 10.4 mil trace, 7 mil gap, top layer over L2. Note 21 lets the fab compensate width and requires TDR coupons and a report.

## 5. nRF9151 after the move

- Same 9 GND vias under the module.
- Decoupling distances unchanged: C24 1.10 mm, C25 1.66 mm, C23 2.21 mm, C21 2.55 mm from the module pins.

## 6. Release data consistency

- ODB++ variant membership = pick-and-place = BOM for all three variants (pick-and-place also carries 6 fiducials + 6 test points not on the BOM).
- R89 is on the existing 0 Ω BOM line (Stackpole RMCF0402ZT0R00 / Samsung RC1005J000CS).
- The Prototype BOM part data matches V1/V2 for every shared reference except U15 (BM15C, intended).
- The fab data copied into each variant folder is geometrically identical to the main Fabrication output on every layer (copper, mask, paste, silk, drill, outline).
- Assembly drawings show exactly each variant's fitted parts. Prototype note 5 now references BOM 1000-233-PROTOTYPE. All drawing corner tabs read REV 1.

## 7. Prototype on BM15C — pin check

First build with the radios on a BM15C. Checked the Fanstel BM15C pad map against the nRF54L15 clock-pin rule (SPI SCK and TWI SCL must use dedicated clock pins; QFN48 clock pins: P0.03/04, P1.03/04/08/11/12, P2.01/06):

- nRF7000 SPI: SCK P2.01 (clock pin), MOSI P2.02, MISO P2.04, CS P2.05 (port 2, the SPIM00 high-speed port).
- A121 SPI: SCK P1.04 (clock pin), MOSI P1.05, MISO P1.07, CS P1.12.
- I²C: SCL P1.08 (clock pin), SDA P1.02. **P1.02 defaults to an NFC pin — firmware must configure the NFC pins as GPIO** (also applies to V1).
- BATT_MON on P1.13 (AIN6). Y3 on P1.00/P1.01 (XL1/XL2).

## 8. Still open

- uC_swdio 0.14 mm from a J2 Tag-Connect NPTH (fabs usually want ≥ 0.25 mm).
- No overall board thickness tolerance on the fab drawing (stackup total 1.51 mm).
- New bottom-edge notch (2.54 mm wide, round-ended, 2.78 mm deep) is not dimensioned on the fab drawing.
- A3 (PCS.26.A) retention during the inverted second reflow — see Q-008.
- Meaning of Fanstel's "no opposite side re-flow" — see Q-009.
- BM15C reflow peak temperature — see Q-010.

## Sources

- Altium release data, `Releases\Snapshot\1`, 2026-12-04 15:13 (ODB++, Gerbers, pick-and-place, BOMs, drawings, DRC/ERC/differences reports).
- Fanstel BM15C/BM05C Product Specifications Ver 1.00 (Jan 2025), §7 — https://www.mouser.com/datasheet/2/915/BM15C_2bProduct_2bSpecifications-3555318.pdf
- Fanstel BM20C Product Specifications Ver 1.01 (Nov 2026).
- Nordic nRF54L15 datasheet, pin assignments / clock pins.
- Taoglas PCS.26.A datasheet — https://www.taoglas.com/datasheets/PCS.26.A.pdf
