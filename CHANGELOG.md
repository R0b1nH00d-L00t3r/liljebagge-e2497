# Changelog

All notable changes to this documentation project are listed here.

## [0.1.6] – 2026-12-13

### Changed
- Valve-closing analysis: field observation (valve pin free, recalibration helps only briefly), hypothesis on warm-valve stalls, head-swap and close-run measurement as next tests; automated retry no longer recommended.

## [0.1.5] – 2026-12-13

### Added
- `docs/matter-and-valve-closing.md`: Matter view of a second unit in daily use (hardware version P2.3, firmware 1.1.6, exposed entities), known firmware behaviour, and an analysis of the valve-closing problem with possible mitigations. Personal data omitted.

## [0.1.4] – 2026-12-13

### Added
- Measurement M3: idle DC levels with the board powered (3.3 V logic on CLK/DIO/TX/RX, RST at 1.8 V, BAT+ and VCC_MCU? both 3.3 V).
- Observation: the white 2-pin part is an LED; it lights red when the board runs without the display PCB.

### Changed
- Debug wiring advice: leave RST unconnected for the first SWD test; do not drive it with 3.3 V.

## [0.1.3] – 2026-12-13

### Added
- Measurement log (`docs/measurements.md`) with the first unpowered continuity checks: `GND` pad confirmed as battery minus; no shorts to GND on CLK, DIO, RST, VCC_MCU?, TX, RX.
- New verification level **Measured**.

### Changed
- Test-point tables, roadmap status and annotated bottom-side photo updated with the measurement results.

## [0.1.2] – 2026-12-13

### Added
- ESP32 SWD probe set up (wireless-esp8266-dap v0.5.0) and verified with OpenOCD elaphureLink v0.4.0 – without a target connected.

### Changed
- ESP32 diagram and debug notes now describe the elaphureLink connection (no usbip driver required).

## [0.1.1] – 2026-12-13

### Added
- Licences: CC BY 4.0 for documentation, photographs and diagrams (`LICENSE-docs`), MIT for code (`LICENSE`).
- Licence sections in both READMEs and licensing note for contributions.

## [0.1.0] – 2026-12-13

### Added
- Bilingual documentation (`README.md` English, `README.de.md` German) with verification levels for every statement.
- Non-destructive teardown guide with photographs.
- Component inventory of the main PCB `P-XTRV-A1 V2.0` and the display PCB `P-XTRV-A2 V2.0`.
- Decoding of the SoC package marking to EFR32MG24B010F1536IM48 using the Silicon Labs data sheet.
- Annotated photographs of both PCB sides, the display PCB, the SoC marking and the battery-compartment latch.
- SVG diagrams: hardware architecture, board interconnect, assumed SWD mapping, planned J-Link wiring, ESP32 CMSIS-DAP with OpenOCD.
- Debug-interface measurement plan, firmware-analysis notes, research notes with verification log.
- Bilingual disclaimer and contribution guidelines.

### Corrected (compared with the initial notes)
- SoC marking line 2 is `B010VI` (not `B010V1`); line 3 is `B02K1Q` (not `B02K1A`).
- SM16020T is an LED matrix driver with a two-wire "quasi-SPI" interface according to its manufacturer.
- `POW_EN` on the display PCB is not visible in the available photograph.

### Privacy
- All published images re-encoded without metadata; Matter QR code and production 2D codes irreversibly redacted.
