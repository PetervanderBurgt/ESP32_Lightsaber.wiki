# Hilt: Electrical

Home · Building the Lightsaber

This page covers the electrical assembly of the hilt: inspecting the PCB, preparing and installing the electronic modules, wiring the external components and testing the complete electrical system.

The mechanical assembly of the hilt (enclosure, component mounting and positioning) is covered on the next page, Hilt: Mechanical.


## Overview

The hilt contains the main electronics that control the lightsaber.

The PCB connects the modules and distributes power and signals between them.

Most components are installed directly onto the PCB. The only additional wiring required is for the battery holder, speaker and two buttons.

The recommended approach is to assemble and test the power circuit first. Once the power supply has been verified, the remaining modules can be installed.

<!-- TODO: photo of completed hilt PCB -->

## Materials and tools

**Components**

| Component                  | Purpose                                  |
| -------------------------- | ---------------------------------------- |
| Main PCB                   | Connects all electronic components       |
| 18650 rechargeable battery | Power supply                             |
| 18650 battery holder       | Holds the battery                        |
| Battery charging module    | Charges the battery                      |
| Power switch               | Controls power to the boost converter    |
| 5V boost converter         | Supplies 5V to the electronics and blade |
| ESP32 development board    | Main controller                          |
| MPU6050 module             | Motion detection                         |
| DFPlayer Mini              | Sound playback                           |
| Speaker                    | Sound output                             |
| GX12 P3 male connector     | Connects the blade                       |
| Two push-button assemblies | User input                               |
| Electrical wire            | External connections                     |

**Tools**

- Soldering iron and electronics solder
- Wire stripper and side cutters
- Multimeter (strongly recommended)
- Tweezers and helping hands (optional)
- USB cable for programming and testing the ESP32
- Computer with the required firmware and software

## 1. Inspect the PCB

Before soldering any components, inspect the PCB carefully.

1. Check the PCB for visible damage, scratches or broken tracks.
2. Check that all solder pads and through-holes are clean.
3. Identify the positions of all electronic modules.
4. Identify the battery, charging module, switch and boost converter connections.
5. Check the orientation of all module footprints and connectors.
6. Compare the PCB with the wiring diagram to ensure everything matches.

The top and bottom of the PCB respectively:

![pcb-top](Media/Hilt/Electrical/pcb-top.jpeg) ![pcb-bottom](Media/Hilt/Electrical/pcb-bottom.jpeg)


The top and bottom of the PCB competed respectively:

![pcb-top-completed](Media/Hilt/Electrical/pcb-top-completed.jpeg) ![pcb-bottom-completed](Media/Hilt/Electrical/pcb-bottom-completed.jpeg)


**Important**

- Check the PCB revision before assembling it.
- Pay attention to the polarity markings.
- Do not connect the battery before completing the initial inspection.
- Check for solder bridges between adjacent pads.

## 2. Prepare the electronic modules

Most modules need headers soldered to their connection pads before they can be installed on the PCB.

Prepare the following modules:

- Battery charging module.
- 5V boost converter.
- Wemos D1 mini ESP32 development board.
- MPU6050 module.
- DFPlayer Mini.

1. Identify the correct header orientation.
   1. Please check this in the completed images above
2. Insert the headers into the module.
3. Make sure the headers are straight and properly aligned.
4. Solder the headers to the module.
6. Inspect the solder joints for bridges or incomplete connections.

**Important**

- Make sure the headers are installed on the correct side of each module.
- Verify that the pin arrangement matches the PCB footprint.
- Do not assume that modules with similar appearances have identical pinouts.

## 3. Assemble the power circuit

The power circuit consists of the battery holder, charging module, power switch and 5V boost converter.

The charging module connects directly to the 18650 battery. The battery also supplies the boost converter through the power switch.

The boost converter provides the regulated 5V supply used by the ESP32, DFPlayer Mini and blade LEDs.

![charger-switch-battery](Media/Hilt/Electrical/charger-switch-battery.jpeg)

### 3.1 Install the battery holder

1. Identify the positive (+) and negative (-) wires of the battery holder.
2. Make sure you cut the batteryholder wires short, but not too short as you want to have some room to move the batteryholder out of the way if you need to upload code to the esp32.
   1. cutting them to about 15mm and stripping about 3mm should be good.
3. Solder the wires to their designated PCB connections.
4. Inspect both solder joints.
5. Use a multimeter to verify the polarity.

![batteryholder](Media/Hilt/Electrical/batteryholder.jpeg)

### 3.2 Install the charging module

1. Take the prepared charging module.
2. Align its headers with the designated PCB connections.
3. Check the module orientation and pin labels.
4. Solder the module to the PCB.

The charging module is connected directly to the battery and is responsible for charging the 18650 cell.

