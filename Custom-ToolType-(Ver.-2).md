# Notice

This page is for version >= 1.20.1-2.35.<br>
Please See [Legacy Page](Custom-ToolType) if version is 1.19.2 or < 1.20.1-2.35.

# Summary

`Custom ToolType` can be declare at json file.<br>
This will add a new tool for Citizen's work.

# Config File

Config file path is `'config/minecolonies_tweaks-custom_tools.json'`.<br>
You can declare custom tool data as Json Object in Json Array.

## Example

`config/minecolonies_tweaks-custom_tools.json`
```json
[
	{
		"name": "carrot",
		"defaultLevel": 3
	},
	{
		"name": "leather",
		"autoLevelType": "VANILLA_ARMOR",
		"defaultLevel": 1
	}
]
```

![image](https://github.com/user-attachments/assets/ec6183c1-f8fc-4d32-9784-60f3e19b672e)

[Tool Level Tag](Tool-Level-Tags) is skipped in this example.

# Json Specification

Each Json Object in Root Array will be Custom ToolType.<br>

Need RESTART client/server instance when config changed.<br>
Also should client/server must have same data.

## Object Specification

|No.|Key|Skippable|Desc.|
|-|-|-|-|
|1|name|X|Should be consist of only lowercase alphabet and number and _. ([a-z0-9_])<br><br>also can't duplicated with existing tool types.|
|2|autoLevelType|O|Set method of how to define tool's level automatically.<br>If skipped, will be 'NONE'<br>See [AutoLevelType](Custom-ToolType-(Ver.-2)#AutoLevelType) fore more detail|
|3|durabilityBase|O|Uses for `autoLevelType` is `DURABILITY_BASE`|
|4|defaultLevel|O|Set default tool level<br>If skipped, items not defined tool level are can't be used.|
|5|translationKey|O|if skipped, will be `minecolonies_tweaks.custom_tooltype.TOOL_NAME`

## AutoLevelType

|No.|Name|Desc.|
|-|-|-|
|1|NONE|Should define [Tool Level Tag](Tool-Level-Tags) to each items manually|
|2|VANILLA_ARMOR|Follow item's Armor level<br>If item is not armor, tool level will follow `defaultLevel`|
|3|VANILLA_TOOL|Follow item's mining level<br>If item does not have tier, will level will follow `defaultLevel`|
|4|DURABILITY_BASE|Tool level is `item's durability` / `durabilityBase`<br>If item is not damageable, tool level is 5<br>MineColonies's Shield Tool type is works like this.|

[Tool Level Tag](Tool-Level-Tags) can override AutoLevelType

# MineColonies' built-in ToolTypes

|Name|Usage|AutoLevelType|
|-|-|-|
|none|None|NONE, Level is always be -1|
|pickaxe|Pickaxes|VANILLA_TOOL|
|shovel|Shovels|VANILLA_TOOL|
|axe|Axes|VANILLA_TOOL|
|hoe|Hoes|VANILLA_TOOL|
|sword|Swords|Base on item's mining level(tier)|
|bow|Bows|DURABILITY_BASE|
|rod|Fishing Rods|DURABILITY_BASE|
|shears|Shears|DURABILITY_BASE|
|shield|Shields|DURABILITY_BASE|
|helmet|Helmets|VANILLA_ARMOR|
|leggings|Leggings|VANILLA_ARMOR|
|chestplate|Chestplates|VANILLA_ARMOR|
|boots|Boots|VANILLA_ARMOR|
|flintandsteel|Flint and steels|DURABILITY_BASE|

# Tag

See [[here|Tool-Level-Tags]]