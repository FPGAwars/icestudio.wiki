![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-github.svg)

# Welcome to Icestudio Documentation wiki!

Digital Design for OpenSource FPGAs made easy: [icestudio.io](https://icestudio.io/)  

## Introduction

Icestudio is a design tool focused on **new comers** to the FPGA world  

* **Step 1**: Draw your circuit

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Readme/draw-two-leds-0.12.0-default-.gif)


* **Step 2**: Upload it to your favorite OpenSource FPGA board 


![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Readme/upload-two-leds-0.12.0-default-.gif)

* **Step 3**: Done! 😀️

Icestudio generates **Verilog files** from your **visual circuits**, build the **Bitstream** automatically and **upload** it to your FPGA board. This process is done **using only Opensource Tools** (Thanks to the [Symbiflow project](https://symbiflow.github.io/))

## Getting Started

* [Installation](https://github.com/FPGAwars/icestudio/wiki/Installation)  

## Collections

The **collections** are a groups of folders containing **blocks**, **examples**, **translations** and **images** compressed into a **.ZIP file**. You can learn more about their organization on this wiki section: [Organization of the collections](#organization-of-the-collection)  

The **Collections** can be created, added or removed anytime. By default, there is only one collection available when Icestudio is first installed: The **default collection**. It contains **basic examples** and basic components like logic gates, multiplexers and so on 

There are much more **collections available** that you can **install** easilly. The **stable collections** have been translated into English and the documentation is available on the wiki. The **development collections** are a **work in progress** and their blocks can be completelly redesigned

* [Follow these instructions for installing the collections](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio)

You can find **more information** on the collections on the following links. The **IceK** collection is the one used as a **reference**. Contains many examples for different board as well as detailed instrucctions on how to install it, translate it or contributing to it. Check its documentation for learning more

### Stable  
* [IceK](https://github.com/FPGAwars/iceK/wiki): Constants
* [IceWires](https://github.com/FPGAwars/iceWires/wiki): Wires and Buses  
* [IceIO](https://github.com/FPGAwars/iceIO/wiki): FPGA IO-pins
* [IceGates](https://github.com/FPGAwars/iceGates/wiki): Logic gates  
* [IceMux](https://github.com/FPGAwars/iceMux/wiki): Muxes and demuxes  
* [IceCoders](https://github.com/FPGAwars/iceCoders/wiki): Binary Encoders and Decoders  
* [IceFF](https://github.com/FPGAwars/iceFF/wiki): Flip-Flops  
* [IceRegs](https://github.com/FPGAwars/iceRegs/wiki): Registers  
* [IceSRegs](https://github.com/FPGAwars/iceSRegs/wiki): Shift Registers 
  
### Development
* [IceBoards](https://github.com/FPGAwars/iceBoards): blocks and examples for the diferent FPGA boards 
* [IceComp](https://github.com/FPGAwars/iceComp): Comparators  
* [IceArith](https://github.com/FPGAwars/iceArith): Integer arithmetics
* [IceCounter](https://github.com/FPGAwars/iceCounter): Counters
* [IceSignals](https://github.com/FPGAwars/iceSignals): 1-bit signal managment
* [IcePLL](https://github.com/FPGAwars/icePLL): PLLs  
* [IceLEDOscope](https://github.com/FPGAwars/iceLedoscope): Measuring signals  
* [IceLEDs](https://github.com/FPGAwars/iceLeds): Displaying on LEDs  
* [IceHearts](https://github.com/FPGAwars/iceHeart): Timming signal generation  
* [IceInputs](https://github.com/FPGAwars/iceInputs): 1-bit inputs  
* [IceRok](https://github.com/FPGAwars/iceRok): Block probes for Icestudio => Sigrok integration (with Pulseview GUI) 
* [IceMachines](https://github.com/FPGAwars/iceMachines): Working with Machines (simple state machines with a standar interface)  
* [IceSerial](https://github.com/FPGAwars/iceSerial): Serial Asynchronous communications  
* [IceMem](https://github.com/FPGAwars/iceMem): Working with Memories 
* [IceMeasure](https://github.com/FPGAwars/iceMeasure): Measuring cycles and time in your circuits, very easily  
* [IceStack](https://github.com/FPGAwars/iceStack): Working with stacks  
* [IceFlash](https://github.com/FPGAwars/iceFlash): Read from spi serial flash memories  
* [IceBus](https://github.com/FPGAwars/iceBus): Accesing and sharing simple buses
* [IceLCD](https://github.com/FPGAwars/iceLCD): Components and controllers for LCDs
* [IceCrystal](https://github.com/cavearr/icecrystal): Drive displays from Open Source FPGAs 
* [ice-chips-verilog](https://github.com/TimRudy/ice-chips-verilog): IceChips is a library of all common discrete logic devices in Verilog  
* [ArithmeticBlocks](https://github.com/FPGAwars/Icestudio-ArithmeticBlocks): FPGA signed and unsigned integer operations, 16, 24 and 32 bits, + - * / sqrt min max compare etc. 
* [iceSynth](https://github.com/FPGAwars/iceSynth-collection): Audio synthesis
* [icebreaker](https://github.com/FPGAwars/icebreaker-collection): Blocks and examples for the icebreaker OpenFPGA board
* [Jedi](https://github.com/FPGAwars/Collection-Jedi): blocks of the FPGA Jedi hardware Academy
* [LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA-Collection): Hardware elements and examples for the LOVE-FPGA project (Linking Of Virtual Electronics to FPGAs)
* [Stdio](https://github.com/FPGAwars/Collection-stdio): Standard Input-Output in different devices
* [CT11](https://github.com/FPGAwars/CT11-collection): Ejemplos del cuaderno ténico 11: Señales del sistema y Medición con el LEDOscopio
* [Generic](https://github.com/FPGAwars/collection-generic): Icestudio Generic Collection
* [Logic](https://github.com/FPGAwars/collection-logic): Icestudio Logic Collection
* IceInterface: Serial, SPI, I2C... (TODO)

### Testbenches
* [IceK-TB](https://github.com/FPGAwars/iceK-TB): Tests for iceK  
* [IceWires-TB](https://github.com/FPGAwars/icewires-TB): Test for icewires  
* [IceIO-TB](https://github.com/FPGAwars/iceIO-TB): Tests for iceIO  
* [iceGates-TB](https://github.com/FPGAwars/iceGates-TB): Tests for gates  
* [iceCoders-TB](https://github.com/FPGAwars/iceCoders-TB): Tests for iceCoders    
* [IceFF-TB](https://github.com/FPGAwars/iceFF-TB): Tests for iceFF  
* [IceRegs-TB](https://github.com/FPGAwars/iceRegs-TB): Tests for registers    
* [IceSregs-TB](https://github.com/FPGAwars/iceSRegs-TB): Tests for shift registers   
* [Jedi-Test](https://github.com/FPGAwars/Collection-Jedi-Test): Tests for the blocks on the Jedi Collection


## Developers
* [ICM](https://github.com/FPGAwars/icm/wiki): Collection manager  
* [APIO](https://github.com/FPGAwars/apio/wiki): Backend (Toolchains)  
* [Installing the Toolchains from outside icestudio](https://github.com/FPGAwars/icestudio/wiki/Installing-the-Toolchains-from-outside-icestudio)  
* [Installing the Drivers from outside icestudio](https://github.com/FPGAwars/icestudio/wiki/Installing-the-Drivers-from-outside-icestudio)  
* [Icestudio development version](https://github.com/FPGAwars/icestudio/wiki/Icestudio-development-version) 
* [Releasing a new stable version](https://github.com/FPGAwars/icestudio/wiki/Releasing-a-new-stable-version)  
* [Icestudio Files](https://github.com/FPGAwars/icestudio/wiki/Icestudio-files)  
* [Execution flow](https://github.com/FPGAwars/icestudio/wiki/Execution-flow)  
* [Adding new boards](https://github.com/FPGAwars/icestudio/wiki/Adding-new-boards)  
* [Download icestudio development versions](https://downloads.icestudio.io/) 

## Contribute

* [Translations](https://github.com/FPGAwars/icestudio/wiki/Translating-Icestudio)  

## HELP

* [FAQs and Troubleshooting](https://github.com/FPGAwars/icestudio/wiki/FAQs-and-troubleshooting)  
* [Release history](https://github.com/FPGAwars/icestudio/wiki/Release-history)  
* [Old documentation](https://icestudio.readthedocs.io/en/latest/)  


## Release history

* [Changelog](https://github.com/FPGAwars/icestudio/wiki/Release-history)


-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)