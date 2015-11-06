A list of all commands available. The moderator commands require a `uhc.mod` permission.

### All players
* **`/silence`** - This command will block all player messages. You will still receive messages that contain your full username or messages that are sent by moderators.
* **`/teamlist`** - Shows you a list of all the teams including their player and display colour. Aliases: `/tl`, `/tlist`.

### Moderators
* **`/mute <player>`** - This will prevent any normal player (not mods) from chatting. Executing the command again will unmute the player. Aliases: `/unmute`.
* **`/unmuteall`** - Unmutes all players.
* **`/modmail <message>`** - Will send a message to just the moderators (with `uhc.mod` permission). The message will have a gold `>> MOD MAIL` prefix so it stands out in chat. Aliases: `/mod`, `/mail`, `/modmsg`.
* **`/shout <message>`** - Shows a message enclosed by two lines filled with blue `=` characters. The default colour of the message is `AQUA` but can be altered by typing an `&` followed by the hexadecimal representation of the specific colour. A message in gold and green would look like `&6Gold and &aGreen!`. Aliases: `/broadcast`.
* **`/team <player 1> [player 2] ... [player n]`** - Creates a new team containing the players `player 1` through `player n` (with ![smileyface](http://www.sciweavers.org/upload/Tex2Img_1446503375/render.png)). Aliases: `/t`.
* **`/autoteam <player>`** - This will scroll through all teams that haven't got the amount of players specified in the configuration file. The given player will be automatically added to one of them. Aliases: `/auto`, `/tauto`.
* **`/remove <player>`** - Removes a player from their team. If the left team becomes empty, the team will be removed. Aliases: `/rem`, `/tr`.
* **`/teamcolour <player> <colour> [accent]`** - Sets the team colour of the team the specified player is in to the given colour. Optionally, you can give it an extra accent (BOLD, ITALIC etc.). Aliases: `/tc`, `/teamc`, `/teamcolor`, `/ta`, `/teama`, `/teamaccent`.
* **`/colours`** - This will list all available colour and accent names. Aliases: `/colors`, `/accents`.
* **`/teamless`** - This command will list all players that have no team. Aliases: `/tless`, `/noteam`.
* **`/parseteams`** - Parse all the teams that are pre-defined in the configuration file. All online players that match the given teams will be parsed. Aliases: `/parse`, `/tparse`.
* **`/die <player> <reason>`** - Will remove a player from the game. The player will die, drop their head and turn to spectator mode. This command should only be used in sever cases. A valid message is required. The message will show up in chat.
* **`/warn <player> <reason>`** - This will give the specified player a warning. The warning can only be seen by the player you warned and the console and will show the reason. The reason is really important, as it shows the player what they did wrong. When a player reached the amount of warnings as specified in the configuration file, this command will have the same effect as `/die`.
* **`/setlobby`** - This will set the spawn location for the lobby world. Should only be set once and is here because a normal world spawn results in getting spawned somewhere around that place.
* **`/switch`** - Lets you switch between the lobby and the arena world.
* **`/close`** - Closes the server for participants. All new players will automatically become spectators.
* **`/lack`** - Shows a list of all teams that lack players. Aliases: `/tlack`, `/tnotenough`, `/notenough`.