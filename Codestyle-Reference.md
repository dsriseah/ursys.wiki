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

