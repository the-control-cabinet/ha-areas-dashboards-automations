# Changelog

## [0.3.6] - 2026-12-09 (batch 34, repo review)
- README: dated "Where it stands (9 Dec 2026)" line added.

## [0.3.5] - 2026-12-09 (batch 32, includes batch 31)
- LI-08 closed as verified (4 clean runs). Doc 08: diagnostics retired (restart counters, BLE trial, control-room diagnostics, RAMSES packet log off).

## [0.3.4] - 2026-12-07 (batch 31)
- **LI-08 v4:** the plugs are Zigbee (Zigbee2MQTT), not Wi-Fi; lost confirmations left a stale state; the logic is now one script that reads each plug's real state before retrying and notifies on a persistent miss. Package `config/packages/christmas_lights.yaml` v4; doc 04 and catalogue CSV updated; lesson revised.

## [0.3.3] - 2026-12-07 (batch 30)
- Doc 04, LI-08 built example corrected: the four plugs weren't unavailable, Home Assistant held a stale state; working since, and the limit of verify-and-retry when the reported state is stale.

## [0.3.2] - 2026-12-06 (batch 29)
- Doc 04 and catalogue CSV: **LI-08 seasonal plug schedule** (live 5 Dec) with its package `config/packages/christmas_lights.yaml` (v3) and a built example: a missed command on one plug, plugs unavailable overnight, and the verify-and-retry fix.

## [0.3.1] - 2026-12-03 (batch 24)
- Doc 08 §2a: the clean-up applied on 3 Dec (item-by-item check, before/after write rates, router scan slowed instead of excluded, "Save and finish" lesson, 2026.12 library-pin note).
- Doc 05: built example of P1 leak alerts (critical first alert, silent reminders, restart handling).
- README status row updated.

## [0.3.0] - 2026-12-02 (batch 23)
- README: status at a glance table.
- Doc 08 correction: the air-con fix measured properly (~465 → ~262 rows/h; the earlier zero was the integration stuck unloading); utility-room board diagnostics made internal.

## [0.2.1] - 2026-12-01 (batch 22)
- README: status moved from the title to the status badge; portfolio numbering replaced by the programme steps (A-F) and levels; portfolio badge links to the account page.

## [0.2.0] - 2026-12-01
- New doc 08: housekeeping: unavailable-entity audit (templates by integration and per device), database writers query and the three remedies (air-con polling fixed at source), repack, template pitfalls (`this` in trigger conditions, markdown literal blocks, Evohome climate attributes, daily statistics bucket).

## [0.1.0] - 2026-10-29 (design stage)
- Initial design: information model (floors, areas, labels, naming, helpers), home modes and occupancy, dashboard hierarchy to high-performance HMI principles, automation catalogue (58 automations), notification priorities, build and change control, roadmap.
