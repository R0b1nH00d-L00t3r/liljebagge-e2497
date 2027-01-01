# Hardware notes

[← Back to README](../README.md)

Component inventory of the examined sample, compiled from the original photographs. Verification levels as defined in the [README](../README.md#verification-levels). Full-resolution photos are in [`images/original/`](../images/original/), annotated versions in [`images/annotated/`](../images/annotated/).

## Boards

| Board | Silkscreen | Location | Notes |
|---|---|---|---|
| Main PCB | `P-XTRV-A1` · `V2.0` | Housing, between battery compartment and front panel | Round board, components on both sides |
| Display PCB | `P-XTRV-A2` · `V2.0` | Inside the front panel | Rectangular board, heat-staked |

Further markings on the main PCB top side: `E324220 JS T-1`, UL recognition mark, `94V-0`, date field `2611` (**Visually confirmed**). `E324220` has the format of a UL file number of the PCB manufacturer and `94V-0` is the flammability rating of the laminate (**Hypothesis** based on common PCB marking practice). The display PCB carries a partly hidden marking block with `T=0.8` (probably board thickness, **Hypothesis**).

## Main PCB – top side

Photo: [04-main-pcb-top-soc-side.jpg](../images/original/04-main-pcb-top-soc-side.jpg) · annotated: [04-…-annotated.jpg](../images/annotated/04-main-pcb-top-soc-side-annotated.jpg)

| Designator | Marking / appearance | Interpretation | Status |
|---|---|---|---|
| U4 | QFN48, `MG24` `B010VI` `B02K1Q` `2612` | Silicon Labs EFR32MG24B010F1536IM48 | Datasheet verified |
| Y1 | Metal-lid crystal, `R39.0` / `E?B3` | Consistent with a 39 MHz crystal for the HFXO | Marking visually confirmed; frequency = Hypothesis |
| L2–L8, C20–C36, C11 | Small passives next to U4 | RF matching and decoupling | Hypothesis |
| C35, C42, L8, C37 | Larger passives near U4 | Supply filtering / DC-DC of the SoC | Hypothesis |
| CON1 | FFC connector, 6 contacts | Interconnect to display PCB | Visually confirmed |
| SW3 | Tactile switch, brass plunger, top edge | User button | Visually confirmed |
| SW2 | Tactile switch, brass plunger, bottom edge | User button | Visually confirmed |
| SW1 | Different switch body, actuated by a white plastic part of the housing | Mechanical detection (e.g. mounting or end position)? | Function = Hypothesis |
| C14, R18, R5, R13, C12, C18 | Passives at the switches | Debounce / pull-ups | Hypothesis |
| 4 plated slots | Large oval copper slots with solder | Through-board tabs, likely the battery contacts | Hypothesis |
| – | Small 2D code at the left board edge | Production marking | Redacted in all published images |

**Antenna:** no antenna structure has been identified with certainty in the available photographs.

## Main PCB – bottom side

Photo: [06-main-pcb-bottom-test-points.jpg](../images/original/06-main-pcb-bottom-test-points.jpg) · annotated: [06-…-annotated.jpg](../images/annotated/06-main-pcb-bottom-test-points-annotated.jpg)

| Designator | Marking / appearance | Interpretation | Status |
|---|---|---|---|
| L1 | Shielded power inductor, `2R2` | 2.2 µH by the usual inductance code | Marking visually confirmed; value = Hypothesis |
| U1 | 6-pin IC next to L1, `LP6261A FN1A3` | LP6261AB6F adjustable boost converter ([data sheet](https://atta.szlcsc.com/upload/public/pdf/source/20200421/C517067_A4DDA39A62F69CF991F41F2C82BEA114.pdf)) | Datasheet verified; [VOUT to 3.3 V measured](measurements.md#display-rail-and-test-pads) |
| U3 | 6-pin IC above L1, `TFDg44` | Unknown | Marking visually confirmed |
| U5 | 3-pin package at the board centre | Unknown (regulator, sensor or transistor) | Hypothesis |
| Q1, Q2 | 3-pin packages | Switching transistors | Hypothesis |
| Q6, Q8, Q9 | Three 3-pin packages in a row | Possibly part of the motor driver | Hypothesis |
| R1 | Resistor next to `BAT-` | Possibly current sense in the battery return path | Hypothesis |
| M1 | 2-pin connector, red and black wires to the drive unit | Valve motor connection | Hypothesis |
| White 2-pin part | Upper edge | LED; lights red when the board is powered without the display PCB ([measurement log](measurements.md#m3--dc-voltages-powered)) | LED observed; meaning of red unknown |
| BA+ / BA– | Spring battery contacts | Battery connection | Visually confirmed |
| Silkscreen circle | Large circle around the board centre | Keep-out or mechanical outline | Hypothesis |

Callout 19 in the annotated photo should read 6-pin, not 8-pin.

The IKEA product page lists a light guide and light shields among the housing materials, which is consistent with an indicator LED but does not prove it.

## Display PCB

Photos: [07-display-pcb.jpg](../images/original/07-display-pcb.jpg), [08-display-pcb-sm16020t-detail.jpg](../images/original/08-display-pcb-sm16020t-detail.jpg) · annotated: [07-…-annotated.jpg](../images/annotated/07-display-pcb-annotated.jpg)

| Designator | Marking / appearance | Interpretation | Status |
|---|---|---|---|
| U2 | TSSOP20, `SM16020T`, lot `AQCXRQAA06D`, manufacturer logo | Constant-current LED matrix driver, 8 segments × 8 digits, 2.7–5.5 V, "quasi-SPI (two-wire)" interface (manufacturer page) | Marking visually confirmed; function from manufacturer page |
| Q3 | 3-pin SMD package, `3407` | P-channel MOSFET switching the display supply? | Hypothesis |
| C8, C9 | Capacitors at U2 | Decoupling | Hypothesis |
| R4, R7 | Resistors at Q3 | Gate network | Hypothesis |
| R8, R11–R15, R30, R35 | Row of eight resistors | Segment or grid network | Hypothesis |
| R23–R26, C15, C25 | Passives at the bus pads | Pull-ups / filtering of SCL and SDA | Hypothesis |
| CON2 | FFC connector, 6 contacts | Interconnect to main PCB | Visually confirmed |
| Pads | `GND`, `3.3V`, `I2C_SCL`, `I2C_SDA`, one hidden pad | Test pads | Labels visually confirmed |
| – | 2D production code | Production marking | Redacted |

The LED segments themselves (on the front side of the display PCB) have not been photographed yet.

## Package marking of U4

Decoding according to the EFR32MG24 data sheet Rev. 1.2, section 8.3 and Figure 2.1:

```
MG24      family:   EFR32MG24
B010VI    B   Secure Vault High
          010 f1=0 base configuration, f2=1 10 dBm PA, f3=0 no HFCLKOUT
          V   flash 1536 kB
          I   temperature grade -40 to +125 °C
B02K1Q    trace code (first letter = device revision B)
2612      year 2026, work week 12
```

The data sheet lists `EFR32MG24B010F1536IM48` (QFN48) and `EFR32MG24B010F1536IM40` (QFN40) with these parameters. The package in the photograph has twelve leads per side, i.e. QFN48.

## Date codes

| Location | Code | Interpretation |
|---|---|---|
| U4 (SoC) | `2612` | 2026, week 12 – data sheet |
| Main PCB | `2611` | Probably 2026, week 11 – Hypothesis |
| Housing label | `2632 50050` | Probably 2026, week 32 and a supplier number – Hypothesis |

These codes are batch-level information, not individual device identifiers.
