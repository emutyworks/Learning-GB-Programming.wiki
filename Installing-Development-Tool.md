## Installing WSL2 and Ubuntu
* [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)  

## Installing RGBDS
RGBDS (Rednex Game Boy Development System) is a free assembler/linker package for the Game Boy and Game Boy Color. 
* [GitHub](https://github.com/gbdev/rgbds)  
* [Building RGBDS from source](https://rgbds.gbdev.io/install/source)  
https://rgbds.gbdev.io/docs/v0.5.2/  
https://github.com/gbdev/rgbds/releases/v0.5.2  
```
$ sudo apt-get update
$ sudo apt-get install pkg-config bison libpng-dev build-essential 

$ wget https://github.com/gbdev/rgbds/releases/download/v0.5.2/rgbds-0.5.2.tar.gz
$ tar -xvf rgbds-0.5.2.tar.gz
$ cd rgbds
$ make
$ sudo make install
```

## Installing Emulator
* [BGB](https://bgb.bircd.org/)  
BGB is a GameBoy emulator/debugger which runs on Windows and Wine. 
* [Emulicious](https://emulicious.net/)  
Provides accurate emulation and includes powerful tools such as a profiler and source-level debugging for ASM and C via a VS Code debug adapter.

## Installing VS Code 
* [VS Code](https://code.visualstudio.com/)
* [RGBDS Z80](https://marketplace.visualstudio.com/items?itemName=donaldhays.rgbds-z80)  
This extension provides support for the RGBDS flavor of the Game Boy's Z80 variant assembly language in Visual Studio Code.