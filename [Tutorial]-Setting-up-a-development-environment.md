*This tutorial will guide you through the installation of the tools needed to work on MellowPlayer, it is meant for both developers and non developers.*

- [[Install the needed tools|[Tutorial]-Setting-up-a-development-environment#install-the-needed-tools]]
  - [[GNU/Linux|[Tutorial]-Setting-up-a-development-environment#gnulinux]]
  - [[Windows|[Tutorial]-Setting-up-a-development-environment#windows]]
  - [[OS X|[Tutorial]-Setting-up-a-development-environment#osx]]
- [[Compile and run|[Tutorial]-Setting-up-a-development-environment#compile-and-run]]


## Install the needed tools

### GNU/Linux

#### General instructions

Install **qt5**, **qt5-tools** and **qtcreator**. The exact package names will likely vary depending on the distribution.

For KDE Sc or Plasma5, you'll also need to install: ``KNotifications`` and ``KGlobalAccel``.

#### KaOS/ArchLinux

```bash
sudo pacman -S qt5 qt5-tools qtcreator
```

#### Ubuntu

```bash
sudo apt-get install qtbase5-dev qtbase5-dev-tools qt5-qmake qtbase5-private-dev libqt5webkit5-dev
```

If compiling with ``unity_support`` option enabled, you'll need to install the following extra packages:

```bash
sudo apt-get install libdbusmenu-qt5-dev
```

If compiling with ``kde_support`` option enabled, you'll need to install the following extra packages:

```bash
sudo apt-get install libkf5notifications-dev, libkf5globalaccel-dev
```
### Windows

MellowPlayer does not work well with Qt5 on Windows. At the moment, there is not other option than using
Qt4. This will likely change once the new Qt WebEngine starts supporting flash.

- download **qt-opensource-windows-x86-vs2010-4.8.6.exe** from the [Qt archives](http://download.qt.io/archive/qt/4.8/4.8.6/)
- install [Qt Creator](http://download.qt-project.org/official_releases/qtcreator/3.3/3.3.0/qt-creator-opensource-windows-x86-3.3.0.exe)
- install Visual C++ 2010 Express.
- [setup a kit](https://qt-project.org/doc/qtcreator-2.6/creator-targets.html) that will work with Qt 4.8.6
- download and install the latest version of [python](https://www.python.org/) (needed to run the devhelper tool)

### OS X

- install the latest [Qt SDK](http://www.qt.io/download-open-source/)

## Compile and run MellowPlayer

- Open QtCreator
- Open MellowPlayer.pro from QtCreator (Open Project).
- Build the application and make sure you can run if from the IDE before you start coding.
- Open a terminal at the root of the source directory (you can do this right from within QtCreator):

![Open a terminal](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/master/docs/_static/open-terminal.png)

- type this command: ```python tools/devhelper.py``` and make sure you can see the following menu:

![devhelper.py](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/master/docs/_static/devhelper-menu.png)

- Bravo! You finished the setup!

#### [[Next: Adding or updating a translation >>|[Tutorial]-Adding-or-updating-a-translation]]