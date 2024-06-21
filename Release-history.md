[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

## Introduction 

Here you can find the **release notes** for the different versions of Icestudio  

## Index

| Version                   | Summary of changes (Short)  |
| --------------------------|--------------------|
| [Latest changes](#latests-changes) | [Latest commits in develop](https://github.com/FPGAwars/icestudio/commits/develop) |
| [✅️0.12 (Stable)](#version-012-stable) | Toolchain:apio 0.9.5, OSS-cad-suite 0.0.9 |
| [✅️0.11 (Stable)](#version-011-stable)  | Toolchain: apio 0.8.3, OSS-cad-suite 0.0.8 |  
| [0.10.1w202302160402](#0101w202302160402) | Serial terminal improved (v0.2). Node upgraded: 17.3.0 ➡️ 19.3.0 | 
| [0.10.1w202302040102](#0101w202302040102) | New edit options: Duplicate/Delete. Serial monitor update. New boards. Translations. Bug fixed |  
| [✅️0.10 (Stable)](#version-010-stable) | Toolchain: apio 0.8.1, OSS-cad-suite 0.0.8 | Plugin panel. Collection panel |
| [0.9.2ww202205140605](#092w202205140605) | Serial term: Dark theme. Hex View. Local Echo by default. Support for the IceWerx board |
| [0.9.2w202205020505](#092w202205020505) | Apio upgraded: 0.8.0.post1 ➡️ 0.8.1. OSS-cad-suite: 0.0.7 ➡️ 0.0.8. Plugin panel auto-hidden  |
| [➡️0.9.2w202204190304](#092w202204190304) | Stable plugin version. New moveable collection panel. New Plugins panel |
| [0.9.1w202204070704](#091w202204070704) | Translation to Japanese. Paired labels option. Bug fixed and code refactorization |
| [0.9.1w202203220803](#091w202203220803) | Many annoying Graphical Bugs fixed |
| [0.9.1w202203200503](#091w202203200503) | Upgrades. **Node**: 16.10.0 ➡️ 17.3.0, **NW**: 0.58.1 ➡️ 0.60.0. Gruntfile refactored |
| [0.9.1w202202101202](#091w202202101202) | Upgrades. **Node**: 16.4.0 ➡️ 16.10.0, **NW**: 0.54.1 ➡️ 0.58.0, grunt-contrib-jshint: 3.0.0 ➡️ 3.1.1, angular-gettext: ➡️ 2.4.2 |
| [✅️0.9.0-1 (Stable)](#version-090-1-stable) | Critical bug fixed. Error: `module 'click'  has no attribute  'get_terminal_size' when building circuits` |
| [✅️0.9 (Stable)](#version-09-stable) | Toolchain: apio 0.8, OSS-cad-suite 0.0.7, Basic Toolbox, Label Finder panel, Collection manager displayed by default  |
| [0.8.2w202201171101](#082w202201171101) | Plugin example updated. Bug fixed |
| [0.8.2w202201110401](#082w202201110401) | Label-Forms: "color-dropdown" upgrade. Chinese translation updated |
| [0.8.2w202201090701](#082w202201090701) | Collection manager automatically launched. Label finder improvements |
| [➡️0.8.2w202201070601](#082w202201070601) | Apio bumped to 0.8.0. Scons 4.20. Apio oss-cad-suite: 0.0.7|
| [0.8.1w202201070601](#081w202201070601) | Label finder: More improvements. Undo/Redo added |
| [0.8.1w202201030601](#081w202201030601) | Label finder fixes and improvement. Latest apio stable wired to 0.8.0 |
| [0.8.1w202201020301](#081w202201020301) | More advanced Label Finder |
| [0.8.1w202112300112](#081w202112300112) | Improvement on the Label Finder   |
| [0.8.1w202112281212](#081w202112281212) | Floating Basic menu. Icons for Verify, Build and Upload |
| [0.8.1w202112230812](#081w202112230812) | Label Search implementation ("first tests") |
| [0.8.1w202112171112](#081w202112171112) | Plugin and Collection manager updates |
| [0.8.1w202112120512](#081w202112120512) | Live reload when change between Themes | 
| [0.8.1w202112090112](#081w202112090112) | Github actions. Build node bumped to 16.4.0. Virtual machine upgraded to Ubuntu 20.04 for Linux and ARM (but not for windows) |
| [✅️0.8 (Stable)](#version-08-stable) | Big Node and NWjs upgrade. It includes all the features from the development versions since the last 0.7 stable release |
| [0.7.1w202111300411](#071w202111300411) | Dark mode monokai mod |
| [0.7.1w202109100309](#071w202109100309) | Bugs Fixed. Aarch64 architecture added |
| [0.7.1w202108130708](#071w202108130708) | Bug Fixed. Turkish translation added |
| [0.7.1w202108110608](#version-071w202108110608) | Optimizations: Large designs are rendered faster on the screen |  
| [0.7.1w202108080208](#version-071w202108080208) | Click to select a component. FleaFPGA-Ohm board added  |
| [0.7.1w202108020408](#version-071w202108020408) | NWjs 0.54.1 stabilization. Bugs Fixed |
| [0.7.1w202107291007](#version-071w202107291007) | Big NWjs upgrade!: 0.35.5 ➡️ 0.54.1. Node upgrade: 11.6.0 ➡️ 16.4.0 |
| [✅️0.7 (Stable)](#version-07-stable) | Documentation. Packages upgraded. It includes all the features from the development versions since the last 0.6 stable release  |  |  
| [0.6.1w202107260407](#version-061w202107260407) | Apio version 0.7.6. Bug fixed |
| [0.6.1w202107250907](#version-061w202107250907) | Bower removed. All packages installed from NPM |
| [0.6.1w202107241107](#version-061w202107241107) | Some grunt packages removed. Cleanning.|
| [0.6.1w202107230607](#version-061w202107230607) | Grunt packages upgraded. Cleanning. |
| [0.6.1w202107221107](#version-061w202107221107) | Support for 32-bits platforms removed (only 64-bits platforms) |
| [0.6.1w202107211007](#version-061w202107211007) | Apio version 0.7.5. Colorlight boards Supported |
| [0.6.1w20210719](#version-061w202107190607) |FPGA resources display updated |
| [0.6.1w20210715](#version-061w20210715) | Ace edit updated (1.4.12). Bug fixed |
| [✅️0.6 (Stable)](#version-06-stable)  | Toolchain installation improved. It includes all the features from the development versions since the last 0.5 stable release  | 
| [0.5.1n210224](#version-051n210224) | Initial collection manager |
| [0.5.1n210107](#version-051n210107) | ice-build folder, verilog generation improved, support for the icesugar board  |
| [0.5.1n201009](#version-051n201009) |  iceRok plugin: Measure your circuits! Support for new boards: ULX3S, EDU-CIAA-FPGA, Alchitry Cu FPGA board|
| [0.5.1n200523](#version-051n200523)   | UI Theme Support. Dark Theme added  |
| [0.5.1n200403](#version-051n200403) | Nextpnr, ECP5 FPGA family, Initial plugin system  |
| [0.5.1n200331](#version-051n200331) | Embedded serial terminal |
| [0.5.1](#version-051)     | Bug Fixes, optimizations  |
| [✅️0.5.0](#version-050)     | **Fast & Furious**: New important features |
| [✅️0.4.0](#version-040) | Support for UP5K boards. Bugfixes |
| [✅️0.3.3](#version-033) | Apio 0.3.6. Improvements |
| [0.3.3-rc](#version-033-rc) | External collections. Translations |
| [0.3.3-beta](#version-033-beta) | New File formata version 1.2. Apio 0.3.3. Memory blocks |
| [✅️0.3.2](#version-032) | Bug fixed. Translations updated |
| [0.3.2-beta](#version-032-beta) | New boards: TinyFPGA, Blackice |
| [✅️0.3.1](#version-031) | FPGA resources option. New boards added |
| [0.3.1-rc](#version-031-rc) | Improvements |
| [✅️0.3.0](#version-030) | Update apio to 0.2.4. Improve upload speed |
| [0.3.0-rc](#version-030-rc) | Verilog error detection |
| [0.3.0-beta3](#version-030-beta3) | Windows installer, Board rules |  
| [0.3.0-beta2](#version-030-beta2) | New project format. 1.1. Multiple windows |
| [0.3.0-beta](#version-030-beta) | New project format 1.0 |
| [✅️0.2.3](#version-023) | Bug fixed. Translations |
| [0.2.3-beta](#version-023-beta) | Add travis CI. Tri-state blocks | 
| [0.2.2](#version-022) | Apio version 0.2.0. Improved verilog generation |  
| [0.2.1](#version-021) | Translations. More supported boards |
| [✅️0.2.0](#version-020)     | More logic gates. DMG packaging for mac |
| [0.2.0-beta2](#version-020-beta2) | Improvements |
| [0.2.0-beta1](https://github.com/FPGAwars/icestudio/wiki/Release-history#version-020-beta1)  | Refactoring |
| [0.1.0](#version-010) | Prototype release   |

## Latests changes

* [Latest commits in develop](https://github.com/FPGAwars/icestudio/commits/develop)

## Version 0.12 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/blob/main/Versions/0.12/icestudio-stable-0.12.png)  

* **Date**: 2024-Jun-21

### Summary
* **Apio**: 0.9.5
* **Oss-cad-suite package**: 0.0.9 (3 Oct. 2023)
* **Node** upgraded ➡️ v21.1.0
* **NWJS** upgraded ➡️ 0.83.0 (**NOTE**: ARM uses NWJS 0.60)
* **Chromium** upgraded ➡️ 120.0.6099.129
* **Default collection**: 0.4.1
* Support for MacOs ARM
* Add support for inout ports

### Changes
* Fix bug in serial terminal speed presets ([@cavearr](https://github.com/cavearr))
* Install libfuse2 in github actions for appimage generation ([@cavearr](https://github.com/cavearr))
* Updated appimage generation to meet current appimage standards. Grunt appimage removed ([@cavearr](https://github.com/cavearr))
* Default collection: bumped to version 0.4.1 ([@obijuan](https://github.com/Obijuan))
* Automatic sign dmg osx package in github actions ([@cavearr](https://github.com/cavearr))
* OSX M1/M2 cpu github build ([@cavearr](https://github.com/cavearr))
* Add tooltips to Label finder, add more translations  ([@TimRudy](https://github.com/TimRudy))
* IceCream support start ([@cavearr](https://github.com/cavearr))
* Edit text strings, add some translations, fix "Installing" translation ([@TimRudy](https://github.com/TimRudy))
* Improve Gruntfile notes, cleanup ([@TimRudy](https://github.com/TimRudy))
* Adjust developer notes and script for translation ([@TimRudy](https://github.com/TimRudy))
* Text edit the Terminal instructions ([@TimRudy](https://github.com/TimRudy))
* Clean and update dev steps ([@TimRudy](https://github.com/TimRudy)) 
* Add target to README for opening page ([@TimRudy](https://github.com/TimRudy)) 
* Update Czech translation. Thanks to nerakino@email.cz
* Spanish translation updated ([@obijuan](https://github.com/Obijuan))
* Add hover text to side menu (plugins) ([@TimRudy](https://github.com/TimRudy)) 
* Apio stable version changed to 0.9.5  ([@obijuan](https://github.com/Obijuan))
* Upgrade to Oss-cad-suite 0.0.9  ([@obijuan](https://github.com/Obijuan))
* Test and fix code blocks with the tri-state feature ([@TimRudy](https://github.com/TimRudy)) 
* Test and fix hide/show of the tri-state feature ([@TimRudy](https://github.com/TimRudy)) 
* Organize Preferences menu and add hide/show of the tri-state feature ([@TimRudy](https://github.com/TimRudy)) 
* Update French translations ([@pcotret](https://github.com/pcotret)) 
* Add support for Theta Machines ETH4K ([@will-hut](https://github.com/will-hut))  
* Alchity-cu: Fix wrong pin numbers reported and fixed by @juanmicro
* Add OSX arm 64 native bundle ([@cavearr](https://github.com/cavearr))
* Improve OSX DMG generation with codesign capabilities ([@cavearr](https://github.com/cavearr))
* Upgrade to nwjs 0.83.0 ([@cavearr](https://github.com/cavearr))
* Added native support for OSX arm64 ([@cavearr](https://github.com/cavearr))
* Update japanese translation ([@kanade](https://github.com/kanade-k-1228))
* Fix problems with dmg package bundler for osx ([@cavearr](https://github.com/cavearr))
* Add "SysClkMhz" as global value ([@jojo535275](https://github.com/jojo535275))
* Support for signed ports ([@cavearr](https://github.com/cavearr))
* Improve name port pattern ([@cavearr](https://github.com/cavearr))
* Update compiler.js ([@jojo535275](https://github.com/jojo535275))
* Add support for inout ports  ([@cavearr](https://github.com/cavearr))

## Version 0.11 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/blob/main/Versions/0.11/icestudio-stable-0.11.png)  

* **Date**: 2023-Oct-09

### Summary

* **Apio**: 0.8.3
* **Apio Oss-cad-suite package**: 0.0.8
* **Node** upgraded ➡️ v20.1.0
* **NWJS** upgraded ➡️ 0.76.1 (**NOTE**: ARM uses NWJS 0.60)
* **New Boards**: Butterstick r10 & OrangeCrab r02
* Fixed CLK Pin in iCESugar-Pro board
* Collection Manager: Serveral improvements and position/size updated  

![](https://github.com/FPGAwars/icestudio-wiki/blob/main/Versions/0.11/colection-manager.png)

* Serial Terminal: Buf fixed in hex view
* Serial Terminal: More intuitive behaviour with all the possible combinations of config options (local echo,  flush, hex, on enter send)
* Github actions updated
* Wip: 0.10.1w202302160402
* Wip: 0.10.1w202302040102

## 0.10.1w202302160402

* Upgrades: ([@cavearr](https://github.com/cavearr)) (2023-Feb-16)
  * Node: 17.3.0 ➡️ 19.3.0
  * async:  1.5.2 ➡️ 3.2.4
  * jquery: 3.0.0 ➡️ 3.6.3

* Update of serial terminal plugin to v0.2 ([@jojo535275](https://github.com/jojo535275)) (2023-Feb-16)  
  * various functions added to make the serial monitor closer to a shell-like terminal
  * possibility to navigate and edit the entries, access to an history of the entries previously sent to serial port,....
    Read the "user manual" accessible when serial terminal window is opened  for more details  

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/Serial-term-v2-2.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/Serial-term-v2-1.gif)  

## 0.10.1w202302040102

This wip includes all the changes since **2022-May-14** (In which the stable branch was frozen):

* **New features**:
  * New edit-duplicate action with shortcut ([@mgesteiro](https://github.com/mgesteiro))  (2023-Feb-02)
  * Added edit-delete menu option/action ([@mgesteiro](https://github.com/mgesteiro)) (2023-Jan-30)
    ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/edit-duplicate-delete.png)  
    ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/duplicate-animation.gif)   
  * Serial monitor update ([@jojo535275](https://github.com/jojo535275)) (2022-Nov-28)
    - typo correction
    - added the option "CR only"
    - put the "CR+LF" as default option" !
    ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/serial-term.png)  
  * Better support python detection ([@cavearr](https://github.com/cavearr))  (2022-Nov-21)
  * Enable driver installation on apple silicon machines ([@Saij](https://github.com/Saij)) (2022-Nov-09)


* **Boards**:
  * Added the support of the Pico-Ice board ([@Fernando Mosquera](https://github.com/benitoss)) (2023-Jan-13)  
  * Add ft232 programer for colorligth i9 ([@jojo535275](https://github.com/jojo535275)) (2022-Dec-22)  
  * Alchitry-Cu board: Update information ([@Doom4535](https://github.com/Doom4535)) (2022-Nov-07)
  * Add colorligth i9_usb-blaste ([@jojo535275](https://github.com/jojo535275)) (2022-Nov-05)
  * Support for the MCH2022 badge board ([@cavearr](https://github.com/cavearr)) (2022-Jul-06)  
    ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10.1wip/mch22-splash.jpg)  
  * Colorligth i9 board ([@jojo535275](https://github.com/jojo535275)) (2022-May-29) 
 
* **Bugs fixed**:
  * Fix #628: Add RX and TX pin for icefun board ([@laulin](https://github.com/laulin))  (2022-Jun-03)
  * Fix save and save as into submodule ([@cavearr](https://github.com/cavearr)) (2022-May-24) 
  * Fixed the error "arch: brew not found in PATH" while installing driver ([@Saij](https://github.com/Saij)) (2022-Nov-19)  
  * Fix python executable detection ([@cavearr](https://github.com/cavearr)) (2022-Nov-22)  
  * Typos and cosmetic index.html. More cosmetic: homogenization of html tags and comments  ([@mgesteiro](https://github.com/mgesteiro)) (2023-Feb-01)   

* **Translations**:
  * Update Russian translation ([@aqumu](https://github.com/aqumu)) (2022-Jun-20)  
  * Update German Translation ([@RBEGamer](https://github.com/RBEGamer))  (2023-Jan-9)  
  * Automated languages translation percentage  ([@mgesteiro](https://github.com/mgesteiro))  (2023-Feb-03)

## Version 0.10 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.10/icestudio-stable-0.10.png)  

* **Date**: 2023-Feb-04

### Summary

* It includes all the features and bug fixes developed during the **wip** cycle. This wip cycle was frozen in 2022 May 14th  
* **NW** 0.60.0
* **Apio** 0.8.1 
* Apio **oss-cad-suite** 0.0.8
* First stable plugin version
* New moveable **collection panel**
* New **plugins panel**
* Many parts of the code have been refactored and documented
* Many bugs fixed

Thanks to all the people involve in Testing this version for releasing it as stable ([FPGAwars thread](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/a7tHv3Ghhhs/m/WECl0wq9AQAJ))

* [Demócrito](https://github.com/Democrito)  
* [Carlos Venegas](https://github.com/cavearr)  
* [Obijuan](https://github.com/Obijuan)  

### Summary of changes since 0.9 stable release:

* **New Features**:
  * Serial term plugin: ([@obijuan](https://github.com/Obijuan))
    * Local echo activated by default
    * Theme changed to dark 
    * Hex view mode added
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/serial-term-hex.png)
  * Plugin panel: it is auto-hiden when not used. It is shown again when the mouse pointer is over it ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/plugin-panel%20-autohide-01.gif)
  * Basic menu in the top bar (again) ([@obijuan](https://github.com/Obijuan))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/basic-menu.png)
  * First stable plugin version ([@cavearr](https://github.com/cavearr))
  * New moveable collection panel ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/collection-panel-01.png)
  * New plugins panel ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/plugins-panel-01.png)
  * Toolbox: New Paired Labels menu option: One input label and one output label can be placed at the same time, with the same name ([@obijuan](https://github.com/Obijuan))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/Paired-labels.gif)
* **Translations**:
  * Japanese translation added (by [@kanade-k-1228](https://github.com/kanade-k-1228))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/icestudio-japanese.png)
* **Bug fixed**: Many bugs fixed  ([@cavearr](https://github.com/cavearr)), ([@obijuan](https://github.com/Obijuan))
* **New boards supported**:
  * Added support for the iceWerx board ([@obijuan](https://github.com/Obijuan))
  * Added UPDuino v3.1 support,
* **Packages upgraded**:
  * Apio bumped to version 0.8.1 ([@obijuan](https://github.com/Obijuan))
  * Apio oss-cad-suite package bumped to 0.0.8 ([@obijuan](https://github.com/Obijuan))
  * **NW** upgraded: 0.58.0 ➡️ 0.60.0 (2022-01-07)  ([@obijuan](https://github.com/Obijuan))
  * **Chromium** updated: 95.0.4638.54 ➡️ 97.0.4692.71
  * grunt-contrib-jshint upgraded: 3.0.0 ➡️ 3.1.1 ([@obijuan](https://github.com/Obijuan))
  * angular-gettext upgraded ➡️ 2.4.2 ([@obijuan](https://github.com/Obijuan))
* Tools used for development:
  * **Node**: v17.3.0
  * **npm**: 8.5.5
* **Code refactoring**
  * GruntFile refactored, documented and simplified ([@obijuan](https://github.com/Obijuan))

## 0.9.2w202205140605

* Many Bug fixed ([@cavearr](https://github.com/cavearr))

* Serial term plugin: ([@obijuan](https://github.com/Obijuan))
  * Local echo activated by default
  * Theme changed to dark 
  * Hex view mode added

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/serial-term-hex.png)


* Added support for the iceWerx board ([@obijuan](https://github.com/Obijuan))

## 0.9.2w202205020505

* Apio bumped to version 0.8.1 ([@obijuan](https://github.com/Obijuan))
* Apio oss-cad-suite package bumped to 0.0.8 ([@obijuan](https://github.com/Obijuan))

* Plugin panel: it is auto-hiden when not used. It is shown again when the mouse pointer is over it ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/plugin-panel%20-autohide-01.gif)

* Icestudio windows have now a minimal size of 800x300 (Before they could be resize to almost 0 x 0) ([@obijuan](https://github.com/Obijuan))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/minimum-size.png)

## 0.9.2w202204190304

* Basic menu in the top bar (again) ([@obijuan](https://github.com/Obijuan))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/basic-menu.png)

* Code clean up, commented and refactored ([@obijuan](https://github.com/Obijuan))

* First stable plugin version ([@cavearr](https://github.com/cavearr))
 
* New moveable collection panel ([@cavearr](https://github.com/cavearr))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/collection-panel-01.png)

* New plugins panel ([@cavearr](https://github.com/cavearr))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.2wip/plugins-panel-01.png)

* **Color names** can now be **translated into any Languages**. Initially they has been translated into Spanish. For now the translated colors are only shown when creating or editing a label, but not in the Label Finder yet ([@obijuan](https://github.com/Obijuan))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/Translated-colors-spanish.gif)

## 0.9.1w202204070704

* Bug fixed: Pins assignments are not lost when re-sized ([@obijuan](https://github.com/Obijuan))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/bug-pins-copy-1.gif)

* Toolbox: New Paired Labels menu option: One input label and one output label can be placed at the same time, with the same name ([@obijuan](https://github.com/Obijuan))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/Paired-labels.gif)

* Japanese translation added (by [@kanade-k-1228](https://github.com/kanade-k-1228))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/icestudio-japanese.png)


## 0.9.1w202203220803

Many annoying Graphical Bugs has been fixed: ([@obijuan](https://github.com/Obijuan))

* **Bug fixed**: The current circuit shown on the screen was centered/resize to fit into the windows every time the window was moved or resized. This behaviour it is not ok when working with large design, in which you have to focus on a specific area. If you move/resize the windows you lose this area. Now it does not happen anymore:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/bug-no-fit-content-1.gif)

* **Bug fixed**: When labels were edited their color was lost and the default one set (fucshia). It does no longer happens. Now each label preserves its color when edited 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/bug-label-no-color-changed-1.gif)

* **Bug fixed**: When labels were edited and their bus size changed, they lost their colors. It has been fixed 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/bug-label-no-color-changed-2.gif)

* **Bug fixed**: When ports were edited to change their bus size, their vertical position was changed. It has been fixed: 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.1wip/bug-ports-no-position-changed-1.gif)

## 0.9.1w202203200503

* Tools used for development:
  * **Node**: v17.3.0
  * **npm**: 8.5.5
* NW upgraded: 0.58.0 ➡️ 0.60.0 (2022-01-07)  ([@obijuan](https://github.com/Obijuan))
* Chromium updated: 95.0.4638.54 ➡️ 97.0.4692.71
* GruntFile refactored, documented and simplified ([@obijuan](https://github.com/Obijuan))
* Arm Build script removed (included in the Gruntfile) ([@obijuan](https://github.com/Obijuan))
* Added UPDuino v3.1 support, modified UPDuino v3.0 PCF file to use --warn-no-port instead of -nowarn ([@vr2045](https://github.com/vr2045))

## 0.9.1w202202101202

* Tools used for development:
  * **Node**: v16.10.0
  * **npm**: 8.4.1
* NW upgraded: 0.54.1 ➡️ 0.58.0 (10-25-2021)  ([@obijuan](https://github.com/Obijuan))
* grunt-contrib-jshint upgraded: 3.0.0 ➡️ 3.1.1 ([@obijuan](https://github.com/Obijuan))
* Github actions: Node updated: 16.4.0 ➡️ 16.10.0 ([@obijuan](https://github.com/Obijuan))
* angular-gettext upgraded ➡️ 2.4.2 ([@obijuan](https://github.com/Obijuan))

## Version 0.9.0-1 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0-1/splash-version.png)

* **Date**: 2022-April-3

### Sumary

This is a **Bug fixed** release. It fixed a  **critical bug** that avoided to build circuits if icestudio was installed after March the 28th (2022)

Since 2022-March-28 the package [click](https://pypi.org/project/click/), used by APIO,  has been upgraded to the 8.1. Some deprecated functions in Apio are no longer available so the following error appeared any time a circuit was built:

```
There are errors in the design...
Error: module 'click'  has no attribute  'get_terminal_size'
```
![build-bug](https://user-images.githubusercontent.com/1286062/161424954-8d2f763c-c5ca-4c71-9e94-6e6d8fe38e84.png)

This bug has been solved in **apio 0.8.0.post1**. Icestudio 0.9.0-1 uses this version by default

## Version 0.9 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/stable-version-screenshot.png)  

* **Date**: 2022-Feb-10

### Summary

* It includes all the features and bug fixes developed during the **wip** cycle  
* The **Toolchain** has been updated. Now only the **OSS-CAD-Suite package** (via apio) is used  
* The **Basic** top menu has been moved to **Edit/Toolbox**. Now it is a moveble panel that can be located anyware  
* New **Label Finder** panel for searching for labels and chaging their names and colors  
* The **Collection manager** is shown on the right by default   
* **External dependencies**
  * **3.7** >= **Python** <= **3.9** (Python 3.10 is not still fully supported)
  * **Apio 0.8.0**
  * **Apio packages** used: [OSS-cad-Suite](https://github.com/FPGAwars/tools-oss-cad-suite/wiki) 0.0.7 (From [YosysHQ/OSS-CAD-SUITE](https://github.com/YosysHQ/oss-cad-suite-build): build 2021-06-27)

Thanks to all the people involve in Testing this version for releasing it as stable ([FPGAwars thread](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/nJD6iFSCX6w/m/9KrYsnRqAwAJ))

* Diego (vascodh): Tested on Win 10
* Demócrito: Tested on Win 10
* [Joaquim](https://github.com/jojo535275): Tested on Win 10
* mslider: Tested on Win10 and macOS Sierra 10.12.6
* [Carlos Venegas](https://github.com/cavearr): 
  * Linux Ubuntu 21.04
  * Ubuntu 21.10
  * Linux Arch
  * Window 10
  * Mac OSX Monterey in CPU M1
* Alejandro Mejia: Tested on MACOS Monterrey with M1 chip


### Summary of changes since 0.8 stable release:

* Icestudio Icons updated to the new style ([@obijuan](https://github.com/Obijuan))  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/icestudio-logo-label.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/icon.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/file_icons.jpg)  
* Spanish translation updated ([@obijuan](https://github.com/Obijuan))
* Plugin example updated ([@obijuan](https://github.com/Obijuan))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/example-plugin.png)
* Timeouts adjusted ([@cavearr](https://github.com/cavearr))
* Bug fixed: No notification error shown when checking for the toolchain the first time ([@obijuan](https://github.com/Obijuan))
* Update chinese translation ([@TheSnowfield](https://github.com/TheSnowfield)) 
* Translations FR & ES for label finder and menu edit ([@jojo535275](https://github.com/jojo535275)) 
* Fix bad render on load design in windows ([@cavearr](https://github.com/cavearr))
* Collection manager is automatically launched when icestudio is started ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/colection-manager.png)
* Added cache for collection manager database ([@cavearr](https://github.com/cavearr))
* Modify the about section with the very important people ;) ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/about.png)
* Checks for python 3.5 and 3.6 removed. Python version needed should be >= 3.7  ([@obijuan](https://github.com/Obijuan))
* Upgrade windows python executable to 3.9.9 version ([@cavearr](https://github.com/cavearr))
* Remove python 3.10 support for broken pip package in ubuntu 20.10 ([@cavearr](https://github.com/cavearr))
* Apio toolchain updated: ([@obijuan](https://github.com/Obijuan))
  - apio iverilog package no longer installed (oss-cad-suite is used instead)
  - apio packages ice40 and yosys no longer installed (oss-cad-suite is instead)
  - scons apio package is no longer installed. Pip scons 4.20 is used instead
  - Apio oss-cad-suite package version bumped to 0.0.7
  - Apio version 0.8.0 is now the default toolchain
  - Clean: unused functions removed
* **Basic Menu** moved to **Edit/Toolbox**:  ([@mslider](https://github.com/mSlider))
  - Shortcut: Ctrl+T
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Toolbox-01.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Toolbox-02.gif)  
* Addition of a cross closing button on the "floating toolbox" ([@jojo535275](https://github.com/jojo535275)) 
* Addition of tooltips to direct access icons ([@jojo535275](https://github.com/jojo535275)) 
* APIO_CMD: changed. External scons is executed when the development toolchain is installed ([@obijuan](https://github.com/Obijuan))
* Bug fixed: Verilog coment generation corrected (missing */) ([@obijuan](https://github.com/Obijuan))
* Code generation: Verilog comment headers not generated for the top entity ([@obijuan](https://github.com/Obijuan))
* Shortcut icons in the bottom bar for Verify, Build and Upload ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Tools-direct-access-1.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Tools-direct-access-2.gif)
* New Label Search panel available in the **Edit/Label Finder** menu ([mslider](https://github.com/mSlider)) (@mSlider)
  - Shortcut: Ctrl-F
  - Find labels and change their colors and names  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Label-finder-2.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/Label-finder.gif)
* Collection Manager: Style updated: ([mslider](https://github.com/mSlider)) (@mSlider)
* Support for ECP5-Mini boards ([Fernando Mosquera](https://github.com/benitoss))
* Fixed: Support for IceSugar Nano ([Fernando Mosquera](https://github.com/benitoss))
* Live reload when change between Themes (Thanks to [mslider](https://github.com/mSlider)) (@mSlider)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.9.0/theme-change.gif)

## 0.8.2w202201171101

* Spanish translation updated ([@obijuan](https://github.com/Obijuan))
* Reverted: Apio latest stable WIRED to 0.8.0 ([@obijuan](https://github.com/Obijuan))
* Plugin example updated ([@obijuan](https://github.com/Obijuan))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/example-plugin.png)
* Old icestudio logo icons replaced by the new one ([@obijuan](https://github.com/Obijuan))
* Timeouts adjusted ([@cavearr](https://github.com/cavearr))
* Bug fixed: No notification error shown when checking for the toolchain the first time ([@obijuan](https://github.com/Obijuan))

## 0.8.2w202201110401
* Update chinese translation ([@TheSnowfield](https://github.com/TheSnowfield)) 
* Translations FR & ES for label finder and menu edit ([@jojo535275](https://github.com/jojo535275)) 
* Fix bad render on load design in windows ([@cavearr](https://github.com/cavearr))
* Label-Forms: "color-dropdown" upgrade ([@mslider](https://github.com/mSlider))  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/Labels-dropdown.png)

## 0.8.2w202201090701
* Label Finder: ([@mslider](https://github.com/mSlider))
  - Reworked custom "color-dropdown" to add coloured badges next to the color's names
  - Added new color -> "LightGray"
  - Fix Light Theme css  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/label-finder-v2.3.jpg)
* The collection manager panel is refreshed When the menu->collections->reload option is clicked ([@cavearr](https://github.com/cavearr))
* Top bar blocks menu removed (Use the Toolbox instead: Ctrl+T) ([@cavearr](https://github.com/cavearr))
* Collection manager is automatically launched when icestudio is started ([@cavearr](https://github.com/cavearr))
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/colection-manager.png)
* Added cache for collection manager database ([@cavearr](https://github.com/cavearr))
* Modify the about section with the very important people ;) ([@cavearr](https://github.com/cavearr))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.2wip/about.png)

* Checks for python 3.5 and 3.6 removed. Python version needed should be >= 3.7  ([@obijuan](https://github.com/Obijuan))

## 0.8.2w202201070601

* Upgrade windows python executable to 3.9.9 version ([@cavearr](https://github.com/cavearr))
* Remove python 3.10 support for broken pip package in ubuntu 20.10 ([@cavearr](https://github.com/cavearr))
* Apio toolchain updated: ([@obijuan](https://github.com/Obijuan))
  - apio iverilog package no longer installed (oss-cad-suite is used instead)
  - apio packages ice40 and yosys no longer installed (oss-cad-suite is instead)
  - scons apio package is no longer installed. Pip scons 4.20 is used instead
  - Apio oss-cad-suite package version bumped to 0.0.7
  - Apio version 0.8.0 is now the default toolchain
  - Clean: unused functions removed
* ➡️Wip version changed to 0.8.2 ([@obijuan](https://github.com/Obijuan))

## 0.8.1w202201070601

* Toolbox:  ([@mslider](https://github.com/mSlider))
  - Change Shortcut key for open/close Toolbox -> Ctr+T (t = 84) (in macOS "meta+space" shortcut is used for a system search function)
  - Added Toolbox shortcut to "Edit" menu 
* Label-Finder upgrade v2.2  ([@mslider](https://github.com/mSlider))
  - Added Undo/Redo functions to label-Finder
  - Added "Tab key" shortcut to show/hide replace "Label Finder" tab
  - Fix in color selection boxes
  - Fix Undo/Redo label colors functions
  - Change InputLabel <=> OutputLabel in Toolbox to match actual Basic system convention
  - Auto-find when option "case sensitive" or "exact word" is toggled 
  - Fix Label-Finder for Buses
  - Fix filter for bad names in "search" and "new name" inputs
  - Added padding-right in "new name" field

## 0.8.1w202201030601

* Apio latest stable version wired to 0.8.0 (For testing purposes) ([@obijuan](https://github.com/Obijuan))
* Label Finder Fixes and upgrades: ([@mslider](https://github.com/mSlider))
  - Change only the part of the name that matches when replace.
  - Padding "search field" to not overlap with "found counter"
  - Change "Replace both" for "Replace All" only for "names"
  - Change "Replace Color" to "Change Color" to make this function independent

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/labelFinder_V2.1.gif)

## 0.8.1w202201020301

* Label Finder Upgrade: ([@mslider](https://github.com/mSlider))
  - Added Preferences->Label Finder menu option (thanks to Jo)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/label-finder-menu.png)
  - Added left/right keys shortcuts for faster navigation between matching labels
  - Added match options: "Exact"-> " and "Case Sensitive"-> Aa
  - Retractable advanced layout for replace functions 
  - Now can replace "name" and "color" of matching labels
  - The changes are permanent if save the file  
  ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/label-finder-V3-1.png)
* mods & fixes: ([@mslider](https://github.com/mSlider))
  - Add title to Toolbox Basic
  - Make toolbox Dragabble from title bar  
  ![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/basic-toolbox-menu.png)
* Addition of a cross closing button on the "floating toolbox" ([@jojo535275](https://github.com/jojo535275)) 
* Addition of tooltips to direct access icons ([@jojo535275](https://github.com/jojo535275)) 

## 0.8.1w202112300112

* "Label-Finder" Fixes ([@mslider](https://github.com/mSlider))  
  - Corrected "double indexing" when mixed blocks in the project
  - Added 'greyedout' non-matching labels

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/label-finder-V2-1.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/label-finder-V2-2.png)  

- Improved 'highlight' selection for both themes
* Add blkid attribute to html nodes to permit match between elements ([@cavearr](https://github.com/cavearr))
* Fix Light and Dark Themes for "Toolbox"  ([@mslider](https://github.com/mSlider))  
  - Moved and fixed colors from menu.css to dark.css and light.css
* Change "Search popup" to "Label Finder" ([@mslider](https://github.com/mSlider))  
* Improvement on the Label Finder: ([@mslider](https://github.com/mSlider))  
  - Filter: only labels
  - Added memory "lists" for future advanced functions (change color/name)
  - Added number of matched labels
  - Added "next" and "prev" buttons for navigate through matched labels
  - Fixed "highlight" styles
  - Fix to "Toolbox" font color in light theme

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/labelFinder_V1.gif)

## 0.8.1w202112281212

* APIO_CMD: changed. External scons is executed when the development toolchain is installed ([@obijuan](https://github.com/Obijuan))
* Bug fixed: Verilog coment generation corrected (missing */) ([@obijuan](https://github.com/Obijuan))
* Code generation: Verilog comment headers not generated for the top entity ([@obijuan](https://github.com/Obijuan))
* Floating Basic menu when pressing Ctrl+Space: ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/floating-basic-menu.gif)

* Shortcut icons in the bottom bar for Verify, Build and Upload ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/shortcut-icons-2.gif)

## 0.8.1w202112230812

* Label Search implementation "first tests"  (Thanks to [mslider](https://github.com/mSlider)) (@mSlider)
  - "Ctr+F" -> Search for labels
  - Fix: Collection Manager block filtering permissive

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/label-search.gif)  


## 0.8.1w202112171112
* Reduce sensible area of open Plugin-Menu button (Thanks to [mslider](https://github.com/mSlider)) (@mSlider)
* icePlugin Manager:(Thanks to [mslider](https://github.com/mSlider)) (@mSlider)
  - Updated styles for 'dark' and 'light' themes
  - Live reload when changes between themes
* Collection Manager: (Thanks to [mslider](https://github.com/mSlider)) (@mSlider)
  - fixed height 100% in manifest.json
  - Updates styles for 'dark and 'light' themes
  - Fixed panel height when the window shrink.
  - Tweaked some colors
  - Fixed close-panel button to match icePluginManger's style
* Support for ECP5-Mini boards ([Fernando Mosquera](https://github.com/benitoss))
* Fixed: Suppor for IceSugar Nano ([Fernando Mosquera](https://github.com/benitoss))

## 0.8.1w202112120512

* Live reload when change between Themes (Thanks to [mslider](https://github.com/mSlider)) (@mSlider)
  - Now it is not necessary to re-launch icestudio when change between 'light' or 'dark' theme.
  - Added "light.css" as close as the original and  fixed some color details.
  - Added autocomplete="off" in forms.

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.1wip/theme-update.gif)

## 0.8.1w202112090112

* Github actions:
  * Linux build: Updated to Ubuntu-20.04. Build node version bumped to 16.4.0
  * Arm build: Updated to Ubuntu-20.04. Build node version bumped to 16.4.0
  * Mac: Set virtual machine to macos-10.15. Build node version bumped to 16.4.0
  * Windows: Build node version bumped to 16.4.0 (But the virtual machine is still Ubuntu-18.04)


## Version 0.8 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.0/icestudio-version-notes.png)  

* **Date**: 2021-Dec-9

It includes all the features and bug fixes developed during the **wip** cycle  
The main effort of this release has been on **updating NWjs** and **Node**, clenning up and refactoring

* **Python 3.7** or higher is needed
* **Apio 0.7.6**
* **Apio packages** used:

| Apio package  | Version    |
|-------------- |---------   |
| oss-cad-suite | 0.0.3      |
| ecp5          | 2019.12.12 |
| yosys         | 2019.12.11 |
| ice40         | 2019.12.11 |
| verilator     | 1.0.0      |
| iverilog      | 1.1.1      | 
| dfu           | 2020.11.24 |
| fujprog       | 2020.10.6  |
| icesprog      | 1.0.0      |   
| scons         | 3.0.1      | 

Thanks to all the people involve in Testing this version for releasing it as stable ([FPGAwars thread](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/SQn8DC3aOmw/m/JR9V7lI6BgAJ)):

* Fernando Peral: Tested on OpenSuse 15.3. Alhambra II board
* Alexander Lang: Tested on Win 10 and Linux Mint. ULX3S and alhambra II boards
* [Joaquim](https://github.com/jojo535275): Win 10 and Ubuntu Linux (Virtual machine)
* [Carlos Venegas](https://github.com/cavearr): Ubuntu 20.04, Ubuntu 21.10, Arch linux, Windows 10 Pro, MacOSX BigSur (Intel), ARM

### Summary of changes since 0.7 stable release:

* Big NWjs upgrade!: 0.35.5 ➡️ **0.54.1** ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)
* Big Node upgrade!: Node upgrade: 11.6.0 ➡️ **16.4.0** ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)
* Aarch64 architecture added ([Carlos Venegas](https://github.com/cavearr)) (@cavearr)
* Select components on click: Just click on a component to select one or shift+click for multiple selection ([tschundler](https://github.com/tschundler)) (@tschundler)
* Version notes window: "Don't display" checkbox is toogled by clicking on the label ( [tschundler](https://github.com/tschundler)) (@tschundler)
* FleaFPGA-Ohm board added ([Fernando Mosquera](https://github.com/benitoss)) (@benitoss)
* Remove check for new stable version
* Optimizations: Large designs are rendered faster on the screen
  * Improve dom searching with cache in render system
  * Improve block placement performance 
* Bug fixed: Block selection
* CZech translation updated
* Remove timeouts needed in 32bit versions and old chrome engines
* Turkish translation added ([Ümit Solmaz](https://github.com/usnotv)) (@usnotv)
* Initial Support for iCESugar-nano board based on LP1K ([TinLethax](https://github.com/TiNredmc)) (@TiNredmc)
* iCEBreaker-bitsy1: ([seanybaggins](https://github.com/seanybaggins))(@seanybaggins )
  * Regenerated pinout.json with generate.py 
  * Created v0 and v1 pinouts.
  * Initial draft: pin mappings for the version 1  
* ECP5-Evaluation-Board added ([Fernando Mosquera](https://github.com/benitoss)) (@benitoss)
* Update translation FR and ES ([Joaquim](https://github.com/jojo535275)) (@jojo535275)
* Full height collection manager and graphic mods on the lock mode ( "back" button and "read only" area) ([Joaquim](https://github.com/jojo535275)) (@jojo535275)
* Change ace-editor theme to monokai in dark mode ([mslider](https://github.com/mSlider)) (@mSlider )

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.0/dark-theme-monokai.png)

* Bug Fixed: "IO connections change upon loading". Issues  #533  and #499 ([Joaquim](https://github.com/jojo535275))(@jojo535275)
* Collection manager appearance changed ([Joaquim](https://github.com/jojo535275)) (@jojo535275)

## 0.7.1w202111300411

* Dark mode monokai mod ([mslider](https://github.com/mSlider)). Change ace-editor theme to "theme-monokai" when select "dark" in icestudio and  default to "theme-chrome" when select "light"

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.0/dark-theme-monokai.png)

## 0.7.1w202109100309
* Initial Support for iCESugar-nano board based on LP1K ([TinLethax](https://github.com/TiNredmc))
* iCEBreaker-bitsy1: ([seanybaggins](https://github.com/seanybaggins))
  * Regenerated pinout.json with generate.py 
  * Created v0 and v1 pinouts.
  * Initial draft: pin mappings for the version 1  
* ECP5-Evaluation-Board added ([Fernando Mosquera](https://github.com/benitoss))
* Update translation FR and ES ([Joaquim](https://github.com/jojo535275))
* Full height collection manager and graphic mods on the lock mode ( "back" button and "read only" area) ([Joaquim](https://github.com/jojo535275))
* Aarch64 architecture added ([Carlos Venegas](https://github.com/cavearr))
* Bug Fixed: "IO connections change upon loading". Issues  #533  and #499 ([Joaquim](https://github.com/jojo535275))
* Collection manager appearance changed ([Joaquim](https://github.com/jojo535275))

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.8.0/dark-theme-monokai.png)

## 0.7.1w202108130708

* CZech tranlation updated. Thanks to **nerakino**
* Remove timeouts needed in 32bit versions and old chrome engines
* Turkish translation added, thanks to [Ümit Solmaz](https://github.com/usnotv) (@usnotv)
* Bug fixed: blocks selection

## Version 0.7.1w202108110608

* Remove check for new stable version
* Optimizations: Large designs are rendered faster on the screen
  * Improve dom searching with cache in render system
  * Improve block placement performance 
* Bug fixed: Block selection

## Version 0.7.1w202108080208

* Select components on click: Just click on a component to select one or shift+click for multiple selection (Thanks to [tschundler](https://github.com/tschundler))
* Version notes window: "Don't display" checkbox is toogled by clicking on the label (Thanks to [tschundler](https://github.com/tschundler))
* FleaFPGA-Ohm board added (thanks to [Fernando Mosquera](https://github.com/benitoss) (@benitoss))

## Version 0.7.1w202108020408

* Stabilization of NWjs 0.54.1
* Many Bug fixed

## Version 0.7.1w202107291007

* Big NWjs upgrade!: 0.35.5 ➡️ 0.54.1
* Node upgrade!: Node upgrade: 11.6.0 ➡️ 16.4.0
* Bug fixed: invalid SVG standard

## Version 0.7 (Stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.7.0/icestudio-version-notes.png)  

* **Date**: 2021-July-29th

It includes all the features and bug fixes developed during the **wip** cycle  
The main effort of this release has been on clenning up, refactoring, adding comments and upgrading packages

### Summary of changes since 0.6 stable release:

* **Apio** bumped to version **0.7.6**. Installed by default (stable toolchain)
* Apio system package has been replaced by oss-cad-suite (0.0.3)
* Only **stable version** of the **apio packages** are installed:

| Apio package  | Version    |
|-------------- |---------   |
| oss-cad-suite | 0.0.3      |
| ecp5          | 2019.12.12 |
| yosys         | 2019.12.11 |
| ice40         | 2019.12.11 |
| verilator     | 1.0.0      |
| iverilog      | 1.1.1      | 
| dfu           | 2020.11.24 |
| fujprog       | 2020.10.6  |
| icesprog      | 1.0.0      |   
| scons         | 3.0.1      |    

* Ace editor updated (1.4.12)
* Colorlight boards fully supported (Thanks to [Fernando Mosquera](https://github.com/benitoss) (@benitoss)) 
* Updated FPGA resources display. Thanks to [Joaquim](https://github.com/jojo535275) (@jojo535275)
* Support for 32-bits platform removed
* Icestudio Packages only generated for the following platforms (64-bits):
  * Linux 64-bits
  * MAC 64-bits
  * Window 64-bits
* gruntfile: reviewed and comments added
* Grunt: Packages removed:
  * grunt-usemin
  * grunt-ugly
  * grunt-wiredep
  * grunt-terser
* Packages upgraded:
  * grunt-contrib-clean upgraded  (1.0.0 ➡️ 2.0.0)
  * grunt upgraded (1.0.4  ➡️ 1.4.1)
  * grunt-angular-gettext (2.5.0 ➡️ 2.5.3)
  * grunt-cli (1.2.0 ➡️ 1.4.3)
  * grunt-contrib-compress (1.6.0 ➡️ 2.0.0)
  * grunt-contrib-jshint (1.1.0 ➡️ 3.0.0)
  * grunt-contrib-uglify (➡️ 5.0.1)
  * grunt-contrib-watch (1.0.0 ➡️ 1.1.0)
  * grunt-exec (1.0.0 ➡️ 3.0.0) 
  * grunt-zip (0.17.1  ➡️ 0.18.2)
  * load-grunt-tasks (3.5.0 ➡️ 5.1.0)
  * npm-platform-dependencies (0.0.12 ➡️ 0.1.0)
* Cleaning (Removed unused grunt custom tasks)
* Build tested with Node 12.13 (updated in the github action)
* Packages migrated from bower to npm
* Bower removed. All the packages are installed only from npm
* Many Bug Fixed


## Version 0.6.1w202107260407

* **Apio** bumped to version **0.7.6**. It fixes some errors messages when building, verifying and uploading
* Bug fixed: Moving blocks (Reported by [Joaquim](https://github.com/jojo535275) and Fixed by [Carlos Venegas](https://github.com/cavearr))

## Version 0.6.1w202107250907

* Packages migrated from bower to npm:
  * Angular
  * Angular-route
  * Angular-gettext
  * Angular-ui-bootstrap
  * Backbone
  * jQuery
  * jQuery-resize
  * Jointjs
  * Bootstrap
  * Select2
  * Alertify
  * Svg-pan-zoom
  * Snapsvg
  * Ace-builds
  * lodash
* Bower removed. All the packages are installed only from npm

## Version 0.6.1w202107241107

* Samples folder moved to the icestudio-wiki repo
* Packages removed:
  * grunt-usemin
  * grunt-ugly
  * grunt-wiredep
  * grunt-terser
  * grunt-replace


## Version 0.6.1w202107230607

* Cleaning (Removed unused grunt custom tasks)
* Build tested with Node 12.13 (updated in the github action)
* grunt-contrib-clean upgraded  (1.0.0 ➡️ 2.0.0)
* bower upgraded (1.8.0 ➡️ 1.8.12)
* grunt upgraded (1.0.4  ➡️ 1.4.1)
* grunt-angular-gettext (2.5.0 ➡️ 2.5.3)
* grunt-cli (1.2.0 ➡️ 1.4.3)
* grunt-contrib-compress (1.6.0 ➡️ 2.0.0)
* grunt-contrib-jshint (1.1.0 ➡️ 3.0.0)
* grunt-contrib-uglify (➡️ 5.0.1)
* grunt-contrib-watch (1.0.0 ➡️ 1.1.0)
* grunt-exec (1.0.0 ➡️ 3.0.0) 
* grunt-replace (1.0.1 ➡️ 2.0.2)
* grunt-zip (0.17.1  ➡️ 0.18.2)
* load-grunt-tasks (3.5.0 ➡️ 5.1.0)
* npm-platform-dependencies (0.0.12 ➡️ 0.1.0)

## Version 0.6.1w202107221107

* Support for 32-bits platform removed
* Packages generated for the following platforms:
  * Linux 64-bits
  * MAC 64-bits
  * Window 64-bits
* gruntfile: reviewed and comments added

## Version 0.6.1w202107211007

* **Apio** bumped to version **0.7.5**. Installed by default (stable toolchain)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.6.1w202107211007/install-01.png)

* Only **stable version** of the **apio packages** are installed:

| Apio package  | Version    |
|-------------- |---------   |
| oss-cad-suite | 0.0.3      |
| ecp5          | 2019.12.12 |
| yosys         | 2019.12.11 |
| ice40         | 2019.12.11 |
| verilator     | 1.0.0      |
| iverilog      | 1.1.1      | 
| dfu           | 2020.11.24 |
| fujprog       | 2020.10.6  |
| icesprog      | 1.0.0      |   
| scons         | 3.0.1      |    
 
* Apio system package has been replaced by oss-cad-suite (0.0.3)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.6.1w202107211007/install-02.png)

* Colorlight boards fully supported (Thanks to [Fernando Mosquera](https://github.com/benitoss) (@benitoss)) 

## Version 0.6.1w202107190607

* Updated FPGA resources display. Thanks to [Joaquim](https://github.com/jojo535275) (@jojo535275)

  * ECP5 FPGA example
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.6.1w20210719/resources-ecp5.png)

  * ICE40 FPGA example
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.6.1w20210719/resources-ice40.png)

## Version 0.6.1w20210715

* Ace editor updated (1.4.12)
* Fixed issues: [481](https://github.com/FPGAwars/icestudio/issues/481), [511](https://github.com/FPGAwars/icestudio/issues/511)

## Version 0.6 (stable)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.6.0/icestudio-version-notes.png)

It includes all the features and bug fixes developed during the **wip** cycle

* **Python 3.7** or higher is needed

### Summary of changes since 0.5 stable release:

* Apio version: 0.6.7
* Manu bug fixed on the installation of the toolchain on different platforms
* Submodule edition
* Clone blocks
* Generic blocks
* Optimizations
* Toolchain update: Nextpnr. ECP5 Family
* Initial Plugin system
* Dark Theme support
* iceRok Plugin: Measure your circuits!
* Support for new boards: ULX3S, EDU-CIAA-FPGA, Alchitry Cu, Fomu, Icesugar
* Ice-build folder
* Verilog generation improved
* Initial Collection manager menu

## Version 0.5.1n210224

Icestudio WIP build. Welcome to Icestudio! This version of Icestudio, introduces very important changes in its kernel. Icestudio is starting to use multithreading for plugins and some tasks, improving overall performance and allowing you to do tasks in parallel. We need your support to detect new bugs and receive your feedback. Thanks a lot to try this WIP version

* **Initial version of the Collection Manager**. [Carlos Venegas](https://github.com/cavearr) has implemented the initial version of the Collection manager. Now you can select components from different collections very easily. Thanks! 😀️

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n210224/collection-manager.gif)  

* **...From the FPGAwars community**
  * [Serial to hex block](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/6fdjytogYlA/m/WRXxfeUkAAAJ). Block for receiving a two-digit hexadecimal number via the serial port and convert it into an 8-bits binary number. Developed by [Democrito](https://github.com/Democrito). Thanks!
  * **Examples for the icesugar Board**. Developed by Aalku. All the information is locate on this repository [icestudio-iCESugar-Examples](https://github.com/aalku/icestudio-iCESugar-Examples)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n210224/RGB-Blink-iCESugar.png)  

  * **Focus of a Telescope with Icestudio and FPGA**. By Miguel Ginard. Click on the image to see the video on youtube

[![Click to see the youtube video](http://img.youtube.com/vi/pgqPBMcroy0/0.jpg)](https://www.youtube.com/watch?v=pgqPBMcroy0)

  * **Serial Studio and Icestudio** by [Obijuan](https://github.com/Obijuan)  Example of an [Icestudio circuit](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/mVYIFMHUzP0/m/mcoUi8G6CwAJ) that sends information though the serial port to the [Serial Studio](https://github.com/Serial-Studio/Serial-Studio)  application. A 4-bits counter is incremented every second and it is displayed on the Seial Studio graphical console

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n210224/serial-studio-1.png)   
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n210224/serial-studio-2.png)  

* **Acknowledgments**.  
  * This release has been possible thanks to the great work done by [Carlos Venegas](https://github.com/cavearr) (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!
  * Thanks Steinþór Hafsteinsson for the suggestion on renaming from nightly built to WIP (work in progress) 
 
  This is a WIP build and there can be some bugs. If you find one, please submit an issue at [Icestudio repository](https://github.com/FPGAwars/icestudio/issues). Write the tag [WIP] in the issue subject

Icestudio is part of the [FPGAwars](http://fpgawars.github.io/) community


## Version 0.5.1n210107

Icestudio nightly build (v0.5.1n210224). Welcome to Icestudio!. This version adds new boards an improvements to the iceRok plugin

* **Support for the icesugar board**. The [icesugar board](https://github.com/wuxx/icesugar) is now supported in Icestudio for Linux, Windows and MacOS thanks to [Alberto (aalku)](https://github.com/aalku)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/iCESugar.jpg)  

* **New ice-build folder**. Everytime you upload or sinthesize a design the ice-build folder is created. It contains all the intermediate files generated: verilog files, constraint files (.pcf), bitstream and so on. Just enter into that folder and have a look!

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/ice-build-folder.png)  

* **Icerok data file (capture.raw) available in the ice-Build folder**. The samples captured by the icerok probes are now written into the capture.raw file available in the ice-build folder

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/icerok-capture-file.png)  

This file can be opened from [PulseView](https://sigrok.org/wiki/PulseView)  

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/icerok-pulseview.png)  

* **Python environment: Manual setup**. The python environment for installing the toolchain can be set in: **Edit/Preferences/Python environment**. It is useful when you have installed different python version

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/icestudio-pythonenv.png)

* **Verilog Generation: block name and description added**. The verilog code generated by icestudio now includes comments with the name and descripcion of every block. This makes it easier to understand the generated code 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/icestudio-verilog.png)

* **Added scrollbars to board select menu**. The boards menu is getting a bit full, so [Kyle Lomen](https://github.com/KyleLomen) added a scrollbar. It does no matter the size of you window, you will have fully access to all the board. Thanks a lot, Kyle! 😀️

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/icestudio-scrollbar.png)

* **Added Python 3.9 to version check**. Thanks to [Kyle Lomen](https://github.com/KyleLomen)

* **Icemem Collection**. [Icemem](https://github.com/FPGAwars/iceMem): Icestudio collection for working with Memories. Install it and checkout all the examples!

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/iceMem-logo.png)

** *Icestudio Block for the TM1637 4-digit Display driver**, Developed by Alberto Nicas (altenife). All the information is locate on [this repository](https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Display%204x7%20TM1637)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201120/TM1637-altenife.png)

Check this vídeo to see how it works (Clik on the image to see the youtube video)

[![Click to see the youtube video](http://img.youtube.com/vi/F9NfgoNkp7c/0.jpg)](https://www.youtube.com/watch?v=F9NfgoNkp7c)

* **...From the FPGAwars community**. Projects and documentation generated by the FPGAwars community since the last nightly-build:
  * [16-bits RISC CPU in Verilog](http://www.ele.uva.es/~jesus/cpu_v2.tgz), by [Jesús Arias Alvarez](http://www.ele.uva.es/~jesus)
  * [Technical notebook 9: Memories](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.9:-Memorias).  Serie of [4 Youtube videos teaching about memories](https://www.youtube.com/watch?v=x2YvcWnVVhc&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=39%5D) (in Spanish), by [Obijuan](https://github.com/Obijuan)  

* **Acknowledgments**.  
  * This release has been possible thanks to the great work done by [Carlos Venegas](https://github.com/cavearr) (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!

Icestudio is part of the [FPGAwars](http://fpgawars.github.io/) community

## Version 0.5.1n201009

Icestudio nightly build (v0.5.1n201009). Welcome to Icestudio!. This version adds the new **iceRok plugin** and several new boards:

* **Initial Sigrok plugin**. Capture the signals in your designs and visualize them using [PulseView](https://sigrok.org/wiki/PulseView). Thanks to [Carlos Venegas](https://github.com/cavearr) 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/sigrok-example.gif)

* **iceRok Collection**. Find the probe blocks for capturing data and examples on how to use the Sigrok plugin in the [iceRok collection](https://github.com/FPGAwars/iceRok). Thanks to [Carlos Venegas](https://github.com/cavearr) 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/banner-icerok.png)  

* **Support for the ULX3S Radiona board improved**. Many people from the FPGAwars community have received their [ULX3S board](https://ulx3s.github.io/) during these days. The support has been completed in Linux (both synthesis and upload). In Mac and Windows currently, only synthesis is supported. In [this video](https://www.youtube.com/watch?v=JWnGnSOtm3I) the synthesis and upload of the Blinky example is shown. 

[![Click to see the youtube video](http://img.youtube.com/vi/JWnGnSOtm3I/0.jpg)](https://www.youtube.com/watch?v=JWnGnSOtm3I)

The improvements are based on the great work done by [Miodrag Milanović](https://github.com/mmicko)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/ulx3s.jpg)

* **Support for the EDU-CIAA-FPGA board**. The [EDU-CIAA-FPGA board](http://www.proyecto-ciaa.com.ar/devwiki/doku.php?id=desarrollo:edu-fpga) is fully supported. Many thanks to Roberto Dhios, Diego (vascodh), Facundo Larosa, Ramiro, Pablo V. and many others for their help in testing the board.

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/EDU-CIAA-FPGA.jpeg)

* **Initial support for the Alchitry Cu FPGA board**. [Andrew Goodney](https://github.com/agoodney) has provided support for the [Alchitry Cu board](https://alchitry.com/products/alchitry-cu-fpga-development-board). You can see the blinking lights in action on [this tweet](https://twitter.com/agoodney/status/1314080394573082625). Thanks Andrew!

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/Alchitry_CU_FPGA.jpg)

* **Preliminary support for the Fomu FPGA board**, by [Carlos Venegas](https://github.com/cavearr) Thanks a lot! 😀️

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/fomu.jpg)  

* **IceChips Collection**. [IceChips](https://github.com/TimRudy/ice-chips-verilog), is a library of all common discrete logic devices: The 74LS, 74HC, 74HCT family of chips, created by [Tim Rudy](https://github.com/TimRudy). Thank you very much

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/icechip-01.png)  

* **Camera OV7670: Video and color filtering**. The FPGA receives the video from the OV7670 camera, processes it and sends it to VGA. An 80x60 video image is displayed. Work done by [Felipe Machado](https://github.com/felipe-m). You can find more information on [this GitHub repo](https://github.com/JdeRobot/FPGA-robotics/tree/master/Projects/ComputerVision/ov7670_colorfilter) 

(Click on the Image to see the Video on Youtube)

[![Click to see the youtube video](http://img.youtube.com/vi/HEQOUGxpeGI/0.jpg)](https://www.youtube.com/watch?v=HEQOUGxpeGI)

* **From Nand to Tetris: Hack CPU core**. The Hack CPU from the [Nand2tetris project](https://www.nand2tetris.org/) and all its components are available in the [nand2tetris-icestudio](https://github.com/Obijuan/nand2tetris-icestudio) collection, by [Obijuan](https://github.com/Obijuan) 

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/Nand2tetris.jpg)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/Nand2tetris.gif)  

Thanks to [Carlos Venegas](https://github.com/cavearr) for adding support for the OLED display  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Versions/0.5.1n201009/Nand2tetris-OLED.png)  

* **Vídeo Tutorials**. The YouTube user ACADENAS has recorded 4 videos (in Spanish) to show how easy it is to create digital circuits using Icestudio:

(Click on the image to watch the video on youtube)

[![Click to see the youtube video](http://img.youtube.com/vi/gROVNLvCQz0/0.jpg)](https://www.youtube.com/watch?v=gROVNLvCQz0)

* ...And much more!! The FPGAwars community has been very active these months. Check out these other awesome projects!
  * [Tutorial on the use of I2C bus](https://github.com/Democrito/I2C_only_write) (read only mode) by [Democrito](https://github.com/Democrito)  
  * [Controller for the Atari Joystick](https://github.com/jcarolinares/ATARI-Joystick-FPGA-Driver) by [Julian Caro Linares](https://github.com/jcarolinares)  
  * [Multiboard Hello world serial examples](https://github.com/FPGAwars/Collection-stdio/tree/master/examples/Multi-board) by [Obijuan](https://github.com/Obijuan) 
  * [Matrix keyboard controller](https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Teclado%20Matricial%204x4) by [Alberto Nicás](https://github.com/altenife)  
  * [NEC IR Remote controller](https://github.com/altenife/Things-cosas-icestudio/tree/master/Bloques/Mando%20IR), by [Alberto Nicás](https://github.com/altenife)  
  * [Position control for stepper motors](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/v-gzvkIyNoI/m/7oGyU4R9AAAJ) by [Obijuan](https://github.com/Obijuan)  
  * [Breadboard shield for the Alhambra II board](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/p1Pdp_Cllt8) by [Carlos Venegas](https://github.com/cavearr)  
  * [Hardware Test Benches](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/8ZAsVxEbBP0) by [Obijuan](https://github.com/Obijuan) 
  * [Technical notebook 8: Web panels](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales)

* **Acknowledgments**.  
  * This release has been possible thanks to the great work done by [Carlos Venegas](https://github.com/cavearr) (Charliva at FPGAwars community and @cavearr at github or twitter). We all in the FPGAwars community appreciate it very much. You rock! Thank you very much!

Icestudio is part of the [FPGAwars](http://fpgawars.github.io/) community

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

## Version 0.4.0

- **Date**: 2019-08-30

### Support UP5K boards (#281)
- [iCEBreaker](https://github.com/icebreaker-fpga/icebreaker)
- [iCEBreaker bitsy](https://github.com/icebreaker-fpga/icebreaker)
- [UPDuino v1.0](http://gnarlygrey.atspace.cc/development-platform.html#upduino)
- [UPDuino v2.0](http://gnarlygrey.atspace.cc/development-platform.html#upduino_v2l)
- [FPGA 101 Workshop Badge Board](https://github.com/mmicko/workshop_badge)
- [iCE40 UltraPlus Breakout Board](http://www.latticesemi.com/en/Products/DevelopmentBoardsAndKits/iCE40UltraPlusBreakoutBoard)

### Bugfixes
- Fix FTDI issue in Windows (toolchain-icestorm 1.11.1)
- Fix low resolution retina and improve performance (#303)
- Fix clossing app with multiple windows (#304)
- Fix blank syntax error messages (#306)
- Fix regular expressions to parse error messages (#308)

### General
- Add cs_CZ translation (by nerakino)
- Add nl_NL translation (by @elektor-labs)
- Add el_GR translation (by @ratmole)
- Add ru_RU translation (by Олег Бахарев)
- Add it_IT translation (by @wifasoi)
- Use venv --always-copy flag only for Windows (#244)
- Improve navigation control
- Improve project conversions



## Version 0.3.3

- **Date**: 2018-09-16

### General
- Check apio debug settings for dist
- Update fr_FR translation (#254, #272 by @pcotret)
- Add Alhambra II pinout SVG (#257 by @EladioDM)
- Update eu_ES translation (#262 by @Lorea-Aldabaldetreku)
- Add de_DE translation (#263 by @PhilippvK)
- Add `Bootloader not active` for TinyFPGA boards
- Add prompt for selecting the board at the beginning
- Add Live command output: `View > Command output`
- Fix `removeAllCollections` for one item
- Fix translations for info blocks
- Use collection-default 0.3.3
- Fix selection-box render for info blocks
- Load translations of the default collection
- Enable pointer events for `details` tag in Info block
- Propagate double click for selected blocks
- Update apio to 0.3.6
- Update gl_ES translation (#273 by @xoan)




## Version 0.3.3-rc 

- **Date**: 2018-08-17

### Memory address (#250)
- Add `Address format` combo (bin, dec, hex)
- Refactor forms
- Improve forms style

### External collections (#251)
- Add `Edit > Preferences > External collections` form
- Refactor `Select > Collections`:
    - Default collection
    - Internal collections
    - External collections
- Reload collection when a block/example is saved
- Improve collections load speed
- Allow symbolic linked dirs as collections

### Support for TinyFPGA BX
- Add TinyFPGA BX information (#232 by @tinyfpga)
- Auto install `tinyprog` programmer

### General
- Update fr_FR translation (#240 by @pcotret)
- Update gl_ES translation (#245 by @xoan)
- Update es_ES translation
- Fix check toolchain (#246 by @set-soft)
- Fix project.version on save
- Fix restore input form values
- Improve Memory block BLIF errors
- Improve select box size
- Disable undo/redo while adding blocks
- Add `View > Toolchain output`
- Show scroll only on focus
- Refactor `Edit > Preferences > Board rules` menu
- Refactor `Select > Boards` menu
- Update documentation


## Version 0.3.3-beta

- **Date**: 2018-05-24

### Support Alhambra II (#227)
- Add PCF
- Add pinout
- Use Apio 0.3.3

### File format!
- New version 1.2
- Add Memory block
- No state (zoom, pan) information
- Improve version check. Add update message

### Memory block (#233)
- Add Basic > Memory block
- Contains: name + local flag + editor
- Exportable as a parameter
- Resizable block
- Use Verilog syntax highlight
- Generate an internal "list" file

### Improve Info block (#235)
- Add syntax highlight
- Render checkbox task list
- Improve render font size
- Improve rendering: fix tables

### General
- Fix installation bug Mac (#237)
- Improve block connectors (#223)
- Update eu_ES translation (#221 by @Lorea-Aldabaldetreku)
- Add Collections > Reload function
- Rotate constant port labels
- Wires avoid port labels :D
- Allow any character for I/O/Constant/Memory block names
- Improve findBlockInArea function
- Disable events in ports
- Improve toolchain status check
- Fix driver installer for Windows
- Update driver instructions for Windows (#208)
- Merge documentation repo in `docs` directory
- Blocks style (#238)
  - Allow empty names: optimize size
  - Increase blocks interactive border
  - Refactor header for I/O/Constant/Memory blocks
  - Improve blocks replacement

## Version 0.3.2 

- **Date**: 2018-04-14
- Fix drivers configuration for Windows
- Fix "profile not found" message
- Add Python packages management
- Add Chinese translation (#212 by @VladimirDuan)
- Install scons package from apio
- Update fr_FR translation (#216 by @pcotret)
- Update ca_ES translation (#217 by @fsayas)
- Update virtualenv package to v15.2.0
- Add virtualenv "--always-copy" option to avoid symlink issues
- Improve tmp build_dir management
- Allow Chinese chars in I/O/Constant blocks
- Improve blocks edition alerts
- Center replaced blocks
- Fix undo/redo bug with ace-builds v1.2.9


## Version 0.3.2-beta

- **Date**: 2018-02-03
- Update fr_FR translation (#181 by @pcotret)
- Add Kefir I SVG pinout (#182, #183 by @set-soft)
- Update Icezum Alhambre SVG pinout (by @obijuan)
- Add Breakout Board HX8K SVG pinout (#186 by @yomboprime)
- Update gl_ES translation (#188 by @danyd)
- Serial drivers (#192)
  - Refactor drivers configuration
  - Install drivers for the selected board (FTDI/Serial/None)
- Improve **Info block**
  - Fix zoom and font family
  - Add support for emoji and web links
  - Avoid interaction with wires
  - Toogle info block with double-click
- Add **Drag & Replace** blocks (#198)
- Add FFs and LUTs to FPGA resources (#199)
- Optimize FPGA resources detection
- Style improvements

### Support for TinyFPGA B2 (#193)
- Add TinyFPGA B2 information (#185 by @tinyfpga)
- Detect `bootloader` and `disconnected` errors
- Auto install `tinyfpgab` programmer

### Support for BlackIce (#195)
- Add BlackIce I information
- Add BlackIce II information
- Auto install `blackiceprog` programmer



## Version 0.3.1

- **Date**: 2017-11-01
- Add *iCE40-HX8K Breakout Board* SVG pinout (#173 by @yomboprime)
- Add `FPGA resources` section (#177)
  - View > FPGA resources
  - Show used/total resources for each board
- Update modals' style
- Add more *Kéfir I iCE40-HX4K* pins (#178 by @set-soft)
- Update Basque translation (#179 by @Lorea-Aldabaldetreku)
- Add *Olimex iCE40HX8K-EVB* pinout (#180 by @brianredbeard)
- Improve `Basic menu` style (fix for Mac OS)
- Detect yosys libffi error
- Fix cursor padding on zoom
- Improve menu auto show/hide behavior

## Version 0.3.1-rc

- **Date**: 2017-10-15
- Use zip instead of tar.gz (internal toolchain)
- Add `Project information` changes to undo stack
- Add clickable notification to install the toolchain
- Fix setup drivers in Linux from AppImage (#163)
- Refactor read/save files using Promises
- Check toolchain version on init
- Move up `Project information` menu option
- Export BLIF, ASC and Bitstream files
- Refactor apioRun using Promises
- Show/Hide tooltip in the selected blocks
- Allow enter in the selected blocks
- Remove `Reset view` menu option
- Improve footer: better breadcrumbs collapse
- Fix blocks offset on created
- Change header/footer colors
- Improve `endmodule` error detection in code blocks
- Detect errors in constant blocks
- Reset warning/error notifications
- Improve `toolchain install` notifications
- Add `setup drivers` clickable message before toolchain install
- Improve close alert
- Explicit include `.list` files in code blocks
- Use tmp build directories for each open window
- Improve menu show/hide/click behavior
- Update spanish translations


## Version 0.3.0

- **Date**: 2017-06-04
- Fix v/vh/list files installation from a collection
- Fix Python 32-bit in win32 installer (#153)
- Update eu_ES translations (#156 by @1138-4EB)
- Improve selected board/collection initialization
- Rearrange selected board/collection when lang changes
- Fix verilog errors detection in Windows
- Fix rules update on board change
- Enable code/info blocks scroll-zoom
- Improve clock render
- Enable Ctrl+U in code/info blocks
- Improve Verify errors
- Improve render style
- Fix content changes detection
- Check Alt key in shortcuts
- Update apio to 0.2.4:
  - Improve upload speed ~70%
- Fix restore I/O values on board change undo/redo
- Improve 'Project load' message
- Fix code block ports edition
- Check max bus size up to 96
- Update fr_FR translations (#159 by @pcotret)
- Update iCEstick IrDA_SD pin
- Update Default collection to 0.3.0
- Verify/Build/Upload optimization: run only if changed
- Show FPGA resources in upload command
- Improve code/info blocks zoom
- Update Icestudio logo


## Version 0.3.0-rc

- **Date**: 2017-03-30

#### Collections
- Fix adding multiple collections files
- Install README.md, .v, .vh and .list files from a collection
- Save included files when a project is saved
- Install the "Default collection" with npm install
- Edit collection name on install
- Add View > Collection info: README viewer

#### Verilog error detection: [video](https://www.youtube.com/watch?v=Cv_ZxP_pJvs)
- Detect and parse iverilog errors
- Detect and parse yosys errors
- Mark Generic block errors
- Mark Code block errors
- Add warning/error annotations to Code blocks

(Click on the image to watch the video)  
[![Click to see the youtube video](http://img.youtube.com/vi/Cv_ZxP_pJvs/0.jpg)](https://www.youtube.com/watch?v=Cv_ZxP_pJvs)


#### General
- Fix Project Information SVG management
- Windows installer: separate 32/64 bit installation
- Add linux [un]installer scripts
- Update galician translation (#142 by @xoan)
- Update basque translation (#143 by @Lorea)
- Update basque translation (#144 by @1138-4EB)
- Add catalan translation (#145 by @fsayas)
- Create AppImage packaging (also [grunt-appimage](https://www.npmjs.com/package/grunt-appimage) plugin)
- Add "Remove selected blocks" using "Back" key
- Improve Mac OS drivers management ([More information](https://github.com/FPGAwars/apio/wiki/FTDI-Drivers-flowchart-Mac-OS))
- Open Homebrew website when the notification is clicked
- Draw "Remove wire tool" at the end of the wire
- Package windows_(x86|amd64) toolchains
- Refactor mouse interaction ([More information](https://github.com/FPGAwars/icestudio/wiki))
- Improve blocks creation (move and click)
- Update french translation (#148 #149 #150 #151 by @pcotret)
- Add "missing xclip" notification
- Avoid to close menu on click
- Fit desing to window: open project and resize
- Apply translations to Info blocks
- Disabe Code/Info selection on blur
- Add Readonly property to Info block
- Add "language change" to the undo stack
- Update es_ES translation

## Version 0.3.0-beta3

- **Date**: 2017-02-14

#### Create Windows installer
- Uninstall previous version if required
- Install Python 2.7 if required
- Install Icestudio app
- Install Icestudio shortcut
- Register .ice files: open in Icestudio with double-click
- Uninstaller: remove toolchain, profile or collections

#### Add Board rules
- Output rules:
  - Initialize not used ports contained in the rules
- Input rules:
  - Applied to Code/Generic input ports
  - Detect not connected ports contained in the rules
  - Render port connection rule
- Add Edit > Preferences > Board rules > Enable/Disable
- Add View > Board rules
- Update rules on board change

#### Update Collections
- New structure:
  - blocks
  - examples
  - locale
  - package.json
- Validate collection before install
- Add File > Blocks section
- Recursive load of blocks and examples
- Manage translations for installed collections

#### General
- Update eu_ES translation (#129 by @Lorea-Aldabaldetreku)
- Store current board in the profile
- Filter Input & Output pins in the I/O blocks options
- Toggle selected block with right-click
- Add "Show clock" option in the Input blocks
- Refactor Shortcuts system
- Add Shorcuts for Mac OS X
- Group "keyboard arrow steps" in time
- Add resizer tool to Code/Info blocks
- Style improvements
- Manage paths with spaces and non-ASCII characters
- Add menu Select > Boards/Collections
- Bugfix verilog compiler: self-connected wires
- Apply zoom to Code/Info blocks content
- Paste on multiple Icestudio windows (copy also wires)
- Remember old port connections after Code block edition
- Detect project board on load
- Save profile when an attribute is set
- Update es_ES translation

Thanks to **Patripi** for the feedback and suggestions!


## Version 0.3.0-beta2

- **Date**: 2017-01-20

### Upgrade Edit menu
- Add Edit > Undo/Redo. Detect the following actions:
  - Add or remove a block
  - Add or remove a wire
  - Move a block or a blocks selection
  - Edit an I/O block: name, type and value
  - Edit a Constant block: name, type and value
  - Edit a Code block: ports, parameters and content
  - Edit an Information block: content
  - Change the board
- Add Edit > Cut
- Add Edit > Copy
- Add Edit > Paste
- Add Edit > Select all
- Add Edit > Fit content

### Multiple windows
- File > New: launch a new window
- File > Open: launch a new window if required
- File > Examples: launch a new window if required
- Add argument to the application: eg: ./icestudio /path/to/project.ice
- Show project changed state

### New project format 1.1
- Improve dependency management
- Update compiler to 1.1
- Add backwards compatibility (1.0, 0)

### Add collections
- Add Tools > Collections > Add
- Add Tools > Collections > Remove
- Add Tools > Collections > Remove all
- Add View > Collections

### General
- Update eu_ES translation (#121 by @Lorea-Aldabaldetreku)
- Add block tooltips (package.description)
- Add more _shortcuts_ (https://github.com/FPGAwars/icestudio/wiki)
- Improve blocks selection
- Move blocks selection with the arrow keys
- Minor style improvements
- Update blocks, examples and samples
- Change !"Virtual port" to "FPGA pin"
- Improve Basic menu style
- Light resources load on start (examples, blocks)
- Package without ZIP compression (Improve start performance on Windows)
- Remove unnecessary .so and .dll files from packaging
- Update POT file and es_ES translation



## Version 0.3.0-beta

- **Date**: 2016-12-23

### Constant block
- Add constant blocks
- Add local parameter flag
- Add parameters to Code blocks
- Add parameters to Generic blocks

### Project format
- New project format: version 1.0
- Insert compresed SVG in the project (using [SVGO](https://github.com/svg/svgo))
- Refactor project management: new project.service
- Add Edit > Preferences > Project information prompt
- Open, Save, Reset and pre-visualize the SVG image
- Update all compilers to new project format
- Backwards compatibility: notify and update "Old projects"

### Bus wires support
- Add Input/Output bus: using [x:y] notation
- Add Code block ports bus: using [x:y] notation
- Refactor blocks management: blocks service
- Update all compilers for bus wires management
- Prevent different wire size connections
- Add bus wires to Generic blocks

### General
- Update french translation (#110 by @Martoni)
- Add debouncer block (by @Obijuan)
- Add invalid connection notifications
- Remove templates (not used)
- Update bower dependencies
- Install libffi in Mac OS drivers configuration (thanks **Patripi**!)
- Sort Input/Output ports by position (x,y)
- Add File > Quit
- Check source code using JSHint
- Add contador (#118 by @C47D)
- Add virtual I/O ports (green)
- Check wrong port names
- Bug fixes and visual improvements
- Update examples and blocks to new project format
- Add project samples
- Update POT file and es_ES translation



## Version 0.2.3

- **Date**: 2016-12-01
- Detect system language
- Add iCE40-HX8K PCF pinout (#103 by @Democrito)
- Add multiple input prompt in Code block dialog
- Add warning notifications for invalid connections
- Add FPGA used resources notification
- Improve Verilog compiler
- Synchronize included files from a "Imported block"
- Fix translations in dialog buttons
- Add back link in block examination
- Add selected board in the footer
- Improve notifications: errors up to 30s
- Fix Code block shortcuts (Mac OS)
- Remove block using "Back" key (Mac OS)
- Include a base directory in the zip packages (#107)
- Remove grid: canvas truncate problem
- Add Ctrl+p to take a snapshot
- Add dot bifurcations in wires
- Fix SVG Pinout viewer (Windows)
- Little update in French translation (#109 by @pcotret)
- Minor style improvements and bug fixes

Thanks to **AlexTC** for the feedback and suggestions!



## Version 0.2.3-beta

- **Date**: 2016-11-21
- Improve development mode
- Add osx32 package
- Add Config > Tri-state block (#91 by @set-soft)
- Add French translation (#92 by @Martoni)
- Reorder File > Export menu
- Add grunt toolchain task to generate standalone distributions
- Add Toolchain > Reset default
- Add apio min/max version
- Add [Travis-ci packaging](https://travis-ci.org/FPGAwars/icestudio)
- Add [Travis-ci deployment](https://travis-ci.org/FPGAwars/icestudio)
- Reorder examples by board
- Update IceZUM Alhambra examples
- Remove \_build dir on start
- Add Apio version in Tools > Toolchain
- Refactor boards management
- Add View > PCF
- Add View > Pinout (SVG)
- Add View > Datasheet (url)
- Reorder Edit > Preferences
- Improve Drivers > Enable in Mac (thanks **AlexTC**)
- Improve translation system: using PO files


## Version 0.2.2

- **Date**: 2016-11-10
- Add Hex 7 Segments CC (#80 by @C47D)
- Add Hex 7 Segments CA (#81 by @C47D)
- Support [Kefir I](http://fpgalibre.sourceforge.net/Kefir/index.html) board (@set-soft)
- Add `default_nettype none` to generated verilog files
- Add Icestudio headers to generated files
- Add verilog header (.vh) files inclusion
- Add File > Export testbench
- Add File > Export GTKWave
- Compatible with apio-debian (#87 by @set-soft)
- Add Tools > Enable/Disable drivers for Linux, Mac and Windows
- Install gtkwave toolchain package (only for Windows)
- Update spanish translation
- Improve internet connection detection
- Add iceblink40 pinout (#90 by @Democrito)
- Minor fixes Windows and Mac OSX
- Use apio version [0.1.9, 0.2.0)


## Version 0.2.1

- **Date**: 2016-09-12
- Add mux/demux blocks (#66 by @C47D)
- Add pull-up/pull-up-inv blocks (#67 by @C47D)
- Add FF blocks (#75 by @C47D)
- Add full Spanish translation
- Add Galician translation (#73 by @xoan)
- Add Basque translation (#74 by @Obijuan)
- Improve block examination
- Add verilog files inclusion
- Remote host execution: Edit > Remote hostname
- Optimize json files size for distribution
- Support [iCE40-HX8K board](http://www.latticesemi.com/Products/DevelopmentBoardsAndKits/iCE40HX8KBreakoutBoard.aspx) (#68 by @C47D)
- Support [icoBOARD 1.0](http://icoboard.org/icoboard-1-0.html)


## Version 0.2.0

- **Date**: 2016-08-11
- Edit > Language: English, Spanish
- Add more logic gates
- Add logo
- Add dmg packaging
- Check input-config connections
- Recursive resources detection
- Sync list files
- Optimize >30% packages size
- Minor GUI improvements
- Increase apio exec maxBuffer


## Version 0.2.0-beta2 

- **Date**: 2016-07-20
- Add grid, pan (left-click) and zoom (wheel).
- Add selection tool (right-click).
- Improve blocks and wires appearance.
- Improve blocks and wires behavior.
- Add basic > info block.
- Edit code block ports by double-click.
- File menu: add basic examples.
- File menu: add templates.
- File menu: Export verilog and PCF.
- Edit menu: Add Image path.
- Add View menu and Reset view item.
- Tools menu: add verify (uses apio > icarus verilog).
- Tools menu: improve toolchain installation.
- Add config block: input-config (pullup).

## Version 0.2.0-beta1

- **Date**: 2016-06-29
- Rewrite all the application using:
  - nodejs
  - angularjs
  - jquery
  - grunt
  - bower
- GUI refactor using:
  - nwjs
  - jointjs
  - alerfityjs
  - bootstrap
  - ace editor
  - select2
- File menu: add new project
- File menu: add open project
- File menu: add examples
- File menu: add save
- File menu: add save as
- File menu: add import block
- File menu: add export as block
- Edit menu: add clear graph
- Edit menu: add clone selected + shortcut
- Edit menu: add remove selected + shortcut
- Boards menu: support multiple boards:
  - iCEstick
  - Icezum
  - Go board
- Tools menu: add build
- Tools menu: add upload
- Tools menu: add install toolchain:
  - Install and create a Python virtualenv
  - Install apio
  - Install system, scons, icestorm
- Tools menu: add remove toolchain
- Help menu: add view license
- Help menu: add documentation
- Help menu: add source code
- Help menu: add community forum
- Help menu: add about Icestudio
- Basic blocks:
  - code: contains a verilog editor
  - input & output: contains a FPGA I/O pin selector
- Bit blocks: 0, 1
- Logic blocks: and, not, or
- Add block examination
- Add breadcrumbs to allow navigation
- Add multiplatform packaging using grunt


## Version 0.1.0 
- **Date**: 2016-03-09
- Prototype release 

----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
