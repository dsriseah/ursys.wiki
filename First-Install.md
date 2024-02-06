_last tested on MacOS Sonoma February 6, 2024_

## MacOS Installation

These instructions assume you have the following already installed on your Mac.

* **Xcode command line tools** - open a terminal window and type `xcode-select --install` and accept license, then wait.
* **Node Version Manager** (`nvm`) - follow instructions for **[nvm-sh](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)**
* **Visual Studio Code** - download at [code.visualstudio.com/download](https://code.visualstudio.com/download)

After you've successfully installed the above, you can proceed:

* Open a terminal window `cd` to your developer directory, then `git@github.com:dsriseah/ursys.git`
* In Visual Studio Code, open the `sri-ursys.code-workspace` project file, which contains various settings

You may see the list of recommended extensions for this project, and choose to install them. Next:

* In VSCode, type `ctrl ~ (tilde)` to open the integrated terminal.
* `cat .nvmrc` to see what version of NodeJS is required by ursys; for this example it will be `v18.18.2`.
* Install required node version with nvm (e.g. `nvm install v18.18.2`)
* Set the correct node version in-use (e.g. `nvm use v18.18.2`)
* Do a QUIT and RESTART of VSCode. Make sure you reopen the project using the workspace file instead of opening the folder, as the workspace file has important settings in it that are not saved anywhere else.

After restarting and opening the `sri-ursys.code-workspace` project again, we're ready to install Node dependencies:

* `npm ci`

That's it! Now you can run the example app. It is a primitive demonstration of building a Typescript app and serving it through the `esbuild` development server:

* `npm run example`
* open `http://localhost:3000` in a browser

You can modify the files in `example-app` and see what happens. 
