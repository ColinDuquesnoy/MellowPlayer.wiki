## FAQ

## Known issues

Here is the list of the known issues:

- 1) On OS X, the application might crash on exit if the audio backend is running. We have yet to investigate why this happen.

- 2) QtWebKit does not load some flash websites, such as Spotify. At the moment we are unable to provide
   support for such services. Things will probably change once the new Qt WebEngine starts supporting flash.

- 3) Flash cannot be detected for grooveshark on Windows if compiled with Qt5.4.1. That's the reason
   why we still keep Qt4 support.

- 4) Media Player Keys support on OSX and Windows might not be working.