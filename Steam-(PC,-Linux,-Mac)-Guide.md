## Table of Contents

[Compatibility](#Compatibility)
- [Supported](#Supported)
- [Verified](#Verified)

[Extracting saves from Steam (to port to another console)](#extracting-saves-from-steam-to-port-to-another-console)
- [Tools](#Tools)
- [Guide](#Guide)

[Encrypt and copy the save file to Steam (from another console)](#extracting-saves-from-steam-to-port-to-another-console)
- [Tools](#Tools-1)
- [Guide](#Guide-1)

## Compatibility

### Supported 

This is the list of implemented save conversions, so far.


| Supported | Nintendo Switch | PS3 |  PS4 | PS Vita | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| Steam | YES | YES | NO | YES | NO |

### Verified

'Verified' means that I tried going to/from the console to confirm it worked.

| Supported | Nintendo Switch | PS3 |  PS4 | PS Vita | Xbox One |
|-----------|-----------------|-------|-----|----------|----------|
| Steam | NO | NO | NO | NO | NO |

## Extracting saves from Steam (to port to another console)

### Tools

- None :)

### Guide

1. Locate your FFX [save location](https://www.pcgamingwiki.com/wiki/Final_Fantasy_X/X-2_HD_Remaster#Save_game_data_location) for your computer.

2. Take note of the file path to your `ffx_XXX` file, where `XXX` is the save slot number from `001-999` (e.g. `ffx_000`).

You can use these save file(s) as the inputs to the program.

## Encrypt and copy the save file to PS Vita (from another console)

### Tools

- None :)

### Guide

1. Locate your FFX [save location](https://www.pcgamingwiki.com/wiki/Final_Fantasy_X/X-2_HD_Remaster#Save_game_data_location) for your computer.

2. Rename the generated save file in the format `ffx_XXX` file, where `XXX` is the save location number from `001-999`. (For instance, rename it to `ffx_001` to make it the second save slot location.)

3. Copy this file to the save file location from step 0.

4. Load the save file on your PS3 (it may look weird, but this is normal).
    - See [Known Issues](https://github.com/mrhappyasthma/Final-Fantasy-X-HD-Cross-platform-Save-Converter/wiki/Known-Issues) for more details.

5. Use an in-game save point to save the game. (Either to a new save slot or overwriting the existing slot.) This will fix the weirdness.

And now you're done!