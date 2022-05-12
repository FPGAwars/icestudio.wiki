[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Introduction

The development of icestudio is done in the **develop branch** of the repository. The version in development is called **WIP** (Work in Progress). During the **WIP cycle**, new features and improvements are added. It is not a stable version, in the sense that sometimes it is broken, until a fix is applied

After sometime, the development is frozen and **the release cycle** starts. During this cycle no new fetures are introduced, but only **fixing critical bugs** reported by the community. Once it is stabilized, the stable release is launch and a new WIP cycle begins

# Releasing a new stable version

The current fronzen versions are called **Release candidates** (rc). They are published in the release github page so that all the users can test them and report bugs. A typical release cycle will be  wip -> rc1 -> rc2 -> ... -> final stable

### Steps to release a new stable version

1. **Merge the develop branch** into the **master branch**
2. **Flag** that the version is in the **stable cycle**: Set the `WIP` constant to `false` in the `Gruntfile.js`
3. **Change** the message shown on the **version windows** in the file: `app/views/version.html`
4. **Write the new version** (Ex. *0.7.0-rc1*, *0.7.0-rc2*, *0.7.0*...) in the following files:
  * `package.json`
  * `package-lock.json`
  * `app/package.json`
  * `app/package-lock.json`
5. **Generate the executables** for all the platforms: Got to Github actions, select `Stable Release`, click on Run workflow menú, select stable release and click on the `Run workflow` green button

![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Release-stable/github-action-01.png)  


6. Spend time **testing** this new rc version. If there are bugs, fix them and repeat from step 4
7. If no bugs, generate the **final stable version** (without the rc letter in the version) 
8. Done!


----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)