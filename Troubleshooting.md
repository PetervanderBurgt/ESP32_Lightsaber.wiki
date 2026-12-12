# Troubleshooting

This page describes common problems you may encounter when building and using the ESP32 Lightsaber, together with possible causes and solutions.

## No sound

If the lightsaber works but produces no sound, check the DFPlayer Mini, SD card and speaker connections.

**Possible causes and solutions:**

- **DFPlayer Mini clone:** Use an original DFPlayer Mini. Some clones are incompatible with the library or behave unreliably.
- **SD card format:** Format the SD card as FAT32. Avoid exFAT or NTFS.
- **SD card capacity:** Use a compatible micro SD card, preferably 32 GB or smaller.
- **Sound files:** Make sure the required sound files are present on the SD card and follow the expected directory and filename structure.
- **Speaker wiring:** Check the speaker connections and make sure the speaker is connected to the DFPlayer Mini's speaker outputs.
- **UART wiring:** Check the TX and RX connections between the ESP32 and DFPlayer Mini. TX and RX must be crossed:
  - ESP32 TX → DFPlayer RX
  - ESP32 RX → DFPlayer TX
- **Power supply:** Make sure the DFPlayer Mini receives a stable supply voltage.
- **Volume:** Check that the configured volume is not set to zero.

**Using the custom PCB:** If you are using the custom PCB, the DFPlayer, speaker and ESP32 connections are already routed correctly. Assuming the PCB is assembled correctly, there should be no need to change the wiring. Check the solder joints and module orientation instead.

## LEDs do not light or flicker

LED problems are often caused by insufficient power, incorrect connections or an unreliable data signal.

**Possible causes and solutions:**

- **Power supply:** Check that the LED strip receives the required 5 V supply.
- **Power consumption:** Make sure the boost converter can supply enough current for the complete LED strip. The project uses COB LEDs with 100 LEDs per metre. The 160 LEDs per metre version draws too much power.
- **Voltage drop:** Check the voltage at the LED strip itself. Thin or long power wires can cause significant voltage drops.
- **Common ground:** Make sure the ESP32 and LED power supply share a common ground.
- **Data connection:** Check the LED data connection and verify that it is connected to the correct ESP32 GPIO.
- **Data direction:** Make sure the data signal enters the correct end of the LED strip.
- **Brightness:** Reduce the maximum LED brightness if the power supply cannot provide sufficient current.
- **Power supply stability:** Check for voltage drops when the LEDs switch on or change brightness.

**Using the custom PCB:** The LED data connections and power connections are already routed on the PCB. If the PCB is assembled correctly, the hardware wiring should be correct. Check the LED strip connections, solder joints and power supply before changing any wiring.

## MPU6050 not detected or unstable

The MPU6050 is used to detect movement and control motion-related sound effects.

**Possible causes and solutions:**

- **Wiring:** Check the SDA and SCL connections between the MPU6050 and ESP32.
- **Power:** Verify that the MPU6050 module receives the correct supply voltage.
- **I2C connections:** Check that SDA and SCL are not swapped and that the connections are secure.
- **Startup behaviour:** Check the Serial Monitor for initialization errors.
- **Interrupt connection:** Check the MPU6050 interrupt connection.
- **Electrical noise:** Keep sensor wiring away from high-current LED and power-supply wiring where possible.
- **Mechanical mounting:** Make sure the sensor is mounted securely inside the hilt.

**Using the custom PCB:** The MPU6050 connections are already routed on the PCB. If the PCB is assembled correctly, the hardware wiring should be correct. Check the module orientation, solder joints and power supply before investigating the software.

## Settings page not loading

The settings page is stored in the ESP32's LittleFS filesystem. Uploading the firmware alone is not sufficient.

**Possible causes and solutions:**

- **LittleFS not uploaded:** Upload the web interface files using the LittleFS upload tool in Arduino IDE 2.x.
- **Incorrect folder:** Make sure the web interface files are located in the sketch's `data` folder.
- **Wrong board or port:** Verify that the correct ESP32 board and serial port are selected before uploading LittleFS.
- **Filesystem upload failed:** Check the upload output for errors and repeat the upload if necessary.
- **ESP32 not connected:** Make sure the ESP32 has started correctly and that the firmware is running.
- **Wi-Fi connection:** Check that the device's Wi-Fi connection and network configuration are correct.

**Note:** This is a software/filesystem issue and is not related to the PCB wiring.

## Unexpected behaviour at startup

Unexpected behaviour immediately after switching on the lightsaber is often related to the power supply, initialization sequence or connected hardware.

**Possible causes and solutions:**

- **Battery voltage:** Make sure the 18650 battery is sufficiently charged and can supply the required current.
- **Voltage drops:** The boost converter must provide a stable 5 V supply when the LEDs and audio hardware are active.
- **Power connections:** Check the battery polarity, switch wiring and all power connections.
- **Loose connections:** Inspect the PCB and connectors for loose wires or poor solder joints.
- **Initialization:** Check the Serial Monitor for errors during ESP32 startup, DFPlayer initialization and MPU6050 initialization.
- **SD card:** A missing, incorrectly formatted or incompatible SD card can cause audio initialization problems.
- **Button state:** Check that the buttons are not permanently pressed because of incorrect wiring or a short circuit.
- **Firmware:** Make sure the correct firmware has been uploaded.

**Using the custom PCB:** If you are using the custom PCB, the component connections and GPIO routing should already be correct. Assuming the PCB is assembled correctly, focus on checking the solder joints, component orientation, battery voltage and power supply rather than changing the wiring.
