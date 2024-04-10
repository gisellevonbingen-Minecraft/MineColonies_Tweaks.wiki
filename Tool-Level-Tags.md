Should add tag to item to register to tool type.(both Existing, Custom Types)<br>
And each custom tool type have two tag types.
1. Common Tag
2. Level Tag

The item to registered, even have either one.

## Common Tag

Common tag name is `minecolonies_tweaks.tags.items.custom_tools.TOOL_NAME`.<br>
If the item have only `common tag`, its tool/mining level is set as default level.

`data/minecolonies_tweaks/tags/items/custom_tools/TOOL_NAME.json`
```json
{
   "values":[
      "namespace:path"
   ]
}
```

## Level Tag

Each level tag name is `minecolonies_tweaks.tags.items.custom_tools.TOOL_NAME.LEVEL`.<br>
if the item have 'level tag', its tool/mining level is set as `LEVEL` number after `TOOL_NAME` from tag name.
Level range is 0 ~ 5.

## Example 1

Add custom tool type's level tag to farmersdelight's knifes.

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

## Example 2

Add 'Pickaxe' tool type's level tag to Mekanism's Atomic Disassembler.

![image](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/assets/44163945/2d3e217c-9ca2-4e7a-ad27-7bacf36ef964)

`data/minecolonies_tweaks/tags/items/custom_tools/pickaxe/5.json`
```json
{
   "values":[
      "mekanism:atomic_disassembler"
   ]
}
```
