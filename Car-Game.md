This is a game for Game Boy Color that I am currently developing in Assembly language. :D

## Compress Map Editor  
Compress Map Editor for Car Game has updated.  
*Supports editing 32 tiles! :D    

Demo:  
https://emutyworks.github.io/Learning-GB-Programming/map_editor/  

<img src="https://pbs.twimg.com/media/FsTdi7YaMAA3diD?format=png&name=small">

[![Learning Game Boy programming: Compress Map Editor for Car Game](https://img.youtube.com/vi/Sn4o4TxZ0gs/0.jpg)](https://www.youtube.com/watch?v=Sn4o4TxZ0gs)

Compressed road data: Total 10 bytes per row *Compressed road data into quarters! :D  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/car_game01/compressed_road_data-2.png">

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v014.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v014.gbc)|Scroll Test 3, Compressed road data into quarters! :D||
|[car_game_v013.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v013.gbc)|Scroll Test 2, Compressed road data! :D||
|[car_game_v012.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game01/rom/car_game_v012.gbc)|Scroll Test. :D|[YouTube](https://www.youtube.com/watch?v=Mts6ODB4lCM)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/js0z7bjf9l0/0.jpg)](https://www.youtube.com/watch?v=js0z7bjf9l0)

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