Make sure the charging module is suitable for the selected 18650 battery and its protection requirements.

### 3.3 Install the power switch

1. Identify the designated switch connections on the PCB.
2. Install the switch according to the PCB design.
3. Verify that the switch controls the power connection between the battery and boost converter.

### 3.4 Install the 5V boost converter

1. Take the prepared boost converter.
2. Align its headers with the designated PCB connections.
3. Verify the input and output orientation, as well as the polarity.
   1. **Doing this wrong, could potentially damage the entire circuit, and desoldering something is not fun!**
4. Solder the module to the PCB.

The boost converter supplies the regulated 5V rail for the ESP32, DFPlayer Mini and blade connector.

![Boost-converter](Media/Hilt/Electrical/boost.jpeg)

**Do not solder any of the other components yet.**

## 4. Test the power circuit

Before installing the remaining electronics, verify that the power circuit works correctly.

**Before connecting the battery**

- [ ] Battery holder polarity verified.
- [ ] Charging module orientation verified.
- [ ] Boost converter orientation verified.
- [ ] Power switch installed correctly.
- [ ] Solder joints inspected.
- [ ] No unintended shorts between power and ground.

### 4.1 Test the charging module

1. Connect the appropriate USB power source to the charging module.
2. Check whether the charging indicator behaves as expected.
3. Verify that the module is suitable for charging the selected 18650 battery.
4. If possible, test the charging function using a compatible battery.
5. Disconnect the USB power source after testing.

### 4.2 Test the battery and power switch

1. Insert the 18650 battery into the holder, observing the correct polarity.
2. Measure the battery voltage with a multimeter.
3. Turn the power switch on.
4. Verify that the battery voltage reaches the boost converter input.
5. Turn the switch off and verify that the intended power path is disconnected.

### 4.3 Test the 5V boost converter

1. Turn the power switch on.
2. Measure the boost converter output voltage.
3. Verify that the output is approximately 5V.
4. Turn the power switch off.
5. Verify that the output is no longer powered.

If the converter has an adjustable output, configure and verify it before connecting any electronics.

**Power circuit checklist**

- [ ] Charging module tested.
- [ ] Battery voltage checked.
- [ ] Power switch tested.
- [ ] Boost converter input voltage checked.
- [ ] Boost converter output voltage checked.
- [ ] Stable 5V supply confirmed.

Only continue once the power circuit has passed these checks.


## 5. Connect the buttons

The two buttons use special connectors with six wires each.
We solder this first, because it will be covered by the ESP32.

1. Identify the two button connectors.
2. Check the wire arrangement against the button wiring diagram.
3. Identify the corresponding six PCB connections for each button.
4. Prepare the wires to the required length.
5. Strip the wire ends.
6. Solder the wires to the designated PCB connections.
   1. **Make sure to solder the button wires to the bottom of the PCB.**
7. Verify that both button connectors are wired correctly.
8. Inspect all solder joints.

| PCB connection | Button Connection | Wire Color in Images |
| -------------- | ----------------- | -------------------- |
| Button GND     | 1                 | Yellow               |
| Button SW      | 2                 | White                |
| LED Blue -     | 3                 | Blue                 |
| LED Green -    | 4                 | Green                |
| LED Red -      | 5                 | Red                  |
| LED 3V3 +      | 6                 | Black                |

![buttonwire1](Media/Hilt/Electrical/buttonwire1.jpeg)
![buttonwire2](Media/Hilt/Electrical/buttonwire2.jpeg)


## 6. Install the ESP32

The ESP32 is the main controller of the lightsaber.

1. Take the prepared ESP32 module.
2. Align its headers with the designated PCB connections.
3. Verify the orientation and pin labels.
4. Solder the module to the PCB.
5. Inspect all solder joints.

![ESP32](Media/Hilt/Electrical/ESP32.jpeg)


## 7. Install the MPU6050

The MPU6050 detects movement and orientation changes.

1. Take the prepared MPU6050 module.
2. Align its headers with the designated PCB connections.
3. Check the orientation and pin labels.
4. Solder the module to the PCB.
5. Inspect the solder joints.

![MPU](Media/Hilt/Electrical/MPU.jpeg)

## 8. Install the DFPlayer Mini

The DFPlayer Mini handles sound playback.

1. Take the prepared DFPlayer Mini.
2. Align its headers with the designated PCB connections.
3. Verify the orientation and pin labels.
4. Solder the module to the PCB.
5. Inspect the solder joints.

![dfplayer](Media/Hilt/Electrical/dfplayer.jpeg)


### Connect the speaker

The speaker is connected directly to the DFPlayer Mini.

1. Identify the speaker terminals.
2. Cut two wires to the required length.
   1. The wires should be about 50mm long.
   2. Strip approximately 3mm of insulation from each end.
