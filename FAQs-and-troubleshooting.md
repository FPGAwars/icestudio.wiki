[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Contents

* [Installation](#installation)  
  * [Windows](#windows)  
    * [Error: nw_elf.dll not found](#error-nw_elfdll-not-found)  
    * [Toolchain installation stalled at 30%](#toolchain-installation-stalled-at-30)  
  * [MAC OSX 11.4 Big Sur](#mac-osx-114-big-sur)  
    * [Error installing drivers. Homebrew is required](#error-installing-drivers-homebrew-is-required)  
* [Resources for debugging (developers)](#resources-for-debugging-developers)  
  * [Linux](#linux)  
  * [MAC](#mac)  
  * [Windows 10](#windows-10)  
* [Acknowledgments](#acknowledgments)  

-----

# Installation

## Windows

### Error: nw_elf.dll not found

When executing Icestudio I get this error message (In spanish)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/fault_dll.bmp)

* Reported by: [Demócrito](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/MkMEAyHKIbE/m/_wTdxzD_AQAJ)

* **Solution**: Just reinstall icestudio again and the problem should be gone (Solution provided by Democrito)

### Toolchain installation stalled at 30%

When installing the toolchain from icestudio, the installation bar freezes at 30%. I did not have problems with Icestudio in earlier versions

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Antivirus-error-01.png)


* Reported by: [Francisco Jose Carnero](https://github.com/fran-minas)  
* [Issue 512](https://github.com/FPGAwars/icestudio/issues/512)  
* **Solution**: (by [Francisco Jose Carnero](https://github.com/fran-minas))

The problem was the **Antivirus** preventing icetudio from executing external programs for downloading the toolchains

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Antivirus-error-02.png)  

**Steps to solve the problem**:

* Run "icestudio.exe" (nothing weird detected).
* Select install toolchain: at 10% the AVAST was activated automatically (automatic new advise in my toolbar) about "POSIBLE SOFTWARE MALICIOSO SE ESTÁ EJECUTANDO".
* AVAST gave me 2 options: remove the app (as a security measure) or trust it and add the "icestudio.exe" to the exclusion list. Select "include in the exclusion list", icestudio run and the toolchain install continued and finished satisfactorily.

The problem was not detected because the first time Icestudio was executed it did not show the previous messages from the Antivirus. After rebooting the computer and installing it again, the warning messages were display

After that, the installation completed successfully:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Antivirus-error-03.png)

## MAC OSX 11.4 (Big Sur)

### Error installing drivers: Homebrew is required

After sucessfully installing icestudio and the toolchains, when the **drivers are enabled** the message "Homebrew is required. Click here to install it" is shown up. After clicking the homebrew is not installed (icestudio cannot find homebrew)

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/MaxOS-11.4-homebrew-installation.png)

* Reported by: Alejandro Mejía on [this thread of the FPGAwas google group](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/MkMEAyHKIbE/m/oepeE4Q9CQAJ (In spanish)
* **More Information on the problem**:
  Icestudio 0.6.0 in Mac uses the **hombrebrew for the x86 runtime**. What is happening is that either the homebrew (for x86) is **not installed** or it is installed hombrew for the ARM runtime (and Icesutudio does not find it. Which will be solved in future releases) 
* **Solution**: (by Alejandro Mejía)

**Steps to solve the problem**:
* Install homebrew for the x86 (runtime)

# Resources for debugging (Developers)

In this section you can find **screenshots** and **log files** of succesfull installations of icestudio 0.6.0 on different platform, provided by users of the [FPGAwars google group](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre). This information is quite useful for detecting the cause of the failures. If you have an installation problem, generate an installation log and compare it with the correct one on your platform

## Linux


* Information provided by: [Obijuan](https://github.com/Obijuan)
* [icestudio.log](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/obijuan-icestudio.log): Installation log (plain text file) 
* **View/System info**:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/Obijuan-linux-01.png)

* **Screenshots of the installation**

  * Initial execution

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/Obijuan-linux-02.png)

  * Installing the toolchain
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/Obijuan-linux-03.png)  
  * Toolchain sucessfully installed
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/Obijuan-linux-04.png)  
  * Tools/Toolchains menu
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Linux/Obijuan-linux-05.png)  


## Mac 

* Information provided by: [Alejandro Mejía](https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/MkMEAyHKIbE/m/Tx4ngWlJCQAJ)
* [icestudio.log](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-icestudio.log): Installation log (plain text file) 
* **View/System info**:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-system-info.png)

* **Screenshots** of the sucessfull installation:
  * Executable file used
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-01.png)
  * Initial execution
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-02.png)
  * Installing the toolchain
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-03.png)  
  * Toolchain sucessfully installed
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-04.png)  
  * Drivers sucessfully installed
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-05.png)  
  * Tools/Toolchains menu
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/MAC/Alejandro-Mejias-install-06.png)  


## Windows 10

* Information provided by: [Obijuan](https://github.com/Obijuan)
* [icestudio.log](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-icestudio.log): Installation log (plain text file) 
* **View/System info**:

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-win10-01.png)

* **Screenshots of the installation**

  * Initial execution

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-win10-02.png)

  * Installing the toolchain
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-win10-03.png)  
  * Toolchain sucessfully installed
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-win10-04.png)  
  * Tools/Toolchains menu
![](https://github.com/FPGAwars/icestudio-wiki/raw/main/FAQs/Resources/0.6.0-rc2/Win10/Obijuan-win10-05.png)  


# Acknowledgments

Thanks a lot to all the people that has tested Icestudio and provided feedback for releasing the stable version and the information for answering the FAQs

* [Carlos Venegas Arrabé](https://github.com/cavearr) (Charliva, cavearr)  
* Alejandro Mejía
* [Demócrito](https://github.com/Democrito)
* Antonio García Pascual
* Rafa Couto
* Joaquim
* Alexander
* R-Hidalgo
* Angel Micelti
* Iker García
* Steinþór G. Hafsteinsson
* Obijuan


----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)