## Reference
* [三角関数と弾幕 (Trigonometric functions and barrage)](https://codeknowledge.livedoor.blog/archives/12749420.html)
* [Z80 固定小数と三角関数 (Z80 Fixed decimals and trigonometric functions)](https://codeknowledge.livedoor.blog/archives/12907986.html)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/rotation_object1  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object1/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object1/tiles.bin)  
```
rgbasm -o main.o main.asm
rgblink -o rotation_object1.gb main.o
rgbfix -v -p 0 rotation_object1.gb
```
* Demo version ROM: [rotation_object1.gb](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object1/rotation_object1.gb)  

* Result  
[![Learning Game Boy programming: Rotation of the object 1](https://img.youtube.com/vi/HT9dkaTyiow/0.jpg)](https://www.youtube.com/watch?v=HT9dkaTyiow)