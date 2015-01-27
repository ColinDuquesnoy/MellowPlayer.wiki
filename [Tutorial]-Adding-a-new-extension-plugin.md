## Setup

## Setup

To add a new plugin, we're going to use the devhelper tool.

1. Open a terminal at the root of the project and run ``python devhelper.py``

2. Select option **2** (``Add a new service plugin``)

3. Specify the name of your plugin (**lowercase**, **without spaces**)

4. Open QtCreator, run qmake and build the application. Everything should build out of the box and your new plugin should appear in the preferences dialog. 

   *If it does not appear, try to rebuild the whole application. If it still does not appear feel free to open an issue on the tracker.*

5. You will find the code of you plugin under ``plugins/your_plugin_name``