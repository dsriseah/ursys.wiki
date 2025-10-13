# SNA FAQ

## Q. How is SNA different from URSYS?

URSYS is a set of build tools and utility modules for accessing files, establishing servers and networking between client webapps, and other reusable concepts that are common for learning sciences applications. You use URSYS to create new application structures from scratch.

By comparison, SNA is an opionated set of application structures that builds on top of URSYS. For example, URSYS does not define a directory structure or mandate the use of lifecycle-driven application design. SNA does. This makes it simpler to start an SNA-based application than writing one from scratch using plain URSYS, while still benefiting from all the available features if you need them.

## Q. What are the main advantages of an SNA application?

1. SNA supports **dynamic importing of web and server modules** without having to use `import` as a dependency. 
2. SNA coordinates order-sensitive operations through prefined **lifecycles** through PhaseMachine, which improves **separation of concerns** when writing a self-contained "feature" module.
3. SNA provides a **defined directory structure**, which you pass as a path to `SNA_Build( path )` and the entire server+app+messaging system starts without additional configuration.
4. SNA provides **hot module reloading** on change to assets in the server, client, or assets folder.
5. SNA defines a **chained module initialization mechanism** through its `SNA_Component` definition, helping avoid circular dependencies.
6. SNA defines a standard **module-level pub/sub** interface through EventMachine as well as normal `export`.

Additionally, SNA leverages existing URSYS capabilities

7. The code base is written in **TypeScript** and source is accessible from within the hosting URSYS monorepo.
8. **URNET** is the "declare it and it works"  message-based communications protocol for easy asyncronounous communication between peers and server
9. **DATASET** provides data services over URNET with automatic synchronization.

## Q. What's the easiest way to set up an SNA project?

Assuming you have **Node Version Manager** installed, first create a directory and initialize it as an npm package.
```
mkdir my-sna-project
cd my-sna-project
npm init -y
```
Next add the current URSYS package tarball, which will install from this github repo.
You'll also install [tsx](https://tsx.is/) which is a typescript-aware Node interpreter.
```
npm install dsriseah/ursys#2025-0422
npm install -D tsx
```
Next, create a `@build-app.mts` script and save it:
```ts
import PATH from 'node:path';
import { SNA, TerminalLog } from 'ursys/server';

const LOG = TerminalLog('@run-sna', 'TagCyan');
const sna_project_dir = PATH.dirname(process.argv[1]);

LOG('SNA Build Starting');
await SNA.Build(sna_project_dir);
```
and then update `package.json` with a dev script
```
{
  ...
  "scripts": {
    "dev": "tsx ./@build-app.mts",
  },
  ...
}
```
Issue the command **npm run dev**, and you should see something like this:

<img width="400" height="176" alt="sna-first-run" src="https://github.com/user-attachments/assets/8072a82c-1774-4f42-be90-b8e0b085b3a2" />

From the terminal output you can see that the build system has auto-created the necessary directories, and expects client `.ts` files and server `.mts` files to be in the `app-source` directory. Let's create a simple one:

#### app-source/client.ts
```ts
import { SNA, ConsoleStyler } from 'ursys/client';

const LOG = console.log.bind(this);
const PR = ConsoleStyler('boot', 'TagGray');

LOG(...PR('Hello, World!'))
```

#### app-source/server.ts
```ts
import { SNA, PROMPTS} from 'ursys/server';
const LOG = PROMPTS.TerminalLog('SERVE-EX', 'TagGreen');

LOG('SNA SERVER MODULE says HELLO WORLD');
```
