# CONFIG.YML FILE

The config.yml file has many different sections, allowing for in-depth configuration. 

## MESSAGES CONFIGURATION

All messages, administrative and player alike, can be modified in MiniMessage format within the config.yml. Messages are grouped into the following sections:

1. Prefix: Global prefix that applies to all messages

2. User Messages:

* User Help Message
* Scoreboard Toggle On/Off Message
* Team Messages
* Speedrun Start/Stop Messages
* Objective Messages
* Combat Logging Messages
* Error Message

3. Admin Messages:

* Admin Help Message
* Other Admin Messages

## SCOREBOARD CONFIGURATION

Within the scoreboard configuration, the global scoreboard can be toggled on/off, and the update interval can be modified. Larger update intervals will be less intensive on the server.

Messages displayed on the scoreboard can also be customized here.

## TITLE CONFIGURATION

This section allows configuration of the "game over" title that appears when a game ends. It can be enabled/disabled. The messages that appear can be customized, and a sound can be played.

## TEAMS CONFIGURATION

Within the teams configuration are four main sections:

1. Team Inventory Configuration: Title and Interaction Cooldown

2. Option to message teammates when numbered objectives are incremented.

3. PvP options

4. Actual Team Definitions: 16 by default - more can be added using the default teams as format examples.

## WORLD CONFIGURATION

In this section you can select if you would like the previously generated speedrun world to delete when the plugin starts. You can also set a spawnpoint for players that join the game before a speedrun starts (i.e., the lobby spawn point). 

## GAME RULES CONFIGURATION

All vanilla Minecraft game rules are included in this section. You can leave this section untouched and change game rules the standard way if you choose, however this section allows an option to set certain game rules permanently without having to set them every time a map is created.

## STRUCTURE CONFIGURATION

This section allows you to define the horizontal and vertical detection radii for all structures in the game. Because some structures are much larger than others, and the plugin wants to ensure future structures are supported as well, these numbers are left to the player to determine. All current structures have been pre-defined with radii that are generally correct, however some trial and error may be required for some structures to get it how you want it. 

Bukkit's API has a structure search result method that is implemented in this plugin to locate structures, however it does not return the y-coordinate for these structures. Thus, the average y-coordinate for structures must also be defined. Players must be within the average y-coordinate plus or minus the height of a structure for them to be considered as "within" the structure. This works well for most structures, but a few to keep your eye on are structures that have a wide variation in y-coordinates: trial chambers, strongholds, and mineshafts specifically.

Average y-coordinates can also be set relative to 'ground' level. For example, buried treasure is typically about 4-5 blocks underground, so the average y-coordinate here is set at 'ground - 4'.
