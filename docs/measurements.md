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

### M3 – DC voltages, powered

| Item | Value |
|---|---|
| Instrument | Fluke 117, V DC (high-impedance input; not Auto-V LoZ) |
| Conditions | Main PCB outside the housing, powered from two AA cells in series connected to the battery contacts; display PCB **not** connected; black probe on pad 4 `GND` |
| Observation | The white 2-pin part at the upper edge (marker 22) lights **red** in this state |

| Pad | Measured | Interpretation |
|---|---|---|
| 10 `BAT+` | 3.3 V | Battery voltage; polarity correct |
| 5 `VCC_MCU?` | 3.3 V | SoC-side supply at 3.3 V. Because `BAT+` is also 3.3 V, this measurement cannot tell whether the rail is regulated or the battery voltage passed through – **Hypothesis** open |
| 3 `RST` | 1.8 V | Consistent with RESETn, which the data sheet states is internally pulled up to DVDD; suggests DVDD ≈ 1.8 V (e.g. from the SoC's DC-DC converter) – **Hypothesis** |
| 1 `CLK` | ≈ 0 V (0.004–0.005 V) | Idle low, consistent with SWCLK |
| 2 `DIO` | 3.3 V | Idle high, consistent with SWDIO |
| 6 `TX` | 3.3 V | Idle high, consistent with a UART output |
| 7 `RX` | 3.3 V | Idle high, consistent with a UART input with pull-up |

Values as read from the meter (one decimal place). The red LED indicates a state that may differ from normal operation (display missing); pin levels in normal operation may differ.

**Consequences for the debug connection**

- Logic level on `CLK`, `DIO`, `TX`, `RX` is 3.3 V: a 3.3 V probe (ESP32, J-Link with VTref = 3.3 V) needs no level shifter on these lines.
- `RST` idles at about 1.8 V. **Do not drive it with a 3.3 V push-pull output.** Leave it unconnected for the first SWD test (OpenOCD can use a software reset), or pull it low only through an open-drain stage.

## Pending

| Step | Measurement | Status |
|---|---|---|
| M4 | Continuity pad ↔ SoC pin (CLK ↔ PA01 pin 27, DIO ↔ PA02 pin 28, RST ↔ RESETn pin 13) | Planned |
| M4b | `VCC_MCU?` with weaker cells (e.g. 2 × NiMH ≈ 2.4 V) to see whether the rail is regulated | Planned |
| SWD | First read-only SWD connection with the ESP32 probe (GND, CLK, DIO only) | Next |
| M5 | Ribbon cable pin order CON1 ↔ CON2 and display pads | Planned |
| M6 | Logic-analyser capture of TX/RX and the display bus | Planned |
