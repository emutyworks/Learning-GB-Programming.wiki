## Reference
* [The Ultimate Game Boy Talk (33c3) (From 32:07)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=1926s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/scrolling1  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling1/main.asm)  
[sprite.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling1/sprite.bin)  
[bg.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling1/bg.bin)  
```
rgbasm -o main.o main.asm
rgblink -o scroll1.gb main.o
rgbfix -v -p 0 scroll1.gb
```
* Result  
[![Learning Game Boy programming: Reading The Joypad](https://img.youtube.com/vi/MsKPfue_qmI/0.jpg)](https://www.youtube.com/watch?v=MsKPfue_qmI)