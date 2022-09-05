[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Contents

* [Introduction](#introduction)  
* [Installation on Linux](#installation-on-linux)  
  * [Ubuntu 20.04](#ubuntu-2004)  
    * [Step 1: Installing the dependencies](#step-1-installing-the-dependencies)  
    * [Step 2: Downloading icestudio](#step-2-downloading-icestudio)  
    * [Step 3: Give executable permisions to the icestudio appimage file](#step-3-give-executable-permisions-to-the-icestudio-appimage-file)  
    * [Step 4: Running icestudio](#step-4-running-icestudio)  
    * [Step 5: Select your default board](#step-5-select-your-default-board)  
    * [Step 6: Installing the toolchains](#step-6-installing-the-toolchains)  
    * [Step 7 (Last step): Installing the driver](#step-7-last-step-installing-the-driver)  

------------

# Introduction 

Icestudio needs the following tools to work. Make sure you have installed them before running icestudio:

* [Python 3.7 or higher](https://www.python.org/). Python interpreter. It is very likely that you already have it installed
* [Python venv module](https://docs.python.org/3/library/venv.html). Python virtual environment. On some platforms it is installed when intalling the python interpreter

**NOTE for OpenSuse 15.3 users**: This distribution installs python 3.6, which is not compatible with Icestudio. You need to install python 3.7 or higher

# Installation on Linux

## Ubuntu 22.04

TODO

### Step 1: Installing the dependencies

```
sudo apt install python3 python3-pip python3-venv xclip libfuse2
```

For the next steps follow the instruction for Ubuntu 20.04

## Ubuntu 20.04

### Step 1: Installing the dependencies

```
sudo apt install python3 python3-pip python3-venv xclip
```

### Step 2: Downloading icestudio

Download the executable file from the [github Releases page](https://github.com/FPGAwars/icestudio/releases/)  

For example, for instaling the **0.6.0 version** on **Linux 64 bits**, this is the file you would download: [icestudio-0.6.0-linux64.AppImage](https://github.com/FPGAwars/icestudio/releases/download/v0.6.0/icestudio-0.6.0-linux64.AppImage)

### Step 3: Give executable permisions to the icestudio appimage file

You can do it directly from the **file manager**....

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-01.gif)

...or you can give permission from the **command line**. Go inside the folder were you downloaded the icestudio appimage and type this command:

```
chmod +x icestudio-0.6.0-linux64.AppImage
```

### Step 4: Running icestudio

Just **doble click** on the **icestudio appimage** file to **run it**

The first time you run it this window pops up:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-04.png)

You can either click **yes** or **no**. (It just creates a .desktop file in your `~/.local/share/applications` local folder)  

Then the Icestudio main window shows up:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-05.png)

Finally click on the **Close** button

You can see the whole process on this animation

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-02.gif)

Alternativelly you can execute the app image from the **command line**:

```
./icestudio-0.6.0-linux64.AppImage
```

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-06.png)

### Step 5: Select your default board

The first time you run icestudio it will ask you to **select a board**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-07.png)

Just pick one from the list (it can be changed later on the **Select/Board** menu option):

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-08.png)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-09.png)

Click on **OK** when done

Two new notifications will show up on the bottom right. The green one indicates that the board has been selected and icestudio is ready. The yellow notification is the next step to follow: Installing the toolchains.

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-10.png)

It can also be done later with the option **Tool/Toolchains/Install** from the menu

### Step 6: Installing the toolchains

At this point you will be abe to **create** and **view** icestudio circuits. But if you want to build them and upload them into your FPGA board you need to **install the toolchains**

Click on the yellow notificacion from the previous step or click on the **Tools/Toolchains/Install** menu option. You need internet conection for this steps, as the toolchains should be downloaded. You can also [install the toolchains manually](https://github.com/FPGAwars/icestudio/wiki/Installing-the-Toolchains-from-outside-icestudio)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-11.png)

Click on **OK**

* **Initially** the **python virtual environment** (venv) will be created

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-12.png)  

* Then the **python packages are installed** in the virtual environment, using the pip tool from this environment. These packages are [apio](https://pypi.org/project/apio/) and some programmers for different boards: [Blackiceprog](https://pypi.org/project/blackiceprog/), [Tinyfpgab](https://pypi.org/project/tinyfpgab/), [Tinyprog](https://pypi.org/project/tinyprog/), [icefunprog](https://pypi.org/project/icefunprog/)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-13.png)

**Notice** that these python tools **are installed in the Virtual environment**, so that they **DO NOT interfere** with other python packages installed on your machine

* **Finally** all the **apio packages** are installed. This is the most important part as it contains the tools for doing the **synthesis**, **place and route** and **verification** for the different FPGA families. These packages are **downloaded** from their **repos on github**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-14.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-15.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-16.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-17.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-18.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-19.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-20.png)  
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-21.png)

* **Installation completed!**. When the installation is finished a green notification on the bottom right will be shown: **Toolchain installed**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-22.png)

The yellow notification is the next step to follow: **Installing the Drivers**

### Step 7 (Last step): Installing the Driver
 
At this point you will be abe to **verify** and **build** circuits (create the bitstreams). But if you want to upload them into your FPGA board you have to **grant Icestudio access to your USBs**. It requires **privilegde access**

For enabling the Driver just click on the white box ("Click here to enable the Drivers") or do it with the **Tools/Drivers/Enable** menu option. You will be asked to enter your **user password**

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-23.png)

After enabling the driver just **unplug** and **reconnect** the board. You are done!

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Installation/Linux-ubuntu-20-04-24.png)

On Linux, what the **Enable driver menu option does** is to create the `/etc/udev/rules.d/80-fpga-ftdi.rules` file. This file grants the user access to the USB

You can also create it **manually** if you are an advanced linux user ([Installing the Drivers from outside icestudio](https://github.com/FPGAwars/icestudio/wiki/Installing-the-Drivers-from-outside-icestudio))  


----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)