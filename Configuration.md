# Configuration

[Home](Home) · [Using the Lightsaber](Using-the-Lightsaber)

The settings of the lightsaber can be changed in two ways:

- The **config menu**, which you operate with the two buttons and which announces each item with a spoken sound.
- The **web config**, a settings page that you open on a phone or computer over Wi-Fi.

Both change the same settings and store them in the saber's memory, so they are kept when the saber is switched off. The controls for normal use are on the [Controls](Controls) page.

## Settings

| Setting | Range | Default | Config menu | Web config |
| ------- | ----- | ------- | ----------- | ---------- |
| [Sound font](#sound-font) | 1 to 18 | 1 | Yes | Yes |
| [Volume](#volume) | 0 to 30 | 30 | Yes | Yes |
| [Swing sensitivity](#swing-sensitivity) | 0 to 16000 | 1440 | Yes, in steps of 160 | Yes |
| [Main colour](#colours) | 21 colours | Silver blue | Yes | Yes |
| [Clash colour](#colours) | 21 colours | Red | Yes | Yes |
| [Blast colour](#colours) | 21 colours | Sky blue | Yes | Yes |
| [User colours 1 to 3](#user-colours) | Any colour | See below | No | Yes |


The defaults apply until you change and save a setting for the first time.

### Sound font

A sound font is a complete set of sounds (boot, power on, hum, swing, clash and so on). The saber supports up to 18 fonts. They come from the SD card, in the order in which they were copied to it. Font 1 is the first font on the card. See [Software: DFPlayer Mini SD Card](Software-DFPlayer-SD-Card).

Do not choose a font number higher than the number of fonts on your SD card, because there are no sounds for it.

### Volume

The volume of the DFPlayer, from 0 (silent) to 30 (maximum).

### Swing sensitivity

This value is a **threshold**: how hard you have to swing before the swing effect triggers.

- A **higher** value needs a **harder swing**.
- A **lower** value makes swings trigger more easily.

Motion above an upper limit (20000) is ignored. The upper limit and the clash detection are set in `pinConfig.h`, see [Advanced settings](#advanced-settings). If swings behave strangely on every setting, calibrate the sensor: [Software: MPU6050 Calibration](Software-MPU-Calibration).

### Colours

There are three colour settings:

| Colour | Used for |
| ------ | -------- |
| **Main** | The blade, the crystal LED in the hilt and the ignition |
| **Clash** | The flash when the blade clashes, and part of the lockup and tip melt effects |
| **Blast** | The blaster deflect effect |

Each can be set to one of the 21 colours below. The numbers are what the web page uses.

| # | Colour | Hex | # | Colour | Hex |
| - | ------ | --- | - | ------ | --- |
| 0 | Silver blue | `6464C8` | 11 | Mint green | `00FF3C` |
| 1 | White | `969696` | 12 | Cyan | `00FF8C` |
| 2 | Pink red | `FF0505` | 13 | Sky blue | `008CFF` |
| 3 | Red | `FF0000` | 14 | Blue | `0000FF` |
| 4 | Blood orange | `FF0F00` | 15 | Purple | `7300FF` |
| 5 | Orange | `FF1E00` | 16 | Magenta | `DC00FF` |
| 6 | Gold | `FFB300` | 17 | Rainbow | Animated |
| 7 | Yellow | `FFFF00` | 18 | User colour 1 | `C0FF00` |
| 8 | Neon green | `B3FF00` | 19 | User colour 2 | `809BCE` |
| 9 | Lime | `46FF00` | 20 | User colour 3 | `F19953` |
| 10 | Green | `00FF00` | | | |

- White is set to a lower brightness on purpose. It saves power and is still bright.
- Yellow can look slightly green, depending on the LED strip.
- Colours may look a little different on your strips than in the table.
- The preset values are based on community colour codes for pixel blades.

### User colours

Three colours can be defined freely, and then chosen as user colour 1, 2 or 3 in any of the colour settings. They can only be set with the [web config](#web-config). The defaults are the values in the table above.

## Config menu

The config menu lets you change settings with the buttons, without a phone or computer. It is announced by sound, so you do not need to look at anything.

### Opening and leaving

1. With the saber off, **long press the secondary button**. The buttons turn green and "config mode" is announced.
2. After the announcement the menu starts at the first item, the sound font.
3. To leave, **long press the secondary button** again. The settings are saved, the saber plays the boot sound and goes back to **Off**.

There is no way to leave the menu without saving. Unsaved changes are lost when you switch the saber off at the power switch, because they are only stored when you leave the menu.

### Moving and changing

| Control | Effect |
| ------- | ------ |
| Main long press | Go to the next menu item. After the last item it goes back to the first |
| Main click | Next or higher value |
| Secondary click | Previous or lower value |

### Menu items

The items come in this order.

| # | Item | Main click | Secondary click | Notes |
| - | ---- | ---------- | --------------- | ----- |
| 1 | **Sound font** | Next font | Previous font | It wraps around. You hear the font's identification sound as a preview |
| 2 | **Volume** | Louder | Quieter | The new volume is applied when you save and exit. You hear an up or down sound |
| 3 | **Swing sensitivity** | Higher value | Lower value | See [Swing sensitivity](#swing-sensitivity). You hear an up or down sound |
| 4 | **Main colour** | Next colour | Previous colour | The blade shows the colour live |
| 5 | **Clash colour** | Next colour | Previous colour | The blade shows the colour live |
| 6 | **Blast colour** | Next colour | Previous colour | The blade shows the colour live |
| 7 | **Battery level** | Nothing | Nothing | Only plays a spoken battery status. The saber does not measure the battery |

The colours cycle through the full list of 21, including rainbow and the three user colours, which keep the colours set on the web page.

### What is saved

Leaving the menu saves the sound font, volume, swing sensitivity and the three colours. The user colours are not changed by the menu.

## Web config

The web config lets you change all settings, including the user colours, from a phone or computer.

### Starting

1. With the saber off, **double click the main button**. The buttons turn green.
2. On your phone or computer, connect to the Wi-Fi network of the saber:

   | | |
   | --- | --- |
   | Network name | `SaberWeb` |
   | Password | `lightsaber123` |

3. The settings page should open by itself, like the login page of a public Wi-Fi network. If it does not, open a browser and go to `http://192.168.4.1`.

If your phone warns that the network has no internet access, stay connected. The saber is not connected to the internet.

The network name and password are set in `SaberWeb.cpp` (`ssid` and `password`). You can change them if you build the firmware yourself, see [Software: ESP32](Software-ESP32).

### Changing settings

1. Change the settings on the page. The fields are the sound font, volume, swing sensitivity, the three colours and the three user colours.
2. Submit the page. The saber shows "Settings saved!".

The new settings are applied immediately and stored in the saber's memory, and the volume is sent to the sound player. You do not have to leave the web config for this.

For a user colour you can pick a colour on the page, or type a hex value (such as `FF8800`) in the hex field. A filled-in hex field takes priority over the colour picker. Enter the hex value **without** the `#` sign.

<!-- CHECK: confirm the field layout and hints on SaberWeb.html. -->

The firmware does not check the values you submit, so stay within the ranges in the [settings table](#settings).

### Stopping

**Double click the main button** again. The Wi-Fi network is switched off and the buttons turn red. While the web config is active you cannot switch the blade on.

Do not open the config menu while the web config is running. Stop the web config first.

### If the page does not open

- The web page needs to be uploaded to the saber once during installation, see [Software: ESP32](Software-ESP32#b5-upload-the-web-page-littlefs). If you see `LittleFS mount failed!` in the serial monitor, the page is missing.
- Check that your phone is connected to `SaberWeb`, and open `http://192.168.4.1` in a browser.
- Stop and start the web config again with a double click of the main button.

## Advanced settings

Some settings are not available in the menu or on the web page. They are set in `pinConfig.h` and need the firmware to be built and uploaded again, see [Software: ESP32](Software-ESP32#option-b-build-from-source-with-arduino-ide).

| Setting | Default | Meaning |
| ------- | ------- | ------- |
| `BRIGHTNESS` | 100 | LED brightness, 0 to 255 |
| `NUM_LEDS` | 100 | Number of LEDs in the blade |
| `TIPMELT_LEDS` | 10 | Number of LEDs in the tip melt effect |
| `BLADE_IGNITION_MS` / `BLADE_RETRACTION_MS` | 800 | Duration of ignition and retraction, in ms |
| `CLASH_FX_DURATION` | 750 | Clash effect, in ms |
| `BLASTER_FX_DURATION` | 500 | Blaster effect, in ms |
| `SWING_FX_DURATION` | 300 | Swing effect, in ms |
| `LOCKUP_FX_DURATION` | 4000 | Lockup started by a clash, in ms |
| `TIPMELT_FX_DURATION` | 4000 | Tip melt effect, in ms |
| `CLASH_THRESHOLD` | 33 | Clash detection threshold, in mg |
| `CLASH_DURATION` | 2 | Clash detection duration, in ms |
| `SWING_SENSITIVITY_INITIAL` | 1440 | Default swing threshold |
| `SWING_SENSITIVITY_MAX_THRESHOLD` | 20000 | Motion above this is ignored |

A lower `BRIGHTNESS` also lowers the power draw of the blade. The meaning of the other values is explained in [Software Architecture](Software-Architecture).

## Storage and reset

- Settings are stored in the ESP32's flash memory and survive switching off. A normal firmware update does not erase them.
- The firmware has no reset function. To return to the defaults you have to erase the flash of the ESP32 and install the firmware, the web page and the sounds again.

---

Previous: [Controls](Controls) · Next: [Storage](Storage)
