This is a game for Game Boy Color that I am currently developing, and I will update it from time to time. :D

|Demo version ROM||
|---|---|
|[car_game_v02.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/car_game_v02.gbc)|Latest version|

[![Learning Game Boy programming: Car Game Ver 0.2](https://img.youtube.com/vi/rm2nI8JW7_c/0.jpg)](https://www.youtube.com/watch?v=rm2nI8JW7_c)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game  
```
rgbasm -o main.o main.asm
rgblink -o car_game.gbc main.o
rgbfix -v -p 0 -C car_game.gbc
```