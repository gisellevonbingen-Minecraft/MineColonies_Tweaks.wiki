You can prevent certain items from being used as tools by using the blacklist tag.

# Overview

```
Tag name: minecolonies_tweaks:tool_blacklists/TOOL_NAME
Asset path: data/minecolonies_tweaks/tags/items/tool_blacklists/TOOL_NAME.json
```

# Example
`data/minecolonies_tweaks/tags/items/tool_blacklists/pickaxe.json`.
```json
{
    "values": [
        "minecraft:diamond_pickaxe"
    ]
}
```
![image](https://github.com/user-attachments/assets/a4681840-9d5f-467e-8605-2e6f666959ec)

# All Blacklist

Items contained in the 'all' tag instead of `TOOL_NAME` cannot be used by any tool.

Example: `data/minecolonies_tweaks/tags/items/tool_blacklists/all.json`.
```json
{
    "values": [
        {
            "required": false,
            "id": "#tconstruct:modifiable"
        }
    ]
}
```
# MineColonies' built-in ToolTypes

|Name|Usage|
|-|-|
|none|None|
|pickaxe|Pickaxes|
|shovel|Shovels|
|axe|Axes|
|hoe|Hoes|
|sword|Swords|
|bow|Bows|
|rod|Fishing Rods|
|shears|Shears|
|shield|Shields|
|helmet|Helmets|
|leggings|Leggings|
|chestplate|Chestplates|
|boots|Boots|
|flintandsteel|Flint and steels|
