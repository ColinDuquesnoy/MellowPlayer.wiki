## GNU/Linux

### KaOS
MellowPlayer is available from the [apps repository](), just run:

``` bash
$ sudo pacman -S mellowplayer
```

and start the program either by going in your application menu under the Multimedia/Internet category or run the following command in a terminal:

``` bash
$ MellowPlayer
```

### ArchLinux

MellowPlayer is available from the AUR, install it with your favorite AUR tool (e.g. yaourt).

Two different builds are available:
  - mellowplayer: a generic build that should works well on almost any desktop environment.
  - mellowplayer-kde: a version of MellowPlayer built specifically for KDE Sc/Plasma 5.

### Other distributions

You will have to compile from source. Grab the latest source release from the [official website]() and run the following commands:

``` bash
$ qmake-qt5
$ make
$ (sudo) make install
```

The list of build options and the required dependencies are listed in the [README]().

## OS X

Just grab the dmg image from the [official website]() (click on the **OS X folder**), drag and drop the MellowPlayer application in your **Applications** folder.

## Windows

Just grab the windows installer from the [official website]() (click on the **Windows folder**) and follow the instructions.