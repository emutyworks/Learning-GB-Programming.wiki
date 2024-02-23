This is a Game Boy game currently developing in Assembly language.

- Related project  
[[SoundEditor]]  
This is a tool to check the sound parameters to set in assembly code.  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  
[GBCMapEditor](https://github.com/emutyworks/GBCMapEditor/wiki)  
Editor to Tile Maps for Game Boy Color.  
[[RunLengthEncodeDecode]]  
Run-length encode binary data with php and decode it with assembly code.  
[GBAddClockCyclesTool](https://github.com/emutyworks/GBAddClockCyclesTool/wiki)  
This tool to add clock cycles of CPU (LR35902) to Game Boy assembly code.  

##
[Change log]
- [Compressed data with run-length encoding.](https://github.com/emutyworks/Learning-GB-Programming/wiki/RunLengthEncodeDecode)
- Added Lap time.
- Updated rival car counter.

|Demo version ROM|||
|---|---|---|
|[car_game_v045-test03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v045-test03.gbc)|Color change test! :D|[YouTube](https://www.youtube.com/watch?v=A1G24KCQv3I)|
|[car_game_v045-test02.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v045-test02.gbc)|Screen effect test 2.|[YouTube](https://www.youtube.com/watch?v=KihbLH6dYXg)|
|[car_game_v045-test01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v045-test01.gbc)|Screen effect test.|[YouTube](https://www.youtube.com/watch?v=kE0JRpnATXo)|
|[car_game_v044.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game03/rom/car_game_v044.gbc)||[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game03) / [YouTube](https://www.youtube.com/watch?v=nawXbR_-l2Q)|

[Ver 0.45-test03]  
[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/A1G24KCQv3I/0.jpg)](https://www.youtube.com/watch?v=A1G24KCQv3I)  

[Ver 0.45-test02]  
[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/KihbLH6dYXg/0.jpg)](https://www.youtube.com/watch?v=KihbLH6dYXg)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game03  
```
rgbasm -H -o main.o main.asm
rgblink -t -o car_game03.gbc main.o
rgbfix -v -p 0 -C car_game03.gbc
```

# Archive
|Demo version ROM|Notes||
|---|---|---|
|[car_game_v031.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v031.gbc)|Sprite and BG priority test 2! :D||
|[car_game_v029.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v029.gbc)|Collision detection test 2.|[YouTube](https://www.youtube.com/watch?v=0ahXaAyaYtg)|
|[car_game_v028.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game02/rom/car_game_v028.gbc)|Collision detection test.|[YouTube](https://www.youtube.com/watch?v=nRyN0mVTkmk)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/w3MzMFB90wY/0.jpg)](https://www.youtube.com/watch?v=w3MzMFB90wY)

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

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/niJlt-AJZ54/0.jpg)](https://www.youtube.com/watch?v=niJlt-AJZ54)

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

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/xDAO1SjnJyc/0.jpg)](https://www.youtube.com/watch?v=xDAO1SjnJyc)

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
