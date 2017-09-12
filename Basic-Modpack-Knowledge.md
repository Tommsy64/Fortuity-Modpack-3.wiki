### Anatomy of a Modpack

* `loaders` directory - contains Minecraft Forge installer. This is used by the launcher to load Minecraft in a modable state
* `src` directory - contains all the "source" for the modpack
  * `mods` - all the mods are loaded from this directory
  * `config` - This is a very important directory where most of the modpack development is done. Almost all the configurations for mods are located here.
    * Some mods like Journey Map keep their configurations in a separate directory.
  * `scripts` - All CraftTweaker scripts are located here. These scripts provide further customization and configuration of mods. These scripts can be reloaded in game with `/ct reload all`.

Folders named `_CLIENT` will only be copied to the game client. Similarly, folders named `_SERVER` are only copied to the server. The `_CLIENT` and `_SERVER` folders will not exist in the final output––their contents are moved to their parent directories.

### Anatomy of a Mod

* `mcmod.info` file - Contains metadata about the mod such as the mod ID, name, version, and dependencies
* `assets` directory - Contains all textures, models, GUI's, blockstates, and locale for the mod.
    * Sometimes a mod, such as IC2, may store its default configs in the assets folder. To edit IC2 default recipes, simply change the configurations located under `[ic2.jar]/assets/ic2/config/`.
        * You may need to delete the META-INF folder to remove the jar integrity checks (which are broken by modifying the config files in it)