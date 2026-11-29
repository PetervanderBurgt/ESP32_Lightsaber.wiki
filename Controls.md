# Controls

[Home](Home) · [Using the Lightsaber](Using-the-Lightsaber)

The lightsaber has two buttons, the **main button** and the **secondary button**. What a button does depends on the state the saber is in, so this page is organised by state. For how to change settings, see also [Configuration](Configuration).

## Button basics

| Action | How |
| ------ | --- |
| **Click** | Press and release quickly |
| **Double click** | Two quick clicks in a row |
| **Long press** | Hold the button for about half a second or longer |

- Because the saber has to wait to see whether a second click follows, a single click reacts after a short delay (about 0.2 seconds). This is normal.
- A long press acts the moment the long press is recognised, not when you release the button. The one exception is lockup, which ends when you release the button.

## Button LED colours

Each button has a small RGB LED. Its colour tells you the state of the saber.

| Colour | State |
| ------ | ----- |
| Red | Saber off (and starting up) |
| Blue | Saber on |
| Green | Config menu, or web config active |

## The states of the saber

| State | How you get there | What it looks like |
| ----- | ----------------- | ------------------ |
| **Booting** | Switching the power on, or leaving the config menu | The boot sound plays. The crystal LED in the hilt lights up in the main colour |
| **Off** | After booting, or after retracting the blade | Blade dark, crystal LED lit, buttons red |
| **On** | Click the main button when off | Blade lit and humming, buttons blue |
| **Config menu** | Long press of the secondary button when off | Spoken menu, buttons green |
| **Web config** | Double click of the main button when off | Wi-Fi network `SaberWeb`, buttons green |

For the technical background, see the state machine in [Software Architecture](Software-Architecture#state-machine).

## Quick reference

| Action | Off | Web config | On (blade lit and humming) | Config menu |
| ------ | --- | ---------- | -------------------------- | ----------- |
| **Main click** | Switch the blade on | Nothing | Arm blaster | Next or higher value |
| **Main double click** | Start web config | Stop web config | Tip melt | Nothing |
| **Main long press** | Nothing | Nothing | Switch the blade off | Next menu item |
| **Secondary click** | Nothing | Nothing | Blaster deflect | Previous or lower value |
| **Secondary double click** | Nothing | Nothing | Arm lockup | Nothing |
| **Secondary long press** | Open config menu | Opens config menu (stop web config first) | Lockup, for as long as you hold | Save and exit |

> **Important:** the buttons only act on the **On** column while the blade is lit and resting. While the blade is igniting, retracting, or showing an effect (swing, clash, blaster, lockup, tip melt), button presses are ignored. Wait for the effect to end and try again.

## Off

After the boot sound the saber is off.

- **Click the main button** to switch the blade on. This only works after the boot sound has finished.
- **Double click the main button** to start the web config (see below).
- **Long press the secondary button** to open the config menu.

The main button does nothing while the boot sound is still playing. The secondary button's long press does work during the boot sound.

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

How easily a swing is detected depends on the swing sensitivity setting, see [Configuration](Configuration).

### Armed blaster and lockup

- Arming the blaster (main click) or lockup (secondary double click) does not give a signal. They stay armed until the next swing or clash.
- Blaster and lockup are used up when they trigger. Arm them again for each use.

### Switching off

**Long press the main button.** The blade retracts from the tip towards the hilt in about 0.8 seconds and the power-off sound plays. The saber is then **Off** again.

## Config menu

The config menu lets you change settings with the buttons. Each menu item is announced by a spoken sound, so you do not need to see anything.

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
| 1 | **Sound font** | Next font | Previous font | 18 fonts, and it wraps around. You hear the font's identification sound as a preview |
| 2 | **Volume** | Louder | Quieter | 0 to 30. The new volume is applied when you save and exit |
| 3 | **Swing sensitivity** | Higher value | Lower value | See the note below |
| 4 | **Main colour** | Next colour | Previous colour | The blade shows the colour live |
| 5 | **Clash colour** | Next colour | Previous colour | The blade shows the colour live |
| 6 | **Blast colour** | Next colour | Previous colour | The blade shows the colour live |
| 7 | **Battery level** | Nothing | Nothing | Only plays a spoken battery status. The saber does not measure the battery |

**Swing sensitivity:** the value is a threshold. A **higher** value means you need a **harder swing** before the swing effect triggers, and a **lower** value makes swings trigger more easily. In the menu the value moves in steps of 160, between 0 and 16000.

**Colours:** there are 17 preset colours, a rainbow mode and 3 user colours. The colour order is the same in all three colour items. The three user colours can only be set on the web page, see [Configuration](Configuration).

In the colour items the blade shows the colour while the saber is in the menu. Up and down sounds confirm each change.

## Web config

The web config lets you change all settings from a phone or computer.

1. With the saber off, **double click the main button**. The buttons turn green.
2. Connect your phone or computer to the Wi-Fi network `SaberWeb`.
3. The settings page opens like a captive portal. If it does not, open the page in a browser.
4. Change the settings and submit them.
5. When you are done, **double click the main button** again. The Wi-Fi network is switched off and the buttons turn red.

While the web config is active you cannot switch the blade on. Stop the web config first. Avoid opening the config menu while the web config is running.

The settings page is described in [Configuration](Configuration).

## Tips

- **Nothing happens when I press a button:** check the state. The main button needs the saber to be off and finished booting, or on with a resting blade. During effects, ignition and retraction the buttons are ignored.
- **Blaster or lockup did not trigger:** they are armed with a button press and then wait for a swing or a clash. Swing or tap the saber after arming.
- **Swings trigger too easily or not at all:** change the swing sensitivity, see above.
- **Changes in the config menu are gone:** they are only saved when you leave the menu with a long press of the secondary button.

---

Previous: [Using the Lightsaber](Using-the-Lightsaber) · Next: [Configuration](Configuration)
