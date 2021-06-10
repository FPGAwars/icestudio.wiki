Information about different icestudio Releases

## Index

| Version number            | Comments           |
| --------------------------|--------------------|
| [0.5.1](#version-051)     |                    |
| [0.5.0](#version-050)     | **Fast & Furious** |
| [< 0.5.0](#versions--05)  | Earlier versions   |

## Version 0.5.1

```
<h1>{{ 'Icestudio  (v0.5.1)' | translate }}</h1>
            <hr>
            <p>{{ 'Welcome to Icestudio, this version is focused on upgrading core components, fixing bugs, and some optimizations, oriented to better handle large designs.' | translate }}</p>
            <p>{{ 'We hope you enjoy this new version, if you want to know the new features included you can view this video recorded by' | translate }} <a  ng-click="openUrl('https://twitter.com/Obijuan_cube',$event)" href="https://twitter.com/Obijuan_cube" >@Obijuan_cube</a>:</p>
            <div class="video-responsive">
                <a  ng-click="openUrl('https://www.youtube.com/watch?v=mxnWXmacY1I',$event)"  href="https://www.youtube.com/watch?v=mxnWXmacY1I"><img class="img-responsive" src="resources/images/version-notes/0.5.1-nightly/poster.png"></a>
            </div>
            <br/>
            <h2>{{'New SOCs' | translate }}</h2>
            <p>{{'It has never been so easy to implement a SOC in an FPGA. Introducing the first two blocks to implement RISC-V and Z80 processors!' | translate }}</p>
            <p>{{'Download or clone and use these SOCs as Icestudio blocks:' | translate }}</p>
            <p><a  ng-click="openUrl('https://github.com/Obijuan/Z80-FPGA',$event)" href="https://github.com/Obijuan/Z80-FPGA">Z80 SOC for Icestudio</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a>.</p>
            <p><a   ng-click="openUrl('https://github.com/Obijuan/RISC-V-FPGA',$event)" href="https://github.com/Obijuan/RISC-V-FPGA">RISC-V SOC for Icestudio</a> by <a   ng-click="openUrl('https://github.com/Obijuan',$event)" href="https://github.com/Obijuan">Obijuan</a>.</p>
            <br/>
            <h2>{{'New community blocks' | translate }}</h2>
            <p><a  ng-click="openUrl('http://fpgawars.github.io/',$event)"  href="http://fpgawars.github.io/">FPGAWars</a> {{'community has been very active and there are interesting new blocks for Icestudio:' | translate }}</p>
            <p><a  ng-click="openUrl('https://github.com/FPGAwars/Collection-Jedi',$event)"  href="https://github.com/FPGAwars/Collection-Jedi">New blocks in the indispensable Jedi Collection</a>.</p>
            <p><a   ng-click="openUrl('https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits',$event)"  href="https://github.com/Democrito/FPGA-peripherals/tree/master/SPI16bits">16bit SPI Master</a> by <a  ng-click="openUrl('https://github.com/Democrito',$event)"  href="https://github.com/Democrito">Demócrito</a>.</p>
            <p><a  ng-click="openUrl('https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write',$event)"   href="https://github.com/Democrito/FPGA-peripherals/tree/master/I2C_only_write">Write only i2C</a> by <a   ng-click="openUrl('https://github.com/Democrito',$event)" href="https://github.com/Democrito">Demócrito</a>.</p>
            <br/>
            <h2>{{'Community News' | translate }}</h2>
            <p><a  ng-click="openUrl('https://hackaday.io/project/164932-axiom-100kw-motor-controller',$event)"  href="https://hackaday.io/project/164932-axiom-100kw-motor-controller">Marcos Chaparro and his team</a> have been finalists in the  <a  ng-click="openUrl('https://prize.supplyframe.com/',$event)"  href="https://prize.supplyframe.com/">Hackaday prize 2019</a>!, using Icestudio and the FPGA open source toolchain.</p>
            <br/>
            <br/>
            <p><strong>This is a nightly build and there can be some bugs. If you find one, please submit an issue at <a  ng-click="openUrl('https://github.com/cavearr/icestudio/issues',$event)" href="https://github.com/cavearr/icestudio/issues">cavearr repository</a></strong></p>

        </div>
    <div class="version-info-tab--options">
        <div class="version-info-tab--options--group"><input type="checkbox" name="version-info-tab--no-display"><label for="version-info-tab--no-display">{{ 'Don\'t display' | translate }}</label></div>
        <div class="version-info-tab--options--group"></div>
        <div class="version-info-tab--options--group util--text-align-right"><button ng-click="closeVersionInfoWindow()" >{{ 'Close' | translate }}</button></div>
    </div>

```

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