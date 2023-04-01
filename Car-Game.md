This is a game for Game Boy Color that I am currently developing in Assembly language. :D

## Compress Map Editor
```
[Change log]
- Supported editing 32 tiles.
- Supported copy Map Part.
- Supported reverse Map Table order.
- Supported editing for 4 maps (32x2x2).
```
Demo:  
https://emutyworks.github.io/Learning-GB-Programming/map_editor/  

[![Learning Game Boy programming: Compress Map Editor for Car Game](https://img.youtube.com/vi/ScssKl34y-U/0.jpg)](https://www.youtube.com/watch?v=ScssKl34y-U)

Compressed road data: Total 10 bytes per row *Compressed road data into quarters! :D  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/car_game01/compressed_road_data-2.png">

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v015-2.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v015-2.gbc)|Fixed map data drawing||
|[car_game_v015.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v015.gbc)|Scroll Test 4 :D||
|[car_game_v014.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v014.gbc)|Scroll Test 3, Compressed road data into quarters! :D|[YouTube](https://www.youtube.com/watch?v=js0z7bjf9l0)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/cXzxCABXh94/0.jpg)](https://www.youtube.com/watch?v=cXzxCABXh94)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game01  
```
rgbasm -o main.o main.asm
rgblink -o car_game01.gbc main.o
rgbfix -v -p 0 -C car_game01.gbc
```

# Archive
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
