> [!NOTE] 
> This is a work-in-progress draft

The purpose for this is to provide a template for separating UI code from the ViewModel/Controller layer to achieve GUI framework-independence in our application model.

Off the top of my head, we have two ideas already in existence.

## DATACORE MODULES

These use the `dc- naming` convention. These are written to be "pure" without any dependencies, managing an independent set of persisted core data as well as directed derived data. There can be multiple datacore modules, each coverring a different data domain.

The API for a datacore module is for performing CRUD operations on the pure data model. Typically, the datacore CRUD operations are only handled by application logic that coordinates the user interface with data operations.

For read-only use, a NOTIFICATIONS interface is provided. Data is retrieved as a set that is guaranteed to be the latest changes. There is an interface to also get changes since last call as well as complete dataset.

Datacore modules are also self-initializing and self-syncing with the persisted source, using a lifecycle interface that initializes independently before the front-end code even instantiates.
In general, datacore modules use a "write then notify" loop. Using the CRUD API for a datacore results in two processes
- (1) writes the data request to the persistent data store (2) receives the confirmation of successful write.
- (3) Separately, the persistent data store sends a network notification that data has changed, and this is received by the datacore module which then (4) updates itself and its derived data structure before (5) broadcasting the change message locally so (6) interested subscribers can do their data fetch.

Examples of datacore architecture is implicit in all of our simulation-based realtime data as the `piece manager` classes (GEMSTEP), `nodes and edges` database modules for graphs (NETCREATE, MEME).

`code examples link`

## APPCORE MODULES

These use the `ac-` module naming pattern, and similarly to datacore modules implement a very specific set of operations related to the application. Like with datacore, there can be multiple appcore modules, each importing one or more datacore modules with which to interact with.

AppCore modules are **bridges** between the user interface code (e.g. React) and data through DataCore modules. It is the _only_ module that can talk to both Data and Front End, similar to the **controller** in an MVC architecture but encapsulating API-level **ViewModel** concepts. 

In our current implementation, an AppCore module incorporates both a UI **State Manager** class which allows one to create groups of React-compatible state objects with a notification system. Each AppCore module initializes a State Manager to handle its own housekeeping. The AppCore is responsible for **transforming** data from the DataCore modules it accesses into **renderable data** for the Front End. It also handle **Front End Operations** that are sent to the AppCore, allowing the AppCore to coordinate multiple datasets to handle complicated operations. 

Like DataCore modules, AppCore modules are scoped to a conceptually coherent application-level set of operations, supporting the data and event translations. They can be used to expose an API that is the model of how the application works as a set of named operations and unique properties.

The way that the user interface communicates its updates to the relevant appcore is by publishing state to the appcore, rather than updated it itself. Similar to the datacore loop, the cycle is two separate processes:
1. the UI handles an event, converts it to a "state update" after doing any necessary tranformations
2.  The UI published the state change to an appcore module that understands it or calls an API method on the appcore that is written to take an event object and process it.


> [!NOTE] 
> The UI code does not update its state object itself, instead subscribing to the AppCore's state manager instance to receive renderable state change. The subscriber function is what sets the component state based on what is in the state change (e.g. `this.setState(change)` in React) 

The AppCore receives the state, then applies the appropriate state changes to the UI State Manager object.
The State Manager propagates back to the UI component(s) that have subscribed to this AppCore. The subscribed function receives the state object and does the UI state update there, which then drives the rerender.

The Appcore, since it's centralizing handling of state, can then perform additional operations by requesting followup changes.
AppCores can communicate with other AppCores by using the URSYS messaging system if necessary, or by loading a read-only instance of UI State Manager instance that corresponds to other AppCores since they are all named and unique.

`code examples link`

## ARCHITECTURAL GOALS

The gist of this architecture is to consolidate APIs for data and ui transformations in smaller modules so they are easier to understand. There are some protections in place to force developers to not reuse property names and think-through their operational groups, actions, and shareable state.

However, it is also up to the programmer to think systematically about how different types of data, derived data, view models, and user interface handling are separate and distinct entities that do not overlap while maintaining good consistency in API method and property naming.

`complete code example link`

## STATE MANAGER CLASS

TBD
