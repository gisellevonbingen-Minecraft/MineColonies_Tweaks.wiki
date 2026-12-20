
# Summary

In MineColonies, food are separated to 4 grades.

1. Tier 3
2. Tier 2
3. Tier 1
4. Other

Some foods added from MineColonies are have tier, and there have special bonus.<br>
Other foods are no tier.<br>

Custom food tags assign a MineColonies food tier to eligible foods.<br>
When colonists eat tagged food, it counts toward the quality of their recent diet and restores twice as much saturation as the same food would without the tag.<br>
The assigned tier also affects dining hall menu and residence upgrade warnings.

# Tags

Items are tagged below tag added will be add tooltip.

|Tag|Food Tier|1.20.1 Tag File|1.21.1 Tag File|Additional Effect|
|-|-|-|-|-|
|`minecolonies_tweaks:great_food`|3 — Great Food|[great_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/great_food.json)|[great_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.21.1/src/main/resources/data/minecolonies_tweaks/tags/item/great_food.json)|Eating this food grants a temporary happiness bonus.|
|`minecolonies_tweaks:decent_food`|2 — Decent Food|[decent_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/decent_food.json)|[decent_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.21.1/src/main/resources/data/minecolonies_tweaks/tags/item/decent_food.json)|—|
|`minecolonies_tweaks:fine_food`|1 — Fine Food|[fine_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.20.1/src/main/resources/data/minecolonies_tweaks/tags/items/fine_food.json)|[fine_food.json](https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/blob/1.21.1/src/main/resources/data/minecolonies_tweaks/tags/item/fine_food.json)|—|
|—|0|—|—|—|

# Examples

- 1.20.1 — `data/minecolonies_tweaks/tags/items/great_food.json`
- 1.21.1 — `data/minecolonies_tweaks/tags/item/great_food.json`

```json
{
	"values": [
		"minecraft:cooked_beef"
	]
}
```
![image](https://github.com/user-attachments/assets/63a030e6-31b9-4549-ac54-cc6fc519b7e2)

- 1.20.1 — `data/minecolonies_tweaks/tags/items/decent_food.json`
- 1.21.1 — `data/minecolonies_tweaks/tags/item/decent_food.json`

```json
{
	"values": [
		"minecraft:cooked_porkchop"
	]
}
```
![image](https://github.com/user-attachments/assets/77102dd3-c1f7-4082-b108-15248a8aaa63)

- 1.20.1 — `data/minecolonies_tweaks/tags/items/fine_food.json`
- 1.21.1 — `data/minecolonies_tweaks/tags/item/fine_food.json`

```json
{
	"values": [
		"minecraft:apple"
	]
}
```
![image](https://github.com/user-attachments/assets/0f957af5-ce5b-4440-9ef1-418c55bea5ce)

