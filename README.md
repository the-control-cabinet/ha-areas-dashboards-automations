# Home Assistant Areas, Dashboards and Automations: the Occupant Layer
**Design proposals for turning ~110 Home Assistant integrations into a coherent building: an area and zone model, home modes and room occupancy, a BMS-style dashboard hierarchy built to high-performance HMI principles, and a catalogue of around 60 automations across life safety, security, heating and cooling, energy, water, lighting and shading, appliances, information and system health, each with triggers, conditions, safety rules and a status.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-operator%20interface%20%26%20automation-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **The gap:** the integrations are in (see the [integration schedule](https://github.com/the-control-cabinet/home-assistant-integration-schedule)), but rooms only have devices assigned, there are a handful of dashboards, and about a dozen automations.
> - **The model:** floors → areas → equipment, with **home modes** (Home, Away, Night, Holiday, Guest) and per-area **occupancy** (Bermuda BLE, phones, motion) as the backbone every automation reads.
> - **The interface:** one landing view, then floors, systems (heating, energy, water, security, plant room) and system health. Grey when normal, colour only when abnormal.
> - **The behaviour:** a numbered automation catalogue ([data](data/automation-catalogue.csv)) built **notify-only first**, then promoted to act, with priorities from the [alarm and trend strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy).
> - **The split:** Home Assistant runs the occupant-facing automations; Node-RED runs plant supervision ([supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer)).
> - **Latest (1 Dec 2026):** housekeeping before building: 661 unavailable entities sorted by integration and device, the top database writers found and calmed, a 6.7 → 5.7 GB repack, template pitfalls ([doc 08](docs/08-housekeeping-audit-and-recorder.md)).
>
> **Where it stands (9 Dec 2026):** designed end to end (areas, modes, dashboards, notifications, ~60-automation catalogue); housekeeping done; first live catalogue item LI-08 verified and closed (Zigbee2MQTT read-back); area model and dashboards next.

**Portfolio position:** Management/Automation levels · operator interface and control strategy. Uses: [integration schedule](https://github.com/the-control-cabinet/home-assistant-integration-schedule) · [BLE presence](https://github.com/the-control-cabinet/esp32-ble-presence-network) · [alarm strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy) · [plant graphics](https://github.com/the-control-cabinet/plant-room-graphics-hmi) · [lighting and shading](https://github.com/the-control-cabinet/lighting-and-shading-control) · [demand-side energy](https://github.com/the-control-cabinet/demand-side-energy-management)

---

## Status at a glance

| Item | Status |
|---|---|
| Information model, modes and occupancy, dashboard hierarchy, notifications, build and change control | ✅ Designed ([docs 01-06](docs/01-information-model.md)) |
| Automation catalogue (~60, by domain, notify-only first) | ✅ Designed ([doc 04](docs/04-automation-catalogue.md), [data](data/automation-catalogue.csv)) |
| Housekeeping before building: unavailable-entity audit, database writers, repack, template pitfalls | ✅ Done 29 Nov-3 Dec ([doc 08](docs/08-housekeeping-audit-and-recorder.md)): recorder exclusions and router scan change applied 3 Dec, database writes down ~30 % before the router change |
| Area model applied in Home Assistant; first dashboards and automations from the catalogue | ⏳ To build · ✅ first live catalogue item: LI-08 seasonal plug schedule with verify-and-retry ([doc 04](docs/04-automation-catalogue.md#built-example-a-seasonal-schedule-that-checks-its-own-work-li-08-5-6-dec-2026)) ([doc 07](docs/07-roadmap.md)) |

## Documents

| Doc | Contents |
|---|---|
| [01 Information model](docs/01-information-model.md) | Floors, areas, zones, labels, naming, helpers |
| [02 Modes and occupancy](docs/02-modes-and-occupancy.md) | Home modes, area occupancy, sleep, guests, calendars |
| [03 Dashboards](docs/03-dashboards.md) | Hierarchy, view-by-view design, card toolkit, HMI rules, wall panel vs phone |
| [04 Automation catalogue](docs/04-automation-catalogue.md) | ~60 automations by domain with triggers, conditions, safety and status |
| [05 Notifications](docs/05-notifications.md) | Priorities, channels, quiet hours, acknowledgement |
| [06 Build and change control](docs/06-build-and-change-control.md) | Packages vs UI, blueprints, testing, shadow mode, naming, backups |
| [07 Roadmap](docs/07-roadmap.md) | Phased delivery |
| [08 Housekeeping](docs/08-housekeeping-audit-and-recorder.md) | Unavailable-entity audit by integration and device, database writers and remedies, template pitfalls (1 Dec 2026) |

Data: [area model](data/area-model.csv) · [dashboard map](data/dashboard-map.csv) · [automation catalogue](data/automation-catalogue.csv)

## Design principles
1. **Safety first, comfort second, convenience third:** life-safety automations never depend on the cloud, presence or a mode.
2. **One source of truth per decision:** modes and occupancy are computed once (helpers/templates) and read everywhere.
3. **Fail safe:** if an input is unavailable, the automation does nothing or reverts to the default, and says so.
4. **Notify, then act:** every new automation starts notify-only; it's promoted after a week without false triggers.
5. **Manual always wins:** a manual change suspends the automation for that device until the next mode change.
6. **Exceptions are visible:** anything disabled, overridden or offline appears on the landing view.

## Skills demonstrated (as designed)
| Skill | Evidence |
|---|---|
| Operator interface design | Dashboard hierarchy to high-performance HMI principles |
| Control strategy | Modes, occupancy and interlocks as a written strategy |
| Alarm management | Priorities, routing, suppression and acknowledgement |
| Change control | Shadow mode, promotion criteria, naming and review |
| Systems integration | ~110 integrations mapped into one model |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Designed and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
