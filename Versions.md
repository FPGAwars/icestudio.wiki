Information about different icestudio Releases

## Index

| Version number            | Comments           |
| --------------------------|--------------------|
| [0.5.1n200331)(#version-051n200331) | Serial Terminal |
| [0.5.1](#version-051)     |                    |
| [0.5.0](#version-050)     | **Fast & Furious** |
| [< 0.5.0](#versions--05)  | Earlier versions   |

## Version 0.5.1n200331

* Initial support for the serial terminal in Icestudio

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n200331/serial-terminal.jpg) 

## Version 0.5.1

This version is focused on upgrading core components, fixing bugs, and some optimizations, oriented to better handle large designs. We hope you enjoy this new version, if you want to know the new features included you can view this **video** recorded by [@Obijuan_cube](https://twitter.com/Obijuan_cube) (in Spanish) (Click on the image to watch it in youtube)

[![Click to see the youtube video](http://img.youtube.com/vi/mxnWXmacY1I/0.jpg)](https://www.youtube.com/watch?v=mxnWXmacY1I)

* **New SOCs**. It has never been so easy to implement a SOC in an FPGA. Introducing the first two blocks to implement RISC-V and Z80 processors! Download or clone and use these SOCs as Icestudio blocks:

  * [Z80 SOC for Icestudio](https://github.com/Obijuan/Z80-FPGA)
  * [RISC-V SOC for Icestudio](https://github.com/Obijuan/RISC-V-FPGA)

* **New community blocks**. The [FPGAwars](http://fpgawars.github.io/) community has been very active and there are interesting new blocks for Icestudio:

  * [Collection-Jedi](https://github.com/FPGAwars/Collection-Jedi). New blocks in the indispensable Jedi Collection
  * [16bit SPI Master](https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits), by [Democrito](https://github.com/Democrito)  
  * [Write only I2C](https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write), by [Democrito](https://github.com/Democrito)  

* **Community News**:

  * [Axiom: 100+kW Motor Controller](https://hackaday.io/project/164932-axiom-100kw-motor-controller): Marcos Chaparro and his team have been finalists in the [Hackaday prize 2019](https://prize.supplyframe.com/), using Icestudio and the FPGA open source toolchain 

## Version 0.5.0

Wellcome to **Fast & Furious**, Icestudio version, focused on upgrading its core components, fix bugs, and optimizacion. There are a number of updates in this version that we hope you will like, some of the key highlights include:

* **Submodule edition**. This version improve the edition capatabilities, including the possibility of editing block contents

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/block-edition.gif)

* **Copy & Paste OR Copy & Clone blocks**. Submodule edition affects all blocks of the same types. For example if you have in you design six AND blocks and you edit one, all of them will be changed. This is a very powerfull feature, very useful for maintaing large designs

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/copy-paste.gif)

But, if you **copy** and **clone** a block, it will be independent from the original block. Later modifications will only affect to this block (not the others)

When cloning blocks, it is important to **change the block information** for describing the new features

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/copy-clone.gif)

* **Generic blocks**.  When developing a new Collection, if it very helpfull to use **Generic blocks** as templates. When placing a Generic block from a collection, it acts as a clone, and you can modify it **without** doing a **copy and clone operation**

Generics blocks can be created easily just by adding the prefix **Generic-**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/generic.gif)

* **Labels**. The labels allow us to connect blocks without using wires

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/labels.gif)  

* **Automatic check for new versions**. You will receive notifications when new versions of Icestudio are available

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.0/checkforupdates.gif)

## Versions <= 0.5

[Earlier version documentation](https://icestudio.readthedocs.io/en/latest/)  