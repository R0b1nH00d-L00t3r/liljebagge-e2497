# Research notes and verification log

[← Back to README](../README.md)

Status as of 13 December 2026.

## 1. Corrections to the initial notes

| Initial note | Corrected statement | Basis |
|---|---|---|
| SoC marking `B010V1` | `B010VI` – the last character is the temperature-grade letter `I` | Close-up photo; data sheet section 8.3 (line 2 = part option codes, last letter = temperature grade) |
| SoC marking `B02K1A` | `B02K1Q` | Close-up photo (`05-efr32mg24-package-marking.jpg`) |
| SM16020T as I²C display controller | Manufacturer describes a constant-current **LED** matrix driver with a "quasi-SPI (two-wire)" interface; the PCB silkscreen still labels the lines I2C | [Manufacturer product page](https://www.chinaasic.com/en/chipDetails/detail_570.html) |
| Display PCB pad `POW_EN` | Not visible in the available photo; one pad is hidden under the ribbon cable | `07-display-pcb.jpg` |
| Main PCB pad `GND` | Label partly legible (`GND` with an additional character) | `06-main-pcb-bottom-test-points.jpg` |
| (not in notes) | Additional pads: `VCC_MCU` (partly legible), one pad with illegible label | `06-main-pcb-bottom-test-points.jpg` |
| (not in notes) | Ribbon cable has 6 conductors | `08-display-pcb-sm16020t-detail.jpg` |

## 2. Verification log

| Statement | Level | Evidence |
|---|---|---|
| Model LILJEBAGGE, type E2497 | Visually confirmed | Type label, `02-battery-compartment.jpg`; DCL part number |
| Matter over Thread | Manufacturer statement | IKEA product page; DCL record |
| Matter VID 0x117C / PID 0x5000, device type 769 | Registry record | CSA DCL REST API |
| Housing opens without visible damage via two latches | Hands-on observation | Disassembly of the sample; one latch visible in `02-battery-compartment.jpg` |
| Front panel contains the display PCB, connected by ribbon cable | Visually confirmed | `03-front-panel-released.jpg`, `07-display-pcb.jpg` |
| Main PCB `P-XTRV-A1 V2.0` | Visually confirmed | `04-main-pcb-top-soc-side.jpg` |
| Display PCB `P-XTRV-A2 V2.0` | Visually confirmed | `07-display-pcb.jpg` |
| SoC marking `MG24 / B010VI / B02K1Q / 2612` | Visually confirmed | `05-efr32mg24-package-marking.jpg` |
| SoC = EFR32MG24B010F1536IM48 | Datasheet verified | Data sheet Rev. 1.2, Fig. 2.1, Table 2.1, section 8.3; QFN48 by lead count |
| Secure Vault High, 1536 kB flash, 256 kB RAM, 10 dBm | Datasheet verified | Data sheet Table 2.1 |
| PA01/PA02/PA03 = SWCLK/SWDIO/SWV, RESETn pin 13 | Datasheet verified | Data sheet Table 6.1, Table 6.5 |
| U2 marking `SM16020T` | Visually confirmed | `08-display-pcb-sm16020t-detail.jpg` |
| Test pad labels CLK, DIO, RST, TX, RX, I2C-SDA, I2C-SCL, BAT+, BAT-, Power_EN, K1, K2, RF | Visually confirmed | `06-main-pcb-bottom-test-points.jpg` |
| `GND` pad connected to battery minus | Measured | Continuity test, [measurement log](measurements.md) M1 |
| CLK, DIO, RST, VCC_MCU?, TX, RX not shorted to GND | Measured | Continuity test, [measurement log](measurements.md) M2 |
| Logic level 3.3 V on CLK/DIO/TX/RX; RST idles at 1.8 V; BAT+ and VCC_MCU? both 3.3 V | Measured | [Measurement log](measurements.md) M3 |
| White 2-pin part is an LED (lights red without display PCB) | Measured (observed) | [Measurement log](measurements.md) M3 |
| CLK/DIO/RST = SWD | Hypothesis | Labels + data sheet; continuity pad ↔ SoC pin not yet tested |
| TX/RX = UART | Hypothesis | [Receive-only check](debug-interface.md#receive-only-check): no terminal output |
| M1 = valve motor | Hypothesis | Two-wire cable into the drive unit |
| U1 = boost converter; VOUT on 3.3 V rail | Datasheet verified / Measured | [Hardware notes](hardware.md#main-pcb--bottom-side) · [Measurement log](measurements.md#display-rail-and-test-pads) |
| Debug lock enabled; Secure Boot unknown | Measured / Not yet tested | [USB SWD result](debug-interface.md#usb-swd-result) |
| Upstream OpenOCD master supports xG24 | Source verified | `tcl/target/silabs/xg24.cfg`, `series2.cfg` in openocd-org/openocd master |
| Latest OpenOCD release is 0.12.0 | Source verified | openocd-org/openocd tags |

## 3. Privacy review of the published photos

| Item found | Location | Action |
|---|---|---|
| Matter onboarding QR code (next to the Matter logo) | Battery compartment, `02-battery-compartment.jpg`, `03-front-panel-released.jpg` | Irreversibly overwritten with a solid fill in all versions |
| Production 2D code | Main PCB left edge, `04-main-pcb-top-soc-side.jpg` | Overwritten |
| Production 2D code | Display PCB, `07-display-pcb.jpg` | Overwritten |
| Batch codes (`2632 50050`, `2611`, `2612`, `AQCXRQAA06D`) | Several | Kept – batch-level, not device-unique |
| EXIF / GPS metadata | All source images | None present in the sources; all published files re-encoded without metadata |

## 4. External projects and discussions

| Link | Relevance |
|---|---|
| [Home Assistant core issue 196913](https://github.com/home-assistant/core/issues/196913) | LILJEBAGGE firmware 1.1.6 and Matter interoperability problems; community observations |
| [Gist: test report on ten units](https://gist.github.com/MaxRink/3723a6af762038f9d293b038a1cd3f54) | Behavioural tests of schedules, calibration and battery on firmware 1.1.6 |
| [smarthomeassistent.de article](https://www.smarthomeassistent.de/ikea-liljebagge-firmware-ventil-schliesst-nicht/) | German summary of the valve-closing problem |
| [IKEA TIMMERFLOTTE teardown](https://community.home-assistant.io/t/ikea-timmerflotte-teardown-matter-over-thread/1036715) | Another IKEA Matter-over-Thread device with an EFR32MG24 |
| [knieriem/openocd-efm32-series2](https://github.com/knieriem/openocd-efm32-series2) | Earlier out-of-tree OpenOCD Series 2 flash driver |
| [windowsair/wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap) | ESP32 CMSIS-DAP firmware |
| [espressif/esp-usb-bridge](https://github.com/espressif/esp-usb-bridge) | ESP32-S2/S3 USB CMSIS-DAP bridge |

No public teardown of the LILJEBAGGE, no dedicated reverse-engineering repository and no published debug-lock analysis were found during research. Reddit threads about the valve problem are referenced by the article above; they were not accessible for verification and are therefore not linked here.

## 5. Image processing

- Sources: eight photographs, 1080 × 1440 px, JPEG.
- `images/original/`: full resolution, redactions applied, re-encoded at quality 95 without metadata. No other pixel changes.
- `images/optimized/`: gentle crop, auto-levels (0.3 % clip), +5 % contrast, light unsharp mask, max. 1000 px wide.
- `images/annotated/`: markers drawn on the redacted full-resolution image, legend panel added below. Markers only point to features visible in the photograph.
- Orientation: all sources were already upright; no rotation applied.
