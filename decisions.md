# Decisions Log

Format: ID · date · decision · why · source doc. Newest at the bottom. Never renumber; supersede instead.

| ID | Date | Decision | Why | Ref |
|---|---|---|---|---|
| D-001 | 2026-12-03 | Release firmware for QPTag Gen2/Gen3 is non-connectable advertising only (Broadcaster). Connectable mode and DIS stay behind test-only feature flags, compiled out of release builds. | Never used in the field; reduces code size, complexity, power — and shrinks SIG qualification scope to GAP Broadcaster. | docs/01 §6, §7 |
| D-002 | 2026-12-03 | Gen3 firmware stays on Rust/Embassy (Nordic SDC via `nrf-sdc` + TrouBLE host); not moving to Zephyr/NCS. | Team preference (Tyson). Accept GAP Broadcaster testing of TrouBLE as the cost. | docs/01 §6 |
| D-003 | 2026-12-03 | Use Nordic nRF54L15-DK as the PTS tester radio. | LE-only, Core 6.2, actively maintained; other dongles EOL or limited to Core 5.4. | docs/01 §8 |
| D-004 | 2026-12-04 | Keep engineering notes in GitHub repo `cjblanch/engineering-notes`. | Durable access from any device; Claude can read/write it from any session. | index.md |
