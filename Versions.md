Information about different icestudio Releases

## Index

| Version number            | Comments           |
| --------------------------|--------------------|
| []()                      |
| [0.5.1n200523](#version-051n200523)   | UI Theme Supportd. Dark Theme added  |
| [0.5.1n200403](#version-051n200403) | Nextpnr, ECP5 FPGA family, Initial plugin system  |
| [0.5.1n200331](#version-051n200331) | Embedded serial terminal |
| [0.5.1](#version-051)     | Bug Fixes, optimizations  |
| [0.5.0](#version-050)     | **Fast & Furious**: New important features |
| [< 0.5.0](#versions--05)  | Earlier versions   |

## Version 0.5.1n201009

```
  <h1>{{ 'Icestudio nightly build (v0.5.1n201009)' | translate }}</h1>
            <hr>
            <p>{{ 'Welcome to Icestudio!. This version adds the new iceRok plugin and several new boards:' | translate }}</p>
            <br/>

            <h2>{{ 'Initial Sigrok plugin' | translate }}</h2>
            <p>{{ 'Capture the signals in your designs and visualize them using ' | translate }}
                <a ng-click="openUrl('https://sigrok.org/wiki/PulseView', $event)" href="https://sigrok.org/wiki/PulseView">PulseView</a>
                {{ '. Thanks to ' | translate }}
                <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas (cavearr)</a>
            </p>

            <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/sigrok-example.gif"></p>

            <h2>{{ 'iceRok Collection' | translate }}</h2>
            <p>{{ 'Find the probe blocks for capturing data and examples on how to use the Sigrok plugin in the ' | translate }}
                <a ng-click="openUrl('https://github.com/FPGAwars/iceRok', $event)" href="https://github.com/FPGAwars/iceRok">iceRok collection</a>
                {{ '. Thanks to ' | translate }}
                <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas (cavearr)</a>
            </p>

            <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/banner-icerok.png"></p>
 
            <h2>Support for the ULX3S Radiona board improved</h2>
            <p>{{ 'Many people from the FPGAwars community have received their ' | translate }}

                <a ng-click="openUrl('https://ulx3s.github.io/', $event)" href="https://ulx3s.github.io/">ULX3S board</a>

                {{ 'during these days. The support has been completed in Linux (both synthesis and upload).
                    In Mac and Windows currently, only synthesis is supported. In ' | translate }}

                <a ng-click="openUrl('https://www.youtube.com/watch?v=JWnGnSOtm3I', $event)" href="https://www.youtube.com/watch?v=JWnGnSOtm3I">this video</a>

                {{ 'the synthesis and upload of the Blinky example is shown. The improvements are based on the great work done by ' | translate }}

                <a ng-click="openUrl('https://github.com/mmicko', $event)" href="https://github.com/mmicko">Miodrag Milanovic (mmicko)</a>

                <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/ulx3s.jpg"></p>
            </p>

            </p>
                <div class="video-responsive">
                    <a ng-click="openUrl('https://www.youtube.com/watch?v=JWnGnSOtm3I', $event)" href="https://www.youtube.com/watch?v=JWnGnSOtm3I">
                        <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/ulx3s-video.png"></a>
                </div>
            </p>

            <h2>Support for the EDU-CIAA-FPGA board</h2>
            <p>{{ 'The ' | translate }}

                <a ng-click="openUrl('http://www.proyecto-ciaa.com.ar/devwiki/doku.php?id=desarrollo:edu-fpga', $event)"
                    href="http://www.proyecto-ciaa.com.ar/devwiki/doku.php?id=desarrollo:edu-fpga">EDU-CIAA-FPGA board</a>

                {{ ' is fully supported. Many thanks to Roberto Dhios, Diego (vascodh), Facundo Larosa, Ramiro, Pablo V. and many others for their help in testing the board' | translate }}

                <p><img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/EDU-CIAA-FPGA.jpeg"></p>
            </p>

            <h2>Initial support for the Alchitry Cu FPGA board</h2>
            <p><a ng-click="openUrl('https://github.com/agoodney', $event)" href="https://github.com/agoodney">Andrew Goodney</a>
                {{ ' has provided support for the ' | translate }}

                <a ng-click="openUrl('https://alchitry.com/products/alchitry-cu-fpga-development-board', $event)"
                    href="https://alchitry.com/products/alchitry-cu-fpga-development-board">Alchitry Cu board</a>
                {{ '. You can see the blinking lights in action in' | translate }}
                <a ng-click="openUrl('https://twitter.com/agoodney/status/1314080394573082625', $event)"
                    href="https://twitter.com/agoodney/status/1314080394573082625">this tweet</a>
                 {{ '. Thanks Andrew!' | translate }}

                 <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/Alchitry_CU_FPGA.jpg">
            </p>

            <h2>Initial support for the Fomu FPGA board</h2>
            <p>{{ 'Preliminary support for the Fomu FPGA board, by ' | translate }}

                <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas (cavearr)</a>
                {{ '. Thanks a lot! :-)' | translate }}

                <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/fomu.jpg">
            </p>

            <h2>IceChips Collection</h2>
            <p>
                <a ng-click="openUrl('https://github.com/TimRudy/ice-chips-verilog', $event)" href="https://github.com/TimRudy/ice-chips-verilog">IceChips</a>
                {{ ' is a library of all common discrete logic devices: The 74LS, 74HC, 74HCT family of chips, created by ' | translate }}
                <a ng-click="openUrl('https://github.com/TimRudy', $event)" href="https://github.com/TimRudy">Tim Rudy</a>
                {{ '. Thank you very much' | translate }}

                <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/icechip-01.png">
            </p>

            <h2>Camera OV7670: Video and color filtering</h2>
            <p>
                {{ 'The FPGA receives the video from the OV7670 camera, processes it and sends it to VGA. An 80x60 video image is displayed.
                    Work done by ' | translate }}

                    <a ng-click="openUrl('https://github.com/felipe-m', $event)" href="https://github.com/felipe-m">Felipe Machado</a>

                    {{ '. You can find more information in ' | translate }}

                    <a ng-click="openUrl('https://github.com/JdeRobot/FPGA-robotics/tree/master/Projects/ComputerVision/ov7670_colorfilter', $event)"
                        href="https://github.com/JdeRobot/FPGA-robotics/tree/master/Projects/ComputerVision/ov7670_colorfilter">this GitHub repo</a>
            </p>

            </p>
                <div class="video-responsive">
                    <a ng-click="openUrl('https://www.youtube.com/watch?v=HEQOUGxpeGI', $event)" href="https://www.youtube.com/watch?v=HEQOUGxpeGI">
                        <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/ov7670-video-filtering.png"></a>
                </div>
            </p>

            <h2>From Nand to Tetris: Hack CPU core</h2>
            <p>
                {{ 'The Hack CPU from the ' | translate }}

                <a ng-click="openUrl('https://www.nand2tetris.org/', $event)" href="https://www.nand2tetris.org/">Nand2tetris project</a>

                {{ 'and all its components are available in the ' | translate }}

                <a ng-click="openUrl('https://github.com/Obijuan/nand2tetris-icestudio', $event)"
                    href="https://github.com/Obijuan/nand2tetris-icestudio">nand2tetris-icestudio</a>

                {{ ' collection ' | translate }}

                by <a ng-click="openUrl('https://github.com/Obijuan', $event)" href="https://github.com/Obijuan">Obijuan</a>
                <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/Nand2tetris.jpg">
                <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/Nand2tetris.gif">

                Thanks to <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas</a>
                for adding support for the OLED display
                <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/Nand2tetris-OLED.png">
            </p>

            <h2>Video Tutorials</h2>
            <p>
                The YouTube user ACADENAS has recorded 4 videos (in Spanish) to show how easy it is to create digital circuits using Icestudio:
                <a ng-click="openUrl('https://www.youtube.com/watch?v=gROVNLvCQz0', $event)" href="https://www.youtube.com/watch?v=gROVNLvCQz0">Como realizar circuito digital con FPGA y ICESTUDIO muy facil (Clase 15)</a>
                <div class="video-responsive">
                    <a ng-click="openUrl('https://www.youtube.com/watch?v=gROVNLvCQz0', $event)" href="https://www.youtube.com/watch?v=gROVNLvCQz0">
                    <img class="img-responsive" src="resources/images/version-notes/0.5.1n201009/tutorial-acadenas.png"></a>
                </div>
            </p>

            <h2>...And much more!!</h2>
            <p>The FPGAwars community has been very active these months. Check out these other awesome projects!
              <ul>
                    <li>
                        <a ng-click="openUrl('https://github.com/Democrito/I2C_only_write', $event)" href="https://github.com/Democrito/I2C_only_write">Tutorial on the use of I2C bus</a>
                        (read only mode), by <a ng-click="openUrl('https://github.com/Democrito', $event)" href="https://github.com/Democrito">Demócrito</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://github.com/jcarolinares/ATARI-Joystick-FPGA-Driver', $event)"
                            href="https://github.com/jcarolinares/ATARI-Joystick-FPGA-Driver">Controller for the Atari Joystick</a>, by
                        <a ng-click="openUrl('https://github.com/jcarolinares', $event)" href="https://github.com/jcarolinares">Julian Caro Linares</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://github.com/FPGAwars/Collection-stdio/tree/master/examples/Multi-board', $event)"
                            href="https://github.com/FPGAwars/Collection-stdio/tree/master/examples/Multi-board">Multiboard Hello world serial examples</a>
                        by <a ng-click="openUrl('https://github.com/Obijuan', $event)" href="https://github.com/Obijuan">Obijuan</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Teclado%20Matricial%204x4', $event)" href="https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Teclado%20Matricial%204x4">Matrix keyboard controller</a>
                        by <a ng-click="openUrl('https://github.com/altenife', $event)" href="https://github.com/altenife">Alberto Nicás</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Mando%20IR', $event)" href="https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Mando%20IR">NEC IR Remote controller</a>
                        by <a ng-click="openUrl('https://github.com/altenife', $event)" href="https://github.com/altenife">Alberto Nicás</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/v-gzvkIyNoI/m/7oGyU4R9AAAJ', $event)" href="https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/v-gzvkIyNoI/m/7oGyU4R9AAAJ">Position control for stepper motors</a>
                        by <a ng-click="openUrl('https://github.com/Democrito', $event)" href="https://github.com/Democrito">Demócrito</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/p1Pdp_Cllt8', $event)" href="https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/p1Pdp_Cllt8">Breadboard shield for the Alhambra II board</a>
                        by <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/8ZAsVxEbBP0', $event)" href="https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/8ZAsVxEbBP0">Hardware Test Benches</a>
                        by <a ng-click="openUrl('https://github.com/Obijuan', $event)" href="https://github.com/Obijuan">Obijuan</a>
                    </li>
                    <li>
                        <a ng-click="openUrl('https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales', $event)" href="https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales">Technical notebook 8: Web panels</a>
                        by <a ng-click="openUrl('https://github.com/Obijuan', $event)" href="https://github.com/Obijuan">Obijuan</a>
                    </li>
              </ul>
            </p>

            <h2>{{ 'Acknowledgment' | translate }}</h2>
            <p>This release has been possible thanks to the great work done by
                <a ng-click="openUrl('https://github.com/cavearr', $event)" href="https://github.com/cavearr">Carlos Venegas</a>
                (Charliva at FPGAwars community and @cavearr at GitHub or Twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!</p>
            <p><strong>This is a nightly build and there can be some bugs. If you find one, please submit an issue at <a ng-click="openUrl('https://github.com/FPGAwars/icestudio/issues', $event)" href="https://github.com/FPGAwars/icestudio/issues">Icestudio repository</a>, indicating with a tag [nightly] in the issue subject</a></strong></p>
            <br>
            <p>Icestudio is part of <a ng-click="openUrl('http://fpgawars.github.io/')">FPGAwars</a> community</p>
        </div>

```

## Version 0.5.1n200523

Icestudio nightly build (v0.5.1n200523). Welcome to Icestudio!. This version fixes some bugs, improves velocity and includes the following features:

* **UI Theme Support**. This version includes the first user interface Theme Support. Currently there are only two themes. Light and Dark mode (like modern apps). Thanks to [Sam](https://twitter.com/sam210723)! for the impressive **CSS Dark Mode** mode.

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n200523/dark-theme.gif)

 To change UI theme, go to **Edit > Preferences > UI Theme**, select visual mode and restart Icestudio.

* [STDIO collection](https://github.com/FPGAwars/Collection-stdio). Still in development. Blocks for Standad Input and Output. Let your circuits communicate easily with the PC though the serial port. Thanks to [Obijuan](https://github.com/Obijuan) 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n200523/stdio-matrix.gif)

* **LOVE-FPGA**. Still in development. Linking Of Virtual Electronics to FPGAs slightly_smiling_face. Use virtual components with real hardware for debugging without simulation. Thanks to [Obijuan](https://github.com/Obijuan) 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n200523/love-fpga-panel.gif)

* **Acknowledgments**.  
  * This release has been possible thanks to the great work done by [Carlos Venegas](https://github.com/cavearr) (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!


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