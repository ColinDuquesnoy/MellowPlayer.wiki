## Setup

To add a new plugin, we're going to use the devhelper tool.

1. Open a terminal at the root of the project and run ``python devhelper.py``
2. Select option 1 (``Add a new music streaming service plugin``)
3. Specify the name of your plugin (lowercase, without spaces)
4. Open QtCreator, run qmake and build the application. Everything should build out of the box and your new plugin should appear in the streaming service selection dialog. If it does not appear, try to rebuild the whole application. If it still does not appear feel free to open an issue on the tracker.

## Implementing the plugin

Now begins the real task. Writing a music service plugin means implementing the following
interface: [IMusicStreaming]()

Typically, you'll want to interact with the player using it's javascript API. You may use the ``runJavaScript`` to evalute some JavaScript code on the main web frame and get the result of the last evaluated statement.

We cannot give you much support once you get there, it's up to you to find and explore the JavaScript API of the service you want to integrate. Some services (such as grooveshark) have a well documented API some other have outdated document (Deezer) or non-existant documentation. In such cases, it's a good idea to use the firefox web console/inspector.

#### [[Next: Adding a new extension plugin >>|[Tutorial]-Adding-a-new-extension-plugin]]