This is a game for Game Boy Color that I am currently developing in Assembly language. :D

|Demo version ROM|Notes||
|---|---|---|
|[car_game_v010.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/rom/car_game_v010.gbc)|Updated Sound Driver, Scroll synchronization test for multiple sprites! :D||
|[car_game_v09.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/rom/car_game_v09.gbc)|Updated Sound Driver, Added Wave duty change function! :D|[YouTube](https://www.youtube.com/watch?v=iTmc6xH28FM)|

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/ZdQyZTt1Hr8/0.jpg)](https://www.youtube.com/watch?v=ZdQyZTt1Hr8)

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
