1.0.0
-----

Here are the task that must be done before the final release

- finish the documentation and the wiki (so that users can start contributing)
- polish the MPRIS interface (their will be some additions to the plugin interfaces to fully support that): things like disabling forward/previous buttons according to the context. Basically we need to add an API to handle the player capabilities.
- fix bugs found in the beta


2.0.0
------

The goal of this release is to get rid of Qt Webkit and use the new chromium based WebEngine. We will start to work on this as soon as the new web engine starts supporting flash, hopefully it will fix [known issues 1 and 2](https://github.com/ColinDuquesnoy/MellowPlayer#known-issues). Also this will let use remove the Qt4 dependency that we are keeping because of [this issue](http://qt-project.org/forums/viewthread/52038/)

#### [[Next: Project structure >>|project-structure]]