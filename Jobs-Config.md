# 0. Common

## 0-1. blockMiningDelay

|Name|Value|
|-|-|
|Version|1.20.1~|
|Type|int|
|Default|500|
|Range|0 ~ 2,417,486,647|

Revive the config removed in 1.20.1.

## 0-1. blockBuildingDelay

|Name|Value|
|-|-|
|Version|1.20.1~|
|Type|int|
|Default|15|
|Range|0 ~ 2,417,486,647|

Revive the config removed in 1.20.1.

## 0-2. menuPerLevel

|Name|Value|
|-|-|
|Version|1.20.1~|
|Type|int|
|Default|5|
|Range|0 ~ 2,417,486,647|

For restaurant and nether worker.

# 1. Crafting (Baker, Mixer, Sawmill… etc.)

## 1-1. progressMultiplier

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|int|
|Default|10|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

## 1-2. hittingTime

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|int|
|Default|3|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

## 1-3. decideDelay

|Name|Value|
|-|-|
|Version|1.20.1~|
|Type|int|
|Default|400|
|Range|0 ~ 400|

The delay ticks for go to work again after Citizen returned at hut.<br>
This was 0 before 1.20.1.

# 2. Sifter

## 2-1. progressMultiplier

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|int|
|Default|50|
|Range|0 ~ 2,417,486,647|

Final siftingTicks = progressMultiplier - strengthLevel

# 3. Farmer

## 3-1. workDelay

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|int|
|Default|40|
|Range|0 ~ 2,417,486,647|

Final delay = workDelay - (skillDivider * staminaLevel)

## 3-2. skillDivider

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|double|
|Default|2.0|
|Range|1.0 ~ 2,417,486,647.0|

Final delay = workDelay - (skillDivider * staminaLevel)

## 3-3. actionsDoneUntilDumping

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|int|
|Default|256|
|Range|64 ~ 2,417,486,647|

If farmer's harvested count reached to this, farmer will go to dump.

## 3-4. plantAfterHarvest

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|boolean|
|Default|true|

Whether plant seed after harvest crop.

## 3-5. plantAfterHoe 

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|boolean|
|Default|true|

Whether plant seed after hoeing dirt.

# 4. Builder

## 4-1. blockMiningDelayBuff

|Name|Value|
|-|-|
|Version|1.20.1~|
|Type|double|
|Default|0.5|
|Range|0.0 ~ 1.0|

Builder's blockMiningDelay = commonBlockingMiningDelay * thisValue

# 5. Structure

## 5-1. leavesFree

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|boolean|
|Default|true|

Until now, 'Leaves' were free blocks, and were automatically placed by builders when building.<br>
If this is off, Builders will requests 'Leaves' on needed it when build.

# 6. Warehouse

## 6-1. couriersPerLevel

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|integer|
|Default|2|
|Range|1 ~ 20|

# 7. Dyer

## 7-1. dyerDisableBleaching

|Name|Value|
|-|-|
|Version|1.19.2~|
|Type|bool|
|Default|true|

MineColonies vanilla behavior is `false`.<br>
Disables wool bleaching to avoid wool loop crafting.<br>
To take effect it requires using the command `/mc colony requestsystem-reset-all`

<img width="324" height="348" alt="image" src="https://github.com/user-attachments/assets/be5d2e4b-39c8-4204-85d6-87841905dc60" />
