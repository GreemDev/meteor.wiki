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

## Baritone
- V |`baritone.isPathing`: Whether or not Baritone is actively controlling your Minecraft player.
- V |`baritone.distanceToGoal`: Approximate distance to the current Baritone pathing goal.
- V |`baritone.process`: Current Baritone process. Relatively long result typically.
- V |`baritone.processName`: Current Baritone process name, such as "Mine."

## Camera
- V |`camera.pos.{x, y, z}`: Camera's X/Y/Z coordinate, respectively. 
  - Proper usage example: `camera.pos.x`.
- V |`camera.posOpposite.{x, y, z}`: Camera's X/Y/Z coordinate, respectively, in the opposite dimension.  
  - Proper usage example is similar to above.
- V |`camera.yaw`: Camera's yaw (horizontal) rotation.
- V |`camera.pitch`: Camera's pitch (vertical) rotation.
- V |`camera.direction`: Camera's cardinal or ordinal direction.

## Player
- V |`player`: Your username.
- V |`player.health`: Your health.
- V |`player.hunger`: Your hunger.
- V |`player.speed`: Your speed in blocks/second.
- V |`player.breakingProgress`: Your progress in breaking the block you're currently mining.
- V |`player.biome`: The biome you're currently in.
- V |`player.dimension`: The dimension you're currently in.
- V |`player.dimensionOpposite`: The opposite dimension to the one you're currently in.
- V |`player.pos`: Your position in the world, formatted as `X: _ Y: _ Z: _`.
- V |`player.pos.{x, y, z}`: The specific X/Y/Z coordinate you're located in. 
  - Proper usage example: `player.pos.z`.
- V |`player.posOpposite.{x, y, z}`: The specific X/Y/Z coordinate of the opposite dimension to the one you're currently in.
  - Proper usage example is similar to the above.
- V |`player.yaw`: Your player's yaw (horizontal) rotation.
- V |`player.pitch`: Your player's pitch (vertical) rotation.
- V |`player.direction`: Your player's cardinal or ordinal direction.
- V |`player.hand`: The item stack currently in your main hand. See [Item](https://github.com/GreemDev/meteor/wiki/Starscript#item).
- V |`player.offhand`: The item stack currently in your offhand. See [Item](https://github.com/GreemDev/meteor/wiki/Starscript#item).
- V |`player.handOrOffhand`: Your main item stack. See [Item](https://github.com/GreemDev/meteor/wiki/Starscript#item).
- V |`player.xp.{level, progress, total}`: Your various XP values. `level` is your current level, `progress` is your percentage of XP bar towards the next level, and `total` is the total number of experience points you have.
  - Proper usage example: `player.xp.progress`
- F |`player.hasPotionEffect(id)`: Checks whether you have the specified potion effect.
- F |`player.getPotionEffect(id)`: Returns the effect with the given ID if the player has it, null otherwise. See [Item](https://github.com/GreemDev/meteor/wiki/Starscript#potion-effect).
- F |`player.getStat(id)`, `player.getStat(id, type)`: Returns the specified statistic for yourself.
  - Supported Stat IDs
    - `mined`
    - `crafted`
    - `used`
    - `broken`
    - `picked_up`
    - `killed`
    - `killed_by`
    - `custom` (default)

//todo
