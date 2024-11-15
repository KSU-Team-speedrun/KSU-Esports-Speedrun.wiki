# ADMIN COMMANDS

## ADDING OBJECTIVES

To add objectives, use the following command format: **/speedrun addObjective [objectiveType] [target] <-flag(s)>**

### OBJECTIVE TYPES

There are four objective types: KILL, ENTER, MINE, and OBTAIN

### TARGETS

Targets include all living entities in Minecraft (for kill objectives), all structures, biomes, and portal types (for enter objectives), all block types (for mine objectives), and all item types (for obtain objectives).

Refer to in-game auto tab-completion for a full list of possible targets. 

Portal Types are dimension specific - i.e., for nether portals, the portal type can be either **WORLD_TO_NETHER** or **NETHER_TO_WORLD**.

### FLAGS

Flags are formatted as either _-w [weight]_ for weight flags, or _-n [number]_ for number flags. 

**WEIGHT FLAG** - Weight flags adjust the number of points awarded to a team when an objective is completed. If the weight is not specified, it is 1 by default.

**NUMBER FLAG** - Number/amount flags adjust the number of specific event completions that must take place before the objective is considered complete. Number flags cannot be used on enter objectives. 

### EXAMPLE

The following command will create an objective where the goal is to mine 64 grass blocks, and when complete the team will be awarded 5 points: _/speedrun addObjective MINE GRASS_BLOCK -n 64 -w 5_

## VIEWING OBJECTIVES

Non-participating administrators can view objectives and their corresponding numbers by typing **/objectives**. 

### ADMIN OBJECTIVE VIEW

![Screen Shot 2024-11-14 at 10 28 01 PM](https://github.com/user-attachments/assets/b3cef288-64f8-4969-9029-9d9325f707ef)

Participating players can also view objectives by typing **/objectives**; this displays a more user-centered objective UI that displays all objective information, grouped by **incomplete objectives** and **complete objectives**, and ordered by weight.

### NON-ADMIN OBJECTIVE VIEW

![Screen Shot 2024-11-14 at 10 35 54 PM](https://github.com/user-attachments/assets/e6b11b54-4931-48e2-bb84-3fba263b3e16)    ![Screen Shot 2024-11-14 at 10 36 17 PM](https://github.com/user-attachments/assets/935973ec-8373-473c-ad2a-72d86469261b)

## REMOVING OBJECTIVES

Objectives can be removed by typing **/speedrun remObjective [objectiveNumber]**, where _objectiveNumber_ corresponds to the number next to the objective in the **ADMIN OBJECTIVE VIEW**.

### EXAMPLE

Referencing the **ADMIN OBJECTIVE VIEW** shown above, the following command will remove the objective **MINE DIAMOND_ORE**: _/speedrun remObjective 1_


