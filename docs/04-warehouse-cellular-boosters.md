# 04 — Warehouse cellular signal boosters (Goodhope + customer sites)

Research summary from 9 Dec 2026. Goal: reliable cellular for our 1NCE LTE-M devices during OTA updates in warehouses — first at our Goodhope facility, then possibly at customer warehouses. Not legal advice; regulatory points should be confirmed with an RF regulatory consultant before any customer rollout (Q-018).

## 1. Current install: SureCall Fusion5s 2.0 at Goodhope

- Label: "This is a CONSUMER device", FCC ID **RSNFUSION5S-X20**, S/N on unit label.
- FCC grant (27 Mar 2018): equipment class **B2W — Part 20 Wideband Consumer Booster (CMRS)**. Grant note: authorization covers only operation by / marketing to members of the general public **for personal use** per 47 CFR 20.21(a) and (g). [fccid.io]
- **Conclusion:** not compliant for our use. Wideband consumer boosters are personal-use only (47 CFR 20.21(a)(7)); a company using it for commercial IoT devices is enterprise use. Enforcement against a working consumer booster is rare (typically interference-driven), so keeping it at our own facility is a risk-tolerance call — but it is not an option for customer sites.

## 2. Registration basics

- Consumer boosters: the **subscriber** registers with **their own carrier** and gets that carrier's consent. Carrier forms (Verizon, AT&T, T-Mobile) require a direct account; we have none — our devices are on **1NCE** (IoT MVNO roaming on a US host network).
- MVNO customers generally register through the reseller. 1NCE has **no published booster registration process** (as of 9 Dec 2026) → must ask via support ticket (Q-014).
- Workers' personal phones: each carrier's consent applies to its own subscribers. Incidental third-party use is covered by 20.21(b) "de minimis" — but that allowance flows *to* bystanders of a subscriber's booster; it doesn't make a company booster personal use.

## 3. The rule: 47 CFR §20.21 (cellular boosters)

| Type | Enterprise use? | Conditions |
|---|---|---|
| Wideband consumer (e.g. Fusion5s) | **No** | 20.21(a)(7): personal use only |
| Provider-specific consumer (locked to specific carrier PLMNs) | **Yes**, since 2018 (FCC 18-35) | Subscriber of that carrier; carrier consent + registration |
| Industrial (20.21(c)) | **Yes** | FCC license or **express consent** of each licensee whose frequencies are retransmitted; compliant industrial booster |

- "Personal use" / "enterprise use" are not defined in §20.3. FCC usage: consumer boosters are "marketed to and sold for personal use by individuals" (2013 R&O); 2018 order removed the restriction for provider-specific boosters so "businesses, public safety entities, educational institutions, and other enterprise users" could use them, allowing "any subscriber — individual or non-individual." The 2018 FNPRM proposed the same for wideband boosters; as far as found, **not adopted** (current eCFR still has (a)(7)).
- Arguing our use is "personal" is not credible: operator is the company, devices are company assets, purpose is commercial.
- **Correction to note:** "Part 90" + FCC Class B registration (§90.219, fcc.gov/signal-boosters/registration) applies to Part 90 PLMR boosters. Cellular industrial boosters operate under §20.21(c) (carrier consent). Vendors call any industrial booster "Part 90" loosely. Confirm registration needs with the integrator (Q-019).

## 4. Options for customer warehouses

1. **Provider-specific consumer booster** (Cel-Fi). Enterprise-legal. Locked to the configured carrier(s)' PLMN IDs. Registration/consent would need to go through 1NCE. Risks: 1NCE won't handle it; 1NCE changes host network; devices camp on a non-boosted PLMN (mitigate with firmware PLMN preference, `AT+COPS`).
2. **Industrial booster** (e.g. SureCall Force8 Industrial, FCC ID RSNFORCE8-IND, 80 dB, Sentry cloud monitoring, covers T-Mobile 600 MHz; HiBoost Industrial 50K / Pro25T-6s; Cel-Fi QUATRA 4000i). All-carrier, but **per-site written consent** from each carrier boosted — the real bottleneck at scale. Usually sold only through integrators.
3. **Avoid boosters**: LTE-M CE mode A/B / NB-IoT CE; local OTA via a site gateway over BLE/Wi-Fi; staging guidance (dock doors, off racking, RSRP threshold before OTA). Gateway OTA is the most promising long-term — no regulatory exposure, faster, less 1NCE data.

