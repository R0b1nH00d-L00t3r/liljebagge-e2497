# Debug interfaces – SWD, UART and display bus

[← Back to README](../README.md)

> [!IMPORTANT]
> Nothing on this page has been carried out yet. It is the measurement and connection plan. All pad functions are hypotheses derived from silkscreen labels.

## 1. Measurement plan before any connection

Equipment: multimeter, logic analyser (≥ 8 channels, 24 MHz or better), fine probes or pogo pins, current-limited bench supply (optional).

| Step | Condition | Measurement | Expected (hypothesis) |
|---|---|---|---|
| M1 | Batteries removed | Continuity `GND` pad ↔ `BAT-` ↔ battery minus contact | Common ground |
| M2 | Batteries removed | Continuity `CLK` ↔ U4 pin 27 (PA01), `DIO` ↔ pin 28 (PA02), `RST` ↔ pin 13 | Direct connection or series resistor |
| M3 | Batteries removed | Continuity of each FFC conductor CON1 n ↔ CON2 n and to the display pads | Pin order of the cable |
| M4 | Batteries inserted | DC voltage of `VCC_MCU?`, `3.3V` (display), `BAT+` against `GND` | Battery voltage or regulated rail – main PCB done, see [measurements.md](measurements.md) |
| M5 | Batteries inserted | Idle level of `CLK`, `DIO`, `RST`, `TX`, `RX` | Done: CLK ≈ 0 V, DIO/TX/RX 3.3 V, RST 1.8 V |
| M6 | Batteries inserted | Logic analyser on `TX`, `RX` during power-up and button presses | Boot log or silence |
| M7 | Batteries inserted | Logic analyser on display `I2C_SCL` / `I2C_SDA` during display changes | Two-wire frames to the SM16020T |

Use the batteries (or a current-limited supply at 3.0 V) as the only power source. Do not power the board from a debug probe.

## 2. SWD

### Signal mapping (hypothesis)

| Pad | SWD signal | EFR32MG24 QFN48 pin (data sheet Rev. 1.2) |
|---|---|---|
| `CLK` | SWCLK | PA01, pin 27, alternate function `GPIO.SWCLK` |
| `DIO` | SWDIO | PA02, pin 28, alternate function `GPIO.SWDIO` |
| `RST` | nRESET | RESETn, pin 13, internally pulled up to DVDD – idles at 1.8 V on the sample, **do not drive with 3.3 V** |
| `GND` | GND | VSS, pin 0 (exposed pad) |
| `VCC_MCU?` | VTref | 3.3 V measured; connection to IOVDD (pin 42) not yet confirmed |
| – | SWO (optional) | PA03, pin 29, `GPIO.SWV` – no pad identified |

Diagrams: [swd-pinout.svg](../diagrams/swd-pinout.svg) · [jlink-connection.svg](../diagrams/jlink-connection.svg) · [esp32-cmsis-dap-openocd.svg](../diagrams/esp32-cmsis-dap-openocd.svg)

### Probe options

