# Linux

Setup the [rules file](https://github.com/FPGAwars/apio/raw/master/apio/packages/80-icestick.rules)

```bash
sudo cp 80-icestick.rules /etc/udev/rules.d/
```

```bash
sudo service udev restart
```

# Windows

https://github.com/FPGAwars/libftdi-cross-builder/wiki#driver-installation

# Mac

Install [Homebrew](http://brew.sh/)

Install libftdi0

```bash
brew install libftdi0
```

Configure drivers
```bash
sudo kextunload -b com.FTDI.driver.FTDIUSBSerialDriver
sudo kextunload -b com.apple.driver.AppleUSBFTDI
```