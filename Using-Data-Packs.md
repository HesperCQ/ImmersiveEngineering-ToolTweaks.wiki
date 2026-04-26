# Setup Data Pack Structure
This it what it should look like:
You can copy the structure from here, and delete all files that you do not want to override.

# Disable Default Content

# Add Drill Head
You can add a drill head by adding a drill head file to your datapack. Check out the example datapack #### or the asset folder in the mod files #### to check out how these files look.
Below is a short explanation of what the attribute in the files control.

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

# Adjust / Add Railgun Ammunition
## Attributes