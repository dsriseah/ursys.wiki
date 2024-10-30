> [!NOTE] 
> This is a work-in-progress draft

## Architectural Goals

We want to separate UI code (e.g. React) from the ViewModel/Controller code to achieve **GUI framework agnostic** user interfaces in our application model. 

The gist of this architecture is to consolidate APIs for data and UI transformations in smaller modules so they are easier to understand. There are some protections in place to force developers to not reuse property names and think-through their operational groups, actions, and shareable state.


`skeleton code example link`

### Separation of Concerns

A challenge for programmers is having a common set of concepts and principles with which to think **systematically** about application operations, user interface events, and how to separate them cleanly in modular code. Related to this are the multiple types of data, derived data, view models, and user interface handling are separate and distinct entities without creating undue duplication of effort. 

Main Article: [[Overview of URSYS Separation of Concerns]].

### Module Dependency Order

To make this all work seamlessly, there's a particular way that each type of module is declared as a dependency.

- **DataCore** modules must be independent with no other dependencies other than non-application libraries. This ensures that any non-DataCore module can import them without fear of circular dependencies. DataCore modules are the source of data truth and transformation.
- **AppCore** modules may only import DataCore modules. They can be imported by any other module to access the AppCore API. In practice, that includes both front-end user interface elements (e.g. a React component) and non-DataCore operation modules (e.g. a manager of some kind that needs to read state of a particular application runtime property). AppCore are the source of operational truth and control that can be performed by a user interface, providing two way transformation utilities between UI-provided viewmodel data and DataCore-managed CRUD operations.
- **StateManager** instances are managed by an AppCore, but can be independently fetched by name by non-DataCore modules or other AppCore modules other than the one that is initializing it. These instances expose the state change operations and notifications API as a managed group of properties; the AppCore is a wrapper that handles the logic of how to apply state changes through an Application-level operational API.
- **User Interface Components** import one or more AppCore interfaces to gain access to the data and derived viewdata it needs to render. They also use AppCore modules to accept operational requests like changing data or application operation. The UI layer does not do any processing of its own; ideally it's a dumb front end that separates data manipulation parameters from visual state properties unique to the particular user interface framework being used for the front end. 
- **Manager Modules** are code that manage resources or operations that can be self-contained conceptually. They likely make use of DataCore modules to implement their own special stuff, except they don't need to worry about UI level stuff. If UI is needed, then an appropriate AppCore that imports the relevant DataCore modules can be used to provide that bridge, allowing the manager module to be written independent of UI needs. 
- **Lifecycle Modules** are code that control the overall run state of the application, coordinating low level operation like "initialize", "load assets", "load level", and so forth. This is a special topic unto itself.

## Module Interconnection

The above section discusses direct dependencies through `import` and other means. However, URSYS provides the **messaging system** which allows programmers to decouple modules from each other through the same interface. DataCore and AppCore modules may make use of the messaging system to **broadcast** interesting state changes to subscribers anywhere in the system. The validity of this data is ensured through the LifeCycle system which strictly controls validity of data and the operations that produce data such that when one's code runs, it doesn't have to worry about annoying asynchronous programming structure. 

`code examples link`

The same interface also works across the network, providing asynchronous transactions `CALL` (data sent, data received in return) as well as `SIGNAL`, `SEND`, and `PING` methods. More detail can be found in [[URSYS Network Concepts]].