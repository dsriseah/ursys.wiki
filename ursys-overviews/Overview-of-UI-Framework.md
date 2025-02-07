`--- under development ---`

## Introduction

Historically URSYS has been framework-agnostic, as it was developed to work around React shortcomings. The new URSYS UI System is called **URVIEW**, and is an experimental **vanilla HTML/JS/CSS** implementation of a framework that works more closely with our data and module architecture.

## Design

URVIEW is built on top of [[SNA App|Overview-of-SNA]], which uses a structured directory containing various entryfiles that are automatically linked, built, and loaded. This follows the general pattern in URSYS to be as boilerplate-free for adding new instances of a subsystem. For example:
- The URSYS **PhaseMachine** allows easy declaration and hooking of named execution groups. 
- The SNA **AppBuilder** system creates web bundles from entry points discovered in the top-level of `app-source`, making it easy to develop hierarchies of modules for loading into a web app

Likewise, URVIEW extends the base system by adding new conventions:
- The main `app-static/index.html` file now can have a **routed container div** with the id `shell-view`
- The entry point of the app is the `app.ts` which builds to `js/app.js` and is imported by `index.html` as a deferred module.
- The files in `app-static` are copied to `public` as usual, with the additional convention of new `views` directory used by a new custom **hash router**.

Navigating to a **hash** will load an **html fragment** from the correspondingly named **view file** (an html fragment) in `public/views/`, loading it dynamically and replacing the `shell-view` container with its contents. This preserves the running state of the Javascript engine between route changes.

- The html fragment can make use of **[web components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)** that are declared in the `app-source/ur_view` module.
- The html fragment has a **root element** that uses `data-viewcss` and `data-viewjs` attributes to sideload CSS from the same directory in `app-static/views`, and additional bundles in in the `public/js` directory at runtime.
- The html fragment can also include **<script>** tags for per-view javascript initialization. These scripts can access URSYS modules through `globalThis.UR` and any other modules that are so-defined in the main `app.js` bundle.

The scripting environment in the html fragments is used for attaching runtime props to Web Components for data binding purposes. This isn't ideal, but the URVIEW system tries to stay **pure vanilla** without needing runtime transformations. 