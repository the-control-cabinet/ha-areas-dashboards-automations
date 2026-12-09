# 08 Housekeeping: unavailable-entity audit, database writers, template pitfalls (29 Nov-3 Dec 2026)

**Before building the occupant layer, the existing install was audited. It had 661 unavailable entities and a 6.7 GB database. Most of the noise came from a few integrations: dead cloud links duplicating devices Home Assistant already runs natively, old pairings, and boards publishing far more often than anyone looks.**

## 1. Unavailable entities, by integration
Count unavailable entities per integration, then drill into each suspect integration **per device ("x of y unavailable")**. A device with *all* its entities unavailable is dead; one with a few is usually normal.

```jinja
{% set ints = ['alexa_devices','smartthings','homekit_controller','esphome','mqtt','lightwave_smart','rtl_433','hue','google_home','nest_legacy'] %}
{% for i in ints %}
{% set e = integration_entities(i) %}
{{ i }}: {{ e | select('is_state','unavailable') | list | count }} of {{ e | count }}
{% endfor %}
```

```jinja
{% set i = 'smartthings' %}
{% set ns = namespace(devs={}) %}
{% for e in integration_entities(i) %}
  {% set d = device_attr(e,'name') or 'no device' %}
  {% set c = ns.devs.get(d, [0,0]) %}
  {% set ns.devs = dict(ns.devs, **{d: [c[0] + (1 if is_state(e,'unavailable') else 0), c[1] + 1]}) %}
{% endfor %}
{% for d, c in ns.devs.items() | sort %}{{ d }}: {{ c[0] }} of {{ c[1] }}
{% endfor %}
```

**What the audit sorted (661 in total):**

| Class | Examples | Action |
|---|---|---|
| Expected (device off or asleep) | PC agents, a grill, TVs, a 3D-printer camera, a shaver | Leave |
| Normal "nothing set" | next alarm / reminder / timer on every smart speaker | Optionally disable |
| Dead duplicates of native devices | a second cloud platform's copies of speakers, lamps and switches; an old HomeKit bridge pairing (61 of 61 dead while the native integration has 58 working lights) | Delete or disable once coverage is checked |
| Per-device noise | one firmware update entity per lighting device, all unavailable | Disable |
| Discovery leftovers | retained MQTT discovery topics from boards since moved to the native API | Clear the retained topics |
| Passing devices | neighbours' tyre-pressure and weather sensors picked up by a 433 MHz receiver | Delete |
| Real faults | an offline display, a voice integration needing a reload, a smoke alarm off the network | Fix |

## 2. Who writes to the database
Rows per entity over the last hour:

```sql
SELECT m.entity_id, COUNT(*) AS rows_last_hour
FROM states s JOIN states_meta m ON s.metadata_id = m.metadata_id
WHERE s.last_updated_ts > strftime('%s','now') - 3600
GROUP BY m.entity_id ORDER BY rows_last_hour DESC LIMIT 30;
```

Three remedies, in order of preference:
1. **Fix at source.** A LocalTuya air-con was polled every few seconds (~465 rows an hour). A 60 s scan interval brought it to ~262 rows an hour (measured over 9.8 h after a restart). An earlier "0 rows" check was wrong: the integration had stuck "Unloading" after the options change, so the entity was unavailable. **Check availability alongside any zero count.** Likewise, the utility-room board's two pressure-voltage diagnostics were made `internal: true` (no longer sent to Home Assistant), and their rows went to zero.
2. **Calm the board.** Use ESPHome delta or throttle filters on values that change slowly.
3. **Exclude from the recorder** values nobody charts: raw pin voltages, heap and loop-time diagnostics, "last poll" timestamps. Exclusions don't affect live triggers. Check with a `grep` of `/config` that no history-based sensor (statistics, `history_stats`) reads them.

Repacking took the database from 6.68 to 5.7 GB.

## 2a. The clean-up applied (3 Dec 2026)

Every proposed change was walked through item by item against the live config before anything was applied: a script listed each custom component's config entries and YAML references, and every proposed recorder exclusion's references in automations, scripts, packages and dashboards. That check overturned two assumptions: the projector components were wanted (their setup had been lost, not abandoned), and Ramses Extras had a use after all (its RF debugger).

| Change | Rows/hour before → after (same hours, 2 vs 3 Dec) |
|---|---|
| Board heap and loop-time diagnostics excluded (debug component to come off each board at its next flash) | 6,744 → 0 |
| Evohome device `_status` sensors excluded (a "seconds since heard" attribute ticking every minute; the RAMSES packet log keeps the diagnostics) | 3,120 → 0 |
| Calibration-only voltages excluded (pin voltages kept: they diagnosed a sensor dropout) | 875 → 0 |
| A grill's "last poll" timestamp excluded | 360 → 0 |
| Router device trackers: **scan slowed from 30 to 120 s** instead of excluded, so their history stays for diagnosis | ~9,100 → ~2,300 expected |
| **Total** | **~37,900 → ~26,400 before the router change** |

Also removed: two unused custom components (no config entry, no YAML). Kept, though unconfigured: components the owner intends to set up. One lesson from the router option: in a multi-page options menu, **"Save and finish" is a menu item**; closing the dialog discards the change, so check the stored option rather than the screen.

**Upgrade to 2026.12 the same morning:** the copied second Evohome integration pinned an older library and broke the core one at startup. Details and fix are in the Evohome repo; the general rule is that any custom component copied from core needs its library pin checked before every upgrade.

## 3. Template pitfalls met on the way
- **`this` isn't available in trigger conditions** of a trigger-based template. A once-per-night guard written with `this` never applied, so the sensor recorded three times. Read the sensor's own attribute with `state_attr('sensor.x','recorded_at')` instead.
- **Markdown cards:** write `content: |` (literal). With `>-` the newlines fold and a table collapses into one line.
- **Climate entities on an Evohome hub:** the hub entity has no `temperature` attribute, and zone IDs don't carry the hub number. Look zones up by name and use `.get()`.
- **Statistics that reset daily:** read the 23:00 hourly bucket. The 00:00 one repeats the previous day's final value.

## Addendum (9 Dec 2026): diagnostics retired

Diagnostics are added for a question and removed when it's answered:

| Diagnostic | Since | Evidence it can go | Done |
|---|---|---|---|
| ESP proxy restart counters (`esp_proxy_restarts.yaml`, 8 input_numbers) | 19 Nov | 0 restarts in 7 days after the fix | package already removed |
| BLE proxy "all devices" publish off (trial) | 20-22 Nov | stable since | trial closed, setting kept |
| Control-room diagnostic sensors (API/Wi-Fi disconnects, loop time, BSSID) | 23 Nov | no states for 7 days; not in the registry | already gone (old recorder rows purge with keep_days) |
| RAMSES packet log | Nov | not needed for current work; ~2.2 MB/day | **off 9 Dec** via the integration's options flow (scripted through HA's API, then checked: log stopped growing) |

Lesson: check the evidence (counts, last state, file growth) before and after switching a diagnostic off, and script the change through the integration's own options flow rather than editing `.storage`.
