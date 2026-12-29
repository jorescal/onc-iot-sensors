# ONC IoT Sensors

The IoT sensor fleet of the ONC HQ Lab homelab: Raspberry Pi Zero W gateways (BLE GATT and Classic-BT/`rfcomm`),
Arduino Uno sensor nodes with HC-05/06 Bluetooth modules, Meraki native BLE/Wi-Fi telemetry, and the MQTT topic
and automation-loop design that ties them to a Mosquitto broker and PRTG.

Live parts of this fleet already feed a radiation-monitoring proof of concept (a BLE dosimeter streamed to
Google Cloud) and the lab's Meraki BLE/Wi-Fi telemetry. Names of the dosimeter collector (host, topics, user,
scripts) are generalized in this public copy.

## Architecture (✅ live, ⏳ designed, not built)

```
✅ BLE dosimeter ── BLE GATT ──▶ pi-dosimeter (Pi Zero W) ──────────┐
⏳ Arduino-A (DHT + microswitch) ┐                                  │
⏳ Arduino-B (float + tilt)      ┴─ Classic BT ──▶ pi-arduino ──────┤
⏳ Arduino-C (DHT11 + IR AC)     ┐                                  │
⏳ Arduino-D (energy: SCT-013)   ┴─ Classic BT ──▶ pi-hvac ─────────┤ MQTT
✅ Meraki access point native BLE + Wi-Fi telemetry ────────────────┤
                                                                    ▼
✅ Mosquitto broker (lab VM): per-client users and topic ACLs
⏳ MQTT over TLS (8883) with client certificates from the lab CA
   topics: homelab/telemetry/…, homelab/status/<device>, …/control/…
   ├──▶ ✅ PRTG: push heartbeats, status topics, threshold alarms
   ├──▶ ✅ gcp-bridge ──▶ Google Cloud (radiation-sensor section)
   └──▶ ⏳ automation: gateway restart, broker load, HVAC setpoint
```

Highlights:

- **Two Bluetooth paths:** BLE GATT for the dosimeter, Classic Bluetooth (`rfcomm` serial bridge) for low-cost
  Arduino nodes that BLE scanners and Meraki telemetry cannot see.
- **Resilient by design:** retained telemetry with last-will status topics, so PRTG can detect a silent device;
  a staged build that verifies each node end to end before adding the next.
- **Security:** IoT devices on their own VLAN and SSID, one broker account per device with topic ACLs, client
  certificates from the lab's own CA planned for MQTT over TLS.
- **Closing the loop:** PRTG thresholds drive automation (planned): restart a gateway, alert on broker load,
  send an HVAC setpoint over MQTT.

> This folder is a **section of the ONC HQ Lab hub** (`sections/iot-sensors/`), also published on its own
> through `git subtree`. Identifying values are `{{TOKENS}}`.

## Status (2026-12-28)

| Node | Role | Status |
|---|---|---|
| `pi-dosimeter` | BLE GATT collector for the BLE dosimeter (software: radiation-sensor section) | ✅ Live since 2026-09-03; fixed IP since 2026-12-10; PRTG push heartbeat since 2026-12-11 |
| `pi-arduino` | Classic-BT/`rfcomm` collector for Arduino-A and Arduino-B | ⏳ Architecture final, not built |
| `pi-hvac` | Classic-BT/`rfcomm` collector for Arduino-C (DHT11 + IR AC control) and Arduino-D (SCT-013 + ZMPT101B energy) | ⏳ Proposed 2026-08-29, nothing purchased |
| Meraki access point (Site A) | Native BLE + Wi-Fi telemetry → `homelab/telemetry/ble/meraki` | ✅ Live since 2026-08-13/15 (hub-configured) |
| ESP32 sensors | Future | — |

Next: build `pi-arduino` (Arduino-A first, see `docs/iot-sensor-fleet.md` §6.8). Waiting on the hub for each Pi's fixed IP
and the AD CS client certificates for MQTT on 8883.

## Layout

| Path | What it is |
|---|---|
| `docs/iot-sensor-fleet.md` | Fleet design: Arduino ingestion (§6.3c), Pi fleet (§6.4), build sequence (§6.8), automation loops (§6.5) |
| `collectors/` | Pi-side collector code (`rfcomm` bridge, systemd units). Empty until `pi-arduino` is built |
| `firmware/` | Arduino sketches. Empty until the nodes are flashed |
| `claude/project-instructions.md` | Instructions for the "IoT Sensors" Claude Project |
| `CHANGELOG.md` | Every change to this section |

## Interface with the hub

The hub owns the network (VLAN 30, IoT SSID, fixed IPs), the broker (accounts, ACLs, TLS) and AD CS client
certificates. This section owns the devices, what runs on them, topic payloads and the automation loops. See the
hub's `docs/integrations/iot-sensors.md`.
