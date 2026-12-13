# Measurement log

[← Back to README](../README.md) · Measurement plan: [debug-interface.md](debug-interface.md#1-measurement-plan-before-any-connection)

Electrical measurements on the examined sample (main PCB `P-XTRV-A1 V2.0`). Pad numbers refer to the [annotated bottom-side photo](../images/annotated/06-main-pcb-bottom-test-points-annotated.jpg). Results here carry the verification level **Measured**.

## Session 1 – 13 December 2026

| Item | Value |
|---|---|
| Instrument | Fluke 117, continuity function (beeper on below approx. 20 Ω, off above approx. 250 Ω, per the Fluke 114/115/117 manual) |
| Conditions | Batteries removed (device unpowered), main PCB lifted out of the housing, bottom side (test pads) facing up |
| Leads | COM and V/Ω jacks; function test with shorted probes: beeper on |

### M1 – Ground reference

| From | To | Result | Conclusion |
|---|---|---|---|
| Pad 4 `GND` | Battery minus contact `BA–` | Continuity (beeper on, steady once the probe was seated; brief intermittent beeping before that, attributed to probe contact on the solder surface) | `GND` pad is connected to battery minus – **Measured** |

### M2 – Short-circuit check of signal pads against GND

| Pad | Result against `GND` | Conclusion |
|---|---|---|
| 1 `CLK` | No continuity | No direct short to ground |
| 2 `DIO` | No continuity | No direct short to ground |
| 3 `RST` | No continuity | No direct short to ground |
| 5 `VCC_MCU?` | No continuity | No direct short to ground |
| 6 `TX` | No continuity | No direct short to ground |
| 7 `RX` | No continuity | No direct short to ground |

"No continuity" means the resistance is above the beeper threshold. The actual resistance values were not recorded. This check rules out a hard short but does **not** identify the signals; their functions remain a **Hypothesis**.

## Pending

| Step | Measurement | Status |
|---|---|---|
| M3 | DC voltages against `GND` with the board powered from 2 × AA (BAT+, VCC_MCU?, RST, DIO, CLK, TX, RX) | Next |
| M4 | Continuity pad ↔ SoC pin (CLK ↔ PA01 pin 27, DIO ↔ PA02 pin 28, RST ↔ RESETn pin 13) | Planned |
| M5 | Ribbon cable pin order CON1 ↔ CON2 and display pads | Planned |
| M6 | Logic-analyser capture of TX/RX and the display bus | Planned |
