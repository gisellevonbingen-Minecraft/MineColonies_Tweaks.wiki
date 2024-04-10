# Summary

`Custom ToolType` can be declare at common config.<br>
This will add a new tool for Citizen's work.

See the completed example => https://github.com/supernova0102/Colonial-Delight_compat<br>

# Simplest Example

This is simplest example what add 'knives' tool type.

1. Declare custom tool type.

`minecolonies_tweaks-common.toml`
```toml
[tools]
	customTypes = ["{\"name\": \"knives\", \"hasVariableMaterials\": false}"]

```

2. Create a new tag to register items to custom tool type.<br>
Skipped explain `Level Tags` for now.

`data/minecolonies_tweaks/tags/items/custom_tools/knives.json`
```json
{
   "values":[
      "farmersdelight:flint_knife",
      "farmersdelight:golden_knife",
      "farmersdelight:iron_knife",
      "farmersdelight:diamond_knife",
      "farmersdelight:netherite_knife"
   ]
}
```

3. Add recipe used added custom tool type.

`data/minecolonies/crafterrecipes/assistantcook/test.json`
```json
{
	"type": "recipe",
	"crafter": "cookassistant_crafting",
	"inputs": [
		{
			"item":"minecraft:beef"
		}
	],
	"intermediate": "minecraft:air",
	"count":"2",
	"result":"farmersdelight:minced_beef",
	"tool": "knives"
}
```

4. Add translation

`assets/minecolonies_tweaks/lang/en_us.json`
```json
{
    "minecolonies_tweaks.custom_tooltype.knives": "Knives"
}
```

5. Check in game

![image](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/assets/44163945/73507824-5661-4477-aed1-e2720dab23af)

![image](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/assets/44163945/0ac8f765-fc8f-48fe-87f2-6b91dcc6de2b)

# ToolType Specification

Can declare multiple Custom ToolType.<br>
Just add elements at Config.

Need RESTART client/server instance when config changed.<br>
Also should client/server must have same data.

`minecolonies_tweaks-common.toml`
```toml
[tools]
	customTypes = [
		"{\"name\": \"knives\", \"hasVariableMaterials\": false}",
		"{\"name\": \"guns\", \"defaultLevel\": 3}"
	]
```

## Element Specification

|No.|Key|Skippable|Desc.|
|-|-|-|-|
|1|name|X|should be consist of only lowercase alphabet and number and _ ([a-z0-9_])|
|2|defaultLevel|O|set default tool/mining level for items<br>this value will be use to items are wasn't having level tag<br>should be 0 ~ 5<br>if skipped, default level is defined by `hasVariableMaterials`|
|3|hasVariableMaterials|O|if skipped, this value will be `false`<br>if `true`, default level be -1 else be 1|
|4|translationKey|O|if skipped, will be `minecolonies_tweaks.custom_tooltype.TOOL_NAME`

# Tag

Should add tag to item to register to custom tool type.<br>
And each custom tool type have two tag types.
1. Common Tag
2. Level Tag

The item to registered, even have either one.

## Common Tag

Common tag name is `minecolonies_tweaks.tags.items.custom_tools.TOOL_NAME`.<br>
If the item have only `common tag`, its tool/mining level is set as default level.

## Level Tag

Each level tag name is `minecolonies_tweaks.tags.items.custom_tools.TOOL_NAME.LEVEL`.<br>
if the item have 'level tag', its tool/mining level is set as `LEVEL` number after `TOOL_NAME` from tag name.
Level range is 0 ~ 5.

## Example

![image](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/assets/44163945/73507824-5661-4477-aed1-e2720dab23af)

`data/minecolonies_tweaks/tags/items/custom_tools/knives/1.json`
```json
{
   "values":[
      "farmersdelight:flint_knife",
      "farmersdelight:golden_knife"
   ]
}
```

`data/minecolonies_tweaks/tags/items.custom_tools/knives/3.json`
```json
{
   "values":[
      "farmersdelight:iron_knife"
   ]
}
```

`data/minecolonies_tweaks/tags/items/custom_tools/knives/4.json`
```json
{
   "values":[
      "farmersdelight:diamond_knife",
      "farmersdelight:netherite_knife"
   ]
}
```