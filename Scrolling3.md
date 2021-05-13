## Reference
* [The Ultimate Game Boy Talk (33c3) (From 32:07)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=1926s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/scrolling3  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling3/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling3/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling3/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o scroll3.gb main.o
rgbfix -v -p 0 scroll3.gb
```
* Result  
[![Learning Game Boy programming: Scrolling3](https://img.youtube.com/vi/QDDlF-TBJ5U/0.jpg)](https://www.youtube.com/watch?v=QDDlF-TBJ5U)