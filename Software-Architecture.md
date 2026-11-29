# Software Architecture

[Home](Home) · [Software: ESP32](Software-ESP32)

This page describes how the firmware is built. It is meant for contributors and for anyone who wants to modify or extend the code. If you only want to build and use the lightsaber, you do not need it.

The source code is in the [`ESP32_Lightsaber_tasks`](https://github.com/PetervanderBurgt/ESP32_Lightsaber/tree/main/ESP32_Lightsaber_tasks) folder. The project was started to learn how FreeRTOS tasks can be used on the ESP32, so every function of the saber runs in its own task.

## Overview

The firmware is a set of independent FreeRTOS tasks that communicate through a small number of shared state variables. `setup()` only creates the tasks, and `loop()` is intentionally empty.

```mermaid
flowchart LR
    BTN["Buttons (x2)"] -- "writes" --> STATE(("Shared state"))
    MPU["MPU6050"] -- "writes" --> STATE
    STATE -- "reads" --> LED["LEDs"]
    STATE -- "reads" --> DF["DFPlayer"]
    LED -- "writes (end of animations)" --> STATE
    WEB["Web config"] -- "writes settings" --> CFG[("Preferences")]
    MENU["Config menu"] -- "writes settings" --> CFG
    CFG -- "read at boot" --> STATE
```

## Source files

| File | Purpose |
| ---- | ------- |
| `ESP32_Lightsaber_tasks.ino` | Creates the objects, defines the global state and starts the tasks |
| `pinConfig.h` | Pins, LED counts, MPU calibration, effect durations, task rates, stack sizes and priorities, debug switch |
| `globalVariables.h` | State enums and the list of blade colours |
| `buttons.cpp / .h` | Button handling (OneButton) and the status LED in each button |
| `MPU.cpp / .h` | MPU6050 setup, clash detection and swing detection |
| `LEDs.cpp / .h` | Blade animations and colours (FastLED) |
| `DFPlayer.cpp / .h` | Sound playback through the DFPlayer Mini |
| `configMenu.cpp / .h` | Button-driven settings menu and reading and saving settings |
| `SaberWeb.cpp / .h` | Wi-Fi access point, captive portal and settings web page |

## Tasks

| Task | Rate | Stack (bytes) | Core | Responsibility |
| ---- | ---- | ------------- | ---- | -------------- |
| `ButtonsTask` (2 instances) | 30 Hz | 2048 | 1 | Polls one button each and sets its status colour |
| `MPUTask` | 60 Hz | 6144 | 1 | Reads the MPU6050 and detects clashes and swings |
| `LEDTask` | 60 Hz | 6144 | 1 | Renders the blade and crystal LEDs |
| `DFPlayerTask` | 20 Hz | 4096 | 1 | Starts and stops sounds based on the state |
| `WEBTask` | 60 Hz | 8192 | 0 | Runs the captive-portal DNS server (only while the web config is active) |

- The rates, stack sizes and priorities are defined in `pinConfig.h`.
- All tasks currently run at priority 1. The earlier priority values are left as comments next to each definition.
- The task loops use `vTaskDelayUntil`, so they run at a fixed rate.
- `setup()` reads the saved settings first, then starts the tasks in this order: buttons, MPU, LEDs, DFPlayer, with a short delay between each.
- Everything except the web task is pinned to core 1. The Wi-Fi task is pinned to core 0, next to the Wi-Fi stack, so it does not disturb the real-time tasks.
- The web task is created and deleted on demand, not at startup.
- Every task is a class with a static `runTask()` that FreeRTOS calls. It casts the parameter back to the object and calls the instance's task loop. Use this pattern when you add a new task.

## Communication between tasks

There are no queues. Tasks communicate through global variables declared in the `.ino` file and used elsewhere through `extern`.

**State variables** (`globalVariables.h`)

| Variable | Values | Written by | Read by |
| -------- | ------ | ---------- | ------- |
| `global_state` | `lightsaber_idle`, `lightsaber_on`, `lightsaber_config` | Buttons, LEDs | All tasks |
| `lightsaber_on_state` | Sub-state, see below | Buttons, MPU, LEDs, DFPlayer | LEDs, DFPlayer, MPU, Buttons |
| `config_state` | Menu position | Config menu, DFPlayer | LEDs, DFPlayer |

**Flags and values**

- `blaster_enabled` and `lockup_enabled`: set by a button press, consumed by the MPU task on the next swing or clash.
- `effectLeds` and `effectLedsLength`: where the blaster hit appears on the blade.
- `configChanged`, `soundFontChanged`, `configChangedUp`, `configChangedDown`: tell the DFPlayer task which config sound to play.
- `soundFont`, `dfplayer_volume`, `swingSensitivity`, `MainColor`, `ClashColor`, `BlastColor` and the user colours: the live settings.

**Synchronisation**

- `config_mutex` protects `config_state` while the config menu moves to the next item and while the DFPlayer task plays the matching sound.
- The other shared variables are plain globals without locking. This works in practice because most are small values that a single task writes at a time, but keep it in mind when adding new shared data (consider `volatile`, a mutex or a queue).

## State machine

`global_state` is the top level. While the saber is on, `lightsaber_on_state` selects what the blade and the sound are doing. The same sub-state variable is also used for the boot sequence and for the web config in idle.

```mermaid
stateDiagram-v2
    [*] --> Boot
    Boot --> Idle: boot sound finished
    Idle --> Ignition: main click
    Ignition --> Hum: ignition animation done
    Hum --> Swing: swing detected
    Hum --> Clash: clash detected
    Hum --> Blaster: blaster
    Hum --> Lockup: lockup
    Hum --> TipMelt: tip melt
    Swing --> Hum: timeout
    Clash --> Hum: timeout
    Blaster --> Hum: timeout
    Lockup --> Hum: timeout or release
    TipMelt --> Hum: timeout
    Hum --> Retraction: main long press
    Retraction --> Idle: retraction animation done
    Idle --> Config: secondary long press
    Config --> Boot: secondary long press (save)
    Idle --> WebConfig: main double click
    WebConfig --> Idle: main double click
```

**Sub-states while the saber is on**

| State | Trigger | Effect and duration | Sound |
| ----- | ------- | ------------------- | ----- |
| `lightsaber_on_ignition` | Main click in idle | Blade fills from the hilt, 800 ms | `poweron` |
| `lightsaber_on_hum` | After ignition | Flickering blade, the resting state | `hum` (looped) |
| `lightsaber_on_swing` | MPU: swing above threshold | Swing effect, 300 ms | `swing` |
| `lightsaber_on_clash` | MPU: motion interrupt | Pulses to the clash colour, 750 ms | `clash` |
| `lightsaber_on_blasterdeflect` | Secondary click, or main click followed by a swing | Short segment in the blast colour at a random place, 500 ms | `blaster` |
| `lightsaber_on_bladelockup` | Secondary long press (while held), or secondary double click followed by a clash | Randomly flickering main, clash and white LEDs. 4000 ms when started through the MPU | `lockup` |
| `lightsaber_on_tipmelt` | Main double click | Last 10 LEDs glow white, clash colour and main colour, 4000 ms | `lockup` |
| `lightsaber_on_retraction` | Main long press | Blade retracts, 800 ms | `poweroff` |

Effect durations and animation times are the `*_FX_DURATION`, `BLADE_IGNITION_MS` and `BLADE_RETRACTION_MS` values in `pinConfig.h`.

**Other states**

- `lightsaber_on_boot`: plays the boot sound after power-up and after leaving the config menu. When the sound is done the state becomes `lightsaber_on_idle`.
- `lightsaber_on_idle`: saber off, waiting.
- `lightsaber_on_web_config`: the web config is running (see below).

## Buttons

- Two buttons are handled with the OneButton library, one instance of the `Buttons` class each: `button_double_main` and `button_double_secondary`.
- Timing: a press held for 400 ms is a long press (`LONG_PRESS` in `buttons.h`). A click is confirmed 200 ms after release if no second click follows, so a double click needs its second press within that window (`CLICK`).
- Each callback checks `global_state` and `lightsaber_on_state` first, so the same press does different things in different states.
- Each button has an RGB LED that shows the state: red when idle, blue when on, green in the config menu and in the web config. They are driven active-low (common anode).
- While the config menu is open the button task priority is raised by one.
- Blaster and tip-melt callbacks wait for the effect duration inside the callback (`vTaskDelay`), so the button task is busy during those effects.

## Movement detection (MPU6050)

- The MPU6050 is read through Electronic Cats' MPU6050 library without the DMP or the FIFO. The I2C bus runs at 100 kHz with a short timeout, which was part of fixing the earlier unstable connection.
- **Clash**: the sensor's built-in motion detection raises an interrupt on `MPU_INTERRUPT` when acceleration passes `CLASH_THRESHOLD` (33 mg) for `CLASH_DURATION` (2 ms). The task reads the interrupt status bit and starts the clash effect.
- **Swing**: a slow low-pass filter (`gravityAlpha` = 0.95) estimates gravity, which is subtracted from the raw acceleration. The size of the remaining acceleration is scaled and compared with `swingSensitivity`. A swing is detected when it is above `swingSensitivity` and below `SWING_SENSITIVITY_MAX_THRESHOLD`. The setting is therefore a **threshold**: a higher value needs a harder swing.
- Clash, swing, blaster and lockup effects are mutually exclusive. A new one only starts when none is active.
- Detection is paused during the ignition and retraction animations.
- **Calibration:** the accelerometer and gyro offsets in `pinConfig.h` are specific to one sensor. Calibrate your own MPU6050 and enter your values, see [Software: MPU6050 Calibration](Software-MPU-Calibration).
- If the sensor is not found at start-up, the MPU task stops and waits forever. Check the wiring if the saber never reacts to swings or clashes.

## Blade and LEDs (FastLED)

- Two outputs are registered, both WS2811 type with GRB colour order:
  - **Blade**: `NUM_LEDS` (100) LEDs on `LED_OUTPUT`
  - **Crystal**: `NUM_LEDS_CRYSTAL` (1) LED on `CRYSTAL_LED_OUTPUT`, which stays lit in the main colour while the saber is idle
- Global brightness is `BRIGHTNESS` (100 out of 255).
- Colours are an enum in `globalVariables.h` with a matching table of hex values in `LEDs.cpp`. The two lists must stay in the same order. There are 17 preset colours, a rainbow mode and 3 user-defined colours.
- **Flicker:** Perlin noise (`inoise8`) scales each LED's brightness between 108 and 255.
- **Ignition and retraction** are blocking loops that run the blade LED by LED, with a delay of `BLADE_IGNITION_MS / NUM_LEDS` per step. The LED task is busy during those animations.
- Effects are drawn on top of the base blade pattern:
  - clash: blends towards the clash colour with a sine wave
  - blaster: `effectLedsLength` (10) LEDs at a random position in the blast colour
  - lockup: random mix of main (80%), clash (10%) and white (10%) per LED
  - tip melt: the last `TIPMELT_LEDS` (10) LEDs
- In the config menu the blade shows the colour that is being selected.

## Sound (DFPlayer Mini)

- The DFMiniMp3 library by Makuna is used on `Serial1`, with RX on GPIO16 and TX on GPIO17.
- The task chooses what to play from the state variables. It checks which track is currently playing so that it does not restart a track on every loop.
- Where a sound has several variants (power on, swing, clash, blaster), a random one is chosen.
- All tracks are addressed by their **global track number**, which is the order in which files were written to the SD card. Because of this, the card must be prepared in exactly the right order. See [Software: DFPlayer Mini SD Card](Software-DFPlayer-SD-Card).

**SD card layout expected by the code**

| Tracks | Content |
| ------ | ------- |
| 1 to 29 | Config menu sounds (up, down, config mode, volume, soundfont, colours, battery and others), in the order of the `config_sounds` enum in `DFPlayer.h` |
| 30 onwards | Sound fonts, 30 tracks each, up to 18 sound fonts |

Each sound font is made up of 30 tracks:

| Track in font | Sound |
| ------------- | ----- |
| 1 | `boot` |
| 2 to 5 | `poweron` (4 variants) |
| 6 to 7 | `poweroff` (2 variants) |
| 8 to 15 | `swing` (8 variants) |
| 16 to 23 | `clash` (8 variants) |
| 24 | `lockup` |
| 25 to 28 | `blaster` (4 variants) |
| 29 | `font id` |
| 30 | `hum` |

The global track number of a sound is `(font - 1) * 30 + 29 + track`, with `font` counted from 1.

## Settings and the config menu

For how to use the menu and the web page, see [Configuration](Configuration).

**Persistence**

Settings are stored in flash with the `Preferences` library, in the namespace `Lightsaber`. They are read once in `setup()` and written when the menu is saved or when the web page is submitted.

| Key | Default | Notes |
| --- | ------- | ----- |
| `SoundFont` | 1 | 1 to 18 |
| `Volume` | 30 | 0 to 30 |
| `SwingSensitivity` | 1440 | 0 to 16000, in steps of 160 in the menu |
| `MainColor` | Silver blue | Colour enum |
| `ClashColor` | Red | Colour enum |
| `BlastColor` | Sky blue | Colour enum |
| `UserColor1` to `UserColor3` | Preset hex values | Only changed through the web page |

**Config menu**

The menu is entered with a long press of the secondary button while the saber is idle. The DFPlayer announces each item with a spoken sound.

| Item | Main button click | Secondary button click |
| ---- | ----------------- | ---------------------- |
| Sound font | Next font | Previous font |
| Volume | Louder | Quieter |
| Swing sensitivity | Increase value | Decrease value |
| Main colour | Next colour | Previous colour |
| Clash colour | Next colour | Previous colour |
| Blast colour | Next colour | Previous colour |
| Battery level | Only plays a spoken battery status | - |

- A long press of the main button moves to the next menu item.
- A long press of the secondary button saves and leaves the menu, and the boot sound plays again.

## Web configuration

- Started and stopped by a double click of the main button while the saber is idle.
- The ESP32 starts a Wi-Fi access point named `SaberWeb`, and a DNS server redirects all requests to the ESP32 so that the page opens like a captive portal.
- The page `SaberWeb.html` is served from LittleFS. This is why the LittleFS upload is needed during installation: see [Software: ESP32](Software-ESP32).
- The form is submitted to `/submit` as a GET request. The handler applies the values, saves them with `Preferences` and updates the DFPlayer volume.
- Besides the preset colours, the page can set the three user colours.
- While the web config is active the button LEDs are green.

## Hardware interface

All pins are defined in `pinConfig.h`.

| Function | GPIO |
| -------- | ---- |
| DFPlayer RX (ESP32 side) | 16 |
| DFPlayer TX (ESP32 side) | 17 |
| Main button | 32 |
| Main button RGB (red, green, blue) | 23, 19, 18 |
| Secondary button | 25 |
| Secondary button RGB (red, green, blue) | 13, 33, 26 |
| MPU6050 interrupt | 4 |
| MPU6050 I2C | Default `Wire` pins of the ESP32 core |
| Blade LED data | 5 |
| Crystal LED data | 27 |

Check the [Allowed ESP32 pins](https://github.com/PetervanderBurgt/ESP32_Lightsaber/blob/main/Allowed%20ESP32%20pins.png) image before moving a function to another pin.

## Libraries

See the list with versions in [Software: ESP32](Software-ESP32). In short: FastLED, OneButton, DFMiniMp3, MPU6050 and I2Cdev, Preferences, ESPAsyncWebServer, AsyncTCP and LittleFS.

## Debugging

- Debug output is printed over serial at 115200 baud through the `DEBUG_PRINT` and `DEBUG_PRINTLN` macros.
- Set `DISABLE_PRINT` to `1` in `pinConfig.h` to remove all debug output from the build.
- Set `print_stats` to `true` in the `.ino` file to print FreeRTOS run-time statistics every second.

## Extending the firmware

To add a new effect, for example a new blade animation:

1. Add a new value to `lightsaber_on_states` in `globalVariables.h`.
2. Add a trigger. For a button this goes in a callback in `buttons.cpp`, for motion in `MPU.cpp`. Return to `lightsaber_on_hum` afterwards.
3. Add a `case` in the `LEDCode()` switch in `LEDs.cpp`.
4. Add a `case` in the `DFPlayerCode()` switch in `DFPlayer.cpp` and, if it needs its own sound, a track in the sound font layout.
5. Add the duration to `pinConfig.h`.

To add a new setting, add it to `readConfig()` and `saveConfigMenu()` in `configMenu.cpp`, to the web handler in `SaberWeb.cpp`, and to a new menu state if it should be editable with the buttons.

## Known limitations

- Shared variables have no locking apart from `config_mutex` (see above).
- Ignition and retraction block the LED task while they run.
- All tasks share the same priority, so there is no strict priority order between them.
- The battery level menu item only plays a "nominal" sound. There is no measurement.
- If the MPU6050 is not found, the MPU task stops.
