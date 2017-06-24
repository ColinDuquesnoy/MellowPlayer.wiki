
**THIS PAGE IS OUTDATED, it will be fixed when we'll work on issue** [#38](https://github.com/ColinDuquesnoy/MellowPlayer/issues/38)

## Setup

To add a new plugin, we're going to use the devhelper tool.

1. Open a terminal at the root of the project and run ``python tools/devhelper.py``

2. Select option 1 (``Add a new music streaming service plugin``)

3. Specify the name of your plugin (**lowercase**, **without spaces**)

4. Open QtCreator, run qmake and build the application. Everything should build out of the box and your new plugin should appear in the streaming service selection dialog. 

   *If it does not appear, try to rebuild the whole application. If it still does not appear feel free to open an issue on the tracker.*

5. You will find the code of you plugin under ``src/plugins/your_plugin_name``.

## Coding tips

Now begins the real task. Writing a music service plugin means implementing the following
interface: [IStreamingService](http://colinduquesnoy.github.io/MellowPlayer/doc/d9/d19/class_i_streaming_service.html)

Typically, you'll want to interact with the player using it's javascript API. You may use the ``runJavaScript`` to evaluate some JavaScript on the main web frame and get the result of the last evaluated statement.

We cannot give you much support once you get there, it's up to you to find and explore the JavaScript API of the service you want to integrate. Some services (such as grooveshark) have a well documented API some other have outdated document (Deezer) or non-existant documentation. In such cases, it's a good idea to use the builtin inspector (available only if you build the application in debug mode).

Some other services don't have a javascript at all, in that case you will need to manipulate the html content directly (or using JQuery).

## What did devhelper.py do?

A diff will explain that better than a long description:

``` diff
From 8d9858972bc6c6452a6f4da9b4b31dc1874f4977 Mon Sep 17 00:00:00 2001
From: ColinDuquesnoy <colin.duquesnoy@gmail.com>
Date: Tue, 27 Jan 2015 20:41:53 +0100
Subject: [PATCH] Create a plugin for the Foo music streaming service

---
 app/app.pro          |   3 ++
 app/main.cpp         |   1 +
 plugins/foo/foo.cpp  | 112 +++++++++++++++++++++++++++++++++++++++++++++++++++
 plugins/foo/foo.h    |  60 +++++++++++++++++++++++++++
 plugins/foo/foo.json |   1 +
 plugins/foo/foo.pro  |  29 +++++++++++++
 plugins/foo/foo.qrc  |   4 ++
 plugins/plugins.pro  |   1 +
 8 files changed, 211 insertions(+)
 create mode 100644 plugins/foo/foo.cpp
 create mode 100644 plugins/foo/foo.h
 create mode 100644 plugins/foo/foo.json
 create mode 100644 plugins/foo/foo.pro
 create mode 100644 plugins/foo/foo.qrc

diff --git a/app/app.pro b/app/app.pro
index 13bdbb2..6141969 100644
--- a/app/app.pro
+++ b/app/app.pro
@@ -25,18 +25,21 @@ greaterThan(QT_MAJOR_VERSION, 4): QT += widgets webkitwidgets
 
 # Add static plugins here (and in main.cpp)
 LIBS += -L.
+LIBS += -lmpp_foo
 LIBS += -lmpp_deezer
 LIBS += -lmpp_grooveshark
 LIBS += -lmpp_hotkeys
 LIBS += -lmpp_notifications
 
 win32 { # force relink app when a static lib changed.
+    PRE_TARGETDEPS += mpp_foo.lib
     PRE_TARGETDEPS += mpp_deezer.lib
     PRE_TARGETDEPS += mpp_grooveshark.lib
     PRE_TARGETDEPS += mpp_hotkeys.lib
     PRE_TARGETDEPS += mpp_notifications.lib
 }
 else { # force relink app when a static lib changed.
+    PRE_TARGETDEPS += libmpp_foo.a
     PRE_TARGETDEPS += libmpp_deezer.a
     PRE_TARGETDEPS += libmpp_grooveshark.a
     PRE_TARGETDEPS += libmpp_hotkeys.a
diff --git a/app/main.cpp b/app/main.cpp
index 6aefe1f..70000f9 100644
--- a/app/main.cpp
+++ b/app/main.cpp
@@ -22,6 +22,7 @@
 
 //---------------------------------------------------------
 // Add plugins here
+Q_IMPORT_PLUGIN(FooPlugin)
 Q_IMPORT_PLUGIN(DeezerPlugin)
 Q_IMPORT_PLUGIN(GroovesharkPlugin)
 Q_IMPORT_PLUGIN(HotkeysPlugin)
diff --git a/plugins/foo/foo.cpp b/plugins/foo/foo.cpp
new file mode 100644
index 0000000..e38f725
--- /dev/null
+++ b/plugins/foo/foo.cpp
@@ -0,0 +1,112 @@
+//---------------------------------------------------------
+//
+// This file is part of MellowPlayer.
+//
+// MellowPlayer is free software: you can redistribute it and/or modify
+// it under the terms of the GNU General Public License as published by
+// the Free Software Foundation, either version 3 of the License, or
+// (at your option) any later version.
+//
+// MellowPlayer is distributed in the hope that it will be useful,
+// but WITHOUT ANY WARRANTY; without even the implied warranty of
+// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+// GNU General Public License for more details.
+//
+// You should have received a copy of the GNU General Public License
+// along with MellowPlayer.  If not, see <http://www.gnu.org/licenses/>.
+//
+//---------------------------------------------------------
+
+#include "foo.h"
+
+//---------------------------------------------------------
+FooPlugin::FooPlugin()
+{
+    Q_INIT_RESOURCE(foo);
+}
+
+//---------------------------------------------------------
+const PluginMetaData &FooPlugin::metaData() const
+{
+    static PluginMetaData meta;
+    meta.name = "Foo";
+    meta.author = "YOUR NAME";
+    meta.author_website = "YOUR GITHUB PROFILE URL";
+    meta.version = "1.0";
+    meta.icon = QIcon("YOUR ICON PATH");
+    meta.description =tr("Music streaming service description");
+    return meta;
+}
+
+//---------------------------------------------------------
+QUrl FooPlugin::url() const
+{
+    return QUrl("YOUR SERVICE URL");
+}
+
+//---------------------------------------------------------
+void FooPlugin::play()
+{
+    this->runJavaScript("");
+}
+
+//---------------------------------------------------------
+void FooPlugin::pause()
+{
+    this->runJavaScript("");
+}
+
+//---------------------------------------------------------
+void FooPlugin::stop()
+{
+    this->pause();
+}
+
+//---------------------------------------------------------
+void FooPlugin::next()
+{
+    this->runJavaScript("");
+}
+
+//---------------------------------------------------------
+void FooPlugin::previous()
+{
+    this->runJavaScript("");
+}
+
+//---------------------------------------------------------
+void FooPlugin::seekToPosition(int position)
+{
+    Q_UNUSED(position);  // remove that if you implement this method.
+    this->runJavaScript("");
+}
+
+//---------------------------------------------------------
+PlaybackStatus FooPlugin::playbackStatus()
+{
+    return Stopped;
+}
+
+//---------------------------------------------------------
+SongInfo FooPlugin::currentSongInfo()
+{
+    SongInfo retVal;
+    return retVal;
+}
+
+//---------------------------------------------------------
+float FooPlugin::volume()
+{
+    return 1.f;
+}
+
+//---------------------------------------------------------
+void FooPlugin::setVolume(float volume)
+{
+    Q_UNUSED(volume);  // remove that if you implement this method.
+}
+
+//---------------------------------------------------------
+#if QT_VERSION < 0x050000
+Q_EXPORT_PLUGIN2( FooPlugin, FooPlugin )
+#endif
diff --git a/plugins/foo/foo.h b/plugins/foo/foo.h
new file mode 100644
index 0000000..97a7c12
--- /dev/null
+++ b/plugins/foo/foo.h
@@ -0,0 +1,60 @@
+//---------------------------------------------------------
+//
+// This file is part of MellowPlayer.
+//
+// MellowPlayer is free software: you can redistribute it and/or modify
+// it under the terms of the GNU General Public License as published by
+// the Free Software Foundation, either version 3 of the License, or
+// (at your option) any later version.
+//
+// MellowPlayer is distributed in the hope that it will be useful,
+// but WITHOUT ANY WARRANTY; without even the implied warranty of
+// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+// GNU General Public License for more details.
+//
+// You should have received a copy of the GNU General Public License
+// along with MellowPlayer.  If not, see <http://www.gnu.org/licenses/>.
+//
+//---------------------------------------------------------
+
+#include <QtCore>
+#include <mellowplayer.h>
+
+class FooPlugin:
+        public QObject,
+        public IStreamingService
+{
+    Q_OBJECT
+
+#if QT_VERSION >= 0x050000
+    Q_PLUGIN_METADATA(IID IStreamingService_iid
+                      FILE "foo.json")
+#endif
+    Q_INTERFACES(IStreamingService)
+
+public:
+    FooPlugin();
+    virtual const PluginMetaData& metaData() const;
+    //! Returns the FooPlugin URL
+    virtual QUrl url() const;
+    //! Plays the current song
+    void play();
+    //! Pauses the current song
+    void pause();
+    //! Stops the current song
+    void stop();
+    //! Skips to the next song
+    void next();
+    //! Skips to the previous song
+    void previous();
+    //! Seeks to the indicated position
+    void seekToPosition(int position);
+    //! Gets the current song info
+    SongInfo currentSongInfo();
+    //! Gets the player's playback status
+    PlaybackStatus playbackStatus();
+    //! Gets the player's volume
+    float volume();
+    //! Sets the player's volume
+    void setVolume(float volume);
+};
diff --git a/plugins/foo/foo.json b/plugins/foo/foo.json
new file mode 100644
index 0000000..9e26dfe
--- /dev/null
+++ b/plugins/foo/foo.json
@@ -0,0 +1 @@
+{}
\ No newline at end of file
diff --git a/plugins/foo/foo.pro b/plugins/foo/foo.pro
new file mode 100644
index 0000000..ab98034
--- /dev/null
+++ b/plugins/foo/foo.pro
@@ -0,0 +1,29 @@
+#----------------------------------------------------------
+#
+# This file is part of MellowPlayer.
+#
+# MellowPlayer is free software: you can redistribute it and/or modify
+# it under the terms of the GNU General Public License as published by
+# the Free Software Foundation, either version 3 of the License, or
+# (at your option) any later version.
+#
+# MellowPlayer is distributed in the hope that it will be useful,
+# but WITHOUT ANY WARRANTY; without even the implied warranty of
+# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+# GNU General Public License for more details.
+#
+# You should have received a copy of the GNU General Public License
+# along with MellowPlayer.  If not, see <http://www.gnu.org/licenses/>.
+#
+#----------------------------------------------------------
+
+TEMPLATE      = lib
+QT           += core gui widgets webkit network
+greaterThan(QT_MAJOR_VERSION, 4): QT += widgets webkitwidgets
+TARGET        = mpp_foo
+CONFIG       += plugin static
+HEADERS       = foo.h
+SOURCES       = foo.cpp
+RESOURCES    += foo.qrc
+DESTDIR       = ../../app
+INCLUDEPATH  += ../../lib/include
\ No newline at end of file
diff --git a/plugins/foo/foo.qrc b/plugins/foo/foo.qrc
new file mode 100644
index 0000000..6387069
--- /dev/null
+++ b/plugins/foo/foo.qrc
@@ -0,0 +1,4 @@
+<RCC>
+  <qresource prefix="/foo">
+  </qresource>
+</RCC>
\ No newline at end of file
diff --git a/plugins/plugins.pro b/plugins/plugins.pro
index 15ae266..b4ec339 100644
--- a/plugins/plugins.pro
+++ b/plugins/plugins.pro
@@ -27,3 +27,4 @@ SUBDIRS += grooveshark
 SUBDIRS += hotkeys
 SUBDIRS += notifications
 SUBDIRS += deezer
+SUBDIRS += foo
-- 
2.2.2
```

#### [[Next: Adding a new extension plugin >>|[Tutorial]-Adding-a-new-extension-plugin]]