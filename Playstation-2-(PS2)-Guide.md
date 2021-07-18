# Table of Contents

[Compatibility](#Compatibility)
- [Supported](#Supported)
- [Verified](#Verified)

[Extract PS2 Save File](#extract-ps2-save-file)
- [Digital PS2 save files (AR Max, CodeBreaker, nPort, XPort, Sharkport, etc.)](#digital-ps2-save-files-ar-max-codebreaker-nport-xport-sharkport-etc)
    - [Tools](#Tools)
    - [Guide](#Guide)
- [Playstation 2 Virtual Memory Card (e.g. from backwards compatible PS3 consoles)](#playstation-2-virtual-memory-card-eg-from-backwards-compatible-ps3-consoles)
    - [Tools](#Tools-1)
    - [Guide](#Guide-1)
- [Physical Memory Card](#physical-memory-card)
    - [Tools](#Tools-2)
    - [Guide](#Guide-2)

# Compatibility

**NOTE: Downgrading HD saves back to PS2 is not currently supported. It should theoretically be possible, but I don't have a good way to test it.**

## Supported 

This is the list of implemented save conversions, so far.

| Supported | PS2 |
|-----------|-----|
| Nintendo Switch | YES |
| Steam | YES |
| PS3 | YES |
| PS4 | NO |
| PS Vita | YES |
| Xbox One| NO |

## Verified

'Verified' means that I tried going to/from the console to confirm it worked.

| Supported | PS2 |
|-----------|-----|
| Nintendo Switch | NO |
| Steam | NO |
| PS3 | NO |
| PS4 | NO |
| PS Vita | YES |
| Xbox One| NO |

# Extract PS2 Save File

PS2 saves come in a ton of different formats. I'll cover a few of the most common kinds here:

## Digital PS2 save files (AR Max, CodeBreaker, nPort, XPort, Sharkport, etc.)

- If your save file is in one of these formats, then follow these instructions.
    - `.pws` (AR Max Cower Save)
    - `.max` (AR Max V2)
    - `.cbs` (Code Breaker Saves)
    - `.psu` (Memory Linker)
    - `.npo` (NPort)
    - `.spo` (Shark Port 1)
    - `.sps` (Shark Port 2)
    - `.md` (Shark Port)
    - `.p2m` (Xploder 4 Pro)
    - `.xpo` (X-Port 1)
    - `.xps` (X-Port 2)

### Tools

- [PS2 Save Builder](https://www.ps2savetools.com/download/ps2-save-builder/)

### Guide

1. Copy your save file to your PC.

2. Run `PS2 Save Builder` and open your save file.

3. You should see a list of files. There should be one that starts with `BISLPS` or `BASLUS`. Locate that file in the list.

4. Right-click on that file and select `Extract`.

5. Select a destination to save this extracted save to.

Now your file is ready to be used as an input to the program!

## Playstation 2 Virtual Memory Card (e.g. from backwards compatible PS3 consoles)

- If your save file is in the `.psv` format, then follow these instructions.

### Tools

- [PSV Exporter](https://gbatemp.net/download/psv-exporter.36488/)

### Guide

1. Copy your save file to your PC.

2. Run `PSV Exporter` and open your save file.

3. You should see a list of files. There should be one that starts with `BISLPS` or `BASLUS`. Locate that file in the list.

4. Right-click on that file and select `Extract File`.

5. Select a destination to save this extracted save to.

Now your file is ready to be used as an input to the program!

## Physical memory card

### Tools

- [Playstation 3 Memory Card Adapter](https://en.wikipedia.org/wiki/PlayStation_3_accessories#Memory_card_adapter)

### Guide

TODO

