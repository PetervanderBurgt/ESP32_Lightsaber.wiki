# How to Add MP3 Sound Files to an ESP32_Lightsaber SD Card
[Back to Software](./Software)

Use this guide to prepare an SD card and load sound files for your
ESP32_Lightsaber device.

**Before you begin:** Back up anything you want to keep from the SD
card. Formatting the card will erase its contents.

## What you need

-   An SD card supported by your ESP32_Lightsaber hardware.
-   A computer with an SD card reader.
-   The default ESP32_Lightsaber sound/configuration files.
-   One or more prepared sound-font folders.
-   A jukebox folder, if you use the jukebox feature.

## 1. Prepare your sound files

First, organise your sound files on your computer.

Each sound font must be stored in its own folder. A sound font uses
sound files for categories such as:

-   `boot`
-   `poweron` --- ignition
-   `poweroff` --- extinguish
-   `swing`
-   `clash`
-   `lockup`
-   `blaster`
-   `font id`
-   `hum`

A sound font can contain up to 8 swing sounds, up to 8 clash sounds, and
up to 4 blaster sounds.

Make sure the files use the expected names and numbering. If you are
creating your own sound font, use a known-working ESP32_Lightsaber sound font
as a template.

### Check the audio files

Do not assume that every MP3 file will work just because it has an
`.mp3` extension. Use sound files prepared for ESP32_Lightsaber and keep to
the expected file names and numbering.

If your sound font is not already prepared for ESP32_Lightsaber, convert it
with the SoundFontConverter tool and follow its sound-font preparation
instructions.

**Note:** No specific MP3 bitrate, sample rate, or channel settings are
listed here. If a sound does not play, check the audio format against a
known-working sound font or the documentation for your hardware and
software version.

## 2. Arrange the folders

Create a working folder on your computer containing the items you want
to transfer.

Prepare the folders in this order:

1.  **Config sounds:** Use the config-sounds folder from the default
    ESP32_Lightsaber package.
2.  **Jukebox:** Add this folder only if you use the jukebox feature and
    have configured its files in `Soundfont.h`.
3.  **Sound fonts:** Put each sound font in its own folder. Add as many
    sound fonts as you need.

For example:

``` text
SD-card-preparation/
├── config-sounds/
├── jukebox/                 (optional)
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

This is an example of how to organise the folders. Keep the actual
folder and file names supplied with your ESP32_Lightsaber package and sound
fonts. Do not rename files unless you know that the configuration
supports it.

## 3. Format the SD card

1.  Insert the SD card into your computer.
2.  Make sure you have backed up any files you want to keep.
3.  Download and open the [SD Memory Card
    Formatter](https://www.sdcard.org/downloads/formatter/).
4.  Select the correct SD card.
5.  Format the card.
6.  When formatting is complete, open the SD card in your computer's
    file manager.

**Warning:** Double-check that you have selected the SD card, not
another drive. Formatting erases the selected card.

## 4. Transfer the folders

Add the folders to the SD card in this exact order. **Drag each folder
onto the SD card; do not use copy and paste.**

1.  Drag the **config-sounds** folder onto the SD card.
2.  Wait for the transfer to finish.
3.  If you use the jukebox feature, drag the **jukebox** folder onto the
    card.
4.  Wait for the transfer to finish.
5.  Drag each **sound-font folder** onto the card, one at a time, in the
    order you want the sound fonts to appear.
6.  Wait until all transfers have finished.

Do not rename or rearrange the files after transferring them.

## 5. Eject the SD card and test it

1.  Use your computer's **Eject** or **Safely Remove** option.
2.  Remove the SD card from the computer.
3.  Insert it into your ESP32_Lightsaber device.
4.  Power on the device.
5.  Test the sound effects.

If the sounds do not work, check the following:

-   The config-sounds folder came from the default ESP32_Lightsaber package.
-   Every sound font is in its own folder.
-   The sound files have the expected names and numbering.
-   The audio files are in a compatible format.
-   The jukebox folder is included only if jukebox support is
    configured.

## 6. Change the contents of the SD card

Whenever you want to change the SD card contents, reformat the card and
repeat the entire preparation and transfer procedure. Do not simply add,
remove, or replace individual files on a card that has already been
prepared.

------------------------------------------------------------------------

## Credits and references

This procedure is based on the FX-SaberOS project documentation:

-   [FX-SaberOS --- Prepare SD
    Card](https://github.com/Protonerd/FX-SaberOS/wiki/Prepare-SD-Card)
-   [FX-SaberOS --- Preparing
    Sounds](https://github.com/Protonerd/FX-SaberOS/wiki/Preparing-Sounds)

SD card formatting utility: [SD Memory Card Formatter --- SD
Association](https://www.sdcard.org/downloads/formatter/).
