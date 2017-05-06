## Structure

*The source code is located under the [src](https://github.com/ColinDuquesnoy/MellowPlayer/tree/master/src) directory.*

The project is divided into 3 parts:

- **app**: The application code which produce the MellowPlayer executable
- **lib**: The API library that makes the bridge between the Application and the Plugins.
           This is a small static library that contains only the object you need to interact with
           the application.
- **plugins**: A set of static plugins. There are two kinds of plugins: 
    - plugins for integrating a new music streaming service
    - generic plugins for extending the application

When you're adding a new plugin to the application, all you need to know is the small self-contained [API](http://colinduquesnoy.github.io/MellowPlayer/doc/index.html).

## Plugin system

The plugin system is based on Qt's [Plug & Paint Example](http://doc.qt.io/qt-5/qtwidgets-tools-plugandpaint-example.html). We choose to use static plugins instead of dynamic plugins (dll/shared object) to simplify both the deployment procedure and the documentation for adding new plugins.

The [devhelper](https://github.com/ColinDuquesnoy/MellowPlayer/blob/master/tools/devhelper.py) tool will help you to add the needed files for adding a new plugin that should compile fine and let you get started easily.

#### [[Next: Coding guidelines >>|coding-guidelines]]