# Architecture Overview
We aimed a MVVM architecture, requiring that there are no references from models to the view layer. Take a look at our detailed architecture model:
![Architecture](files/architecture.png)

## Relation between Core and UI

We focused on the separation of UI and core making the core reusable for a different Interface. Notice that there are only very few links between UI-Classes and classes from the Core-package. Those relations are implemented using an _Observer-Pattern_ via `when:send:to:`. The Core triggers messages whenever events happen, a user might find interesting. A UI subscribes to the messages it wants to handle and implements the displaying logic.

## OS-dependant Classes

The only classes that depend on a specific operating system are the three Subclasses of `TCCFFIClient`: `TCCLinuxClient`, `TCCWindowsClient` and `TCCMacClient`. The FFIClient can be used to generate a fitting subclass. `TCCTeleClient` is used as an abstraction of the FFI-methods and to keep an active handle to the current FFIClient. `TCCTeleClient>>send` is called by the Core or any handlers to send calls to _TDLib_.

## Handlers

For separation of concerns we split different parts of the logic into different _Handlers_, which are maintained by `TCCCore`. `AuthHandler` is used to send and handle events while authenticating. For message sending and loading of chats we use the `ChatHandler`.

## Data Classes

Another important part of our architecture are the data classes which are used as an abstraction to JSON objects. When an event is received it is stored in a `TCCEvent` and for sending calls an instance of `TCCRequest` is created.
To store the most important objects of a messenger, we use TCCChat and TCCMessage data classes, which store all relevant attributes we currently support. These make dealing with chats and messages a lot easier especially the possibility to construct them directly from TDLib events. Chats are maintained in a `SortedCollection`-Subclass `TCCChats`, which keeps all chats in the order they are displayed. This Collection triggers events whenever it changes and is thereby good object to subscribe in the UI.

Furthermore TCCNullChat represents a chat that is behind every other chat and TCCNullMessage is used in every chat to mark the last message, when there are no messages loaded yet. This makes working with cases such as empty chats easier and serves as an abstraction behind some parameter specifications from TDLib.