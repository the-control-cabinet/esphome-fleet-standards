# 02 Conventions

[← Back to README](../README.md)

| Topic | Standard |
|---|---|
| **Hostname** | `esp32-<room>` (lower case, hyphens); friendly name `ESP32 <Room>` |
| **API key secret** | `<hostname with underscores>_key`; the value is kept when renaming |
| **Fallback hotspot** | SSID per board (never published); **one shared password secret** |
| **Logging** | `level: INFO` (DEBUG only while diagnosing) |
| **Diagnostics** | Uptime, Wi-Fi signal, heap free, heap max block, loop time on every board |
| **Lambdas** | No `//` comments inside lambdas (ESPHome 2026.10 compile issue); keep per-event work minimal |
| **Published YAML** | Sanitised: secrets only, no SSIDs, IPs, MACs or location names |

## Periodic work (added 22 Nov 2026)
- Interval lambdas run on the main loop: keep them short. No building or publishing of large payloads (an ~8 KB JSON list every 10 minutes caused task-watchdog resets on busy proxies). Publish counts, or one small message per item.
- During an incident, count restarts per board in HA and line them up against **uptime**: a fixed multiple of an interval points straight at that job.
