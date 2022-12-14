This is a game for Game Boy Color that I am currently developing in Assembly language. :D

|Demo version ROM||
|---|---|
|[car_game_v06.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/car_game/rom/car_game_v06.gbc)|Shadow drawing and sprite fast drawing test.|

It displays while rewriting multiple sprite data. It will be displayed correctly overlapping on the actual device.  
<a href="https://twitter.com/emutyworks/status/1603108267391012864"><img src="https://pbs.twimg.com/media/Fj9g-G2VEAA8EUR?format=jpg&name=small" width="500"></a><br>

<a href="https://twitter.com/emutyworks/status/1603108267391012864"><img src="https://pbs.twimg.com/media/Fj9g_KtUcAEWDnD?format=png&name=small" width="300"></a>
<a href="https://twitter.com/emutyworks/status/1603108267391012864"><img src="https://pbs.twimg.com/media/Fj9g_75UAAAwlDk?format=png&name=small" width="300"></a>

[![Learning Game Boy programming: Car Game](https://img.youtube.com/vi/uEQOJy9g-sg/0.jpg)](https://www.youtube.com/watch?v=uEQOJy9g-sg)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game  
```
rgbasm -o main.o main.asm
rgblink -o car_game.gbc main.o
rgbfix -v -p 0 -C car_game.gbc
```

## Sound Tool
* [DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers.