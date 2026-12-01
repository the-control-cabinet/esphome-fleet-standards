# Changelog

## [0.2.5] - 2026-12-01 (batch 22)
- README: 'every board' standards reworded so investigation diagnostics are clearly temporary (consistent with the retiring-diagnostics rule); the shared fallback-hotspot secret stated with its limits. Status moved from the title; portfolio badge links to the account page.

## [0.2.4] - 2026-12-01
- Conventions: the "why did it drop" network-log record replaces heartbeats and counters; the contact check after maintenance (variance of successive pin-voltage readings, worked example); reading daily counters from the 23:00 statistics bucket; entities a build stops providing.
- Fleet register: control room tidy build (30 Nov), diagnostics retired.

## [0.2.3] - 2026-11-29
- Conventions: fast data to HA as averages (a board at ~7 messages/s dropped its session in short stalls); diagnostics trimmed to uptime, Wi-Fi signal and reset reason outside flagged builds; MQTT discovery audit (7 of 8 already off, the 8th fixed), clearing retained discovery topics, checking `_2` names before deleting; zsh tooling note.
- Change control: retiring diagnostics (restart-counter package, 1st-floor debug sensors).
- Fleet register: 1st-floor board and plant board builds of 29 Nov.

## [0.2.2] - 2026-11-27
- Change control: worked example of the hold being lifted (accidental first board, soak time judged by risk, external components pinned to a release tag matching the integration).
- Fleet register: whole fleet on ESPHome 2026.11.1 (27 Nov); 1st-floor board pin + shaver bridge 1.15.0; plant board heartbeat diagnostic build.

## [0.2.1] - 2026-11-26
- Change control: worked example of a hold (ESPHome 2026.11.1 checked and held while tests run); per-board framework pin recorded (ESP-IDF 5.5.5, bridge issue #26); diagnostic builds flagged with a removal list (doc 03).
- Fleet register: 1st-floor board pin (23 Nov); plant board diagnostic build (24 Nov).
- README: change control and conventions.

## [0.2.0] - 2026-11-22
- Conventions: keep periodic (interval) work small; count restarts per board against uptime during incidents (doc 02, README).
- Change control: worked example of one board first (the 10-minute list publish removed on one board, 33.6 h clean, then the fleet) (doc 03, README).
- Fleet register: scanner boards count-only, firmware 2026.10.2, last changes 20-22 Nov.

## [0.1.1] - 2026-11-03
- README expanded: status, why standards, profiles and standard blocks inline, change control diagram with the real 2026.10 regression, conventions.

## [0.1.0] - 2026-10-28 (design stage)
- Initial design: 01 Board profiles, 02 Conventions, 03 Change control.
