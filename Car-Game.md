It's a game I'm currently developing, and I'll update it from time to time. :D

||Demo version ROM|
|---|---|
|Latest version|[car_game_v01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/car_game_v01.gbc)|

[![Learning Game Boy programming: Car Game Ver 0.1](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game  
```
rgbasm -o main.o main.asm
rgblink -o car_game.gbc main.o
rgbfix -v -p 0 -C car_game.gbc
```