At scale, remote monitoring matters (we'd be operator of record and must shut down on request): Sentry (SureCall) or WAVE (Cel-Fi).

## 5. Provider-specific consumer boosters (essentially all Nextivity Cel-Fi)

| Model | Carriers | Bands (US) | Coverage | Price (MSRP, Dec 2026) |
|---|---|---|---|---|
| Cel-Fi GO G41 | 1 | AT&T B2/4/5/12; Verizon B2/4/5/13; T-Mobile B2/4/5/12 | ~15k sq ft | ~$1,363 (5Gstore) – $1,499.99 (Waveform), amplifier |
| Cel-Fi GO G43 / G43 FN | Up to 3 (2 bands per operator, 6 total) | 2, 4, 5, 12, 13, 25 (+14 on FN) | ~22k–50k sq ft | **$5,249** amplifier (G43-BBBE and G43-CBBE); not sold online — integrators |
| Cel-Fi QUATRA 4000c | Up to 4 | Part 20 certified: 2, 4, 5, 12, 13, 25 | Large buildings (active DAS) | Quote only |
| Cel-Fi QUATRA 1000 | 1 | per config | Large buildings | Check availability |

- G43 FCC test report references KDB 935210 D04 (Provider-Specific Consumer Booster) → confirmed provider-specific. QUATRA 4000c is Part 20; equipment class not yet confirmed on fccid.io (Q-017). QUATRA **4000i** is the Part 90/industrial variant — don't confuse.
- Multi-carrier ≠ wideband: provider-specific boosters may cover multiple licensees named at certification ("licensee(s)"), with per-operator channelized boosting.
- **Not supported:** B66 (only the B4 portion), B71 (n71), n41, n77.
- **Cheaper than G41? (checked 15 Dec 2026):** no new provider-specific option found. Waveform: Cel-Fi is the only maker of single-carrier boosters. Cheaper paths: reseller/volume pricing (G41 $1,363 at 5Gstore vs $1,499.99 Waveform); used/open-box Cel-Fi GO X G32 (discontinued, G41 predecessor, single-carrier 100 dB). Cel-Fi GO RED (B12/B14 FirstNet, list ~$720) is discontinued. Budget "Verizon/AT&T" boosters (e.g. Phonetone, B12/13/17) are multi-licensee band boosters — check FCC ID; likely wideband consumer, same personal-use problem as the Fusion5s.
- **Estimate (not sourced):** installed G43 incl. donor/indoor antennas, cable, pro install ≈ **$7k–$10k per site**. Get real quotes (Q-016).

## 6. Band fit for our devices

- Our devices: **B2, B4, B12, B13, B66**. Low band (B12 AT&T/T-Mobile, B13 Verizon) is most useful in cluttered warehouses.
- Carrier LTE-M bands (third-party / GSMA sources): AT&T 2, 4, 12; Verizon 13 (and LTE on 4); T-Mobile 2, 4, 12, 66, 71, 85.
- Cel-Fi covers B2/B4/B12/B13 → good fit. T-Mobile B71 is not covered by any Cel-Fi model, but our devices don't use B71 anyway.
- G43 config: per operator, low band (B12 or B13) + strongest mid band (B2 or B4).

## 7. Recommended next steps

1. Read serving PLMN + band at Goodhope (`AT+COPS?`, `AT%XMONITOR`) — Q-013. PLMN = MCC+MNC (e.g. 310-260 T-Mobile, 310-410 AT&T, 311-480 Verizon); a provider-specific booster only boosts approved PLMNs, and what matters is the serving (host) PLMN, not 1NCE's home identity.
2. Ask 1NCE (Q-014): will they register provider-specific boosters with the US host network(s) and obtain consent; which host(s); can they get blanket consent for industrial boosters; can SIMs be steered to a specific host.
3. Pilot a **GO G41** at Goodhope configured for the serving carrier (replacing the Fusion5s). Standardize on G41 if 1NCE uses one host; use G43 only at mixed-carrier sites.
4. In parallel, evaluate gateway-based OTA as the booster-free path.

## Sources

- Cheaper options (15 Dec 2026) — https://www.waveform.com/pages/verizon-signal-boosters ; https://www.waveform.com/products/used-scratch-and-dent-cel-fi-go-x-g32 ; https://nextivityinc.com/go-red/ ; https://www.onesdr.com/cheap-cell-phone-signal-boosters/

- FCC ID RSNFUSION5S-X20 grant — https://fccid.io/RSNFUSION5S-X20
- 47 CFR §20.21 — https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-20/section-20.21
- FCC 18-35 / fact sheet DOC-349526A1 (2018 signal booster order + FNPRM) — https://docs.fcc.gov/public/attachments/DOC-349526A1.pdf ; Federal Register 2018-08031 — https://www.govinfo.gov/content/pkg/FR-2018-04-18/pdf/2018-08031.pdf
- FCC provider-specific consumer booster definition — https://www.fcc.gov/node/181047
- 47 CFR §90.219 — https://www.law.cornell.edu/cfr/text/47/90.219 ; FCC Part 90 boosters — https://www.fcc.gov/node/181049
- SureCall Force8 Industrial — https://surecall.com/office-boosters/force8 ; datasheet https://cdn.shopify.com/s/files/1/0358/5537/files/Force8_Industrial_Data_Sheet.pdf
- HiBoost Pro25T-6s — https://powerfulsignal.com/booster-kits/hiboost-pro25t-6s
- Cel-Fi QUATRA 4000i — https://www.signalboosters.com/cel-fi-quatra-4000i/ ; 4000c user guide — https://fcc.report/FCC-ID/yetq41recu/6365490.pdf
- Cel-Fi GO G41 bands/price — https://waveform.com/products/cel-fi-go-g41 ; https://5gstore.com/product/23115_nextivity_cel-fi_go_g41_smart_booster.html
- Cel-Fi GO G43 — https://waveform.com/products/cel-fi-go-g43 ; https://support.cel-fi.com/hc/en-us/articles/20865590626715 ; price https://modemexpress.com/go-g43/ ; FCC test report https://fcc.report/FCC-ID/YETG43-CBBE/7820770.pdf
- AT&T LTE-M bands — https://www.gsma.com/iot/?p=15153 ; US Cat-M deployments (third-party) — https://www.lansitec.com/blogs/nb-iot-cat-m-worldwide-deployment/
- Carrier booster registration — T-Mobile https://www.t-mobile.com/support/coverage/register-a-signal-booster ; AT&T https://cellbooster.att.com/static/welcome ; Verizon https://www.verizon.com/solutions-and-services/accessories/register-signal-booster
