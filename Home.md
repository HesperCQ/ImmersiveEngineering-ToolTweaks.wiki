# Immersive Engineering - Tool Tweaks [WIP]

An Immersive Engineering add-on that allows balancing of some IE Tools using datapacks.
In many modpacks Immersive Engineering Tools seem to fall behind due to more powerful tools existing in other mods.
This Add-On is supposed to make adjusting IE Tools easier.

## Features
- Railgun
  - Add ammunition & modify attributes
    - Launch: Input Item, Charge Duration, Speed, Deviation
    - Projectile: Damage, Gravity, On-Hit-Commands, Ignores-Arrow-Deflection, Colors 
- Drill
  - Add new Drill Heads with custom attributes
    - Mining: Size, Depth, Speed, Tier
      - Vein Mining: Block Filter, Limit
    - Visuals: Default or custom Textures, Color
    - Other: Attack Damage, Durability, Repair Material
- Manual
  - Additional pages in the Manual
    - Drill Head pages showing stats and crafting recipe (only when recipe is crafting or blueprint)
    - Also shows recipe for Advanced Drill Heads Blueprint if recipe exists
    - Railgun Ammunition shows stats (extra text can be added via resource pack to explain what happens due to on-hit-commands)
- Some default content
  - Added Diamond Drill Head (4x4x1)
  - Added Netherite Drill Head (5x5x1)
  - Added Echo Drill Head (Vein Mining)
  - Added Pneumatic Drill Head (3x3x3)
  - Added Recipes for new drill heads using a new custom blueprint
  - Modified Aluminum Rods to charge twice as fast
  - Modified Blaze Rods to no longer set players on fire (due to no command existing for setting players on fire). Instead they can set blocks on fire and the on fire duration for mobs was tripled
  - Added Lightning Rods as railgun ammunition (they spawn lightning during thunderstorms)
  - Modified Ender Rods to apply the glow effect or be placed on solid blocks

## Quick Start for Modpack Authors / Server Admins
- [Example Data & Resource Pack](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/wiki/Example-Packs)
- [Using Data Packs](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/wiki/Using-Data-Packs)  
- [Using Resource Packs](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/wiki/Using-Resource-Packs)

## How to contribute
### Translations
Feel free to create a pull request but make sure that everything needed for the default content is translated (check the Resource Pack pages).
### Other
Idk. If it looks good I might merge it :)

## Known Issues / Limitations
- Custom Drill Heads are difficult to use as ingredients for crafting recipes as they are all the same item, only with different nbt (similar to potions)
- Blaze Rods do not set players on fire (if someone provides a command that works reliably I can fix this)
- Launch Data for Ender-Pearl, Trident & Sawblade can not be adjusted
- Railgun Projectiles look like they are flying in the wrong direction - This is a general minecraft issue, check out my fix in case you do not have another mod installed that fixes that:
- Railgun sound design - The railgun sounds behave a little different then normal. It also now plays a little "ding" sound when a shot is fully charged. This is because I could not get the charge sound to line up with custom charge times. If someone comes up with an idea for sound design for variable charge times I would be open to it (pitch alone does not seem to work, due to it being limited to I think 0.5 - 2, and I am not sure what the exact lengths of the charge sounds are)
- No port to other versions is planned at the moment
