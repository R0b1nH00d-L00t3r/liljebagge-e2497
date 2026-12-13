# Teardown guide

[← Back to README](../README.md) · [Deutsch: README.de.md, Abschnitt 3](../README.de.md#3-zerstörungsfreie-demontage)

This guide describes how the examined sample was opened without visible damage. Read the [disclaimer](../DISCLAIMER.md) first.

## Tools and preparation

| Item | Purpose |
|---|---|
| Plastic opening tool / spudger | Pressing the latch elements and easing the front panel out without scratching |
| Small Phillips screwdriver | Main PCB screw |
| ESD mat and wrist strap | Protecting the exposed electronics |
| Camera | Recording cable routing and part orientation before each step |

No heat gun, no blade and no adhesive removal are needed.

## Step 1 – Remove the device and the batteries

Take the thermostat off the radiator valve. Remove the battery cover and both AA cells. The type label in the battery compartment identifies the device: `LILJEBAGGE`, `TYPE: E2497`, `Input: 2x1.2/1.5V AA` (**Visually confirmed**).

<a href="../images/original/01-front-panel-assembled.jpg"><img src="../images/optimized/01-front-panel-assembled.jpg" width="420" alt="Assembled device"></a>
<a href="../images/original/02-battery-compartment.jpg"><img src="../images/optimized/02-battery-compartment.jpg" width="420" alt="Battery compartment"></a>

*Fig. 1 – Assembled device. Fig. 2a – Battery compartment; the device-specific Matter QR code has been redacted.*

> Before you photograph your own unit: the QR code next to the Matter logo in the battery compartment is very likely the device's individual Matter onboarding code. Anyone who has it may be able to commission the device. Redact it in every published picture.

## Step 2 – Locate the latch elements

At the front end of the battery compartment there is a pivoting latch element with a round hub and an arm (Fig. 2b, marker 1). In the examined sample, the latch elements moved when the front buttons were operated. According to the observation during disassembly there are two such latches; only one is unambiguously identifiable in the available photograph.

<a href="../images/annotated/02-battery-compartment-latch-annotated.jpg"><img src="../images/optimized/02-battery-compartment-latch-annotated.jpg" width="560" alt="Annotated latch"></a>

*Fig. 2b – Latch element (1), adjacent slot with tab (2), redacted Matter QR code (3), type label (4).*

**Status:** latch element **Visually confirmed**; the number of latches and their exact geometry come from the hands-on observation and are not fully documented photographically.

## Step 3 – Release the front panel

Press the latch elements inward with the plastic tool and at the same time pull the round front panel forward. Work evenly around the circumference. Move only a few millimetres at first.

## Step 4 – Mind the ribbon cable

As soon as a gap opens, the flat ribbon cable between the display PCB (in the front panel) and the main PCB becomes visible (Fig. 3). The cable has six conductors (**Visually confirmed** at CON2).

<a href="../images/original/03-front-panel-released.jpg"><img src="../images/optimized/03-front-panel-released.jpg" width="420" alt="Front panel partly released"></a>

*Fig. 3 – Front panel partly released, cable and connector visible in the gap.*

## Step 5 – Disconnect the ribbon cable

Open the locking flap of the FFC connector carefully and pull the cable straight out before separating the front panel completely. Note the cable orientation (the blue stiffener in Fig. 8a) for reassembly.

## Step 6 – Main PCB

The main PCB `P-XTRV-A1 V2.0` is now visible in the housing (Fig. 5a). Remove the visible screw and lift the board carefully. On the rear side, a two-wire cable (red/black) leads from connector M1 into the drive unit (Fig. 6a). Do not pull on it; if necessary, unplug the connector.

<a href="../images/original/04-main-pcb-top-soc-side.jpg"><img src="../images/optimized/04-main-pcb-top-soc-side.jpg" width="420" alt="Main PCB top side in housing"></a>
<a href="../images/original/06-main-pcb-bottom-test-points.jpg"><img src="../images/optimized/06-main-pcb-bottom-test-points.jpg" width="420" alt="Main PCB rear side"></a>

*Fig. 5a – Main PCB top side in the housing. Fig. 6a – Rear side with test pads and the M1 cable.*

## Display PCB

The display PCB `P-XTRV-A2 V2.0` stays in the front panel. It is held by heat-staked plastic posts (**Visually confirmed**). Removing it would require cutting or melting these posts and is not necessary for the documented analysis.

<a href="../images/original/07-display-pcb.jpg"><img src="../images/optimized/07-display-pcb.jpg" width="420" alt="Display PCB in front panel"></a>

## Reassembly

Reverse order: reconnect M1 if unplugged, seat the main PCB and fit the screw, insert the ribbon cable fully and close the connector flap, align the front panel and press it in until both latches engage. Insert the batteries and check the display. Reassembly of the examined sample has not been documented step by step yet.

## Not yet documented

- Opening of the drive unit (motor, gearbox, valve spindle).
- Exact geometry of all clips and of the second latch.
- Torque/size of the main PCB screw.
