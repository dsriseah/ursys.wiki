`STATUS: COLLECTING`

## General Conventions

- top-level functions use `function`, but internal event-related function handlers are declared as arrow functions (this binds `this` implicitly, which is good for event handlers)

## React Functional Components

These are used inside the root functional declaration

- declaration `function MyComponent(props){}`
- internal helper `function c_MyComponentHelper` 
- internal UR message handler function `const urmsg_MessageFunction = data => {}`
- internal UR lifecycle hook function `const urstate_StateChangeFunction = state => {}`
- internal UI element `const MyButton = ( <>jsx</> )`
- internal UI event handler function `const evt_ElementUIActionName = evt => {}`

Ordering within Functional Component

1. state declaration
2. effect hook declaration, return cleanup function for effect hook, other parameters 
3. UR hook and message handlers in `useEffect()` declarations
4. declarations of internal helper functions
5. declaration of event handlers
6. declaration of JSX elements
7. return of render function

Commenting

- top of file in ABOUT area, briefly note the component context (e.g. parent component) and a USER-FOCUSED description of what it does.
- use jsdoc to annotate functions, using the dashed-divider to separate each declared function for ease of scanning
- use `/** comment **/` as the subheaders style in the functional component to separate in this orderThere should be a space above and below it.
- tersely document conditions and what they are used to change in conditional rendering

## Typescript Conventions

- get rid of jsdoc? Yes, but keep descriptions. typescript will also read jsdoc param too so it uses it, but as you add typedefs you can start removing them
- object parameter with an arbitrary number of fields? { [key:string]:any } is for wildcard
- should I use the data object as passing parameters or parameters? Use data param objects, but can use multiple params if the function name indicates (eg instead of AddComment(data) could use AddCommentById(id,data). Then immediately destructure (const { a, b } = data ) at the top of the function to make it obvious what is in the data packet right next to the signature
- uiRefs are new nomenclature for identifying specific UI elements - there are two main perspectives, data-focused versus ui target focused, so make a table
- for (NetCreate) CTYPE, change template string def ('foo' | 'bar') to string because these will be templated as arbitrary things in the future? For now, leave it as static strings; defer changing to a template-ready type for the future after everything else is typedef'd. Stage optimization for later.
