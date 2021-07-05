[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Contents

* [Installation](#installation)  
  * [Windows](#windows)  
    * [Error: nw_elf.dll not found](#error-nw_elfdll-not-found)  
    * [Toolchain installation stalled at 30%](#toolchain-installation-stalled-at-30)  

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


* Reported by: [Francisco Jose Carnero](https://github.com/fran-minas) in 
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



----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)