[[_TOC_]]

# Onion Architecture

This architecture is inspired by the clean architecture described by Uncle Bob: https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html

*The content of this page is very theorical and may change in the future to reflect the reality of the code.*



The main objective of this architecture is separation of concerns. The most important rule to know about this architecture is that *source code dependencies* can only point *inwards*.

## Entities

Entities are the business objects of the application. They encapsulate the most general and high-level rules. They are the least likely to change when something external changes. For example, you would not expect these objects to be affected by a change to page navigation, or security. No operational change to any particular application should affect the entity layer. 

In practices, entities are mostly just data structures, they don't contain much logic.

## UseCases

UseCases are the business rules of the application. . It encapsulates and implements all of the use cases of the system. These use cases orchestrate the flow of data to and from the entities, and direct those entities to achieve the goals of the use case.

We do not expect changes in this layer to affect the entities. We also do not expect this layer to be affected by changes to externalities such as the database, the UI, or any of the common frameworks. This layer is isolated from such concerns.

We do, however, expect that changes to the operation of the application will affect the use-cases and therefore the software in this layer. If the details of a use-case change, then some code in this layer will certainly be affected.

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

