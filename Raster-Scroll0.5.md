*New version! Please check [[Raster Scroll1]]  

## Reference
* [The Ultimate Game Boy Talk (33c3) (From 41:01)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2460s) 
* [Pan Docs: Interrupts](https://gbdev.io/pandocs/Interrupts.html)
* [Dead C Scroll](https://github.com/BlitterObjectBob/DeadCScroll)  
An assembly tutorial for Game Boy showing how the scroll registers can be exploited to create some nice and interesting effects.

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/raster_scroll0.5  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.5/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.5/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.5/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o raster_scroll05.gb main.o
rgbfix -v -p 0 raster_scroll05.gb
```
* Demo version ROM: [raster_scroll05.gb](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/raster_scroll0.5/raster_scroll05.gb)  

* Result  
[![Learning Game Boy programming: raster_scroll0.5](https://img.youtube.com/vi/Btro4amDo2I/0.jpg)](https://www.youtube.com/watch?v=Btro4amDo2I)