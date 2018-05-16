# Pyagb

Pyagb is python3 based toolkit for editing and managing Pokémon GBA romhacking projects. The main focus of the project is set to mapping. It also provides interfaces for conveniently interacting with rom files, especially images and can be used as a basis for future tool implementations.

## Why should I use pyagb?
Pyagb provides the pymap module which essentially is able to imitate most of the mapping functionality known from tools like Advance Map. However, in contrast to those tools, pymap is fully independent of any rom file. Instead it works on json files representing the maps and tilesets. This allows to include the mapping step itself into a pure makefile project and thus enabling pure makefile generation three Pokémon romhacking. This of course also comes with the disadvantage, that pymap is not able to interact with a rom and thus all mapping functionality is fully dependent on compiling and patching the map and tileset files. Pyagb provides scripts to compile any map or tileset file into ARM assembly which then can be compiled by using tools from [DevkitPro](https://sourceforge.net/projects/devkitpro/). When handled correctly this not only completely eradicates the mapping itself as an error source but also provides more versatile map design as e.g. script offsets can no easily be set to labels instead numerical constants.

## Can I export maps and tilesets from an existing rom into the pymap format?
Of course no one expects anybody to start their project from scratch again simply because a new mapping format is introduced. Therefore, of course, pyagb also contains modules for exporting maps and tilesets from an existing rom file into the pymap format.

## What are the downsides?
The main downside of using pymap mapping in your project is - and this only arguably is a downside at all - that you always need to compile and patch the maps into the rom either by hand (which I do not recommend at all) or using a makefile and e.g. the [Armips](https://github.com/Kingcom/armips) tool. Pyagb contains a script that automatically compiles all maps and inserts them into a desired rom but requires you to have [DevkitPro](https://sourceforge.net/projects/devkitpro/) and [Armips](https://github.com/Kingcom/armips) installed beforehand. 
The other major downside is the code itself. While I hope that everything is stable (I encourage you to report bugs or suggestions) the code itself is utter mess (at least for pymap). This project was originally intended to be just for my own use but I decided to publish this ugly thing since I was told that others might profit from it as well. Feel free to write your own GUI for the maps in any other language (the map format is plain json so it is quite easy to handle the map files) or improve / refractor the python source of pymap.

## Which functionality does pymap provide?
### Pymap
Mainly, of course, pymap consists of the pymap module which is responsible for mapping. A map is represented by a json file, as is a map tileset. The project itself is organized in a central project file which associates map and tileset files with symbols. Also external graphics such as tileset graphics are referenced by symbol and an external png file (which can be compiled using e.g. the grit tool of [DevkitPro](https://sourceforge.net/projects/devkitpro/).

### Constants
The second feature is the inclusion of central "constants" database. What do I mean when saying "constants"? Well for example pokemon names, items, map names, flags, variables - mainly all enumerations or mappings from strings to numerical values. Not only is pyagb able to organize those constants but also contains a script for automatically exporting C and Arm-Assembly headers for each of the constant sets included in the database. While pymap itself can use these constants as well the rest of your C or Assembly code might as well include the header files which can then be automatically generated at build time with the help of a makefile. However it is by no means necessary to use this functionality in order for pymap to run properly. 

### Python interface for GBA roms
Pymap of course also provides an python3 interface for GBA roms. This interface allows to modify and retrieve data, decompress source images and also export them into a 4bpp/8bpp png format.

### Strings
Ever wondered how to best include text into your makefile? The somewhat unusual string format of Pokémon roms makes the use of well known strings types in for example C and Assembly code infeasible. Pymap provides functionality to define your own string encoding and contains modules that can export strings from a rom file using this encoding. Furthermore tools to preprocess C and Assembly files in order to replace strings enclosed in a certain macro with their respective user defined encoding are part of the module. Thus one is able to easily incorporate custom string encodings into source code. Be aware however that the performance of the build process might suffer from this feature.

### Script export
Pyagb contains modules to export the well known overworld scripts from an existing rom file into assembly files. It uses macros to keep most of the syntax establishes by [XSE](https://hackromtools.altervista.org/xse/). The macro definitions can be exported automatically.







