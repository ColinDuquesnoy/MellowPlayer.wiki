## GNU/Linux

### KaOS

MellowPlayer is available from [KaOSx/apps](http://kaosx.us/packages/index.php?subdir=apps&sortby=name) repository, just run:

``` bash
$ sudo pacman -S mellowplayer
```
To start the program, either start it from your applications menu (*Multimedia/MellowPlayer*) or run the following command:

``` bash
MellowPlayer
```

### ArchLinux

MellowPlayer is available from the [AUR](https://aur.archlinux.org/), install it with your favorite AUR tool (e.g. yaourt).

Two different builds are available:
  - [mellowplayer](https://aur.archlinux.org/packages/mellowplayer/): a generic build that should works well on almost any desktop environments.
  - [mellowplayer-kde](https://aur.archlinux.org/packages/mellowplayer-kde/): a version of MellowPlayer built specifically for KDE Sc/Plasma 5.

To start the program, either start it from your applications menu or run the following command:

``` bash
MellowPlayer
```

### Other distributions

You will have to compile from source. Grab the latest source release from the [official website](http://colinduquesnoy.github.io/MellowPlayer/), extract the archive and run the following commands:

``` bash
$ qmake-qt5
$ make
$ (sudo) make install
```

To start the program, either start it from your applications menu or run the following command:

``` bash
MellowPlayer
```

The list of build options and the required dependencies are listed in the [README](https://github.com/ColinDuquesnoy/MellowPlayer/blob/master/README.md).

## OS X

Just grab the dmg image from the [official website](http://colinduquesnoy.github.io/MellowPlayer/) (click on the **OS X folder**), drag and drop the MellowPlayer application in your **Applications** folder.

## Windows

Just grab the windows installer from the [official website](http://colinduquesnoy.github.io/MellowPlayer/) (click on the **Windows folder**) and follow the instructions.