## Setup

To add a new plugin, we're going to use the devhelper tool.

1. Open a terminal at the root of the project and run ``python tools/devhelper.py``

2. Select option **2** (``Add a new service plugin``)

3. Specify the name of your plugin (**lowercase**, **without spaces**)

4. Open QtCreator, run qmake and build the application. Everything should build out of the box and your new plugin should appear in the preferences dialog. 

   *If it does not appear, try to rebuild the whole application. If it still does not appear feel free to open an issue on the tracker.*

5. You will find the code of you plugin under ``plugins/your_plugin_name``

## Implementing the plugin

You need to implement the following [interface](http://colinduquesnoy.github.io/MellowPlayer/doc/d5/dfb/class_i_extension.html).

An extension plugin is very generic, you may modify the appearance of the window (add new menus, setup stylesheets,...) and access the music player (e.g. to make a lyrics fetcher,...). There is an helper class you should get familar with: [Service](http://colinduquesnoy.github.io/MellowPlayer/doc/df/db6/class_services.html), this static class will let you access any part of the application.

## What did devhelper did?

A diff is better than a long explanation:

``` diff
diff --git a/app/app.pro b/app/app.pro
index 13bdbb2..7b2295d 100644
--- a/app/app.pro
+++ b/app/app.pro
@@ -25,18 +25,21 @@ greaterThan(QT_MAJOR_VERSION, 4): QT += widgets webkitwidgets
 
 # Add static plugins here (and in main.cpp)
 LIBS += -L.
+LIBS += -lmpp_bar
 LIBS += -lmpp_deezer
 LIBS += -lmpp_grooveshark
 LIBS += -lmpp_hotkeys
 LIBS += -lmpp_notifications
 
 win32 { # force relink app when a static lib changed.
+    PRE_TARGETDEPS += mpp_bar.lib
     PRE_TARGETDEPS += mpp_deezer.lib
     PRE_TARGETDEPS += mpp_grooveshark.lib
     PRE_TARGETDEPS += mpp_hotkeys.lib
     PRE_TARGETDEPS += mpp_notifications.lib
 }
 else { # force relink app when a static lib changed.
+    PRE_TARGETDEPS += libmpp_bar.a
     PRE_TARGETDEPS += libmpp_deezer.a
     PRE_TARGETDEPS += libmpp_grooveshark.a
     PRE_TARGETDEPS += libmpp_hotkeys.a
diff --git a/app/main.cpp b/app/main.cpp
index 6aefe1f..f934c18 100644
--- a/app/main.cpp
+++ b/app/main.cpp
@@ -22,6 +22,7 @@
 
 //---------------------------------------------------------
 // Add plugins here
+Q_IMPORT_PLUGIN(BarPlugin)
 Q_IMPORT_PLUGIN(DeezerPlugin)
 Q_IMPORT_PLUGIN(GroovesharkPlugin)
 Q_IMPORT_PLUGIN(HotkeysPlugin)
diff --git a/plugins/plugins.pro b/plugins/plugins.pro
index 15ae266..eb56adb 100644
--- a/plugins/plugins.pro
+++ b/plugins/plugins.pro
@@ -27,3 +27,4 @@ SUBDIRS += grooveshark
 SUBDIRS += hotkeys
 SUBDIRS += notifications
 SUBDIRS += deezer
+SUBDIRS += bar
```
