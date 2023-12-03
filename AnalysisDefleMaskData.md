Decompressed and display a .DMF file compressed with zlib. Tools being developed for Game Boy. :D  

[Analysis result sample](https://github.com/emutyworks/Learning-GB-Programming/wiki/AnalysisDefleMaskData-Sample)

## Plans
```
- I plan to develop a low-performance, lightweight sound driver for Game Boy. :D
```

## Source
https://github.com/emutyworks/Learning-GB-Programming/tree/main/AnalysisDefleMaskData
```
Usage:
php AnalysisDefleMaskData.php <input filename(dmf)> <output filename(bin)>

Example:
php AnalysisDefleMaskData.php test.dmf test.bin
```

Specs for DMF (DefleMask Module Format, for DefleMask v1.0.0 and above)  
https://www.deflemask.com/DMF_SPECS.txt

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/AnalysisDefleMaskData-1.png">

## Tools
* [DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers.   