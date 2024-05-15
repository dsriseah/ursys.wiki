An URSYS-style app (aka "UR App") uses the following concepts, roughly-based on the [Model-View-ViewModel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) paradigm (MVVM) with additional criteria.

UR Apps ideally are **GUI agnostic**, so we aren't tied to any specific one. This requires a style of coding that is stricter than "The Front End is the Application" approach that beginner UI system designers tend to follow. We'll use MVVM terminology to try to explain the differences.

## The Model (M)

We call our models **DataCore**, which are groups of related data. They are "pure" modules in that they are free of dependencies so any module in the App can import them, and that they only implement data operations.
- Responsible for implementing the CRUD interface to model data and guaranteeing that its data is always fresh and up-to-date. 
- Handle persistence of data (e.g. a database) behind the scenes while maintaining the data freshness guarantee.
- Manages **derived data** structures and related calls (e.g. lookup maps)

### Pseudocode for DataCore Structure
_uses URNET calls; see [[Example of URSYS Message System]]_ 
```js
/** import external libs **/

import * as UR from '@ursys/core'
import { graph } from 'graphlib';

/** declare data structures **/

graph.setNodes.new Map();
graph.setEdges.new Map();

/** initialize data structures during LOAD_ASSETS phase **/

UR.Hook('LOAD_ASSETS', ()=>{
  return UR.Call('NET:SRV_GET_GRAPH', data => {
    const { nodes, edges } = data;
    graph.setNodes(nodes);
    graph.setEdges(edges);
  }); // Promise
});

/** API Methods **/

function GetGraph() {
  return { 
    nodes: graph.getNodes().values(),
    edges: graph.getEdges().values()
  }
}

function UpdateGraph(graphData) {
  const { nodes, edges } = graphData;
  const g = { nodes, edges };
  graph.update(g);
  m_UpdateGraphDB(g);
}

/** non-exported helper function **/

function m_UpdateGraphDB(graphData) {
  UR.Call('NET:SRV_UPDATE_GRAPH',nodeData)
  .then(data=>{
    const { err, changed, new, modified } = data;
    if (err) throw Error(`error on db update ${err}`);
    else UR.Signal('GRAPH_UPDATE, {changed, new, modified});
  });
}

/** register network graph update event **/

UR.Subscribe('NET:SRV_GRAPH_UPDATED', data => {
  const { changed, new, modified } = data;
  graph.updateAllTheThings(changed, new, modified);
  UR.Signal('GRAPH_UPDATE, {changed, new, modified});
});

/** module exports **/

export {
  GetNodesAsArray, 
  UpdateNode
}
 
```

## The View (V)

A "view" in UR Apps is the visual representation of data in a GUI Framework. Strictly speaking, the visual representation has to manage different classes of data to work. Using React as the example of a GUI Framework, a View needs:

- A copy of **mirrored data** from a DataCore, stored in the GUI Framework's component systems. In React, this is often provided through `props`.
- A set of **local state properties** that control the appearance and content of GUI Components. In React, this is typically handled by a mixture of `props` and `this.state`.
- A way to be initialized with data used for "first render". In React, this can be handled through `prop` passing of data loaded through `Component` class lifecycle methods or `useEffect` Hooks in functional components.
- Access to **application modal state** which may also include **multi-step process management** variables. In React, this may be handled by a parent Component that uses props passing to its children, or the React Context, or React Hooks.
- The means to convert **UI Events** into **application operations** that ultimately modify data or operational control. In React, this is a two-part process of adding event handlers to Components that convert the contents of `this.state` into the model data structures and then invoking a command to a module outside of the component that knows what to do. React-Redux is one possible candidate for managing such operations.
- The means for **data binding** to occur between Model changes or other state changes. In React, `props` and `this.state` in the `render()` function perform behind-the-scenes magical data binding, but reacting to _external_ data changes is done through other libraries like React-Redux. 

## The ViewModel (VM)

In UR Apps, there should be only one type of module that is allowed to talk with both View and Model called an **AppCore**. This can be thought of as similar to the Controller as in [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), but in our implementation was also include GUI-specific data structures. To put it another way, we make the distinction between _data used for controlling the View and _data used to manipulate the Model_. 

AppCore modules, like DataCore modules, group similar operations together. Usually AppCore modules are the interface to a corresponding DataCore modules. The GUI talks to the rest of the system through the AppCore to handle:
- initialization and management of view-related state
- translation of view-state to DataCore data structures and updating the Model
- receipt of changes to view-state into directly-renderable data structures
- application-level "operations" to coordinate multiple system updates

Using React as an example, Components import one or more AppCore modules and...
- Requests initial state on construction and connects its event handlers to AppCore methods that perform actual operations. The initial state is stored in the AppCore module, not the Component.
- Subscribes to an AppCore state notification, providing a function that processes the AppCore's `state` object and determining which of them to apply locally using `this.setState()`
- Connects local UI events that mean "do something" to an AppCore-defined API method
- Handles local visual updates using the GUI's system, if they do not result in a change to Model data

