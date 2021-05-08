## Reference
* [The Ultimate Game Boy Talk (33c3) (From 34:42)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2082s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)
* Calculate memory address from X/Y potiton.  
<a href="https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision1/CalculateMemoryAddressFromXY.png"><img src="https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision1/CalculateMemoryAddressFromXY.png" width="700"></a>

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/collision1  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision1/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision1/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision1/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o collision1.gb main.o
rgbfix -v -p 0 collision1.gb
```
* Result  
[![Learning Game Boy programming: Collision1](https://img.youtube.com/vi/wTaMioX5Ark/0.jpg)](https://www.youtube.com/watch?v=wTaMioX5Ark)