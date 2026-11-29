# Software: MPU6050 Calibration

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

The MPU6050 motion sensor measures acceleration and rotation. Every individual sensor has small errors (offsets), so the firmware contains correction values for the accelerometer and gyroscope. This page explains how to measure the offsets of **your** sensor and put them in the firmware.

## Why calibrate

- The offsets in `pinConfig.h` were measured on the author's sensor. Your sensor will have different values.
- The firmware already filters out constant components: gravity is removed from the swing detection, and the clash detection uses the sensor's built-in high-pass filter. A saber with a default offset therefore often works, but calibrating your own sensor gives the most consistent swing and clash behaviour.
- The precompiled firmware from the Releases page contains the author's offsets. To use your own values you must build the firmware from source ([Option A](Software-ESP32#option-a-build-from-source-with-arduino-ide)).

## What you need

- The MPU6050 connected to the ESP32, either in the hilt or on a breadboard (see [Hilt: Electrical](Hilt-Electrical)). The firmware uses the default I2C pins of the ESP32 core (normally GPIO21 for SDA and GPIO22 for SCL).
- The Arduino IDE with the libraries from [Software: ESP32](Software-ESP32), including **MPU6050 (Electronic Cats)**.
- A USB cable.
- A flat, level and stable surface.

## 1. Open the calibration example

1. Open the Arduino IDE.
2. Go to **File → Examples → MPU6050 → IMU_Zero**.
3. Select your board and port, then upload the example to the ESP32.

<!-- CHECK: confirm the example name and menu path in the Electronic Cats MPU6050 library 1.4.3. -->

## 2. Position the sensor

1. Place the sensor **flat and level**, with the chip facing up, on a stable surface.
2. Do not touch it, and keep it away from vibrations. Do not let the speaker play, and do not tap the table.
3. Make sure the wires are not pulling on the sensor.
4. Let the sensor run for a few minutes first. The offsets drift slightly with temperature, so calibrating at a stable temperature gives better results.

## 3. Run the calibration

1. Open the **Serial Monitor** and set the baud rate to the one the example uses (normally `115200`).
2. The example starts measuring and keeps refining the offsets. This can take a minute or more.
3. Wait until it finishes. At the end it prints six numbers: the offsets for **X accelerometer, Y accelerometer, Z accelerometer, X gyroscope, Y gyroscope and Z gyroscope**, in that order.
4. Write the six values down.

> Do not move the sensor until the example reports that it is done. Run it again if you bumped the table.

## 4. Enter the values in the firmware

Open `pinConfig.h` in the `ESP32_Lightsaber_tasks` folder and replace the six values:

```cpp
#define X_ACCEL_OFFSET -6794
#define Y_ACCEL_OFFSET -1362
#define Z_ACCEL_OFFSET 410
#define X_GYRO_OFFSET 218
#define Y_GYRO_OFFSET -22
#define Z_GYRO_OFFSET 54
```

The numbers above are the author's values and are only an example. Use your own.

## 5. Upload the lightsaber firmware

Upload the main sketch again, as described in [Software: ESP32, upload the code](Software-ESP32#a4-upload-the-code). You do not need to upload the web page again.

## 6. Check the result

1. Open the Serial Monitor. At start-up you should see `MPU6050 connection successful`.
2. Switch the saber on and let it lie still on a table. It should stay in the hum state without random swing or clash sounds.
3. Swing the saber and tap it against something. You should hear the swing and clash sounds.

If you want to see the raw values, use the **MPU6050_raw** example from the same menu. With the sensor lying flat, the X and Y acceleration should be close to 0, and Z close to 16384 (1 g, with the default sensor range). The gyroscope values should be close to 0.

## Fine-tuning the response

Calibration fixes the sensor. How easily effects trigger is set separately.

| Setting | Where | Effect |
| ------- | ----- | ------ |
| Swing sensitivity | Config menu or web page | The **threshold** for a swing. A higher value needs a harder swing |
| `SWING_SENSITIVITY_INITIAL` | `pinConfig.h` | Default swing threshold (1440) |
| `SWING_SENSITIVITY_MAX_THRESHOLD` | `pinConfig.h` | Movements above this value are ignored (20000) |
| `CLASH_THRESHOLD` | `pinConfig.h` | Acceleration needed to detect a clash, in mg (33) |
| `CLASH_DURATION` | `pinConfig.h` | How long the acceleration must last, in ms (2) |

See [Software Architecture](Software-Architecture#movement-detection-mpu6050) for how swing and clash detection work.

## Troubleshooting

**`MPU6050 connection failed`, or no reaction to swings and clashes**

- The motion task stops when the sensor is not found, so check the wiring first (SDA, SCL, power and ground).
- Check that the I2C connections are solid, and that the module is powered correctly.
- Use an I2C scanner sketch. The MPU6050 is normally found at address `0x68`.

**The values do not settle during calibration**

- The sensor is moving or vibrating. Use a more stable surface.
- Check for loose wires or a poor power supply.
- Run the calibration again.

**Random clashes**

- Increase `CLASH_THRESHOLD`.
- Check that the sensor is firmly mounted in the hilt.

**Swings are not detected, or detected too easily**

- Change the swing sensitivity in the config menu or on the web page. A lower value makes detection easier.
- If it still behaves oddly, repeat the calibration.

See also the main [Troubleshooting](Troubleshooting) page.

## Notes

- Offsets belong to one chip. Calibrate again when you replace the MPU6050.
- Write your values down, or commit your own `pinConfig.h`, so that you do not lose them.

---

Previous: [Software: DFPlayer Mini SD Card](Software-DFPlayer-SD-Card) · Next: [Hilt: Mechanical](Hilt-Mechanical)
