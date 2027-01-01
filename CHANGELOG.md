# Changelog: iot-sensors

Format: `YYYY-MM-DD [origin] summary`. Origin is `hub`, `section` or `import`.

- 2026-12-31 [hub] `claude/project-instructions.md`: shared lab changes go through `ops` (the project writes an OPS REQUEST). Added to the Claude Project the same day.
- 2026-12-29 [hub] Public copy generalized further: access point model, building and switch names, SSID names, internal hostnames, hypervisor name and address range replaced with generic names (Meraki access point, Building 1/2, switch 1/2, IoT SSID, `{{LAB_DOMAIN}}`). Docs only.
- 2026-12-28 [hub] `claude/project-instructions.md`: new session-start rule, read the latest `main` first (sync the GitHub source before relying on any file). Paste into the Claude Project's instructions.
- 2026-12-28 [hub] `README.md` status re-checked against the changelog and the hub's lab-facts: nothing changed since 2026-12-11 (`pi-arduino` not built, still waiting on its fixed IP and MQTT client certificates); date bumped. Docs only.
- 2026-12-20 [hub] Public copy generalized: no device vendor/model names; the dosimeter collector host, topics, user and scripts are shown as generic names (`pi-dosimeter`, `homelab/*/dosimeter`); links to the radiation repo and demo removed. Real names stay in the private hub (lab-facts).
- 2026-12-15 [hub] `README.md`: fleet architecture diagram (live vs designed) and highlights at the top (portfolio presentation, same style as radiation-sensor). Docs only.
- 2026-12-11 [hub] `README.md` status refreshed (2026-12-11): `pi-dosimeter` fixed IP (2026-12-10) and PRTG push heartbeat (2026-12-11); next step and what waits on the hub.
- 2026-12-11 [hub] `claude/project-instructions.md`: coordination protocol (read the hub's docs/coordination/ change log, dependency register and claims; check before changing anything shared; send change rows back as a hub interface change).
- 2026-12-10 [hub] `claude/project-instructions.md`: added the shared lab-facts rule (the project also syncs the hub's `docs/network/lab-facts.md`).
- 2026-10-14 [hub] Lab firewall rebuilt: the Site A inter-VLAN policy now lives in the MX Outbound table. Every IoT-SSID Pi is on the Servers VLAN, which can now reach only the lab DNS/AD server among other lab VLANs, plus the Internet. Pi → broker is same-VLAN and unaffected. No action needed here.
- 2026-10-10 [import] Section created. Moved §6.3c, §6.4, §6.8 and §6.5 verbatim from the hub's
  `homelab_build_plan_v5.md` into `docs/iot-sensor-fleet.md` (tokenized). Known gap: the hub's `ip-vlan-plan.md`
  refers to "build plan 6.3d/6.3e" for the Arduino-C/D (`pi-hvac`) design, but those sections didn't exist in
  the build plan as exported 2026-10-10. The design detail needs to be recovered or rewritten here.
- 2026-10-10 [hub] Added §6.3d (Arduino-C: DHT11 + IR AC control) and §6.3e (Arduino-D: SCT-013 + ZMPT101B energy
  monitor), **reconstructed** from the hub's `ip-vlan-plan.md` references (the original 2026-08-29 build-plan text wasn't
  exported). Only documented facts; open design points listed. Renamed the 6.4 `pi-reserve` row to `pi-hvac` and added
  the 2026-08-29 note that the capacity-fallback role no longer exists.
