* Read this and run it.  
[GB ASM Programming Tutorial: Hello World!](https://eldred.fr/gb-asm-tutorial/hello-world.html)
* Screen capture of result.  
<a href="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/wiki/Learning-GB-Programming/HelloWorld.png"><img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/wiki/Learning-GB-Programming/HelloWorld.png" width="700"></a>

## Shell Script
Save as filename "a.sh".  
Example: ./a.sh main hello-world
```
#!/bin/sh

if [ -z "$2" ] 
then
  echo "Usage: ./a.sh <.asm filename> <.gb filename>"
fi 

rgbasm -o $1.o $1.asm
rgblink -o $2.gb $1.o
rgbfix -v -p 0 $2.gb
```