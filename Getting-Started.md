This page will walk you through a simple example for ModConfig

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

## Setup a Mod Controller

The key to registering with ModConfig is to implement the `IModConf_ControllerSettings` blueprint interface in a mod controller.

1. Create a Mod Controller, and edit it
1. In the Class Settings panel, add the `IModConf_ControllerSettings` interface under `Implemented Interfaces`
[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_2_class-settings.png]]  
[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_2_add-interface.png]]
1. Compile the mod controller blueprint

You should now be able to see the `GetModSettings` function in your mod controller.

[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_2_getmodsettings-func.png]]

## Register with ModConfig

`GetModSettings` is where we register some basic information, as well as the individual settings for our mod.

To start, we'll just provide ModConfig with some basic information from the `GetModSettings` function.

1. Edit the `GetModSettings` function in your controller
1. Add a `Construct Mod Object` node  
[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_3_add-constructmodobject.png]]
1. Enter some information about your mod, such as its name and version number
1. Send the output from `Construct Mod Object` to the return value of `GetModSettings`  
[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_3_return-getmodsettings.png]]
1. Compile the mod controller

The `Mod Object` is a container for all of the setting data your mod should register. Additional functions will modify this object before it is returned from `GetModSettings`, so you may want to store this as a local variable, or use reroute nodes to keep your function organized.

You can return the `Mod Object` without any further modification to simply register it with ModConfig and provide no settings to be modified. This can be handy if you just want to let users know that your mod is loaded.

You can build your mod and test it now if you like.

**note:** Because the Conan DevKit doesn't load mods, you can't actually _test_ ModConfig in the editor. At the time of writing, you have to build your mod and load it in the client game to see its effects. I'm looking into solutions to this.

[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_3_test-mymod.png]]

## Add a Control

At this point your mod controller is informing ModConfig that your mod exists, but you're not supplying anything useful yet.

Before we get into modifiable settings, lets just send some static information to the user.

The `String Label` and `Multi String Label` controls are useful for this. They can either display completely static text, or you can build dynamic text or values by using string or text manipulation nodes.

1. Add a `Add Setting String Label` node
1. Add a `Mod Append Setting` node
1. Link the two `Setting Object` pins
1. Link the `Mod Object` pin to your variable or `Construct Mod Object` node
1. Send your mod object variable or `Construct Mod Object` pin to the return value of `GetModSettings`

`Mod Append Setting` is a universal node that will add the `Setting Object` of any `Add Setting...` node into the supplied mod object. This workflow is how we build up our setting structure and definition for ModConfig to consume and display to the user.

Settings are displayed in the order they are added in `GetModSettings`. Play around with the flow of your code to keep things organized and readable.

[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_4_add-labelcontrol.png]]

In the `Add Setting String Label` node, set the control name, the label text, value to some static values. You can also set the tooltip text if you want.

You can read more about settings controls here

Build your mod and test it.

[[https://github.com/rvIceBreaker/CE-ModConfig-Public/blob/main/help/img/gettingstarted_4_test-labelcontrol.png]]

## Conclusion

This covers the basics of interfacing with ModConfig. This is the general workflow of how settings objects are built and sent from `GetModSettings`

You can continue to the next article to dive into receiving settings changes, and some basic concepts behind client and server data.