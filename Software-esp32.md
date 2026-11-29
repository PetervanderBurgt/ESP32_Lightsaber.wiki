# Software: ESP32

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

There are two ways to get the firmware onto the ESP32:

| | Option A: build from source (recommended) | Option B: precompiled firmware |
| --- | --- | --- |
| For | A proper build | Trying the saber quickly |
| Needs | Arduino IDE and libraries | `esptool` and the release `.bin` file |
| Your own MPU6050 calibration | **Yes**, see [MPU6050 Calibration](Software-MPU-Calibration) | No, the offsets of the author's sensor are used |
| Settings web page | Uploaded with the Arduino IDE | Needs a separate LittleFS upload |
| Section | [Option A](#option-a-build-from-source-with-arduino-ide) | [Option B](#option-b-flash-the-precompiled-firmware) |

> **Why build from source?** The correction values (offsets) of the MPU6050 motion sensor are part of the firmware, in `pinConfig.h`. Every sensor is slightly different, so you need to measure the offsets of your own sensor and compile them into the firmware. This cannot be done with the precompiled binary from the Releases page, which contains the offsets of the author's sensor. Building from source is therefore the recommended route. See [Software: MPU6050 Calibration](Software-MPU-Calibration).

> **This guide is for the original ESP32 (ESP32-WROOM-32)**, originally created for the Wemos D1 Mini ESP32. Do not assume that the same binary or flash command works for other ESP32 variants.

## Requirements

- An ESP32-WROOM-32 board
- A USB **data** cable (some cables only supply power)
- A computer running Windows, macOS or Linux

## Option A: build from source with Arduino IDE

Use this route to calibrate your own MPU6050, change settings in `pinConfig.h`, or modify the code.

Plan on uploading the firmware **twice**: once now, to test the board with the default offsets, and once more after you have calibrated the sensor (see [A3](#a3-check-the-configuration)).

### A1. Install the tools and libraries

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) (version 2.x).
2. Open **File → Preferences** and add this URL to **Additional boards manager URLs**:

   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```

3. Open **Tools → Board → Boards Manager**, search for `esp32` by Espressif Systems and install the version in the table below.
4. Open **Sketch → Include Library → Manage Libraries** and install the libraries in the table. Use the versions listed, because newer versions may behave differently.

| Software / library | Version |
| ------------------ | ------- |
| Arduino IDE | 2.3.6 |
| esp32 board library (Espressif Systems) | 3.2.0 |
| MPU6050 (Electronic Cats) | 1.4.3 |
| OneButton (Matthias Hertel) | 2.6.1 |
| FastLED (Daniel Garcia) | 3.9.16 |
| DFPlayer Mini Mp3 (Makuna) | 1.2.3 |
| ESP Async TCP (ESP32Async) | 2.0.0 |
| ESP Async WebServer (ESP32Async) | 3.7.6 |
| Async TCP (ESP32Async) | 3.3.8 |
| LittleFS | 3.3.12 |

### A2. Get the code

1. Download the repository from GitHub (**Code → Download ZIP**) and unzip it, or clone it:

   ```bash
   git clone https://github.com/PetervanderBurgt/ESP32_Lightsaber.git
   ```

2. In the Arduino IDE choose **File → Open** and open `ESP32_Lightsaber_tasks/ESP32_Lightsaber_tasks.ino`.

The other `.h` and `.cpp` files in that folder open as tabs. Keep the folder name and the `.ino` name the same.

### A3. Check the configuration

Open `pinConfig.h`. For a standard build most values are right, but check:

- The pins, if your wiring differs. See [Software Architecture](Software-Architecture#hardware-interface) for the list and [Allowed ESP32 pins](https://github.com/PetervanderBurgt/ESP32_Lightsaber/blob/main/Allowed%20ESP32%20pins.png).
- `NUM_LEDS` and `BRIGHTNESS`, to match your blade.
- `DISABLE_PRINT`. Leave it at `0` while building, so that you see debug output in the Serial Monitor.
- The six **MPU6050 offsets** (`X_ACCEL_OFFSET` to `Z_GYRO_OFFSET`). These are the values that make building from source necessary: they must be measured on **your** sensor.

For the first upload you can leave the offsets at their defaults. Once the MPU6050 is wired to the ESP32, follow [Software: MPU6050 Calibration](Software-MPU-Calibration), enter your values here, and upload the code again (A4). You do not need to upload the web page again.

### A4. Upload the code

1. Connect the ESP32 with a USB data cable.
2. Under **Tools → Board** select your board. The **ESP32 Dev Module** works for ESP32-WROOM-32 boards.
3. Under **Tools → Port** select the serial port of the ESP32.
4. Under **Tools → Partition Scheme** choose a scheme that includes a SPIFFS/LittleFS data partition. The default scheme does. Do not choose one with "No FS", otherwise the web page cannot be stored.
5. Close any open Serial Monitor.
6. Click **Upload**.
7. When you see `Connecting...`, hold the **BOOT** button if the upload does not start by itself.

<!-- CHECK: board name and settings the author used (e.g. WEMOS D1 MINI ESP32), and whether the default partition scheme is large enough for the sketch. -->

### A5. Upload the web page (LittleFS)

> Do not skip this step. Without it the settings page cannot open. On the serial monitor you will see `LittleFS mount failed!` when the web config is started.

The web page (`SaberWeb.html`) is stored in the `data` folder of the sketch and is written to the ESP32's LittleFS partition. Arduino IDE 2.x has no built-in function for this, so you need a plugin.

**Install the plugin once**

1. Download the latest `.vsix` file from the [arduino-littlefs-upload](https://github.com/earlephilhower/arduino-littlefs-upload) project.
2. Copy it into the Arduino IDE plugins folder. Create the folder if it does not exist:
   - Windows: `C:\Users\<YourUser>\.arduinoIDE\plugins`
   - macOS and Linux: `~/.arduinoIDE/plugins`
3. Restart the Arduino IDE.

If these steps have changed, follow the plugin's own README.

**Upload the web page**

1. Check that the `ESP32_Lightsaber_tasks` folder contains a `data` folder with `SaberWeb.html`.
2. Close the Serial Monitor.
3. Press `Ctrl + Shift + P` (`Cmd + Shift + P` on macOS) to open the command palette.
4. Choose **Upload LittleFS to Pico/ESP8266/ESP32**.
5. Wait until the upload has finished.

You only need to repeat this step when the web page changes.

<!-- CHECK: confirm that SaberWeb.html is in a `data` folder inside ESP32_Lightsaber_tasks in the repository. -->

Continue with [Check that it works](#check-that-it-works).

## Option B: flash the precompiled firmware

This route is quick, but it uses the MPU6050 offsets of the author's sensor, and you cannot change them. The saber usually still works, because the firmware filters out constant sensor errors, but swing and clash detection may be less consistent. For a proper build, use [Option A](#option-a-build-from-source-with-arduino-ide).

The firmware is provided as a binary file in the project's [GitHub Releases](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases).

### B1. Download the firmware

1. Open the [Releases page](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases) and open the latest release.
2. Expand **Assets**.
3. Download `ESP32_Lightsaber_tasks.ino.merged.bin`.
4. Save it somewhere easy to find, such as `Downloads/ESP32-Lightsaber`.

The merged binary is flashed at address `0x0` and contains the bootloader, partition table and application in one image.

| File | Use |
| ---- | --- |
| `ESP32_Lightsaber_tasks.ino.merged.bin` | **Use this one** |
| `ESP32_Lightsaber_tasks.ino.bin` | Application only. Do not flash at `0x0` with the command below |
| `ESP32_Lightsaber_tasks.ino.elf` | Debug information. Never flashed |

Always check the release notes in case a release uses a different layout.

<!-- CHECK: does the merged binary include the LittleFS web page? If not, add a littlefs.bin to the release and document its flash offset here. -->

> **Settings web page:** the merged binary contains the firmware only. Unless the release notes say otherwise, the settings web page lives in LittleFS and needs a separate upload, which is described in [A5](#a5-upload-the-web-page-littlefs). That step needs the Arduino IDE, the board package and the LittleFS plugin from Option A.

### B2. Install or locate esptool

You only need one of the two options.

**Using Python (recommended)**

1. Install [Python 3](https://www.python.org/downloads/) if you do not have it.
2. Install esptool:

   ```bash
   python -m pip install --upgrade esptool
   ```

   On some systems use `python3` instead of `python`.

3. Check that it works:

   ```bash
   python -m esptool version
   ```

Running it as `python -m esptool` means you do not need to know where the launcher was installed. If you want to find it anyway, use `python -m pip show esptool`, and `where esptool` (Windows) or `which esptool` (macOS/Linux).

**Using the copy bundled with the Arduino ESP32 board package**

If you have installed the Espressif ESP32 platform in Arduino IDE, it includes esptool. Typical locations (`<version>` differs per install):

| OS | Location |
| -- | -------- |
| Windows | `C:\Users\<YourUser>\AppData\Local\Arduino15\packages\esp32\tools\esptool_py\<version>\esptool.exe` |
| macOS | `~/Library/Arduino15/packages/esp32/tools/esptool_py/<version>/esptool` |
| Linux | `~/.arduino15/packages/esp32/tools/esptool_py/<version>/esptool` |

Use its full path in place of `python -m esptool` in the commands below. If you cannot find it, use the Python option.

### B3. Connect the ESP32 and find its serial port

Connect the board with a USB data cable and note the port name.

| OS | Typical port |
| -- | ------------ |
| Windows | `COM3`, `COM4`, ... (see Device Manager, Ports) |
| Linux | `/dev/ttyUSB0` or `/dev/ttyACM0` |
| macOS | `/dev/cu.usbserial-*` or `/dev/cu.usbmodem*` |

If unsure, compare the list of ports before and after connecting the board.

### B4. Flash

1. Close the Arduino Serial Monitor and any other program using the port.
2. Open a terminal in the folder with the `.bin` file (or use the full path).
3. Run the command, replacing the port with yours:

   ```bash
   python -m esptool --chip esp32 --port COM3 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
   ```

   Linux example:

   ```bash
   python3 -m esptool --chip esp32 --port /dev/ttyUSB0 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
   ```

   Using Arduino's bundled esptool on Windows:

   ```powershell
   & "$env:LOCALAPPDATA\Arduino15\packages\esp32\tools\esptool_py\<version>\esptool.exe" --chip esp32 --port COM3 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
   ```

4. Wait until esptool reports that writing and verification succeeded. Do not disconnect the board while flashing.

If the transfer is unreliable, lower the baud rate to `115200`. Keep `0x0` as the address.

### B5. Restart

Disconnect and reconnect the USB cable, or press the **EN/RESET** button. The new firmware starts. Continue with [Check that it works](#check-that-it-works).

## Check that it works

1. Open the Serial Monitor at `115200` baud and press the **EN/RESET** button.
2. At start-up you should see output like this, in this order:
   - the button, MPU, LED and DFPlayer tasks reporting that they run on core 1
   - `MPU6050 connection successful`
   - the DFPlayer version and volume, and the number of files on the SD card
   - `starting...`
3. The boot sound plays, and the button LEDs turn red.
4. Click the main button. The blade should ignite, and the button LEDs turn blue.
5. To test the web page, switch the saber off and double-click the main button. The serial monitor should show `LittleFS mounted!`, `Access Point Started` and an IP address. The button LEDs turn green. Connect to the `SaberWeb` Wi-Fi network and the settings page should open.

For a full test after assembly, see [Final Assembly and Testing](Final-Assembly-and-Testing).

## Troubleshooting

**esptool or Arduino cannot connect**

- Hold down the **BOOT** button, start the flash or upload while holding it, and release when it starts connecting or writing.
- Some boards enter download mode automatically. Timing varies per board.

**Serial port is missing**

- Make sure the USB cable supports data.
- Try another cable or port.
- Install the USB-to-serial driver for your board if needed.

**Port is busy**

- Close the Serial Monitor and other terminal programs, then try again.

**Flashing or uploading fails or is unreliable**

- Lower the baud rate (esptool: `115200`, Arduino: **Tools → Upload Speed**).
- Try another cable or port.
- Check that the selected port belongs to the ESP32.
- With Option B, make sure you downloaded the merged `.bin`, not the application-only `.bin` or the `.elf`.

**Permission denied (Linux)**

- Your user may lack access to the serial device. Add your account to the group that owns it (often `dialout`), then log out and in again.

**Compile errors**

- Check that you installed the libraries and board package in the versions from the table.
- Check that the folder and the `.ino` file have the same name.

**`LittleFS mount failed!` or the web page does not open**

- The web page has not been uploaded, or the partition scheme has no data partition. Repeat [A5](#a5-upload-the-web-page-littlefs) and check the partition scheme in [A4](#a4-upload-the-code).
- Connect to the `SaberWeb` network, and open the page with a browser if it does not open automatically.

**`MPU6050 connection failed`**

- Check the wiring of the sensor. See [MPU6050 Calibration](Software-MPU-Calibration#troubleshooting).

See also the main [Troubleshooting](Troubleshooting) page.

## Important notes

- Flashing replaces the firmware that is currently on the ESP32.
- Do not flash the `.elf` file.
- Do not flash the application-only `.ino.bin` at `0x0` using the Option B procedure.
- Check board compatibility before flashing a different ESP32 model.
- Settings made through the config menu or the web page are stored in flash and survive a normal firmware update.

## Credits and references

- Project: [ESP32_Lightsaber](https://github.com/PetervanderBurgt/ESP32_Lightsaber)
- Firmware: [Releases](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases)
- Flashing tool: [Espressif esptool](https://github.com/espressif/esptool)
- Development environment: [Arduino IDE](https://www.arduino.cc/en/software)
- LittleFS upload plugin: [arduino-littlefs-upload](https://github.com/earlephilhower/arduino-littlefs-upload)

---

Previous: [Hilt: Electrical](Hilt-Electrical) · Next: [Software: DFPlayer Mini SD Card](Software-DFPlayer-SD-Card)
