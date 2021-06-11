Information about different icestudio Releases

## Index

| Version number            | Comments           |
| --------------------------|--------------------|
| [0.5.1n200523](#version-051n200523)   |   |
| [0.5.1n200403](#version-051n200403) | Nextpnr, ECP5 FPGA family, Initial plugin system  |
| [0.5.1n200331](#version-051n200331) | Embedded serial terminal |
| [0.5.1](#version-051)     | Bug Fixes, optimizations  |
| [0.5.0](#version-050)     | **Fast & Furious**: New important features |
| [< 0.5.0](#versions--05)  | Earlier versions   |

## Version 0.5.1n200523

```
<h1>{{ 'Icestudio nightly build (v0.5.1n200523)' | translate }}</h1>
            <hr>
            <p>{{ 'Welcome to Icestudio!. This version fix some bugs, improve velocity and includes the next new features:' | translate }}</p>
            <br/>
            <h2>{{ 'UI Theme Support' | translate }}</h2>
            <p>{{ 'This version includes the first user interface Theme Support.' | translate }}</p>
            <p>{{ 'For the moment,  we have only two themes. Light and Dark mode (like modern apps).' | translate }}</p>
            <p>{{ 'Thanks to Sam!' | translate }} (<a ng-click="openUrl('https://twitter.com/sam210723',$event)" href="https://twitter.com/sam210723">@sam210723</a> ) {{'for the impressive CSS Dark Mode base.' | translate }}</p>
            <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n200523/dark-theme.gif"></p>
            <br>
            <p>{{'To change UI theme , go to Edit > Preferences > UI Theme  , select visual mode and restart Icestudio.'}}</p>
            <br/>
          
            <h2>{{ 'STDIO collection' | translate }}</h2>
            <p>{{ 'Still in development. Blocks for Standad Input and Output. Let your circuits communicate easily with the PC though the serial port' | translate }}</p>
            <p>{{ 'Thanks to Obijuan!' | translate }}, <a ng-click="openUrl('https://github.com/FPGAwars/Collection-stdio',$event)" href="https://github.com/FPGAwars/Collection-stdio"> you can download from here.</a></p>
            <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n200523/stdio-matrix.gif"></p>
            <br/>

           
            <h2>{{ 'LOVE-FPGA' | translate }}</h2>
            <p>{{ 'Still in development. Linking Of Virtual Electronics to FPGAs slightly_smiling_face. Use virtual components with real hardware for debugging without simulation' | translate }}</p>
            <p>{{ 'Thanks to Obijuan!' | translate }}, <a ng-click="openUrl('https://github.com/FPGAwars/LOVE-FPGA',$event)" href="https://github.com/FPGAwars/LOVE-FPGA"> you can download from here.</a></p>
            <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n200523/love-fpga-panel.gif"></p>
            <br/>

 
           
            <h2>{{'New SOCs' | translate }}</h2>
            <p>{{'It has never been so easy to implement a SOC in an FPGA. Drag and Drop your cores!' | translate }}</p>
            <p>{{'Download or clone repositories and use these SOCs as Icestudio blocks:' | translate }}</p>

            <p><a  ng-click="openUrl('https://github.com/Obijuan/j1a-icestudio',$event)" href="https://github.com/Obijuan/j1a-icestudio">J1A-SWAPFORTH SOC for Icestudio</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/Obijuan/Z80-FPGA',$event)" href="https://github.com/Obijuan/Z80-FPGA">Z80 SOC for Icestudio</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a>.</p>
            <p><a   ng-click="openUrl('https://github.com/Obijuan/RISC-V-FPGA',$event)" href="https://github.com/Obijuan/RISC-V-FPGA">RISC-V SOC for Icestudio</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a>.</p>
            <br/>
            <h2>{{'New collections' | translate }}</h2>
            <p>{{ 'A collection is a group of blocks ready to use. There are a lot of powerful blocks!:'| translate}}</p>
            <p><a  ng-click="openUrl('https://github.com/FPGAwars/Collection-Jedi',$event)"  href="https://github.com/FPGAwars/Collection-Jedi">New blocks in the indispensable Jedi Collection</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a></p>
            <p><a  ng-click="openUrl('https://github.com/ionhsFP/Coleccion-FPGA-Icestudio',$event)"  href="https://github.com/ionhsFP/Coleccion-FPGA-Icestudio">Components used in the Spanish vocational training centers on electronic maintenance </a> by <a ng-click="openUrl('https://twitter.com/ionhs_FP',$event)" href="https://twitter.com/ionhs_FP">Ion Hernández</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/cavearr/icecrystal',$event)"  href="https://github.com/cavearr/icecrystal">Icestudio Block Collection to drive graphic displays from Open Source FPGAs</a> by <a ng-click="openUrl('https://github.com/cavearr',$event)" href="https://github.com/cavearr">Carlos Venegas</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/sergicuen/collection-iPxs',$event)"  href="https://github.com/sergicuen/collection-iPxs">Icestudio PiXel Stream collection. Generate video VGA or static images</a> by <a ng-click="openUrl('https://github.com/sergicuen',$event)" href="https://github.com/sergicuen">Sergio Cuenca</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/juanmard/collection-Pong',$event)"  href="https://github.com/juanmard/collection-Pong">Icestudio PiXel Stream collection for the game Pong</a>  by <a ng-click="openUrl('https://github.com/juanmard',$event)" href="https://github.com/juanmard">Juan Manuel Rico</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/set-soft/collection-kefir_i',$event)"  href="https://github.com/set-soft/collection-kefir_i">Collection for the Kefir I board in Icestudio</a> by <a ng-click="openUrl('https://github.com/set-soft',$event)" href="https://github.com/set-soft">Salvador E. Tropea</a>.</p>
            <br/>

            <h2>{{'New community blocks' | translate }}</h2>
            <p><a  ng-click="openUrl('https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/fpga-wars-explorando-el-lado-libre/lea8VkKIhV4/VzAMxtBUBwAJ',$event)"  href="https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/fpga-wars-explorando-el-lado-libre/lea8VkKIhV4/VzAMxtBUBwAJ">OLED blocks and experiments</a> by  <a  ng-click="openUrl('https://github.com/Democrito',$event)"  href="https://github.com/Democrito">Demócrito</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/vascodh/Chapuzas-con-FPGA-S-Libres/tree/master/Controladores/Esp8266-ESP-01',$event)"  href="https://github.com/vascodh/Chapuzas-con-FPGA-S-Libres/tree/master/Controladores/Esp8266-ESP-01">ESP8266-ESP-01 WIFI block</a> by <a  ng-click="openUrl('https://github.com/vascodh',$event)"  href="https://github.com/vascodh">Diego Harosteguy</a>.</p>
            <p><a   ng-click="openUrl('https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits',$event)"  href="https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits">16 bit SPI Master</a> by <a  ng-click="openUrl('https://github.com/Democrito',$event)"  href="https://github.com/Democrito">Demócrito</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write',$event)"   href="https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write">Write only I2C</a> by <a   ng-click="openUrl('https://github.com/Democrito',$event)" href="https://github.com/Democrito">Demócrito</a>.</p>
            <br/>
            <h2>{{'On the Media'}}</h2>
            <p>{{ 'We remind you of this video that explains the new feature of copy-paste or copy-clone block, recorded by' | translate }} <a  ng-click="openUrl('https://twitter.com/Obijuan_cube',$event)" href="https://twitter.com/Obijuan_cube" >@Obijuan_cube</a>:</p>
            <div class="video-responsive">
                <a  ng-click="openUrl('https://www.youtube.com/watch?v=mxnWXmacY1I',$event)"  href="https://www.youtube.com/watch?v=mxnWXmacY1I"><img class="img-responsive" src="resources/images/version-notes/0.5.1-nightly/poster.png"></a>
            </div>
 <br/>
            <h2>{{'Community News' | translate }}</h2>
            <p><a  ng-click="openUrl('https://hackaday.io/project/164932-axiom-100kw-motor-controller',$event)"  href="https://hackaday.io/project/164932-axiom-100kw-motor-controller">Marcos Chaparro and his team</a> have been finalists in the  <a  ng-click="openUrl('https://prize.supplyframe.com/',$event)"  href="https://prize.supplyframe.com/">Hackaday prize 2019</a>!, using Icestudio and the FPGA open source toolchain.</p>
            <br/>
            <h2>{{'Acknowledgment' | translate }}</h2>
            <p>This release has been possible thanks to the great work done by Carlos Venegas (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!</p>
            <p>Thanks to Tim Rudy (https://github.com/TimRudy) for language fixes.</p>
            <br/>
            <br/>
            <p><strong>This is a nightly build and there can be some bugs. If you find one, please submit an issue at <a  ng-click="openUrl('https://github.com/FPGAwars/icestudio/issues',$event)" href="https://github.com/FPGAwars/icestudio/issues">Icestudio repository</a>, indicating with a tag [nightly] in the issue subject</a></strong></p>
            <br>
            <p>Icestudio is part of <a ng-click="openUrl('http://fpgawars.github.io/')">FPGAwars</a> community</p>
        </div>
    <div class="version-info-tab--options">
        <div class="version-info-tab--options--group"><input type="checkbox" name="version-info-tab--no-display"><label for="version-info-tab--no-display">{{ 'Don\'t display' | translate }}</label></div>
        <div class="version-info-tab--options--group"></div>
        <div class="version-info-tab--options--group util--text-align-right"><button ng-click="closeVersionInfoWindow()" >{{ 'Close' | translate }}</button></div>
    </div>

```

## Version 0.5.1n200403

Icestudio nightly build (v0.5.1n200403). This version is focused on upgrading core components, fixing bugs, compatibility with **OSX Mojave** and **Catalina** and some **optimizations**, oriented to better handle large designs. To highlight, this version works with **nextpnr** and supports the **ECP5 FPGA family**, and it includes the first attempt at a **plugin system**, including a working serial terminal

* **Plugin system in progress**. This version includes the first **plugin system core**. The developer's API is coming, and soon it will be possible to develop plugins to extend Icestudio functionality.

For the moment, the developed plugins help us to define the public API and specifications, providing, along the way, amazing functionalities for users. In this release you can play with a serial terminal embedded in Icestudio - very powerful for testing purposes

* **NEXTPNR toolchain and ECP5 READY!**. Special thanks to [Miodrag Milanović](https://github.com/mmicko) (mmicko) for providing support for **nextpnr toolchain** in both **APIO** and **Icestudio**. Now the ECP5 FPGA family can be used in Icestudio. That is a big step forward! 

* **New SOCs**. It has never been so easy to implement a **SOC** in an **FPGA**. Drag and Drop your cores!. Download or clone repositories and use these SOCs as **Icestudio blocks**:
  * [J1A-SWAPFORTH SOC for Icestudio](https://github.com/Obijuan/j1a-icestudio), by [Obijuan](https://github.com/Obijuan)  
  * [Z80 SOC for Icestudio](https://github.com/Obijuan/Z80-FPGA)  
  * [RISC-V SOC for Icestudio](https://github.com/Obijuan/RISC-V-FPGA)  

* **More Collections!**. A collection is a group of blocks ready to use. There are a lot of powerful blocks!
  * New blocks in the indispensable [Jedi Collection](https://github.com/FPGAwars/Collection-Jedi), by [Obijuan](https://github.com/Obijuan)
  * [Coleccion-FPGA-Icestudio](https://github.com/ionhsFP/Coleccion-FPGA-Icestudio): Components used in the Spanish vocational training centers on electronic maintenance by [Ion Hernández](https://twitter.com/ionhs_FP)  
  * [Collection-stdio](https://github.com/FPGAwars/Collection-stdio): Blocks for Standard Input-Output in different devices, by [Obijuan](https://github.com/Obijuan)  
  * [iceCrystal](https://github.com/cavearr/icecrystal): Block Collection to drive graphic displays from Open Source FPGAs, by [Carlos Venegas](https://github.com/cavearr)  
  * [Collection-iPxs](https://github.com/sergicuen/collection-iPxs): Icestudio PiXel Stream collection. Generate video VGA or static images, by [https://github.com/sergicuen](Sergio Cuenca)  
  * [Collection-kefir_i](https://github.com/set-soft/collection-kefir_i): Collection for the Kefir I board in Icestudio, by [Salvador E. Tropea](https://github.com/set-soft)

* **Blocks from the community!**
  * [OLED blocks and experiments](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/fpga-wars-explorando-el-lado-libre/lea8VkKIhV4/VzAMxtBUBwAJ), by [Democrito](https://github.com/Democrito)  
  * [ESP8266-ESP-01 WIFI block](https://github.com/vascodh/Chapuzas-con-FPGA-S-Libres/tree/master/Controladores/Esp8266-ESP-01), by [Diego Harosteguy](https://github.com/vascodh)  
  * [16 bit SPI Master](https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits), by [Democrito](https://github.com/Democrito)  
  * [Write only I2C](https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write), by [Democrito](https://github.com/Democrito)

* **On the media**. We remind you of this video that explains the new feature of copy-paste or copy-clone block, recorded by [Obijuan](https://github.com/Obijuan)

[![Click to see the youtube video](http://img.youtube.com/vi/mxnWXmacY1I/0.jpg)](https://www.youtube.com/watch?v=mxnWXmacY1I)

* **Acknowledgments**.  
  * This release has been possible thanks to the great work done by [Carlos Venegas](https://github.com/cavearr) (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!
  * Thanks to [Tim Rudy](https://github.com/TimRudy) for language fixes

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