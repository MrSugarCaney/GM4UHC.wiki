* **`team-size`** (int) [def: 2] - The amount of players a team consist out of. This is just used for the /auto command.
* **`team-plot`** (int) [def: 300] - The size of area a team starts in. A team-plot of 300 means that every team has a starting base of 300x300=90000 blocks.
This is used to determine the arena size.
* **`distance-threshold`** (double) [def: 0.75] - The minimum distance threshold each team should be apart on start. The distance is calculated by multiplying
the threshold with the team-plot.
* **`world-size`** (int) [def: -1] - The size (diameter) of the world. When chosen -1, the world will be automatically scaled baesd on the team-plot and the amount of teams.
* **`world-name`** (string) [def: world] - The world name of the arena. This is the name of the folder containing the world.
* **`lobby-name`** (string) [def: lobby] - The world name of the lobby. This is the name of the folder containing the lobby.
* **`grace-period`** (int) [def: 900] - The amount of seconds the grace period lasts.
* **`border-end`** (int) [def: 250] - The final size of the arena the world border shrinks to (diameter).
* **`time-mark`** (int) [def: 1200] - The amount of seconds between each mark broadcast saying how long the game has been played for.
* **`countdown`** (int) [def: 120] - The amount of seconds between the spreadind and the start of the game.
* **`shrink-time`** (int) [def: 5400] - The amount of seconds the border shrinks from the world-size to border-end (no shrinking in grace period).
* **`lava-time`** (int) [def: 900] - The amount of seconds it takes for the lava to reach the lava-max level. Should be at least 120.
* **`lava-max`** (int) [def: 70] - The maximum level the lava rises to. The lava won't rise above this limit.
* **`offline-time`** (int) [def: 300] - The amount of seconds a player may be offline before dying.
* **`warnings`** (int) [def: 3] - The amount of warnings a player may receive before dying. When there are 3 warnings, the player will die at the 3rd warning.
* **`chunk-loading`** (boolean) [def: false] - Enables (true) or Disables (false) chunk loading.
* **`chat.caps-allowed``** (double) [def: 0.3] - The percentage of characters in a message that are allowed to be uppercase. Surpassing this limit will automatically
turn all the letters to lowercase.
* **`chat.caps-ignore-length`** (int) [def: 4] - The size of the messages to ignore the caps filter. Great for things like AFK.
* **`chat.censor-message`** (string) [def: I love you all <3] - When foul language is detected in a message, this will show up instead of the message.
* **`colours.<playername>`** (string) - The colour special players have that don't participate. Your team colour will override this one.
* **`teams.<teamID>.members`** (string list) - The players that are part of the team.
* **`teams.<teamID>.color`** (string) - The name of the colour the teams have.
* **`teams.<teamID>.accent`** (string) {optional} - The accent the team's name has.
* **`banned-words`** (string list) - When a player message contains one of these words (after altering some letters), the message will be censored.