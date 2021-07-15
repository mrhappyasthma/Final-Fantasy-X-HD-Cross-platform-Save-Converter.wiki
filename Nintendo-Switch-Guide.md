**_NOTE: If you are using a Nintendo Switch as your source or destination for your save file, you'll need to have a Switch running Custom Firmware (CFW). This is outside the scope of this article, so for more details, see https://switch.homebrew.guide/._**

## Table of Contents  
[Compatibility](#Compatibility)
- [Supported](#Supported)
- [Verified](#Verified)

[Extract save file from Nintendo Switch (to port to another console)](#extract-save-file-from-nintendo-switch-to-port-to-another-console)

[Copy the modified file to Nintendo Switch (from another console)](#copy-the-modified-file-to-nintendo-switch-from-another-console)

## Compatibility

### Supported 

This is the list of implemented save conversions, so far.


| Supported | Steam | PS3 | PS4 |  PS Vita | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| Nintendo Switch | YES | YES | NO | NO | NO |

### Verified

'Verified' means that I tried going to/from the console to confirm it worked.

| Supported  | Steam | PS3 | PS4 |  PS Vita | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| Nintendo Switch| NO | NO | NO | NO | NO |

## Extract save file from Nintendo Switch (to port to another console)

0. Launch FFX and get far enough in the story to make a save file. (If you don't already have one.)

1. Install [Checkpoint](https://github.com/FlagBrew/Checkpoint/releases) by downloading the latest `.nro` and putting it on your SD card in the `/switch` subdirectory.

2. Run `Checkpoint` and backup your FFX save.

3. Using FTP (such as [ftpd](https://github.com/mtheall/ftpd)) or by plugging your SD card into your computer, copy your save backup to your PC.

4. You will use the corresponding `ffx_ZZZ` file as the input for the software, where `ZZZ` is going to be the numbers from `001-999`. (The numbers correspond to the save slot location.)

5. Use these save file(s) as the inputs to the program.

## Copy the modified file to Nintendo Switch (from another console)

NOTE: If you are using a Nintendo Switch as your source or destination for your save file, you'll need to have a Switch running Custom Firmware (CFW).

Getting CFW on your Switch is outside the scope of this project. For more details, see [switch.homebrew.guide](https://switch.homebrew.guide/) for more info.

1. Launch FFX and get far enough in the story to make a save file. (If you don't already have one.)

2. Install [Checkpoint](https://github.com/FlagBrew/Checkpoint/releases) by downloading the latest `.nro` and putting it on your SD card in the `/switch` subdirectory.

3. If you haven't already created a Checkpoint backup, create one of the dummy save file from `step 1`.

4. Use FTP (such as [ftpd](https://github.com/mtheall/ftpd)) or by plugging your SD card into your computer, copy the save file to the `Checkpoint` subfolder for FFX. (For me, it was `/switch/Checkpoint/saves/0x0100BC300CB48000%20FINAL%20FANTASY%20X%20X-2%20HD%20Remaster/<folder_name_from_step_2>`).

5. Run `Checkpoint` and restore the save for FFX.