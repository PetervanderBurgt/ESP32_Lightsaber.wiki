# Controls

[Home](Home) · [Using the Lightsaber](Using-the-Lightsaber)

The lightsaber has two buttons, the **main button** and the **secondary button**. What a button does depends on the state the saber is in, so this page is organised by state. Changing settings is described separately in [Configuration](Configuration).

## Button basics

| Action | How |
| ------ | --- |
| **Click** | Press and release quickly |
| **Double click** | Two quick clicks in a row |
| **Long press** | Hold the button for about half a second or longer (400ms) |

- Because the saber has to wait to see whether a second click follows, a single click reacts after a short delay (about 0.2 seconds). This is normal.
- A long press acts the moment the long press is recognised, not when you release the button. The one exception is lockup, which ends when you release the button.

## Button LED colours

Each button has a small RGB LED. Its colour tells you the state of the saber.

| Colour | State |
| ------ | ----- |
| Red | Saber off (and starting up) |
| Blue | Saber on |
| Green | Config menu or web config active, see [Configuration](Configuration) |

## The states of the saber

| State | How you get there | What it looks like |
| ----- | ----------------- | ------------------ |
| **Booting** | Switching the power on, or leaving the config menu | The boot sound plays. The crystal LED in the hilt lights up in the main colour |
| **Off** | After booting, or after retracting the blade | Blade dark, crystal LED lit, buttons red |
| **On** | Click the main button when off | Blade lit and humming, buttons blue |
| **Config menu** | Long press of the secondary button when off | Spoken menu, buttons green. See [Configuration](Configuration#config-menu) |
| **Web config** | Double click of the main button when off | Wi-Fi network, buttons green. See [Configuration](Configuration#web-config) |

For the technical background, see the state machine in [Software Architecture](Software-Architecture#state-machine).

## Quick reference

| Action | Off | On (blade lit and humming) |
| ------ | --- | -------------------------- |
| **Main click** | Switch the blade on | Arm blaster |
| **Main double click** | Start web config | Tip melt |
| **Main long press** | Nothing | Switch the blade off |
| **Secondary click** | Nothing | Blaster deflect |
| **Secondary double click** | Nothing | Arm lockup |
| **Secondary long press** | Open config menu | Lockup, for as long as you hold |

> **Important:** the buttons only act on the **On** column while the blade is lit and resting. While the blade is igniting, retracting, or showing an effect (swing, clash, blaster, lockup, tip melt), button presses are ignored. Wait for the effect to end and try again.

While the config menu or the web config is active the buttons have other functions. These are described in [Configuration](Configuration).

## Off

After the boot sound the saber is off.

- **Click the main button** to switch the blade on. This only works after the boot sound has finished.
- **Double click the main button** to start the web config.
- **Long press the secondary button** to open the config menu.

The main button does nothing while the boot sound is still playing. The secondary button's long press does work during the boot sound.

See [Configuration](Configuration) for what the config menu and the web config can do.

## Switching on

Use the slide switch to turn the entire lightsaber on, the buttons should now light up red.
Click the main button. The blade ignites from the hilt upwards in about 0.8 seconds and the power-on sound plays. When the ignition is done the blade hums, and the saber is **On**.

## On

While the blade is lit and humming you can use the following controls and effects.

### Button effects

| Control | Effect | Duration |
| ------- | ------ | -------- |
| Secondary click | **Blaster deflect:** a short stretch of the blade lights up in the blast colour at a random place | 0.5 s |
| Main click, then swing | **Blaster deflect on a swing:** the main click arms the blaster, and the next swing triggers it instead of the normal swing effect | 0.5 s |
| Main double click | **Tip melt:** the end of the blade flickers white, in the clash colour and in the main colour | 4 s |
| Secondary long press | **Lockup:** the blade flickers with the clash colour and white | As long as you hold the button |
| Secondary double click, then clash | **Lockup on a clash:** the double click arms lockup, and the next clash triggers it | 4 s |

### Motion effects

These are triggered by the motion sensor, without pressing a button.

| Movement | Effect | Duration |
| -------- | ------ | -------- |
| **Swing** | Swing sound | 0.3 s |
| **Clash** (a hit or tap) | Clash sound and the blade flashes in the clash colour | 0.75 s |

How easily a swing is detected depends on the swing sensitivity setting, see [Configuration](Configuration#settings).

The colours used for the blade, clash and blaster effects can also be changed in [Configuration](Configuration#colours).

### Armed blaster and lockup

- Arming the blaster (main click) or lockup (secondary double click) does not give a signal. They stay armed until the next swing or clash.
- Blaster and lockup are used up when they trigger. Arm them again for each use.

### Switching off

**Long press the main button.** The blade retracts from the tip towards the hilt in about 0.8 seconds and the power-off sound plays. The saber is then **Off** again.

Use the slide switch to turn the entire lightsaber off; the buttons should now light turn off.

## Tips

- **Nothing happens when I press a button:** check the state. The main button needs the saber to be off and finished booting, or on with a resting blade. During effects, ignition and retraction the buttons are ignored.
- **Blaster or lockup did not trigger:** they are armed with a button press and then wait for a swing or a clash. Swing or tap the saber after arming.
- **Swings trigger too easily or not at all:** change the swing sensitivity, see [Configuration](Configuration#settings).

---

Previous: [Using the Lightsaber](Using-the-Lightsaber) · Next: [Configuration](Configuration)
