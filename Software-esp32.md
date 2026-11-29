# Software: ESP32

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

There are two ways to get the firmware onto the ESP32:

| | Option A: precompiled firmware | Option B: build from source |
| --- | --- | --- |
| For | Most builders | Modifying or developing the code |
| Needs | `esptool` and the release `.bin` file | Arduino IDE and libraries |
| Section | [Option A](#option-a-flash-the-precompiled-firmware) | [Option B](#option-b-build-from-source-with-arduino-ide) |

> **This guide is for the original ESP32 (ESP32-WROOM-32)**, originally created for the Wemos D1 Mini ESP32. Do not assume that the same binary or flash command works for other ESP32 variants.

## Requirements

- An ESP32-WROOM-32 board
- A USB **data** cable (some cables only supply power)
- A computer running Windows, macOS or Linux

## Option A: flash the precompiled firmware

The firmware is provided as a binary file in the project's [GitHub Releases](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases).

### A1. Download the firmware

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

> **Settings web page:** the merged binary contains the firmware. Unless the release notes say otherwise, the settings web page is stored in LittleFS and needs a separate upload. See [Upload the web page](#upload-the-web-page-littlefs).

### A2. Install or locate esptool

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

### A3. Connect the ESP32 and find its serial port

Connect the board with a USB data cable and note the port name.

| OS | Typical port |
| -- | ------------ |
| Windows | `COM3`, `COM4`, ... (see Device Manager, Ports) |
| Linux | `/dev/ttyUSB0` or `/dev/ttyACM0` |
| macOS | `/dev/cu.usbserial-*` or `/dev/cu.usbmodem*` |

If unsure, compare the list of ports before and after connecting the board.

### A4. Flash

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

### A5. Restart

Disconnect and reconnect the USB cable, or press the **EN/RESET** button. The new firmware starts.

## Option B: build from source with Arduino IDE

### B1. Install the tools and libraries

All libraries can be installed from within the Arduino IDE.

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

<!-- TODO: add the board manager URL and the board selection used in Arduino IDE -->

### B2. Get the code

<!-- TODO: clone or download the repo and open the sketch in ESP32_Lightsaber_tasks -->

### B3. Pin mapping

<!-- TODO: table of pin and function. See "Allowed ESP32 pins.png" in the repository. -->

### B4. Upload the code

<!-- TODO: board and port selection, upload -->

### Upload the web page (LittleFS)

> Do not forget this step. Without it the settings page will not work.

<!-- TODO: steps for the LittleFS upload in Arduino IDE 2.x -->

## Check that it works

<!-- TODO: what to see in the serial monitor and which tests in the tests folder can be used -->

## Troubleshooting

**esptool cannot connect**

- Hold down the **BOOT** button, start the flash command while holding it, and release when esptool starts connecting or writing.
- Some boards enter download mode automatically. Timing varies per board.

**Serial port is missing**

- Make sure the USB cable supports data.
- Try another cable or port.
- Install the USB-to-serial driver for your board if needed.

**Port is busy**

- Close the Serial Monitor and other terminal programs, then try again.

**Flashing fails or is unreliable**

- Lower the baud rate to `115200`.
- Try another cable or port.
- Check that the selected port belongs to the ESP32.
- Make sure you downloaded the merged `.bin`, not the application-only `.bin` or the `.elf`.

**Permission denied (Linux)**

- Your user may lack access to the serial device. Add your account to the group that owns it (often `dialout`), then log out and in again.

See also the main [Troubleshooting](Troubleshooting) page.

## Important notes

- Flashing replaces the firmware that is currently on the ESP32.
- Do not flash the `.elf` file.
- Do not flash the application-only `.ino.bin` at `0x0` using this procedure.
- Check board compatibility before flashing a different ESP32 model.

## Credits and references

- Project: [ESP32_Lightsaber](https://github.com/PetervanderBurgt/ESP32_Lightsaber)
- Firmware: [Releases](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases)
- Flashing tool: [Espressif esptool](https://github.com/espressif/esptool)
- Development environment: [Arduino IDE](https://www.arduino.cc/en/software)

---

Next: [Software: DFPlayer Mini SD Card](Software-DFPlayer-SD-Card)
