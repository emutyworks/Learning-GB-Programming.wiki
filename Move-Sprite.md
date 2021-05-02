## Reference
* [The Ultimate Game Boy Talk (33c3) (From 33:56)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2036s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)
* [OAM DMA tutorial](https://gbdev.gg8.se/wiki/articles/OAM_DMA_tutorial)

## Tools
* [Gameboy Tile Designer (GBTD)](http://www.devrs.com/gb/hmgd/gbtd.html)  
With the Gameboy Tile Designer ("GBTD"), you can draw tiles which you can incorporate in your own Gameboy productions.

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/move_sprite  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_sprite/main.asm)  
[sprite.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_sprite/sprite.bin)  
```
rgbasm -o main.o main.asm
rgblink -o move_sprite.gb main.o
rgbfix -v -p 0 move_sprite.gb
```
* Result  
[![Learning GB Programming: Move Sprite](https://img.youtube.com/vi/fF2DH7ny2QY/0.jpg)](https://www.youtube.com/watch?v=fF2DH7ny2QY)