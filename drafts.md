# Supported boards

## HX1K

| Board name | Interface |
|:-|:-:|
| [IceZUM Alhambra](https://github.com/FPGAwars/icezum) | FTDI |
| [Nandland Go board](https://www.nandland.com/goboard/introduction.html) | FTDI |
| [iCEstick Evaluation Kit](http://www.latticesemi.com/icestick) | FTDI |

## HX8K

| Board name | Interface |
|:-|:-:|
| [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA) | FTDI |
| [BlackIce](https://hackaday.io/project/12930-blackice-low-cost-open-hardware-fpga-dev-board) | Serial |
| [BlackIce II](https://github.com/mystorm-org/BlackIce-II) | Serial |
| [icoBOARD 1.0](http://icoboard.org/about-icoboard.html) | GPIO RPi |
| [Kéfir I iCE40-HX4K](http://fpgalibre.sourceforge.net/Kefir/) | FTDI |
| [iCE40-HX8K Breakout Board](http://www.latticesemi.com/Products/DevelopmentBoardsAndKits/iCE40HX8KBreakoutBoard) | FTDI |
| [iceFUN](https://www.robot-electronics.co.uk/icefun.html) | Serial |

## LP8K

| Board name | Interface |
|:-|:-:|
| [TinyFPGA B2](https://tinyfpga.com/b-series-guide.html) | Serial |
| [TinyFPGA BX](https://tinyfpga.com/bx/guide.html) | Serial |

## UP5K

| Board name | Interface |
|:-|:-:|
| [iCEBreaker](https://github.com/icebreaker-fpga/icebreaker) | FTDI |
| [iCEBreaker bitsy](https://github.com/icebreaker-fpga/icebreaker) | FTDI |
| [UPDuino v1.0](http://gnarlygrey.atspace.cc/development-platform.html#upduino) | FTDI |
| [UPDuino v2.0](http://gnarlygrey.atspace.cc/development-platform.html#upduino_v2l) | FTDI |
| [FPGA 101 Workshop Badge Board](https://github.com/mmicko/workshop_badge) | FTDI |
| [iCE40 UltraPlus Breakout Board](http://www.latticesemi.com/en/Products/DevelopmentBoardsAndKits/iCE40UltraPlusBreakoutBoard) | FTDI |
| [dadamachines doppler](https://dadamachines.com/product/doppler/) | samd51 on board |
| [iCESugar v1.5](https://github.com/wuxx/icesugar) | HID |
| [OK:iCE40 Pro](https://github.com/WiFiBoy/OK-iCE40Pro) | FTDI |

# Installation

You can install **stable** or **nightly** Icestudio versions.

Because Icestudio is in development proccess, until it rises to 1.0 version, we are recommending to install **nightly** Icestudio versions, that have the latest features.


* **GNU/Linux**

  1. Install [Python >= 3.5](https://www.python.org) and **xclip**
  2. For **stable** version, download and execute the [AppImage](https://github.com/FPGAwars/icestudio/releases)
  3. For **nightly** version, download it from [icestudio.io](https://icestudio.io)



* **Windows**

  1. For **stable** version, download and execute the [Windows installer](https://github.com/FPGAwars/icestudio/releases)
  2. For **nightly** version, download it from [icestudio.io](https://icestudio.io)
  

* **Mac OS**

  1. Install [Python >=  3.5](https://www.python.org) and [Homebrew](https://brew.sh)
  2. For **stable** version, download and execute the [DMG package](https://github.com/FPGAwars/icestudio/releases)
  3. For **nightly** version, download it from [icestudio.io](https://icestudio.io)

Check the [Documentation](http://icestudio.readthedocs.io/en/latest) for more information.

## Development

Install [Python >= 3.5](https://www.python.org/downloads/) and [Node.js](https://nodejs.org/), for windows developers nodejs version should be 10.17.x


[Atom](https://atom.io/) editor with [linter-jshint](https://atom.io/packages/linter-jshint) is recommended.

If you want to add blocks or examples, please contribute to [icestudio-blocks](https://github.com/FPGAwars/icestudio-blocks), [icestudio-examples](https://github.com/FPGAwars/icestudio-examples) or [collection-default](https://github.com/FPGAwars/collection-default).

## Download

```bash
git clone https://github.com/FPGAwars/icestudio.git
cd icestudio
```

### Install

```bash
npm install
```

### Execute

```bash
npm start
```


### Documentation

```bash
cd docs
make html
firefox _build/html/index.html
```

### Package

For building all platforms packages:

```bash
npm run build
```
| Target OS | Development OS | Output files |
|:---:|:-------------:|:-----------------:|
| GNU/Linux | GNU/Linux | (linux32,linux64).zip, (linux32,linux64).AppImage |
| Windows | GNU/Linux | (win32,win64).zip, (win32,win64).exe |
|  Mac OS | Mac OS | (osx32,osx64).zip, osx64.dmg  |


For testing development build only linux 64 packages:

```bash
npm run buildLinux64
```
| Target OS | Development OS | Output files |
|:---:|:-------------:|:-----------------:|
| GNU/Linux | GNU/Linux | linux64.zip, linux64.AppImage |


### Apio configuration

Apio backend is configured in the `app/package.json` file:

- `apio.min`: minimum version (>=)
- `apio.max`: maximum version (<)
- `apio.extras`: list of external Python programmers (*blackiceprog*, *tinyfpgab*)
- `apio.external`: load an external Apio package instead of the default one (e.g. */path/to/my/apio*)
- `apio.branch`: install Apio from the repository branch instead of PyPI.

An external Apio package can be also set on runtime using the `ICESTUDIO_APIO` environment variable.

### Troubleshooting

If you get this error `npm ERR! peerinvalid The package grunt@1.0.1 does not satisfy its siblings' peerDependencies requirements!`, try to update your **[nodejs](https://github.com/nodejs/node)** or execute:

```bash
npm update -g
```

[More information](https://github.com/angular-fullstack/generator-angular-fullstack/issues/431)

## Roadmap

There is a [Wishlist](https://github.com/FPGAwars/icestudio/wiki/Wishlist:-proposed-features) in the wiki with the features proposed by the Community. If you want to contribute with new features and ideas write in the [Google Group](https://groups.google.com/forum/#!forum/fpga-wars-explorando-el-lado-libre).

 We use the GitHub [issues](https://github.com/FPGAwars/icestudio/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc) to track the work and schedule our new features and improvements.

## Development Team

* **Jesús Arroyo Torrens**, creator [Github page](https://github.com/Jesus89)
* **Carlos Venegas Arrabé**,concepts and development [Github page](https://github.com/cavearr)
* **Juan González Gómez**, concepts and testing [Github page](https://github.com/Obijuan)

