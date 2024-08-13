## Sri's Universal Realtime System (URSYS) 

URSYS is a command-line framework for making Javascript apps for both server and web. When you
pull URSYS from the repo, you get a directory structure and the tooling to play with it.

The root directory contains:

1. The URSYS "Core" (`_ur` directory) Runtime
2. URSYS "AddOns" (`_ud_addons` directory)
3. Apps (any directory in the root directory beginning with `app-`)

There's a **command tool** that can be run from inside the `_ur` directory. It will "run" any of the directories defined inside
of the sibling `_ur_addons` directory. For example, 


