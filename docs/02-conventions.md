# 02 Conventions

[← Back to README](../README.md)

| Topic | Standard |
|---|---|
| **Hostname** | `esp32-<room>` (lower case, hyphens); friendly name `ESP32 <Room>` |
| **API key secret** | `<hostname with underscores>_key`; the value is kept when renaming |
| **Fallback hotspot** | SSID per board (never published); **one shared password secret** |
| **Logging** | `level: INFO` (DEBUG only while diagnosing) |
| **Diagnostics** | Uptime, Wi-Fi signal and reset reason on every board; heap, loop time and similar only in flagged diagnostic builds |
| **Fast data to Home Assistant** | Keep 1 s readings on the board for its own logic; send them to HA as 5-10 s averages, and text states only on change. A board sending ~7 messages/s dropped its HA session in short stalls; at ~1.7/s it rode them out (29 Nov) |
| **Lambdas** | No `//` comments inside lambdas (ESPHome 2026.10 compile issue); keep per-event work minimal |
| **Published YAML** | Sanitised: secrets only, no SSIDs, IPs, MACs or location names |

## Periodic work (added 22 Nov 2026)
- Interval lambdas run on the main loop: keep them short. No building or publishing of large payloads (an ~8 KB JSON list every 10 minutes caused task-watchdog resets on busy proxies). Publish counts, or one small message per item.
- During an incident, count restarts per board in HA and line them up against **uptime**: a fixed multiple of an interval points straight at that job.

## MQTT discovery (checked 29 Nov 2026)
- Boards that use MQTT only for their own topics (the BLE scanner counts) set `discovery: false`. HA gets every entity over the native API; discovery would announce each sensor a second time, and the API copy then gets a `_2` entity ID.
- Audit 29 Nov: 7 of the 8 MQTT boards already had it; the 1st-floor board was the exception (fixed the same evening).
- **Turning discovery off doesn't remove what was announced:** the broker keeps each retained `homeassistant/<domain>/<node>/<object>/config` message. Clear them by publishing an empty retained payload to each topic (the topics are listed in the MQTT device's "MQTT INFO"); a short temporary script does several at once. Do the same after removing sensors from a board that still announces, or after a rename (old node name).
- Before deleting any `_2` entity, check what uses it: several `_2` names in this estate are the live names (other integrations), not MQTT duplicates.

## Tooling note
- The SSH add-on's shell is zsh: `*` patterns and `===` are interpreted before the command runs. Wrap one-off commands in `bash -c '...'`.

## The "why did it drop" record (30 Nov 2026)
Once a connection investigation ends, the boards keep **one** text sensor instead of counters and heartbeats. It holds the newest 3 events, each with a timestamp: API client connected or gone, Wi-Fi link up or lost, and filtered log warnings. Each entry:
- has its ANSI codes and component prefix stripped;
- ignores routine noise;
- is capped at 250 characters.

The timestamp is Home Assistant time, falling back to uptime. It costs one message per event, and the next drop explains itself (e.g. "api.connection: Buffer full, ping queued", 1 Dec). Note: "API client connected" also fires when the ESPHome log viewer attaches.

## Contact check after maintenance (1 Dec 2026)
After disturbing an analogue sensor's wiring, compare the **variance of successive readings** of its raw pin voltage before and after. Use a few hours each side, and drop any pair of readings that spans the work window. This separates a poor contact (frequent jumps) from real slow changes, which a plain min/max/standard deviation can't. In the worked example, three pressure boxes were reseated:
- boiler: 0.85 → 0.72 mV²;
- right inlet: 0.52 → 0.33 mV²;
- left inlet: 10.4 → 17.4 mV², within its normal draw-transient range.

So none of the contacts was faulty. The query is in the plant repo, doc 05.

## Reading counters from long-term statistics (29 Nov 2026)
- For a daily total of a counter that resets at midnight, read the **23:00 hourly bucket**. The 00:00 bucket carries the previous day's final value, which shows up as repeated pairs.
- Alias tables explicitly (a bare `id` is ambiguous across `statistics` and `statistics_meta`).
- For on-hours of a binary state, use the `states` table with `lead()` over `last_updated_ts`.

## Entities a build stops providing
ESPHome removes from Home Assistant any entity the new build no longer provides. Home Assistant keeps it under `deleted_entities` in the entity registry, so a registry grep still finds it. That isn't a live entity, and there's nothing to delete by hand.
