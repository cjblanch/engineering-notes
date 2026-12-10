# 01 — Bluetooth SIG Qualification

- **Status:** Active — membership application in progress
- **Owner:** Chad
- **Created:** 2026-12-04
- **Applies to:** QPTag Gen2 (nRF52840 / S140), QPTag Gen3 (nRF54LM20A), any future BLE product

---

## 1. What it is

Bluetooth "registration" is formally the **Bluetooth Qualification Process**. Any company that sells a product containing Bluetooth, or uses the Bluetooth name/logo, must:

1. Be a Bluetooth SIG member (Adopter tier is free), and
2. List each product via the Qualification Process.

Qualification grants the Bluetooth **patent/copyright license** and **trademark license**. It is separate from FCC/ISED/CE radio certification — a pre-certified module covers the radio regs but does nothing for SIG qualification.

The process was overhauled 1 July 2024 (QPRD v3) and updated again 21 July 2025 (QPRD v4). Launch Studio was replaced by **Qualification Workspace** (qualification.bluetooth.com). Old terms: "Declaration Fee" → **Product Qualification Fee**; "QDID" → **Design Number (DN)** (new DNs start with "Q"). Much online guidance still describes the pre-2024 process.

## 2. Fees (effective 1 March 2026, USD)

| Tier | Annual dues | Per qualification |
|---|---|---|
| Adopter | $0 | $12,000 |
| Contributing Adopter (small / large) | $3,500 / $16,500 | $8,000 first per year, then $12,000 |
| Associate (small / large) | $11,250 / $52,500 | $6,000 |

- Fee is **per Design, not per product.** Additional products from the same member using the same Design are listed free.
- Different SoC or different stack version ⇒ likely a new Design ⇒ new fee. Confirm the exact boundary with SIG support.
- Using pre-qualified silicon, stacks, or modules removes **testing**, never the **listing fee**.
- Break-even: Associate (small) pays off at ≥2 Designs per year.
- Small vs large tier definitions are not on the fee page — confirm with SIG.

Source: https://www.bluetooth.com/fee-schedule/

## 3. Enforcement / penalty for not qualifying

- SIG runs a Trademark License Enforcement Program: market audits, customs referrals, competitor reports. Applies to non-members too.
- Cost recovery fees (current schedule): $0 if resolved in days 0–45, $6,000 from day 46 to suspension, up to $14,500 after suspension — on top of the normal qualification fee.
- Customs can impound unqualified products.
- Bigger exposure: shipping unqualified means **no Bluetooth patent license** — relevant to customers and acquirer due diligence (PE-backed company).

## 4. Membership application (Seedbox Solution)

- **Formation document:** the state-filed document that created the entity (Articles of Organization for an LLC). Not the operating agreement, EIN letter, or business license.
- **Legal Company Name:** must match the formation document exactly, including the entity suffix (e.g. "LLC").
- **Jurisdiction of Formation:** United States. **Local jurisdiction:** the state printed on the Articles of Organization (not necessarily where the company operates).
- **Status (2026-12-10): membership active.** Adopter, member number 56922. Chad is the Primary Contact.
- **Member entity: P2 Services, LLC** (legal name on the Articles of Organization). **Seedbox Solution is a registered DBA of P2 Services, LLC** (confirmed with finance, 2026-12-10). One entity, so P2 Services, LLC holds the Bluetooth license and owns the listings.
- SIG company profile fields:
  - **Legal name:** must stay "P2 Services, LLC" (matches the formation document). Do not change it.
  - **Business name:** display name, currently "P2 Services LLC". Only SIG support can change it.
  - **Doing business as:** editable by us; set to "Seedbox Solution".
  - Which field appears on public Qualified Product listings is unconfirmed (Q-020).
- Atlassian Access on the SIG profile = login to the SIG's Confluence/Jira (working groups, draft specs, errata). Not needed for qualification.

## 5. How a qualification is built

A listing covers every Bluetooth layer the product implements:

| Layer | Contents |
|---|---|
| Controller | RF-PHY, Link Layer |
| Host | L2CAP, ATT/GATT, SMP, GAP |
| Profiles/services | Any SIG-adopted GATT service (DIS, BAS, …) |
| Extras | Mesh, LE Audio, Channel Sounding, etc. |

- Unmodified pre-qualified layers are **inherited** by referencing their DN/QDID (QPRD "Option 2a": combine existing designs). No testing for those layers.
- Anything not covered by an existing listing must be tested. Tests **above HCI** (host, profiles) can be self-run with the SIG's PTS tool; tests **at or below HCI** require a recognized test facility (BQTF).
- Custom 128-bit UUID services need no qualification. Proprietary DFU (MCUmgr, Nordic DFU) adds nothing.
- Any modification to a qualified stack breaks inheritance for that layer.

### Where QDIDs/DNs come from

From **Nordic**, not the module vendor. Fanstel's datasheets list QDID 108621 for the whole BT840 family — that is simply Nordic's S140 v6.0.0 listing. Look up the actual stack version in Nordic's per-SoC compatibility matrix (docs.nordicsemi.com → SoC → Bluetooth QDID/DN matrix).

