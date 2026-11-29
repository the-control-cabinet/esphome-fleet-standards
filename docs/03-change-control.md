# 03 Change control

[← Back to README](../README.md)

## Updates
1. Read the release notes; check open issues for your board type.
2. Update **one** board; watch uptime and the debug sensors for 24 h.
3. Roll out in groups; **hold** during a known regression (e.g. the 2026.10.0 task-watchdog resets, see the [BLE repo](https://github.com/the-control-cabinet/esp32-ble-presence-network/blob/main/docs/03-incident-esphome-2026-10-watchdog.md)).

## Worked example: one board first (20-22 Nov 2026)
The 10-minute list publish was the suspect for in-service watchdog resets. It was removed on one board (Family Room / Kitchen), watched for 24 h+ (33.6 h, no restart, against 12 restarts before), and only then rolled out to the other seven, each built from its live YAML and validated before flashing. Details: [BLE repo, doc 03](https://github.com/the-control-cabinet/esp32-ble-presence-network/blob/main/docs/03-incident-esphome-2026-10-watchdog.md).

## Worked example: hold while tests run (23-26 Nov 2026)
- **ESPHome 2026.11.1** was offered on 25 Nov while two single-board tests were running (the plant board's connection drops, the 1st-floor board's resets). The patch notes were read against the fleet (display, modem, image, ESP8266 OTA, voice, http_request, esp32_hosted, libsodium): nothing for these boards, so the update is **held** until both tests finish. Updating mid-test would have changed two variables at once.
- **Framework pin on one board:** the 1st-floor board runs ESP-IDF 5.5.5 instead of the release's 5.5.6, because the shaver bridge component's issue #26 (5.5.6 drops BLE bonds). Recorded in the register so the board isn't "fixed" back to the default at the next update. The pin alone didn't stop its resets; re-bonding the shaver did ([BLE repo, doc 03](https://github.com/the-control-cabinet/esp32-ble-presence-network/blob/main/docs/03-incident-esphome-2026-10-watchdog.md)).

## Worked example: the hold lifted (27 Nov 2026)
- **An accidental first board.** Flashing a test build on the plant board (09:13) also moved it to 2026.11.1, because the ESPHome dashboard had already updated itself. Lesson: **check the dashboard's version before flashing a test build**, or the test carries a second change.
- **Judging the soak time by risk, not by habit.** The usual rule is one board, then 24 h. Here the patch notes touched nothing on these boards, the one known Bluetooth problem (ESP-IDF 5.5.6 losing bonds) was already handled by the pin, the plant board was already running it, and the only bonded device's board had just passed its own check. The rest of the fleet went straight after (~10:35, Update All), with a 24 h restart check on every board afterwards.
- **Pin external components to a release.** The shaver bridge followed the component's `main` branch, which changes under you on every build. It is now pinned to the release tag matching the installed integration (v0.34.0 = bridge 1.15.0), as its author asks: "always flash a matching pair".
- The pairing is held in the board's flash and survived the update; the shaver reconnected within minutes.

## Diagnostic builds
- A diagnostic build is flagged as such in its header, in the register (firmware column) and in the owner's state register, with what to remove afterwards.
- Example (plant board, 23-24 Nov): connection-drop counters, loop time and BSSID; Wi-Fi power saving off; two 20 ms peak-pressure sensors with `allow_other_uses` on their ADC pins. The peak sensors ruled out water hammer, and, unplanned, cut the board's API drops from ~2.3/h to ~0.4/h (steady traffic), so they stay until that lead is pinned down; then the whole block comes out in one flash.

- **Retiring diagnostics (29 Nov):** the restart-counter package (8 input numbers + an automation, from 19 Nov) removed once the incident closed (final counts kept in the incident record); the 1st-floor board's heap and loop-time sensors removed. The plant board's 29 Nov build is itself a flagged trial (heartbeat, counters, a last-warning recorder) until its 24 h verdict.

## Renames
Follow the [rename runbook](https://github.com/the-control-cabinet/esp32-ble-presence-network/blob/main/docs/04-rename-and-cleanup-runbook.md): reconfigure HA, ignore the stale discovery, delete old MQTT devices, set areas, clear orphaned entities.

## Records
A fleet register: [data/fleet-register.csv](../data/fleet-register.csv) (board, profile, role, firmware, last change).
