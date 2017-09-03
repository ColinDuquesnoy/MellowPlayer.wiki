# Beta testing

If you find a bug while testing MellowPlayer, please [report it](https://github.com/ColinDuquesnoy/MellowPlayer/issues/new).


## Official Release

You can easily download the latest development snapshot from the [Continuous](https://github.com/ColinDuquesnoy/MellowPlayer/releases/tag/Continuous) release. 

The release contains:
- a Windows Installer
- a Mac OSX Dmg archive 
- GNU/Linux AppImage

## From sources

_This section is meant only for experienced users._

If the provided release does not suit you (e.g. because your favorite streaming service require a version of QtWebEngine built with proprietary codecs enabled), you can build MellowPlayer from sources using your own qt version if needed.

### Archlinux

#### Install dependencies

The following packages are required for testing MellowPlayer.

```bash
base-devel qt5-quickcontrols2 qt5-quickcontrols qt5-graphicaleffects qt5-webengine qt5-translations qt5-svg cmake git xorg-server-xvfb libnotify
``` 

You can use this [script](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/develop/scripts/env-setup/linux/archlinux-env-setup.sh
) to install all needed dependencies.

#### Download and build MellowPlayer

For testing, we have created a simple script that you can use to test the latest development version on ArchLinux.

The script automatically downloads all needed files and build the MellowPlayer application.

```bash
#!/usr/bin/env bash
#-----------------------------------------------------------------------------
#
# This file is part of MellowPlayer.
#
# MellowPlayer is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# MellowPlayer is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with MellowPlayer.  If not, see <http://www.gnu.org/licenses/>.
#
#-----------------------------------------------------------------------------
# author: ZeroDot1 https://github.com/ZeroDot1 , Colin Duquesnoy https://github.com/ColinDuquesnoy
# author website: https://goo.gl/k3nTZn , https://github.com/ColinDuquesnoy
# version: 2.1
# date time: 03.09.2017 21:19
#-----------------------------------------------------------------------------
clear
tput setaf 2
echo '##############################################################################'
echo '# Script to beta test MellowPlayer with Archlinux/AntergOS/Manjaro           #'
echo '# ************************************************************************** #'
echo '# https://github.com/ColinDuquesnoy/MellowPlayer/wiki/Beta-testing#archlinux #'
echo '##############################################################################'
sleep 2s
read -rsp $'Delete old MellowPlayer BETA build [$HOME/MellowPlayer-develop]. Press any key or wait 5 seconds to continue...\n' -n 1 -t 5;
rm -rf MellowPlayer-develop
read -rsp $'MellowPlayer Testbuild for Arch Linux. This action can take a few moments to complete. Press any key or wait 5 seconds to continue...\n' -n 1 -t 5;
echo 'Create Working Folder [./MellowPlayer-develop]'
mkdir MellowPlayer-develop && pushd MellowPlayer-develop
echo 'Download [ColinDuquesnoy/MellowPlayer/archive/develop.zip] . . . . .' 
tput sgr0
wget --verbose --referer=https://github.com/ -t 20 --no-check-certificate https://github.com/ColinDuquesnoy/MellowPlayer/archive/develop.zip
tput setaf 2
echo 'Unzip [develop.zip to $HOME/MellowPlayer-develop/MellowPlayer-develop] and Make [This action can take a few moments to complete]'
unzip develop.zip
pushd MellowPlayer-develop
echo 'Compile in release mode . . . .'
sleep 1s
tput sgr0
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib
make
tput setaf 2
popd
popd
echo 'Run MellowPlayer . . . have fun!'
echo 'If you find a bug while testing MellowPlayer, please report it.'
echo 'https://github.com/ColinDuquesnoy/MellowPlayer/issues'
sleep 2s
MellowPlayer-develop/MellowPlayer-develop/src/MellowPlayer --log-level 1
```