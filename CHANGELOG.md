# Changelog

## 1.1.5 — 2026-12-03

- Update Ruff to 0.17.6, the pinned SonarQube scan action (v8.5.1) and the hassfest validation action.
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.1.4 — 2026-11-23

- The integration is now in the default HACS store and the Home Assistant Marketplace. No custom repository is needed.
- README: "Open in the Marketplace" and "Add integration" buttons, a "HACS Default" badge, and a link bar under the badges. Shorter install steps.
- Climate entity: uses the `native_temperature_unit`, `native_target_temperature` and `native_current_temperature` properties from Home Assistant 2026.11. This removes the deprecation warnings in the log. Older Home Assistant versions (from 2026.10.1) still work.

## 1.1.3 — 2026-11-19

- HACS and the Home Assistant Marketplace now install from the `webasto_cool_top_trail.zip` release asset (`zip_release` in `hacs.json`), so installs and updates show up in the download count.
- A new release workflow builds that ZIP, checks it, and attaches it to every published release.
- Maintenance release with no integration or firmware behavior changes.

## 1.1.2 — 2026-11-19

- README: the logo, title, badges and tagline are now centered. The logo and badges show on GitHub only, not in the Marketplace.
- Documentation-only maintenance release with no integration or firmware behavior changes.

## 1.1.1 — 2026-11-19

- README: added GitHub badges (CI, validation, quality gate, release, HACS, Home Assistant version, license).
- README: new look with the integration icon, a short tagline, tables and section icons. The badges and icon show on GitHub only, not in the Marketplace.
- Documentation-only maintenance release with no integration or firmware behavior changes.

## 1.1.0 — 2026-11-18

Production ready: every control is now tested on a real air conditioner.

- Tested on a Webasto Cool Top Trail: power, all modes, target temperature,
  fan speeds, Sleep, panel display, panel lock, both timers and timer
  execution, and following the handheld remote. Results are recorded in
  `docs/validation.md`.
- Removed the beta and "not yet confirmed on the AC" notes from the README and
  documentation.
- Installation steps for the Home Assistant Marketplace (built in from
  Home Assistant 2026.11), with HACS steps kept for 2026.10. The README hides
  the GitHub-only install steps when shown in the Marketplace.
- Added the `climate.heat_pumps_air_conditioning` category to the manifest.
- No integration or firmware behavior changes.

## 1.0.6 — 2026-11-18

- Update Ruff to 0.17.5 and the pinned SonarQube scan action (v8.5.0).
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.0.5 — 2026-11-12

- Update Ruff to 0.17.4 and the pinned SonarQube scan action (v8.4.1).
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.0.4 — 2026-11-05

- Update pytest-homeassistant-custom-component to 0.13.375, Ruff to 0.17.3,
  and the pinned SonarQube scan action (v8.4.0).
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.0.3 — 2026-10-28

- Update pytest-homeassistant-custom-component to 0.13.374 (Home Assistant
  2026.10.3), Ruff to 0.17.2, the pinned Hassfest action, and the pinned
  setup-python action (v7.1.0).
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.0.2 — 2026-10-22

- Update pytest-homeassistant-custom-component to 0.13.373 (Home Assistant
  2026.10.2), Ruff to 0.17.1, and the pinned Hassfest action.
- Align the CI Ruff version with the development requirements.
- Maintenance release with no integration or firmware behavior changes.

## 1.0.1 — 2026-10-14

- Run every HACS validation check, including brands (the integration ships its
  own icon), in preparation for inclusion in the HACS default store. No
  functional changes.

## 1.0.0 — 2026-10-14

First stable release for Houghton-made Webasto Cool Top Trail air conditioners.
Changes since 1.0.0 beta 1:

- Controls are available immediately, with or without an IR receiver, starting
  from off, heat/cool, 22 °C, high fan. With a receiver, remote use replaces the
  settings. The "Awaiting remote frame" status is removed.
- One self-contained ESPHome device YAML (`esp32/example.yaml`) with comments on
  what to change and remove. ESPHome fetches only the IR codec
  (`webasto_ir.h`) from GitHub as an external component; no header file or
  remote YAML package needs to be placed or referenced. Research YAML moved to
  `captures/`.
- Simpler, beginner-friendly README with the full device YAML.
- The Webasto "W" logo is shown as the integration icon in Home Assistant
  (from the CC0 [Webasto Logo 2024.svg](https://commons.wikimedia.org/wiki/File:Webasto_Logo_2024.svg)).

Requires Home Assistant 2026.10.1 or newer and ESPHome 2026.9.1 or newer.
IR state is assumed: neither transmission nor reception proves appliance operation.
Physical acceptance of generated commands by an actual AC remains unverified.

## 1.0.0 beta 1 — 2026-10-14

First public prerelease for Houghton-made Webasto Cool Top Trail air conditioners.

- HACS installation and setup by selecting an existing ESPHome bridge device.
- One climate entity for on/off, cool, heat, dry, fan-only, automatic heat/cool,
  target temperature, fan speed and Sleep.
- Native Celsius and Fahrenheit targets, with capture-backed conversion rules.
- Panel display and control lock switches, independent ON/OFF timer switches,
  and schedule time entities. Every explicit command refreshes the appliance clock.
- Full-state CARRIER_AC128 encoding and decoding with integrity checks,
  timing-tolerant reception, and preservation of unknown fields.
- ESPHome receiver/transmitter bridge, transmitter-only defaults, and no API
  reboot timeout when Home Assistant is disconnected.
- State persistence, connection diagnostics, serialized commands, and bounded
  failure handling without automatic retransmission.
- User installation guide, entity reference, functional/technical designs, and
  documented protocol research with sanitized remote captures.
- CI for lint/format, 288 tests, a 90% coverage gate, Sonar with real coverage,
  ESPHome validation and firmware compile, Hassfest, and HACS. Verified integration
  statement coverage: 99.27%.
- Upgrade checkout to v7.0.1 and setup-python to v7.0.0; handle Sonar secret
  restrictions on Dependabot-triggered workflows.

Requires Home Assistant 2026.10.1 or newer and ESPHome 2026.9.1 or newer.
IR state is assumed: neither transmission nor reception proves appliance operation.
Physical acceptance of generated commands by an actual AC remains unverified.

## Development history

Before this prerelease, the repository used 0.0.1 scaffold and 0.1.0 development
versions. These were not published releases. Development progressed from the
original 31-command ESPHome prototype through button-by-button remote captures,
full-state protocol decoding, Home Assistant entity implementation, and
Fahrenheit control. Research evidence remains in `captures/` and `docs/`.
