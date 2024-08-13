To install the URSYS Build Framework, you'll need to have `git` and `nvm` already installed as per the [[Installation]] docs.

* Open a terminal window `cd` to your developer directory, then `clone git@github.com:dsriseah/ursys.git`
* In Visual Studio Code, open the `sri-ursys.code-workspace` project file.

> [!TIP]
> You may see the list of recommended extensions for this project, and choose to install them. Next:

* In VSCode, type `ctrl ~ (tilde)` to open the **integrated terminal**.
* `cat .nvmrc` to see what version of NodeJS is required by ursys; for this example it will be `v18.18.2`.
* Install required node version with nvm (e.g. `nvm install v18.18.2`)
* Set the correct node version in-use (e.g. `nvm use v18.18.2`)
* **Do a QUIT and RESTART of VSCode.

You'll want to next **make a copy** of the `ursys.code-workspace-example` as follows:

* `cp ursys.code-workspace-example myworkspace.code-workspace`

> [!IMPORTANT]
> ** Make sure you reopen the project using the **workspace file** instead of opening the folder, as the workspace file has important settings in it that are not saved anywhere else (see note below on what it does).


After you've opened the workspace file, install the package dependencies with:

* `npm ci`

That's it! Now you can run the example app. It is a primitive demonstration of building a Typescript app and serving it through the `esbuild` development server:

* `npm run example`
* open `http://localhost:3000` in a browser

You can modify the files in `example-app` and see what happens. 

> [!Note]
> **What does the code-workspace do when you open an integrated terminal?**
> The `sri-ursys.code-workspace` has custom terminal profiles that are helpful for forcing MacOS into x86 compatibility mode. It also runs a script in `.vscode/vsenv` that detects your current architecture and node version and temporarily adds the `./` path to the end of your shell `PATH` environment variable, so you can type `ur` instead of `./ur` while inside the `_ur` directory. This **only affects integrated terminals**; your non-VSCode terminal will not be affected.
> The origin of this system is from helping less technical users know what their environment is for help in reporting bugs.
