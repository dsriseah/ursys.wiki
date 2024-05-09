> _last tested on MacOS Sonoma February 6, 2024_

_PREREQUESITES_

For Mac:
- **Xcode command line tools** - open a terminal window and type `xcode-select --install` and accept license, then wait.

For Linux/Ubuntu:

For All Platforms:
- **Node Version Manager** (`nvm`) - follow instructions for **[nvm-sh](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)**
- **Visual Studio Code** - download at [code.visualstudio.com/download](https://code.visualstudio.com/download)

After you've successfully installed the above, you can proceed:

- `git clone https://github.com/dsriseah/ursys.git`
- `cd ursys`
- in VSCODE, open the `sri-ursys.code-workspace` workspace file
- in the VSCODE integrated terminal: `nvm use; npm ci`
- run the test app with `npm run example`

#### See Also
- Detailed Instructions for [MacOS](Installation-MacOS)
- Detailed Instructions for [Linux/Ubuntu on Digital Ocean](Installation-DigitalOcean)
