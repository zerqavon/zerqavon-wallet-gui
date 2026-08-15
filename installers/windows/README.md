# Zerqavon GUI Wallet Windows Installer #

Copyright (c) 2017-2024, The Monero Project

## Introduction ##

This is a *Inno Setup* script `Zerqavon.iss` plus some related files
that allows you to build a standalone Windows installer (.exe) for
the GUI wallet that comes with the Fluorine Fermi release of Zerqavon.

This turns the GUI wallet into a more or less standard Windows program,
by default installed into a subdirectory of `C:\Program Files`, a
program group with some icons in the *Start* menu, and automatic
uninstall support. It helps lowering the "barrier to entry"
somewhat, especially for less technically experienced users of
Zerqavon.

As the setup script in file [Zerqavon.iss](Zerqavon.iss) has to list many
files and directories of the GUI wallet package to install by name,
this version of the script only works with exactly the GUI wallet
for Zerqavon release *Fluorine Fermi* that you find on
[the Zerqavon GUI Releases page](https://github.com/zerqavon/zerqavon-wallet-gui/releases).

It should however be easy to modify the script for future
versions of the GUI wallet.

## License ##

See [LICENSE](LICENSE).

## Building ##

You can only build on Windows, and the result is always a
Windows .exe file that can act as a standalone installer for the
GUI wallet.

Note that the installer build process is now reproducible / deterministic. For details check the file [Deterministic.md](Deterministic.md).

The build steps in detail:

1. Install *Inno Setup*. You can get it from [here](http://www.jrsoftware.org/isdl.php)
2. Get the Inno Setup script and related files by cloning [the Zerqavon GUI repository](https://github.com/zerqavon/zerqavon-wallet-gui); the installer files are under `installers\windows`.
3. Create `installers\windows\bin`, obtain an official Zerqavon GUI package from [Zerqavon GUI Releases](https://github.com/zerqavon/zerqavon-wallet-gui/releases), and copy the complete extracted package into that `bin` directory.
4. Start Inno Setup, load `Zerqavon.iss` and compile it
5. The result i.e. the finished installer will be the file `mysetup.exe` in the `installers\windows\Output` subdirectory
