`STATUS: COLLECTING`

## General Conventions

- top-level functions use `function`, but internal event-related function handlers are declared as arrow functions (this binds `this` implicitly, which is good for event handlers)

<br><br><br>
## Generic Module Style

> [!NOTE]
> Our VSCODE environments usually define this as a "snippet" named "module example"
> Use CMD-SHIFT-P "Insert Snippet" to find it


```js
/*///////////////////////////////// ABOUT \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\
  
  Example of Sri's Module Style (2024)
  Designed to be more like C# in its letter-casing conventions

  note: included .editorconfig use two-space indents, LF line endings
        included .prettierrc declares format rules
        autoformat on save is generally turned on, which autoindents
        and removes duplicate blank lines
   
\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\ * /////////////////////////////////////*/

/** presuming es6 modules and/or typescript **/

import * as MODULE from './module'; // uppercase name containing all exports
import MyExternalClass from './class-external'; // when exported as default 
import { a, b, c } from './module'; // individual non-default exports
import type { TCustomType } from './typescript-module' // import type only
/// special stuff
import D_ASYNC from '../common/declare-async.js'; // import JS file into TS
const { URDEX } = D_ASYNC.UR_EVENTS;              // requires this workaround

/// CONSTANTS & DECLARATIONS //////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
const TYPE_CONSTANT_A = 'A'; // module global constant are UPPER_SNAKE_CASE
let m_collection = []; //    // module collection
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
const DBG = true; // use dividers for different groups of declarations
const LOG = LOG.bind(console.log); // comment each one


// u s e   a   s p a c e   b e f o r e   a l l   h e a d e r s ! ! ! //


/// TYPE DECLARATIONS //////////////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/// insert local typescript declarations here
type TBanana = 'long' | 'short';

/// UTILITY FUNCTIONS //////////////////////////////////////////////////////////
/// These are short pure functions (no side effects), using the u_UtilityName()
/// syntax
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
function u_DateString() {
 return new Date().toISOString();
}

/// MODULE HELPERS /////////////////////////////////////////////////////////////
/// optional group description (recommended) 
/// These are functions that implement operations that are private to the
/// module using the m_ prefix
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/** jsdoc comment
 *  indent to align with top
 *  initial m_ prefix followed by UpperCaseMethodName
 */
function m_Method() {
  // helper functions for the module begin with m_PascalCase within module
  m_collection.push('hello');
  return 'hello';
}
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/** pack helper functions together!!! */
function m_AnotherMethod( anArray ) {
  const u_utility = item => {}; // local utility function used multiple times
  anArray.forEach(u_utility);
}

/** An Extended Comment Block *************************************************\

    For in-line documentation or longer explanations of key classes
    No need to add/remove comment prefixes for each line. JUST WRITE.
    VSCODE "rewrap" extension is helpful for formatting

\*****************************************************************************/

/// CLASS DECLARATION /////////////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/** jsdoc comment
 *  indent
 */
class MyClass {
  /* for declaring classes, one per file */
  /* remove if you're making a module (see below) */

  constructor() {
    this.propertyZ = 'Z'; // class instance prop declaration
  }

  /** GROUPED DESCRIPTION HEADER **/
  /// ALTERNATE GROUPED DESCRIPTION HEADER ///

  /** short jsdoc comment allowed */
  myClassMethod() {
    m_collection.push(this.propertyZ);
  }

  /** short jsdoc comment allowed */
  anotherClassMethod() {
  }

  /** subheader for static methods with Typescript **/

  /** jsdoc comment */
  static StaticMethod() { ... }
} // end of MyClass

/// PUBLIC METHODS ////////////////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/** jsdoc comment
 *  indent
 */
function PublicA() {}
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/** jsdoc comment
 *  indent
 */
function PublicB() {}

/// PHASE MACHINE DIRECT INTERFACE ////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
UR.HookPhase('MACHINE','PHASE',(...args)=>{
  /* optionally return Promise to hold phase (e.g. asset loading) */
})

/// INITIALIZATION ////////////////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/// any code that runs when module is loaded
(function(){
  /* use immediately-invoked function express (IIFE) for scope safety */
  /* though you probably don't need to */
})();

/// EXPORTS ///////////////////////////////////////////////////////////////////
/// - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
export default MODULE_or_ClassName; // default export 
export { MyExternalClass }; // forwarded import
export { 
  // API group description 
  PublicA,  // each export briefly described
  PublicB   // do not use `export function` so all exports are in one place
}; 
export type { TBanana }; // make types available
```
<br><br><br>
## React Functional Components

See [[Using React with URSYS]] for additional info

Naming Patterns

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

<br><br><br>
## Typescript Conventions

- get rid of jsdoc? Yes, but keep descriptions. typescript will also read jsdoc param too so it uses it, but as you add typedefs you can start removing them
- object parameter with an arbitrary number of fields? { [key:string]:any } is for wildcard
- should I use the data object as passing parameters or parameters? Use data param objects, but can use multiple params if the function name indicates (eg instead of AddComment(data) could use AddCommentById(id,data). Then immediately destructure (const { a, b } = data ) at the top of the function to make it obvious what is in the data packet right next to the signature
- uiRefs are new nomenclature for identifying specific UI elements - there are two main perspectives, data-focused versus ui target focused, so make a table
- for (NetCreate) CTYPE, change template string def ('foo' | 'bar') to string because these will be templated as arbitrary things in the future? For now, leave it as static strings; defer changing to a template-ready type for the future after everything else is typedef'd. Stage optimization for later.

<br><br><br>
## Autoformatting

EditorConfig Setting `.editorconfig` (2024)
```
# EditorConfig helps developers define and maintain consistent
# coding styles between different editors and IDEs

# Make sure your editor has a supported plugin that will
# automatically set according to this file
# http://editorconfig.org/#download

# stop searching for editorconfig in this file
root = true

# settings for our default files
[*.{js,jsx,txt,json,md}]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

# trailing whitespace means something in markdown
[*.md]
trim_trailing_whitespace = false
```

Prettier Settings `.prettier.rc` (2024)
```
module.exports = {
  semi: true,
  printWidth: 86,
  singleQuote: true,
  quoteProps: 'preserve',
  arrowParens: 'avoid',
  trailingComma: 'none'
};

```
