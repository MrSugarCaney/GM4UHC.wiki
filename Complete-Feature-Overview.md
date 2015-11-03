This page will list all the features that come with the GM4UHC plugin.

## Game Management
The plugin knows 3 matchs states: LOBBY, PREPARING and RUNNING. In this section, all the features are
listed by the match state the features feature in.

### Lobby
In this state, players will gather before the actual game starts.

* All players who join the server will automatically teleport to the lobby spawn location and get their gamemode changed to
survival.
* In the lobby, you will be constantly healed and feeded. 
* You'll be prevented from any damage you might take.
* The lobby is protected from placing blocks, breaking blocks and interacting with blocks.

### Preparing
The world and players will be made ready for the match during this state.

* Gamerules will be changed (commandBlockOutput=false,keepInventory=false,naturalRegeneration=false).
* The plugin will configure the world border.
* The time will be set to day.
* All players get resistance to prevent damage.
* Inventories and xp will be cleared.
* Players will be healed and feeded.
* All participating players (the ones that have been assigned a team) will be spread over the world.
* Countdown will start.
* Players can't move during the countdown.

### Running
The following happens during a game:

* Ghast drops have been changed. If a ghast drops a tear, the tear will be replaced by 3 golden ingots. If no tear is about to be dropped,
a single golden ingot is added to the drops. Besides the ingot(s), 0-4 golden nuggets will drop as well. This is to prevent regeneration potions.
* Witch drops have been slightly altered. Instead of glowstone dust, witches drop gold ingots. This is to prevent level II potions.
* Glowstone blocks will drop whole blocks instead of dust. This is to prevent level II potions.
* Dying will automatically turn you into spectator mode.
* There will be a configurable grace period at the start of the game where no player can harm each other.
* You'll have resistance for the first 10 seconds of the game.
* Death messages will also show you how many players and how many teams are left. This will also announce the winner if that's the only team left.
* Players will drop their skull when they die. Picking the skull up will log it to the console with the `SKULL-PICKUP` prefix.
* A golden apple can be crafted when surrounding a player skull with 8 golden nuggets.
* Being logged out for too long will result in death. This is configurable in the configuration. The time you have been offine is cummulative,
meaning that being offline for 2 minutes and later for 3 minutes counts the same as one 5 minute session.
* After the border has stopped shrinking, lava will slowly rise. When you are at the lava level or below, you'll get lava damage. The lava is shown
5 blocks below your feet by block break particles.
* The worldborder will automatically start shrinking after the grace period has ended.
* Chunks can be prevented from loading in the configuration file.

## Chat Management
These features are there to help organise the chat.

* Players' chat messages are gray coloured. Mod messages (player with `uhc.mod` permission) are coloured white.
* /shout will broadcast a message that stands out in the chat to all players.