3. Solder one wire to each speaker terminal.
4. Connect the other ends to the designated speaker connections on the PCB.
5. Inspect the solder joints.

![speaker](Media/Hilt/Electrical/speaker.jpeg)

## 9. Install the blade connector

The blade connects to the hilt through a 3-pin GX12 connector.

The hilt uses the male connector to connect to the female connector installed on the blade.

1. Identify the three connector terminals.
2. Check the connector orientation and pin numbering.
   1. **Check the photos below!**
   2. **Make sure that the notch points towards the bottom!**
3. Solder the connector to the designated PCB connections.
4. Inspect the solder joints.

The pinout must match the one used in Blade: Electrical.

| Blade connection | GX12 P3 connection |
| ---------------- | ------------------ |
| GND              | 1                  |
| +5V              | 2                  |
| Data             | 3                  |


![GX12-Top](Media/Hilt/Electrical/gx12-top.jpeg)
![GX12-Bottom](Media/Hilt/Electrical/gx12-bottom.jpeg)


**Important**

- Verify the connector pin numbering using the connector itself.
- Ensure that the data connection reaches the correct ESP32 output.
- Check for shorts between +5V and GND.


## 10. Final electrical inspection

Before connecting the blade and completing the hilt assembly, inspect the entire electrical system.

**Power**

- [ ] Battery holder connected correctly.
- [ ] Charging module installed correctly.
- [ ] Power switch operates correctly.
- [ ] Boost converter provides a stable 5V output.
- [ ] No exposed power wires.
- [ ] No short circuits between power and ground.

**Modules**

- [ ] ESP32 installed correctly.
- [ ] ESP32 boots successfully.
- [ ] MPU6050 detected over I2C.
- [ ] DFPlayer Mini communicates correctly.
- [ ] Speaker produces sound.
- [ ] Both buttons are detected correctly.

**Blade connection**

- [ ] GX12 connector installed correctly.
- [ ] Pinout matches the blade.
- [ ] Ground connection verified.
- [ ] 5V connection verified.
- [ ] Data connection verified.
- [ ] No short between +5V and GND.

## 11. Full system test

Once all components have passed their individual tests, perform a complete system test.

1. Disconnect USB programming power if it is no longer needed.
2. Insert the battery and turn on the hilt.
3. Verify that the ESP32 boots correctly.
4. Check that the MPU6050 provides movement data.
5. Test both buttons.
6. Test sound playback.
7. Connect the completed blade.
8. Test the blade illumination.
9. Test the blade on/off animation.
10. Test sound and movement effects together.
11. Check for unexpected resets, flickering or unstable behaviour.
12. Monitor the power supply and components for excessive heat.

**Important**

The boost converter and battery must be capable of supplying the combined load of the electronics and blade LEDs. Verify that the battery, converter, PCB tracks, connectors and wiring are rated for the maximum expected current.

Disconnect power immediately if you notice excessive heat, smoke or unusual behaviour.

## Troubleshooting

| Problem                           | Possible cause                                                |
| --------------------------------- | ------------------------------------------------------------- |
| Hilt does not turn on             | Battery disconnected, incorrect polarity or switch wiring     |
| Charging module does not work     | Incorrect wiring or incompatible battery                      |
| Boost converter has no output     | Incorrect input connection or faulty converter                |
| ESP32 does not boot               | Incorrect power supply, poor solder joint or firmware problem |
| ESP32 keeps restarting            | Unstable power supply or excessive current draw               |
| MPU6050 is not detected           | Incorrect module orientation or I2C connection                |
| DFPlayer Mini does not play sound | SD card issue, serial connection or power problem             |
| No speaker sound                  | Incorrect speaker wiring or faulty speaker                    |
| Buttons do not respond            | Incorrect six-wire connector wiring                           |
| Blade does not illuminate         | Incorrect GX12 pinout, power connection or data connection    |
| LEDs flicker                      | Unstable power supply or poor connections                     |
| Components become hot             | Incorrect wiring, overload or unsuitable voltage              |

See also the main Troubleshooting page.

## Safety

- Always disconnect the battery before soldering or modifying wiring.
- Use electronics-grade solder and work in a ventilated area.
- Never short-circuit an 18650 battery.
- Use a charging module specifically designed for the selected 18650 cell.
- Make sure the battery has appropriate protection against overcharge, over-discharge and overcurrent.
- Never exceed the voltage specifications of any component.
- Verify polarity before connecting power.
- Use appropriate wire thickness for the expected current.
- Do not leave a charging battery unattended.
- Never use damaged batteries or electronics.
- Disconnect power immediately if you notice excessive heat, smoke or unusual behaviour.

---

 Next: [Software: MPU6050 Calibration](Software-MPU-Calibration)