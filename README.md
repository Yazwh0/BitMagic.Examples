# BitMagic Example Projects

A set of small projects, each showing a different part of [BitMagic](https://bitmagic.org). They're also on the website at [bitmagic.org/examples](https://bitmagic.org/examples/).

Most are ready to go: open the folder in VSCode and press `F5`. A few need some setup first, so check the example's readme.

Some examples pull in other repositories, so clone with submodules:

```sh
git clone --recurse-submodules https://github.com/Yazwh0/BitMagic.Examples.git
```

## [Hello World](HelloWorld/README.md)

An over engineered Hello World! Five different ways to print `HELLO WORLD!`, each using a different BitMagic feature.

## [Visibility](Visibility/README.md)

A small text library that keeps most of itself private, and exports an operand label so `main` can change what it prints.

## [Structs](Structs/README.md)

Four balls bouncing round the text screen, kept in an array of structs and walked with a struct pointer.

## [Native 65816](Native65816/README.md)

Six balls bouncing off the bottom of the screen, on a 65816 in native mode with 16 bit registers.

## [65816 Check](Native65816Check/README.md)

Checks the 65816 in a real X16 against the one in BitMagic's emulator, and shows what's different.

## [Data Generation](DataGeneration/README.md)

Uses C# to generate sine tables at compile time, then uses them to move a sprite around the screen.

## [NuGet](NuGet/README.md)

References a NuGet package from a `.bmasm` file, using StbImageSharp to load an image and convert it to the X16 palette as part of the build.

## [FX Cache](FX/Cache/README.md)

How to use VERA's FX cache to copy VRAM four bytes at a time.

## [FX Line Draw 4bpp](FX/LineDraw4bpp/README.md)

Draws a line in each direction with VERA FX's line draw helper, in 4bpp and 8bpp, to compare against hardware.

## [Command Line POC](CommandLinePoc/README.md)

A proof of concept for passing parameters to a machine code program from the BASIC prompt, demonstrated with a minimal `cat`.

## [ROM](Rom/README.md)

How to write your own ROM code with BitMagic, and how to debug the official X16Community ROM.

## [BitBench](https://github.com/Yazwh0/BitBench)

A proof of concept task switching and text based windowing system.

## [cc65 Library](Cc65Library/README.md)

Imports a library built with cc65 into a BitMagic project, using ZSMKit to play music.

## [ca65 Application](Ca65Application/readme.md)

A simple application written in ca65 and debugged in BitMagic using the `ld65` debug file.

## [Dream Tracker](Ca65DreamTracker/readme.md)

A much larger ca65 application: Dream Tracker, debugged in BitMagic.
