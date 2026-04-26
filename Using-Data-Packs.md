# Setup Data Pack Structure
This it what it should look like:
You can copy the structure from here, and delete all files that you do not want to override.

# Disable Default Content
You can use the [pack.mcmeta](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/blob/Example_Packs_1.20.1/IE_HCQ_TT_Example_Datapack/pack.mcmeta) in a datapack file to disable default content. If you use KubeJS, use a server script and use the remove function in the "ServerEvents.highPriorityData" event.
`ServerEvents.highPriorityData(event => {
  event.remove({ id: 'ie_hcq_tool_tweaks:railgun_projectiles/lightning_rod' });
})`

# Add Drill Head
You can add a drill head by adding a drill head file to your datapack (or change a drill by adding a file with the same name as an existing one). Check out the [example datapack](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/wiki/Example-Packs) to see how the files look and where you need to place them in your datapack. Alternatively check out the [data](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/tree/1.20.1/src/main/resources/data/ie_hcq_tool_tweaks) folder of the mod for more examples.

Below is a short explanation of what the attributes in the files control.

## Attributes
- miningSize: Diameter of the blocks mined at once. (Whole Number)
- miningDepth: Depth (away from the player) of the blocks mined at once. (Whole number)
- miningTier: Controls what blocks it can break, based on pickaxe material (0 - Wood, 1 - Stone, 2 - Iron, 3 - Diamond, 4 - Netherite)
- miningSpeed: How fast you can break blocks. (This base number gets influenced by haste and similar, having all 3 Auger upgrades give +6 mining speed; Netherite pickaxe has a base speed of 9 but gets a higher base speed easily because of the Haste enchantment (Haste 5 gives + 26 Speed)) (Whole Number)
- veinMiningTag: Limits the blocks that can be vein mined by the drill to blocks of this tag (block tag not item tag)
- attackDamage: Similar to attack damage on vanila tools. (Whole number)
- durability: How many blocks you can break before you need to repair the drill head. (Whole Number)
- repairMaterial: Ingredient that can be used in the anvil to repair the drill head. Uses the ingredient syntax (e.g. `[{"item": "minecraft:blaze_powder"},{"item": "minecraft:blaze_rod"}]`)
- texture: Texture Resource Location for the 3d model of the drill head (e.g. `"ie_hcq_tool_tweaks:item/3d_drillheads/orange"`, the mod comes with one texture for each minecraft color, but you can also use resource packs to add your own)
- color: Color of the drill head item (e.g. in your inventory, uses Hexadecimal value e.g. `"#FFA500"`)
## Add Drill Head Recipes
Drill head recipes are added like any other recipe. Just make sure that the output sets the nbt data correctly for the drill head you want. You have to set the nbt attribute "drillhead_variant_id" to the id of the drill head definition (the name of the file). Example for the netherite drill head recipe output: `{"item": "ie_hcq_tool_tweaks:drillhead", "nbt": "{drillhead_variant_id:netherite}"}` [Full Recipe](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/blob/1.20.1/src/main/resources/data/ie_hcq_tool_tweaks/recipes/drillheads/netherite.json)

# Adjust / Add Railgun Ammunition
You can add a railgun projectile by adding a railgun_projectile file to your datapack (or change a projectile by adding a file with the same name as an existing one). Check out the [example datapack](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/wiki/Example-Packs) to see how the files look and where you need to place them in your datapack. Alternatively check out the [data](https://github.com/HesperCQ/ImmersiveEngineering-ToolTweaks/tree/1.20.1/src/main/resources/data/ie_hcq_tool_tweaks) folder of the mod for more examples.

Below is a short explanation of what the attributes in the files control.
## Attributes
- ammo: Ingredient for what items will be accepted as input for this projectile (Uses Ingredient syntax; e.g. `{"tag": "#forge:storage_blocks/diamond"}`)
### firing
- chargeDuration: How many ticks you need to hold down the use button before you can release to fire. (Whole number)
- speed: How fast the projectile moves
- deviation: How much the projectile will move in a different direction then the one you are aiming at (at random) (Decimal number)
- isValidForTurret: IDK (There is a field for this in the IE API but I could not figure out what it is used for, as turrets can not fire railgun projectiles)
### projectile
- damage: How much damage entities take when they are hit by the projectile (Decimal number)
- gravity: How fast the projectile moves down on its own (Decimal number)
- useUpgradedProjectile: If the projectile should use the new class added by this mod (If no, it will use the default one from immersive engineering). The upgraded class ignores projectile deflection of the wither and of mod bosses that reuse the wither armor (like e.g. cataclysm bosses). Additionally it has slightly changed hit detection for hitting blocks.
- railgunRenderColors: Array of colors or array of array of colors to be used for the projectile rendering (e.g. `["0x964B00","0x964B00","0x964B00","0x964B00","0x964B00","0x964B00"]`). I recommend just changing the color values and not the structure.
#### commandHooks
- onHitEntity: Array of Commands to be executed by the hit entity. (e.g. `["effect give @s minecraft:glowing 30 0 true"]`)
- onHitBlock: Array of Commands to be executed at the position of the hit block.
- onHitBlockNorth: Same as onHitBlock, but only triggered when block is hit from North.
- onHitBlockEast: Same as onHitBlock, but only triggered when block is hit from East.
- onHitBlockSouth: Same as onHitBlock, but only triggered when block is hit from South.
- onHitBlockWest: Same as onHitBlock, but only triggered when block is hit from West.
- onHitBlockUp: Same as onHitBlock, but only triggered when block is hit from Up.
- onHitBlockDown: Same as onHitBlock, but only triggered when block is hit from Down. 