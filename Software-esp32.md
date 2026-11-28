# ESP32 Lightsaber --- Firmware Installation
[Back to Software](./Software)

Use this guide to install the precompiled firmware for the **ESP32
Lightsaber** project. The firmware is provided as a binary file in the
project's GitHub Releases.

> **Important:** This guide is for the original ESP32 (ESP32-WROOM-32).
> Do not assume that the same binary or flash command is suitable for
> other ESP32 variants.

## Requirements

-   An original ESP32-WROOM-32 board (Originally created for Wemos D1 MINI ESP32).
-   A USB data cable (some USB cables provide power only).
-   A computer running Windows, macOS, or Linux.
-   Python 3, if you plan to install and run esptool with pip.
-   The firmware `.bin` file from the project's Releases page.
-   [esptool](https://github.com/espressif/esptool), Espressif's ESP32
    flashing utility.

## 1. Download the firmware

1.  Open the [ESP32 Lightsaber Releases
    page](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases).

2.  Open the latest release.

3.  Expand **Assets**.

4.  Download the merged firmware binary. For the release described by
    this project, look for:

    `ESP32_Lightsaber_tasks.ino.merged.bin`

5.  Save the file in a folder that is easy to find, such as
    `Downloads/ESP32-Lightsaber`.

The merged binary is the file to flash at address `0x0`. It includes the
bootloader, partition table, and application firmware in one image.

### Other files in the release

You may also see files such as:

-   `ESP32_Lightsaber_tasks.ino.bin` --- application-only firmware. Do
    not use this in place of the merged binary with the `0x0` command
    below.
-   `ESP32_Lightsaber_tasks.ino.elf` --- debugging information. It is
    not used to flash the board.

Use the merged `.bin` file unless the release notes explicitly instruct
you to use a different file or flash layout.

## 2. Install or locate esptool

You can use either a pip installation of esptool or the copy installed
by the Arduino ESP32 board package. You do not need to install both.

### Option A --- Install esptool with Python

1.  Install Python 3 if it is not already installed:
    <https://www.python.org/downloads/>

2.  Open Command Prompt (Windows), Terminal (macOS), or a terminal
    (Linux).

3.  Install esptool:

    ``` bash
    python -m pip install --upgrade esptool
    ```

    On some systems, use `python3` instead of `python`:

    ``` bash
    python3 -m pip install --upgrade esptool
    ```

4.  Check that it is available:

    ``` bash
    python -m esptool version
    ```

    If your system uses `python3`, run `python3 -m esptool version`.

**Where is esptool installed when using pip?**

The exact location depends on your operating system and Python
installation.

-   **Windows:** The command-line launcher is normally in Python's
    `Scripts` directory. Common locations include:
    -   `C:\Users\<YourUser>\AppData\Local\Programs\Python\Python3x\Scripts\esptool.exe`
    -   `C:\Users\<YourUser>\AppData\Roaming\Python\Python3x\Scripts\esptool.exe`
-   **macOS:** It is normally in the Python environment's `bin`
    directory, often under:
    -   `~/Library/Python/3.x/bin/esptool`
    -   or the `bin` directory of the Python installation or virtual
        environment.
-   **Linux:** It is normally in the Python environment's `bin`
    directory, often:
    -   `~/.local/bin/esptool`
    -   or the `bin` directory of the Python installation or virtual
        environment.

`3x` / `3.x` represents the installed Python version. These are common
locations, not guaranteed paths. To ask Python where the command is
installed, use:

``` bash
python -m pip show esptool
```

To locate the launcher:

-   Windows Command Prompt: `where esptool`
-   macOS/Linux: `which esptool`

You can avoid needing the launcher in your PATH by running esptool as
`python -m esptool` (or `python3 -m esptool`) in the commands below.

### Option B --- Use the esptool installed by Arduino IDE

If you have installed the Espressif ESP32 board platform through Arduino
IDE's Boards Manager, Arduino normally downloads its own esptool copy as
part of that platform.

Common locations are:

-   **Windows:**

    ``` text
    C:\Users\<YourUser>\AppData\Local\Arduino15\packages\esp32\tools\esptool_py\<version>\esptool.exe
    ```

-   **macOS:**

    ``` text
    ~/Library/Arduino15/packages/esp32/tools/esptool_py/<version>/esptool
    ```

-   **Linux:**

    ``` text
    ~/.arduino15/packages/esp32/tools/esptool_py/<version>/esptool
    ```

`<version>` is the installed esptool package version. The exact folder
can differ depending on the operating system, Arduino data-directory
settings, and installed ESP32 board-platform version.

To find the file, open the `Arduino15/packages/esp32/tools/esptool_py/`
directory and open the version folder inside it. On Windows, the
executable is usually named `esptool.exe`; on macOS and Linux it is
usually named `esptool`.

You can run that executable directly by using its full path in place of
`esptool` in the flash command. If you cannot find it, use Option A
instead.

## 3. Connect the ESP32 and identify its serial port

1.  Connect the ESP32 to your computer with a USB data cable.
2.  Identify the serial port assigned to the board.

Typical port names are:

  Operating system   Typical port
  ------------------ ----------------------------------------------
  Windows            `COM3`, `COM4`, etc.
  Linux              `/dev/ttyUSB0` or `/dev/ttyACM0`
  macOS              `/dev/cu.usbserial-*` or `/dev/cu.usbmodem*`

On Windows, you can check **Device Manager → Ports (COM & LPT)**. On
macOS and Linux, you can compare the available ports before and after
connecting the board.

Make a note of the port name. The example below uses `COM3`; replace it
with your actual port.

## 4. Flash the firmware

1.  Close Arduino IDE's Serial Monitor and any other program that may be
    using the ESP32 serial port.
2.  Open a terminal or command prompt.
3.  Change to the folder containing the downloaded merged binary, or use
    the full path to the file in the command.
4.  Run the appropriate command for your setup.

### If esptool was installed with pip

For current esptool versions:

``` bash
python -m esptool --chip esp32 --port COM3 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
```

If your system uses `python3`:

``` bash
python3 -m esptool --chip esp32 --port /dev/ttyUSB0 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
```

### If using Arduino IDE's bundled esptool

Run the same command, but replace `python -m esptool` with the full path
to Arduino's esptool executable. For example, on Windows:

``` powershell
& "$env:LOCALAPPDATA\Arduino15\packages\esp32\tools\esptool_py\<version>\esptool.exe" --chip esp32 --port COM3 --baud 460800 write-flash 0x0 ESP32_Lightsaber_tasks.ino.merged.bin
```

Replace `<version>` with the folder name that exists on your computer.
On macOS or Linux, use the full path to the `esptool` executable shown
in Option B.

### Adjust the command for your computer

-   Replace `COM3` with your actual serial port.
-   On Linux, use the port assigned to your board, for example
    `/dev/ttyUSB0`.
-   On macOS, use the appropriate `/dev/cu.*` port.
-   If the binary is not in the current directory, provide its full
    path.
-   Keep `0x0` as the flash address when using the merged binary
    described in this guide.

The `--baud 460800` setting speeds up transfer. If the connection or
transfer is unreliable, try `115200`.

Wait until esptool reports that writing and verification have completed
successfully. Do not disconnect the board while it is flashing.

## 5. Install the LittleFS uploader

The ESP32 Lightsaber project also includes a web interface called SaberWeb.html. This website is stored in the ESP32's LittleFS filesystem, separate from the firmware.
You must upload the website files separately after flashing the firmware.

**Install the LittleFS uploader plugin**

The uploader allows Arduino IDE to transfer files from a local data folder to the ESP32's LittleFS filesystem.

1. Close Arduino IDE.
1. Open the ESP32 LittleFS uploader GitHub repository: `https://github.com/lorol/arduino-esp32littlefs-plugin`
1. Download the latest compatible release from the repository's Releases page: `https://github.com/lorol/arduino-esp32littlefs-plugin/releases`
1. Extract the downloaded archive.
1. Locate the ESP32FS folder.
1. Copy the complete ESP32FS folder into your Arduino sketchbook's tools directory.

The directory structure should look like this:

**Windows:**
```
Documents/
└── Arduino/
    └── tools/
        └── ESP32FS/
            └── tool/
                └── esp32littlefs.jar
```
**macOS / Linux:**
```
~/Arduino/
└── tools/
    └── ESP32FS/
        └── tool/
            └── esp32littlefs.jar
```
If the tools directory does not exist, create it.

7. Start Arduino IDE again.

**Note:** This is the legacy Arduino IDE 1.x-style uploader plugin. If you are using Arduino IDE 2.x, use a compatible LittleFS uploader extension/tool instead. The legacy plugin does not automatically appear in Arduino IDE 2.x.

## 6. Upload the SaberWeb website to LittleFS

After installing the uploader, you can upload the website files to your ESP32.

**Prepare the website files**

1. Open the ESP32 Lightsaber Arduino sketch directory.
1. Create a folder named data next to the .ino file, if it does not already exist.
1. Place SaberWeb.html inside this folder.

Your directory structure should look like this:

```
ESP32_Lightsaber_tasks/
├── ESP32_Lightsaber_tasks.ino
└── data/
    └── SaberWeb.html
```
Make sure the filename and capitalization are correct.

**Upload the filesystem**

1. Connect the ESP32 to your computer using USB.
1. Open the ESP32 Lightsaber sketch in Arduino IDE.
1. Select the correct ESP32 board under Tools → Board.
1. Select the correct serial port under Tools → Port.
1. Make sure the selected partition scheme supports LittleFS and provides enough filesystem space for the website.
1. Close Serial Monitor if it is open.
1. Select Tools → ESP32 Sketch Data Upload.
1. Wait for the uploader to finish.

The contents of the data folder will now be uploaded to the ESP32's LittleFS filesystem.

**Important:** Uploading LittleFS data is a separate operation from flashing firmware. Both steps are required for a complete installation. Uploading LittleFS also replaces the existing filesystem contents, so any previously stored files will be overwritten.

**Updating the website**

If a newer version of SaberWeb.html is released:

1. Replace the existing SaberWeb.html in the data folder.
1. Connect the ESP32.
1. Open the project in Arduino IDE.
1. Select Tools → ESP32 Sketch Data Upload.
1. Wait for the upload to finish.

You do not need to flash the firmware again if only the website has changed and the filesystem layout remains compatible.

## 5. Restart the ESP32

1.  Wait for esptool to finish and report success.
2.  Disconnect the USB cable.
3.  Reconnect the ESP32, or press its **EN/RESET** button.
4.  The newly installed firmware should start.

## Troubleshooting

### esptool cannot connect to the ESP32

-   Hold down the ESP32 **BOOT** button.
-   Start the flash command while holding **BOOT**.
-   Release **BOOT** when esptool begins connecting or writing.
-   Some boards enter download mode automatically; the exact button
    timing can vary by board.

### The serial port is missing

-   Make sure the USB cable supports data, not just charging.
-   Try another USB cable or USB port.
-   Install the USB-to-serial driver required by your board, if needed.
-   Disconnect and reconnect the board, then check the port list again.

### The port is busy

-   Close Arduino IDE's Serial Monitor.
-   Close other serial terminal applications.
-   Run the flash command again.

### Flashing fails or is unreliable

-   Reduce the baud rate to `115200`.
-   Try a different USB cable or port.
-   Make sure the selected port belongs to the ESP32.
-   Make sure you downloaded the merged `.bin` file, not the
    application-only `.bin` or `.elf` file.

### Permission denied on Linux

Your user may not have permission to access the serial device. Check
your Linux distribution's serial-port permissions and make sure your
account has access to the relevant device (often through the `dialout`
group). Log out and back in after changing group membership.

## Important notes

-   Flashing replaces the firmware currently stored on the ESP32. Back
    up anything important before proceeding.
-   Use the merged firmware binary from the release and flash it at
    `0x0`.
-   Do not flash the `.elf` file.
-   Do not flash the application-only `.ino.bin` at `0x0` using this
    procedure.
-   The project describes its hardware target as an original
    ESP32-WROOM-32. Check board compatibility before flashing a
    different ESP32 model.

## Credits and references

Firmware and project: [ESP32_Lightsaber by
PetervanderBurgt](https://github.com/PetervanderBurgt/ESP32_Lightsaber)

Download the firmware: [ESP32_Lightsaber
Releases](https://github.com/PetervanderBurgt/ESP32_Lightsaber/releases)

Flashing utility: [Espressif
esptool](https://github.com/espressif/esptool)

Arduino development environment: [Arduino
IDE](https://www.arduino.cc/en/software)

The firmware filename and flashing procedure in this guide follow the
merged-binary installation approach supplied for this project. Always
check the release notes for any release-specific changes.
