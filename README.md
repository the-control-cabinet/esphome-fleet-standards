# ESPHome Fleet Standards: Running 13 Controllers Like a Managed Estate

**The standards that keep 13 ESPHome controllers consistent and supportable, the way a BMS integrator standardises its outstations: board profiles by role, naming, secrets, logging and diagnostics, MQTT policy, fallback access, change control (one board first) and the rename runbook. Written from real fleet work, including a fleet-wide rework and a firmware-regression investigation.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-fleet%20standards-blue)
![Status](https://img.shields.io/badge/Status-Live%20(documenting)-yellow)

> **The short version:**
> - **Four profiles:** active-connection BLE proxy · passive proxy + discovery logger · lean monitoring board · no-Bluetooth plant board.
> - **Every board:** encrypted API, `!secret` credentials, a fallback hotspot (one shared secret, local-only, used only when Wi-Fi fails), `captive_portal`, INFO logging and basic health sensors. Investigation diagnostics (heartbeats, counters, loop time) are added in a flagged build and retired afterwards.
> - **MQTT only where used,** with discovery off; removed entirely elsewhere.
> - **Change control:** one board first, check uptime, then roll out; hold upgrades during a known regression; pin external components to a release.
> - **Diagnostics that retire:** heartbeats and counters during an investigation, then one timestamped "why did it drop" log sensor; a variance check of the raw pin readings after any wiring work (latest, 30 Nov-1 Dec: [doc 02](docs/02-conventions.md#the-why-did-it-drop-record-30-nov-2026)).

**Portfolio position:** Automation level · controller standards. Related: [BLE network](https://github.com/the-control-cabinet/esp32-ble-presence-network) (profiles in practice, watchdog incident) · [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [water metering](https://github.com/the-control-cabinet/mains-water-metering-modbus-rtu) · [security baseline](https://github.com/the-control-cabinet/smart-home-security-baseline)

---

## Status at a glance

| Item | Status |
|---|---|
| Board profiles A-E and standard blocks | ✅ In use across the fleet ([doc 01](docs/01-profiles.md)) |
| Naming, secrets, logging and diagnostics conventions | ✅ In use ([doc 02](docs/02-conventions.md)) · network-log record, contact check, statistics counter method (1 Dec) |
| Change control: one board first, holds during regressions | ✅ In use ([doc 03](docs/03-change-control.md)), tested by a real regression |
| Fleet register | ✅ Started ([data/fleet-register.csv](data/fleet-register.csv)) |
| Shared `packages:` for the standard blocks; VPin board brought onto the standards | ⏳ To do |

## Why standards for 13 small boards

A BMS integrator never lets each outstation be configured differently: the next engineer has to be able to read any controller, find its diagnostics in the same place and update it without surprises. The same applies to an ESPHome fleet. These standards came from real work: a fleet-wide rework (naming, secrets, logging), and a firmware regression (task-watchdog resets on ESPHome 2026.10.x) that the change-control rules contained to a few boards.

## Profiles by role

| Profile | Used for | Bluetooth | MQTT |
|---|---|---|---|
| **A. Active-connection proxy** | One per floor (BLE connections to devices) | `bluetooth_proxy: active: true` | Scanner only, discovery off |
| **B. Passive proxy + logger** | Other rooms (presence) | `active: false` | Scanner only, discovery off |
| **C. Lean monitoring** | Understairs plant, utility (water metering) | Passive | **None** |
| **D. Plant, no Bluetooth** | Control room (boiler plant, I/O fully allocated) | None | **None** |
| **E. Special** | Camera, VPin, OpenTherm node | Per need | None |

## What every board has

| Block | Standard |
|---|---|
| API | Encrypted; key from `!secret <hostname_underscored>_key` (kept when renaming) |
| Wi-Fi | Credentials by `!secret`; fallback hotspot with **one shared password secret**; `captive_portal` |
| Logging | `level: INFO` (DEBUG only while diagnosing) |
| Diagnostics | Uptime, Wi-Fi signal, heap free, heap max block, loop time; **reset reason** on the boards under investigation |
| Published YAML | Sanitised: secrets only, no SSIDs, IPs, MACs or location names |

Standard blocks: [config/standard-blocks.yaml](config/standard-blocks.yaml).

## Change control in practice

```mermaid
flowchart LR
    R["Read release notes<br/>+ open issues"] --> O["Update ONE board"]
    O --> W["Watch 24 h:<br/>uptime, heap, loop time,<br/>reset reason"]
    W -->|"stable"| G["Roll out in groups"]
    W -->|"regression"| H["HOLD the fleet<br/>record, report upstream"]
```

**Tested for real:** ESPHome 2026.10.0 brought task-watchdog resets on active-connection proxies. The rules held the rest of the fleet, the debug sensors ruled out memory and loop blocking within an hour, and the incident was tracked through 2026.10.1 (still failing) to 2026.10.2 ([incident record](https://github.com/the-control-cabinet/esp32-ble-presence-network/blob/main/docs/03-incident-esphome-2026-10-watchdog.md)). **Then the rule did its job again (19-22 Nov):** a restart counter showed the remaining in-service resets landing on whole multiples of 10 minutes of uptime; the 10-minute list publish was removed on **one board**, which ran 33.6 h clean, and only then on the other seven. **And a hold (25 Nov):** 2026.11.1 was checked against the fleet and held while two single-board tests run; a per-board framework pin (ESP-IDF 5.5.5 on the shaver-bridge board) is recorded in the register so the next update doesn't undo it ([doc 03](docs/03-change-control.md#worked-example-hold-while-tests-run-23-26-nov-2026)). **Lifted (27 Nov):** the whole fleet went to 2026.11.1 the same morning, the soak time judged by risk; the shaver bridge component is now pinned to a release tag instead of `main` ([doc 03](docs/03-change-control.md#worked-example-the-hold-lifted-27-nov-2026)). **Tidied (29 Nov):** the incident's restart counters and debug sensors retired; MQTT discovery confirmed off on every MQTT board; fast plant data sent to Home Assistant as averages after a busy board kept dropping its session ([doc 02](docs/02-conventions.md#mqtt-discovery-checked-29-nov-2026)).

## Conventions worth stealing

- **Hostname** `esp32-<room>`, friendly name `ESP32 <Room>`: one rule, no exceptions.
- **No `//` comments inside lambdas** (a compile issue on 2026.10) and minimal per-event work in BLE lambdas.
- **Keep periodic work small.** An interval lambda runs on the main loop: a 10-minute job that built and published an ~8 KB list caused task-watchdog resets on busy proxies. Publish counts or small per-item messages instead.
- **Flag diagnostic builds** in the YAML header and the register, with a removal list, and take the whole block out in one flash when done.
- **Count restarts per board** during an incident (an HA counter per board, incremented when uptime falls) and compare them against the board's **uptime**, not just the wall clock.
- **Router-side signal as a cross-check:** since the access points became router-managed, each board's Wi-Fi signal is also visible from the router ([home network monitoring](https://github.com/the-control-cabinet/home-network-monitoring-aimesh-ha)).

## Documents

| Doc | Contents |
|---|---|
| [01 Board profiles](docs/01-profiles.md) | Profiles by role, with the standard blocks |
| [02 Conventions](docs/02-conventions.md) | Naming, secrets, logging, diagnostics, fallback access |
| [03 Change control](docs/03-change-control.md) | Updates, renames, regressions |

## Roadmap
- [ ] Fleet register populated (13 boards)
- [ ] VPin board moved onto the standards
- [x] Fleet-wide change after a one-board test (list publish removed, 22 Nov)
- [ ] Shared packages (ESPHome `packages:`) for the standard blocks

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Standardisation | Profiles by role across 13 controllers |
| Configuration management | Naming, secrets, sanitised publishing |
| Change control | One-board-first updates; regression holds |
| Diagnostics | Uniform health sensors on every board |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
