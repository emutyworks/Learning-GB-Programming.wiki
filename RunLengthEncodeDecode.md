Run-length encode binary data with php and decode it with assembly code.

## Changes from rgbds v0.6.1 to v0.9.1
The code on this page assumed the use of rgbds [v0.6.1](https://github.com/gbdev/rgbds/releases/tag/v0.6.1). When using rgbds v0.9.1, please modify as follows.

*Please use this older version when assembling the source for this page. -> [hardware.inc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/refs/heads/main/car_game04/hardware.inc)

```
- Remove "-H" from options.
rgbasm -H -o main.o main.asm
-> rgbasm -o main.o main.asm

- Add DEF to the EQU declaration.
xxxxx EQU x
-> DEF xxxxx EQU x
```

## Reference
* [Run-length encoding](https://en.wikipedia.org/wiki/Run-length_encoding)
* [PackBits](https://en.wikipedia.org/wiki/PackBits)

## Change log
```
- Fixed a bug where data could not be decoded correctly.(main.asm)
- Fixed a bug where data could not be encoded correctly.(RunLengthEncoder.php)
```

## Run-length encoding
https://github.com/emutyworks/Learning-GB-Programming/tree/main/RunLengthEncodeDecode/RunLengthEncoder.php  
```
Usage:
php RunLengthEncoder.php <input filename(bin)> <output filename(compression)>

Example:
php RunLengthEncoder.php bg_tile0_1024.bin bg_tile0_compress.bin
```
|Compression example: Car Game|Compression data size|
|---|---|
|Tile Maps data|1024 bytes -> 260 bytes (26%)|
|Attributes data|1024 bytes -> 154 bytes (15%)|
|Sprites data|2048 bytes -> 634 bytes(31%)|
|Tiles data|2048 bytes -> 1377 bytes(67%)|
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/RunLengthEncodeDecode/encoding-2.png"> 

## Run-length decoding
https://github.com/emutyworks/Learning-GB-Programming/tree/main/RunLengthEncodeDecode/main.asm#L89C10-L89C10