| Probe | Host software | Notes |
|---|---|---|
| SEGGER J-Link | Simplicity Commander, J-Link Commander | Simplicity Commander documents J-Link as its only debug adapter. Gives access to `security status` and `security readconfig`. |
| ESP32 with [wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap) | usbip + OpenOCD | ESP32: SWCLK GPIO14, SWDIO GPIO13, nRESET GPIO26. Wi-Fi/USBIP transport. MIT licence. |
| ESP32-S2 / ESP32-S3 with [esp-usb-bridge](https://github.com/espressif/esp-usb-bridge) | OpenOCD | USB CMSIS-DAP (bulk). SWD pins configurable via menuconfig. |
| Any CMSIS-DAP probe | OpenOCD (master) / pyOCD | DAP-level access works with OpenOCD 0.12.0; Series 2 flash support only in master. |

### Probe setup in use (verified without target)

The project's probe is a classic ESP32 (ESP32-D0WDQ6) running [wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap) v0.5.0, built with ESP-IDF v6.1 and the local Wi-Fi credentials. It connects to the host over Wi-Fi; the host uses the Windows build of [openocd-elaphurelink](https://github.com/windowsair/openocd-elaphurelink) v0.4.0 (OpenOCD `0.12.0+dev`), which talks to the probe directly and needs no usbip driver.

| Check | Result |
|---|---|
| Probe reachable as `dap.local`, port 3240 | Yes |
| OpenOCD connects to the probe (`interface/elaphurelink.cfg`) | Yes – "CMSIS-DAP: FW Version = 2.1.0", SWD and JTAG supported |
| `target/silabs/xg24.cfg` in this OpenOCD build | Present, identical to upstream master; `series2.cfg` differs only in `-chain-position` vs. `-tap` |
| Connection to the thermostat | **Not yet tested** |

Probe-side check (no target connected):

```
openocd -f interface/elaphurelink.cfg -c "transport select swd" -c "adapter speed 1000" \
        -c "init" -c "cmsis-dap info" -c "shutdown"
```

Notes: the prebuilt release firmware only joins the Wi-Fi networks `DAP` or `OTA` (password `12345678`); other networks require editing `main/wifi_configuration.h` and rebuilding. A firmware image built this way contains the Wi-Fi password in plain text – never publish it. The ESP32 has 3.3 V I/O; do not connect its 3V3 pin to the thermostat.

### OpenOCD status

- Latest release: **0.12.0** (2023). Its `efm32` flash driver covers Series 0/1 only.
- Upstream master: commit `5f1fef0055` (23 January 2026) "tcl/target: Add support for Silabs Series 2 products" adds `tcl/target/silabs/series2.cfg` and per-family files including `xg24.cfg`; follow-up commits added Series 2 flash identification and writing in `src/flash/nor/efm32.c`.
- `series2.cfg` defines the helper procedures `silabs_s2_dci_read_se_status` (read-only status query over the Debug Challenge Interface), `silabs_s2_dci_device_erase` (**destructive**) and `silabs_s2_dci_device_lock` (**irreversible**). When target examination fails, the config automatically runs the read-only status query.

### First session – read-only

Simplicity Commander with J-Link (read-only commands per the Simplicity Commander documentation):

```
commander device info
commander security status
commander security readconfig
```

OpenOCD with the ESP32 probe (illustrative, untested on this device; with a USB CMSIS-DAP probe use `interface/cmsis-dap.cfg` instead):

```
openocd -f interface/elaphurelink.cfg -c "transport select swd" -f target/silabs/xg24.cfg \
        -c "adapter speed 500" -c "init" -c "dap info" \
        -c "silabs_s2_dci_read_se_status" -c "shutdown"
```

What to record: DP IDCODE, whether the AHB-AP (AP 0) responds, the Secure Engine status (debug lock, device erase enabled, secure debug enabled, secure boot enabled, tamper state), and the SE firmware version.

### Lock states on Series 2 (from Silicon Labs "Series 2 and Series 3 Secure Debug")

| State | Debug port | Device erase | What that means here |
|---|---|---|---|
| Unlocked | Open | – | Firmware can be read out. |
| Standard debug lock | Closed | Enabled | Erase Device would reopen debug, **but wipes main flash and RAM**. |
| Secure debug lock | Closed | Disabled, secure debug enabled | Temporary unlock only with a token signed by the owner's command key (IKEA). |
| Permanent debug lock | Closed | Disabled, secure debug disabled | Terminal state; no debug access possible. |

### Forbidden in this project's investigation phase

| Command / action | Why |
|---|---|
| `commander device masserase`, `commander security erasedevice`, `commander device unlock`, J-Link "unlock / mass erase" prompts, OpenOCD `silabs_s2_dci_device_erase` | Erase main flash: destroys firmware, Matter DAC/PAI/CD, NVM3 commissioning data and calibration – not restorable. |
| `commander security disabledeviceerase` | Irreversible. |
| `commander security writeconfig`, `writekey`, `transitiontodevelopment` | Write one-time-programmable settings. |
| `commander device lock`, OpenOCD `silabs_s2_dci_device_lock` | Locks debug access. |
| Any flash write | Overwrites unique data. |

Per Silicon Labs, Erase Device does not erase the USERDATA page or the provisioned Secure Engine (OTP) settings. On Silicon Labs Matter devices the attestation data (CD, PAI, DAC) is stored at the start of the last main-flash page (`0x0817E000` on a 1536 kB EFR32MG24) and the commissioning data in NVM3, both of which are erased. See [Matter Provisioning](https://docs.silabs.com/matter/2.8.1/matter-provisioning/matter-provisioning). Whether IKEA uses this default layout is **unknown**.

## 3. UART

| Pad | Assumed direction | Status |
|---|---|---|
| `TX` | SoC → adapter | Hypothesis |
| `RX` | Adapter → SoC | Hypothesis |

Plan: (1) measure idle level (M5); (2) capture with a logic analyser at 1–4 MS/s during reset and button presses; (3) derive the baud rate from the shortest bit time; (4) only then attach a USB-UART adapter at the measured logic level – adapter TX to pad `RX`, adapter RX to pad `TX`, GND common, no supply connection. Do not send data to the device before the passive capture is understood.

Possible findings: an application log or command line (the Matter SDK provides an optional shell; whether it is enabled in production firmware is unknown), a Gecko Bootloader UART XMODEM interface (only if configured), or nothing.

## 4. Display bus (`I2C_SCL` / `I2C_SDA`)

- Main PCB pads: `I2C-SDA`, `I2C-SCL`. Display PCB pads: `I2C_SDA`, `I2C_SCL`.
- The SM16020T manufacturer page describes a "quasi-SPI (two-wire)" interface with 10 kHz–20 MHz baud rate. The manufacturer's manual is linked on that page (`Manual Download`) and has not yet been reviewed for this project.
- Capture plan: logic analyser on both lines, trigger on the first falling edge of SDA while SCL is high, step through all display states (set temperature, frost mode, pairing indication). Decode first as I²C; if acknowledgements do not match, decode as a raw two-wire stream.
- Goal: command set, brightness setting, segment map – needed for any alternative firmware.
