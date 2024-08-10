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

## Great Food

Item tag `minecolonies_tweaks:decent_food` tagged items have same function like Tier 3 foods.<br>
(`data/minecolonies_tweaks/tags/items/great_food.json`)<br>
Colonists will got extra happiness bonus.

## Decent Food

Item tag `minecolonies_tweaks:decent_food` tagged items have same function like Tier 3 foods.<br>
(`data/minecolonies_tweaks/tags/items/decent_food.json`)<br>
Colonists will reset unhappiness timer.<br>

`great_food` tagged items are automatically included here.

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
![image](https://github.com/user-attachments/assets/cd8e4575-1d29-4573-a841-154aef1ee825)
