# 1. Common (Baker, Mixer, Sawmill… etc.)

## 1-1. progressMultiplier

|Name|Value|
|-|-|
|Type|int|
|Default|10|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

## 1-2. hittingTime

|Name|Value|
|-|-|
|Type|int|
|Default|3|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

# 2. Sifter

## 2-1. progressMultiplier

|Name|Value|
|-|-|
|Type|int|
|Default|50|
|Range|0 ~ 2,417,486,647|

Final siftingTicks = progressMultiplier - strengthLevel

# 3. Farmer

## 3-1. workDelay

|Name|Value|
|-|-|
|Type|int|
|Default|40|
|Range|0 ~ 2,417,486,647|

Final delay = workDelay - (skillDivider * staminaLevel)

## 3-2. skillDivider

|Name|Value|
|-|-|
|Type|double|
|Default|2.0|
|Range|1.0 ~ 2,417,486,647.0|

Final delay = workDelay - (skillDivider * staminaLevel)

## 3-3. actionsDoneUntilDumping

|Name|Value|
|-|-|
|Type|int|
|Default|256|
|Range|64 ~ 2,417,486,647|

If farmer's harvested count reached to this, farmer will go to dump.

## 3-4. plantAfterHarvest

|Name|Value|
|-|-|
|Type|boolean|
|Default|true|

Whether plant seed after harvest crop.

## 3-5. plantAfterHoe 

|Name|Value|
|-|-|
|Type|boolean|
|Default|true|

Whether plant seed after hoeing dirt.