This is the repository for the public implementation files for ModConfig.

Including and using these files in your Conan Exiles mod will allow you to register a configuration menu with ModConfig.

## How does this work?

Including the files in this repository in your mod will allow you to leverage ModConfig's framework for handling in-game user mod configurations.

ModConfig provides the heavy-lifting as far as synthesizing the mod settings UI and orchestrating communication between that UI and your mod.

Users will need to have both your mod and ModConfig installed in order to configure your mod using ModConfig.

Due to the way ModConfig leverages Conan Exiles' mod patching, if users do not have ModConfig installed your mod will not fail to run. Only the ability to provide configuration UI will be lost if ModConfig is not available.

Testing has shown that if the installed version of ModConfig is newer than the interface files you've included (out of date), setting ModConfig to load after your mod resolves catastrophic issues- either your mod will not properly display ModConfig UI, or your mod will simply not be able to leverage newer UI elements.