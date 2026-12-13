# IKEA LILJEBAGGE E2497 – Hardware Teardown and Reverse Engineering

**English** | [Deutsch](README.de.md)

![Status](https://img.shields.io/badge/status-early%20hardware%20research-lightgrey)
![SoC](https://img.shields.io/badge/SoC-EFR32MG24-0969da)
![Protocol](https://img.shields.io/badge/protocol-Matter%20over%20Thread-555555)
![SWD access](https://img.shields.io/badge/SWD%20access-not%20yet%20tested-9a6700)
![Firmware dump](https://img.shields.io/badge/firmware%20dump-none-9a6700)
![Docs licence](https://img.shields.io/badge/docs-CC%20BY%204.0-555555)
![Code licence](https://img.shields.io/badge/code-MIT-555555)

Hardware teardown, debug interfaces and reverse engineering of the IKEA LILJEBAGGE E2497 Matter over Thread radiator thermostat.

This is an independent research project. It is not affiliated with, endorsed by or connected to IKEA or Silicon Labs.

> [!WARNING]
> Opening the device, attaching debug hardware or changing firmware can permanently damage the thermostat and erase device-specific data. A faulty radiator thermostat can cause overheating, frost or water damage. Read the [disclaimer](#disclaimer) before you follow any step in this repository.

> [!NOTE]
> **Current state (13 December 2026):** The device has been opened non-destructively and both circuit boards have been photographed and documented. Continuity and voltage measurements on the test pads have been made ([measurement log](docs/measurements.md)): the logic level is 3.3 V. An ESP32 SWD probe has been set up but not yet connected. **No SWD or UART connection to the thermostat, no firmware dump and no alternative firmware has been attempted yet.** Signal functions are still derived from silkscreen labels and data sheets.

## Verification levels

Every technical statement in this repository carries one of these labels:

| Label | Meaning |
|---|---|
| **Visually confirmed** | Directly visible in the original photographs of the examined sample (marking, label, component, connector). |
| **Datasheet verified** | Derived from a visible marking and confirmed against an official manufacturer document. |
| **Hypothesis** | Plausible interpretation (for example from a silkscreen label), not yet verified. |
| **Measured** | Confirmed by an electrical measurement on the examined sample; instrument and conditions in the [measurement log](docs/measurements.md). |
| **Not yet tested** | Requires an electrical measurement or a connection that has not been carried out. |

## Contents

1. [Project overview and motivation](#1-project-overview-and-motivation)
2. [Technical characteristics of the thermostat](#2-technical-characteristics-of-the-thermostat)
3. [Non-destructive disassembly](#3-non-destructive-disassembly)
4. [Internal hardware architecture](#4-internal-hardware-architecture)
5. [Main PCB analysis](#5-main-pcb-analysis)
6. [Silicon Labs EFR32MG24 microcontroller](#6-silicon-labs-efr32mg24-microcontroller)
7. [Display PCB and display controller](#7-display-pcb-and-display-controller)
8. [Identified test points](#8-identified-test-points)
9. [SWD debug interface](#9-swd-debug-interface)
10. [UART interface](#10-uart-interface)
11. [I²C communication](#11-ic-communication)
12. [Feasibility of alternative firmware](#12-feasibility-of-alternative-firmware)
13. [Planned investigations](#13-planned-investigations)
14. [Open technical questions](#14-open-technical-questions)
15. [Community contributions](#15-community-contributions)
16. [Sources and technical references](#16-sources-and-technical-references)
- [Disclaimer](#disclaimer)
- [Licence](#licence)
- [Repository layout](#repository-layout)

Detailed notes: [hardware](docs/hardware.md) · [teardown](docs/teardown.md) · [debug interfaces](docs/debug-interface.md) · [firmware analysis](docs/firmware-analysis.md) · [measurement log](docs/measurements.md) · [Matter interface and valve closing](docs/matter-and-valve-closing.md) · [research notes and verification log](docs/research-notes.md)

---

## 1. Project overview and motivation

The LILJEBAGGE (type E2497) is a battery-powered smart radiator thermostat sold by IKEA. It uses Matter over Thread and can be operated directly on the device or through a Matter controller. Since the release of firmware 1.1.6, users have reported valve calibration and closing problems in public discussions (see [Home Assistant issue 196913](https://github.com/home-assistant/core/issues/196913)). Background, the current explanation and possible mitigations: [docs/matter-and-valve-closing.md](docs/matter-and-valve-closing.md).

This repository has three goals:

- document the hardware of the thermostat precisely and reproducibly, using original photographs;
- identify and safely characterise the debug interfaces (SWD, UART, I²C);
- assess whether alternative or improved firmware is technically feasible, without destroying device-specific data.

The project is written for developers, hardware hackers and Home Assistant users who want to understand the device or build on this work.

## 2. Technical characteristics of the thermostat

| Property | Value | Source / status |
|---|---|---|
| Product | IKEA LILJEBAGGE radiator thermostat, smart | IKEA product page |
| Type designation | E2497 | Type label in battery compartment – **Visually confirmed**; also CSA DCL part number |
| IKEA article number (DE) | 806.220.62 | IKEA product page |
| Connectivity | Matter over Thread; Thread border router required for app control | IKEA product page |
| Matter vendor / product ID | VID 0x117C (4476, IKEA of Sweden AB) / PID 0x5000 (20480) | CSA Distributed Compliance Ledger |
| Matter device type | 769 (0x0301, Thermostat) | CSA DCL model record |
| Firmware versions listed in DCL | 1.1.0 and 1.1.6 (1.1.6 with public OTA image) | CSA DCL |
| Supply | 2 × AA, "Input: 2x1.2/1.5V AA" | Type label – **Visually confirmed** |
| Dimensions | Ø 50 mm, length 83 mm | IKEA product page |
| Radio SoC | Silicon Labs EFR32MG24B010F1536IM48 | Package marking – **Datasheet verified** |
| Main PCB | `P-XTRV-A1` `V2.0` | Silkscreen – **Visually confirmed** |
| Display PCB | `P-XTRV-A2` `V2.0` | Silkscreen – **Visually confirmed** |
| Display driver | `SM16020T` (U2), LED matrix driver per manufacturer page | Marking – **Visually confirmed**; function from manufacturer page |
| Date codes on sample | SoC `2612`, main PCB `2611`, housing label `2632` | **Visually confirmed**; interpretation as YYWW = hypothesis except SoC (datasheet) |

The photographs show one sample. Other production batches or hardware revisions may differ.

## 3. Non-destructive disassembly

The housing could be opened without visible damage. The front panel (display and buttons) is held by two movable latch elements at the front end of the battery compartment; these were observed to move when the front buttons are operated. Pressing them inward releases the front panel, which can then be pulled out carefully. The full guide with notes on reassembly is in [docs/teardown.md](docs/teardown.md).

**Tools:** plastic opening tool or spudger, small Phillips screwdriver, ESD mat. No heat or adhesive removal is required.

| Step | Action |
|---|---|
| 1 | Remove the thermostat from the radiator. Remove the battery cover and both AA cells. |
| 2 | Locate the latch element at the front end of the battery compartment (Fig. 2b). |
| 3 | Press the latch elements inward and pull the round front panel forward evenly, a few millimetres at first. |
| 4 | Stop as soon as the gap opens: the display PCB inside the front panel is connected to the main PCB by a 6-conductor flat ribbon cable (Fig. 3). |
| 5 | Release the ribbon cable connector carefully before separating the front panel completely. |
| 6 | The main PCB is now visible (Fig. 5). Remove the visible screw and lift the board carefully. A two-wire cable (red/black) leads from connector M1 into the drive unit (Fig. 6) – do not pull on it. |

<table>
<tr>
<td width="50%"><a href="images/original/01-front-panel-assembled.jpg"><img src="images/optimized/01-front-panel-assembled.jpg" alt="Assembled thermostat, front panel with plus and minus markings"></a></td>
<td width="50%"><a href="images/original/02-battery-compartment.jpg"><img src="images/optimized/02-battery-compartment.jpg" alt="Open battery compartment with type label"></a></td>
</tr>
<tr>
<td><em>Fig. 1 – Assembled device, front panel with "+" and "–" markings.</em></td>
<td><em>Fig. 2a – Battery compartment with type label (LILJEBAGGE, TYPE: E2497). Matter QR code redacted.</em></td>
</tr>
<tr>
<td><a href="images/annotated/02-battery-compartment-latch-annotated.jpg"><img src="images/optimized/02-battery-compartment-latch-annotated.jpg" alt="Annotated latch element in the battery compartment"></a></td>
<td><a href="images/original/03-front-panel-released.jpg"><img src="images/optimized/03-front-panel-released.jpg" alt="Front panel partly released, ribbon cable visible in the gap"></a></td>
</tr>
<tr>
<td><em>Fig. 2b – Annotated: pivoting latch element (1). The second latch is not unambiguously identifiable in this photo.</em></td>
<td><em>Fig. 3 – Front panel partly released; ribbon cable and connector visible in the gap.</em></td>
</tr>
</table>

Click any image to open the full-resolution version.

## 4. Internal hardware architecture

The electronics consist of two boards: the main PCB `P-XTRV-A1 V2.0` in the housing (radio SoC, buttons, power and motor circuitry, test pads) and the display PCB `P-XTRV-A2 V2.0` in the front panel (display driver). Both are connected by a 6-conductor flat flexible cable between CON1 and CON2 (**Visually confirmed**).

<p align="center"><a href="diagrams/hardware-architecture.svg"><img src="diagrams/hardware-architecture.svg" alt="Hardware architecture block diagram" width="900"></a></p>

<p align="center"><a href="diagrams/board-interconnect.svg"><img src="diagrams/board-interconnect.svg" alt="Main PCB to display PCB interconnect" width="900"></a></p>

Block placement is schematic. Dashed connections are assumptions; no traces have been followed and no continuity has been measured.

## 5. Main PCB analysis

### Top side (SoC side)

<table>
<tr>
<td width="50%"><a href="images/original/04-main-pcb-top-soc-side.jpg"><img src="images/optimized/04-main-pcb-top-soc-side.jpg" alt="Main PCB top side"></a></td>
<td width="50%"><a href="images/annotated/04-main-pcb-top-soc-side-annotated.jpg"><img src="images/optimized/04-main-pcb-top-soc-side-annotated.jpg" alt="Main PCB top side, annotated"></a></td>
</tr>
<tr>
<td><em>Fig. 5a – Main PCB P-XTRV-A1 V2.0, top side, installed in the housing.</em></td>
<td><em>Fig. 5b – Annotated components. A production 2D code at the board edge was redacted.</em></td>
</tr>
</table>

| Ref. | Observation | Status |
|---|---|---|
| U4 | QFN48 SoC, marking `MG24 / B010VI / B02K1Q / 2612` | Visually confirmed; decoded – Datasheet verified |
| Y1 | Crystal, marking `R39.0` (consistent with a 39 MHz HFXO crystal) | Marking visually confirmed; frequency = hypothesis |
| L2–L8, C20–C36 | Passive network next to the SoC, probably RF matching and supply decoupling | Hypothesis |
| CON1 | 6-pin FFC connector to the display PCB | Visually confirmed |
| SW2, SW3 | Tactile switches with brass plunger | Visually confirmed |
| SW1 | Switch of a different type, actuated by a plastic part of the housing | Visually confirmed; function unknown |
| 4 plated slots | Soldered tabs, probably battery contacts passing through | Hypothesis |
| Markings | `E324220 JS T-1`, UL mark, `94V-0`, `2611` | Visually confirmed |

### Bottom side (battery / test-point side)

<table>
<tr>
<td width="50%"><a href="images/original/06-main-pcb-bottom-test-points.jpg"><img src="images/optimized/06-main-pcb-bottom-test-points.jpg" alt="Main PCB bottom side with test pads"></a></td>
<td width="50%"><a href="images/annotated/06-main-pcb-bottom-test-points-annotated.jpg"><img src="images/optimized/06-main-pcb-bottom-test-points-annotated.jpg" alt="Main PCB bottom side, annotated test pads"></a></td>
</tr>
<tr>
<td><em>Fig. 6a – Main PCB bottom side with battery contacts, test pads and the two-wire cable to connector M1.</em></td>
<td><em>Fig. 6b – Annotated test pads (1–16) and components (17–22). Functions are hypotheses.</em></td>
</tr>
</table>

| Ref. | Observation | Status |
|---|---|---|
| M1 | 2-pin connector with red/black wires into the drive unit; probably the valve motor | Connector visually confirmed; motor = hypothesis |
| L1 | Power inductor, marking `2R2` | Visually confirmed |
| U1 | 8-pin IC next to L1; together with L1 probably a DC-DC (boost) converter | Hypothesis |
| U5, Q1, Q2, Q6, Q8, Q9 | Small 3-pin devices; Q6/Q8/Q9 in a group, possibly a motor driver stage | Hypothesis |
| White 2-pin part (22) | Top edge of the rear side; lights red when the board is powered without the display PCB – an LED | LED **Measured** (observed lit); meaning of the red state unknown |
| BA+ / BA– | Battery spring contacts | Visually confirmed |
| Circular outline | Silkscreen circle in the board centre; purpose unknown | Visually confirmed |
| Test pads | GND, VCC_MCU (partly legible), RST, RF, CLK, DIO, TX, RX, I2C-SDA, I2C-SCL, BAT+, BAT–, Power_EN, K1, K2, one illegible label | See [section 8](#8-identified-test-points) |

No temperature sensor IC has been identified in the photographs so far (see [open questions](#14-open-technical-questions)).

## 6. Silicon Labs EFR32MG24 microcontroller

<table>
<tr>
<td width="50%"><a href="images/original/05-efr32mg24-package-marking.jpg"><img src="images/optimized/05-efr32mg24-package-marking.jpg" alt="EFR32MG24 package marking close-up"></a></td>
<td width="50%"><a href="images/annotated/05-efr32mg24-package-marking-annotated.jpg"><img src="images/optimized/05-efr32mg24-package-marking-annotated.jpg" alt="EFR32MG24 package marking decoded"></a></td>
</tr>
<tr>
<td><em>Fig. 7a – U4 package marking, full resolution available.</em></td>
<td><em>Fig. 7b – Marking decoded with the EFR32MG24 data sheet.</em></td>
</tr>
</table>

The package marking was decoded with the EFR32MG24 data sheet (Rev. 1.2, section 8.3 "QFN48 Package Marking" and Figure 2.1 "Ordering Code Key"):

| Line | Marking | Meaning (data sheet) |
|---|---|---|
| 1 | `MG24` | Product family EFR32MG24 |
| 2 | `B010VI` | `B` = Secure Vault High · `010` = feature code (base configuration, 10 dBm PA, no HFCLKOUT) · `V` = 1536 kB flash · `I` = –40 to +125 °C |
| 3 | `B02K1Q` | Trace / manufacturing code; the first letter is the device revision (B) |
| 4 | `2612` | Assembly year and work week: 2026, week 12 |

**Result: EFR32MG24B010F1536IM48** – **Datasheet verified** from the marking; the electronic identification (device info over SWD) is **not yet tested**.

> Correction to the initial notes: line 2 reads `B010VI`, not `B010V1` – the last character is the temperature-grade letter `I`. Line 3 reads `B02K1Q` in the close-up photo, not `B02K1A`.

| Parameter (data sheet, ordering table) | Value |
|---|---|
| Core | Arm Cortex-M33 with DSP and FPU, up to 78 MHz |
| Flash / RAM | 1536 kB / 256 kB |
| Max. TX power | 10 dBm (feature code `x1x`) |
| Security | Secure Vault High |
| Package | QFN48, 6 × 6 mm, 32 GPIO |
| Supply range | 1.71 V to 3.8 V single supply |
| Protocols | Matter, OpenThread, Zigbee, Bluetooth LE, proprietary 2.4 GHz |
| Debug pins | PA01 = SWCLK (pin 27), PA02 = SWDIO (pin 28), PA03 = SWV (pin 29), RESETn = pin 13 |

**Security implications.** Secure Vault High provides secure boot with Root of Trust and Secure Loader (RTSL), secure debug lock/unlock, secure key storage and anti-tamper. These are *capabilities*. Which ones IKEA has enabled (debug lock, secure boot, permanent lock) is **unknown** and is the first thing to determine – read-only. See [section 9](#9-swd-debug-interface) and [docs/firmware-analysis.md](docs/firmware-analysis.md).

## 7. Display PCB and display controller

<table>
<tr>
<td width="50%"><a href="images/annotated/07-display-pcb-annotated.jpg"><img src="images/optimized/07-display-pcb-annotated.jpg" alt="Display PCB annotated"></a></td>
<td width="50%"><a href="images/original/08-display-pcb-sm16020t-detail.jpg"><img src="images/optimized/08-display-pcb-sm16020t-detail.jpg" alt="SM16020T display controller close-up"></a></td>
</tr>
<tr>
<td><em>Fig. 8a – Display PCB P-XTRV-A2 V2.0 in the front panel, annotated. A production 2D code was redacted. <a href="images/original/07-display-pcb.jpg">Unannotated original</a>.</em></td>
<td><em>Fig. 8b – U2 SM16020T, CON2 and the labelled I2C_SCL / I2C_SDA pads.</em></td>
</tr>
</table>

| Ref. | Observation | Status |
|---|---|---|
| U2 | 20-pin TSSOP, marking `SM16020T` / `AQCXRQAA06D` | Visually confirmed |
| U2 function | Constant-current LED matrix driver (8 segments × 8 digits), 2.7–5.5 V, "quasi-SPI (two-wire)" interface | Manufacturer product page; data sheet not yet reviewed |
| Q3 | 3-pin device marked `3407`; possibly a P-channel MOSFET switching the display supply | Marking visually confirmed; function = hypothesis |
| CON2 | 6-pin FFC connector, 6-conductor cable | Visually confirmed |
| Pads | `GND`, `3.3V`, `I2C_SCL`, `I2C_SDA`, one pad whose label is hidden by the ribbon cable | Visually confirmed |
| R8–R35 | Row of eight resistors next to U2 | Visually confirmed |
| Mounting | Board held by heat-staked plastic posts | Visually confirmed |

> Correction to the initial notes: the SM16020T is described by its manufacturer as an **LED** matrix driver with a two-wire "quasi-SPI" interface, not as an I²C LCD controller. The board silkscreen nevertheless labels the lines `I2C_SCL` / `I2C_SDA`. A `POW_EN` label could not be found on the display PCB in the available photo; the pad under the ribbon cable may carry it (**Hypothesis**).

## 8. Identified test points

All labels below are **Visually confirmed** from the photographs. Function assignments are a **Hypothesis** unless marked **Measured**. Numbers refer to Fig. 6b and Fig. 8a.

### Main PCB `P-XTRV-A1 V2.0`, bottom side

| # | Label | Presumed function | Notes |
|---|---|---|---|
| 1 | `CLK` | SWD clock (SWCLK, PA01) | Idle ≈ 0 V (measured). Group of four pads at the board edge with DIO, TX, RX |
| 2 | `DIO` | SWD data (SWDIO, PA02) | Idle 3.3 V (measured) |
| 3 | `RST` | SoC reset (RESETn) | Idle **1.8 V** (measured) – do not drive with 3.3 V. Separate pad near the top edge |
| 4 | `GND` | Ground – **Measured**: continuity to battery minus (BA–) | Label partly legible |
| 5 | `VCC_MCU` (?) | SoC supply, VTref candidate | 3.3 V (measured, equal to BAT+ in this measurement). Label partly legible |
| 6 | `TX` | UART transmit (from SoC) | Idle 3.3 V (measured); direction not verified |
| 7 | `RX` | UART receive (to SoC) | Idle 3.3 V (measured); direction not verified |
| 8 | `I2C-SDA` | Bus data, probably to the display PCB | |
| 9 | `I2C-SCL` | Bus clock, probably to the display PCB | |
| 10 | `BAT+` | Battery positive | 3.3 V with the cells used (measured) |
| 11 | `BAT-` | Battery negative | |
| 12 | `Power_EN` | Power enable (display or peripheral supply?) | |
| 13 | `K2` | Unknown – possibly a button or motor sense line | |
| 14 | `K1` | Unknown – possibly a button or motor sense line | |
| 15 | illegible | Unknown | Next to the white 2-pin part |
| 16 | `RF` | RF test point | **Not a debug pad. Do not connect.** |

**Measured (unpowered):** `CLK`, `DIO`, `RST`, `VCC_MCU?`, `TX` and `RX` show no continuity to `GND`. This rules out a hard short to ground but does not identify the signals. **Measured (powered, display not connected):** idle levels as listed above. See the [measurement log](docs/measurements.md).

### Display PCB `P-XTRV-A2 V2.0`

| # | Label | Presumed function |
|---|---|---|
| 4 | `GND` | Ground |
| 5 | `3.3V` | Display supply (nominal 3.3 V – not measured) |
| 6 | hidden | Unknown; label covered by the ribbon cable |
| 7 | `I2C_SCL` | Clock line of the SM16020T interface |
| 8 | `I2C_SDA` | Data line of the SM16020T interface |

## 9. SWD debug interface

The pads `CLK`, `DIO`, `RST` and `GND` match the SWD signal set of the EFR32MG24. The mapping to SoC pins is shown below; it is based on labels and the data sheet only.

<p align="center"><a href="diagrams/swd-pinout.svg"><img src="diagrams/swd-pinout.svg" alt="Assumed SWD pad mapping" width="900"></a></p>

**Status:** pads **Visually confirmed**; SoC pin functions **Datasheet verified**; pad-to-pin connection **Hypothesis**; debug access **Not yet tested**.

### Planned connection with a J-Link

<p align="center"><a href="diagrams/jlink-connection.svg"><img src="diagrams/jlink-connection.svg" alt="Planned J-Link wiring" width="900"></a></p>

### Alternative: ESP32 as CMSIS-DAP probe with OpenOCD

<p align="center"><a href="diagrams/esp32-cmsis-dap-openocd.svg"><img src="diagrams/esp32-cmsis-dap-openocd.svg" alt="ESP32 CMSIS-DAP and OpenOCD wiring" width="900"></a></p>

**Probe status:** an ESP32 has been flashed with this firmware and OpenOCD (elaphureLink build v0.4.0, which includes `target/silabs/xg24.cfg`) connects to it over Wi-Fi without a usbip driver. The connection to the thermostat is **not yet tested**. Details: [docs/debug-interface.md](docs/debug-interface.md#probe-setup-in-use-verified-without-target).

OpenOCD 0.12.0 (the latest release) does not support Series 2 flash. Upstream OpenOCD master gained Silicon Labs Series 2 support in January/February 2026, including `tcl/target/silabs/xg24.cfg`; a build from master is required. Simplicity Commander, the vendor tool for security status and OTP read-out, works with J-Link probes only.

### Safe procedure

1. Measure first (batteries inserted, nothing connected): voltage of `VCC_MCU?`, `CLK`, `DIO`, `RST`, `TX`, `RX` against `GND`. On the examined sample: 3.3 V logic, `RST` at 1.8 V ([measurement log](docs/measurements.md)).
2. Connect GND first, then SWCLK and SWDIO. Leave `RST` unconnected at first – it idles at 1.8 V and must not be driven with 3.3 V. Never connect a supply output of the probe.
3. Read only: identify the debug port, read device information and Secure Engine status (`commander device info`, `commander security status`, or OpenOCD `dap info` and `silabs_s2_dci_read_se_status`).
4. Document the result before doing anything else.

> [!CAUTION]
> **Do not run a mass erase / device erase / unlock.** On a debug-locked Series 2 device, "erase device" wipes the entire main flash and RAM before reopening the debug port. On Silicon Labs Matter devices the main flash holds the device attestation data (DAC, PAI, certification declaration), the commissioning data in NVM3 (including the setup payload and SPAKE2+ parameters), and calibration data. These are unique to each device and **cannot be restored** – the thermostat would lose its Matter identity permanently. Tools such as J-Link may *offer* a mass erase automatically when they find a locked device: decline. Commands such as `disabledeviceerase`, `writeconfig`, `writekey` or `silabs_s2_dci_device_lock` are irreversible.

Details: [docs/debug-interface.md](docs/debug-interface.md).

## 10. UART interface

Two pads labelled `TX` and `RX` sit next to the SWD pads (**Visually confirmed**). On the EFR32MG24, USART/EUSART signals can be routed to almost any GPIO, so the pins cannot be inferred from the data sheet; the function is a **Hypothesis**.

Planned, passive first: measure the idle level of `TX`, then record it with a logic analyser during power-up and button presses, determine the baud rate, and only then connect a 3.3 V-tolerant USB-UART adapter (TX/RX crossed, GND common, no supply). Whether production firmware prints a boot log, offers a CLI, or whether the Gecko Bootloader has a UART interface enabled is **Not yet tested**.

## 11. I²C communication

The main PCB carries `I2C-SDA` and `I2C-SCL`, the display PCB `I2C_SDA` and `I2C_SCL` (**Visually confirmed**). The likely bus is SoC ↔ display driver over the ribbon cable (**Hypothesis**). The manufacturer of the SM16020T describes its interface as "quasi-SPI (two-wire)", so the protocol may resemble I²C (start/stop, clock and data) without being I²C-compliant (addressing, ACK).

Planned: passive capture with a logic analyser at the display pads during display changes, decoding with a generic two-wire / I²C decoder, mapping of commands to segments, and checking whether other devices share the bus.

## 12. Feasibility of alternative firmware

Feasibility depends on findings that are still open:

| Prerequisite | Status |
|---|---|
| SWD reachable on the identified pads | Not yet tested |
| Debug lock state (open / standard lock / secure lock / permanent lock) | Not yet tested |
| Secure boot (RTSL) enabled and with which key | Not yet tested |
| Original firmware readable and backed up | Not yet tested |
| Motor control, end-stop / current sensing and valve calibration understood | Not yet tested |
| Display protocol understood | Not yet tested |

Technical options once the hardware is understood (all **Hypothesis**):

- **Matter over Thread** on the Silicon Labs Simplicity SDK, or **Zephyr** (which supports the EFR32xG24). A replacement firmware cannot legitimately use IKEA's device attestation credentials; commissioning would need development / test attestation, which not every Matter controller accepts.
- **Zigbee** (supported by the EFR32MG24), for example for use with Zigbee2MQTT or ZHA.
- **OpenThread**-based custom firmware with a Home Assistant integration.

Constraints: if secure boot is enabled with IKEA's key, unsigned firmware will not start, and an "erase device" does not remove the OTP secure-boot configuration. Valve control and thermal behaviour must be validated off the radiator first.

## 13. Planned investigations

| # | Investigation | Status |
|---|---|---|
| 1 | Electrical verification of the SWD test pads (continuity pad ↔ SoC pin) | In progress – GND confirmed, no shorts to GND |
| 2 | Measurement of the actual logic voltage (VCC_MCU, IOVDD, 3.3V pad) | Done for the main PCB: 3.3 V logic, RST 1.8 V; display `3.3V` pad not yet measured |
| 3 | Analysis of UART boot output | Planned |
| 4 | ESP32 as CMSIS-DAP debugger | Probe set up and verified without target |
| 5 | Connection with OpenOCD (master build, `target/silabs/xg24.cfg`) | Planned |
| 6 | Identification of the debug-port state (DAP IDCODE, AP access) | Planned |
| 7 | Investigation of the secure-boot configuration (read-only) | Planned |
| 8 | Investigation of the debug-lock state (read-only) | Planned |
| 9 | Backup of the original firmware, if technically possible | Planned |
| 10 | Analysis of the bootloader | Planned |
| 11 | Analysis of the I²C / two-wire display communication | Planned |
| 12 | Analysis of the motor control | Planned |
| 13 | Analysis of the valve calibration | Started – [Matter view and valve-closing analysis](docs/matter-and-valve-closing.md) |
| 14 | Investigation of the temperature control | Planned |
| 15 | Feasibility study for alternative firmware | Planned |
| 16 | Integration of additional functions for Home Assistant | Planned |

> [!CAUTION]
> A mass erase may delete individual Matter certificates, calibration data and other information that cannot be restored. Steps 6–9 are strictly read-only.

## 14. Open technical questions

- Is SWD open, standard-locked, secure-locked or permanently locked on retail units?
- Is secure boot enabled? Is the application image signed, and is the Gecko Bootloader configured to require signed / encrypted GBL images?
- Is the OTA image (`.ota` / GBL) encrypted?
- Where is the room temperature measured – SoC-internal sensor, an external sensor not yet found, or an NTC?
- What do `K1`, `K2` and `Power_EN` do? What is the illegible pad next to the white 2-pin part?
- How is the valve end position detected (motor current, switch SW1, encoder)?
- What is the pin order of the 6-conductor ribbon cable, and which pad is hidden under it on the display PCB?
- Is the display bus genuine I²C or the SM16020T "quasi-SPI" protocol?
- Which hardware version does the sample report over Matter (Basic Information cluster)? How does it relate to the `V2.0` boards?
- What supplies the `3.3V` rail – the converter around L1/U1?

## 15. Community contributions

Contributions are welcome – especially measurements, photographs of other samples or hardware revisions, logic-analyser captures and references. Please follow [CONTRIBUTING.md](CONTRIBUTING.md): state the verification level of every claim, remove EXIF data and redact QR codes, setup codes and serial numbers before uploading photos, and never publish device credentials or certificates.

## 16. Sources and technical references

**Silicon Labs – EFR32MG24 and Series 2 security**
- [EFR32MG24 Wireless SoC Family Data Sheet](https://www.silabs.com/documents/public/data-sheets/efr32mg24-datasheet.pdf) (Rev. 1.2, October 2024) – ordering code key, QFN48 pinout, alternate functions, package marking
- [EFR32xG24 Wireless SoC Reference Manual](https://www.silabs.com/documents/public/reference-manuals/efr32xg24-rm.pdf)
- [Secure Vault overview](https://www.silabs.com/security/secure-vault)
- [AN1190: Series 2 Secure Debug](https://www.silabs.com/documents/public/application-notes/an1190-efr32-secure-debug.pdf) · current online version: [Series 2 and Series 3 Secure Debug](https://docs.silabs.com/zigbee/9.1.1/series2-secure-debug)
- [AN1218: Series 2 Secure Boot with RTSL](https://www.silabs.com/documents/public/application-notes/an1218-secure-boot-with-rtsl.pdf) · [online version](https://docs.silabs.com/btmesh/9.1.0/series2-secure-boot-with-rtsl)
- [Programming Series 2 devices over DCI and SWD](https://docs.silabs.com/zigbee/9.1.1/efr32-dci-swd-programming) (replaces AN1303)
- [UG489: Gecko Bootloader User's Guide for GSDK 4.0 and Higher](https://www.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf)
- [UG162: Simplicity Commander Reference Guide](https://www.silabs.com/documents/public/user-guides/ug162-simplicity-commander-reference-guide.pdf) · [Simplicity Commander online documentation](https://docs.silabs.com/simplicity-commander/latest) · [security commands](https://docs.silabs.com/simplicity-commander/1.25.0/simplicity-commander-commands/security-commands)
- [Matter Provisioning – storage of attestation and commissioning data](https://docs.silabs.com/matter/2.8.1/matter-provisioning/matter-provisioning)

**Debug tools**
- [SEGGER J-Link interface description (20-pin pinout)](https://www.segger.com/products/debug-probes/j-link/technology/interface-description/)
- [SEGGER knowledge base: Silicon Labs EFR32xG24](https://kb.segger.com/Silicon_Labs_EFR32xG24) · [EFx32 Series 2](https://kb.segger.com/Silicon_Labs_EFx32_Series_2)
- [OpenOCD flash driver documentation (efm32)](https://openocd.org/doc/html/Flash-Commands.html) · [OpenOCD source, `tcl/target/silabs/`](https://github.com/openocd-org/openocd/tree/master/tcl/target/silabs)
- [knieriem/openocd-efm32-series2](https://github.com/knieriem/openocd-efm32-series2) – earlier, separate Series 2 flash driver
- [windowsair/wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap) – CMSIS-DAP firmware for ESP8266/ESP32/ESP32-C3/ESP32-S3
- [espressif/esp-usb-bridge](https://github.com/espressif/esp-usb-bridge) – CMSIS-DAP SWD bridge for ESP32-S2/ESP32-S3

**Device, firmware distribution and community**
- [IKEA product page LILJEBAGGE (DE)](https://www.ikea.com/de/de/p/liljebagge-thermostat-fuer-heizkoerper-weiss-smart-80622062/)
- [CSA DCL: IKEA vendor record](https://on.dcl.csa-iot.org/dcl/vendorinfo/vendors/4476) · [LILJEBAGGE model record](https://on.dcl.csa-iot.org/dcl/model/models/4476/20480) · [software versions](https://on.dcl.csa-iot.org/dcl/model/versions/4476/20480)
- [SM16020T manufacturer product page](https://www.chinaasic.com/en/chipDetails/detail_570.html)
- [Home Assistant core issue 196913: LILJEBAGGE firmware and Matter interoperability issues](https://github.com/home-assistant/core/issues/196913)
- [Test report on ten LILJEBAGGE units, firmware 1.1.6 (GitHub Gist)](https://gist.github.com/MaxRink/3723a6af762038f9d293b038a1cd3f54)
- [smarthomeassistent.de: LILJEBAGGE valve does not close (German)](https://www.smarthomeassistent.de/ikea-liljebagge-firmware-ventil-schliesst-nicht/)
- [IKEA TIMMERFLOTTE teardown (Home Assistant Community)](https://community.home-assistant.io/t/ikea-timmerflotte-teardown-matter-over-thread/1036715) – related IKEA Matter device, also EFR32MG24

A verification log listing which source confirms which statement is in [docs/research-notes.md](docs/research-notes.md).

## Disclaimer

This repository documents independent research for educational and interoperability purposes. **Use of any information in it is entirely at your own risk.**

- Opening the device, connecting measurement or debug equipment, or modifying or replacing firmware can permanently damage the thermostat, make it unusable, and irreversibly erase device-specific data such as Matter certificates and calibration values. It will usually affect warranty and guarantee claims.
- A thermostat that is opened, modified or running experimental firmware may fail to control the valve correctly. This can lead to overheating, frost damage, water damage, increased energy costs or other damage to property. Do not leave modified devices unattended on a radiator.
- All content is provided "as is", without warranty of any kind as to accuracy, completeness or fitness for a particular purpose. Information marked as hypothesis or not yet tested may be wrong.
- To the extent permitted by applicable law, the authors and contributors accept no liability for any direct or indirect damage, data loss or consequential loss arising from the use of this information. Mandatory statutory liability – in particular for intent, gross negligence and injury to life, body or health – remains unaffected.
- A modified device may no longer comply with the manufacturer's declaration of conformity or with radio regulations. You are responsible for complying with applicable law.
- IKEA, LILJEBAGGE, Silicon Labs, EFR32, Matter, Thread, J-Link and other names are trademarks of their respective owners. They are used here only to identify the hardware and tools.

The full bilingual text is in [DISCLAIMER.md](DISCLAIMER.md).

## Licence

| Content | Licence |
|---|---|
| Documentation, photographs (`images/`) and diagrams (`diagrams/`) | [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-docs) |
| Source code (scripts, tools, firmware), if added | [MIT](LICENSE) |

Suggested attribution: *"IKEA LILJEBAGGE E2497 – Hardware Teardown and Reverse Engineering", R0b1nH00d-L00t3r, https://github.com/R0b1nH00d-L00t3r/liljebagge-e2497, CC BY 4.0.*

The licences do not grant rights to third-party trademarks or logos (for example IKEA or Silicon Labs) that are visible in the photographs or named in the text.

## Repository layout

```
liljebagge-e2497/
├── README.md / README.de.md     Main documentation (EN / DE)
├── DISCLAIMER.md                Liability disclaimer (EN / DE)
├── LICENSE                      MIT licence for code
├── LICENSE-docs                 CC BY 4.0 for documentation, images, diagrams
├── CONTRIBUTING.md              How to contribute, photo and data rules
├── CHANGELOG.md
├── docs/                        Detailed technical notes
├── images/
│   ├── original/                Full resolution, metadata removed, codes redacted
│   ├── optimized/               Cropped and tuned versions shown in the READMEs
│   └── annotated/               Full-resolution annotated versions
└── diagrams/                    SVG diagrams
```

