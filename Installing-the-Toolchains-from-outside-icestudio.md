Icestudio will install all the toolchains needed the first time is executed. Or you can do it manually from the **Tools/Toolchian/Install** menu option.

But it may ocurr that for whatever the reason (a bug or an uninstalled dependency) the toolchain cannot be installed

These are the steps you should follow in order to install the toolchains manually from the command console, outside icestudio

## Ubuntu 20.04

### System setup

* Install **python3**:

```
sudo apt install python3
```

* Install the python **virtual environment** (venv)

```
sudo apt install python3-venv
```

### Installing the virtual environment

* Go to your **home folder** and enter into the **.icestudio** directory. That folder is created the first time icestudio is executed and it stores the configuration and the installed toolchains

```
cd ~/.icestudio
```

* **Remove** all the files and folders within the **.icestudio directory**. You can do it graphically form the file manager or in the command line:

```
rm -r *
```
* Install the python virtual environment with this command:

```
python3 -m venv venv
```

### Installing Apio within the virtual environment



