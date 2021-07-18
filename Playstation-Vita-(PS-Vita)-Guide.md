## Table of Contents  
[Compatibility](#Compatibility)
- [Supported](#Supported)
- [Verified](#Verified)

[Extracting saves from the PS Vita (to port to another console)](#extracting-saves-from-the-ps-vita-to-port-to-another-console)
- [Tools](#Tools)
- [Guide](#Guide)

[Encrypt and copy the save file to PS3 (from another console)](#encrypt-and-copy-the-save-file-to-ps3-from-another-console)
- [Tools](#Tools-1)
- [Guide](#Guide-1)

## Compatibility

### Supported 

This is the list of implemented save conversions, so far.


| Supported | Nintendo Switch | Steam | PS3 |  PS4 | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| PS Vita | YES | YES | YES | NO | NO |

### Verified

'Verified' means that I tried going to/from the console to confirm it worked.

| Supported | Nintendo Switch | Steam | PS3 |  PS4 | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| PS Vita | NO | NO | NO | NO | NO |

## Extracting saves from the PS Vita (to port to another console)

### Tools

- Custom Firmware on your PS Vita (See [vita.hacks.guide](https://vita.hacks.guide/) for more details)
    - Vita Shell (You likely already installed this as part of the guide above, but otherwise the `VPK` can be downloaded [here](https://github.com/TheOfficialFloW/VitaShell).)

### Guide

### Extract your save file from PS Vita

_NOTE: This requires Custom Firmware (CFW) running on the Vita._

1. Open `Vita Shell` and navigate to 'ux0:user/00/savedata/'.

2. Press `Triangle` over the `PCSE00293/` folder and select `Open decrypted`.

3. Move the cursor to the save file that you want to extract and press `Triangle` and `Copy` the file.
    - (The save files are numbered from `0000` to `0999`. The ormat is `dataXXXX.bin`, where `XXXX` is one of the numbers. For example, `data0001.bin` corresponds to the second game save.)

4. Navigate somewhere outside of the current folder, which as the root of `ux0:` and press `Triangle` to paste the (now decrypted) save.

5. Using FTP (from `Vita Shell`) or by plugging your console in to your computer using USB, copy this (decrypted) save file to your PC.
    - (NOTE: It's important to follow steps 2-4 to create a decrypted copy of the save. Trying to move the original file directly to your computer will move the encrypted version, which cannot be converted between consoles.)

This save file can now be used as the input to the program, since it's already decrypted.

## Encrypt and copy the save file to PS3 (from another console)

### Tools

- Custom Firmware on your PS Vita (See https://vita.hacks.guide/ for more details)
    - Vita Shell (You likely already installed this as part of the guide above, but otherwise the `VPK` can be downloaded [here](https://github.com/TheOfficialFloW/VitaShell).)

### Guide

TODO: finish this section

1. Use a tool such as 'Bruteforce Sava Data to encrypt the SAVES file.

2. Use a USB flashdrive to copy the encrypted PS3 folder back to the device.

3. Load the save file on your PS3 (it may look weird, but this is normal). See [Known Issues](https://github.com/mrhappyasthma/Final-Fantasy-X-HD-Cross-platform-Save-Converter/wiki/Known-Issues) for more details.

4. Use an in-game save point to save the game. (Either to a new save slot or overwriting the existing slot.) This will fix the weirdness.