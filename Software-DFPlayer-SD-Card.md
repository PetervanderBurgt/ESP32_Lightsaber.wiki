# Software: DFPlayer Mini SD Card

[Home](Home) · [Building the Lightsaber](Building-the-Lightsaber)

This page explains how to prepare the SD card and load the sound files for the DFPlayer Mini.

> **Back up anything you want to keep.** Formatting erases the card.

## What you need

- An **original** DFPlayer Mini (clones do not work)
- A micro SD card (the DFPlayer Mini supports FAT32 cards up to 32 GB)
- A computer with an SD card reader
- The default sound and config files from the [`DF_Player_mini_sounds`](https://github.com/PetervanderBurgt/ESP32_Lightsaber/tree/main/DF_Player_mini_sounds) folder
- One or more sound font folders

## 1. Prepare your sound files

Each sound font must be in its own folder. A sound font uses sound files for these categories:

| Category | Purpose |
| -------- | ------- |
| `boot` | Boot sound (1 sound) |
| `poweron` | Ignition (4 sounds) |
| `poweroff` | Extinguish (2 sounds) |
| `hum` | Idle hum (1 sound) |
| `swing` | Swing (8 sounds) |
| `clash` | Clash (8 sounds) |
| `blaster` | Blaster (4 sounds) |
| `lockup` | Lockup (1 sound) |
| `font id` | Announces the sound font (1 sound) |

Keep the file names and numbering that come with the sound font. If you are creating your own, use a known-working sound font as a template.

**Check the audio files**

A file with an `.mp3` extension is not guaranteed to work. Use sound files prepared for this project and keep to the expected names and numbering. If your sound font is not prepared yet, convert it with the SoundFontConverter tool and follow its instructions.

No specific MP3 bitrate, sample rate or channel settings are documented here. If a sound does not play, compare the format with a known-working sound font.

## 2. Arrange the folders on your computer

Create a working folder and add:

1. **Config sounds**: the `config-sounds` folder from the default package. Used for the configuration menu.
2. **Sound fonts**: each in its own folder, up to 18 fonts.

```text
SD-card-preparation/
├── config-sounds/
├── SoundFont-1/
│   ├── boot...
│   ├── poweron...
│   ├── poweroff...
│   ├── swing...
│   ├── clash...
│   ├── lockup...
│   ├── blaster...
│   ├── font id...
│   └── hum...
└── SoundFont-2/
    └── ...
```

Do not rename files or folders unless you know the configuration supports it.

## 3. Format the SD card

1. Insert the SD card in your computer.
2. Download and open the [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/).
3. Select the correct card.
4. Format it.

> **Double-check that you selected the SD card and not another drive.**

## 4. Copy the folders to the card

The order matters, because the DFPlayer identifies files by the order in which they were written to the card. **Drag each folder onto the card. Do not use copy and paste.**

1. Drag the **config-sounds** folder onto the card and wait for it to finish.
2. Drag each **sound font folder** onto the card, one at a time, in the order you want them to appear. Wait for each one to finish.

Do not rename or rearrange files after copying them.

## 5. Eject and test

1. Use **Eject** or **Safely Remove** in your operating system.
2. Insert the card in the lightsaber.
3. Power on and test the sounds.

If sounds do not work, check that:

- the `config-sounds` folder comes from the default package
- every sound font is in its own folder
- the files have the expected names and numbering
- the audio files are in a compatible format
- the DFPlayer is an original, not a clone

See also [Troubleshooting](Troubleshooting).

## 6. Changing the card contents later

To change anything, **reformat the card and repeat the whole procedure**. Do not add, remove or replace individual files on a card that was already prepared, because that changes the file order.

## Credits and references

The sounds and this procedure are based on the FX-SaberOS project:

- [FX-SaberOS: Prepare SD Card](https://github.com/Protonerd/FX-SaberOS/wiki/Prepare-SD-Card)
- [FX-SaberOS: Preparing Sounds](https://github.com/Protonerd/FX-SaberOS/wiki/Preparing-Sounds)
- [SD Memory Card Formatter (SD Association)](https://www.sdcard.org/downloads/formatter/)

---

Previous: [Software: MPU6050 Calibration](Software-MPU-Calibration) · Next: [Software: ESP32](Software-ESP32)
