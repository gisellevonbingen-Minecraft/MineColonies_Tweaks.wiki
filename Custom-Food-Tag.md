# DELETED FEATURE

From MineColonies update, this feature been deleted.

# Summary

In MineColonies, food are separated to 4 grades.

1. Tier 3
2. Tier 2
3. Tier 1
4. Other

Some foods added from MineColonies are have tier, and there have special bonus.<br>
Other foods are no tier.<br>

When colonists eat Tier 3 foods, they will got extra happiness bonus.<br>
When colonists eat Tier 1~2 foods, they will reset unhappiness timer.<br>

Using Custom Food Tag can foods are have function like tiered food.

# Tags

Items are tagged below tag added will be add tooltip.

|Tag|Food Tier|Example|
|-|-:|-|
|minecolonies_tweaks:great_food|3|[fine_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/fine_food.json)|
|minecolonies_tweaks:decent_food|2|[decent_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/decent_food.json)|
|minecolonies_tweaks:fine_food|1|[great_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/great_food.json)|
|-|0|-|

## Tier 3 - Great Food

Item tag `minecolonies_tweaks:great_food` tagged items have same function like Tier 3 foods.<br>
(`data/minecolonies_tweaks/tags/items/great_food.json`)<br>
Colonists will got extra happiness bonus.

## Tier 2 - Decent Food

Item tag `minecolonies_tweaks:decent_food` tagged items have same function like Tier 2 foods.<br>
(`data/minecolonies_tweaks/tags/items/decent_food.json`)<br>
Colonists will reset unhappiness timer.<br>

## Tier 1 - Fine Food

Item tag `minecolonies_tweaks:find_food` tagged items have same function like Tier 1 foods.<br>
(`data/minecolonies_tweaks/tags/items/find_food.json`)<br>
Colonists will reset unhappiness timer.<br>

# Examples

`data/minecolonies_tweaks/tags/items/great_food.json`
```json
{
	"values": [
		"minecraft:cooked_beef"
	]
}
```
![image](https://github.com/user-attachments/assets/63a030e6-31b9-4549-ac54-cc6fc519b7e2)

`data/minecolonies_tweaks/tags/items/decent_food.json`
```json
{
	"values": [
		"minecraft:cooked_porkchop"
	]
}
```
![image](https://github.com/user-attachments/assets/77102dd3-c1f7-4082-b108-15248a8aaa63)

`data/minecolonies_tweaks/tags/items/fine_food.json`
```json
{
	"values": [
		"minecraft:apple"
	]
}
```
![image](https://github.com/user-attachments/assets/0f957af5-ce5b-4440-9ef1-418c55bea5ce)

