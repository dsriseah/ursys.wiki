As described in [[Overview of URSYS Apps]], an "AppCore" is a bridge model that can talk to both DataCore and the GUI. There can be multiple AppCore modules, typically named with the `ac-` prefix in the filename. AppCores consolidate GUI-specific data processing and requirements while acting as a buffer to the sensitive data operations in datacore.

An AppCore module has:
- one or more State Managers with a pub/sub interface
- one or more DataCore modules to buffer
- methods that accept GUI events and convert their payloads into type-safe data operations
- methods that produce GUI-compatible viewmodel/state data that can be used to directly render a GUI component
- methods that sequence more complicated multi-step transactions so the GUI doesn't have to do it.
- detecting and managing complex conditional state changes
- broadcasting appropriate app-wide conditions to the rest of the app

AppCore modules are not easy to write, but they have the advantage of consolidating a **related set of operations** into the same source file. Since you can have many different AppCore modules, they help with splitting code into smaller units of operation. 

Here is an example of a minimal AppCore module
#### pseudocode
```js
```