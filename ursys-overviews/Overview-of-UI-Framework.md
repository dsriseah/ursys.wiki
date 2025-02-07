`--- under development ---`

## Introduction

Historically URSYS has been framework-agnostic, as it was developed to work around React shortcomings. The new URSYS UI System is called **URVIEW**, and is an experimental **vanilla HTML/JS/CSS** implementation of a framework that works more closely with our data and module architecture.

## Design

URVIEW is built on top of [[SNA App|Overview-of-SNA]], which uses a structured directory containing various entryfiles that are automatically linked, built, or loaded. Creating a webapp based on SNA through URVIEW consists of:
- add a view `myview.html` to the `app-static/views` directory as pure vanilla HTML.
- navigate to `#myview` in a web browser to dynamically load the view.
- optionally specify an associated CSS file and additional JS bundles for the view, which are loaded when the route is changed. 

The views are based on html fragments that are dynamically fetched and swapped-into an anchoring element in the main document. These are pure html with no template extensions. The design intent is that **views are intended only for layout**; data binding and event handling is handled by **custom web components** that package the complexity in its shadow DOM and rely on top-level system modules to do work.

Additional `<script>` tags can be added to the html fragment for **runtime binding** of web component elements to top-level system modules, using `querySelector()` to fetch the element and invoking custom methods on it.

## Example Directory Structure

```
app-source/            SNA source dir for code generation
  app.ts               source for public/js/app.js bundle
  ur-view/             .. prototype of URVIEW system
    router.ts          .. hashrouter used in app.ts
    nc-login.ts        .. custom web component defined as <nc-login>
app-static/            SNA assets copied as-is to public
  index.html           .. imports js/app.js, declares view container
  views/
    myview.html        .. html fragment routed to #myview
    myview.css         .. css file loaded if attrib data-viewcss is set 
public/                SNA webserver files
  views/               .. copied from app-static as-is
  js/                  .. esbuild js bundles (app.js)
  index.html           .. copied from index.html as-is
```
- The main `app-static/index.html` file now can have a **routed container div** with the id `shell-view`
- The entry point of the app is the `app.ts` which builds to `js/app.js` and is imported by `index.html` as a deferred module.
- The files in `app-static` are copied to `public` as usual, with the additional convention of new `views` directory used by a new custom **hash router**.

## Routing

Navigating to a **hash** will load an **html fragment** from the correspondingly named **view file** (an html fragment) in `public/views/`, loading it dynamically and replacing the `shell-view` container with its contents. This preserves the running state of the Javascript engine between route changes.

## Views

- The html fragment can make use of **[web components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)** that are declared in the `app-source/ur_view` module.
- The html fragment has a **root element** that uses `data-viewcss` and `data-viewjs` attributes to sideload CSS from the same directory in `app-static/views`, and additional bundles in in the `public/js` directory at runtime.
- The html fragment can also include **<script>** tags for per-view javascript initialization. These scripts can access URSYS modules through `globalThis.UR` and any other modules that are so-defined in the main `app.js` bundle.

## Runtime Configuration 

The scripting environment in the html fragments is used for attaching runtime props to Web Components for data binding purposes. This isn't ideal, but the URVIEW system tries to stay **pure vanilla** without needing runtime transformations. 