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

## Programming
Download this file.  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game04  
```
./a.sh main car_game04
```
*This was created using RGBDS v0.9.1.  
https://github.com/gbdev/rgbds/releases/v0.9.1

## Related project
[GBCMapEditor](https://github.com/emutyworks/GBCMapEditor/wiki)  
Editor to Tile Maps for Game Boy Color.  
[[SoundEditor]]  
This is a tool to check the sound parameters to set in assembly code.  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  
[[RunLengthEncodeDecode]]  
Run-length encode binary data with php and decode it with assembly code.  
[GBAddClockCyclesTool](https://github.com/emutyworks/GBAddClockCyclesTool/wiki)  
This tool to add clock cycles of CPU (LR35902) to Game Boy assembly code.  

# Archive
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

##
|Demo version ROM|||
|---|---|---|
|[car_game_v047-test01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v047-test01.gbc)|Adjusted road surface drawing.|[YouTube](https://www.youtube.com/watch?v=jLoUsNYcYbQ)|
|[car_game_v046.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v046.gbc)||[YouTube](https://www.youtube.com/watch?v=atH6pyrrEwA) / [Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game03)|

[← Ver 0.46 | Ver 0.47-test01 →]  
[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/jLoUsNYcYbQ/sddefault.jpg)](https://www.youtube.com/watch?v=jLoUsNYcYbQ)  

[Ver 0.46]
- Changed the acceleration of rival cars.
- Adjusted road surface drawing.
- Changed road width.

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/atH6pyrrEwA/sddefault.jpg)](https://www.youtube.com/watch?v=atH6pyrrEwA)  

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game03  
```
rgbasm -o main.o main.asm
rgblink -t -o car_game03.gbc main.o
rgbfix -v -p 0 -C car_game03.gbc
```

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v031.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v031.gbc)|Sprite and BG priority test 2! :D||
|[car_game_v029.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v029.gbc)|Collision detection test 2.|[YouTube](https://www.youtube.com/watch?v=0ahXaAyaYtg)|
|[car_game_v028.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v028.gbc)|Collision detection test.|[YouTube](https://www.youtube.com/watch?v=nRyN0mVTkmk)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/w3MzMFB90wY/sddefault.jpg)](https://www.youtube.com/watch?v=w3MzMFB90wY)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game02  
```
rgbasm -o main.o main.asm
rgblink -o car_game02.gbc main.o
rgbfix -v -p 0 -C car_game02.gbc
```

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v020.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v020.gbc)|Collision detection test3, improved drawing process! :D||
|[car_game_v019.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v019.gbc)|Collision detection test2, Add enemy car.|[YouTube](https://www.youtube.com/watch?v=W31UBJJxOTk)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/niJlt-AJZ54/sddefault.jpg)](https://www.youtube.com/watch?v=niJlt-AJZ54)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game01  
```
rgbasm -o main.o main.asm
rgblink -o car_game01.gbc main.o
rgbfix -v -p 0 -C car_game01.gbc
```

## Compress Map Editor for Car Game
```
[Change log]
- Supported editing 32 tiles.
- Supported copy Map Part.
- Supported reverse Map Table order.
- Supported editing for 4 maps (32x2x2).
```
Demo:  
https://emutyworks.github.io/Learning-GB-Programming/map_editor/  

[![Learning Game Boy programming: Compress Map Editor for Car Game](https://img.youtube.com/vi/_GRp_rZ686Q/0.jpg)](https://www.youtube.com/watch?v=_GRp_rZ686Q)

Compressed road data: Total 10 bytes per row *Compressed road data into quarters! :D  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/car_game01/compressed_road_data-2.png">

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v011.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/rom/car_game_v011.gbc)|Collision detection processing test! :D||
|[car_game_v010.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/rom/car_game_v010.gbc)|Updated Sound Driver, Scroll synchronization test for multiple sprites.|[YouTube](https://www.youtube.com/watch?v=ZdQyZTt1Hr8)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/xDAO1SjnJyc/sddefault.jpg)](https://www.youtube.com/watch?v=xDAO1SjnJyc)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game  
```
rgbasm -o main.o main.asm
rgblink -o car_game.gbc main.o
rgbfix -v -p 0 -C car_game.gbc
```

## Collision detection processing
Calculate Collision detection data address from the sprite position.  
[collision.xlsx](https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/collision/collision.xlsx)

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/collision/collision.png"> 
