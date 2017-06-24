*This tutorial will guide you through the installation of the tools needed to work on MellowPlayer, it is meant for both developers and non developers.*

- [[Install the needed tools|[Tutorial]-Setting-up-a-development-environment#install-the-needed-tools]]
  - [[GNU/Linux|[Tutorial]-Setting-up-a-development-environment#gnulinux]]
  - [[Windows|[Tutorial]-Setting-up-a-development-environment#windows]]
  - [[OS X|[Tutorial]-Setting-up-a-development-environment#osx]]
- [[Compile and run|[Tutorial]-Setting-up-a-development-environment#compile-and-run]]


## Install the needed tools

## General instructions 

Download and install the latest [Qt SDK](http://www.qt.io/download-open-source/) for your platform

### GNU/Linux

In addition to Qt, ou need gcc >= 5 and libnotify development package.

### Windows

To use QtWebEngine, you need to compile MellowPlayer with MSVC 2015. You can get it by installing Visual Studio Community 2015.

## Compile and run MellowPlayer

- Open QtCreator
- Open CMakeLists.txt from QtCreator (Open Project).
- Build the application and make sure you can run it from the IDE before you start coding.
- Open a terminal at the root of the source directory (you can do this right from within QtCreator):

#### [[Next: Adding or updating a translation >>|[Tutorial]-Adding-or-updating-a-translation]]