*There is a bug, I will fix it next time. I uploaded it for your reference. :)  

## Reference
* [The Ultimate Game Boy Talk (33c3) (From 32:07)](https://www.youtube.com/watch?v=HyzD8pNlpwI&t=1926s) 
* [Pan Docs: Video Display](https://gbdev.io/pandocs/#video-display)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/collision0.5  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision0.5/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision0.5/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/collision0.5/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o collision_test.gb main.o
rgbfix -v -p 0 collision_test.gb
```
* Result  
[![Learning Game Boy programming: Collision0.5](https://img.youtube.com/vi/V8IXXc2M7Jk/0.jpg)](https://www.youtube.com/watch?v=V8IXXc2M7Jk)