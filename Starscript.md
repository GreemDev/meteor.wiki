[Starscript](https://github.com/MeteorDevelopment/starscript) is the formatting language currently used in various aspects of Meteor.
Full syntax information can be found [here](https://github.com/MeteorDevelopment/starscript/wiki).

# Variables & functions
A list of standard library functions/variables can be found [here](https://github.com/MeteorDevelopment/starscript/wiki#standard-variables).

The following lists have single letters before each entry, `V` or `F`. V means variable, as in you just access it `like.this`. F indicates a function, and as such you need to call the function, often with an argument, or value, passed in, such as this: `meteor.isModuleActive("dash")`.

## General
- V |`kotlin` - Currently loaded version of Kotlin.
- V |`gameVersion` - Current Minecraft version.
- V |`fps` - Current FPS.
- V |`ping` - Your ping.
` V |`time` - A formatted version of your system's current time.

## Meteor
- V |`meteor.version` - Current version & revision of GreemDev's Meteor fork.
- V |`meteor.modules` - Number of currently loaded modules.
- V |`meteor.activeModules` - Number of currently active modules.
- F |`meteor.isModuleActive(id)` - Returns value of true when the module with the specified ID is active.
  - `id` should be of type `String`.
- F |`meteor.getModuleInfo(id)` - Returns an informational string about the module.
  - `id` should be of type `String`.

//todo

