# Onion Architecture

This architecture is a overly simplified version of the the [clean architecture](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html) described by Uncle Bob.

*The content of this page is very theorical and may change in the future to reflect the reality of the code.*

The main objective of this architecture is separation of concerns. The most important rule to know about this architecture is that *source code dependencies* can only point *inwards*. 

**MellowPlayer developers should strive to respect the** [SOLID Principles](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).

## Application

Application layer is business layer of the application. 

This layer contains some business objects directly usable by the Infrastructure and Presentation layers. It also define a series of interface that are either implemented in the Infrastructure or Presentation layers. The idea is that details depends upon abstractions and not the inverse. 

Not file system calls, not network calls in this layer.

## Presentation

This layer will wholly contain the MVC architecture of a GUI. The Models, Views, and Controllers all belong in here.

## Infrastructure

This layer contains code related to the infrastructure. Code that need to access the file system, a db or the network should be located here. Multi-threaded operations should be performed here, we don't want to have any mutex/locks in the inner layers.

# Code structure

## Top level directories

- **3rdparty**: this directory contains 3rd party libraries
- **docs**: this directory contains the documentation (user manual and plugin developer documentation)
- **lib**: this directory contains the various static libraries use by the application. There is one static library per layer (Entities, UseCases, Presentation, QmlFrontend and Infrastructure).
- **scripts**: this directory contains the various helper scripts (CI setup, packaging,...)
- **src**: this directory contains the main executable of the application. It should contains as few code as possible.
- **tests**: this directory contains unit tests and integration tests. It is organised the same way as the lib directory.

## Lib/Tests directories

The ``lib`` and `` tests`` directories are organised in the same way, there is one subdirectory per static library.

- Entities
- Infrastructure
- Presentation
- UseCases

The lib directory has an additional subdirectory: ``Common``. That directory contains common headers (macros,...).
There is only one test executable but tests cases for a specific layer should be put in the corresponding subdirectory.

