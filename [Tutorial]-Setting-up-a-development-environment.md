This tutorial will guide you through the installation of the tools needed to work on MellowPlayer.

This tutorial is meant for both developers and non developers (e.g. translators).

To setup a development environment, you'll need to install:

- the latest Qt SDK
- Qt Creator
- Python (used for an internal development helper tool).

The exact steps needed to install those tools on your favorite platform are described in the below sections.

### GNU/Linux

- install **qt5** and **qt creator**. The exact package names will likly vary depending on your distribution.
  On KDE, you'll also need to install: Khttps://github.com/ColinDuquesnoy/MellowPlayer/wiki/%5BTutorial%5D-Setting-up-a-development-environment/_edit#Notifications and KGlobalAccel.   

### Windows

- download **qt-opensource-windows-x86-vs2010-4.8.6.exe** from the [Qt archives](http://download.qt.io/archive/qt/4.8/4.8.6/)
- install [Qt Creator](http://download.qt-project.org/official_releases/qtcreator/3.3/3.3.0/qt-creator-opensource-windows-x86-3.3.0.exe)
- [setup a kit](https://qt-project.org/doc/qtcreator-2.6/creator-targets.html) that will work with Qt 4.8.6
- download and install the latest version of [python](https://www.python.org/)

### OS X

- install the latest Qt SDK

## Checking the installation

- open the project in Qt Creator
- make sure you can build the project and that you can run the application you just built.
- open a terminal at the root of the source directory (you can do this right from within QtCreator):

![Open a terminal](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/master/docs/_static/open-terminal.png)

- type the following command: ```python devhelper.py``` and make sure you see the below menu:

![devhelper.py](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/master/docs/_static/devhelper-menu.png)

#### [[Next: Adding or updating a translation >>|[Tutorial]-Adding-or-updating-a-translation]]