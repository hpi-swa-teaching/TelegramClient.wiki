# Architecture Overview
We aimed a MVVM architecture, requiring that there are no references from models to the view layer. Take a look at our detailed architecture model:
![Architecture](files/architecture.png)

## Relation between Core and UI

We focused on the separation of UI and core making the core reusable for a different Interface. Notice that there are only very few links between UI-Classes and classes from the Core-package. Those relations are implemented using an _Observer-Pattern_ via `when:send:to:`. The Core triggers messages whenever events happen, a user might find interesting. A UI subscribes to the messages it wants to handle and implements the displaying logic.

## OS-dependant Classes

The only classes that depend on a specific operating system are the three Subclasses of `TCCFFIClient`: `TCCLinuxClient`, `TCCWindowsClient` and `TCCMacClient`. The FFIClient can be used to generate a fitting subclass. `TCCTeleClient` is used as an abstraction of the FFI-methods and to keep an active handle to the current FFIClient. `TCCTeleClient>>send` is called by the Core or any handlers to send calls to _TDLib_.