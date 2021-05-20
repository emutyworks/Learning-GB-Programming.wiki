*This program will not work properly with emulators other than Emulicious. We plan to fix it soon. :)

## Reference
* [The Ultimate Game Boy Talk (33c3) (From 41:01)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2460s) 
* [Pan Docs: Interrupts](https://gbdev.io/pandocs/#interrupts)
* [Dead C Scroll](https://github.com/BlitterObjectBob/DeadCScroll)  
An assembly tutorial for Game Boy showing how the scroll registers can be exploited to create some nice and interesting effects.

## Tools
* [Emulicious](https://emulicious.net/)  
Provides accurate emulation and includes powerful tools such as a profiler and source-level debugging for ASM and C via a VS Code debug adapter.

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/raster_scroll0.1  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.1/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.1/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.1/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o raster_scroll_test.gb main.o
rgbfix -v -p 0 raster_scroll_test.gb
```
* Result  
[![Learning Game Boy programming: raster_scroll0.1](https://img.youtube.com/vi/IJ1PhCnl0bQ/0.jpg)](https://www.youtube.com/watch?v=IJ1PhCnl0bQ)