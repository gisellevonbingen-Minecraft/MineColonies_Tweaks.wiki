# Summary

`Custom CraftingModule` can be declare at common config.<br>
This will add 'Crafting Recipes' tab on building.

Can add recipes using MineColonies's Custom Recipe system.<br>
Also this module can't teach recipes. Only supports Custom Recipes.

# Important

Need build a new building for added Custom CraftingModule will operate.

# Specification

Can declare multiple Custom CraftingModule .<br>
Just add elements at Config.

Need RESTART client/server instance when config changed.<br>
Also should client/server must have same data.

`minecolonies_tweaks-common.toml`
```toml
[buildings]
	customCraftingModules= [
		"{\"name\": \"YOUR_MODULE_NAME_1\", \"buildingId\": \"BUILDING_ID_1\", \"jobId\": \"JOB_ID_1\"}",
		"{\"name\": \"YOUR_MODULE_NAME_1\", \"buildingId\": \"BUILDING_ID_1\", \"jobId\": \"JOB_ID_2\", \"forceVisible\": true}",
	]
```

## Element Specification

|No.|Key|Skippable|Desc.|
|-|-|-|-|
|1|name|X|should be consist of only lowercase alphabet and number and _. ([a-z0-9_])|
|2|buildingId|X|building id what add this module.<br>the id where delcared at code on MineColonies and Addon.<br>[MineColonies Code](https://github.com/ldtteam/minecolonies/blob/version/main/src/main/java/com/minecolonies/api/colony/buildings/ModBuildings.java)<br>can skip 'minecolonies:'.|
|3|JobId|X|job id what handle this module.<br>the id where delcared at code on MineColonies and Addon.<br>[MineColonies Code](https://github.com/ldtteam/minecolonies/blob/version/main/src/main/java/com/minecolonies/api/colony/jobs/ModJobs.java)<br>can skip 'minecolonies:'.|
|4|forceVisible|O|if true, show module tab if recipes are empty.<br>if skipped, will be false.|

# Assets

Add modules are need module icon file and translation.

Icon file is must placed at `'assets/minecolonies/textures/gui/modules/YOUR_MODULE_NAME.png'` in resource pack.

Translation path is `'com.minecolonies.coremod.gui.workerhuts.recipe.YOUR_MODULE_NAME'`.

# Custom Recipe Key

If you add custom recipe to this module, add `'crafter'` key on custom recipe json<br>
The value like `'MODULE_JOB_ID`` + `'_'` + `'MODULE_NAME'`.

e.g.) if job id is `'farmer'` and module name is `'test'`,<br>
    then `'crafter'` should have value is `'farmer_test'`.

# Example

## Config file

`minecolonies_tweaks-common.toml`
```toml
[buildings]
	customCraftingModules = ["{\"name\": \"test\", \"buildingId\": \"farmer\", \"jobId\": \"farmer\", \"forceVisible\": false}"]
```

Above is meaning this.
```json
{
   "name":"test",
   "buildingId":"farmer",
   "jobId":"farmer",
   "forceVisible":false
}
```

## Custom recipe file

`data/DATAPACK_NAME/crafterrecipes/biofuel.json`
```json
{
   "type":"recipe",
   "additional-output":[],
   "crafter":"farmer_test",
   "inputs":[
      { "item":"minecraft:wheat" }
   ],
   "intermediate":"minecraft:air",
   "min-building-level":1,
   "result":"mekanism:bio_fuel",
   "count":5
}
```

## Assets

Resource pack file for test.
[test.zip](https://github.com/user-attachments/files/16314318/test.zip)

## Ingame result

![image](https://github.com/user-attachments/assets/25306be2-f436-481c-8688-9c3ec5384a54)

