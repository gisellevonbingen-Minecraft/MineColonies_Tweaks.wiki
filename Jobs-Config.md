# Common (Baker, Mixer, Sawmill… etc.)

## progressMultiplier

|Name|Value|
|-|-|
|Type|int|
|Default|10|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

## hittingTime

|Name|Value|
|-|-|
|Type|int|
|Default|3|
|Range|0 ~ 2,417,486,647|

Final craftingTicks = progressMultiplier / craftSkillLevel * hittingTime

# Sifter

## progressMultiplier

|Name|Value|
|-|-|
|Type|int|
|Default|50|
|Range|0 ~ 2,417,486,647|

Final siftingTicks = progressMultiplier - strengthLevel

# Farmer

## workDelay

|Name|Value|
|-|-|
|Type|int|
|Default|40|
|Range|0 ~ 2,417,486,647|

Final delay = workDelay - (skillDivider * staminaLevel)

## skillDivider

|Name|Value|
|-|-|
|Type|double|
|Default|2.0|
|Range|1.0 ~ 2,417,486,647.0|

Final delay = workDelay - (skillDivider * staminaLevel)

## actionsDoneUntilDumping

|Name|Value|
|-|-|
|Type|int|
|Default|256|
|Range|64 ~ 2,417,486,647|

If farmer's harvested count reached to this, farmer will go to dump.

## plantAfterHarvest

|Name|Value|
|-|-|
|Type|boolean|
|Default|true|

Whether plant seed after harvest crop.

## plantAfterHoe 

|Name|Value|
|-|-|
|Type|boolean|
|Default|true|

Whether plant seed after hoeing dirt.