Example values (nRF52840):
- S140 v6.0.0 → 108621; S140 v6.1.0 → 115277; S140 v7.0.1–v7.3.0 → 138767
- NCS 3.2.0 → Host Q378879, SDC Q381268 (Core 6.2)

### Module vs bare SoC

No difference for SIG qualification (both inherit Nordic's DNs). The module's value is **FCC/ISED/CE modular approval**, pre-tuned antenna/RF, and integrated passives. Chip-down only pays off at high volume or when an intentional-radiator cert campaign is happening anyway.

### DIS is NOT covered by Nordic's stack listings

Nordic's S140/NCS listings cover core layers only. Nordic once had an nRF5 SDK profile listing covering DIS (QDID 49943), but it applied only to Nordic's unmodified C `ble_dis` code, dates from ~2014, and does not cover a Rust implementation. A Rust DIS must be tested (short PTS suite) or replaced by a custom 128-bit service.

## 6. Product analysis

### QPTag Gen2 — nRF52840, S140, `nrf-softdevice`

- S140 = full controller + host, one Nordic listing. `nrf-softdevice` is an API wrapper; it does not break inheritance. MBR/SoftDevice used as stage-0 boot is irrelevant to qualification.
- Production firmware uses **non-connectable advertising only** (Broadcaster). Connectable mode + DIS exist only behind test feature flags.
- **Result: paperwork only — no testing.** One fee ($12k as Adopter).
- Verify the referenced S140 listing is still accepted (older Core 5.1-era listing — check it isn't deprecated/withdrawn in Qualification Workspace).

### QPTag Gen3 — nRF54LM20A, Nordic SDC (via `nrf-sdc`) + TrouBLE host

- No SoftDevice exists for nRF54; controller is Nordic's SoftDevice Controller (same library as NCS). Should inherit Nordic's controller DN if the SDC version matches a listed NCS release for nRF54LM20A.
- **TrouBLE is not qualified** (project states qualification is a future goal).
- Because production is Broadcaster-only, only **TrouBLE's GAP Broadcaster role** should need testing — not ATT/GATT/SMP. Confirm with a draft consistency check in Qualification Workspace before paying.
- Cost estimate: $12k fee + GAP Broadcaster testing (DIY with PTS: <$1k cash + 2–5 engineer-days; test house: est. $2k–6k — get quotes).
- Each TrouBLE upgrade that touches host code may require re-testing / a new Design.
- Alternative if scope grows: move the BLE path to Zephyr/NCS host (fully pre-qualified). Team decision: not using Zephyr.

### Total estimate (Adopter)

Gen2 $12k + Gen3 $12k + testing ⇒ **~$24k–30k**. Associate (small) is roughly equal in year one and cheaper afterwards if more Designs follow.

## 7. Release-build rules (required for the Broadcaster-only scope)

1. Connectable mode and DIS must be **compiled out** of release builds, not just disabled at runtime.
2. Test firmware must never ship on customer units or be enabled in the field.
3. Any future OTA that adds connectable/GATT features requires a qualification update first.
4. Device info carried as manufacturer-specific advertising data is not DIS and adds nothing to qualify.

## 8. PTS test setup (for Gen3)

- PTS software: free for SIG members. Windows only (use a VM with USB passthrough if needed).
- Tester radio: **Nordic nRF54L15-DK** — LE-only, Core 6.2, actively maintained, requires PTS ≥ 8.9.0. Dedicate it to PTS during the campaign.
- Rejected: legacy BR/EDR/LE dongle (Core 4.2, EOL), Laird 451-00004 (EOL), Intel BE200v2 (Core 5.4, unneeded BR/EDR).
- DUT: Gen3 board running release (non-connectable) firmware.

## 9. Open items

See `../open-questions.md` (Q-001 – Q-006).

## Sources

- SIG fee schedule — https://www.bluetooth.com/fee-schedule/
- QPRD — https://www.bluetooth.com/download/qprd-document
- SIG enforcement program — https://www.bluetooth.com/develop-with-bluetooth/qualify/trademark-license-enforcement
- Nordic NCS Bluetooth qualification — https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/bt/bt_qualification/index.html
- Nordic nRF52840 QDID matrix — https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/page/comp/nrf52840/nrf52840_ble_qdid_qual_matrix.html
- DevZone: DIS/BAS require testing on NCS — https://devzone.nordicsemi.com/f/nordic-q-a/111081/testing-requirements-for-bluetooth-sig-certification
- DevZone: Nordic profile subsystem QDID 49943 — https://devzone.nordicsemi.com/f/nordic-q-a/2239/qdid-for-device-information-service
- TrouBLE — https://github.com/embassy-rs/trouble
- Fanstel BT840 datasheet (QDID 108621) — https://pdf.elecfans.com/p/6792288.html
- SIG PTS — https://www.bluetooth.com/develop-with-bluetooth/qualify/qualification-test-tools/profile-tuning-suite/
