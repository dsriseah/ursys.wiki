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
