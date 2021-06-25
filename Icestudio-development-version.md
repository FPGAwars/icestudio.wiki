[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Contents
 * [Introduction](#introduction)  
 * [Running the development version](#running-the-development-version)  
   * [Ubuntu-linux-20.04](#ubuntu-linux-2004)  
   * [Windows](#windows-10)  

# Introduction
The **latest development icestudio** can be found in the [develop branch](https://github.com/FPGAwars/icestudio) (it is the default branch when you clone it)  

# Running the development version

## Ubuntu Linux 20.04

Follow these steps:

### Installing dependencies

For running icestudio you need to install **node 10.17.0**. You can install it very easily with the [Node Version manager tool](https://github.com/nvm-sh/nvm) (nvm)

* **Install nvm**:

```
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.2/install.sh | bash
```
* **Close** the terminal and **open** it again. Nvm will be now ready
* **Install node 10.17.0**:

```
nvm install 10.17.0
```
* Print the **node version** for **checking** that everything is ok:

```
$ node -v
v10.17.0
```

### Clone the icestudio repo

```
git clone https://github.com/FPGAwars/icestudio.git
```

### Install the node dependencies

* Enter into the icestudio folder

```
cd icestudio
```

* Install the node dependencies:

```
npm install
```
### Run icestudio develop

Just type this command and icestudio will show up:

```
npm start
```

## Windows 10
TODO

## MAC
TODO

# Apio development version

The icestudio dev version uses the **apio development version**. When the toolchain is updated the **develop branch** from the [apio repo](https://github.com/FPGAwars/apio) is installed, so that the latest features are available for testing

The **icestudio/app/package.json** file should have the **apio.branch** attribute set to **"develop"**:

```json
"apio": {
    "min": "0.5.0",
    "max": "1.0.0",
    "extras": [
      "blackiceprog",
      "tinyfpgab",
      "tinyprog",
      "icefunprog"
    ],
    "external": "",
    "branch": "develop"
  },
```

When **apio.branch** is empty ("") the **master branch** is used (stable version)

----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)