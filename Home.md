I'm planning to develop a new car game for Game Boy in Assembly! :D  

|Demo version ROM|||
|---|---|---|
|[car_game04_v08-test04.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game04/rom/car_game04_v08-test04.gbc)|Smooth acceleration test.|[YouTube](https://www.youtube.com/watch?v=gCPEUsMrsQI)|
|[car_game04_v08-test03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game04/rom/car_game04_v08-test03.gbc)|Rival car position display test.|[YouTube](https://www.youtube.com/watch?v=bfiLc3nEqO8)|
|[car_game04_v07.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game04/rom/car_game04_v07.gbc)|Smooth curve drawing test.|[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game04) / [YouTube](https://www.youtube.com/watch?v=VO3be1o5pLc)|

[Ver 0.8-test04]  
Smooth acceleration and 1-pixel horizontal screen panning test.  
[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/gCPEUsMrsQI/sddefault.jpg)](https://www.youtube.com/watch?v=gCPEUsMrsQI)  

[Ver 0.8-test03]  
Generating data using Bresenham's algorithm at game startup. Smooth 1-pixel horizontal screen panning.   
[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/bfiLc3nEqO8/sddefault.jpg)](https://www.youtube.com/watch?v=bfiLc3nEqO8)  

***

* [Tweet](https://twitter.com/emutyworks/status/1603696734831525888) -> [X Highlights](https://twitter.com/emutyworks/highlights)

- Related project  
[[SoundEditor]]  
This is a tool to check the sound parameters to set in assembly code.  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  
[[RunLengthEncodeDecode]]  
Run-length encode binary data with php and decode it with assembly code.  
[GBAddClockCyclesTool](https://github.com/emutyworks/GBAddClockCyclesTool/wiki)  
This tool to add clock cycles of CPU (LR35902) to Game Boy assembly code.  
[GBCMapEditor](https://github.com/emutyworks/GBCMapEditor/wiki)  
Editor to Tile Maps for Game Boy Color.

## Changes from rgbds v0.6.1 to v0.9.1
The code on this page assumed the use of rgbds [v0.6.1](https://github.com/gbdev/rgbds/releases/tag/v0.6.1). When using rgbds v0.9.1, please modify as follows.

*Please use this older version when assembling the source for this page. -> [hardware.inc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/refs/heads/main/car_game04/hardware.inc)

```
- Remove "-H" from options.
rgbasm -H -o main.o main.asm
-> rgbasm -o main.o main.asm

- Add DEF to the EQU declaration.
xxxxx EQU x
-> DEF xxxxx EQU x
```

## Learning GB/GBC Programming
Learning Game Boy programming step by step. Let's start game programming with Assembly language. :D

* [[Documents to check first]]

||Demo version ROM|
|---|---|
|[[Move Speed Control]]|[download](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_speed_control/move_speed_control.gb)|
|[[Rotation of the object 3]] (GBC)|[download](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object3/rotation_object3.gbc)|

[![Learning Game Boy programming: move_speed_control](https://img.youtube.com/vi/X5ma4r0QYR4/hqdefault.jpg)](https://www.youtube.com/watch?v=X5ma4r0QYR4)

1. [[Installing Development Tool]]
2. [[Move Sprite]]
3. [[Scrolling1]]
4. [[Scrolling2]]
5. [[Scrolling3]]
6. [[Collision1]]
7. [[Raster Scroll1]]
8. [[Move Speed Control]]
9. [[Rotation of the object 1]]
10. [[Rotation of the object 2]]
11. [[Rotation of the object 3]] (GBC)
12. [[Direct BG Rendering Test 1]]

* [[Edit GBC data]]  
Edit GBC data with GBTD and GBMB.

* [[Creating Map Data]]  
Create map data with GBTD and GBMB.

* [[BGB Setting]]  
Register the color of GBTD to BGB.

* Programming Base File  
[hardware.inc](https://github.com/gbdev/hardware.inc)  
Standard include file containing Game Boy hardware definitions for use in RGBDS projects.  
*Please use this older version when assembling the source for this page. -> [hardware.inc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/refs/heads/main/car_game04/hardware.inc)

***

## Reference
* [gbdev](https://gbdev.io/)  
Game Boy Development community.
* [Pan Docs](https://gbdev.io/pandocs/)  
The single, most comprehensive technical reference to Game Boy available to the public. Corrected, updated and maintained by the community.  
https://problemkaputt.de/pandocs.htm
* [The Cycle-Accurate Game Boy Docs](https://github.com/AntonioND/giibiiadvance/blob/master/docs/TCAGBD.pdf)  
A precise documentation by AntonioND to make a cycle-accurate Game Boy emulator.
* [OAM DMA tutorial](https://gbdev.gg8.se/wiki/articles/OAM_DMA_tutorial)

### Assembly 
* [RGBDS (Rednex Game Boy Development System)](https://rgbds.gbdev.io/)  
RGBDS is a free assembler/linker package for the Game Boy and Game Boy Color.   
[GBZ80 CPU instruction set description](https://rgbds.gbdev.io/docs/v0.6.1/gbz80.7)
* [Pan Docs: Instruction Set](https://problemkaputt.de/pandocs.htm#cpuinstructionset)
* [CPU (LR35902) instruction set](http://www.cochoy.fr/gb-doc/gameboy-opcodes.html)

### Tools
* [BGB](https://bgb.bircd.org/)  
BGB is a GameBoy emulator/debugger which runs on Windows and Wine. 
* [Emulicious](https://emulicious.net/)  
Provides accurate emulation and includes powerful tools such as a profiler and source-level debugging for ASM and C via a VS Code debug adapter.
* [Gameboy Tile Designer (GBTD)](http://www.devrs.com/gb/hmgd/gbtd.html)  
With the Gameboy Tile Designer ("GBTD"), you can draw tiles which you can incorporate in your own Gameboy productions.
* [Gameboy Map Builder (GBMB)](http://www.devrs.com/gb/hmgd/gbmb.html)  
With the Gameboy Map Builder ("GBMB"), you can make maps which you can incorporate in your own Gameboy productions.
* [GameBoyColorPicker](https://github.com/xenophile127/GameBoyColorPicker)  
A color picker that runs on Super Game Boy, Game Boy Color, and Game Boy Advance.  
https://www.romhacking.net/homebrew/166/
* [Aseprite](https://aseprite.org/)  
Aseprite lets you create 2D animations for videogames. From sprites, to pixel-art, retro style graphics, and whatever you like about the 8-bit and 16-bit era.
* [DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers.  
[-DeflemaskGBVGM-](https://github.com/Pegmode/-DeflemaskGBVGM-)  
Custom Deflemask .vgm based playback engine for the Nintendo Game Boy. Now the official Deflemask ROM exporter.
* [HUGETracker](https://nickfa.ro/index.php/HUGETracker)  
hUGETracker is a music tracker program for the original Game Boy, focused on ease of use, compact output, and embeddability in homebrew Game Boy games.  
[fortISSimO](https://github.com/ISSOtm/fortISSimO)  
A speed- and size-focused Game Boy music driver, intended for use with hUGETracker.