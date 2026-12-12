# Blade: Electrical

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

This page covers the electrical assembly of the blade: preparing and soldering the LED strips, wiring the blade connector, gluing the strips together and testing the result. The mechanical side (diffuser, foil, tube and stoppers) is on the next page, [Blade: Mechanical](Blade-Mechanical).

## Overview

The blade consists of two COB LED strips that are wired to a GX12-P3 connector. This connector plugs into the matching connector on the hilt (see [Hilt: Electrical](Hilt-Electrical)), which supplies power and the data signal from the ESP32.

> **Why 100 LEDs/m?** Strips with 160 LEDs/m were tried, but they drew too much power for this build. Use the 100 LEDs/m strips listed in the [Bill of Materials](Bill-of-Materials).

## Materials and tools

**Components**

| Component | Purpose |
| --------- | ------- |
| COB LED strip, 100 LEDs/m, 5 mm wide, 1 m (2x) | Blade illumination |
| GX12-P3 connector, female | Connects the blade to the hilt |
| Blade stopper bottom (3D printed) | Closes and secures the base of the blade |
| Electrical wire | Connects the strips to the connector |

For testing you also need either the finished hilt electronics with the firmware flashed (see [Software: ESP32](Software-ESP32)), or another 5V Led strip capable device.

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
5. The supported configuration is to have two LED strips connected in parallel, so the grounds are connected, 5v is connected and data in is connected.
6. Confirm that the strips are compatible with the controller, as described in [Software: Architecture](Software-Architecture).

> Never assume that pads in a similar position have the same function. Always check the markings on your own strips.

## 2. Solder the LED strips

1. Identify the matching solder pads on both strips.
   1. We will connect Ground to Ground, 5V to 5V, and data in to data in.
2. Cut the connecting wires to length and strip the ends.
   1. One strip will use wires of 2cm (ends stripped about 2mm each)
   2. The other strip will use wires of 1.5 cm (ends stripped about 2mm each)
   3. Use easy to identify wires, black or white for ground, orange or red for 5V and green for data.
3. Solder the wires to the strips. All the 2cm ones to one strip and the 1.5mm ones to the other strip.
   
![Wire-ledstrip-connection](Media/Blade/Electrical/Wire-ledstrip-connection.jpeg)


**Important**

- Do not cover LEDs with adhesive.
- Keep solder pads and contacts free from glue.
- Avoid pressing hard on the LEDs.
- Make sure the adhesive does not damage the strip insulation.
  
## 3. Prepare the blade connector

The GX12-P3 Female connector has three terminals. 
1. You will first need to unscrew the black plastic part from the metal housing.
2. Add the blade stopper bottom on the black plastic connector with the flush side to the plastic black connector, and the non-flush side to the terminal ends.

## 4. Solder the blade connector

1. Get the LED strips that you have soldered
2. Solder the connections according to your wiring diagram.
   1. Solder the wires of both LED strips to the female GX12-P3 connector like this:

| LED Strip Connection | GX12-P3 Connection |
|----------------------|---------------------|
| 5V                   | 2                   |
| GND                  | 1                   |
| Data In              | 3                   |

![GX12_3_Female_Connector](Media/Blade/Electrical/GX12_P3_Female_Connector.png)
![bottom-5v](Media/Blade/Electrical/bottom-5v.jpeg)
![bottom-data](Media/Blade/Electrical/bottom-data.jpeg)
![bottom-gnd](Media/Blade/Electrical/bottom-gnd.jpeg)

## 5. Glue the two LED strips together

Only do this after both strips have been wired and tested electrically, meaning that you have used a multimeter with continuity mode to check it.

1. Check the orientation of both strips.
2. Align them so that the LEDs do not line up and they are staggered.
3. Make sure the wires are not under tension.
4. Remove the adhesive protector and stick them together.
5. Press the strips together and keep them aligned while the adhesive cures.

## 6. Electrical test

**Before powering on**

- [ ] Strip polarity verified
- [ ] All solder joints inspected
- [ ] Connector pinout verified
- [ ] No short between +5V and GND
- [ ] Data connection verified
- [ ] Power supply voltage matches the strips (5 V)

**Power-on test**

- [ ] Connect through a current-limited supply, or through the hilt electronics or a test setup.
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
