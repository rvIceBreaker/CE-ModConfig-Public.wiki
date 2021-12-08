## Installation
The ModConfig dependencies sit in the root `/Content` folder of the DevKit.

Don't worry, this does not affect Conan Exiles in any other way. Feel free to take a look at what the dependencies do, but be careful not to make changes to these files.

To install the dependencies

1. Clone or download this repository
1. Extract the contents of `/src` into your DevKit's root Content folder
    - eg. `C:\Program Files\Epic Games\ConanExilesDevKit\Games\ConanSandbox\Content` or `... \Epic Games\ConanExilesDevKit\Games\ConanSandbox\Content`
    - You should end up with the files in `/src` sitting in the `/Content` folder, eg `... ConanSandbox\Content\IModConf_ControllerSettings.uasset`
1. Restart the DevKit or create a new mod

After restarting, the assets should be visible now in the editor and you should be able to reference them properly.