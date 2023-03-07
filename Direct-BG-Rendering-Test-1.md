A test that directly rewrites the background data. :D

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/DirectBgRenderingTest1  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/DirectBgRenderingTest1/main.asm)  
```
rgbasm -o main.o main.asm
rgblink -o DirectBgRenderingTest1.gbc main.o
rgbfix -v -p 0 -C DirectBgRenderingTest1.gbc
```
* Demo version ROM: [DirectBgRenderingTest1.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/DirectBgRenderingTest1/DirectBgRenderingTest1.gbc)  

* Result  
The video has dropped frames, but the ROM file works smoothly.  
[![Learning Game Boy programming: Direct BG Rendering Test 1](https://img.youtube.com/vi/XrLUN19dXDI/0.jpg)](https://www.youtube.com/watch?v=XrLUN19dXDI)