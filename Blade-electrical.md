# Blade: Electrical

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

This page covers the electrical assembly of the blade: preparing and soldering the LED strips, wiring the blade connector, gluing the strips together and testing the result. The mechanical side (diffuser, foil, tube and stoppers) is on the next page, [Blade: Mechanical](Blade-Mechanical).

## Overview

The blade consists of two COB LED strips that are wired to a 3-pin GX12 connector. This connector plugs into the matching connector on the hilt (see [Hilt: Electrical](Hilt-Electrical)), which supplies power and the data signal from the ESP32.

<!-- TODO: add wiring diagram -->

> **Why 100 LEDs/m?** Strips with 160 LEDs/m were tried, but they drew too much power for this build. Use the 100 LEDs/m strips listed in the [Bill of Materials](Bill-of-Materials).

## Materials and tools

**Components**

| Component | Purpose |
| --------- | ------- |
| COB LED strip, 100 LEDs/m, 5 mm wide, 1 m (2x) | Blade illumination |
| GX12 P3 connector, female | Connects the blade to the hilt |
| Electrical wire | Connects the strips to the connector |
| Heat-shrink tubing | Insulates solder joints |
| Adhesive | Glues the two strips together |

For testing you also need either the finished hilt electronics with the firmware flashed (see [Software: ESP32](Software-ESP32)), or a current-limited 5 V bench supply.

**Tools**

- Soldering iron and electronics solder
- Wire stripper and side cutters
- Multimeter (strongly recommended for the continuity and short-circuit checks)
- Heat gun, tweezers, and helping hands or a PCB holder (optional)

## 1. Prepare the LED strips

1. Identify the type and model of both strips and check that they are identical.
2. Check that both strips are undamaged and that all LEDs are intact.
3. Identify the **+5V**, **GND** and **data** pads on each strip.
4. Identify the **data direction**. Addressable strips only work in one direction, usually marked with an arrow.
5. Decide the orientation of both strips and which end connects to the blade connector.
6. Confirm that the strips are compatible with the controller, as described in [Software: ESP32](Software-ESP32).

> Never assume that pads in a similar position have the same function. Always check the markings on your own strips.

## 2. Solder the LED strips

1. Identify the matching solder pads on both strips.
2. Cut the connecting wires to length and strip the ends.
3. Tin the pads and the wire ends.
4. Solder the connections according to your wiring diagram.
5. Check each joint for bridges between neighbouring pads and for loose wires.
6. Insulate exposed connections with heat-shrink tubing where possible.

<!-- TODO: describe how the two strips are connected to each other (power / data) and add photos -->

**Check before connecting anything**

- [ ] Continuity of every intended connection
- [ ] No short between +5V and GND
- [ ] Polarity is correct
- [ ] Data connection is on the correct pad and in the correct direction

## 3. Prepare the blade connector

The GX12 P3 connector has three terminals. Based on the power and data needs of the strips, these are normally **+5V**, **GND** and **data**, but verify this against the pinout of the connector on the hilt.

1. Obtain or draw the pinout of the connector.
2. Identify the +5V, GND and data terminals.
3. Check that the pinout matches the male connector on the hilt. A mismatch can damage the electronics.

> Do not rely on pin position or wire colour alone. Use a multimeter to confirm what each terminal is connected to.

## 4. Solder the blade connector

1. Cut the wires to length. Leave enough slack that the connection is not under tension once the blade is assembled.
2. Solder each wire to the correct terminal according to your verified wiring diagram.
3. Insulate the connections.
4. Inspect the joints.

**Check before connecting to the hilt**

- [ ] +5V and GND are on the correct terminals
- [ ] Data is on the correct terminal
- [ ] No short circuits between terminals
- [ ] Pinout matches the hilt connector

## 5. Glue the two LED strips together

Only do this after both strips have been wired and tested electrically (see the checks above).

1. Check the orientation of both strips.
2. Align them so that the LEDs line up.
3. Make sure the wires are not under tension.
4. Apply an adhesive that is compatible with the strip material.
5. Press the strips together and keep them aligned while the adhesive cures, following the adhesive's instructions.

**Important**

- Do not cover LEDs with adhesive.
- Keep solder pads and contacts free from glue.
- Avoid pressing hard on the LEDs.
- Make sure the adhesive does not damage the strip insulation.

<!-- TODO: adhesive that was used, photos -->

## 6. Electrical test

**Before powering on**

- [ ] Strip polarity verified
- [ ] All solder joints inspected
- [ ] Connector pinout verified
- [ ] No short between +5V and GND
- [ ] Data connection verified
- [ ] Power supply voltage matches the strips (5 V)

**Power-on test**

- [ ] Connect through a current-limited supply, or through the hilt electronics
- [ ] All LEDs light up
- [ ] Both strips work
- [ ] LED effects work (for example colours and the blade on/off animation)
- [ ] No excessive heat or abnormal current draw

Disconnect power immediately if you notice heat, smoke or unusual behaviour.

## Troubleshooting

| Problem | Possible cause |
| ------- | -------------- |
| LEDs do not turn on | Wrong polarity or no power |
| Only one strip works | Wiring error or damaged connection |
| LEDs flicker | Poor solder joint or unstable power |
| Wrong colours | Wrong data configuration or signal wiring |
| Effects do not work | Data connected in the wrong direction, or wrong configuration |
| Controller does not detect the LEDs | Data connection wrong or incompatible LED type |
| Excessive heat | Overload or incorrect power setup |

See also the main [Troubleshooting](Troubleshooting) page.

## Safety

- Use electronics-grade solder and work in a ventilated area.
- Use a heat-resistant work surface and do not touch the hot iron.
- Do not exceed the voltage specification of the strips.
- Make sure the power supply can handle the LED load.
- Disconnect power before changing any wiring.
- Never use damaged batteries or electronics.

---

Previous: [Hilt: Mechanical](Hilt-Mechanical) · Next: [Blade: Mechanical](Blade-Mechanical)
