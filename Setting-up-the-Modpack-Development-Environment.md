### Download Tools
1. Download and install [Sourcetree](https://www.sourcetreeapp.com/).
   * If asked to install Mercurial, select no.
   * If asked about importing SSH keys, select no.
2. Download the [Fortuity Creator](https://drive.google.com/uc?export=download&id=0B2LZltbOUNR_QVhNZGJycGlTQWs) tool.
3. If for some reason you don't have Notepad++, download and install it (64-bit version).

### Cloning the Repository
1. Setup the working directory by creating a folder called `Fortuity 3.0`
    * Inside of that, create a folder called `workspace`
    * For convenience, move the `FortuityCreaterTool.jar` into the `Fortuity 3.0` folder too.
2. Once Sourcetree is installed, clone the [Fortuity-Modpack](https://github.com/Tommsy64/Fortuity-Modpack/) repository.
    * The URL is https://github.com/Tommsy64/Fortuity-Modpack.git
    * The destination path should be a folder called `fortuity` inside of the `workspace` folder.
3. Your final worktree should look like this:
```
Fortuity 3.0
└───workspace
    └───fortuity
        └───[modpack files...]
```

### Launching and Editing the Modpack

1. Launch the Fortuity Creator Tool and create a new workspace.
    * Set the workspace folder to the folder called `workspace` you created earlier
2. Click the `Add Existing` button and select the `fortuity` folder which contains the modpack repository.
3. Launch Fortuity by doubling clicking its entry in the list.
4. To edit the modpack efficiently, open two Explorer or Finder windows side by side.
    * Set the first one to `[workspace dir]/.modpacks/staging/launcher/instances/Fortuity/minecraft`
    * Set the second one to `[workspace dir]/fortuity/src`
5. The basic workflow looks like this:
    * Launch modpack from the Creator Tool.
    * Find bugs or things that need to be changed.
    * Make changes to the modpack in the second window.
    * Close game open and relaunch it from the Creator Tool.

Notepad++ can be used to edit the config files located under `src/configs/`. See [here](https://github.com/Tommsy64/Fortuity-Modpack/wiki/Basic-Modpack-Knowledge) for more information on the folder layout.
