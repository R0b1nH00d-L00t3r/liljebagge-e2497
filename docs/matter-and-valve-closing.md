# Matter interface and the valve-closing problem

[← Back to README](../README.md)

This page combines what a LILJEBAGGE in normal operation exposes over Matter with the current understanding of the "valve does not close" problem. It is based on a **second unit in daily use** (not the opened sample) read out through Home Assistant, and on public community findings. Personal data (room names, schedules, network names, addresses, fabric IDs, serial numbers) has been left out.

## 1. Second unit – identification (read via Home Assistant)

| Property | Value | Level |
|---|---|---|
| Vendor / model | IKEA of Sweden / LILJEBAGGE radiator thermostat | Read from device |
| Hardware version (Matter Basic Information) | `P2.3` | Read from device |
| Software version | `1.1.6` (no newer version offered) | Read from device |
| Thread role | Sleepy end device | Read from device |
| Battery | 2 × AA, reported voltage 3.118 V, 100 % | Read from device |

The opened sample carries `V2.0` boards; how the Matter hardware version `P2.3` relates to the PCB revision is still open.

## 2. Entities exposed by the Home Assistant Matter integration

| Function | Exposed as | Notes |
|---|---|---|
| Thermostat | climate: modes `off`, `heat`; presets `home`, `away`, `none`; 5–35 °C | `hvac_action` is mapped from `ThermostatRunningState` |
| Room temperature | sensor | Measured in the thermostat head |
| Temperature offset | number, −12.7 … +12.7 °C | See section 3 – reported to have no effect |
| Display unit | select (Celsius / Fahrenheit) | |
| Child lock | switch | |
| Identify | button | |
| Battery level, voltage, count, type, low-battery flag | sensors | |
| Battery time remaining | sensor | Always 0 |
| Firmware update | update entity | |
| Reboot count, uptime, Thread channel / network / role | diagnostic sensors | Disabled by default |

Not exposed: valve position (the thermostat cluster has no `PIHeatingDemand` attribute) and, in the current integration release, the vendor-specific valve-calibration cluster.

## 3. Known firmware behaviour (1.1.6)

| Observation | Source | Level |
|---|---|---|
| `hvac_action` stays `heating` whenever the mode is Heat, even with the room above the setpoint | Seen in the Home Assistant history of the second unit; reported by several users | Read from device / community |
| `ThermostatRunningState` is only written at start-up and on mode changes | Static analysis of the public 1.1.6 OTA image by a community member | Community, not reproduced here |
| `LocalTemperatureCalibration` is clamped to ±2.5 °C and stored, but not applied | Same static analysis; consistent with user reports | Community |
| Vendor cluster `0x117CFC01`: attribute 0 = calibration status (0 none/failed, 1 running, 2 calibrated), attribute 1 = last calibration error (E1 no end stop found, E2 stall / stroke too short), command 0x00 = trigger calibration | Same static analysis | Community |

Source: [Home Assistant core issue 196913](https://github.com/home-assistant/core/issues/196913) and the linked [test report](https://gist.github.com/MaxRink/3723a6af762038f9d293b038a1cd3f54).

## 4. The valve-closing problem

### Symptom

The radiator stays warm although the thermostat should be closed. A recalibration (or reinserting the batteries) helps, but after one or two closing cycles the problem can return, seemingly at random.

### Explanation from the firmware analysis (community, not yet verified in this project)

According to the static analysis in issue 196913, a close command drives the motor until it **stalls** – detected as "no Hall-sensor pulse for about one second". The firmware then sets its position counter to 0 (closed) **without checking how far the motor actually travelled**. Once the position reads 0, further close requests do nothing. If the motor stalls early – for example because the valve pin is stiff or the adapter sits badly – the valve stays partly open, and the device still believes it is closed. The calibration status keeps reading "calibrated", so nothing flags the error. Driving the setpoint to the maximum and back, or reinserting the batteries, forces a new attempt.

This matches the reported pattern (recalibration helps briefly, failures appear random) and points to a **mechanical trigger plus missing plausibility check in the firmware**.

### Observation on the second unit

In 14 days of Home Assistant history, the room temperature measured by the thermostat fell after most switch-off events. In one of thirteen events it **rose by about 1.3 K over three hours** after switching off – consistent with a valve that did not close. The head's own sensor is close to the radiator and the boiler schedule is unknown, so this is an indication, not proof.

### Field observation on the affected radiator

- The valve pin of the affected radiator moves freely by hand and springs back fully.
- Removing the batteries and recalibrating restores closing, but only for a short time; failures then reappear without an obvious pattern.

A free pin by hand does not prove that the motor reaches the seat: the spring force rises sharply just before the valve closes, which is where the drive has to push hardest.

**Hypothesis (not verified):** calibration is usually done with a cold radiator, while closing often happens with a warm valve. If heat makes the valve insert or seal stiffer, the motor stalls earlier than during calibration, and because the firmware does not check the travelled distance, the valve stays partly open. This would explain why recalibration helps for one or two cycles and failures then look random.

### Relation to the hardware

The firmware's stall detection relies on Hall-sensor pulses from the drive. On the main PCB, the motor connector M1 and the transistor group Q6/Q8/Q9 are the likely motor-drive section; the Hall-sensor connection has not been identified yet (pads `K1`/`K2` are candidates – **Hypothesis**). Measuring the motor current and Hall pulses during a close would show directly whether a stall happens before the end position. This is part of roadmap items 12 and 13.

### Practical mitigations (to be tested)

| Measure | Idea | Status |
|---|---|---|
| Check the valve pin | Remove the thermostat, press the valve pin by hand: it must move smoothly and spring back fully. A stiff pin is a common cause of early stalls. | Done on the affected radiator: pin moves freely – not the cause there |
| Swap heads between radiators | If the problem follows the head, the device is the cause; if it stays with the radiator, the valve is. One community report saw it stay with one radiator across two heads. | Not yet tested |
| Measure the close run | On the opened sample: motor current in series with M1 and Hall pulses during a close, to see whether the drive stops before the end position. | Planned |
| Check the adapter | Use the adapter that matches the valve body exactly and mount the head fully. | Not yet tested |
| Forced close retry | Briefly set the maximum setpoint and then switch off again, forcing a new close run. Works manually. An automation is possible but depends on the exact firmware behaviour and may misbehave after a firmware update, so it is not recommended here. | Manual use only |
| External control | Workarounds such as Better Thermostat with an external room sensor address the offset and running-state issues, not the stuck valve. | Community |
| Firmware fix | A plausibility check of the travelled distance on close would address the root cause. Only IKEA can ship this in the current firmware. | Open |
