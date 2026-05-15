# Introduction

Command is `minecolonies_tweaks`.<br>
And also can use `tweaks_mc`.

# Category

|Name|Description|
|-|-|
|[citizens](#category---citizens)|Commands about Citizen|
|[researches](#category---researches)|Commands about Research|

# Category - Citizens

|Grammar|Description|Fully example|
|-|-|-|
|saturation full <COLONY_ID> <CITIZEN_ID>|Set citizen's saturation full|/tweaks_mc citizens saturation full 1 1|
|saturation empty <COLONY_ID> <CITIZEN_ID>|Set citizen's saturation empty|/tweaks_mc citizens saturation empty 1 1|
|disease cure <COLONY_ID> <CITIZEN_ID>|Cure citizen's disease|/tweaks_mc citizens disease cure 1 1|
|disease set <DISEASE_NAME> <COLONY_ID> <CITIZEN_ID>|Set citizen's disease|/tweaks_mc citizens disease set minecolonies:influenza 1 1|

# Category - Researches

|Grammar|Description|Fully example|
|-|-|-|
|reset <COLONY_ID>|Cancel all researches in progress.<br>And undo all researches in complete.|/tweaks_mc researches reset 1|
|reset <COLONY_ID> <BRANCH_NAME>|Cancel all researches of branch in progress.<br>And undo all researches of branch in complete.|/tweaks_mc researches reset 1 minecolonies:civilian|
|complete <COLONY_ID>|Complete all researches.|/tweaks_mc researches complete 1|
|complete <COLONY_ID> <BRANCH_NAME>|Complete all researches of branch.|/tweaks_mc researches complete 1 minecolonies:civilian|
