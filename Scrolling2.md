## Reference
* [The Ultimate Game Boy Talk (33c3) (From 33:20)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2000s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)

## Tools
* [Emulicious](https://emulicious.net/)  
Provides accurate emulation and includes powerful tools such as a profiler and source-level debugging for ASM and C via a VS Code debug adapter.

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/scrolling2  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling2/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/scrolling2/tiles.bin)  
```
rgbasm -o main.o main.asm
rgblink -o scroll2.gb main.o
rgbfix -v -p 0 scroll2.gb
```
* Result  
[![Learning Game Boy programming: Scrolling2](https://img.youtube.com/vi/6mEqY7PqQEc/0.jpg)](https://www.youtube.com/watch?v=6mEqY7PqQEc)