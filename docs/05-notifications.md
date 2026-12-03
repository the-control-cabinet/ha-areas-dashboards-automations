# 05 Notifications

[← Back to README](../README.md)

Priorities follow the [alarm and trend strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy):

| Priority | Examples | Channels | Quiet hours | Acknowledge |
|---|---|---|---|---|
| **P1 Life safety** | Fire, CO, major leak | Critical push to all phones (bypasses silent), speaker announcement, pixel display, all lights on | **Ignored** | Required; repeats every 2 min |
| **P2 Urgent** | Intruder alarm, plant fault, cylinder cut-out tripped, garage open at night | Push to all adults; persistent notification | Ignored | Required |
| **P3 Action today** | Low battery, device offline, filter due, washing done | Push to the responsible person; persistent | Held until morning | Optional |
| **P4 Information** | Bin day, aurora, rain coming, train delays | Pixel display or dashboard; push only if subscribed | Held | No |

**Rules:** one message per event (no repeats unless P1/P2); every message says what, where and what to do; cleared conditions send a short "resolved"; a weekly digest lists nuisance alarms for review.

## Built example: leak alerts (3 Dec 2026)

The first P1 alarms built to this table, for three water-leak sensors ([package](https://github.com/the-control-cabinet/layered-leak-detection/blob/main/config/leak_alerts.yaml)):

- **First alert critical** (iOS `push: sound: critical: 1`), so it sounds through silent and Do Not Disturb.
- **Reminders silent** (`push: interruption-level: passive`): up to 5, 5 minutes apart, delivered to the notification centre without sound. Leak-sensing cords can stay wet for hours, so endless critical repeats would teach the owner to ignore them.
- **All clear** as a normal notification once dry for 2 minutes.
- **Restart handling:** sensors returning from `unknown` after a restart aren't treated as new events. A stored list of known-wet sensors (an `input_text`, which survives restarts) is compared after startup: new wet = critical, already known = quiet.

This departs from the table's "repeats every 2 min" for P1: in practice the owner chose one critical alert plus quiet reminders.

